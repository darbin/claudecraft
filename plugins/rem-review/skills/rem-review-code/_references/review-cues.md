# Review Cues — Fast Scan List

> Compact cue list for Phase 2 of rem-review-code. Use this as a 30-second mental checklist BEFORE reading the full shared catalogues.
> Canonical patterns live in `plan-review-patterns.md` and `framework-pitfalls.md`. This file is a reminder of categories, not the catalogue itself.

---

## Logic & Edge Cases
- null / undefined paths · optional chaining missing
- off-by-one (pagination, slicing, loop bounds)
- empty collections (0 items, 1 item, assumed non-empty)
- boundary values (min, max, zero, negative, NaN, Infinity)
- boolean logic precedence, double negation
- type coercion (`'0'` truthy, `==` vs `===`, `parseInt` no radix)
- unreachable branches, missing return on a path
- switch fallthrough without intent marker
- regex: unescaped specials, catastrophic backtracking, missing anchors

## Error Handling
- swallowed catches (`.catch(() => {})`)
- generic catches losing the original error
- missing propagation (caught, not logged, not re-thrown)
- inconsistent error shapes across routes
- missing try/catch around `JSON.parse`, network, file I/O
- error handler that can itself throw (formatting undefined, logging null)
- unhandled promise rejection · fire-and-forget with no `.catch()`
- partial failure without rollback/transaction

## Security
- injection: SQL (string interp), XSS (unsanitized in JSX / innerHTML), command, path traversal
- auth gaps: missing authn/authz, IDOR, privilege escalation
- data exposure: sensitive fields in errors, logs, responses, URLs, stack traces
- CSRF / SSRF (user-controlled URLs in server fetches)
- input validation missing at system boundaries
- secrets hardcoded or logged
- cookie flags (HttpOnly, Secure, SameSite) · session not invalidated on logout
- mass assignment (`{ data: req.body }` → users can set `role: 'ADMIN'`)
- timing-unsafe comparisons on tokens/passwords

## Performance
- N+1 queries (loop of fetches instead of batch)
- missing pagination (`findMany` without `take`)
- over-fetching (missing `.select()`)
- missing indexes for new query patterns
- unnecessary re-renders; missing `useMemo`/`useCallback` on hot paths
- blocking main thread: sync I/O, heavy CPU in handler/render
- unbounded user-input-driven ops (sort, regex)
- missing debounce/throttle
- bundle impact (`import _ from 'lodash'`)
- stale cache / cache never invalidated after mutation

## Concurrency & State
- stale closures in `useEffect` / `useCallback`
- race conditions between async operations
- read-modify-write without lock (TOCTOU)
- optimistic updates with no rollback on server error
- shared mutable module-level state
- double submission (no debounce / disabled state)
- out-of-order responses (last resolved wins, not last requested)

## Data Integrity
- missing transactions on multi-write sequences
- missing unique constraints when business logic assumes uniqueness
- cascade behavior missing — orphaned children or over-broad deletes
- trusting client data without server-side validation
- type mismatches across boundaries (string vs number IDs, date formats, enums)
- silent truncation (string > column max, number > column max)

## DRY & Maintainability
- duplicate logic (copy-paste with minor variation)
- functions doing too much (validation + logic + persistence + response)
- tight coupling to another module's internals
- magic values without named constants
- inconsistent patterns for the same concern
- dead code (unused imports, unreachable branches, commented-out)
- naming mismatches (`isActive` that's actually `isNotDeleted`)
- side-effect names (`getUser` that also sends email)
- missing units in constants (`CACHE_DURATION` vs `CACHE_DURATION_MS`)
- misleading booleans (no is/has/should prefix, double negation)
- abbreviation soup (`usrMgr`, `procHndlr`) outside universal acronyms

## Memory & Resource Leaks
- `addEventListener` without `removeEventListener`
- `setInterval`/`setTimeout` without clear on cleanup
- subscriptions (WS, Observable, EventEmitter) outliving owner
- `useEffect` side-effect with no cleanup return
- growing collections (Maps, caches) with no eviction
- DB connections / file handles / streams not closed on error

## API Contract & Integration
- request/response shape mismatch (FE expects fields BE doesn't return)
- missing error handling on fetch/axios
- inconsistent response shapes across routes
- missing loading/error states in components
- hardcoded URLs instead of config

## Overengineering
- abstractions with one consumer
- premature generalization for hypothetical future needs
- framework-within-a-framework (custom state/routing duplicating the framework's)
- 3-layer indirection where 1 layer would read clearer

## Framework quick-hits (load `framework-pitfalls.md` when matched)
- **Next.js / React**: missing `'use client'`, hydration mismatch, missing `key`, useEffect deps, Suspense boundary, metadata conflicts, `{number && <JSX>}` rendering 0, `params` not awaited (Next 16), named data exports from `'use client'` files used by server components
- **Prisma**: missing `.select()`, missing transaction, unbounded `findMany`, NULL in unique indexes, `update` vs `updateMany`, `create({ data: req.body })` mass-assign, lazy Prisma singleton (Prisma 7 / Next.js)
- **Go**: deferred cleanup after error check, `:=` err shadowing, goroutine leaks, nil interface trap, unsigned underflow, slice append mutation
- **TS/Node**: non-null `!` hiding nullable, `any` spread, `process.env.X` at module eval, top-level await in CJS, circular imports, `Buffer` in edge runtime
- **Service Workers**: multiple `message` handlers, `clients.claim()` without `skipWaiting()`, cache name collisions, network-first hang
- **NextAuth v5**: `pkce` behind proxy, `AUTH_SECRET` vs `NEXTAUTH_SECRET`, JWT session.user.id, auto-admin at registration
- **Stripe**: unverified webhook signature, missing idempotency keys, succeeded-without-intent-check
- **SEO**: missing `generateMetadata`, hardcoded URLs in JSON-LD, SVG OG images, un-noindexed auth pages

---

## Silent Failures (highest-priority sub-pass in Error Handling)

Patterns that run silently and corrupt state without throwing:

- **Swallowed catch returning empty/null** — `.catch(() => [])` or `.catch(() => null)` masks the real failure; caller gets wrong data
- **Missing `await` on DB/network write** — call fires but response/error never observed; stack trace points to wrong frame
- **DB/network call without timeout** — hangs indefinitely under load; no error, no response, just a frozen request
- **Multi-write without transaction** — partial success persists when second write fails; data in invalid state with no error surfaced
- **Error caught in layer 2, logged, not re-thrown** — layer 3 thinks operation succeeded; observable symptom is stale data days later

Flag these at HIGH if in Tier-1 code (auth, payments, mutations) — silent failures in those paths equal data loss.

---

## AI-Generated Code Priorities

When reviewing a diff primarily authored by an AI model (or suspected of it), shift emphasis to:

1. **Behavioral regressions** — AI often "fixes" edge cases that were intentional. Verify diff against test coverage and any spec comments.
2. **Security trust-boundary assumptions** — AI frequently assumes inputs are already validated. Check every layer boundary for missing validation, especially when the diff adds new callers.
3. **Hidden coupling / architecture drift** — AI adds the shortest path, which often bypasses established abstractions. Grep for direct cross-module access that should go through an interface.
4. **Unnecessary complexity** — AI pads for robustness with fallbacks, retries, and defaults that add future maintenance cost without adding safety. Flag any logic >10 lines that could be 3.

These four priorities differ from human-code review priorities (which assume intentional design decisions). AI-generated code assumes shortcuts; review accordingly.

---

## False-Positive Skip List (never flag without deeper investigation)

| Pattern | Why it looks wrong | Why it's usually OK | How to distinguish real bug |
|---|---|---|---|
| N+1 in DataLoader context | Loop of DB calls | DataLoader batches them | Check if calls go through DataLoader or direct |
| `Math.random()` | Non-deterministic | Only a bug in crypto/security paths | Flag ONLY if used for tokens, IDs, or security decisions |
| Magic numbers (3600, 86400, 255, 65535) | Looks like dead value | Well-known constants (seconds/hour, max byte, etc.) | Drop if it's a universal constant; flag if domain-specific |
| Fire-and-forget logging call | Uncaught async | Logging is best-effort by design | Only flag if the value being logged is critical and loss is unacceptable |
| Empty `catch` with comment | Swallowed error | Intentional best-effort with documented reason | Drop if comment explains; flag if comment is absent |

---

## Plan-Vs-Reality Gaps (load `~/.claude/memory/feedback_plan_vs_reality_gaps.md` for full reasoning)

When reviewing a plan's implementation (or any recent diff touching these areas), emit HIGH findings for:

- **PLN-GAP-API**: component / library API used without evidence the installed source was read (accordion props, JWT augmentation, etc. assumed from memory)
- **PLN-GAP-BUILD**: Next.js server page verified with `tsc` only, not `yarn build` (Prisma eager init, client/server boundary, Turbopack NFT invisible to tsc)
- **PLN-GAP-DIST**: user-generated artifact without documented share mechanism / access control / URL structure
- **PLN-GAP-DEPLOY**: missing deploy-readiness check — migrations committed, CSP allows CDN scripts, assets exist, env vars documented, computed CSS values checked
- **PLN-GAP-CSS**: custom theme colors not verified via `getComputedStyle` after framework init (shadcn's `@theme inline` silently overrides)
