# Audit Lens Catalogue — rem-audit's Fan-Out Map

The mechanics of fan-out + verification live in the shared `fanout-review-protocol.md`. This file is the audit-specific part: **which lenses exist, what each one reads, which catalogue categories it absorbs, and which lenses each mode runs.**

Each finder is one `Task` agent. Its prompt = the Context Packet (from SKILL.md Phase 0) + the lens mandate below + the shared protocol's "liberal finder" generation rule + the required return shape.

**Absolute paths in finder prompts.** Finder Task agents start with a FRESH context and cwd — they cannot resolve relative `...` paths. Every finder prompt that tells the agent to consult the catalogue MUST carry the ABSOLUTE path: `audit-catalogue.md` (same for any other reference file a lens needs).

---

## The lenses

> "Reads" tells the finder to go beyond grep — open the files and reason. Catalogue refs point at `audit-catalogue.md` sections for SIGNALS/VERIFY/FALSE-POSITIVES the lens should still use as a starting net.

### L1 — Injection & input-trust
- **Absorbs**: catalogue §2 (SEC-INJ) — SQLi, XSS, command injection, path traversal, SSRF, prototype pollution, ReDoS, mass assignment.
- **Reads**: traces each untrusted input from boundary (`req.body/query`, WS message, webhook) to sink; checks for validation middleware/schemas on the route.

### L2 — Auth & access control
- **Absorbs**: catalogue §3 (SEC-AUTH) + authorization/IDOR.
- **Reads**: the actual middleware / preHandler / HOC / guard chain on every mutation and sensitive-read route. **The "DELETE route missing `requireAuth`" class lives here** — verify the full chain, not just that *a* guard exists. Checks ownership checks on object access (IDOR), session regeneration on login, token entropy/expiry.

### L3 — Silent-failure & error-handling
- **Absorbs**: catalogue resilience/error sections.
- **Reads** (modeled on the native silent-failure-hunter): every catch/except/Result, fallback, and optional-chain that could hide a failure. Flags empty catches, catch-and-continue without logging, broad catches that swallow unrelated errors, fallbacks to defaults/mocks in production, retries that exhaust silently, and `?.` that skips an operation that should have surfaced an error.

### L4 — Data integrity & concurrency
- **Absorbs**: catalogue data-integrity + concurrency. **Includes the DB-security checklist** (moved here from SKILL.md Phase 2D):

  | Check | Signal | Why |
  |---|---|---|
  | RLS on multi-tenant tables | `pg_tables.rowsecurity = false` | any authed user reads all rows |
  | RLS uses `(SELECT auth.uid())` not bare `auth.uid()` | grep in policies | bare runs per-row; subquery once — 10-100x at scale |
  | Index on RLS policy columns | `\d table` | unindexed policy cols force full scans |
  | PK/FK are `bigint` not `int` | `information_schema.columns` | `int` overflows ~2B rows |
  | `timestamptz` not `timestamp` | `data_type = 'timestamp without time zone'` | breaks DST / multi-region |
  | No OFFSET pagination on large sets | grep `OFFSET` / `.skip()` | scans all prior rows above ~10K |
  | Queue workers use `SKIP LOCKED` | grep job processing | else workers duplicate-process |
  | Consistent lock acquisition order | cross-file grep | inconsistent order deadlocks |

  Flag MEDIUM (Tier-2) / HIGH (Tier-1 auth/payment tables). Skip for SQLite / non-Postgres where these don't apply.
- **Reads**: transaction boundaries — **any handler with 2+ DB writes must be atomic** (the non-atomic purchase/acquisition class); FK-dependent deletes; enum/constant completeness against schema.

### L5 — Correctness & logic (grep-free reader)
- **Absorbs**: catalogue §9 (FRAMEWORK) — **stack-gated**: framework-specific pitfalls (Next 16 `params` Promise, Prisma `update()` on possibly-missing row, Go `defer`/err-shadowing, NextAuth proxy checks, Stripe webhook signatures, SW handler stacking). The finder prompt inlines the framework-pitfalls sections matching the detected stack (from the Context Packet) — these are correctness bugs that happen to have known signatures. Otherwise this lens has no SIGNAL list on purpose.
- **Reads**: opens Tier-1 code and (for FOCUSED/INCREMENTAL) the changed code, and reasons about *logic*: off-by-one, wrong variable, inverted condition, broken invariant, unhandled edge case, state that can't be reached or can't be left. Uses `plan-review-patterns.md` as the mental model. **This is the lens a grep-signal sweep structurally cannot have** — most real logic bugs match no keyword.

### L6 — Type design & API contracts
- **Absorbs**: catalogue API-contracts.
- **Reads** (modeled on the native type-design-analyzer): FE/BE response-shape drift, function-signature vs call-site drift, enum/union completeness (**the "PLANS missing PLUS" class** — a new variant rejected by validation), types that fail to make illegal states unrepresentable, optional fields that should be required.

### L7 — DRY, dead code & structure
- **Absorbs**: catalogue QUAL / DEBT / DRY + the organic-exploration friction signals.
- **Reads**: copy-pasted logic with minor variations (extraction candidates), files >500 lines, shallow modules with large interfaces over thin implementations, code reachable from nowhere (grep all references incl. dynamic-import strings + tests before calling dead).

### L8 — Ops surface
- **Absorbs**: catalogue config, secrets, supply chain, containers, caching, observability, **plus §5 (SEC-HEAD) — security headers & info disclosure**.
- **Reads**: hardcoded secrets, env-var drift vs `.env.example`, dependency risk (spot-check), Dockerfile (only if present), cache-key correctness, log/metric coverage on Tier-1 paths; header/config surfaces — `next.config.js` / `vercel.json` / `nginx.conf` for CSP + `X-Content-Type-Options` + HSTS, error middleware for stack-trace leakage, prod debug flags, source maps deployed.

### L9 — Historical & contextual
- **Absorbs**: the 5 plan-vs-reality gaps (auto-HIGH).
- **Reads** (this is what `git log --oneline -20` alone can't give you): `git blame` on touched/Tier-1 files to spot recently-introduced or recently-reverted patterns; prior PRs that modified these files **and the review comments on them** (a reviewer already flagged this once); inline code comments that the current code contradicts. Cheap and high-yield, especially on a diff.

### L10 — Cross-file data-flow & consistency
- **Absorbs**: the cross-cutting analysis that blind single-lens finders structurally miss.
- **Reads across files/layers** (explicitly licensed to follow the seam): input validated in A re-used unvalidated in B; error thrown in layer 1 caught-and-dropped in layer 2; auth at the route bypassed by a direct function call; type transformed in step 1 but step 3 expects the original; the same concept implemented inconsistently across similar files. Overlaps Stage 2's synthesis pass — run as a finder in DEEP, fold into synthesis otherwise.

### L11 — Plan conformance (PLAN-AWARE only)
- **Absorbs**: plan-vs-code conformance per `audit-output-spec.md` § 3.
- **Reads**: File Map vs files actually touched, Acceptance Criteria coverage, per-task Verify evidence, Non-Goals not violated.
- **Diff-confirm completion claims (phantom-completion check)**: a checked-off task or a "done" status line is a *claim*, not proof. Confirm each task the plan marks complete against `git log --oneline` / `git diff` for the files in its File Map — a task marked done with no matching commit or diff is a **phantom completion** → auto-HIGH `AUD-PLN-GAP`. Trust the diff, not the checkbox. (Lesson adapted from the agent-army phantom-completion check, 2026-06-11.)

### L12 — Frontend correctness & a11y (UI-gated)
- **Absorbs**: catalogue §20 (A11Y) + the correctness slice of §8 (QUAL-FE) outside the Tier-1 paths L5 covers — hydration mismatches (`Date.now()` / `Math.random()` / `typeof window` in render), `{number && <JSX>}` rendering `0`, stale closures, missing hook deps (only where the ESLint rule is disabled), unhandled loading/error states, missing error boundaries, FE/BE response-shape drift not already caught by L6.
- **Reads**: 2-3 user-facing pages completely (landmarks, heading hierarchy, alt text, icon-only buttons, focus management); component data-flow for `undefined` vs `null` vs `[]` handling. Checks whether a design-system primitive (Radix / shadcn / Headless UI) already handles focus/ARIA before flagging.

---

## Mode → lens routing

| Mode | Lenses (finders) | Verification | Codex | Cross-lens synthesis |
|---|---|---|---|---|
| QUICK | L1, L2, L3, L5 | 1 batched | no | skip |
| STANDARD | L1-L9 + L12 (stack-gated), L10 folded into synthesis | parallel batches of ~5-8 candidates | no | yes |
| DEEP | ALL incl. L10 as a finder | per-candidate | yes (extra finder) | yes |
| FOCUSED | lenses matching changed file types + always L9 + L10 | 1 batched | no | yes |
| INCREMENTAL | FOCUSED, scoped to the diff | 1 batched | no | yes |
| PLAN-AWARE | STANDARD + L11 | parallel batches of ~5-8 candidates | no | yes |

**Stack gating** (drop the lens, don't run an empty finder):
- L4 DB checklist → only if a Postgres-family DB is detected.
- L5 framework-pitfalls slice → only inline the framework-pitfalls.md sections matching the detected stack (no framework → pure logic lens).
- L8 container slice → only if a Dockerfile/compose exists.
- L1/L2/L3/L5/L7/L9/L10 → always applicable.
- L6 → only if typed language / API surface exists.
- L12 → only if user-facing UI exists (JSX / Vue / Svelte components, app/ or pages/).

Pipeline health (build/test/lint) is run by the orchestrator directly (SKILL.md Phase 1), not a finder — it's a command, not a reasoning task.
