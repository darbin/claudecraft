# The Fan-Out + Independent-Verification Pattern

A design pattern for any skill whose core job is **finding issues across a surface** — review, audit, hunt, scan, lint, detect, QA-find. It encodes a hard-won lesson: the obvious architecture (one agent walks a checklist and decides what to report) systematically misses real issues. Apply this when creating or improving a find-issues skill.

> Reference implementations to copy from: `rem-audit` (repo-wide) and `rem-review-code` (diff-scoped). Both delegate the mechanics to the shared `fanout-review-protocol.md` and keep only a skill-local **lens map** (`audit-lenses.md` / `review-lenses.md`).

---

## When it applies (and when it does NOT)

**Apply** when the skill's value is *recall over a surface*: "find the bugs," "audit the repo," "catch the security issues," "scan for X." Trigger words in the skill's own description: find / detect / review / audit / hunt / scan / lint / catch / check-for.

**Do NOT apply** to generative, advisory, navigation, or single-answer skills (write copy, plan a feature, route a request, answer a question). Fanning out a creative task fragments it; this pattern is for *coverage*, not *creation*. A skill that produces one artifact from one line of reasoning should stay single-context.

---

## The anti-pattern it fixes — "The Lonely Reviewer"

One agent, in one context, does two opposed jobs at once: **generate** candidate findings and **judge** which survive. To protect precision it's told to self-suppress — "5 sharp findings beat 20 maybes," "drop if the counter-argument is stronger," "self-challenge every finding," "nothing below 80% confidence." The result:

- **Recall dies silently.** Real-but-non-obvious findings are dropped at generation and never seen again. The user only learns about them in production.
- **Breadth makes it worse.** The wider the surface (24 categories, a whole repo), the more the single context fatigues and satisfices — late categories get cursory attention.
- **It looks fine.** The report is clean and high-precision, so the missing recall is invisible until compared against a tool that found more.

This is exactly how a "comprehensive" audit ends up catching *less* than a focused review. The defect is architectural, not effort.

---

## The pattern

Split the two jobs across independent agents (the shared protocol has the full mechanics — don't re-derive them):

1. **Context Packet** (protocol § Stage 0) — Task sub-agents start fresh and inherit nothing. Build a packet (DO-NOT-FLAG list / conventions / linter-covered rules / stack / scope / known false positives) and inline it into EVERY finder and the verifier. Skipping this re-introduces the false positives convention-loading exists to prevent — the #1 failure mode of the retrofit.
2. **Liberal lens finders** (§ Stage 1) — N parallel `Task` agents, one lens each, blind to each other, each reading the code (grep locates, reading-and-reasoning catches). Their only job is recall; they surface every plausible issue with an honest `why_maybe` and do NOT self-suppress.
3. **Dedupe + cross-lens synthesis** (§ Stage 2) — plain orchestrator work; the highest-value issues often live in the *seams* between single-lens finders (data-flow across files, broken callers). Don't let fan-out drop the cross-cutting analysis a single context used to do.
4. **Independent verification** (§ Stage 3) — a *different* agent (cheap/Haiku-class) scores each candidate 0-100 and keeps only ≥80. Precision lives HERE, applied by someone who didn't generate the finding. **Granularity matters**: small batches with a required justification per score, not one shallow pass over 40 items (that just relocates the recall-killer).
5. **Optional cross-model finder** (§ Stage 4) — Codex etc. as one *more* finder feeding verification, never the gate; recall must not depend on it being installed.

The zero-false-positive guarantee is preserved — it moves from *self-censorship at generation* to *independent adjudication after generation*. Finders cast wide; the verifier is strict.

---

## How to wire it into a skill

1. **Reference, don't copy, the protocol.** Point the skill at `fanout-review-protocol.md` for all mechanics. If you find yourself pasting the verification rubric or the Context-Packet spec into the skill body, stop — link it.
2. **Write a skill-local lens map.** A `<skill>-lenses.md` listing the lenses (one angle each), what each reads, which of the skill's checklists/cues it draws from, and a **mode → lens routing** table that scales finder count to intent (quick vs deep). This is the only fan-out content that's skill-specific.
3. **Restructure the body**: the old "scan" phase becomes "lens fan-out (the finders)"; the old "self-challenge / validation filter" phase becomes "independent verification (where precision lives)"; add a "dedupe + synthesis" step between them. Keep convention-loading, modes, severity/risk math, output spec, and non-mutating discipline unchanged.
4. **Flip the precision principle.** Any "5 sharp beats 20 maybes / drop if counter-argument wins / self-challenge" language in the skill's principles and rules must change to "finders are liberal; precision comes from the verifier." Leaving the old creed in place fights the new architecture.
5. **Narration + voice.** Add the parallel-reviewers moment ("running several independent reviewers, each on one angle… then a separate reviewer double-checks") and translate the new internal terms (fan-out / finders / lens IDs / Context Packet / verifier) in the skill's banned-vocabulary table.
6. **Cost.** Fan-out + verification costs more than a sweep; mode-scale it (quick = few finders + one batched verify; deep = all finders + per-candidate verify + cross-model) and emit a progress line on long runs.

---

## EVALUATE-mode detection ("The Lonely Reviewer", failure pattern #11)

Flag a find-issues skill as carrying this defect when ALL hold:
- the skill's job is recall over a surface (find/detect/review/audit/hunt/scan in its description), AND
- its core scan runs in a single context (no `Task` fan-out for generation — `Task` absent from `allowed-tools`, or present only for an optional second opinion), AND
- precision is enforced by the *same* context that generates, via a self-suppression filter ("5 beats 20", "drop if counter-argument stronger", "self-challenge", "<80% → drop").

The fix is this pattern. In IMPROVE mode, retrofit per "How to wire it" above and cite rem-audit / rem-review-code as the templates.
