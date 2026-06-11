# Drift Counters — Detecting When Execution Goes Wrong

> Loaded from SKILL.md Drift Prevention section. Three counters that detect systemic problems before the user notices.
>
> Core insight: individual task failures happen. But patterns of failure reveal that something fundamental is wrong — either with the plan, the base branch, or a shared dependency. Surface early.

---

## Why drift counters matter

Without counters, rem-execute keeps trying to execute a broken plan. Each task fails quickly (individually), but collectively the user has lost an hour on a doomed execution. Counters catch this early.

All three counters reset on the signal that indicates recovery. If counter reaches threshold, surface to user with diagnostics — don't silently push through.

---

## Counter 1 — Uncommitted Task Streak

### What it tracks

Tasks that pass Step E (Verify) but fail at Step F (Commit), or where Commit is skipped.

### Increment / reset

- **Increment** when Verify succeeds AND commit fails OR commit is skipped
- **Reset to 0** when a successful commit lands

### Threshold: 3

Why 3: one failed commit is a fluke, two could be coincidence, three in a row means git itself is blocked - not a per-task accident.

If streak reaches 3:

```
━━━━ PAUSING EXECUTION - commits are not landing ━━━━
The last 3 tasks passed their checks but none of them made it into a commit. That usually means tests keep breaking, commits are failing silently, or the worktree has stale uncommitted state blocking clean commits.

Diagnostics:
- Last 3 task results: [pass/fail summary]
- Current git status: [uncommitted files]
- Test suite: [passing/failing count]

Options:
A) Fix the blocking issue and continue (specific fix per diagnostic)
B) Adjust the remaining plan
C) Stop execution - something fundamental is wrong

What would you like to do?
```

### Common root causes

| Symptom | Likely cause |
|---------|--------------|
| Commit fails with "nothing to commit" | Implementer didn't actually change files (failed silently) |
| Commit fails with pre-commit hook error | Lint / format hook rejecting new code — fix or bypass per CLAUDE.md |
| Commit fails with "merge conflict" | Worktree state corrupted — needs git reset or abort |
| Uncommitted files from prior task leak | Previous task didn't clean up; current task sees stale state |

---

## Counter 2 — Plan Adjustment Streak

### What it tracks

User selecting "adjust" at checkpoints (Step G).

### Increment / reset

**Cumulative-with-decay** (same semantics as SKILL.md's Drift Prevention table):

- **Increment** on every "adjust" at a checkpoint - adjusts accumulate across tasks, even non-consecutive ones
- **Reset to 0** only after 3 consecutive tasks without "adjust" (so adjusts at tasks 1, 5, 9 never fire - each is separated by 3+ clean tasks)

### Threshold: 3

Why 3: one adjust is normal, two is coincidence, three is a pattern - the plan was written against a codebase that no longer matches reality.

If the counter reaches 3:

```
━━━━ PAUSING EXECUTION - the plan keeps needing changes ━━━━
You've had to adjust the plan 3 times now without a stretch of clean tasks in between. The remaining tasks were probably written against a codebase that has since diverged, so pushing on as-is risks compounding the mismatch.

Options:
A) Continue (remaining tasks still look correct)
B) Re-review remaining tasks before continuing - pause, I'll dispatch /rem-review-plan on the remaining task list
C) Stop and re-plan from current state - /rem-plan will produce a fresh plan for the remaining work

What would you like to do?
```

### Common root causes

| Symptom | Likely cause |
|---------|--------------|
| Each task's scope slightly off | Plan was produced against older codebase state |
| Tasks referenced files that moved | Rename / reorganization between plan and execution |
| Patterns changed mid-plan | User adopted a new convention; plan assumes old one |
| Scope grew 20% during execution | Original plan was under-scoped |

---

## Counter 3 — Repeated Test Failure

### What it tracks

Individual test files that fail across consecutive tasks.

### Increment / reset

- **Track each failing test file**: when task N's test run includes a failing test file, record it
- **Increment the file's counter** if it failed in task N-1 also
- **Reset a file's counter** when it passes in a subsequent task

### Threshold: 2

Why 2: the same test failing twice in a row is deterministic signal of an underlying break, not flakiness - waiting for a third failure just burns another task on a known-bad state.

If the SAME test file fails across 2 consecutive tasks:

```
━━━━ PAUSING EXECUTION - the same test keeps failing ━━━━
`[test-file-path]` failed during task [N] and again during task [N+1]. The same test failing twice in a row points to an underlying break that every remaining task will keep tripping over, not a one-off bug.

Failing test: [specific test name]
First failure: Task [N] - [error summary]
Second failure: Task [N+1] - [error summary]

This test should be fixed before continuing, or the remaining tasks will keep failing on it.

Options:
A) Diagnose and fix the underlying issue (pause execution)
B) Mark the test as `.skip` with a tracked TODO (and /rem-learn it afterward)
C) Revert tasks [N] and [N+1] and re-approach

What would you like to do?
```

### Common root causes

| Symptom | Likely cause |
|---------|--------------|
| Test imports a module that was renamed in task N | Upstream task broke import; later tasks inherit the failure |
| Test depends on DB fixture that changed | Migration in task N altered data shape |
| Test depends on an env var that was added/removed | Config task left other tests unable to find the var |
| Test has a race condition exposed by new code timing | New code is correct; test was fragile |

---

## Escalation: multiple counters firing

If 2+ counters fire in the same session, **halt execution immediately** and surface:

```
━━━━ STOPPING EXECUTION - multiple warning signals at once ━━━━
Two or more of the built-in stop signals have fired in this session ([which ones, in plain terms - e.g. "commits are not landing AND the same test keeps failing"]). That is strong evidence execution is compounding errors, so I'm stopping rather than pushing further.

Recommend: STOP. Do not continue.

Options:
A) Abort this execution. Discard worktree. Re-plan from current state with /rem-plan.
B) Roll back to last green commit. Re-execute remaining tasks from there.
C) Deep diagnostic pass - I'll analyze what fired, surface root causes, recommend a path.
```

Don't offer "continue anyway" on double-counter trigger. The cost of continuing is too high.

---

## Counter reset on replan

When the user selects "adjust" and significantly restructures the remaining plan, reset all 3 counters. The adjusted plan is a new execution — prior drift signal may not apply.

When the user selects "continue" without restructuring, counters continue their current values.

---

## Recurring drift signals feed /rem-learn

If counters fire across multiple sessions (same counter triggering every execution), the pattern is systemic — not a per-session issue.

| Recurring counter pattern | /rem-learn target |
|---------------------------|-------------------|
| Counter 1 always fires on migration tasks | CLAUDE.md rule: "migrations require X pre-commit step" |
| Counter 2 always fires on plans > 10 tasks | Plan-sizing convention: "plans > 10 tasks get split" |
| Counter 3 always fires on a specific test file | That test is brittle — rewrite or delete |

On terminal states where a counter fired, suggest `/rem-learn` in the completion summary. Don't invoke automatically — let the user confirm the pattern.

---

## Anti-patterns

### Silent push-through when counter fires

**Wrong**: counter 3 fires; Claude notes it but continues anyway "to see if the next task passes".

**Why wrong**: the failing test will keep failing. Each subsequent task burns tokens on a known-bad state. User discovers 5 tasks later that counter 3 fired.

**Right**: surface immediately on threshold trigger. User decides.

### Resetting counters on trivial events

**Wrong**: counter 2 resets every time the user says "continue" (not "adjust"), even if they also said "adjust" just before.

**Why wrong**: reset rule is "3 consecutive tasks without adjust". A single continue doesn't break the streak.

**Right**: reset only when 3 consecutive tasks complete without "adjust".

### Over-indexing on counter 3 for flaky tests

**Wrong**: counter 3 fires on a known-flaky test; Claude halts execution.

**Why wrong**: if the test is documented as flaky in learnings.md, it's not drift — it's noise.

**Right**: before firing counter 3, check learnings.md for the failing test name. If documented flaky: note but don't escalate.
