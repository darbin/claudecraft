# Iterative Review Protocol (Phase 9)

> Loaded from SKILL.md Phase 9. When to run another review round, when to stop, when to route out.
>
> Plans benefit from multiple passes ONLY when findings restructure the plan. Don't re-review churn; do re-review real change.

---

## When to run another round

Run a **targeted re-review** (max 3 total rounds) IF, after the user applies fixes, ONE OR MORE of:

| Trigger | What to re-review |
|---------|-------------------|
| A CRITICAL finding caused the plan to gain / remove / reorder tasks | Re-review ONLY the changed sections — not the whole plan |
| A HIGH finding caused a new file or abstraction to appear/disappear | Re-review the affected tasks + the Complexity Check |
| The plan's Prior Art or Riskiest Assumption changed | Re-run Phase 2.0 (prior-art-verification) and Phase 2.5 (structural-conformance) fully |
| Status transitioned from Needs Rethink back to Draft (plan rewrite) | Treat as round 1 of a NEW plan — full review |

---

## When to STOP iterating

Stop iterating if ANY of:

| Signal | Action |
|--------|--------|
| Verdict was `NEEDS RETHINK` (premise wrong) | Don't loop — route to `/rem-challenge` or `/rem-solve`. Iteration can't fix a wrong premise. |
| Verdict was `PREMISE-WRONG` | Don't loop — plan is unnecessary. Surface the one-task alternative and exit. |
| 3 rounds completed | Surface remaining findings; let the user decide. After round 3, diminishing returns. |
| Only LOW / INFO findings remain | These don't block execution. Emit final verdict = `READY TO IMPLEMENT` with the minor findings noted. |
| Same findings appear in consecutive rounds | User is not applying fixes. Pause + ask clarifying questions — maybe they disagree. ALSO suggest `/rem-learn` — the reviewer's finding is firing repeatedly; either the CLAUDE.md rule is missing or the finding itself is wrong. Both are durable lessons. |

---

## Round-count output

Every review emits the round number in its verdict:

```markdown
## Plan Review — Round 2 of max 3
**Plan**: docs/plans/2026-04-17-feature.md
**Verdict**: NEEDS FIXES
**Delta from round 1**: Tasks 5-8 were restructured after PLN-003 (CRITICAL). Re-reviewed only those.
**New findings this round**: 2 medium (PLN-011, PLN-012)
**Unresolved from round 1**: 0 (all fixed)
```

Include:
- Round number
- What changed since the last round (which findings drove the change)
- Which sections were re-reviewed vs skipped
- New findings this round
- Unresolved carryover

---

## Round 1 vs round 2 vs round 3 — what changes

### Round 1 — full review

- Phase 1 (load context)
- Phase 2.0 (prior art — full)
- Phase 2.5 (structural conformance — full)
- Phase 3-7 (completeness, breakage, bugs, architecture, performance)
- Phase 7.5 (specialists — if applicable)
- Phase 8 (finding validation)
- Emit all findings

### Round 2 — targeted

- Read delta from round 1 (what did the user change?)
- Re-review ONLY sections affected by the changes
- Do NOT re-derive findings already resolved
- Re-run specialists ONLY if their domain was affected
- Verify the round-1 findings are actually addressed (not just ACKed)

### Round 3 — final

- Verify round-2 findings resolved
- Emit final verdict
- If still `NEEDS FIXES` after round 3 → surface remaining issues; recommend `/rem-solve` to rethink, or `/rem-execute` if user accepts the risk

---

## Verdict state machine

The plan's Status field transitions as rounds progress. Full state machine in `plan-contract.md`; summary:

```
Draft ──review──▶ In Review ──verdict──▶ {Approved, Needs Fixes, Needs Rethink, Abandoned}
                       ▲                          │
                       └──fix + re-review─────────┘
                                (up to 3 rounds)
```

| Verdict | Status to write | Next action |
|---------|-----------------|-------------|
| READY TO IMPLEMENT | `Approved` | User runs `/rem-execute` |
| NEEDS FIXES | `Needs Fixes` | User applies fixes; reviewer runs another round |
| NEEDS RETHINK | `Needs Rethink` | Route to `/rem-challenge` or `/rem-solve`; don't iterate |
| PREMISE-WRONG | `Abandoned` | Plan is unnecessary; surface alternative |

---

## How many rounds is "normal"?

| Plan complexity | Typical round count |
|-----------------|---------------------|
| Simple (1-3 tasks, single file, established pattern) | 1 round |
| Medium (5-10 tasks, multiple files, some new code) | 1-2 rounds |
| Complex (10+ tasks, schema changes, new abstractions) | 2-3 rounds |
| Plans with 3+ CRITICAL findings in round 1 | Usually goes to `NEEDS RETHINK` — route out instead of iterating |

If a simple plan needs 3 rounds, something is off — either the plan is more complex than it looks (re-classify as complex), or the user isn't applying fixes consistently (clarify).

---

## Anti-patterns in iteration

### Re-running a full review when only 2 tasks changed

Wrong: the whole plan is re-audited for every round.

Right: targeted re-review on the delta. Emit a header: "Re-reviewed: Tasks 5-8 and Complexity Check. Sections unchanged from round 1: <list>."

Reviewing unchanged sections wastes tokens and can produce spurious findings when the same pattern you approved in round 1 gets a different interpretation in round 2.

### Iterating past 3 rounds

Wrong: "Let's just do one more round."

Right: after round 3, the plan either ships or gets rethought. More rounds = diminishing returns on plan quality but increasing drift in reviewer judgment.

If round 3 still has CRITICAL findings, the plan is not salvageable by iteration — route to `/rem-solve`.

### Re-running all 4 specialists every round

Wrong: dispatch all 4 specialists in round 2, round 3, etc.

Right: re-dispatch ONLY specialists whose domain was affected. If round-1 fixes were all in auth middleware, re-run security-specialist alone. Keep the other 3 results cached from round 1.

### Treating Status as advisory

Wrong: "I'll just keep editing the plan file; we can sort out Status later."

Right: Status is the contract between rem-plan, rem-review-plan, and rem-execute. Wrong Status → downstream skills misbehave. Update Status at EVERY round:

```markdown
> Status: Needs Fixes
> Review-rounds: 2
> Round 2 findings: 0 critical, 2 high, 1 medium (PLN-011, PLN-012, PLN-015)
> Last-reviewed: 2026-04-17
```

### Forgetting the append-only rule

Wrong: overwrite the Status block each round.

Right: APPEND to the status log. Preserve history so future readers can reconstruct the review journey.

```markdown
> Status: Approved
> Review-rounds: 3
> Round 1 (2026-04-10): 3 critical, 5 high → Needs Fixes
> Round 2 (2026-04-12): 0 critical, 2 high → Needs Fixes
> Round 3 (2026-04-15): 0 critical, 0 high, 2 low → Approved
> Last-reviewed: 2026-04-15
```

History lets rem-execute know the plan was rigorously vetted, and lets rem-handoff resume correctly if the session was interrupted mid-review.
