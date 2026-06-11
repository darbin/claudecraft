# Structural Conformance Checks (Phase 2.5)

> Loaded from SKILL.md Phase 2.5. Validates the plan against `plan-contract.md` — the shared contract that rem-plan produces and rem-execute consumes.
>
> Missing structure = findings. These are mechanical checks, not judgment calls.

---

## What to check

Every plan must have the sections below. Missing OR mismatched sections emit findings.

| Required section | Missing → Severity | Finding template |
|------------------|-------------------|------------------|
| **Goal** | CRITICAL | `PLN-STRUCT-NNN`: Goal section missing. Plan has no stated outcome to verify against. |
| **Non-Goals / Out of Scope** | MEDIUM | `PLN-STRUCT-NNN`: Non-Goals section missing. Scope bounds prevent creep during execution. |
| **Riskiest Assumption** | MEDIUM | `PLN-STRUCT-NNN`: Riskiest Assumption missing. Plan's load-bearing premise is not named. |
| **Prior Art & Existing Capabilities** | HIGH | `PLN-STRUCT-NNN`: Prior Art section missing. Plan did not audit existing levers — greenfield fallacy risk. |
| **Plan Type declaration** | MEDIUM | `PLN-STRUCT-NNN`: Plan type (new-capability / behavior-change / etc.) not declared. Affects review rigor downstream. |
| **Acceptance Criteria** | HIGH | `PLN-STRUCT-NNN`: Acceptance Criteria missing. No observable success definition. |
| **Architecture Impact** (new/modified/deleted files) | MEDIUM | `PLN-STRUCT-NNN`: Architecture Impact section missing. Blast radius not enumerated. |
| **Rollback & Reversibility** | HIGH | `PLN-STRUCT-NNN`: Rollback section missing. No recovery path if execution fails mid-plan. |
| **File Map** | HIGH | `PLN-STRUCT-NNN`: File Map missing. rem-execute cannot plan task-level verification without it. |
| **Complexity Check** (when plan adds new files/deps/patterns) | CRITICAL | `PLN-STRUCT-NNN`: Plan introduces new files/dependencies without Complexity Check justification. |
| **Per-task `Kind` field** | HIGH | `PLN-STRUCT-NNN`: Task N has no Kind. Cannot audit verification appropriateness. |
| **Per-task `Verify` matching `Kind`** | HIGH | `PLN-STRUCT-NNN`: Task N has Kind=`<X>` but Verify=`<Y>` — mismatched (see plan-contract §Verification Primitives). |
| **Per-task `Risk` + `Reversibility`** | MEDIUM | `PLN-STRUCT-NNN`: Task N missing Risk/Reversibility fields. rem-execute relies on these for review rigor scaling. |
| **Per-task `Delegate`** | HIGH | `PLN-STRUCT-NNN`: Task N missing Delegate field. rem-execute Phase 0.5 hard-blocks on missing Delegate - an Approved plan without it fails at execute time. The review gate must be a superset of the execute gate. |
| **Per-task `File`** | MEDIUM | `PLN-STRUCT-NNN`: Task N missing File field. Change cannot be scoped or cross-checked against the File Map. |
| **Per-task `Do`** | MEDIUM | `PLN-STRUCT-NNN`: Task N missing Do field. No concrete change specification - the executor must guess intent. |
| **Per-task `Commit:` prefix** | MEDIUM | `PLN-STRUCT-NNN`: Task N missing Commit field. rem-execute uses the `type(scope)` prefix to anchor commits. |
| **Parallel Execution Map** (when `[P]` markers present) | HIGH | `PLN-STRUCT-NNN`: Plan has `[P]` markers but no Parallel Execution Map — unsafe parallel dispatch. |

---

## Verify-Kind mismatches (the single most common structural finding)

rem-plan's task template pairs `Kind` with a verification primitive. Mismatches are planning errors:

| Kind | Acceptable Verify | Unacceptable (would flag) |
|------|-------------------|---------------------------|
| `test` | `yarn test <path>` with RED→GREEN evidence | `yarn build` alone, "manual check", "it should work" |
| `migration` | Forward SQL + reverse SQL + row-count diff | `yarn tsc`, unit test (migrations are rarely unit-testable) |
| `config` | `yarn types` + grep for stale refs | RED/GREEN test (no runtime behavior to assert on) |
| `ui-visual` | Playwright screenshot OR `yarn dev` with "look for X" | `yarn tsc --noEmit` (tsc can't see pixels) |
| `browser-api` | Manual dev-server steps OR integration harness | Unit test in isolation (browser APIs need a browser) |
| `infra` | Exit code 0 from explicit verify command | "assume CI passes" (must be executable locally) |
| `refactor` | Full test suite passes (behavior-preserving) | New unit tests required (refactor is behavior-preserving) |
| `docs` | Build/link-check passes | RED/GREEN test |

Example findings:

> `PLN-STRUCT-042 (HIGH)`: Task 7 has Kind=`ui-visual` with Verify=`yarn tsc --noEmit`. tsc can't verify visual output. Suggested: Playwright screenshot or `yarn dev` + explicit "look for X" steps.

> `PLN-STRUCT-043 (HIGH)`: Task 3 has Kind=`migration` with Verify=`yarn test migrations/`. Migrations are rarely unit-testable; dry-run forward + reverse SQL with a row-count check is the primitive.

---

## Status-block sanity check

The plan's Status block drives the plan-triad state machine (rem-plan → rem-review-plan → rem-execute → rem-branch).

| Check | If wrong → |
|-------|-----------|
| Status line exists (e.g., `Status: Draft`) | `PLN-STRUCT-NNN`: Missing Status block; rem-execute can't tell if plan is ready. |
| Status value is valid (Draft / In Review / Approved / Needs Fixes / Needs Rethink / Executing / Ready for merge / PR Open / Deployed / Abandoned) | `PLN-STRUCT-NNN`: Status value `<X>` invalid; valid values are: <list>. |
| Review-rounds field present | `PLN-STRUCT-NNN`: Review-rounds missing; iteration tracking broken. |

---

## Complexity Check validation

If the plan introduces new files / dependencies / patterns / abstractions, it MUST have a Complexity Check table. Missing = CRITICAL.

**Finding**:
> `PLN-STRUCT-NNN (CRITICAL)`: plan adds N new files, M new deps, P new patterns. No Complexity Check table present. Every new surface needs justification — see `complexity-check.md`.

Present but thin? Emit a softer finding:
> `PLN-STRUCT-NNN (HIGH)`: Complexity Check table present but row N has invalid justification: "<reason>". Invalid patterns: "future-proofing", "easier to extend later", "best practice", "cleaner". See `complexity-check.md` § Invalid justifications.

---

## Acceptance Criteria quality

Acceptance Criteria exist → check they're observable.

| Quality | Example | Good or Bad? |
|---------|---------|--------------|
| Given/When/Then with concrete values | "Given user with no session, When POST /login with valid creds, Then return 200 + session cookie" | Good |
| Checkbox with verb + object | "[ ] `yarn build` succeeds" | Good |
| Vague outcome | "[ ] Feature works correctly" | Bad — `PLN-STRUCT-NNN`: AC "feature works correctly" is unverifiable. Rewrite as observable behavior. |
| Implementation detail | "[ ] Function `foo()` exists" | Bad — AC should describe behavior, not internal structure. |

---

## File Map accuracy

File Map lists files to modify. Cross-check:

- **Every file mentioned in a task body → appears in File Map**? Missing = `PLN-STRUCT-NNN`: file X touched by Task N but not listed in File Map.
- **Every file in File Map → appears in at least one task**? Orphan entry = `PLN-STRUCT-NNN`: file X in File Map, no task modifies it. Remove or clarify.
- **"No-change files that depend on modified files" listed**? If missing for a plan modifying shared types or exports → `PLN-STRUCT-NNN`: shared-type change without dependent-file enumeration; blast radius unverified.

---

## Output section

After running all structural checks, emit in the review output:

```markdown
### Structural Conformance

Conformance: PASS / FAIL

[If PASS]: Plan conforms to plan-contract.md; all required sections present and tasks well-formed.

[If FAIL]: N findings (list below). Fix all HIGH+ before execution.

| ID | Severity | Missing / Mismatched | Fix |
|----|----------|----------------------|-----|
| PLN-STRUCT-001 | CRITICAL | Complexity Check missing (5 new files in plan) | Add Complexity Check table per `rem-plan/_references/complexity-check.md` |
| PLN-STRUCT-002 | HIGH | Task 3 Kind=migration + Verify=yarn test | Replace Verify with forward+reverse SQL dry-run + row-count check |
```

Structural findings are mechanical — they can be fixed by the user in minutes. Surface them FIRST in the overall review output so the user can batch-fix before content-review findings.
