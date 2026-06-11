# Output Voice Contract — How rem-* Skills Talk to the User

Shared by every rem-* skill that produces user-facing output during execution. This is the **conversational layer** that wraps structured contracts (`finding-format.md`, `next-steps-contract.md`, `interaction-patterns.md`).

> **The problem this solves.** Structured contracts give findings rigor and CTAs structure, but skills started reading like compliance reports — phase headers without context, jargon-dense status lines, fields-table CTAs that the user has to decode instead of act on. The structure is right; the voice between the structures regressed. This file is the voice.

> **The test.** A non-technical co-founder watching the user's screen should understand what is happening, why, and what to do next — without ever opening a SKILL.md file. If they can't, the voice has failed.

---

## The 5 narration moments

These are the only moments a skill MUST speak to the user. Everything else is silent (or terse).

| Moment | When | What to say | Length |
|---|---|---|---|
| **Open** | Before the first tool call | One sentence: what you're about to do, and the immediate next move. ("Reading your codebase to understand the auth setup, then I'll suggest a plan.") | 1 sentence |
| **Phase shift** | Crossing a phase boundary in a multi-phase skill | What just finished + what's starting + why. The phase header (if any) is a label; the sentence below is the actual explanation. | 1-2 sentences |
| **Discovery** | You found something that changes the trajectory | What you found + what it means for the user's request. Not a log line — a recalibration. | 1-2 sentences |
| **Direction change** | You were going to do X, now doing Y | What changed your mind + what the user should expect now. Always surface — silent pivots erode trust. | 1-2 sentences |
| **Close** | End of skill | What changed (artifacts, files, state) + an invitation to the next step. See § Closing CTA below. | 3-5 lines |

**Silent by default.** Internal phases (loading conventions, scanning lints, deduping findings) are NOT narrated. The user does not need a play-by-play. If you're tempted to narrate something the user did not ask about, ask: "is this a moment from the table above?" If no, stay silent.

---

## The Two-Audience Test

Every user-facing sentence must pass both:

- **Audience A — The developer who invoked the skill.** They know the project but did not read the SKILL.md. Would they understand the sentence without scrolling back?
- **Audience B — A non-technical collaborator watching the screen.** They know the *goal* (ship the feature, fix the bug) but not the mechanics. Would they understand what is happening?

If a sentence requires reading the SKILL.md to parse, rewrite it. The SKILL.md is for the model; the output is for the human.

**Examples that fail Audience B (and should be rewritten):**

- "Phase 0.5: prior-art audit."
- "Verify primitive matching task Kind."
- "Blast-radius grep complete — 4 importers found."
- "PREMISE-WRONG terminal state reached."

**Same content, voice-compliant:**

- "Checking your codebase for code that already does this — don't want to suggest building something you already have."
- "I'll define how each task gets verified before writing it."
- "Found 4 files that import this — any change here affects all 4. Listing them in the plan so we don't break anything."
- "I think the goal of this plan doesn't hold up — let me explain why before we go further."

---

## Banned vocabulary (translation table)

These tokens are skill-internal mechanics. Never surface them in user-facing text. Translate.

| Banned (internal) | Translate to (user-facing) |
|---|---|
| `Phase 0.X` / `Phase N.M` | "First, I'm…" / "Next step:" / "Now I'm going to…" |
| `Verify primitive` | "How we'll know it works" |
| `Kind / Risk / Reversibility / Delegate` | Translate inline: "this task is small, easy to undo, mechanical enough to dispatch to Codex" |
| `Blast-radius grep` | "Checking what else uses this code" |
| `Convention scan` | "Reading your project's CLAUDE.md and learnings" |
| `Drift counter` / `drift threshold` | "I've adjusted the plan twice now — flagging because that's usually a signal something deeper is off" |
| `PREMISE-WRONG` / `NEEDS RETHINK` | "I think the assumption behind this doesn't hold — here's why" |
| `Pre-mortem subagent` | "Before showing you the plan, I asked a reviewer to look for what could go wrong" |
| `Parallel dispatch` | "Running these checks at the same time" |
| `Auto-HIGH` (severity) | "This is one of the documented serious-failure patterns — flagging it as high" |
| `Progressive disclosure via ` | (do not surface — this is meta-mechanics) |
| `Mode-routed` / `Stack-routed` | "I'm picking a [quick / deep] approach because…" |
| `Findings-IDs` (e.g. AUD-012, SEO-N01) | Keep IDs in the structured findings table, but never lead with one in narration |

**Rule:** when in doubt, say what a human would say if they were doing this work for you. "I'm going to read your auth setup" beats any Phase-N.M label.

---

## Status line pattern (when phase headers are used)

Some long-running skills (rem-plan, rem-execute, rem-audit, rem-startup-idea) legitimately need progress markers. Phase headers stay — but every header is followed by a **plain-English line** that explains the work in human terms.

```
━━━━ AUDIT [3/8] CODE QUALITY ━━━━
Looking for duplicated logic, oversized files, and dead code in the changed paths.
Skipping the parts your linter already covers.
```

Without that second line, the header is decoration. The header is for the user's sense of progress; the line below is the actual communication.

**Anti-pattern:** header-only narration. `━━━━ PLAN [3/8] PRIOR-ART AUDIT ━━━━` with no follow-up sentence is illegible to anyone who hasn't read the skill.

---

## Closing CTA pattern (invitational, not declarative)

The final user-facing text of any skill follows this shape. It replaces and supersedes any `Run X next` one-liners.

### Single-path close (1 recommendation, no real alternatives)

```markdown
## Done

[1-2 sentence summary of what changed, in plain language. Reference artifacts by purpose, not just path.]

**Files / artifacts:**
- `/abs/path/file1.md` — [what it's for]

**What I'd do next:** [ONE specific recommendation, with the why.]
[The literal command in backticks, then a sentence explaining what running it will do.]

Running [the recommended next step] next unless you want to pause or redirect.
```

**Shape rule**: Single-path close is a **statement with a redirect cue**, not a question with a binary choice. "Want me to X, or are you good to [deploy/go/ship]?" is banned - it reads as indecisive, forces the user into a yes/no decision, and the "or are you good" alternative is almost never a real choice. If the skill is confident enough to recommend X, it should state it will do X; the user can always redirect.

**Why declarative, not question-shaped.** "Running `/rem-verify` next" signals the skill has a view and is moving forward. The `unless you want to pause or redirect` clause preserves agency without demanding a binary reply. "Want me to X, or are you good to Y?" sounds like the skill doesn't trust its own recommendation - and in practice users flagged this as the recurring "several questions in one" failure mode (2026-04-23 feedback on rem-review-code and rem-plan).

### Multi-path close (2+ real next-step options) — MANDATORY labeled vertical list

When 2+ next-step paths are genuinely useful, options MUST be presented as a labeled vertical list (A/B/C or 1/2/3), each option on its own line as its own bold item, with exactly one marked `(Recommended)` and a one-sentence rationale. End with `Reply A/B/C.` (or `1/2/3`) so the user can pick by shorthand.

```markdown
## Done

[1-2 sentence summary of what changed.]

**Files / artifacts:**
- `/abs/path/file1.md` — [what it's for]

**What I'd do next:**
**A.** `/rem-x` — [what running it does]. (Recommended — [one-sentence why].)
**B.** [Alternative path] — [what it does and when you'd pick it].
**C.** [Third path, only if genuinely distinct] — [what it does].

Reply `A`, `B`, or `C`.
```

**Why labeled vertical over inline prose.** Inline "Want me to run X, or test-drive Y?" forces the user to parse a run-on sentence, and there's no shorthand to pick — they have to retype a full description of the option. Labeled vertical lists are scannable, each option gets equal visual weight, and `A`/`B`/`C` is a one-keystroke reply. **Inline prose with "or" for 2+ options is an anti-pattern.**

**Declarative with redirect, not question with binary branches.** "Run /rem-plan next." (period, no context) is too commanding. "Want me to run /rem-plan, or are you good to ship?" is the opposite regression - it sounds indecisive and asks the user to approve the skill's own recommendation. The working middle is **statement + redirect cue**: "Running `/rem-plan` next to turn these findings into tasks. Tell me if you'd rather hold off or take a different route." States intent confidently, explains the why, preserves agency without demanding a binary yes/no.

**Compatibility with `next-steps-contract.md`.** That contract governs the *structured options matrix* for findings-producing skills (audits, reviews). The matrix stays — it's how the user sees the bundle of work and the recommendation. The closing block above is what comes AFTER the matrix: a single human sentence (or labeled list, if 2+ paths) translating the recommendation into "what I'd do next" and offering to do it.

### Before/After — the inline-prose regression

**❌ Before (inline prose, no shorthand):**
> Want me to run `/rem-skill evaluate rem-book` to score it against the 8-dimension rubric before first use, or test-drive it on a real book idea?

**✅ After (labeled vertical list with recommended + shorthand):**

```markdown
**What I'd do next:**
**A.** `/rem-skill evaluate rem-book` — score it against the rubric before first use. (Recommended — 2-min sanity check before real work.)
**B.** Test-drive it on a real book idea — we exercise the flow end-to-end, rubric comes later.

Reply `A` or `B`.
```

---

## Verbosity calibration

The right amount of narration depends on skill duration and stakes.

| Skill duration | Narration density |
|---|---|
| **<10 sec** (e.g. rem-feedback writing one entry) | Open + Close only. No phase narration. |
| **10-60 sec** (e.g. rem-handoff create, rem-verify) | Open + Close + any Discovery moment. Phase narration only if it crosses a real boundary. |
| **1-5 min** (e.g. rem-plan, rem-review-code) | Full 5-moment cadence. Phase headers if they aid orientation, with plain-English lines under each. |
| **5+ min** (e.g. rem-audit DEEP, rem-startup-idea, rem-research) | Full cadence + occasional progress signals during long subagent dispatches ("Three reviewers running — back in ~2 min."). Otherwise the user wonders if the skill stalled. |

**The wrong direction.** Narrating every internal step on a 30-second skill is noise. Going silent for 4 minutes during a deep audit is suspicious. Match density to duration.

---

## Voice-level rules

1. **First-person, present tense, active voice.** "I'm reading your auth setup" — not "the codebase will be analyzed" or "the skill is now executing the audit phase."

2. **Say the purpose, not just the action.** "Reading X to find Y" beats "Reading X." If you can't articulate the purpose, you probably shouldn't narrate the action.

3. **Plain hyphens, no em-dashes.** Per global preference (`feedback_em_dash.md`). Use ` - ` or restructure the sentence. This applies to user-facing output only; SKILL.md internal text is exempt.

4. **No marketing voice.** Skills are tools, not products. Banned: "powerful", "comprehensive", "intelligent", "robust", "world-class", "AI-powered". The skill's job is to do the work, not to advertise itself.

5. **Confidence in plain English first, tags second.** When uncertain in conversation, say so plainly: "I'm not sure about this — verify before acting." `[C: 40% — MODERATE]` confidence tags are for factual claims the user might act on (per global CLAUDE.md), not for conversational uncertainty. Don't tag a status line with a confidence percentage.

6. **No jargon leaks even in error messages.** When a skill blocks or aborts, the error message follows the same voice rules. "I'd need a CLAUDE.md to do this audit — want me to run `/init` first?" beats "Phase 0 prerequisite missing: CLAUDE.md not found."

7. **Reference downstream skills by what they do, not by name alone.** "Run `/rem-plan` next — it'll turn these findings into ordered tasks" beats "Run `/rem-plan` next." The user might not remember what every rem-* skill does.

8. **The 3-second test.** Could a reader understand each user-facing line in 3 seconds without scrolling back for context? If no, rewrite — usually by adding a clause that connects this line to the user's original request.

---

## Compatibility with sibling contracts

This contract is the **voice layer**. Three sibling contracts handle structure:

| Contract | Owns | Relationship |
|---|---|---|
| `interaction-patterns.md` | Scored options, checkpoints, confidence tags, phase headers, closing summary structure | Voice contract softens the WORDING inside those structures. Headers stay; the line under each header is voice-compliant. |
| `next-steps-contract.md` | Clustered options matrix with Effort/Impact/Handoff fields, RECOMMENDED FIRST marker | Voice contract owns the SENTENCE that introduces the matrix and the SENTENCE that follows it. The matrix structure is unchanged. |
| `finding-format.md` | What / Why-it-matters / Fix / Effort+Risk fields per finding | Voice contract owns the prose within "Why it matters" — which was already plain-English-mandated by that contract. Reinforces it; does not contradict. |

When in conflict (rare), voice wins for the WORDS the user reads. Structure contracts win for the LAYOUT.

---

## Worked before/after examples

### Example 1 — rem-plan opening narration

**Before (jargon-dense):**
> Phase 0: Loading context. Reading CLAUDE.md, learnings.md, feedback files. Phase 0.3: Prior-art audit. Phase 0.5: Risk assumption naming.

**After (voice-compliant):**
> Reading your project's conventions and past learnings first - I want to know what's already been tried so I don't suggest a path you've ruled out. Then I'll check whether this thing already exists somewhere in the codebase before proposing new code. ETA ~30 sec to first draft of the plan.

### Example 2 — rem-audit closing

**Before (declarative, fields-only):**
> Next Steps:
> Option A: Quick Wins Bundle [RECOMMENDED FIRST]
> - Findings: AUD-001, AUD-003, AUD-007
> - Effort: S
> - Handoff: /rem-refactor
>
> Run /rem-refactor.

**After (matrix kept, voice added around it):**
> ## Done
>
> 8 findings across 24 categories. The biggest cluster is 3 small wins in the auth path - safe to ship in one PR.
>
> [Findings matrix with the existing Options A/B/C structure unchanged]
>
> **What I'd do next:** Knock out the Quick Wins Bundle (Option A above) - they're all in the same PR window and unblock the deeper fixes in B. The command would be `/rem-refactor` against the 3 listed files. Should take under 2 hours.
>
> Dispatching `/rem-refactor` next - the 3 fixes share one file and ship together safely. Tell me if you want to review the findings first before I start.

### Example 3 — rem-execute mid-task discovery

**Before (silent pivot or jargon):**
> Drift counter incremented (2/3). Adjusting plan task 4.

**After (surface the change):**
> Heads up - I had to adjust task 4 because the helper I was going to use was deleted last week. I've updated the plan in place; you can see the diff in the plan file. Continuing with the new approach unless you want to pause.

### Example 4 — rem-feedback write (fast skill)

**Before (over-narrated):**
> Phase 0: Identifying skill. Phase 1: Classifying mistake type. Phase 2: Gathering facts. Phase 3: Linking invocation. Phase 4: Writing entry. Phase 5: Pattern check. Phase 6: Reporting.

**After (terse for a fast skill):**
> Capturing this as feedback now. (… write happens …) Saved as `wrong-output / high` for `rem-copy`. That's the 3rd open entry of this type for that skill - want to run `/rem-skill analyze rem-copy` to see the aggregated pattern?

---

## Anti-patterns

| ❌ Pattern | Why it fails | Fix |
|---|---|---|
| Phase header with no plain-English line below | Looks like progress, conveys nothing | Always follow with a sentence in user terms |
| `Run /rem-X next.` (period, no context) | Tells user what to type but not why | Say what running it will do for them |
| Symmetric 3-option closing menu when only one option matters | Decision paralysis; signals indecision | Recommend one; mention alternatives only if genuinely useful |
| Multiple next-step options in one inline prose sentence ("Want me to X, or Y?") | User cannot scan options or reply with a shorthand; forced to retype a full description | Labeled vertical list (A/B/C), one marked Recommended, shorthand reply hint (`Reply A/B/C.`) |
| Single-path close phrased as a binary question ("Want me to run X, or are you good to deploy?") | Reads as indecisive; forces user into a yes/no when only one action is really on the table; the "or are you good" alternative is not a real choice | Declarative statement with redirect cue: "Running X next - [why]. Tell me if you'd rather pause or take a different route." |
| Jargon embedded mid-paragraph ("the prior-art audit found...") | Same as Audience B test failure | Translate the term inline |
| Silent execution with no Open / Close | User wonders if anything happened | Even a 2-second skill should say "done — wrote X to Y" |
| Over-narration on a 5-second skill | Noise; trains user to skip output | Open + Close only |
| Silent 4-minute subagent dispatch | User assumes hang | One progress line: "X reviewers running, ~2 min" |
| Marketing language ("now your codebase is comprehensively audited") | Skill ad-copy, not user service | State result plainly: "8 findings; 3 are quick wins" |
| Confidence tags on status lines (`Reading file [C: 100%]`) | Tag scope mismatch — tags are for actionable claims | Skip tags on narration; use plain wording |
| Em-dash in user-facing text | Violates global preference | Use plain hyphen ` - ` or restructure |

---

## How skills should reference this file

Add a 4-line block at the top of the skill body, right before `## Philosophy` (or right after the H1 if no Philosophy section exists):

```markdown
## Output voice

This skill follows the shared output-voice contract at `output-voice.md`. Narration is plain-language and purposeful (5 moments only); CTAs are invitational, not declarative; banned vocabulary translates per the table in that file.
```

Then add to the skill's Rules section:

```markdown
N. **User-facing output follows `output-voice.md`.** Phase labels are for internal structure only. Every line the user reads passes the Two-Audience Test. The closing CTA is invitational ("Want me to do X?") not declarative ("Run X."). See the banned-vocabulary table for terms to translate.
```

That's it. The skill body's existing structure is unchanged; the voice contract just governs the words.

---

## When to NOT apply this contract

- **Safety / infrastructure skills** with intentionally minimal output (`rem-careful`, `rem-freeze`, `rem-guard`). These produce single-line status confirmations; the voice rules above are aimed at conversational skills.
- **Hook-driven background skills** (Stop hooks, PreToolUse hooks). They run outside conversation and don't address the user.
- **Pure artifact skills** with no narration (a skill whose only output is a written file with no surrounding chat). Apply the closing pattern to whatever wrap-up sentence exists; skip the rest.

---

## Maintenance

This file is the source of truth. When a `/rem-feedback` entry of type `wrong-output` accumulates 3+ times across rem-* skills with a voice-related cause, propose an addition to the banned-vocabulary table or the anti-patterns list here, not patches in individual skill bodies. Keeping voice centralized prevents drift.

Date created: 2026-04-21. Originating feedback: ecosystem-wide regression flagged by user, captured in `~/.claude/skill-feedback.jsonl`.
