# Complexity Routing — Delegate + TRIVIAL/SMALL/STANDARD

> Loaded from SKILL.md Phase 2 Step A. How each task gets routed: first by `Delegate`, then by complexity.
>
> Core rule: **Risk + Reversibility beats line count.** Auth/payment/migration tasks are STANDARD regardless of size. A 3-line change to `middleware.ts` that gates every request is not trivial.

---

## Step 1 — Delegate routing (check FIRST, before complexity)

The plan's `Delegate` field on each task tells you who executes:

| Delegate | Action |
|----------|--------|
| `codex` | Dispatch via `cxf '[task body with file paths + acceptance criteria]' </dev/null > /tmp/claude-codex-task<N>.txt 2>&1` — Codex handles the edit; read the output file when it returns. On return, run the task's `Verify`, then review with the SMALL pipeline's combined reviewer. **SKIP Codex dispatch if `Risk: high` OR `Reversibility: destructive`** — escalate to STANDARD pipeline with Claude-only implementation. |
| `either` | Use complexity classification below to decide. Prefer Codex if TRIVIAL/SMALL AND `Risk: low`. |
| `claude` | Never dispatch to Codex. Use complexity classification. |

### Codex dispatch discipline

When dispatching to Codex:

1. **Include file paths explicitly** — `cxf` prompt says "edit `src/lib/foo.ts` to..." not "fix the foo module"
2. **Include acceptance criteria** — "result must pass `yarn tsc --noEmit`"
3. **Reference the pattern to match** — "matching the pattern in `src/lib/bar.ts:42`"
4. **Never dispatch plans with business logic** — Codex doesn't have CLAUDE.md / learnings context
5. **Always append `</dev/null` and redirect output** — `cxf '...' </dev/null > /tmp/claude-codex-task<N>.txt 2>&1`. Codex CLIs ALWAYS read stdin; from a non-interactive or backgrounded shell stdin never EOFs and the dispatch hangs forever (per global CLAUDE.md, burned two runs 2026-06-03).

After Codex returns:
- Run the task's `Verify` primitive (the plan tells you what)
- Run full test suite (catches collateral)
- Review via SMALL pipeline's combined reviewer (spec + quality pass)
- Commit per the task's `Commit` field

---

## Step 2 — Complexity classification (ordered rules)

Compute complexity in this exact order. **Stop at the first rule that triggers** — don't continue to refine.

1. **`Risk: high` OR `Reversibility: destructive`** → **STANDARD** (regardless of line count or anything else)

2. **Kind touches auth / payments / user data / security / secrets** → **STANDARD** (regardless of size)
   - Detection: file path matches `/auth/`, `/session/`, `/login`, `/signup`, `/reset-password`, `/webhook`, `/admin/`, `/billing/`, or the task body mentions tokens/cookies/secrets/roles

3. **`Kind: migration`** → at least **SMALL** (STANDARD if `Risk: medium` or higher)

4. **`Kind: infra` AND `Risk: low` AND changes ≤10 lines** → **TRIVIAL**

5. **`Kind: config` AND changes ≤10 lines** → **TRIVIAL**

6. **Otherwise**, use line count + file count:

| Complexity | Criteria | Pipeline | Subagents |
|------------|----------|----------|-----------|
| **TRIVIAL** | ≤10 lines changed · 1 file · no new logic | Implement inline · run Verify · commit | **0** |
| **SMALL** | ≤30 lines · 1-2 files · straightforward logic following existing patterns | Implement via subagent · **1 combined review** (spec + quality) · commit | **2** |
| **STANDARD** | 30+ lines · 3+ files · new logic/patterns · or triggered by rules 1-3 above | Full pipeline: implementer subagent + 2 separate reviewers (spec-alignment + code-quality) · commit | **3** |

---

## Override rules

- **When in doubt, round UP.** Small → Standard, not Small → Trivial. Under-classification costs quality; over-classification costs only token time.

- **If the plan marks a task as critical OR the Riskiest Assumption depends on this task**: STANDARD regardless of size.

- **Parallel Execution Map batches**: each task in a batch gets classified at its OWN complexity level, not the batch's aggregate.

- **Rem-execute environment hints**: if CLAUDE.md has `rem-execute overrides` or similar project-level config, apply them. But global `Risk: high → STANDARD` is not override-able.

---

## Anti-patterns in classification

### Complexity creep — downgrade for cost

**Wrong**: "This STANDARD task looks simple. I'll downgrade to SMALL to save 1 agent."

**Why wrong**: Rules 1-3 triggered STANDARD because the task touches a risk surface. Saving one agent costs you the spec-alignment reviewer OR the code-quality reviewer — and that's exactly where the risk needs extra eyes.

**Right**: when rules 1-3 trigger, honor STANDARD. If cost is an issue, discuss with the user; don't silently downgrade.

### Over-application of "small logic" to risk surface

**Wrong**: 8-line change to `src/auth/middleware.ts` classified as SMALL because "it's only 8 lines".

**Why wrong**: auth surface → STANDARD (rule 2). Line count doesn't matter when the file gates every request.

**Right**: path-based detection before line counting.

### Misreading `Kind: infra` as "always trivial"

**Wrong**: any `Kind: infra` task → TRIVIAL.

**Why wrong**: `Kind: infra` with `Risk: high` (e.g., changing CI deploy config that gates prod) is STANDARD. Rule 1 beats rule 4.

**Right**: check Risk + Reversibility BEFORE applying Kind-specific rules.

### Ignoring the Riskiest Assumption signal

**Wrong**: task 7 is a 5-line config flip that makes the plan's Riskiest Assumption testable. Classified as TRIVIAL.

**Why wrong**: this is the load-bearing task — if wrong, the whole plan collapses. It warrants STANDARD scrutiny regardless of line count.

**Right**: re-read the plan's Riskiest Assumption. Any task that validates or depends on it: STANDARD.

### Flat classification that ignores the ordered rules

**Wrong**: eyeballing complexity — "this feels like a SMALL task."

**Why wrong**: subjectivity makes classification inconsistent. Different executions of the same plan get different complexity labels.

**Right**: walk rules 1-6 in order. Stop at first trigger. Document the rule that triggered in Step A announcement so the user can override.

---

## Output in Step A announcement

Always show the user the classification with the triggering rule:

```
━━━━ TASK [N/M]: [task title] ━━━━
[Mandatory plain-English first line: what this task changes and how heavily it gets reviewed.]
File: [target file]
Kind: [test/migration/config/...]  Risk: [low/med/high]  Reversibility: [rev/one-way/destr]
Delegate: [claude/codex/either]
Complexity: [TRIVIAL / SMALL / STANDARD] (triggered by: [rule #] - [short reason])
Pipeline: [0/2/3 agents]
```

Example: `Complexity: STANDARD (triggered by: rule 2 — file path contains /auth/)`

This lets the user override. If the user says "this auth file is actually a docstring update, classify TRIVIAL" — they can, with full context.
