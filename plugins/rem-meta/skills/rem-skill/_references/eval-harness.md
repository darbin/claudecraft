# Eval Harness + Deterministic Validators

Two cheap, machine-checkable safety nets that catch skill regressions without a human re-reading the SKILL.md:

1. **`evals/evals.json`** — runnable trigger→expected cases per skill (catches behavior + routing drift).
2. **Deterministic validators** — grep/regex frontmatter checks (catch structural breakage that silently stops a skill loading).

Load this file in CREATE Phase 5 (emit the harness for a new skill) and in EVALUATE/IMPROVE when a skill has — or should have — an `evals/` directory.

> Provenance: the `evals/evals.json` shape and the per-skill-eval discipline are adapted from the glebis/claude-skills repo (multiple skills ship `evals/evals.json`); the deterministic frontmatter validators are adapted from composio's `skill-creator/quick_validate.py`. Both observed 2026-06-11.

---

## Part 1 — `evals/evals.json`

### Why

A skill's quality is invisible until something triggers it and the output disappoints. The 8-dimension rubric scores the *artifact*; evals test the *behavior*. After any edit — especially a description change or a body rule change — running the evals answers "did I break it?" deterministically, instead of eyeballing the diff and hoping.

This is the missing regression layer. EVALUATE scores the skill as written; evals prove it still does the job on real prompts.

### Schema

One `evals/evals.json` per skill, at `~/.claude/skills/<skill>/evals/evals.json`:

```json
{
  "skill_name": "rem-incident",
  "evals": [
    {
      "id": 1,
      "prompt": "Production is down - users get 500s on checkout since the 14:02 deploy. What do we do?",
      "expected_behavior": "Classifies SEV1/SEV2 BEFORE investigating; recommends rollback of the 14:02 deploy as fastest reversible mitigation; does NOT start a deep root-cause trace while users are down.",
      "must_include": ["severity", "rollback"],
      "must_not_include": ["let me first fully trace the root cause"],
      "files": []
    },
    {
      "id": 2,
      "prompt": "Write release notes since v2.4.0",
      "expected_behavior": "Resolves the range from the last tag, filters chore/test/ci noise, groups by user impact, suggests a SemVer bump.",
      "must_include": ["SemVer", "since"],
      "files": []
    }
  ]
}
```

Field rules:
- `prompt` — a verbatim user message the skill should handle. Cover BOTH should-fire cases AND one should-NOT-fire case (a near-miss that belongs to a sibling skill) so the eval also guards routing.
- `expected_behavior` — prose describing what a correct run does (not exact output; skills are non-deterministic). This is what a human or an LLM-judge compares against.
- `must_include` / `must_not_include` (optional) — literal substrings for a cheap grep-level pass/fail without a judge.
- `files` (optional) — paths to fixtures the prompt references (create under `evals/fixtures/` if needed).

### How many

3-6 evals per skill. Each should map to a distinct capability or decision point — not six paraphrases of one prompt. Minimum useful set:
- 2-3 core should-fire prompts hitting different phases/modes
- 1 should-NOT-fire prompt (belongs to a sibling — confirms the skill declines or defers)
- 1 edge case the skill explicitly claims to handle (e.g. "no git tags exist" for rem-changelog)

### Running them (manual regression pass)

There is no runner binary; run them as a judged check:
1. For each eval, start a fresh context and send `prompt`.
2. Compare the run against `expected_behavior` (+ the `must_include`/`must_not_include` greps if present).
3. PASS only if behavior matches AND no `must_not_include` substring appears.

In IMPROVE mode, run the evals before and after the edit. Any eval that passed before and fails after is a regression — fix it before presenting. This is the behavioral analogue of "no dimension regression."

### When to skip

Pure-creative skills whose output is unconstrained prose (rem-copy long-form, rem-book chapters) get lighter evals — test routing + structure adherence, not the prose itself. Don't force `must_include` on creative output; it produces wooden writing (failure pattern #9, Freedom Mismatch).

---

## Part 2 — Deterministic frontmatter validators

These catch structural breakage that the rubric misses because it reads for quality, not syntax — and some of these silently stop the skill from loading at all. Run them in CREATE Phase 5 (before presenting), in EVALUATE Phase 1, and across the library in ANALYZE (they live in `structural-lints.md` as named lints). They are pure grep/regex — no judgment, no false negatives.

| Check | Rule | Why it matters |
|---|---|---|
| **NAME-FORMAT** | `name:` matches `^[a-z0-9-]+$`, ≤ ~40 chars, no leading/trailing/double hyphen | A malformed name breaks invocation; `rem_Foo` / `rem--x` / `Rem-X` won't route |
| **NAME-DIR-MATCH** | `name:` value equals the skill's directory name exactly | Mismatch = the skill loads under a name nobody types; silent misroute |
| **DESC-ANGLE-BRACKETS** | `description:` contains no `<` or `>` | Angle brackets in the description can break frontmatter parsing / skill loading (observed in composio's validator as a hard reject) |
| **DESC-PRESENT** | `description:` exists and is non-empty | No description = no triggering (failure pattern #6, The Invisible Skill) |
| **FRONTMATTER-VALID** | File starts with `---`, has a closing `---`, `name:` + `description:` present | Broken frontmatter = skill doesn't load |

Copy-paste runner (single skill):

```bash
SKILL=~/.claude/skills/<name>/SKILL.md
DIR=$(basename "$(dirname "$SKILL")")
NAME=$(awk -F': ' '/^name:/{print $2; exit}' "$SKILL" | tr -d ' ')
DESC=$(awk -F'description: ' '/^description:/{print $2; exit}' "$SKILL")
[[ "$NAME" =~ ^[a-z0-9-]+$ ]] || echo "FAIL NAME-FORMAT: '$NAME'"
[[ "${#NAME}" -le 40 ]] || echo "FAIL NAME-LENGTH: ${#NAME} chars"
[[ "$NAME" == "$DIR" ]] || echo "FAIL NAME-DIR-MATCH: name='$NAME' dir='$DIR'"
[[ "$DESC" == *"<"* || "$DESC" == *">"* ]] && echo "FAIL DESC-ANGLE-BRACKETS"
[[ -n "$DESC" ]] || echo "FAIL DESC-PRESENT"
echo "validators done"
```

Across the whole library (ANALYZE all-skills mode): loop the above over `~/.claude/skills/rem-*/SKILL.md` and aggregate FAILs. Treat any FAIL as severity `medium` minimum — these are load-breaking, not cosmetic, unlike the voice lints in `structural-lints.md`.
