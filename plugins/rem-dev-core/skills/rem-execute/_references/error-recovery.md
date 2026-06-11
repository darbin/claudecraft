# Error Recovery — When Execution Goes Sideways

> Loaded from SKILL.md Error Recovery section. Specific recovery flows for the 3 most common execution failures.
>
> Core principle: fail loudly, ask early. If something isn't working after 2 attempts, surface to the user. Don't burn tokens retrying a failing approach.

---

## Scenario 1 — Subagent fails to implement a task

### Attempt 1

Read the error / failure output. Provide additional context to a NEW subagent attempt:

1. Paste the prior subagent's last 20 lines of output
2. Add "Your prior attempt failed with: [error]. Here's the additional context: [what was missing]"
3. Include any relevant CLAUDE.md rules or learnings.md entries the prior prompt missed
4. Include the specific files the subagent should read FIRST before editing

### Attempt 2

If attempt 1 still fails with same error: implement the task DIRECTLY (not via subagent). Subagents compound context-missing issues; direct implementation has full session context.

### If direct implementation also fails

Stop. Surface:

```
━━━━ TASK [N] BLOCKED ━━━━

Task: [title]
File: [target]

Two subagent attempts failed:
  Attempt 1: [error]
  Attempt 2: [error]

Direct implementation attempt also failed:
  Error: [error]

What I've verified:
- [x] File exists at expected path
- [x] Test framework is installed
- [x] Baseline tests pass on other files
- [ ] [specific thing that's blocking]

Likely causes:
- [hypothesis 1 based on error]
- [hypothesis 2 based on error]

Options:
A) Skip this task and continue (note: plan integrity compromised)
B) Revise the task spec and retry
C) Stop execution — needs human diagnosis
D) Full context dump — I'll share everything I know
```

Never silently skip a task. The plan is a contract; skipping breaks it.

---

## Scenario 2 — Merge conflicts with base branch

### Detection

Baseline tests pass, but during task N's commit or verify, git reports conflict with `origin/main` (or `origin/master`).

### Assess drift

```bash
# How far has base drifted since the worktree was created?
git log ${BASE}..HEAD --oneline     # commits in our worktree
git log HEAD..${BASE} --oneline     # commits on base we don't have
```

### Route by drift size

**Minimal drift (< 5 commits on base, no overlapping files)**:
```bash
git fetch origin ${BASE}
git rebase origin/${BASE}
# Re-run baseline tests
yarn test
# If tests pass: continue task N
```

**Moderate drift (5-20 commits OR touching overlapping files)**:
Surface to user:
```
━━━━ MERGE CONFLICT — Moderate drift detected ━━━━

Worktree was created from [BASE] at commit [abc1234].
Since then, [BASE] has moved forward N commits:
  [commit list]

Current task would conflict on files:
  [file list]

Options:
A) Rebase onto latest BASE (resolve conflicts file-by-file)
B) Continue on current base (accepting eventual merge conflict on PR)
C) Abort execution — re-plan from latest BASE
```

**Significant drift (20+ commits OR touching auth/payments/schema)**:
```
━━━━ MERGE CONFLICT — Significant drift detected ━━━━

Worktree was created from [BASE] at [abc1234].
Since then, [BASE] has moved forward 20+ commits including schema changes.

Recommend: ABORT this execution. The plan was written for an older codebase state.

Options:
A) Abort + /rem-plan from current BASE to produce a fresh plan
B) Attempt rebase (high risk — may require manual conflict resolution across many files)
```

Prefer abort + re-plan on significant drift. Executing on stale base costs more than re-planning.

---

## Scenario 3 — Plan turns out to be wrong

### Detection signals

- Task N's implementation reveals the plan assumed something false (e.g., "X already uses Redis" — it doesn't)
- Task N's test fails in a way that suggests the Riskiest Assumption was wrong
- Multiple tasks require "adjust" at checkpoint (Counter 2 firing)
- Counter 3 fires — the same test keeps breaking because the plan's approach doesn't fit

### Protocol

1. **Stop execution at current task** — don't proceed
2. **Explain what the plan got wrong and why** — be specific, cite the file/code that disproves the plan's assumption
3. **Offer 3 paths**:

```
━━━━ PLAN IS WRONG ━━━━

Task [N] revealed the plan's assumption is false:
  Plan assumed: "[paraphrased assumption]"
  Actual state: [what you found]
  Evidence: [file:line or command output]

Scope of impact on remaining tasks:
  - Task [N+1]: [affected / ok]
  - Task [N+2]: [affected / ok]
  ...

Options:
A) Revise remaining tasks in-place and continue
   → I'll propose specific task edits, you approve, we continue
B) Scrap remaining plan, /rem-plan from current state
   → Safest if impact > 50% of remaining tasks
C) Continue as-is, skipping affected tasks
   → Accepts plan-integrity hit; use only if impact is 1-2 tasks
```

### Revising in-place (Option A)

If user picks A:
1. Propose specific edits to each affected task's `Do` / `Verify` fields
2. Show diff of plan file
3. User approves
4. Edit plan file with the approved changes
5. Append to status block: `Round-N adjustment: [what changed] — [reason]`
6. Continue from current task

Never edit the plan without user approval. The plan is a contract.

---

## When to escalate to the user before attempting recovery

Some failures shouldn't be retried silently — they warrant immediate user input:

| Failure | Why escalate immediately |
|---------|--------------------------|
| Baseline tests fail BEFORE task 1 | Base branch is broken — user needs to decide how to proceed |
| Git command fails with auth error | Needs user credentials, not a code fix |
| `yarn install` fails with 404 on a dep | Dep was removed from registry — user decides to roll back package.json or replace |
| Worktree directory already exists from prior run | Needs user to decide: reuse, rename, or delete |
| Disk full during dep install | Infrastructure issue, user decides |

For these, surface immediately. Don't retry. Don't guess.

---

## Post-recovery: log the event

Whenever any recovery path fires, log it for the final summary:

```
Execution Recovery Events:
- Task 3: subagent failed 2x → direct implementation succeeded
- Task 5: merge conflict on auth.ts → rebased onto origin/main → resolved
- Task 7: plan assumption wrong → revised Do field → continued
```

This feeds /rem-learn after execution — recovery patterns that repeat across sessions become CLAUDE.md rules.

---

## Anti-patterns

### Silent retry loops

**Wrong**: subagent fails; Claude dispatches another with the same prompt; fails again; tries a third; eventually gives up. User sees "failed after 5 attempts".

**Why wrong**: each retry burns tokens on the same broken approach. User should be informed after attempt 2.

**Right**: 2-attempt cap on subagent, then direct implementation, then halt.

### Rebasing through significant drift

**Wrong**: base moved 50 commits; Claude rebases; spends 30 minutes resolving conflicts; plan no longer matches reality anyway.

**Why wrong**: the plan was written for the old base. Rebasing onto new base doesn't fix the plan's stale assumptions.

**Right**: on significant drift, abort + re-plan. Fresh plan against current base.

### Editing the plan without user approval

**Wrong**: Claude discovers plan assumption is wrong; edits the plan file; continues.

**Why wrong**: the plan is a contract between the user and the executor. Changing the contract without approval = silent scope change.

**Right**: propose the edit, show the diff, get approval, then edit.

### Treating every failure as "needs to escalate"

**Wrong**: every subagent hiccup → stop and ask user.

**Why wrong**: interrupts flow for recoverable issues. User loses trust that the skill can handle anything itself.

**Right**: 2-attempt internal recovery, then escalate. Balance between noise and autonomy.
