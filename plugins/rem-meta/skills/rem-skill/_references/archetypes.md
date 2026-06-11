# Skill Archetypes

Every effective skill matches one of five archetypes. Identifying the archetype BEFORE writing determines body structure, freedom level, and output format.

---

## 1. Mindset Skill

**Purpose:** Changes how Claude THINKS about a problem. Heavy on principles, philosophy, decision frameworks. Light on procedure.

**Body structure:** Philosophy > Anti-patterns > Examples > Rules (no numbered phases)

**Freedom level:** High. Claude applies the mindset to whatever the user brings.

**Example skills:** `rem-challenge` (forced-disagreement devil's advocate), `rem-copy` (anti-AI copywriter voice)

**Telltale sign:** The skill's value is a point of view, not a workflow.

---

## 2. Navigation Skill

**Purpose:** Routes the user or helps them decide WHICH tool/approach to use.

**Body structure:** Decision trees > Comparison tables > Examples

**Freedom level:** Low on the routing decision, high on the recommendation.

**Example skills:** the `skill-routing.md` shared reference (situation → skill mapping)

**Telltale sign:** The skill reduces to "given X situation, use Y".

---

## 3. Philosophy Skill

**Purpose:** Encodes a specific school of thought or methodology for a domain.

**Body structure:** Principles > Common failures in this school > Worked example > Rules

**Freedom level:** Medium. Principles bind, application is free.

**Example skills:** `rem-refactor` (preserve-behavior discipline), `rem-review-ux` (Nielsen heuristics)

**Telltale sign:** A practitioner in the field would recognize the methodology by name.

---

## 4. Process Skill

**Purpose:** Runs a reproducible workflow with distinct phases, gates, and outputs.

**Body structure:** Phase 0 (load context) > Phase 1..N (numbered phases) > Output template > Rules

**Freedom level:** Low on the process, medium on the content within each phase.

**Example skills:** `rem-plan`, `rem-execute`, `rem-prd`, `rem-skill` itself

**Telltale sign:** The skill produces a consistent artifact shape every time.

---

## 5. Tool Skill

**Purpose:** Deep knowledge of a specific tool / API / library that Claude doesn't have detailed up-to-date knowledge of.

**Body structure:** Capabilities > Decision trees for when/how > Gotchas specific to this tool > Rules

**Freedom level:** Medium. The tool constrains, the application varies.

**Example skills:** `claude-api` (Anthropic SDK specifics), `rem-mcp` (Model Context Protocol)

**Telltale sign:** The skill would be replaced by better training data if the tool were widely documented.

---

## Archetype selection decision tree

```
Is the skill's value a point of view / mindset?
  YES → MINDSET
  NO ↓
Does the skill mainly ROUTE between other tools/skills?
  YES → NAVIGATION
  NO ↓
Is there a specific named methodology the skill encodes?
  YES → PHILOSOPHY
  NO ↓
Does the skill produce a reproducible artifact with a consistent shape?
  YES → PROCESS
  NO ↓
Is the skill deep knowledge of a specific external tool?
  YES → TOOL
  NO → The skill may not be needed — challenge its existence
```

---

## Cross-archetype anti-patterns

**Mixing archetypes blurs the skill:**
- A Mindset skill with numbered phases becomes a wooden Process. Drop the phases.
- A Process skill with only principles becomes a Mindset with no teeth. Add phases.
- A Tool skill that explains a well-documented tool is just a Tutorial. Delete it.

**The archetype determines the Rules section:**
- Mindset rules = principles ("ALWAYS disagree first")
- Process rules = gates ("NEVER skip Phase 0")
- Philosophy rules = methodology invariants ("preserve behavior")
- Navigation rules = routing ("if X situation, route to Y")
- Tool rules = gotchas ("NEVER call X without Y")

---

## How to use this in CREATE mode

After Phase 1 (intent capture):
1. Ask "which archetype does this fit?" using the decision tree above
2. Read the example skills for that archetype to match body structure
3. Pick the matching Rules section style
4. If the skill seems to span 2 archetypes, the scope is probably too broad — split it or pick one
