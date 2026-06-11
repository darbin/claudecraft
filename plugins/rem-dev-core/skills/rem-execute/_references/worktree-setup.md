# Worktree Setup + Parallel Batch Dispatch

> Loaded from SKILL.md Phase 1 + Phase 1.5. Isolation mechanics, dep install, baseline tests, parallel batch orchestration.
>
> Core discipline: every plan executes in an isolated git worktree. Never on the main branch. Isolation is the cheapest insurance against a catastrophic edit.

---

## Phase 1 — Create isolated workspace

### Base-branch detection

Do NOT grep `git branch -a` for `main|master` - it falsely matches substrings like `feature/main-page`. Use `origin/HEAD`:

```bash
# Detect base branch via origin/HEAD; fall back to verifying main, then master
BASE=$(git symbolic-ref --short refs/remotes/origin/HEAD 2>/dev/null | sed 's|^origin/||')
if [ -z "$BASE" ]; then
  if git rev-parse --verify main >/dev/null 2>&1; then BASE=main
  elif git rev-parse --verify master >/dev/null 2>&1; then BASE=master
  fi
fi

# Ensure we're starting from latest base
git fetch origin $BASE
```

### Worktree-nesting guard

If we're already inside a worktree, do NOT create a nested one - warn the user and reuse the current worktree:

```bash
if [ "$(git rev-parse --git-common-dir)" != "$(git rev-parse --git-dir)" ]; then
  echo "Already inside a worktree ($(pwd)) - reusing it instead of nesting a new one."
  # Skip worktree creation; continue Phase 1 from the current directory.
fi
```

### Worktree creation

```bash
# Derive branch name from plan filename
PLAN_SLUG=$(basename "$PLAN_FILE" .md | sed 's/^[0-9-]*//')
BRANCH="feat/$PLAN_SLUG-$(date +%Y%m%d)"

# Check branch doesn't already exist (creating a duplicate fails silently)
if git branch --list "$BRANCH" | grep -q .; then
  BRANCH="${BRANCH}-$(date +%H%M)"
fi

git worktree add .worktrees/$BRANCH -b $BRANCH $BASE
cd .worktrees/$BRANCH
```

### Copy environment files

Fresh worktrees lack gitignored env files. Without them, baseline tests fail for environment reasons and the failure gets misdiagnosed as a broken base branch.

```bash
# Copy gitignored env files from the main checkout into the worktree
MAIN_CHECKOUT=$(git worktree list | head -1 | awk '{print $1}')
copied=0
for f in "$MAIN_CHECKOUT"/.env*; do
  [ -f "$f" ] && cp "$f" . && copied=1
done
if [ "$copied" -eq 0 ]; then
  echo "WARNING: no .env* files found in the main checkout. If baseline tests need env vars, expect env-dependent failures - those are setup issues, not base-branch breakage."
fi
```

Print that warning BEFORE running baseline tests so env-dependent failures aren't misread.

### Isolation verification

```bash
# Ensure .worktrees is gitignored — without this, future rem-execute runs show the old worktree in `git status`
if ! git check-ignore .worktrees/ >/dev/null 2>&1; then
  echo ".worktrees/" >> .gitignore
  git add .gitignore && git commit -m "chore: gitignore worktrees"
fi
```

### Install dependencies

Auto-detect stack and install. Worktrees need their OWN install — don't symlink `node_modules` from the main checkout (lockfile drift risk).

```bash
# Node.js
if [ -f package.json ]; then
  if [ -f yarn.lock ]; then yarn install
  elif [ -f pnpm-lock.yaml ]; then pnpm install
  elif [ -f package-lock.json ]; then npm ci
  else npm install
  fi
fi

# Go
[ -f go.mod ] && go mod download

# Python
[ -f requirements.txt ] && pip install -r requirements.txt
[ -f pyproject.toml ] && pip install -e .

# Rust
[ -f Cargo.toml ] && cargo fetch
```

**Monorepo note**: install and run tests from the workspace root; per-package test commands come from each task's `Verify` field in the plan.

### Baseline tests — HARD GATE

Before any task execution, run the full test suite.

```bash
# Run the project's test command (from package.json scripts / Makefile / etc.)
yarn test  # or: npm test, go test ./..., cargo test, pytest
```

**If baseline tests FAIL:**

```
BLOCKED - Baseline tests fail before any changes.
The base branch has broken tests, so I can't tell my changes' failures apart from pre-existing ones. Options:

A) Fix baseline failures first (recommended)
B) Proceed anyway - track pre-existing vs new failures
C) Abort

Failing tests:
[output]
```

Never silently proceed through baseline failure. The plan will compound on broken tests.

### Gotchas

- **Lockfile cache**: `yarn install` in a fresh worktree can fail if the user's yarn cache is missing packages. Run from the worktree root, not from the main checkout directory.
- **Existing branch name**: `git worktree add -b NAME` fails silently if `NAME` already exists as a branch. Always check first.
- **Symlinked node_modules**: don't. Each worktree gets its own install to avoid resolution drift during execution.

---

## Phase 1.5 — Parallel Batch Dispatch

Only runs if the plan has `[P-X]` markers AND a `## Parallel Execution Map` section. Otherwise skip to Phase 2 sequential execution.

### Detection

Parse the plan for:
- Task headers containing `[P-A]`, `[P-B]`, `[P-C]` markers
- A `## Parallel Execution Map` section listing batches

If either is missing, no parallel execution — treat all tasks as sequential.

### Dispatch protocol

1. **Execute sequential tasks BEFORE the first parallel batch** normally via Phase 2 loop.

2. **At the first parallel batch boundary**, dispatch each batch as an independent Agent with `isolation: "worktree"`:

```python
# Pseudo — actual call is Agent tool with these parameters
Agent(
  isolation: "worktree",
  description: "Execute plan batch P-A",
  prompt: """
    You are executing tasks [T5-T6] from a development plan in an isolated worktree.

    PROJECT CONVENTIONS: [key rules from CLAUDE.md]
    TDD RULES: [load from tdd-discipline.md]

    TASKS:
    [Full task descriptions for this batch only — Kind/Risk/Reversibility/Verify/Commit fields included]

    RULES:
    - Follow TDD: write test (RED) → implement (GREEN) → verify all tests pass
    - Commit after each task with descriptive message per the task's Commit field
    - Do NOT modify files outside your task scope
    - Never change the plan file — that's the parent's job

    DELIVERABLES:
    - All tasks implemented with tests passing
    - Git commits per task (atomic)
    - Summary: files changed, tests added, any concerns
  """
)
```

3. **Dispatch ALL batch agents in a SINGLE message** (concurrent execution). Serial dispatch wastes wall time; the whole point is parallelism.

4. **After all batch agents complete, integrate**:
   - Check for file conflicts between batches (should be zero if `[P]` markers were applied correctly)
   - **No conflicts**: cherry-pick each batch's commits to the main worktree branch in batch-order
   - **Conflicts**: abort integration, report which files conflicted, let the user decide (fix manually OR fall back to sequential for those tasks)

5. **Run full test suite after integration.** Integration can surface issues each batch couldn't see alone.

6. **Continue to remaining sequential tasks** via Phase 2 loop.

### Fallback: batch agent fails

If ANY parallel agent fails (dispatch timeout, subagent error, non-zero exit):
- Fall back to sequential execution for that batch's tasks
- Report which batch failed and why
- Don't retry the parallel dispatch; retry means burning tokens on a coordination problem

### When to skip parallel

Skip parallel batch dispatch entirely (treat all as sequential) when ANY:

- Any task in the batch has `Risk: high`
- Any task has `Reversibility: destructive`
- The batch touches migrations or schema
- The plan's Non-Goals explicitly prohibits parallel work on this area

Safety > speed. Parallel gives ~2-3x wall-time savings on large plans; losing a destructive task to a coordination error costs much more.

### Anti-patterns

| Wrong | Right |
|-------|-------|
| Serial dispatch of parallel batches (one at a time) | Single message with N Agent calls — concurrent |
| Retrying parallel dispatch on failure | Fall back to sequential for the failing batch |
| Parallel dispatch with overlapping files | Re-check `[P]` markers — if batches share files, they're not actually parallel |
| Silently merging conflicts | Abort integration, surface to user |
| Running parallel on destructive tasks | Always sequential for migrations, schema, config flips |
