# Plan-Aware Cross-Check (Phantom Completion + Per-Kind Verify)

> Loaded from SKILL.md when `$ARGUMENTS` is a plan file path OR a plan with `Status: Executing` is detected in `docs/plans/`. Runs alongside the standard build/typecheck/test verification.
>
> Why: tests passing ≠ plan satisfied. A plan can be "complete" in commits but have phantom completions (files claimed but never written) OR wrong-primitive Verify (task's declared Verify didn't actually run). Plan-aware mode catches both.

---

## Activation signals

Run plan cross-check if ANY:

- `$ARGUMENTS` is a `.md` path containing `## Tasks` and `> Status:`
- `docs/plans/` has a file with `Status: Executing` or `Status: Ready for merge`
- Recent conversation mentions a plan file executed via `/rem-execute`
- `git log --grep='Plan-ref:'` finds recent commits referencing a plan

Skip if `$ARGUMENTS` contains `quick` — plan cross-check doubles verification time.

---

## Check 1 — Phantom completions

**Goal**: every task claimed "done" has visible evidence the work was actually done.

### Per-task evidence lookup

For each task in the plan marked done:

```bash
# File Map lists files to Create: confirm they exist
for f in [files the task claimed to Create]; do
  if [ ! -f "$f" ]; then
    echo "PHANTOM CREATE: Task $N claims to create $f but file does not exist"
  fi
done

# File Map lists files to Modify: confirm they changed within the plan's execution window.
# Use a DETERMINISTIC time window, never %ar string matching ("months ago" misses a phantom
# whose last unrelated change was 5 weeks ago). Derive PLAN_START from, in order:
#   1. the plan file's status block dates (e.g. "Executing since: 2026-06-02"), else
#   2. the worktree branch's merge-base: git log -1 --format=%cI $(git merge-base main HEAD)
PLAN_START="<derived as above, ISO date>"
for f in [files the task claimed to Modify]; do
  commits=$(git log --since="$PLAN_START" --oneline -- "$f" 2>/dev/null | wc -l)
  if [ "$commits" -eq 0 ]; then
    echo "PHANTOM MODIFY: Task $N claims to modify $f but no commits touch it since $PLAN_START"
  fi
done

# Tests listed: confirm they exist and pass.
# MUST be fixed-string (-F): test names contain regex metacharacters
# (e.g. "rejects (expired) session") that silently break pattern matching → false PASS.
for t in [tests the task listed]; do
  if ! grep -rF "$t" --include="*.test.*" --include="*.spec.*" . >/dev/null 2>&1; then
    echo "PHANTOM TEST: Task $N claims test '$t' but it doesn't exist in test files"
  fi
done
# Optional tightening: confirm the literal name sits inside a describe/it/test call —
# grep -rF "$t" --include="*.test.*" . | grep -E "describe\(|it\(|test\(" — still fixed-string for $t.
```

### Classification

| Signal | Finding |
|--------|---------|
| File claimed Create, doesn't exist | `PHANTOM-CREATE` FAIL |
| File claimed Modify, no commits since plan execution start | `PHANTOM-MODIFY` FAIL (unless intentionally — e.g., "add comment" that already existed) |
| Test name claimed, not found | `PHANTOM-TEST` FAIL |
| Commit claimed for task N, no matching `type(scope)` in git log | `PHANTOM-COMMIT` FAIL |

Phantoms are FAIL-level because they mean the plan's Status is lying — a downstream skill (rem-branch, rem-sync) will act on incorrect state.

---

## Check 2 — Per-Kind Verify re-check (the contract binding)

**Goal**: every completed task's declared `Verify` primitive from the plan contract was actually satisfied — not just "some test passed" but "THIS task's Verify ran and succeeded".

### Per-Kind evidence rules

For each completed task, re-check based on its `Kind`:

| Kind | Re-check method | If fails |
|------|-----------------|----------|
| `test` | Re-run the task's specific test command (from RED/GREEN fields). Confirm it passes. | `VERIFY-TEST` FAIL |
| `migration` | `prisma migrate status` clean (no pending). Row counts match expected if documented. | `VERIFY-MIGRATION` FAIL |
| `config` | `yarn types` passes. Grep for references to the OLD config value — should be zero hits. | `VERIFY-CONFIG` FAIL |
| `ui-visual` | Screenshot artifact exists at expected path. OR a dev-server check was documented in the plan Notes. | `VERIFY-UI` MEDIUM (manual verification is hard to re-check) |
| `browser-api` | Integration harness output exists OR manual verification log in plan Notes. | `VERIFY-BROWSER-API` MEDIUM |
| `infra` | The explicit verify command (from task's Verify field) runs with exit 0 right now. | `VERIFY-INFRA` FAIL |
| `refactor` | Full test suite passes right now. Coverage didn't drop. | `VERIFY-REFACTOR` FAIL |
| `docs` | Link-check / build passes. | `VERIFY-DOCS` LOW |

### Severity rationale

- **HIGH/FAIL**: Kind has a deterministic, re-runnable primitive. Not re-runnable = not verified.
- **MEDIUM**: Kind legitimately requires manual verification (UI, browser APIs). The plan should have documented it in Notes; if missing, flag but don't halt.
- **LOW**: Docs-only — content is the deliverable, build pass is a weaker signal.

### Mismatch detection

If the task's declared `Kind` and `Verify` mismatch (e.g., `Kind: ui-visual` + `Verify: yarn tsc --noEmit`):

```
VERIFY-MISMATCH FAIL: Task N declares Kind=ui-visual but Verify=`yarn tsc --noEmit`.
tsc cannot verify visual output. This is a planning error that rem-review-plan should have caught.

Fix: update plan's Verify to Playwright screenshot OR manual dev-server check.
```

This surfaces plans that slipped through rem-review-plan's structural check.

---

## Output when plan-aware mode runs

Add a section to the standard verification report:

```markdown
### Plan Cross-Check

**Plan**: docs/plans/2026-04-17-payments.md (Status: Ready for merge)

**Phantom completions**: N / M tasks with phantom findings
- Task 3: PHANTOM-CREATE — `src/hooks/useSearch.ts` claimed but missing
- Task 7: PHANTOM-TEST — test "rejects expired session" not found

**Per-Kind Verify re-check**: N / M tasks with mismatched or failed Verify
- Task 5 (Kind:migration): VERIFY-MIGRATION FAIL — `prisma migrate status` shows pending migration
- Task 9 (Kind:ui-visual + Verify:yarn tsc): VERIFY-MISMATCH FAIL — planning error
```

---

## Interaction with standard verification

Plan cross-check runs AFTER the standard build/typecheck/test passes. If standard verification fails, don't bother with plan cross-check — fix the fundamentals first.

If standard verification passes but plan cross-check fails: emit `VERIFIED-STANDARD / NOT-VERIFIED-PLAN`. The plan isn't actually done even though the build is green.

---

## Skip conditions

Skip plan cross-check when:

- `$ARGUMENTS` = `quick` (doubles verification time)
- No plan file is locatable
- Plan `Status: Draft` / `In Review` / `Needs Fixes` — not yet executing, nothing to cross-check
- Plan explicitly marked `Status: Abandoned`

---

## Routing findings

| Finding | Route to |
|---------|----------|
| PHANTOM-* | Surface to user; recommend `/rem-execute` resume to complete the claimed tasks |
| VERIFY-MISMATCH (Kind+Verify) | `/rem-review-plan` — the plan had a structural flaw |
| VERIFY-MIGRATION FAIL | `/rem-root-cause` if unclear, else manual fix |
| Repeated phantom pattern across plans (3+ sessions) | `/rem-learn` — execute workflow isn't committing before claiming done |

---

## Anti-patterns

### Trusting Status without re-checking

**Wrong**: plan says `Status: Ready for merge`; skill emits VERIFIED COMPLETE without re-checking.

**Why wrong**: status is written by rem-execute. If rem-execute was interrupted, status can lie. Re-check is cheap (seconds per task).

**Right**: always re-check per-Kind Verify. Status is a hint, not proof.

### Re-running `yarn test` and calling it "task Verify"

**Wrong**: task was `Kind: migration`; verify re-runs `yarn test` and calls it done.

**Why wrong**: `yarn test` doesn't exercise the migration. The task's declared Verify was forward+reverse SQL dry-run — that's what needs re-running.

**Right**: match Re-check to the task's actual Kind. Different Kinds need different evidence.

### Flagging manual-verification tasks as HIGH fail

**Wrong**: task `Kind: ui-visual` with no screenshot artifact → VERIFY-UI HIGH FAIL.

**Why wrong**: UI-visual tasks legitimately require manual verification. Missing evidence doesn't mean the task wasn't done; it means verification was manual.

**Right**: MEDIUM severity for ui-visual + browser-api when evidence is absent. Ask the plan's Notes section first — if the user documented the manual check, drop the finding.

### Skipping plan cross-check when standard verification passes

**Wrong**: `yarn build + test + lint` all green → emit VERIFIED COMPLETE, skip plan cross-check.

**Why wrong**: standard verification proves the code compiles and tests pass. It doesn't prove the plan was satisfied. Phantom completions + verify mismatches both pass standard verification.

**Right**: always run plan cross-check when plan mode is active. Emit `VERIFIED-STANDARD / VERIFIED-PLAN` only when BOTH pass.
