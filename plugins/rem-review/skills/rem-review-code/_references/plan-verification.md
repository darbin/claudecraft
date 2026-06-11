# Plan Verification — Rules, Evidence, Worked Example

> Loaded by rem-review-code in Plan Verification Mode. Covers commit matching, verify-evidence rules per `Kind`, and a worked example showing the full flow.

---

## Commit Matching

A plan task's `Commit:` field is a *template*, not a literal. Match in priority order:

1. **Scope match** — extract the `type(scope)` prefix from the task's `Commit:` and look for any real commit whose message starts with the same `type(scope)`. Body may differ.
2. **Trailer match** — `git log --format='%H %s%n%b'` then grep for `Plan-ref: <plan-path>#T<N>` in the commit body.
3. **File-set match** — a commit that touches ≥80% of the task's File Map entries and no non-plan files is a probable match. Flag as `CR-PLAN-COMMIT` **LOW** (not MEDIUM) because the intent is clear even if the message drifted.
4. No match after (1)–(3) → `CR-PLAN-COMMIT` **MEDIUM**.

Do NOT require exact `Commit:` string equality. The executor may legitimately tighten or reword a message — only the `type(scope)` contract is binding.

---

## Verify Evidence — Per `Kind`

What counts as proof a task's `Verify` actually ran. Kinds come from `plan-contract.md`.

| Kind | Evidence | If missing |
|---|---|---|
| `test` | RED→GREEN in the test file's git history (commit N adds failing test, commit N+1 implements) OR rem-execute log line `RED: <test> — FAIL ✓`. | `CR-PLAN-TDD-RED` **HIGH** |
| `migration` | Commit contains the migration file AND Verify command output appended to plan's Notes, OR a `verify-migration.sql` dry-run log in repo. | `CR-PLAN-VERIFY` **HIGH** |
| `config` | Typecheck passed post-change (CI log or rem-verify section). Grep for stale refs to the old value — any remaining → `CR-PLAN-VERIFY` HIGH. | `CR-PLAN-VERIFY` **MEDIUM** |
| `ui-visual` | Screenshot attached to plan / linked in commit body / captured in session. | `CR-PLAN-VERIFY` **MEDIUM** — note "manual verification claimed but no artifact" |
| `browser-api` | Manual-steps log in plan's Notes OR integration-harness test output. | `CR-PLAN-VERIFY` **MEDIUM** (not HIGH — manual verification legitimately lacks written evidence; flag only if the plan also lacks a Notes entry) |
| `infra` | Exit code 0 from the explicit verify command, captured in CI or rem-verify output. | `CR-PLAN-VERIFY` **HIGH** |
| `refactor` | Full test suite passed after the refactor commit (rem-verify output). | `CR-PLAN-VERIFY` **MEDIUM** |
| `docs` | Link-check / build passed. | `CR-PLAN-VERIFY` **LOW** |

If rem-verify was not run during this session at all, emit `CR-PLAN-VERIFY-SKIPPED` **HIGH** and recommend running it before any downstream findings are trusted. The review cannot substitute for rem-verify.

---

## TDD Drift Detection

`Kind: test` tasks require RED→GREEN. Post-hoc detection:

- **Strong signal (HIGH)** — commit that adds a test file also contains implementation in the same diff. No separate RED commit.
- **Weak signal (MEDIUM)** — test exists but git log shows it was committed after the implementation commit (implementation came first, then test retrofitted).
- **Confirming signal (HIGH)** — plan has 3+ `Kind: test` tasks but no commit shows a RED state (test-then-implement separation). Emit `CR-PLAN-TDD-DRIFT` once, not per task.

Do NOT emit TDD-DRIFT findings without access to the rem-execute log OR commit-level separation evidence. Guessing that "tests passed on first run" from the current repo state is unreliable — if you can't prove it, don't claim it.

---

## Worked Example

### Plan excerpt

```markdown
# Plan: Add password-reset flow
Status: Ready for merge

## Goal
Let users reset password via emailed token.

## Non-Goals
- Not adding SSO
- Not changing session timeout

## File Map
| File | Action |
|---|---|
| src/auth/reset.ts | new |
| src/auth/reset.test.ts | new |
| prisma/migrations/20260417_add_reset_token.sql | new |
| src/routes/api/auth/reset/route.ts | new |

## Tasks
### Task 1: Add reset_token column
Kind: migration · Risk: medium · Reversibility: reversible
Verify: run migration locally, grep for old schema references, dry-run rollback SQL
Commit: `feat(db): add password reset token column`

### Task 2: Write reset-flow unit tests
Kind: test · Risk: low · Reversibility: reversible
Test name: "issues token when email matches; 404 otherwise"
RED: run `yarn test reset` — FAIL "reset is not defined"
GREEN: run `yarn test reset` — PASS
Commit: `test(auth): add password reset flow tests`

### Task 3: Implement reset service
Kind: refactor · Risk: medium · Reversibility: reversible
Verify: `yarn test` all passes
Commit: `feat(auth): implement password reset`

### Task 4: Wire API route
Kind: infra · Risk: high · Reversibility: reversible
Verify: `yarn build && curl -X POST /api/auth/reset`
Commit: `feat(api): expose password reset endpoint`
```

### Observed git log

```
abc123 feat(api): add password reset endpoint + rate limit
def456 feat(auth): implement password reset service
ghi789 test(auth): password reset tests
jkl012 feat(db): add password reset token column + index
mno345 chore: tweak prettier config
```

### Review output (abbreviated)

```markdown
## Code Review - Mode: Plan Verification
Plan: plans/2026-04-17-password-reset.md · Confidence: HIGH
Findings: 0 critical · 3 high · 1 medium · 1 low (2 dropped)

### Plan Verification
- Tasks implemented vs claimed: 4/4 - commits match by type(scope)
- File Map ↔ diff: 4/4 planned touched · 0 planned-not-touched · 0 out-of-plan
- Acceptance Criteria met: inferred from tests (Task 2 RED→GREEN present in git log: ghi789 → def456)
- Non-Goals respected: ✓ no SSO, session timeout untouched
- TDD discipline: RED evidence present (ghi789 adds failing test before def456 implements) ✓
- Plan-vs-reality gap hits: none
- Positive anchors: Task 2's RED→GREEN cycle visible in git history ✓; Task 4 title tightened from plan ("+ rate limit") - scope addition worth flagging

### Critical + High Findings

| ID | Sev | Cat | File:Line | Issue |
|---|---|---|---|---|
| CR-PLAN-DRIFT-001 | HIGH | Scope-Drift | src/routes/api/auth/reset/route.ts | Task 4 commit abc123 added rate-limiting middleware not in the plan's File Map or Task description. In-scope-adjacent but undisclosed. Flag for user decision: accept or split into a separate commit. |
| CR-001 | HIGH | Security | src/auth/reset.ts:42 | Reset token generated via `Math.random()` - not cryptographically secure. Attacker can predict tokens from one observed sample. Fix: `crypto.randomBytes(32).toString('hex')`. Fix risk: Safe. |
| CR-002 | HIGH | DataIntegrity | src/auth/reset.ts:67 | Token lookup not indexed. `prisma/migrations/20260417_add_reset_token.sql` adds the column but no index. Every reset request does a full table scan. Fix: add `@index([resetToken])` to the Prisma schema + new migration. Fix risk: Low. |
| CR-003 | MEDIUM | API | src/routes/api/auth/reset/route.ts:15 | Endpoint returns different response shapes for "email not found" vs "email found" - enables email enumeration attack. Fix: return identical 200 response in both cases; send email only if account exists. Fix risk: Safe. |

### Findings NOT Reported
- `reset.ts:28` bare `throw new Error()` - learnings.md says this project intentionally throws plain Errors because a central middleware normalizes them. Dropped.
- `reset.test.ts` uses `.only` on one test - would be caught by ESLint `jest/no-focused-tests`. Dropped (linter's job).

### Completion Status
DONE_WITH_CONCERNS - CR-001 and CR-002 block merge. CR-PLAN-DRIFT-001 needs user judgment on whether to accept the undocumented rate-limit addition or require it moved to a separate commit.
```

### What this example demonstrates

1. **Commit matching worked via `type(scope)`** — `feat(api)` / `feat(auth)` / `test(auth)` / `feat(db)` all matched despite body-text drift.
2. **TDD discipline verified from commit order** — the `test(auth)` commit (ghi789) lands BEFORE the `feat(auth)` implementation commit (def456). That's observable proof of RED→GREEN.
3. **Scope-drift caught** — "rate limit" was in the commit message but not the plan. The review flags it without blocking; user decides.
4. **Plan-conformance findings come FIRST** (Rule 2), followed by standard code-quality findings in severity order.
5. **Positive anchors surface what's right** — prevents the review feeling like a hit-list.
6. **DO NOT FLAG list respected** — the `throw new Error()` would be flagged in most reviews; here it's dropped with the explicit reason from learnings.md.
7. **Linter's job not duplicated** — `.only` in a test gets dropped, not reported.
