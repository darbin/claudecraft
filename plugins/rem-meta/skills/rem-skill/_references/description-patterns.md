# Description Optimization

The description is the ONLY field the routing model sees when deciding to load a skill. A great skill with a bad description is invisible. This file captures the patterns that make descriptions fire correctly.

---

## The anatomy of a high-triggering description

```
{{VERB PHRASE}} for {{DOMAIN}}. {{MECHANISM / DIFFERENTIATOR}}.
Use when the user says "{{trigger-1}}", "{{trigger-2}}", ..., or {{situational-trigger}}.
```

Three jobs, in order:
1. **Sentence 1 — what it does** (verb-first, no "this skill is" throat-clearing)
2. **Sentence 2 — why it's different** (mechanism, output shape, or scope that separates it from siblings)
3. **Sentence 3 — trigger phrases** (literal strings the user might type, 5-8 of them)

---

## Before / After rewrites

### Example 1 — The vague opener

**BEFORE** (triggers rarely):
> Helps with testing. Can generate tests and analyze coverage.

**AFTER** (triggers reliably):
> Test strategy, generation, and quality audit. Analyzes untested code paths, generates tests matching project patterns, reviews existing test quality, and identifies coverage gaps. Use when the user says "write tests", "add tests", "test this", "check coverage", "review tests", or "what's untested".

**What changed:** Verbs up front. Mechanism named ("matching project patterns"). Five literal trigger phrases.

---

### Example 2 — The "what it is" trap

**BEFORE** (talks about itself):
> This is a skill for content strategy. It uses a strategic framework and helps build editorial plans.

**AFTER** (talks about what the user wants):
> Content strategy and editorial planning engine. Content strategy, content plan, content calendar, topic clusters, keyword research, editorial calendar, content audit, content scoring, lead magnets, engineering-as-marketing, content repurposing. Builds strategy-first content programs tied to business goals, not random blog posts.

**What changed:** Removed "this is a skill for". Packed the second sentence with synonyms users actually type. Last line is the differentiator ("strategy-first... not random blog posts").

---

### Example 3 — Missing differentiator causes sibling overlap

**BEFORE** (overlaps with rem-challenge):
> Reviews a feature or plan for product concerns and scope issues.

**AFTER** (differentiated):
> Review a feature or plan from a product/business lens. Evaluates scope decisions (expand, hold, or reduce), identifies the 10-star version vs MVP, checks product-market fit signals, and challenges assumptions. Complementary to rem-review-plan (technical) — this focuses on "are we building the right thing?" Use when the user has a plan and wants a product review, or says "is this the right scope?", "should we expand this?", "product review".

**What changed:** Explicit differentiation ("Complementary to rem-review-plan... focuses on"). Names a concrete artifact ("10-star version vs MVP"). Quotes user phrases verbatim.

---

### Example 4 — Over-generic trigger words cause false positives

**BEFORE** (fires for unrelated queries):
> Helps you write, edit, and improve code. Use when you need help with code.

**AFTER** (scoped):
> Systematic safe refactoring with verification at each step. Resolves DRY violations, splits large files, extracts patterns, removes dead code, and aligns conventions — all while preserving behavior. Use when the user says "refactor", "clean up", "extract", "simplify", "DRY this up", or after rem-audit/rem-review-code identifies issues to fix.

**What changed:** Removed "code" and "help" as trigger words. Added specific operations ("DRY violations", "splits large files"). Named the invariant ("preserving behavior").

---

### Example 5 — Hiding the trigger phrases

**BEFORE** (triggers bury the lede):
> A comprehensive tool that assists with many forms of written communication including emails for marketing purposes such as drip sequences and retention flows.

**AFTER** (triggers surface):
> Email marketing automation - sequences, drip campaigns, welcome series, onboarding flows, nurture sequences, trial conversion, dunning/failed payment recovery, win-back, retention, and upgrade expansion emails. Behavioral triggers, timing optimization, churn prevention, smart retry logic.

**What changed:** Dropped the prose wrapper ("A comprehensive tool that..."). The list IS the trigger surface — users say "drip campaign" and "dunning" verbatim.

---

## Trigger word taxonomy

**Name synonyms** — same thing, different words (use ≥3):
- "tests" / "test coverage" / "write tests" / "untested code"
- "refactor" / "clean up" / "DRY this up" / "extract"

**Verb families** — variations on the action:
- "create" / "new" / "build" / "generate" / "scaffold"
- "review" / "audit" / "check" / "score" / "evaluate"

**Output-shape words** — what the user will call the artifact:
- "PRD", "spec", "requirements document", "feature spec"
- "plan", "implementation plan", "task breakdown"

**Situational triggers** — phrases that describe a state, not an action:
- "before any rem-launch/rem-pricing invocation when no context file exists"
- "at the start of any work session"
- "when the user has a bug that won't reproduce"

---

## Anti-patterns — descriptions that don't trigger

| Anti-pattern | Why it fails | Fix |
|---|---|---|
| "This skill helps with X" | Talks about itself, not the user's words | Lead with a verb |
| "Assists users with various X needs" | Zero trigger phrases | Quote real user phrases |
| Single trigger word like "testing" | No synonym coverage | List 5+ synonyms |
| >500 characters | Gets truncated / ignored | Compress to 3 sentences max |
| Generic words like "code", "file", "help" | Fires on everything → routing model learns to ignore it | Scope to the actual domain |
| Missing differentiator | Overlaps with siblings, routing picks randomly | State "distinct from rem-X because Y" |
| Trigger phrases paraphrased | Routing matches on literal substring | Quote what the user types |

---

## The triggering mental test (run every time)

Write 10 queries before you publish:

**5 that SHOULD fire the skill:**
1. "Can you {{most-direct-phrasing}}?"
2. "I need to {{synonym-of-action}}."
3. "Please {{related-verb}} my {{output-word}}."
4. "{{jargon-the-user-uses}}"
5. "Help me with {{situational-description}}"

**5 that should NOT fire:**
1. A query that uses one of your trigger words in a different domain
2. A sibling skill's core use case
3. A generic "help me" request
4. A tangentially related but off-scope request
5. A "how does X work" question (usually not skill-worthy)

If any of the 5 "should" fail OR any of the 5 "shouldn't" succeed, the description needs work.
