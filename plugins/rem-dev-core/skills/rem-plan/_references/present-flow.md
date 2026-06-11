# Present Plan + Next-Step Flow (Phase 4)

> Loaded from SKILL.md Phase 4.
> How to present the plan to the user, decide on Codex dispatch, and route to rem-review-plan / rem-execute.

---

## Save + summarize

1. **Save to `docs/plans/YYYY-MM-DD-[feature].md`** — consistent location so rem-review-plan and rem-execute can find it.
2. **Show the user a summary**, NOT the whole plan. They can read the file. The summary:
   - Goal (1 sentence)
   - Task count
   - Riskiest Assumption + validation status
   - Prior Art — existing capabilities found + extension decisions
   - Key files touched (top 5)
   - Any CRITICAL findings from the specialist reviewers (run before showing the plan) that the user needs to see
   - One-line status: "Plan saved. Ready for review."

---

## Codex dispatch check (BEFORE offering next step)

Count tasks by `Delegate` field. If the plan is mostly mechanical scaffolding, surface Codex as a faster/cheaper path.

### Auto-dispatch signal

Offer Codex if ALL of the following:
- **≥60% of tasks are `Delegate: codex`**
- **No task has `Risk: high`**
- **No task has `Reversibility: destructive`**
- **No task touches auth / payments / user PII**

### Dispatch message

```
Most tasks on this plan are mechanical (N of M marked Delegate: codex).
Dispatch to Codex for faster, cheaper execution?
  cx 'implement docs/plans/YYYY-MM-DD-[feature].md'
After completion, run `ai-check && ai-test` to verify.
```

Let the user choose between Codex dispatch and the full /rem-execute pipeline. Don't override — surface the option.

### When NOT to offer Codex

- Any task has `Risk: high` — Claude should review each step.
- Any task touches auth / session / payments / migrations — security judgment required.
- <60% tasks are `Delegate: codex` — mixed plans need Claude's convention awareness.
- User has previously expressed Codex is unavailable or out of scope.

---

## Present next-step via AskUserQuestion

```json
{
  "questions": [{
    "question": "Plan saved to docs/plans/YYYY-MM-DD-[feature].md. Run /rem-review-plan to catch issues before execution?",
    "header": "Next step",
    "multiSelect": false,
    "options": [
      {
        "label": "Yes, review the plan (recommended)",
        "description": "Run /rem-review-plan - may iterate 1-3 rounds targeted at CRITICAL findings"
      },
      {
        "label": "Skip review, execute directly with /rem-execute",
        "description": "Worktree-isolated TDD execution - only choose if plan is simple or already reviewed"
      },
      {
        "label": "Save and exit",
        "description": "I'll review/execute later"
      }
    ]
  }]
}
```

---

## Rationale for making review the default

Plans benefit most from a second-pass review, especially when the plan touches:
- Multiple files (3+)
- Schema / migration changes
- Security, auth, payments, or user data
- New patterns not already in the codebase
- Any finding from Phase 3 pre-review at MEDIUM or higher

**Skipping review is reasonable only for**:
- Tiny plans (1-3 tasks, single file, following an established pattern exactly)
- Plans where the user has already reviewed in a prior turn
- Config-toggle plans with a 1-task change

---

## Per-option handling

### If user picks "Skip review"

Warn inline if the plan has CRITICAL-by-default indicators:
- New dependencies
- Migrations
- Auth / payment code
- Security surface area

Message template:
> "Skipping review - but this plan includes [new deps / migrations / auth code]. Consider running `/rem-review-plan` anyway; a 5-minute review often saves a multi-hour rollback. Proceed to `/rem-execute`?"

If the user confirms, proceed. Don't argue past one warning.

### If user picks "Yes, review"

Invoke `/rem-review-plan docs/plans/YYYY-MM-DD-[feature].md`. That skill handles the iterative review loop internally (up to 3 rounds if CRITICAL findings restructure the plan).

Don't run the review inline — route control to rem-review-plan. It's a separate skill with its own Phase 0 context load, specialists, and verdict state machine.

### If user picks "Save and exit"

Print the resume instructions:

```
Plan saved to docs/plans/YYYY-MM-DD-[feature].md
Review later with:   /rem-review-plan docs/plans/YYYY-MM-DD-[feature].md
Execute later with:  /rem-execute docs/plans/YYYY-MM-DD-[feature].md
```

Don't close the skill loudly — just print the two commands so the user can copy-paste later.

---

## Post-plan learning hook

After the plan reaches a terminal state (Approved / Abandoned / Needs Rethink), offer `/rem-learn` as a follow-up when ANY of these signals fire — these are the moments that produce the most valuable lessons:

| Terminal state | Why `/rem-learn` helps |
|---------------|------------------------|
| **PREMISE-WRONG** (Phase 0.3 found existing capability) | Capture: "when drafting X, we almost reinvented Y — check Z before planning" → CLAUDE.md candidate |
| **NEEDS RETHINK after Phase 3 specialists** | Capture: the reasoning gap that led specialists to CRITICAL — highest-leverage learning, the current draft failed but the INSIGHT is keeper |
| **Approved after 3 review rounds** | Capture: what the review caught round-over-round (round-by-round delta from the plan file's status block) — reveals recurring reviewer blind spots |
| **Riskiest Assumption was wrong** | Capture: the signal that should have warned earlier → prevention rule |

Suggestion template at exit:

```
This plan hit <state> - consider `/rem-learn` to capture the reasoning gap as a durable lesson.
(Skip if this was a one-off - rem-learn runs on the 3rd occurrence.)
```

Don't force rem-learn; suggest and let the user decide. If the plan was textbook (first-try Approved, no round revision), no learning signal — skip the suggestion.

---

## Status block update

Before ending Phase 4, append to the plan file's header:

```markdown
> Status: Draft
> Pre-review findings addressed: N critical, N high, N medium
> Specialists dispatched: security, convention, execution, scope
> Pre-mortem dispatched: yes (N failure modes integrated)
> Saved: YYYY-MM-DD HH:MM
```

rem-review-plan will transition this to `In Review → Approved` / `Needs Fixes`.

---

## Edge case: plan was restructured during Phase 3 pre-review

If specialists emitted 3+ CRITICALs and the plan was restructured (tasks added/removed/reordered), announce this prominently:

```
The specialist reviewers I ran before showing you this surfaced N critical issues that restructured the plan:
- [critical finding 1 + how it was addressed]
- [critical finding 2 + how it was addressed]

The plan you see is the REVISED version. Original draft discarded.
Strongly recommend Yes-review (the restructure may have introduced new gaps).
```

This gives the user the full context before they choose a next step.

---

## Edge case: plan is 1 task (config-toggle after Phase 0.3)

If Phase 0.3 found an existing capability and the plan collapsed to 1 task:

Skip the full Phase 4 flow. Present:

```
Prior Art Audit found an existing capability that satisfies this need:
  <capability> at <location>

Proposed change: <setting> from <current> to <desired>

No new code required. This is a single-task plan.
Proceed with the change, or investigate further?
```

Let the user confirm the 1-task change directly — no need for `/rem-review-plan` or `/rem-execute` on a single setting flip. Edit the setting when confirmed.
