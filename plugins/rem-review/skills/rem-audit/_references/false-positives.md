# False-Positive Catalog — "Looks Bad, Isn't"

> This file feeds two consumers in the fan-out engine:
> 1. **The Context Packet** (SKILL.md Phase 0 step 5) — relevant entries are inlined into finder prompts so finders don't waste effort surfacing patterns the project has already adjudicated as fine.
> 2. **The verifier rubric** (SKILL.md Phase 4) — the verifier scores candidates matching these patterns low, so they drop at the ≥80 filter and land in the "Findings NOT Reported" transparency section.
>
> Each entry: SIGNAL (what tempted the flag) → WHY IT'S NOT A BUG → HOW TO VERIFY → WHEN IT WOULD ACTUALLY BE A BUG.

---

## Dead Code — The Highest False-Positive Domain

### FP-DEAD-1: "This export is never imported"

**Signal**: `grep 'import.*formatCurrency'` returns 0 hits.

**Why it's not a bug (might be)**:
- Dynamic imports: `const m = await import(\`./locale/\${lang}\`)` — tooling won't find references.
- File-convention imports: Next.js App Router picks up `page.tsx` / `layout.tsx` by location, no explicit import.
- Re-exports: a barrel file `index.ts` exports it; consumers import from the barrel.
- Test-only usage: imported by `*.test.ts` which the grep glob excluded.
- Plugin hooks: imported by config file (`next.config.js`, `vite.config.ts`).
- Routing manifests: mentioned in a generated routes file.

**Verify before flagging**:
```bash
# Include test files, dynamic imports, and routing magic
grep -rn "formatCurrency\|require.*formatCurrency" --include="*.{ts,tsx,js,jsx,json,md}" .
grep -rn "formatCurrency" --include="*.test.*" .
grep -rn "from.*[./]index" | grep formatCurrency
```
Also read the file's containing directory — if it's `app/.../page.tsx`, it's router-picked-up.

**When it WOULD be a bug**: import/re-export returns zero hits across ALL the above greps AND the file isn't in a convention location AND isn't in a barrel.

---

### FP-DEAD-2: "This route handler is unused"

**Signal**: no obvious `fetch('/api/foo')` matches in the codebase.

**Why it's not a bug (might be)**:
- Called from a different deploy (admin UI, mobile app, external webhook).
- Called via path template: `` `fetch(`/api/${resource}`)` ``
- Webhook endpoint — called by a third party (Stripe, Clerk, GitHub).
- Health-check endpoint called by load balancer.
- Internal service call from cron / worker.

**Verify**:
- Check for webhook endpoints (`/api/webhooks/stripe`, `/api/webhooks/github`).
- Grep for constant URL patterns that might template: `` `fetch(`/api/${`) ``.
- Check if the route is mentioned in external config (railway.toml, vercel.json, cron config).
- Read server middleware for route matching logic.

---

### FP-DEAD-3: "This feature flag is always on/off"

**Signal**: `if (flags.betaBilling)` — flag is `true` in all config files.

**Why it's not a bug**:
- Flag is managed remotely (LaunchDarkly, Statsig, Split); local default is true as a failsafe.
- Flag is in an active A/B test; observed distribution isn't in the repo.
- Flag exists for rapid rollback — delete it means losing the kill switch.

**Verify**: check `.env.example`, deployment config, feature-flag SDK init.

---

### FP-DEAD-4: "Commented-out code should be deleted"

**Signal**: `// const old = ...` spanning >5 lines.

**Why it's not a bug (might be)**:
- Adjacent to `// TODO(#1234): re-enable when Y ships`
- Preserves an intentional non-default state (fallback code, feature-flag toggled-off path)

**Verify**: check git blame — if last edit < 14 days, the author may still be actively working on the feature that will revive it.

---

## Security — Where "Looks Bad" Most Often Misleads

### FP-SEC-1: "`dangerouslySetInnerHTML` — XSS risk!"

**Signal**: `<div dangerouslySetInnerHTML={{ __html: content }} />`

**Why it's not a bug (might be)**:
- `content` is server-rendered markdown through a sanitizer (`DOMPurify`, `isomorphic-dompurify`, `sanitize-html`, `unified` with `rehype-sanitize`).
- `content` is a constant string / imported from a trusted CMS / team-owned static data.
- Content comes from a schema-validated field with HTML allowlist.

**Verify**: trace `content` backward to its source. If it passes through a known sanitizer ≥1 step in the chain, drop.

**When it IS a bug**: user input → direct interpolation → `dangerouslySetInnerHTML` with no sanitizer in between.

---

### FP-SEC-2: "`Math.random()` in security-sensitive code"

**Signal**: `Math.random()` in a file touching auth / tokens / reset flows.

**Why it's not a bug (might be)**:
- `Math.random()` used for non-security purposes in the same file (e.g., picking a random loading-state fact, jitter for retry backoff).

**Verify**: does the output of `Math.random()` end up in a token, session ID, password, or anything the server trusts? If it's display-only, drop.

**When it IS a bug**: the random value IS the token / the session ID / the reset-code.

---

### FP-SEC-3: "No rate limiting on this endpoint"

**Signal**: no `rateLimit(...)` call on a `/api/*` handler.

**Why it's not a bug (might be)**:
- Rate limit applied upstream (Cloudflare / CDN / API Gateway).
- Rate limit applied in middleware that matches the route (`middleware.ts` / `proxy.ts`).
- Endpoint requires authenticated session + short cooldown elsewhere.
- Endpoint is internal/service-to-service, not user-facing.

**Verify**: read middleware matchers. Check deployment config for proxy-level limits.

---

### FP-SEC-4: "Hardcoded API key"

**Signal**: String matching `pk_live_`, `sk_test_`, `AIza`, `ghp_`.

**Why it's not a bug (might be)**:
- `pk_live_` (Stripe publishable): designed to be public, used on client.
- `AIza...` (Google Maps / Firebase Web): designed for client; restricted at the console.
- Measurement IDs (GA4 `G-XXXX`): designed public.
- `sk_test_` with explicit `_FAKE` or `_DUMMY` suffix: test fixture.

**Verify**: match key type prefix to Stripe / Google / similar docs. Check if it's guarded by domain restrictions at the provider level (can't verify from code but worth noting).

**When it IS a bug**: secret-type keys (sk_live_, AKIA, private tokens) in code OR in committed `.env`.

---

### FP-SEC-5: "Missing auth on this endpoint"

**Signal**: route file has no `if (!session)` check.

**Why it's not a bug (might be)**:
- Public endpoint by design (login, signup, password-reset-request, health).
- Authentication applied at middleware (matcher covers this path).
- Route uses a `withAuth()` HOC.
- Route calls a service function where auth is enforced.

**Verify**: read the auth middleware config and matcher patterns. Check HOC usage.

---

### FP-SEC-6: "`SELECT *` / `findMany` without `.select()`"

**Signal**: Prisma call without a `select` option.

**Why it's not a bug (might be)**:
- The call is in an admin-only context where full fields are desired.
- The model only has 2-3 columns (no over-fetching to prevent).
- The result is passed to serialization that strips sensitive fields (Zod schema output-side).

**Verify**: read the model's field list. Check downstream usage.

---

## Performance — Where Profiler Beats Audit

### FP-PERF-1: "This loop has an N+1"

**Signal**: loop over `items`, each iteration does `await db.X.findUnique`.

**Why it's not a bug (might be)**:
- Items.length is bounded by 1-3 (e.g., active sessions).
- Loop runs in a background job, latency doesn't matter.
- Admin route, once-per-hour.

**Verify**: check the typical/max iteration count.

---

### FP-PERF-2: "Missing useMemo / useCallback"

**Signal**: component re-renders allocate arrays/objects inline.

**Why it's not a bug (usually)**:
- Profiling hasn't shown a hot path.
- React's VDOM diff handles most of this.
- Child components aren't memoized, so memoizing the parent's refs gains nothing.

**Verify**: is there evidence of actual performance pain (user report, profiler)? If not, it's premature.

**React Compiler note**: if the project uses React Compiler (React 19+), these optimizations are auto-applied — flagging missing `useMemo` is a false positive.

---

## Code Quality — Intentional Patterns

### FP-QUAL-1: "`catch {}` silently swallows"

**Signal**: empty catch block.

**Why it's not a bug (might be)**:
- Preceded by a comment: `// best-effort cleanup; failure is acceptable`.
- Inside a cleanup / finalization path where throwing would mask the primary error.
- Inside a cache-invalidation attempt — the cache will eventually expire naturally.

**Verify**: read surrounding context. If there's justification, drop.

---

### FP-QUAL-2: "`as any` — type safety hole"

**Signal**: `const x = y as any`

**Why it's not a bug (might be)**:
- In test files for mocking complex types.
- At a boundary with a third-party library whose types are genuinely incorrect.
- Documented with a comment explaining why (`// lib types are wrong, see issue #...`).

**Verify**: check file type (.test.ts) and look for justification.

---

### FP-QUAL-3: "Function over 50 lines"

**Signal**: file has functions >50 lines, >5 nesting levels.

**Why it's not a bug (might be)**:
- Generated code (Prisma client, OpenAPI codegen).
- Domain-complex function (parser, state machine, sql builder) where splitting would hurt readability.
- Migration file intentionally linear.

**Verify**: read the function. Is the complexity essential or accidental?

---

## Convention-Driven — The DO-NOT-FLAG Class

### FP-CONV-1: "CLAUDE.md says 'use X'; code uses X; audit says 'use Y'"

**Signal**: code matches a pattern listed in CLAUDE.md → don't flag, even if Y would be more common.

**Example**: CLAUDE.md mandates `pino` for logging; code uses `pino`; audit "could use `winston`" is invalid.

---

### FP-CONV-2: "learnings.md: 'we tried X once and reverted'"

**Signal**: audit considers suggesting the reverted approach.

**Example**: learnings say "tried Prisma accelerate, dropped it" → don't suggest Prisma accelerate.

---

### FP-CONV-3: "Linter's job"

**Signal**: ESLint / biome / go vet / tsc catches the issue.

**Example**: unused imports (`@typescript-eslint/no-unused-vars`), missing `await` on promise (`@typescript-eslint/no-floating-promises`), missing exhaustive deps (`react-hooks/exhaustive-deps`).

**If the linter rule is disabled**: flag the DISABLED rule, not the underlying code.

---

## A11y — Component Primitives Handle It

### FP-A11Y-1: "Modal doesn't trap focus"

**Signal**: `<Dialog>` component with no visible focus-trap code.

**Why it's not a bug (might be)**:
- Built on Radix UI / React Aria / Headless UI Dialog — they trap focus by default.
- Built on shadcn/ui Dialog (which wraps Radix).

**Verify**: read the component's imports. If it uses a known primitive, drop.

---

### FP-A11Y-2: "Missing `alt=''` on decorative image"

**Signal**: `<img src="wave.svg">` with no alt.

**Why it's not a bug**:
- `alt=""` is correct for decorative images.
- `role="presentation"` / `aria-hidden="true"` variants also correct.

**Verify**: check if the image is decorative (background graphics, separators) vs informative (logos conveying brand, product photos).

---

## Schema — DB Conventions

### FP-SCHEMA-1: "Missing FK constraint"

**Signal**: `userId TEXT` without `@relation` / `REFERENCES`.

**Why it's not a bug (might be)**:
- Project intentionally uses soft FKs for schema flexibility (multi-tenant, sharding, event sourcing).
- Documented in CLAUDE.md as "we use application-level referential integrity".

**Verify**: check CLAUDE.md. Check if the cross-table joins use explicit checks.

---

### FP-SCHEMA-2: "Missing index on foreign key"

**Signal**: `userId` column not indexed.

**Why it's not a bug (might be)**:
- Prisma auto-creates indexes on `@relation` fields in some cases.
- Table is tiny (<10k rows).
- The FK is only used in writes, never in filter conditions.

**Verify**: check generated migration SQL. Check actual query patterns against the column.

---

### FP-SCHEMA-3: "Go `int` counter field will overflow / go negative" (GORM)

**Signal**: a GORM model field like `Followers int \`gorm:"type:int unsigned"\`` — flagged as "signed `int` can overflow to negative / underflow".

**Why it's not a bug**:
- The `gorm:"type:int unsigned"` **tag** makes the *database column* unsigned — that's what governs overflow/underflow at the DB. The Go `int` is merely the scan target for reads; it does not make the column signed.
- An unsigned column can't store a negative value, and `GREATEST(x-1,0)` (the project's decrement convention) prevents underflow at the SQL level.

**Verify**: read the `gorm:"..."` tag, not the Go type. If the tag says `type:int unsigned` (or `bigint unsigned`), the column is unsigned — false positive; the verifier scores it 0.

**When it IS a bug**: the tag is a literal `type:int` (or `type:bigint`) with **no `unsigned`** — then the column is genuinely signed (real example: `Comment.Likes` in this project, flagged 2026-06-02). Also a real (different) finding: a counter field with NO `gorm:"type:..."` tag at all, which violates the project's "counters must be `int unsigned`" convention.

---

## Resilience — Scale-Appropriate

### FP-RESIL-1: "No circuit breaker"

**Signal**: external HTTP call without `CircuitBreaker` wrapper.

**Why it's not a bug (in most projects)**:
- Micro-SaaS / early-stage products rarely need circuit breakers.
- The external service is highly reliable (Stripe, Auth0) — circuit breaker triggers more harm than good.
- Timeout + retry is sufficient at current scale.

**Verify**: check scale. Flag only if pattern matters: multiple downstream services, user-visible cascading failures observed.

---

### FP-RESIL-2: "Missing retry with backoff"

**Signal**: `fetch(...)` without retry.

**Why it's not a bug (in most projects)**:
- User-initiated action — they can retry manually.
- Webhook receivers (you're the target, not the caller).
- Internal service calls where consistency matters more than availability.

**Verify**: is this a server-to-server call on a hot path with real downtime risk?

---

## The "would the author push back" test (verifier instruction)

This test belongs to the **independent verifier** (SKILL.md Phase 4), NOT to finders. Finders surface candidates liberally with an honest `why_maybe` and never self-suppress — adjudication happens in a separate context.

When scoring a candidate, imagine the author reading the finding. Would they:

- **Agree, fix it** → score on the rubric normally (likely ≥80 if verified).
- **Push back with a reason the finder hadn't considered** → investigate the reason. If it holds, score below 80.
- **Explain it's convention** → score 0, and note whether CLAUDE.md / learnings should encode it.
- **Push back because they prefer it their way (no real reason)** → the finding stands; score it on its merits.

If the imagined author's counter-argument is stronger than the finding, score it below 80 so it drops at the filter — and record the drop (with its score) for the "Findings NOT Reported" transparency section.

---

## Adding to this catalog

When the audit false-positives on something NEW — recommend `/rem-learn` to append to this file with the pattern, the reason, and the verify step. This file should grow across sessions so the skill gets less noisy over time.
