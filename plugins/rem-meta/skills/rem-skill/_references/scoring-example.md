# Worked Scoring Examples

Calibration anchors for the 8-dimension rubric. Read these before scoring a new skill so your numbers are grounded, not vibes.

---

## Example A — A-grade skill: rem-plan (hypothetical score)

### Score: 112/120 (Grade A)

| Dimension | Score | Evidence |
|---|---|---|
| Knowledge Delta | 18/20 | Greenfield-fallacy framing, verification primitives, risky-assumption naming — all expert moves Claude wouldn't default to |
| Mindset + Procedures | 14/15 | Philosophy section + decision trees + Phase 0 context load |
| Anti-Pattern Quality | 13/15 | Named anti-patterns (greenfield fallacy, fake tests) with reasons; could use one more concrete before/after |
| Specification Compliance | 14/15 | Strong description with 4 trigger phrases + differentiator; allowed-tools scoped; argument-hint helpful |
| Progressive Disclosure | 14/15 | SKILL.md ~350 lines; heavy content in `plan-contract.md` |
| Freedom Calibration | 13/15 | Rigid on the task contract (structured output consumed by rem-execute), free on content |
| Pattern Recognition | 9/10 | Clean Process archetype |
| Practical Usability | 13/15 | Phase 0.5 risky-assumption + reviewer dispatch + clear output template |

**Verdict: EXCELLENT** — ship as-is.

---

## Example B — C-grade skill (reconstructed from typical weak skill)

### Score: 76/120 (Grade C)

| Dimension | Score | Evidence |
|---|---|---|
| Knowledge Delta | 10/20 | 40% of content explains basic concepts Claude already knows (what testing is, how tests work) |
| Mindset + Procedures | 8/15 | Steps are mechanical ("run the tests, fix the failures") with no decision points |
| Anti-Pattern Quality | 5/15 | "Be careful with flaky tests" — vague, no concrete example |
| Specification Compliance | 11/15 | Description triggers on too-generic words ("test", "quality") causing false positives |
| Progressive Disclosure | 13/15 | Under 400 lines, but because the skill is thin, not because of discipline |
| Freedom Calibration | 9/15 | Structured output expected but no template provided |
| Pattern Recognition | 7/10 | Process archetype, but body is partially Mindset-shaped (principles scattered in phases) |
| Practical Usability | 13/15 | Has some examples but no worked scoring or checklists |

**Verdict: NEEDS WORK** — rewrite Knowledge Delta, Anti-Patterns, and Description before publishing.

---

## Example C — Self-dogfood: rem-skill (this skill)

### Score: 113/120 (Grade A)

| Dimension | Score | Evidence |
|---|---|---|
| Knowledge Delta | 19/20 | Walked SKILL.md top-to-bottom tagging E/R. All sections E: kill-signal gate, evidence-first-then-number rule, 10-query triggering test, dogfood rule, concrete detection table. References are 100% domain expertise. ~95% E. |
| Mindset + Procedures | 14/15 | Mode-resolution tree in Phase 0, kill-signal gate in CREATE Phase 1, archetype tree in `archetypes.md`, evidence-first scoring protocol, +6 no-regression rule in IMPROVE. Every phase has judgment calls. |
| Anti-Pattern Quality | 14/15 | 9 failure patterns with concrete before/after in `anti-patterns.md` (orphan refs, vague warnings, freedom mismatch all have code-level examples). Rules section has 6 NEVERs with specific mechanisms. |
| Specification Compliance | 13/15 | Description ~420 chars with 8 literal trigger phrases + differentiator ("distinct from..." style via archetype language). Minimal allowed-tools. Small ding: description could be 50 chars tighter. |
| Progressive Disclosure | 15/15 | SKILL.md 277 lines, 6 `` files, every mentioned file exists. Reference Files section explicitly says when to load each. |
| Freedom Calibration | 14/15 | Process archetype — rigid on output templates (EVALUATE report, IMPROVE diff) because downstream users need consistency; free on content within phases. |
| Pattern Recognition | 10/10 | Clean Process archetype; matches rem-plan / rem-execute body conventions exactly. |
| Practical Usability | 14/15 | EVALUATE + IMPROVE output templates, decision trees, worked A/C/self scoring examples, 10-query triggering test, template skeleton, CREATE walkthrough. |

**Verdict: EXCELLENT** — dogfoods its own rubric, ship.

---

## Calibration rules per dimension

### Knowledge Delta (0-20)

| Content ratio (expert : redundant) | Score |
|---|---|
| 90/10 — almost entirely non-obvious | 18-20 |
| 70/30 — solid expert content, some padding | 14-17 |
| 50/50 — half tutorial | 10-13 |
| 30/70 — mostly explaining basics | 5-9 |
| <30% expert | 0-4 — shouldn't exist |

**Tagging protocol:** Mark each top-level section E (expert knowledge) or R (redundant with Claude's base knowledge). Expert % = lines in E sections / total lines. Under 70% expert = score ≤13.

### Mindset + Procedures (0-15)

| Has | Points |
|---|---|
| Decision tree or judgment call at each phase | +5 |
| Philosophy / principles section with reasons | +4 |
| Named mental model the skill teaches | +3 |
| Gates that stop-and-check before moving on | +3 |

### Anti-Pattern Quality (0-15)

| Anti-pattern quality | Points per pattern |
|---|---|
| Concrete before/after with a reason from failure | +3 |
| Named anti-pattern with a specific example | +2 |
| Named without example ("don't do X") | +1 |
| Vague warning ("be careful") | 0 |

Cap at 15.

### Specification Compliance (0-15)

| Check | Points |
|---|---|
| Valid frontmatter with all required fields | +3 |
| Description has 5+ trigger phrases | +3 |
| Description names differentiator vs siblings | +3 |
| allowed-tools minimal (no unused tools) | +2 |
| argument-hint matches the skill's `$ARGUMENTS` usage | +2 |
| Description under ~400 chars | +2 |

### Progressive Disclosure (0-15)

| Check | Points |
|---|---|
| SKILL.md < 400 lines | +5 |
| Heavy content in `` (not inline) | +4 |
| Every mentioned `` file exists | +3 |
| References are LOADED on demand (not dumped upfront) | +3 |

### Freedom Calibration (0-15)

| Archetype vs constraint style | Points |
|---|---|
| Creative (Mindset/Philosophy) with principles + forbidden patterns | +15 |
| Creative with rigid templates | -5 penalty |
| Structured (Process/Tool) with exact template | +15 |
| Structured with vague "produce X" | -5 penalty |

### Pattern Recognition (0-10)

| Check | Points |
|---|---|
| Matches one of the 5 archetypes cleanly | +7 |
| Body structure matches archetype expectations | +3 |
| Archetype confusion (Mindset-shaped Process, etc.) | -3 penalty |

### Practical Usability (0-15)

| Has | Points |
|---|---|
| Output template the user can recognize | +4 |
| Decision trees at branching points | +3 |
| Worked example somewhere | +3 |
| Checklists for repeatable subtasks | +3 |
| Edge case handling called out | +2 |

---

## The scoring process itself

1. **Read the full SKILL.md** and any loaded ``
2. **Tag sections E/R** as you go — this alone takes Knowledge Delta from guess to measurement
3. **Score each dimension with evidence** — write the evidence line BEFORE the number, otherwise you rationalize
4. **Sum → grade** (A ≥108, B ≥96, C ≥84, F <84)
5. **Identify the 3 lowest-scoring dimensions** — those become the improvement targets

Do not skip the evidence step. A rubric without evidence is a vibe check.
