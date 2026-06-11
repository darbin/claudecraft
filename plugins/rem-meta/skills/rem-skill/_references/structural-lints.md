# Structural Lints (ANALYZE mode)

Grep-based pattern checks that run alongside feedback aggregation in ANALYZE mode. They catch known structural anti-patterns in SKILL.md files that recur without any user having filed a feedback entry. Fast, deterministic, and prevent copy-paste regressions from spreading across the skill library.

## When lints run

- ANALYZE Phase 1 — after loading feedback entries, before mapping to fix targets
- Single-skill mode (`analyze [name]`) — run lints against that one SKILL.md
- All-skills mode (`analyze all` / empty arg) — run lints across `~/.claude/skills/rem-*/SKILL.md` and aggregate hits by skill

## How lint hits are treated

- Each lint hit is included in Phase 4's proposed-edits report alongside feedback-derived patterns
- Treat hits as severity `low` unless the lint says otherwise — most are cosmetic / voice regressions
- **Do NOT write lint hits to `skill-feedback.jsonl`** — they're discovered during analyze and resolved by improve (or by the operator directly). Writing them to feedback would pollute the signal the operator relies on for actual user complaints.
- When running `analyze all`, sort by count of hits per skill; the top offenders often share a common root cause worth naming in the report

## Current lints

### INLINE-OR-CLOSE — inline "Want me to X, or Y?" closing CTA

**Pattern:**
```bash
grep -nE "Want me to .{0,200}, or " <SKILL.md>
```

**What it catches:** Runtime narration Close rows (or inline closing templates elsewhere in SKILL.md) that offer 2+ next-step options in a single prose sentence with no labels.

**Why it's a regression:** Violates `output-voice.md § Closing CTA pattern` (Multi-path close mode). Users can't scan options and can't reply with a shorthand — they're forced to retype a full description to pick an option.

**Origin incident:** 2026-04-23. Copy-pasted pattern found in 9 of ~12 skills with inline Close templates (rem-audit, rem-parse, rem-execute, rem-research, rem-prd, rem-plan, rem-review-code, rem-solve, rem-startup-idea). Rewritten inline + contract updated to mandate labeled A/B/C lists.

**Proposed fix when matched:** Rewrite the Close template to the labeled A/B/C shape from output-voice.md § Multi-path close — one option per line, `(Recommended)` on the load-bearing choice, ending with `Reply A/B/C.`.

**Exemptions:** None. If a skill's Close genuinely only has ONE recommendation, the sentence shouldn't contain "or" between two invocation options in the first place; that's what Single-path close mode is for.

---

### INLINE-Q-CLOSE — question-shaped closing CTA with binary branches

**Pattern:**
```bash
grep -nE "Want me to [^?]{0,200}\?" <SKILL.md>
grep -nE "are you good to (deploy|go|ship|merge|move on)" <SKILL.md>
grep -nE "Next natural move:" <SKILL.md>
```

**What it catches:** Runtime Close narration that phrases the close as a question offering a binary choice between acting vs holding — "Want me to run that, or are you good to deploy?" / "Next natural move: X. Want me to do it?". Structurally different from `INLINE-OR-CLOSE` (which catches 2+ real next-step options offered inline); this one catches the Single-path regression where there is ONE recommendation and the skill asks for permission instead of stating direction.

**Why it's a regression:** Even when only ONE real action is being recommended, question-shaped closes force the user into a binary decision (proceed / hold) and read as indecisive. The Single-path close should STATE the next move and leave the door open to redirect, not ASK whether to proceed.

**Origin incident:** 2026-04-23. rem-review-code close narration drifted to "Next natural move: rem-verify... Want me to run that, or are you good to deploy?" (feedback entry 2026-04-23T14:06:18Z). User explicitly called this a recurring pattern shared with an earlier rem-book regression. Root cause traced to `output-voice.md § Closing CTA pattern` Single-path template, which previously encoded this exact shape as the recommended pattern.

**Proposed fix when matched:** Rewrite Close to declarative-with-redirect shape per updated `output-voice.md § Single-path close`: "Running X next - [one-line why]. Tell me if you'd rather pause or take a different route." Shape is statement + optional redirect cue, not question + binary choice.

**Exemptions:** None for SKILL.md content. Runtime narration can still phrase as a question only when the skill GENUINELY needs a user decision before continuing (not a courtesy pause).

---

### FRONTMATTER-VALIDATORS — load-breaking syntax checks

**Patterns** (run per SKILL.md; the full runner is in `eval-harness.md` § Part 2):
```bash
# NAME-FORMAT: name must be ^[a-z0-9-]+$, ≤40 chars, no leading/trailing/double hyphen
awk -F': ' '/^name:/{print $2; exit}' <SKILL.md> | grep -vqE '^[a-z0-9-]+$' && echo "FAIL NAME-FORMAT"
# DESC-ANGLE-BRACKETS: description must not contain < or >
awk -F'description: ' '/^description:/{print $2; exit}' <SKILL.md> | grep -q '[<>]' && echo "FAIL DESC-ANGLE-BRACKETS"
# NAME-DIR-MATCH: name: value must equal the skill's directory name
```

**What it catches:** Frontmatter that silently stops the skill loading or routing — a non-conforming `name` (`rem_X` / `Rem-X` / `rem--x`), a `name:` that doesn't match the directory, or `<`/`>` in the description (breaks frontmatter parsing).

**Why it's higher severity than the voice lints:** these are load-breaking, not cosmetic. A skill that fails any of them is invisible regardless of its rubric score. Treat hits as severity `medium` minimum (the voice lints above default to `low`).

**Origin:** adapted from composio `skill-creator/quick_validate.py` (observed 2026-06-11). Folded into the lint set so they run library-wide in ANALYZE, not just at CREATE time.

**Proposed fix when matched:** rename to conform / rename the directory to match / strip angle brackets from the description. All low-risk mechanical edits.

**Exemptions:** None — frontmatter validity is non-negotiable.

---

## Adding new lints

When adding a lint here:
1. Name it in ALL-CAPS-WITH-DASHES for grep-ability in proposed-edit reports.
2. Make the pattern grep-able with a single regex (no multi-line, no complex logic). If you need more, it's probably a `rem-audit` finding, not a lint.
3. Include the origin incident (date + what happened) so future maintainers understand why the lint exists.
4. Name the proposed-fix target precisely (section of SKILL.md, or section of a shared `*.md`).
5. If the lint could have false positives, note exemptions explicitly.
