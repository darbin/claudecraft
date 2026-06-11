# Plan Contract

> Shared schema and format definition for implementation plans.
> Referenced by: rem-plan (produces), rem-review-plan (validates), rem-execute (parses), rem-verify (cross-checks per-task Verify), rem-branch (writes final Status).
> Related references: `tdd-discipline.md` (RED/GREEN cycle for `Kind: test` tasks), `plan-review-patterns.md` (bug/security patterns rem-review-plan and rem-review-code both consume), `framework-pitfalls.md` (Next.js/Prisma/Go/etc pitfalls loaded when stack matches), `~/.claude/memory/feedback_plan_vs_reality_gaps.md` (6 documented failure modes rem-plan defends against and rem-review-plan emits PLN-GAP-* findings for).
> One source of truth — do not duplicate the plan format in individual skills.

---

## Required Sections

A well-formed plan MUST contain these sections, in order:

1. `# Plan: [title]` — H1 title
2. Header metadata block (blockquote lines: generator, date, status, review-rounds)
3. `## Goal` — 1-2 sentence outcome
4. `## Non-Goals / Out of Scope` — explicit bounds (what this plan will NOT do)
5. `## Riskiest Assumption` — the one assumption that, if wrong, breaks the plan
6. `## Prior Art & Existing Capabilities` — what already exists in the codebase/config/admin that touches this concern, and why it doesn't satisfy the need (or why it does, making this plan unnecessary). MUST declare plan type and which searches were run:
   ```
   Plan type: new-capability | behavior-change | config-toggle | revival | refactor | bug-fix | migration | other
   Searches run: admin-panel, feature-flags, utilities, similar-features  (omit refactors if type=refactor)
   Searches skipped: deprecated-impls (reason: new surface), git-history (reason: new domain)
   ```
   rem-review-plan verifies this declaration in Phase 2.0 — plans claiming `refactor` that add new files will be flagged.
7. `## Acceptance Criteria` — Given/When/Then or checkbox list
8. `## Architecture Impact` — new / modified / deleted / dependent-no-change files
9. `## Conventions Applied` — CLAUDE.md rules + learnings that shape this plan
10. `## Complexity Check` — justification table for new files/deps/patterns (write "No complexity deviations" if none)
11. `## Rollback & Reversibility` — per-phase rollback steps; whether changes are reversible/one-way/destructive
12. `## File Map` — table: File / Action / What Changes
13. `## Tasks` — numbered tasks following the task template below
14. `## Parallel Execution Map` — required IF any `[P]` markers exist
15. `## Estimate` — tasks count, time range, risk areas

Sections 4 (Non-Goals), 5 (Riskiest Assumption), 6 (Prior Art), and 11 (Rollback) are the non-obvious ones. They prevent the four most common plan failure modes:
- Scope creep at execution time (Non-Goals)
- Overconfident plans that break on the first surprise (Riskiest Assumption)
- Proposing new code for needs already met by existing levers (Prior Art)
- No recovery path when something goes wrong mid-plan (Rollback)

---

## Task Template

Every task MUST include these fields:

```markdown
### Task N: [Title — reads as a specification]
**File**: path/to/file (or list)
**Kind**: [test | migration | config | ui-visual | browser-api | infra | refactor | docs]
**Risk**: low | medium | high
**Reversibility**: reversible | one-way | destructive
**Delegate**: claude | codex | either
**Do**: [specific change — what to add/modify, which function, what logic]
**Why**: [1 line — the reason this specific task exists. Anchors intent when plan is consumed later.]
**Verify**: [verification primitive — see table below; must match the Kind]
**Commit**: `type(scope): [description of behavior changed]`
```

Additional fields when Kind is `test` (full TDD cycle):

```markdown
**Test file**: path/to/file.test.ts
**Test name**: "[reads as spec, e.g., 'returns 404 when user not found']"
**RED**: Run: `[exact test command]`. Expected: FAIL — "[expected failure reason]"
**GREEN**: Run: `[exact test command]`. Expected: PASS
```

`Kind: test` tasks MUST follow `tdd-discipline.md`'s non-negotiable rules: test written BEFORE implementation, test actually fails, no more than 3 tests passing on first run (signal that you're writing tests after code). rem-plan rejects test-kind tasks missing these fields; rem-execute rejects them if RED was never demonstrated.

---

## Verification Primitives by Kind

| Kind | Verification primitive | Notes |
|---|---|---|
| `test` | unit/integration test via RED → GREEN | Full TDD cycle. Use when behavior is deterministic and testable. |
| `migration` | forward + reverse SQL dry-run; row-count/shape diff before & after | Idempotency and reversibility matter more than tests. |
| `config` | typecheck + grep for stale references to old value | No behavior to test. |
| `ui-visual` | Playwright screenshot OR manual dev-server check with explicit "look for X" | Subjective — must specify what to look for. |
| `browser-api` | manual dev-server verification with explicit steps OR integration harness | SW, `beforeinstallprompt`, clipboard, notifications, etc. |
| `infra` | exit code of an explicit verify command | `yarn types`, `yarn build`, `docker build`, etc. |
| `refactor` | full test suite passes (behavior-preserving) | No new tests required IF existing coverage is adequate. |
| `docs` | build/link-check passes | Content is itself the deliverable. |

A task whose `Kind` doesn't match its `Verify` is a planning error. `**Kind**: config` with `**Verify**: RED/GREEN` is wrong — config changes have no RED.

---

## Status States

Status is the single source of truth for where a plan stands. Each transition is written by a specific skill — never manually edit except to mark `Abandoned`:

| Status | Written by | Trigger |
|---|---|---|
| `Draft` | rem-plan | Plan just generated |
| `In Review (round N)` | rem-review-plan | Review round started |
| `Needs Fixes` | rem-review-plan | Round produced CRITICAL/HIGH findings |
| `Needs Rethink` | rem-review-plan | Premise is wrong — route to rem-challenge/solve |
| `Approved` | rem-review-plan | No CRITICAL/HIGH issues remain |
| `Executing` | rem-execute | Worktree created, baseline tests passing |
| `Ready for merge` | rem-execute | All tasks complete, rem-verify passed |
| `PR Open` | rem-branch | PR pushed |
| `Deployed` | rem-branch | Merged to main |
| `Abandoned` | human | Plan intentionally dropped (document why) |

Status transitions are APPENDED to the header block, never overwritten. Preserving history lets future readers (and future agents) understand what the plan went through:

```
> Status: Approved
> Review-rounds: 2
> Round 1: 5 HIGH fixed (PLN-003, PLN-007, PLN-011, PLN-012, PLN-015)
> Round 2: 1 MEDIUM fixed (PLN-019)
> Last-reviewed: 2026-04-16
> Status: Executing
> Executing-started: 2026-04-17 14:30
> Status: Ready for merge
> Execution-completed: 2026-04-17 16:10
```

---

## Parallel Execution Markers

Tasks marked `[P-A]`, `[P-B]`, `[P-C]` can run concurrently IF AND ONLY IF:
- They touch ZERO overlapping files
- They have no shared state (neither modifies a module the other imports)
- Neither depends on the other's output

Tasks WITHOUT a `[P-x]` marker are strictly sequential.

A plan using any `[P]` markers MUST include a Parallel Execution Map showing batch boundaries, dependencies, and a post-batch integration verification step:

```markdown
## Parallel Execution Map
| Batch | Tasks | Can Start After | Integration Verify |
|-------|-------|----------------|--------------------|
| Sequential | T1-T4 | (start) | — |
| Parallel A | T5-T6 | T4 | — |
| Parallel B | T7-T8 | T4 | — |
| Sync | T9 | T5-T8 all done | `yarn types && yarn test` |
```

---

## Structural Validation (for rem-review-plan)

rem-review-plan should emit findings for missing structural elements:

| Missing element | Severity | Notes |
|---|---|---|
| Non-Goals section | MEDIUM | Scope bounds prevent creep |
| Riskiest Assumption | MEDIUM | Without it, confidence is unexamined |
| Prior Art & Existing Capabilities | HIGH | Most common plan failure: duplicating existing work |
| Rollback & Reversibility | HIGH | No recovery plan if execution fails |
| Per-task Kind | HIGH | Without Kind, verification can't be audited |
| Per-task Risk/Reversibility | MEDIUM | Drives execute-time review rigor |
| Per-task Why | LOW | Helpful for future readers but not load-bearing |
| Complexity Check (when plan adds new files/deps/patterns) | CRITICAL | Unjustified complexity |
| Parallel Execution Map (when `[P]` markers present) | HIGH | Unsafe parallel dispatch without it |

---

## Non-Plan Alternatives (When rem-plan Is Wrong)

A plan is the wrong artifact when:
- The change is <10 lines in one file with no behavioral shift → just make the edit
- The need is already met by an existing admin toggle / feature flag / config → change the setting; no plan
- The problem is understood but the solution requires open-ended investigation → use `rem-solve` or `rem-research` first
- The bug's root cause is unclear → use `rem-root-cause` first, then plan the fix
- The approach may be fundamentally wrong → use `rem-challenge` first to stress-test premises
- The codebase area is unfamiliar → use `rem-audit` or `rem-onboard` first

rem-plan Phase 0.4 enforces this decision.
