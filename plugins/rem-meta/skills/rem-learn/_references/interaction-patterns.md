# Interaction Patterns (shared across rem-* skills)

Canonical patterns for how rem-* skills interact with the user. Reference this file from any skill's body instead of re-encoding these patterns. Updates here propagate to all consumers.

---

## 1. Scored Options Pattern (AskUserQuestion)

**Rule**: Every AskUserQuestion call MUST present 3-4 deeply-considered options with a recommended choice first. Never ask open-ended questions when the user would benefit from seeing good alternatives.

**Why**: Users (founders, PMs, engineers) often do not know what they want until they see good options. Open-ended questions produce vague answers and slow the flow. Scored options surface Claude's analysis, educate the user, and speed decisions.

**Per-option requirements**:

- **Label**: short and decisive (max 40 chars)
- **Description**: the TRADEOFF, not a restatement of the label. Reference user context when possible ("Best for your 12-week timeline + solo team")
- **Recommended option**: first in array, "(Recommended)" suffix, 1-sentence reason in description explaining why for THIS user
- **Batch questions**: group 2-4 related questions per AskUserQuestion call where possible

### Example (good)

```json
{
  "questions": [{
    "question": "Q1: What's your ambition tier?",
    "header": "Ambition",
    "options": [
      {
        "label": "Lifestyle ($10k MRR) (Recommended)",
        "description": "Solo, bootstrap, profitable. Best for your stated 12-week timeline and $10k capital."
      },
      {
        "label": "SMB SaaS ($100k MRR)",
        "description": "Small team, ~$50k invested. Requires hiring within 6 months."
      },
      {
        "label": "Venture scale ($10M+ ARR)",
        "description": "Raise capital, build team, 7-10 year commitment."
      },
      {
        "label": "Still exploring",
        "description": "Let me ask a few questions to help you decide."
      }
    ]
  }]
}
```

### Exceptions (free-text OK)

- Verbatim capture: "In their own words, what do customers say?"
- Specific identifiers: "What's the company name?"
- Free-form reflection: "Anything else I should know before we proceed?"

### Anti-pattern checklist

- Do NOT include "Other" manually (the tool adds it automatically)
- Do NOT write generic descriptions ("Lifestyle is for one-person shops")
- Do NOT put the recommendation anywhere but first
- Do NOT exceed 4 options (decision fatigue)

---

## 2. Confirmation Checkpoint Pattern

**Rule**: After any phase where downstream work will compound on current output (persona capture, market intel, candidate lists, major decisions), insert a mandatory checkpoint with AskUserQuestion offering "Proceed / Adjust / Restart" type options.

**Why**: Cascading errors are expensive. A 10-second checkpoint after Phase 2 prevents 10 phases of compounding drift.

### Standard checkpoint template

```json
{
  "questions": [{
    "question": "Checkpoint: [what we just built]. Proceed?",
    "header": "Confirm",
    "options": [
      {"label": "Yes, proceed (Recommended)", "description": "[Summary of what was captured]. Move to next phase."},
      {"label": "Adjust [specific aspect]", "description": "Modify one thing before moving on."},
      {"label": "Redo this phase", "description": "Start this phase over with different inputs."},
      {"label": "Go back one phase", "description": "I noticed something in the previous phase."}
    ]
  }]
}
```

### Where to place checkpoints

- After any interview-derived output (personas, asymmetries, pain inventory)
- After any external-research summary (market intel, competitive scan)
- After any list the user will commit to (candidates, features, decisions)
- BEFORE any destructive or expensive step (file writes, subagent dispatch)

### Where NOT to place checkpoints

- After trivial confirmations ("found 3 files, continue?")
- After every single question (too many interrupts)
- Between phases where user input already drove the transition

---

## 3. Confidence Tagging Protocol

**Rule** (per user's global CLAUDE.md): Every factual claim where the user might act on the information gets a confidence tag inline. Format: `[C: N% — BASIS]`.

| Range | Label | Basis |
|---|---|---|
| 90-100% | VERIFIED | Read file / ran command / searched THIS session |
| 70-89% | STRONG | General knowledge + pattern match this session, OR stable well-known fact |
| 40-69% | MODERATE | Inference, docs not re-checked — verify before acting |
| 1-39% | LOW / GUESS | Speculation, unfamiliar territory — NOT presented as fact |

### When to tag

- Market size / pricing / competitive claims
- Tool / API / library behavior claims
- Recommendations user might act on
- Cost / timeline estimates

### When to skip

- Narration of your own actions ("I'll read the file")
- Direct tool output (output speaks for itself)
- Opinions explicitly framed as opinions
- Trivially verifiable in same response

### Compound claims rule

If claim A rests on claim B, the compound inherits claim B's confidence. State that. "Pricing hypothesis is $299 [C: 80%], but depends on CAC estimate [C: 40%] — therefore whole napkin is [C: 40%]."

### Weakest-link rule

When a response has multiple claims at different confidence levels, surface the LOWEST in the summary. Do not bury a 30% guess inside a paragraph of 90% verified facts.

---

## 4. Shared-State Artifact Protocol (`.agents/` directory)

**Rule**: Skills that produce durable output write to `.agents/*.md` files using a stable schema so downstream skills can consume them without re-interviewing the user.

### Canonical files

| File | Owner | Consumers |
|---|---|---|
| `.agents/product-marketing-context.md` | rem-context (seeded by rem-startup-idea) | rem-launch, rem-competitor, rem-pricing, rem-ads, rem-outreach, rem-social, rem-sales, rem-email-sequence, rem-cro, rem-churn, rem-analytics, rem-content-strategy |
| `.agents/startup-thesis.md` | rem-startup-idea | rem-prd, rem-challenge, rem-review-product |
| `.agents/validation-plan.md` | rem-startup-idea | User runs externally |
| `.agents/kill-criteria.md` | rem-startup-idea | User enforces; rem-learn references |
| `.agents/competitive-intelligence.md` | rem-competitor | rem-launch, rem-sales, rem-ads |
| `.agents/pricing-strategy.md` | rem-pricing | rem-launch, rem-cro, rem-sales |
| `.agents/launch-plan.md` | rem-launch | rem-ads, rem-social, rem-outreach, rem-email-sequence |

### Consumer behavior

Before any downstream skill asks the user for context they need:
1. Check if the relevant artifact exists
2. If exists: read it, use it, skip the interview
3. If missing: warn the user ("Run /rem-X first for best results") and offer degraded mode

### Producer behavior

- Always write the file on skill completion (not conditionally)
- Follow the schema so downstream parsing works
- Date the file (frontmatter or top)
- Tag uncertain fields `[ASSUMPTION: verify]`

---

## 5. Closing Summary Pattern

**Rule**: No skill ends without a closing summary that orients the user to what was produced and what to do next. "Done" is not enough — the user needs a concrete, invitational next step.

> **Voice note.** The wording inside this structure is governed by `output-voice.md`. CTAs are invitational ("Want me to do X next?"), not declarative ("Run X."). Plain hyphens, not em-dashes. Translate skill-internal jargon before it reaches the user.

### Required elements

1. **What just happened** (one human sentence, plain language - what changed and why it matters to the user)
2. **Files / artifacts** (absolute paths, with what each is for)
3. **What I'd do next** (ONE specific recommendation, framed as an invitation, with the why)
4. **Relevant reminders** (only if there are real ones - deadlines, dependencies, kill dates)
5. **Invitation to act or redirect** (last line offers to do the next step OR to adjust the path)

### Template

```markdown
## Done

[1-2 sentence summary of what changed, in plain language. Reference artifacts by purpose, not just path.]

**Files / artifacts:**
- `/path/to/file1.md` - [what it's for]
- `/path/to/file2.md` - [what it's for]

**What I'd do next:** [ONE recommendation with the why.]
`[literal command]` - [what running it will do for you]

[Optional reminders - only real ones.]

Want me to [do the recommended next step] now, or would you rather [adjust / pause / pick a different path]?
```

Avoid: rigid "Skill complete." sign-offs, multi-bullet "next commands" menus that force the user to choose, marketing language ("now your codebase is comprehensively audited").

---

## 6. Mode Parsing Convention

**Rule**: Skills that accept `$ARGUMENTS` should parse standard mode flags consistently so users can predict behavior across skills.

### Common modes

- `validate <thing>` — skip discovery, jump to evaluation
- `quick` — abbreviated flow, fewer phases
- `deep` or `comprehensive` — longer flow, more research
- `resume` — check for prior artifacts and continue
- `update` — refresh existing output instead of rewriting
- `from-<source>` — start from a specific entry point (e.g., `from-pain`)

Parse in Phase 0 (silent) before showing any phase headers to the user. Reject unknown modes with a helpful message showing valid options.

---

## 7. Phase Header Convention

**Rule**: Long multi-phase skills show progress via ASCII phase headers — and EVERY header is followed by a plain-English line that explains the work in user terms. The header alone is decoration; the line below is the actual communication.

### Format

```
━━━━ SKILLNAME [N/TOTAL] PHASE-NAME ━━━━
[One sentence in plain language: what is happening, and why it matters for the user's request.]
```

Example:

```
━━━━ AUDIT [3/8] CODE QUALITY ━━━━
Looking for duplicated logic, oversized files, and dead code in the changed paths.
Skipping the parts your linter already covers.
```

- `SKILLNAME` short form (e.g., STARTUP, SOLVE, RESEARCH, AUDIT, PLAN)
- `N/TOTAL` so users see progress
- `PHASE-NAME` in caps, short (max 24 chars) - this is the *internal* label
- The line below the header is the user-facing explanation - it follows the voice rules in `output-voice.md` (no internal jargon, no `Phase N.M` references, plain language)

Phase 0 (silent/recon) does NOT get a header — user should not know about silent work.

**Anti-pattern:** header-only narration. `━━━━ PLAN [3/8] PRIOR-ART AUDIT ━━━━` with no follow-up sentence is illegible to anyone who hasn't read the SKILL.md.

---

## How skills should reference this file

In the skill body, near the top:

```markdown
## Interaction patterns

This skill uses the shared interaction patterns from `interaction-patterns.md`:
- Scored options on every AskUserQuestion (section 1)
- Confirmation checkpoints after Phases X, Y (section 2)
- Confidence tags on all market/competitive claims (section 3)
- Writes shared artifacts to `.agents/` (section 4)
- Closing summary per section 5

This skill also follows the shared output-voice contract at `output-voice.md`. The structures above govern LAYOUT; output-voice governs the WORDS the user reads inside those structures.
```

No need to re-encode the patterns themselves. Just declare compliance and point to the relevant sections.
