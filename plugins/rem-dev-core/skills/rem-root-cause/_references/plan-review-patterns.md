# Plan Review Bug Patterns

> Reference catalogue loaded by rem-review-plan when reviewing plans for bug-introduction risk.
> Also consumable by rem-review-code on the implemented diff.
> Each pattern has a concrete signature (not "be careful with X").

---

## Common Bug Patterns

### Off-by-one
- Pagination: `skip = page * perPage` vs `skip = (page - 1) * perPage`
- Array indexing: `arr[arr.length]` (should be `arr.length - 1`)
- String slicing: inclusive vs exclusive end bounds
- Loop bounds: `< n` vs `<= n`

### Null safety
- Missing optional chaining: `user.profile.name` when `profile` can be `null`
- Nullish coalescing vs OR: `x || default` coerces 0/"" to default; `x ?? default` doesn't
- Missing nil/nullable checks in Go / Swift / Kotlin
- TS: `!` non-null assertion used when value can genuinely be null at runtime

### Async pitfalls
- Missing `await` (promise fires but caller proceeds)
- Unhandled promise rejections (no `.catch()` or try/catch)
- Stale closures in `useEffect` / `useCallback` without correct deps
- `Promise.all` where one rejection cancels all; should it be `Promise.allSettled`?

### State bugs
- Stale state reads (React: reading `state` inside setTimeout fired from old closure)
- Missing reactivity triggers (mutating object in place, reference unchanged)
- Race between reads and writes (fetch A, fetch B, whichever resolves last wins)
- State updates on unmounted components

### Type coercion
- String IDs vs number IDs (`'1' === 1` is false in JS; `'1' == 1` is true)
- Implicit boolean conversion (`if (0)` vs `if (null)` — different meanings)
- `{number && <JSX>}` renders `0` in React (use `!!number && ...` or `number > 0 && ...`)

### Timing bugs
- Rendering before data loads (missing loading/Suspense)
- Hydration mismatches (`Date.now()`, `Math.random()`, `window.*` in render)
- Initialization order (module A reads config that module B hasn't set yet)
- Debounce/throttle missing on frequent events

### Memory leaks
- Event listeners not removed on unmount
- Timers (`setInterval`, `setTimeout`) not cleared
- Subscriptions (WebSocket, SSE, observable) not unsubscribed
- Circular refs holding large objects

---

## Security Bugs

### Injection vectors
- SQL: raw concatenation instead of parameterized queries
- XSS: `dangerouslySetInnerHTML` with user input; `v-html` in Vue; `innerHTML` in vanilla
- Command injection: `exec(userInput)` or template-interpolating into shell commands
- Path traversal: user-supplied filenames not normalized; `../../../etc/passwd`

### Missing input validation
- At system boundaries (API, CLI, form submission) — validate with Zod/equivalent
- Length limits on strings going to DB columns
- Numeric bounds (negative values, overflow)
- Enum values (accept only known set)

### Auth/authz bypass
- Missing `requireAuth()` / session check on a new endpoint
- IDOR: passing user-supplied ID to a query without verifying ownership
- Privilege escalation: role field accepted from request body
- Session fixation, CSRF missing token / Origin check

### Mass assignment
- `db.user.create({ data: req.body })` — user can set `role: 'ADMIN'`
- Always whitelist fields explicitly: `{ email: req.body.email, name: req.body.name }`

### Sensitive data exposure
- In responses (accidentally returning `passwordHash`, internal IDs, raw tokens)
- In logs (request bodies logged verbatim, tokens in URLs)
- In error messages (stack traces to client, SQL errors revealing schema)

---

## Data Integrity Bugs

- Operations that span multiple writes should be transactional — but aren't
- Read-modify-write without locks (TOCTOU: check-then-act race)
- Cascade deletes removing more than expected (FK `ON DELETE CASCADE` on shared entity)
- Schema migrations that silently drop columns or change types without data preservation
- Seed / upsert logic that overwrites admin-set fields (see a production project's rule: never overwrite `thumbnailUrl`, `screenshotUrls`, etc.)
- `deleteMany` + `createMany` on junction tables wiping manual assignments — use `createMany({ skipDuplicates: true })` instead

---

## Idempotency & Retry

- Webhook handlers without idempotency keys — duplicate events cause double-effects
- Retry logic without exponential backoff — thundering herd
- Retry on non-idempotent operations (POST that creates) — duplicates
- Missing "already processed" check in queue consumers

---

## Concurrency

- Race conditions in counter increments (use atomic ops or locks)
- Pool exhaustion (too many parallel DB queries — batch in chunks of 6)
- Deadlocks from acquiring locks in different orders across transactions
- Goroutine / task leaks (no cancellation context)

---

## Performance

- N+1 queries: loop of individual fetches instead of batch `findMany({ where: { id: { in: [...] } } })`
- Unbounded `findMany` with no `take` limit
- Missing indexes for new query patterns
- `select: *` over-fetching — especially on detail pages
- Blocking operations in hot paths (sync file I/O in HTTP handler)
- Missing caching where appropriate (repeated computation in a loop)
- Large bundle impact from new client-side dependencies
