# Pipeline Prompts — Implementer + Reviewers

> Loaded from SKILL.md Phase 2 Step B/C/D. The exact subagent prompts for each pipeline tier.
>
> These prompts are tuned. Modify only if a real failure showed the prompt missed something. Version with a dated comment if modifying.

---

## TRIVIAL pipeline (0 agents)

No subagent. Claude implements inline.

### Protocol

1. Implement the change directly (no subagent)
2. If a test is specified: follow TDD (RED → GREEN) inline
3. Run the task's `Verify` primitive
4. Run full test suite (catches collateral)
5. Commit per task's `Commit` field
6. Proceed to Step G (Checkpoint)

**Why no agent**: a ≤10-line change to a config / infra file is faster to do inline than to spin up a subagent context. Subagent overhead > task effort.

---

## SMALL pipeline (2 agents: implementer + combined reviewer)

### Step B — Implementer subagent

Model: **sonnet** (reasoning-light implementation).

```
You are implementing a single task from a development plan.

PROJECT CONVENTIONS:
[Key rules from CLAUDE.md — file naming, error handling, patterns specific to this project]

TASK SPECIFICATION:
[Full task description from the plan — Do, Why, Verify, and for Kind:test: Test file, Test name, RED, GREEN]

TDD RULES (for Kind:test tasks):
1. Write the failing test FIRST
2. Run it — verify it FAILS with the expected error
3. Write minimal code to pass
4. Run it — verify it PASSES
5. Run ALL tests — verify nothing else broke

FILES TO READ FIRST (for context):
[List files the implementer needs to understand — usually the file being edited, its callers, and 1-2 pattern references]

RELATED LEARNINGS:
[Paste any learnings.md entries that match the task's Kind or touched files]

DELIVERABLES:
- Test file with failing test (show the FAIL output)
- Implementation that makes the test pass (show the PASS output)
- All existing tests still passing (full suite output)
- Summary: files changed, one-line description per file
```

If `Kind: infra / config / docs / migration`: skip TDD, use the Verify command from the task instead.

### Step C — Combined reviewer

Model: **sonnet** (spec-alignment + quality in one pass).

```
Review this implementation for spec alignment AND code quality.

TASK SPEC:
[Full task from plan — Do, Why, Verify, Commit]

IMPLEMENTATION:
[git diff of changes made]

TEST RESULTS:
[test output from implementer]

PROJECT CONVENTIONS:
[Key rules from CLAUDE.md]

PART 1 — Spec Alignment:
- Files match plan's File Map?
- Behavior matches Do field?
- Tests match Test name (if Kind:test)?
- Acceptance criteria met?
- Scope correct — no extras, no missing?

PART 2 — Code Quality (HIGH confidence only):
- Logic bugs, missing error handling
- Convention violations (per CLAUDE.md)
- Security issues (injection, auth bypass)
- Performance concerns (N+1, unbounded queries)
- Missing edge cases the spec implied

Report only issues you are confident about. Do not flag conventions the project explicitly allows.

Verdict: PASS / NEEDS FIX (list specific fixes needed, one per line)
```

**If NEEDS FIX**: send back to implementer with specific feedback. Implementer fixes. Re-review once. **Max 1 loop** — if still NEEDS FIX after one fix cycle, escalate to STANDARD pipeline (add quality reviewer separately).

---

## STANDARD pipeline (3 agents: implementer + spec reviewer + quality reviewer)

### Step B — Implementer subagent

Same as SMALL pipeline Step B. Model: **sonnet**.

### Step C — Spec-alignment reviewer

Model: **haiku** (this is a checklist, not reasoning — haiku is fast + cheap).

```
Review this implementation against the task spec.

TASK SPEC:
[task from plan — Do, Why, Verify, and for Kind:test the Test name/RED/GREEN]

IMPLEMENTATION:
[git diff of changes made]

TEST RESULTS:
[test output]

Check each of these against the spec:
1. Files modified = File field?
2. New code matches Do field?
3. Tests match Test name (if Kind:test)?
4. Verify primitive output matches the task's Verify?
5. Commit message matches Commit field's type(scope)?
6. Scope — no files modified that aren't in the plan?

Report: PASS / MISALIGNED (list each mismatch on its own line).
```

**If MISALIGNED**: send issues back to implementer. Implementer fixes. Re-review. **Max 2 loops**.

### Step D — Code-quality reviewer

Model: **opus** (deep reasoning required — security, concurrency, architectural drift).

```
Review this code for quality issues.

CHANGES:
[git diff]

PROJECT CONVENTIONS:
[Key rules from CLAUDE.md]

RELATED LEARNINGS:
[learnings.md entries relevant to the touched files]

SHARED PATTERN CATALOGUES:
- plan-review-patterns.md § bug, security, performance, data-integrity
- framework-pitfalls.md — load sections matching detected stack

Check for:
- Logic bugs, missing error handling
- Convention violations (per CLAUDE.md)
- Security issues (injection, auth bypass, IDOR, mass assignment)
- Performance concerns (N+1, unbounded queries, missing indexes)
- Missing edge cases
- Unclear naming or structure that will confuse future readers
- Any plan-vs-reality gap (API assumed, tsc-only, distribution, deploy, CSS)

Report only HIGH confidence issues (>80%). Do not flag conventions the project explicitly allows.

Severity: CRITICAL/HIGH/MEDIUM/LOW per issue.
```

**If CRITICAL or HIGH issues**: implementer fixes. Re-review. **Max 2 loops**.
**If MEDIUM/LOW issues**: note in checkpoint output but don't block. User decides whether to fix now or later.

---

## Why split spec + quality reviewers in STANDARD

Spec alignment is a mechanical check (file match, test name match, scope) — haiku is optimal.

Quality review requires tracing data flows, thinking about security edges, spotting convention violations — opus is needed.

Running one combined sonnet reviewer on STANDARD tasks (as we do for SMALL) gets mediocre results on both axes. Splitting = sharper on both.

---

## When to skip reviewers entirely

- **TRIVIAL tasks**: skip (0 agents by definition)
- **After Codex dispatch**: use the SMALL combined reviewer regardless of original complexity — Codex's edit needs spec+quality pass. Don't split into 3.
- **Emergency hotfix with explicit user override**: user can say "skip reviewers for task X" — document in checkpoint output. Never default to skipping.

---

## Anti-patterns

### Reusing subagents across tasks

**Wrong**: implementer from task 3 handles task 4 because "context already loaded".

**Why wrong**: context pollution. Task 3's code shape, error patterns, and decisions leak into task 4 even when they shouldn't.

**Right**: fresh subagent per task. TDD cycle is per-task; context is per-task.

### Generic prompts without project context

**Wrong**: implementer prompt says "write the test following TDD principles".

**Why wrong**: the project has specific test-file conventions, assertion library preferences, mock patterns. Generic "TDD" produces code that doesn't match.

**Right**: paste relevant CLAUDE.md rules + pattern file references into every implementer prompt.

### Over-asking the reviewer

**Wrong**: reviewer prompt says "find any issues, report anything you're not sure about, include style suggestions".

**Why wrong**: low signal-to-noise. User gets 20 findings, 3 are real.

**Right**: "HIGH confidence only. Report only issues you're >80% sure about." Quality > quantity.

### Spec reviewer expected to find quality bugs

**Wrong**: combining spec + quality into one haiku prompt for a STANDARD task.

**Why wrong**: haiku lacks the reasoning depth for security/concurrency bugs. Quality review needs opus.

**Right**: STANDARD always splits — haiku for spec (fast check), opus for quality (deep reasoning).

### Not seeding the reviewer with learnings

**Wrong**: reviewer prompt doesn't reference learnings.md.

**Why wrong**: the reviewer flags patterns the project has explicitly chosen to keep. User has to correct the same thing every review.

**Right**: paste relevant learnings.md entries + CLAUDE.md rules into every reviewer prompt so the reviewer inherits project context.
