# Framework-Specific Pitfalls

> Reference catalogue loaded by rem-review-plan and rem-review-code when the plan/diff touches these stacks.
> Expand with project-specific learnings from `learnings.md` — the patterns below are cross-project.

---

## Next.js / React

### Server/client boundary
- `'use client'` missing on a component that uses hooks, state, or browser APIs → runtime error
- Hooks in a server component → build error
- DB queries in a client component → client fetches secrets / leaks credentials
- Named data exports (arrays, objects) from a `'use client'` file used by a server component → silently unavailable at prerender, crashes with `TypeError: X.map is not a function`

### Hydration mismatches
- `Date.now()`, `Math.random()`, `new Date()` in render body
- `window` / `document` / `localStorage` checks during render
- `suppressHydrationWarning` added without understanding the mismatch
- `useState(() => localStorage.getItem(...))` — runs on server during SSR

### useEffect pitfalls
- Missing deps → stale closures
- Extra deps (e.g., object literals) → infinite re-render loops
- Fetch in useEffect without cleanup → race conditions when props change
- `useEffect` with no deps array → fires every render
- `useEffect` setting state unconditionally → infinite loop

### Async Suspense / loading
- Missing `loading.tsx` or `<Suspense>` boundary around async server component → blocking render
- Root `loading.tsx` causes massive CLS — scope to nested routes only

### ISR / caching
- `revalidatePath` does NOT bust `unstable_cache` — need `revalidateTag` with matching tag name
- `revalidateTag` in Next.js 16 requires `{ expire: N }` 2nd arg
- Pages using `searchParams` are auto-dynamic in Next.js 16 — `export const revalidate` is dead config
- `generateStaticParams` returning `[]` is fine for dynamic routes — but on `force-dynamic` pages it must not exist at all

### NextResponse.rewrite + Cloudflare (cache poisoning — CRITICAL) (2026-04-19)
When plan uses `NextResponse.rewrite()` in middleware AND the client-visible path is cached by Cloudflare:

**What breaks**: CF's cache key is the CLIENT URL, not the rewrite target. The rewrite target's response headers (including `Cloudflare-CDN-Cache-Control: private, no-store`) govern only the `/api/md/*` (or wherever the rewrite goes) cache entry — they do NOT prevent CF from caching under the original client URL. Whichever `Accept`-variant arrives FIRST at a cold PoP after deploy gets baked into the client-URL cache entry and is served to ALL subsequent requests regardless of their Accept header.

**Production proof**: `curl /api/md/site/example` direct → `cf-cache-status: DYNAMIC` (correctly not cached). Same response body via `/site/example` rewrite → `cf-cache-status: HIT`. Same origin response, two CF decisions = cache key is the client URL.

**Symmetric failure that plan reviews MUST check**:
1. Human-first at cold PoP → HTML cached under client URL → agents get HTML when they ask for markdown (asymmetric risk, usually caught)
2. Agent-first at cold PoP → markdown cached under client URL → **browsers get content-type: text/markdown, page renders as raw `# Heading` text** (symmetric risk, often missed)

**When to flag CRITICAL in plan review**: Plan uses `NextResponse.rewrite` on a path that is (a) cached by Cloudflare OR (b) has `Cloudflare-CDN-Cache-Control` set anywhere in middleware AND (c) is doing content-negotiation-style routing (Accept header, user-agent, cookie value). All three conditions = CRITICAL.

**Required mitigations to present**:
- **(a) Parallel public URLs**: put the alt-representation at its own path (`/md/site/[slug]`), no rewrite, CF caches each path under its own key. Scanner fails same-URL conneg check (`isitagentready.com` stays at Level 2) — acceptable trade.
- **(b) CF Cache Rules in dashboard**: configure CF to vary cache key by the negotiating header. Out-of-band from code; only works if user has CF dashboard access.
- **(c) Abandon same-URL conneg**: honest assessment for most cases — content negotiation is a pattern CDNs don't handle well without explicit config.

**Do NOT attempt** (all proven ineffective):
- `Vary: Accept` on the response — CF drops non-standard Vary values when `Cloudflare-CDN-Cache-Control` is set
- `Cloudflare-CDN-Cache-Control: no-store` on the rewrite target alone — governs the rewrite-target cache entry only, not the client-URL entry
- Query-string markers (`?_fmt=md`) to force cache miss — defeats the purpose of same-URL conneg

**Signal**: Any plan combining `proxy.ts` middleware + routing decisions based on request headers + CDN-cached paths. Recovery cost when this ships is a production hotfix + emergency redeploy + CF purge.

### App Router specifics (Next 16)
- `params` and `searchParams` are Promises — must `await`
- `middleware.ts` replaced by `proxy.ts` — having BOTH causes build error
- `onClick` on a server component is silently stripped at runtime
- `{ number && <JSX> }` renders `0` — use `{ number > 0 && <JSX> }`

---

## Prisma / Database

### Query shape
- Missing `.select()` → over-fetching all columns (performance + leak risk)
- `findMany` without `take` → unbounded result set
- `contains` query is case-sensitive on Postgres → use `mode: 'insensitive'`
- `update` throws P2025 if row missing — use `updateMany` when existence unknown, or catch with `isNotFound(err)`
- `select: *` or `include: *` → unintended data exposure

### Transactions
- Missing transaction on multi-write sequences
- `$transaction([...])` has no timeout (default 5s, fails on large batches) — use interactive `$transaction(async tx => {}, { timeout })`

### Unique indexes
- NULL in unique indexes: MySQL `NULL != NULL` so (null, null, null) pairs don't dedupe — split composite indexes when nulls are common
- `update: {}` in upsert is a silent no-op
- Spreading `undefined` into `create:` → inserts null → crashes `@default` columns

### Migrations
- Empty `prisma/migrations/` directory → `migrate deploy` silently does nothing → tables never created
- `CREATE TYPE` without `DO $$ BEGIN ... EXCEPTION WHEN duplicate_object` → fails on re-run
- `ALTER TABLE ADD COLUMN` without `IF NOT EXISTS` → fails on re-run
- `pg` version mismatch with adapter-pg bundled `pg` → ECONNREFUSED in prod

### Prisma 7 specifics
- `url = env("DATABASE_URL")` in `schema.prisma` is INVALID — use `prisma.config.ts`
- Must use `@prisma/adapter-pg` (or `adapter-mariadb` for MySQL)
- `new PrismaClient()` at module-eval crashes `yarn build` — use lazy Proxy (see a production project `src/lib/prisma.ts`)

---

## Go

- `defer` after error check (defer on nil handle panics)
- Error variable shadowing with `:=` in inner scope (`err :=` creates new var, outer `err` unchanged)
- Goroutine leaks without cancellation context
- Unsigned integer underflow on counter decrement
- `range` over a slice captures the loop variable by reference in closures — copy it or use `range := range`
- Missing `sync.Mutex` protection on shared state
- `nil` interface vs interface holding nil concrete value — `x == nil` differs

---

## TypeScript / Node

- Non-null assertion (`!`) hiding real nullable
- `any` spreading through the codebase, silencing real errors
- `const enum` with `isolatedModules: true` → compile error
- `process.env.X` accessed at module eval → undefined during build if env not set
- Top-level `await` in CJS module → build failure
- Circular imports → undefined exports at runtime
- `Buffer` in edge runtime → not available

---

## Service Workers

- Multiple `message` handlers registered (only last wins)
- `self.clients.claim()` without `skipWaiting()` → new SW never activates on current tab
- Cache name collisions between deploys → stale content served forever
- Network-first fallback with no timeout → hangs on slow networks
- `importScripts` paths relative to SW scope, not caller origin
- Badge / notification count desync when multiple tabs open

---

## Auth.js / NextAuth v5

- `checks: ['pkce']` on Google provider fails behind reverse proxy / CDN — use `checks: ['state']`
- `NEXTAUTH_SECRET` is v4; v5 uses `AUTH_SECRET`
- `getToken()` direct usage is v4 — v5 uses `auth()` from custom lib
- JWT strategy vs database sessions — can't use `session.user.id` on JWT by default, add via callbacks
- `signIn('google', { redirect: false })` does NOT prevent OAuth redirect — only works for `credentials`
- Auto-promoting admin role at registration = privilege escalation (anyone registering with ADMIN_EMAIL gets admin). Promote via signIn callback on existing users only.

---

## Payments (Stripe)

- Webhook without signature verification → forgery
- Missing idempotency keys → double-charges on retry
- Handling succeeded event without checking payment_intent status (could be partial)
- Testing against live keys
- Missing tax calculation where required by jurisdiction
- Refund flow without inventory/credit restoration logic

---

## SEO

- Missing `generateMetadata` on route
- JSON-LD with hardcoded URLs instead of derived from `SITE_URL`
- `images: []` in OG — must fall back to default
- OG image must be PNG/JPEG (SVG rejected by Twitter/X, Facebook, LinkedIn, iMessage)
- Auth pages not noindexed → login forms indexed
- Hreflang missing on internationalized content
