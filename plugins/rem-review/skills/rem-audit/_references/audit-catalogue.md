# Audit Catalogue — 24 Categories

> Full category bank. Each category: WHAT to look for, SIGNALS that raise the flag, VERIFY-BEFORE-FLAG steps, COMMON FALSE POSITIVES.
> Loaded on demand by SKILL.md. Not every audit runs every category — mode selection in `audit-modes.md` routes which sections to load.
> Canonical upstream patterns: `plan-review-patterns.md` (bugs/security/perf) and `framework-pitfalls.md` (stack). Don't re-derive them; load those first.

---

## How to use this file

Workflow per category:
1. **SIGNALS** — scan for the literal strings / patterns with Grep
2. **VERIFY** — for each hit, run the verify step before converting to a finding
3. **DROP** if in common-false-positive list (or in project's DO-NOT-FLAG list built from CLAUDE.md / learnings)
4. **EMIT** with finding ID `AUD-<CAT>-NNN` (category code in parentheses in each section header)

---

## 1. Pipeline Health (AUD-PIPE)

**WHAT**: the build/test/lint pipeline actually works in the reviewer's checkout.

**SIGNALS**:
- `yarn build` / `go build` / `cargo build` non-zero exit
- `yarn tsc --noEmit` errors
- `yarn test` failures unrelated to the audit scope
- `yarn lint` errors
- Missing script entries (`package.json` has no `build` / `test` / `lint`)

**VERIFY**:
- Run each command with timeout. Capture exit codes + last 20 lines.
- A pre-existing failure on `main` is different from a regression — check `git log` of the failing file.

**CLASSIFY failures**:
- **Blocking** — breaks production path. HIGH/CRITICAL.
- **CI breakage** — only CI-specific (network, timing). MEDIUM.
- **Missing tooling** — command doesn't exist. LOW/INFO.
- **Test gap** — no tests for a module. INFO unless Tier 1.

**FALSE POSITIVES**:
- Tests hitting real services that require env/secrets not in audit environment → report as "unverifiable locally", not as a bug.

---

## 2. Security — Injection (AUD-SEC-INJ)

**WHAT**: untrusted input reaching sinks without sanitization.

**SIGNALS**:
- Raw SQL: `db.raw(`, `$queryRaw`, string concatenation into `.query(`
- XSS: `dangerouslySetInnerHTML`, `innerHTML =`, `v-html`, `{@html` (Svelte), `React.createElement` with user HTML
- Command injection: `exec(`, `spawn(`, `execSync(` with template-literal interpolation including request-scoped vars
- Path traversal: `path.join(userInput, ...)` without `path.resolve` + basedir check, `readFile(req.query.file)`
- SSRF: `fetch(userURL)`, `axios.get(req.body.url)`, webhook-style handlers
- Prototype pollution: `Object.assign({}, userObj)` when userObj contains `__proto__`
- ReDoS: user-input regex, `/^(a+)+$/` patterns
- Mass assignment: `db.user.create({ data: req.body })`, `Object.assign(user, req.body)`

**VERIFY**:
- Trace user input from boundary (req.body, req.query, WS message) to the sink.
- Check for middleware that strips/validates (Zod, express-validator, Fastify schemas) — if present on the route, not a finding.
- For ORM raw: check if params are positional (`$1`, `?`) vs interpolated.
- For SSRF: check if the URL is constrained (allowlist, same-origin only, signed URLs).

**FALSE POSITIVES**:
- `dangerouslySetInnerHTML` with provably static content (server-side sanitized markdown, CMS-trusted HTML) — check source of value, not just the sink.
- `path.join` where the first segment is hardcoded and the user segment is whitelisted via `startsWith(safeBase)`.
- `exec(` with `args: []` array form — not shell-evaluated, no injection.

---

## 3. Security — Auth & Session (AUD-SEC-AUTH)

**WHAT**: authentication / session management correctness.

**SIGNALS**:
- JWT: `alg: 'none'`, `verify({ algorithms: [...'RS256', 'HS256'] })` (algorithm confusion), missing `exp` claim, secret from env without length check
- Cookies: `httpOnly: false` on session, `secure: false` in prod, missing `sameSite`
- Session fixation: login not regenerating session ID
- OAuth: missing `state` parameter, redirect_uri not validated, PKCE missing on SPA flows
- Magic-link / reset tokens: `Math.random()`, sequential IDs, no expiry
- Password: `bcrypt.compare(a, b, 10)` (sync), storage as sha256/md5, plaintext comparison

**VERIFY**:
- Find `jsonwebtoken` / `jose` / `Auth.js` / `next-auth` usage.
- Check `AUTH_SECRET` vs `NEXTAUTH_SECRET` (v5 vs v4 drift).
- For OAuth providers, verify `checks: ['pkce']` vs `['state']` (PKCE-behind-proxy fails — see framework-pitfalls).
- For session stores, check session-invalidation on logout (`signOut()` / `destroy()`).

**FALSE POSITIVES**:
- Dev-only magic-link with `Math.random()` gated by `NODE_ENV !== 'production'` and wired only in dev route.
- Plaintext comparison on non-secret fields (e.g., username case-match).

---

## 4. Security — Authorization (AUD-SEC-AUTHZ)

**WHAT**: "authenticated" ≠ "authorized". IDOR, horizontal escalation, role bypass.

**SIGNALS**:
- Handler receives `:id` param and queries `db.X.findUnique({ where: { id: params.id } })` without joining `userId = session.userId`
- Role check from `req.body.role` instead of `session.role`
- "Shared link" endpoints with no ownership or sharing-grant lookup
- Admin routes guarded only by UI visibility (no server check)
- `middleware.ts` matcher excludes admin paths

**VERIFY**:
- For every route reading a `:id`, grep for an ownership filter in the query.
- For every role-gated route, trace the role source (session vs request body).
- Check `middleware.ts` / `proxy.ts` matcher coverage.

**FALSE POSITIVES**:
- Public-read endpoints (blog posts, product catalog) intentionally don't check ownership.
- Admin routes with a dedicated `withAdmin()` HOC — verify the HOC is present even if the route file looks bare.

---

## 5. Security — Headers, TLS, Info Disclosure (AUD-SEC-HEAD)

**WHAT**: HTTP security headers, error verbosity, exposed internals.

**SIGNALS**:
- Missing CSP (or `unsafe-inline` / `unsafe-eval` in CSP)
- Missing `X-Content-Type-Options: nosniff`, `X-Frame-Options`, `Strict-Transport-Security`, `Referrer-Policy`
- Error responses containing stack traces, SQL errors, file paths
- Source maps deployed to production (`.js.map` accessible)
- `.env`, `.git`, `node_modules` served as static files
- Debug mode enabled in prod (`NEXT_PUBLIC_DEBUG`, `DEBUG=*`, Flask debug)
- Cloudflare-proxied sites without `static.cloudflareinsights.com` in CSP → beacon.min.js blocked

**VERIFY**:
- Read `next.config.js` / `vercel.json` / `vite.config.ts` / `nginx.conf` for header config.
- `curl -I <prod-url>` if URL known and in-scope.
- Check `server.onError` / error middleware for response sanitization.

**FALSE POSITIVES**:
- Dev-only debug envs gated by NODE_ENV.
- `X-Frame-Options: SAMEORIGIN` is weaker than CSP `frame-ancestors` but not itself a finding if CSP is present.

---

## 6. Security — Secrets & Rate Limiting (AUD-SEC-SEC)

**WHAT**: secret hygiene + abuse prevention.

**SIGNALS**:
- Hardcoded strings matching API-key patterns (`sk_live_`, `AKIA`, `AIza`, `ghp_`, `xoxb-`)
- `.env` committed (check `.gitignore`)
- Secrets in git history (`git log -p -- .env`)
- Secrets in console.log / logger.info with request bodies logged verbatim
- No rate limiting on `/login`, `/signup`, `/reset-password`, `/api/*` write endpoints
- Rate limit bypass: keyed on IP but trusting `X-Forwarded-For` without proxy verification
- User enumeration: login differentiates "wrong email" from "wrong password"

**VERIFY**:
- `git log -p --all --source --oneline -- .env 2>/dev/null | head` for historical leaks.
- `grep -r "sk_\|AKIA\|AIza" --include="*.{ts,tsx,js,jsx,env,md,json}"` with allowlist for test fixtures.
- Check for `@upstash/ratelimit`, `express-rate-limit`, custom `rateLimit()` utils — are they applied?

**FALSE POSITIVES**:
- Test fixtures with clearly fake tokens (`sk_test_xxxxxxxx_FAKE`).
- Publishable keys intentionally public (Stripe `pk_live_`, GA measurement IDs, Posthog project keys).
- Structured loggers with redaction configured upstream (check logger init).

---

## 7. Code Quality — Backend (AUD-QUAL-BE)

**WHAT**: correctness issues in server code the linter misses.

**SIGNALS**:
- Missing input validation at system boundaries (no Zod/Joi/Yup on req.body)
- Non-atomic multi-write sequences (e.g., user + profile + audit in separate queries, no transaction)
- Race conditions: read-modify-write with no lock (`count = await get(); await set(count+1)`)
- Swallowed errors: `.catch(() => {})`, `try { ... } catch { /* ignore */ }`
- Generic `catch (e)` that loses the original error shape (no `instanceof`)
- Missing error responses: route throws, no global handler, client sees hang
- Unsafe casts: `as any`, `as unknown as Foo`, `@ts-ignore`, `@ts-expect-error` without comment
- `process.env.X` accessed at module eval (undefined during build in Next.js)

**VERIFY**:
- Check for global error middleware that normalizes errors.
- Check if the project has a convention for throwing typed errors (`throw new AppError(...)`).
- For races, assess how often the code path is hit — single-user admin tool ≠ high-traffic API.

**FALSE POSITIVES**:
- `catch {}` with a comment explaining why (e.g., "best-effort cache invalidation").
- `as any` in test files where the intent is to bypass types for mocking.

---

## 8. Code Quality — Frontend (AUD-QUAL-FE)

**WHAT**: client-side correctness the linter misses.

**SIGNALS**:
- API integration mismatches: client expects `data.user` but server returns `data.userData`
- Stale closures: `useEffect(() => setX(y), [])` reading outer `y` that changes
- Missing hook dependencies (ESLint catches some; verify the `react-hooks/exhaustive-deps` rule is enabled)
- UX-breaking: `alert()`, `confirm()`, `prompt()` in production (blocks event loop, can't be styled)
- Unhandled loading/error states on data-fetching components
- Missing error boundaries (no `error.tsx` in Next App Router, no `<ErrorBoundary>` at root)
- Unhandled promise rejections (fire-and-forget `mutate()` with no `.catch`)
- `{number && <JSX>}` rendering `0` (should be `{number > 0 && <JSX>}` or `{!!number && ...}`)
- Hydration mismatches: `Date.now()`, `Math.random()`, `typeof window` in render

**VERIFY**:
- Read the component's data-flow. Check that the component handles `data === undefined` (initial load) separately from `data === null` (empty result) separately from `data === []` (valid empty).
- Check React Query / SWR / Apollo config — is there a global error handler?

**FALSE POSITIVES**:
- `alert()` inside a debug-only Admin panel gated behind `user.role === 'ADMIN' && NODE_ENV !== 'production'`.
- Stale closure that's intentional (only run once on mount with captured initial value).

---

## 9. Framework-Specific (AUD-FRAMEWORK)

**WHAT**: framework-specific pitfalls. Only apply when the stack is detected.

**ROUTING**: load section from `framework-pitfalls.md` matching the stack:
- Next.js/React: `package.json` has `next` and/or `react`
- Prisma: `prisma` in deps, `prisma/schema.prisma` exists
- Go: `go.mod` exists
- TypeScript/Node: `typescript` in deps, no `next`
- Service Workers: `public/sw.js` or `/service-worker.ts`
- NextAuth v5: `next-auth` v5 / `@auth/core`
- Stripe: `stripe` in deps
- SEO: a site with `public/` or `app/` + metadata

**KEY CHECKS** (see framework-pitfalls.md for full bodies):
- Next 16: `params` not awaited (now a Promise), both `middleware.ts` + `proxy.ts` present, `generateMetadata` missing, JSON-LD hardcoded URLs
- React: missing `key` prop, `useEffect` infinite loop, hooks in server component
- Prisma: missing `.select()` over-fetch, unbounded `findMany`, NULL in composite unique, `update()` on possibly-missing row (use `updateMany`), non-lazy Prisma singleton in Next build
- Go: `defer` after error-check, `:=` err shadowing, goroutine leaks, nil interface trap, `range` capture-by-reference
- NextAuth v5: `checks: ['pkce']` behind proxy, auto-admin at registration (privilege escalation)
- Stripe: unverified webhook signature, missing idempotency keys
- SW: multiple `message` handlers, `clients.claim()` without `skipWaiting()`

---

## 10. Dead Code & Zombie Code (AUD-DEAD)

**WHAT**: code that no one reaches.

**SIGNALS**:
- Unused imports/locals/params/exports (linter catches most — don't duplicate)
- Unreachable code: `return` followed by code, unused switch branches
- Commented-out blocks >5 lines (git has history; if it's commented, delete)
- Orphaned types: type defined and exported, never imported anywhere
- Unreachable routes / pages / components: no `<Link>` or `redirect` targets them
- Uncalled API routes: handler exists, no client calls it
- Unused middleware: registered in config but no route hits its matcher
- Unused models: Prisma model defined, never queried
- Unused env vars: declared in `.env.example`, not referenced in code
- Unused CSS / images / fonts
- Dead feature flags: `if (flag)` where flag is always true/false in prod
- `.skip` / `.only` / `xit` / `xdescribe` tests
- Stale docs referencing deleted features
- Legacy scripts in `/scripts/` not in CI or package.json

**VERIFY BEFORE FLAGGING**:
- **Unused**: grep the full repo, INCLUDING dynamic imports (`import(\`./${x}\`)`), string templates in routing (`app/[locale]/${page}`), schema-driven lookups, test fixtures.
- **Unreachable routes**: check `next.config.js` `rewrites`, `server.ts` dynamic routing, middleware `rewrite()` calls.
- **Unused models**: check for raw-SQL usage (`$queryRaw`), admin panels with dynamic table selection, seed scripts.
- **Unused env vars**: check docker-compose, k8s secrets, deploy scripts — env can be used outside source.
- **Dead flags**: `git log` the flag setter — may still be in active A/B test config.

**FALSE POSITIVES** (the most dangerous category for false positives):
- Exports used only by type — look for `import type`.
- Files imported by test setups (jest.setup.ts, vitest config).
- Files imported via Next.js routing magic (app/.../page.tsx picked up by file convention).
- Utils imported only in tests — still active, just test-scoped.
- Commented code next to a link/issue ID (e.g., `// TODO(#123)`) — delete decision tied to tracker state.

---

## 11. DRY & Duplication (AUD-DRY)

**WHAT**: same thing, written twice+. Favor extraction only if the duplication is *semantic*, not just *syntactic*.

**SIGNALS**:
- Identical business logic in 2+ handlers
- Copy-pasted validators with slight variation
- Repeated error-handling try/catch blocks
- UI components differing only in one prop — extract a `variant` prop
- Same magic value in multiple files (`3600`, `'ADMIN'`, `/api/v1`)
- Same error message string in multiple throws

**VERIFY**:
- Diff the two copies. If they drift 30%+ from each other, the extraction would be a bad abstraction.
- Check if one is legacy being deprecated — not a finding if the old copy has a `@deprecated` comment and callers are migrating.
- Grep callers of the potential extracted function to confirm ≥3 use cases (2 copies ≈ fine; 3+ = real DRY violation).

**SEVERITY LADDER** (grade the fix to the similarity, so the report proposes the right remedy and doesn't over-flag near-misses):
- **~100% identical** → extract a shared function/module. Highest-confidence finding.
- **95-100% (differ only by a type/constant)** → parameterize or generics, not copy. Solid finding.
- **85-95% (same shape, real semantic variation)** → extract a helper for the common part only; keep the divergent parts inline. Medium — verify the abstraction isn't worse than the duplication.
- **<85%** → usually NOT a finding. Forcing a shared abstraction here couples two things that legitimately differ (the wrong-abstraction trap). Drop unless the shared core is large and stable.

**FALSE POSITIVES** (acceptable duplication — do NOT flag):
- Tests intentionally duplicate setup blocks for clarity (readability > DRY in test code).
- "Rule of three" — 2 copies is fine; refactor at the 3rd.
- Similar-looking code with different semantics (two validators that look identical but validate different domain constraints — don't merge).
- Boilerplate the language/framework expects to repeat: trivial constructors/factories (`new()`), `From`/`Into`/`TryFrom` conversions, derive-equivalent impls, DTO field lists, simple getters, generated code, ORM model field declarations.
- Duplication across independently-versioned boundaries (two services, a vendored copy) where coupling them via a shared module would be worse than the repetition.

---

## 12. Tech Debt Inventory (AUD-DEBT)

**WHAT**: acknowledged-but-unresolved weaknesses. Inventory, don't flag every one.

**SIGNALS**:
- Type-safety debt: `any`, `@ts-ignore`, `@ts-expect-error`, `as unknown as`, `!` non-null
- Observability debt: `console.log` / `console.error` in runtime paths (linter catches; check it's enabled)
- Test debt: modules with 0 or thin test coverage (coverage report if available)
- Complexity: functions > 50 lines, cyclomatic > 10, nesting > 4, files > 300 lines
- TODO / FIXME / HACK / XXX comments — classify by staleness (git blame age)
- Magic values (numbers, strings) without named constants
- Abstraction debt: wrappers that add nothing, indirection with one implementer

**VERIFY**:
- Classify TODOs by age. <30 days = recent, don't flag. >6 months = stale.
- Cross-reference TODOs against issue tracker IDs — tracked ≠ flag.
- Check if large file is intentionally a single-file module (e.g., generated code, JSON config as TS).

**FALSE POSITIVES**:
- `any` in test files.
- `console.log` in CLI tools / scripts (they're the UI).
- `// FIXME: see issue #123` with a real issue — tracked, not debt.

---

## 13. Supply Chain (AUD-SUPPLY)

**WHAT**: risk from dependencies.

**SIGNALS**:
- Abandoned packages: last publish > 2 years, `"deprecated"` in npm metadata
- Excessive transitive depth (`npm ls --depth=8`)
- Unnecessary deps: small utility that could be a 5-line function (`is-odd`, `is-even`, `left-pad`-alikes)
- Unpinned versions: `"*"`, leading `^` on major-zero packages
- Unsafe build scripts: `postinstall` running `curl | sh`, `eval`, preinstall hooks
- License issues: GPL-licensed deps in proprietary project, license unknown
- Known CVEs: `npm audit`, `yarn audit` output

**VERIFY**:
- Check if abandoned package is wrapped by a maintained alternative.
- Check if the "unnecessary" dep is actually used in build-time tooling where the 5-line version would lose features.
- License check: consult CLAUDE.md for project's acceptable-license list.

**FALSE POSITIVES**:
- Deps with `"deprecated"` warnings but no replacement needed for scope (e.g., `request` still works fine for internal scripts).
- Unpinned major-zero versions that are explicitly pinned at the lockfile level (`package-lock.json` / `yarn.lock`).
- Large transitive trees for tools that only run at build time (Webpack, TypeScript).

---

## 14. Production Resilience (AUD-RESIL)

**WHAT**: what breaks under load, failure, or partial outage.

**SIGNALS** (scale up or down to project — micro-SaaS doesn't need circuit breakers):
- **Failure recovery**: `fetch(...)` with no retry, retry without exponential backoff, retry on non-idempotent POST → duplicates, no timeout on external calls (default can be 2 min)
- **Resource exhaustion**: unbounded in-memory cache (`new Map()` that only `.set()`, never `.delete()`), queues without max size, no concurrency limits on parallel fetches, missing pagination
- **Deployment**: non-idempotent startup (seed script that can't re-run), destructive migrations, startup races between services, missing health-check endpoints
- **Operations**: circular imports causing init race, missing graceful-shutdown handler, unstructured logging (string interpolation vs JSON), missing CORS allowlist (or `*`)

**VERIFY**:
- Scale-to-project: if this is <10 RPS, most resilience issues are theoretical. Emit as INFO unless auth/payment.
- Check for existing retry wrappers in the codebase before flagging missing retries.
- Check for rate limiter / queue libraries in deps — if present, investigate how they're used.

**FALSE POSITIVES**:
- Dev-only scripts don't need timeouts.
- "No retry" on a POST that's explicitly idempotent via idempotency-key header is fine.

---

## 15. Container & Runtime (AUD-CONTAINER)

**WHAT**: Docker / container pitfalls.

**APPLIES WHEN**: `Dockerfile`, `docker-compose.yml`, `compose.yaml`, `.dockerignore` exists.

**SIGNALS**:
- `USER root` or no `USER` directive → runs as root
- `FROM <image>:latest` → irreproducible builds
- Missing `.dockerignore` → `.git`, `node_modules`, `.env` baked into image
- Secrets in layers: `ENV DB_PASSWORD=...` or `ARG` with secret + no `--mount=type=secret`
- Missing resource limits in compose / k8s
- Unnecessary capabilities: `--privileged`, `cap_add: [ALL]`
- Unsafe file perms: `chmod 777`, world-writable
- Exposed internal ports: `EXPOSE 5432` on DB container with no network isolation
- `COPY . .` with no `.dockerignore` → secrets shipped

**VERIFY**:
- Check for a base image that runs as non-root by default (distroless, alpine with USER).
- Build script may use multistage with secrets only in build layer; check the final stage.

**FALSE POSITIVES**:
- `latest` in a dev compose file (not deployed).
- `EXPOSE` inside a Docker network that's not mapped to host.

---

## 16. API Contract & Data Flow (AUD-CONTRACT)

**WHAT**: frontend ↔ backend + service ↔ service shape drift.

**SIGNALS**:
- Frontend reads `data.user` but backend returns `data.userData`
- Inconsistent error shapes across routes (one returns `{error: "..."}`, another `{message: "..."}`, another `{errors: [...]}`)
- Type contract drift: handler declared to return `User` but actually returns `User & {tempToken}`
- Implicit coercions at boundary: URL `id` params typed `string` vs DB `id` as `number`
- Inconsistent date formats: some endpoints ISO-8601, some Unix-ms, some `Date.prototype.toString()`
- OpenAPI/tRPC/GraphQL schema drift vs actual handler

**VERIFY**:
- Read FE caller + BE handler side-by-side.
- If TypeScript is shared (tRPC, generated types), many of these are impossible — report only where TS is bypassed (any, fetch-only).

**FALSE POSITIVES**:
- New endpoint where FE caller doesn't exist yet (partial ship).
- Error shape inconsistency between v1 and v2 API when the team is migrating — annotated in CLAUDE.md as "legacy v1 returns old shape".

---

## 17. Data Integrity & Schema (AUD-SCHEMA)

**WHAT**: database-level correctness (query-level in FRAMEWORK).

**SIGNALS**:
- Missing cascade: FK with `onDelete: Restrict` where parent deletion creates orphans (or vice versa — `Cascade` where admin-managed rows should be preserved)
- `onDelete` unspecified (Prisma defaults vary by DB)
- Missing unique constraints where business logic assumes uniqueness (`email` on users, `slug` on posts)
- Missing NOT NULL on fields the app always sets
- Missing check constraints (e.g., `amount > 0`, enum values)
- Missing indexes for query patterns (`WHERE userId = ?` without index on userId)
- Excessive indexes (indexed every column) → write amplification
- Referential integrity gaps: soft FK (`userId TEXT`) without actual FK constraint
- Composite unique with nullable columns (MySQL treats NULL != NULL → dedup fails)

**VERIFY**:
- Read `schema.prisma` or migrations.
- For index verification: `EXPLAIN` the suspected query if a DB connection is available in audit env.
- Check `learnings.md` for project's stance on FK enforcement (some projects intentionally skip FKs for flexibility).

**FALSE POSITIVES**:
- `onDelete: Restrict` intentional for irreversible operations (invoices, audit logs).
- Over-indexing in read-heavy tables (product catalog) is intentional.

---

## 18. Caching & Revalidation (AUD-CACHE)

**WHAT**: stale data + missing invalidation.

**SIGNALS**:
- ISR: `export const revalidate = 3600` on page that writes happen to
- `revalidatePath` called but cache tag-based → won't bust `unstable_cache`
- `revalidateTag` without matching tag in cache setup
- React Query: wrong cache keys (e.g., keyed on route but route changes)
- React Query: missing `queryClient.invalidateQueries` after mutation
- `Cache-Control: public, max-age=3600` on authenticated responses (proxy leak)
- Missing `Cache-Control` on static assets (no caching → slow reloads)
- `Cache-Control: no-store` on assets that never change (waste bandwidth)
- Next.js 16: `force-dynamic` + `generateStaticParams` conflict
- Sensitive data cached at CDN: personal info served with `public` cache directive

**VERIFY**:
- Grep for `revalidatePath` / `revalidateTag` calls — trace to see if they pair with the right cache.
- Check `unstable_cache` / `cache` wrappers — do mutations hit their tags?
- For auth'd responses, check if `Cache-Control: private` or `no-store` is set.

**FALSE POSITIVES**:
- Intentional stale-while-revalidate for non-critical data (e.g., dashboards that can lag 5s).

---

## 19. Configuration & Environment (AUD-CONFIG)

**WHAT**: env-var hygiene + safe defaults.

**SIGNALS**:
- Env vars in code not in `.env.example`
- Missing runtime validation (`process.env.STRIPE_KEY` used without `if (!key) throw`)
- Unsafe production defaults (`DEBUG=true` default, `CORS_ORIGIN=*` default)
- Dev/prod config differences that shouldn't exist (e.g., different DB clients)
- Secrets in `.env.example` (should be empty strings or placeholders)
- Missing env schema validation (e.g., `@t3-oss/env-nextjs`, Zod env parser)
- Config file committed with live values (`config.prod.json` checked in)

**VERIFY**:
- Compare `.env.example` against `grep -r "process.env\.\|import.meta.env\." --include="*.{ts,tsx,js}"` union.
- Check if `env.ts` / `config.ts` does runtime validation at startup.

**FALSE POSITIVES**:
- Env vars used only in ops (Dockerfile, scripts/) don't need to be in `.env.example`.

---

## 20. Accessibility — WCAG 2.1 AA (AUD-A11Y)

**APPLIES WHEN**: user-facing UI exists (app/, pages/, components/ with JSX / Vue / Svelte).

**SIGNALS**:
- Missing landmarks: no `<main>`, `<header>`, `<nav>`, `<footer>`
- Heading hierarchy broken: `<h1>` then `<h3>` (skipped `<h2>`)
- Missing `alt` on `<img>` with non-decorative images (`alt=""` is OK for decorative; missing is not)
- Missing ARIA labels on icon-only buttons (`<button><Icon /></button>`)
- Missing `aria-live` for dynamic updates (toast, error announcements)
- Focus traps: modal that doesn't trap focus, loses focus on close
- Non-focusable elements handling clicks: `<div onClick>` with no `role` / `tabIndex`
- Missing visible focus indicators (`outline: none` without replacement)
- Contrast below 4.5:1 (text) / 3:1 (UI components) — requires tool or design system spec
- Color-only information: error states using only red text, no icon or label

**VERIFY**:
- Spot-check: read 2-3 user-facing pages completely.
- Check if a design system (Radix, shadcn, Headless UI) handles focus/ARIA by default — if so, don't flag components using it.

**FALSE POSITIVES**:
- Decorative images correctly using `alt=""`.
- Hidden elements (`aria-hidden="true"`) correctly excluded from accessibility tree.
- Components built on primitives (Radix UI Dialog) where focus trap is handled upstream.

---

## 21. Cross-Cutting Consistency (AUD-CONSISTENCY)

**WHAT**: same concern handled differently across files.

**SIGNALS**:
- Inconsistent validation: some routes use Zod, some use manual if-checks
- Mixed auth patterns: some routes use `withAuth()`, some inline `if (!session) return 401`
- Naming drift: `userId` in schema, `user_id` in API, `uid` in frontend
- Inconsistent exports: default vs named, same file exporting both
- Mixed error-throwing patterns: some throw `Error`, some return `{error}`

**VERIFY**:
- CLAUDE.md may mandate one pattern — check first.
- Project may be mid-migration — annotated in CLAUDE.md if so.

**FALSE POSITIVES**:
- Legacy module explicitly marked `@deprecated` has different patterns.

---

## 22. Observability & Debuggability (AUD-OBS)

**WHAT**: ops-readability + error-reportability.

**SIGNALS**:
- No structured logging: `console.log(\`user ${id} did thing\`)` vs `logger.info({userId, action})`
- Missing request-context correlation (no request ID in logs)
- Errors caught and logged but not reported to monitoring (no Sentry/DataDog/Honeybadger capture)
- No perf metrics (no timings on hot endpoints)
- No alerting (error happens, no one knows)
- Over-logging in hot paths (every request logged at INFO with body)
- Under-logging in error paths (exception caught and silently continued)

**VERIFY**:
- Check for logger init (`pino`, `winston`, `bunyan`, built-in logger) in entry files.
- Check for Sentry init in both client and server entries.

**FALSE POSITIVES**:
- Dev scripts legitimately use `console.log`.

---

## 23. Concurrency & State Safety (AUD-CONCURRENCY)

**WHAT**: correctness under parallelism.

**SIGNALS — Server**:
- Read-modify-write without transaction (e.g., increment counter via read-then-write)
- Shared mutable state at module level (`const cache = {}` used by multiple requests)
- Concurrent writes without locking (two users hitting the same resource)
- Missing idempotency keys on webhook / retry endpoints

**SIGNALS — Client**:
- Optimistic updates without rollback on failure
- Double submission: form button not disabled during submit
- Out-of-order async responses: slow request A fires, then fast request B fires, B resolves first, A resolves and overwrites

**VERIFY**:
- For counters / balances / stock: check for `$transaction` or database-level `UPDATE ... WHERE version = ?` optimistic lock.
- For client double-submit: look for `disabled={isSubmitting}` or equivalent.
- For webhooks: look for an idempotency-key table / cache / inbox pattern.

**FALSE POSITIVES**:
- Module-level state that's read-only (constants, lookup tables).
- Counters that are genuinely monotonic and using atomic ops (`INCR` in Redis, `UPDATE SET count = count + 1`).

---

## 24. Plan-vs-Reality Gap Checks (AUD-PLN-GAP)

**WHAT**: the 5 gap patterns from `~/.claude/memory/feedback_plan_vs_reality_gaps.md`. Auto-HIGH when detected.

| Code | Pattern | Signal | Severity |
|------|---------|--------|----------|
| AUD-PLN-GAP-API | Unverified library API | import X from 'lib'; lib.y(...) where y's signature is guessed, not verified | HIGH |
| AUD-PLN-GAP-BUILD | `tsc`-only verification | CI runs `tsc --noEmit` but not `yarn build` for Next.js server pages | HIGH |
| AUD-PLN-GAP-DIST | Retrofitted distribution | User-generated artifact (stream, export) with share URL added after API design | HIGH |
| AUD-PLN-GAP-DEPLOY | Missing deploy checks | No migration commit check, missing CSP for CDN, missing asset validation | HIGH |
| AUD-PLN-GAP-CSS | Untested CSS variable | Custom theme colors set without `getComputedStyle` verification | MEDIUM |

**VERIFY**:
- For GAP-API: check recent diffs that imported new libs — was the actual installed source read, or just assumed?
- For GAP-BUILD: check CI config; if only `tsc` runs, flag.
- For GAP-DIST: trace any user-generated artifact endpoint — is there a documented share mechanism?
- For GAP-DEPLOY: check `prisma/migrations/` is non-empty before `migrate deploy`; check CSP includes CDN hosts.
- For GAP-CSS: check for shadcn's `@theme inline` colliding with `@theme {}` custom vars.

These 5 get AUTO-HIGH severity because they've failed before in production in THIS user's projects.

---

## Category-to-ID mapping (for output)

| Category | Finding ID prefix |
|----------|-------------------|
| Pipeline Health | AUD-PIPE |
| Security — Injection | AUD-SEC-INJ |
| Security — Auth | AUD-SEC-AUTH |
| Security — AuthZ | AUD-SEC-AUTHZ |
| Security — Headers | AUD-SEC-HEAD |
| Security — Secrets | AUD-SEC-SEC |
| Backend Quality | AUD-QUAL-BE |
| Frontend Quality | AUD-QUAL-FE |
| Framework | AUD-FRAMEWORK |
| Dead Code | AUD-DEAD |
| DRY | AUD-DRY |
| Tech Debt | AUD-DEBT |
| Supply Chain | AUD-SUPPLY |
| Resilience | AUD-RESIL |
| Container | AUD-CONTAINER |
| API Contract | AUD-CONTRACT |
| Schema | AUD-SCHEMA |
| Caching | AUD-CACHE |
| Config | AUD-CONFIG |
| A11y | AUD-A11Y |
| Consistency | AUD-CONSISTENCY |
| Observability | AUD-OBS |
| Concurrency | AUD-CONCURRENCY |
| Plan-vs-Reality | AUD-PLN-GAP-{API,BUILD,DIST,DEPLOY,CSS} |
