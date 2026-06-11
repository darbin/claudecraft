# Next Steps Contract

Shared by every audit / review / assessment skill that ends in a findings list.

> **The problem this solves.** Flat "Run /rem-X if Y surfaced" lists force the user to re-read every finding and infer priority. The skill has already done the prioritization work — don't hide it behind a menu of if-clauses. Make the decision for them, show your reasoning, and let them override.

---

## The Contract

When a skill finishes producing findings and hands the report back to the user, the final section (`## Next Steps — Choose Your Path` or equivalent) MUST:

1. **Cluster findings into 2-3 named paths.** Each path is a coherent bundle, not a single finding. Good bundle criteria: same fix window (one PR), same subsystem (all schema / all auth), same handoff target (all → `/rem-copy`).
2. **Name each path memorably.** "Quick Wins Bundle", "GEO Content Overhaul", "Perf Infrastructure", "E-E-A-T Overhaul". Not "Option A: see finding list above".
3. **Every path carries five fields:**
   - **Findings** — explicit IDs (SEO-N01, AUD-012, UX-03 — whatever the skill's finding-ID convention is)
   - **Effort** — XS (<30 min) / S (30-90 min) / M (half-day) / L (multi-day) / XL (multi-week)
   - **Impact** — qualitative, concrete ("blocks silent schema breakage" / "lifts AI citation ~40%" / "unblocks B")
   - **Handoff** — which downstream skill runs it, or "self"
   - **Why deferred** (non-recommended paths only) — one sentence why it's not first
4. **Exactly one path is marked `→ RECOMMENDED FIRST`.** Not "probably A", not "A or B". Pick one.
5. **The recommendation has a one-sentence "why".** Answer to "what do I do Monday morning?" based on impact-per-effort, unblocking relationships, or risk reduction.
6. **Append a `Deferred` row** listing findings not in any path (still valid, lower priority). Every finding appears somewhere — nothing silently dropped.
7. **End with a single invitational action sentence.** Not "Run X." but "Want me to start the recommended path now? `/rem-X` would [what running it does]." The matrix above gives the user the bundle and the recommendation; this last sentence offers to act on it AND leaves room to redirect. Wording governed by `output-voice.md` § Closing CTA pattern.

---

## Template

```markdown
## Next Steps — Choose Your Path

**→ Option A: [memorable name]** `[RECOMMENDED FIRST]`
- Findings: [ID, ID, ID, ...]
- Effort: [S/M/L]
- Impact: [concrete consequence]
- Handoff: [self / `/rem-X`]
- Why recommended: [one sentence answering "what do I do Monday morning?"]

**Option B: [memorable name]**
- Findings: [IDs]
- Effort: [S/M/L]
- Impact: [concrete]
- Handoff: [self / `/rem-X`]
- Why deferred: [one sentence — depends on A, lower ROI, requires external prerequisite, etc.]

**Option C: [memorable name]** (if applicable)
- [same fields as B]

**Deferred** (valid but lower priority): [list finding IDs]. [One sentence on why they're parked.]

**Final invitational line:** "Want me to start the recommended path now? `/[skill]` would [what running it does]. Or I can [alternative — adjust / pause / re-run after X]."
```

The final line is the voice layer's responsibility — see `output-voice.md` § Closing CTA pattern for tone (invitational, not declarative; plain hyphens; no marketing language).

---

## Anti-patterns

| ❌ Pattern | Why it fails | Fix |
|---|---|---|
| Flat list: "Run `/rem-X` if Y surfaced" | User has to re-read every finding to decide | Cluster into named paths |
| Single monolithic phased plan ("Phase 1 → Phase 2 → ...") | Gives order but not a scope choice | Present parallel paths; recommend one |
| 4+ options | Decision paralysis; collapse into 2-3 bundles | Merge low-impact paths into "Deferred" |
| No `→ RECOMMENDED FIRST` marker | User has to infer priority | Pick one explicitly |
| Recommendation with no "why" | Feels arbitrary; user ignores it | One-sentence impact-per-effort justification |
| Silently dropping minor findings | User wonders if they were seen | Always include a `Deferred` row |
| Vague effort estimates ("small / medium") | Can't plan the afternoon around that | Use the XS/S/M/L/XL rubric with time ranges |
| "Depends on many factors" in Impact | Zero information | Name the specific consequence |
| No final action line | User still has to decide which command to type | End with one literal next-step line |

---

## When to apply

**Apply to:** audit skills, review skills, assessment skills, QA skills, competitive-analysis skills, research briefs, observability audits — anywhere the skill produces a findings list and the user needs to decide which subset to act on first.

**Do NOT apply to:** skills that produce a single artifact (plan file, diagram, deck, legal doc, scaffold, email sequence, single piece of copy). Those have one natural next step ("review the output") and don't need an options menu.

---

## Skill-specific wiring

Each skill that adopts this contract should:

1. Reference this file in its `## Output Format` or equivalent section: "Next Steps MUST follow the shared contract at `next-steps-contract.md`."
2. Add a Rule enforcing it: "Next Steps MUST be a decision, not a list. See `next-steps-contract.md`."
3. Keep any skill-specific path examples inline (e.g., rem-seo's "Quick Wins Bundle" vs "GEO Rewrite") since those are domain-specific.

The contract is the structure; the content is the skill's responsibility.
