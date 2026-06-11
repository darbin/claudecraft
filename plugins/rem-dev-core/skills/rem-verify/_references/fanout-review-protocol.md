# Fan-Out Review Protocol — Shared Engine for rem-* Review Skills

Skill-agnostic engine for high-recall **and** high-precision code review. Used by `rem-audit` (repo-wide) and reusable by `rem-review-code` (diff-scoped). The skill supplies its own **lens catalogue** (which angles to run, mapped to its own checklists); this file owns the **mechanics** that are identical regardless of what's being reviewed.

> **Why this exists.** A single agent walking a checklist sequentially does two jobs at once — *generate* candidates and *judge* them — and fatigues across a wide surface. To protect precision it self-suppresses ("5 sharp beats 20 maybes, drop if the counter-argument is stronger"), which silently kills recall: real findings die at generation time and are never seen again. The native Claude Code review wins by splitting the two jobs across independent agents. This protocol encodes that split.

---

## The core principle: separate FIND from VERIFY

| | Old (single-context sweep) | This protocol |
|---|---|---|
| **Generation** | One agent, 24 categories, sequential | N independent agents, one lens each, in parallel |
| **Precision** | Same agent self-suppresses with a zero-FP bias | A *separate* verifier scores candidates 0-100; filter <80 |
| **Recall** | Killed — real findings dropped before they're seen | Recovered — finders are liberal; the cut happens later |
| **Convention-awareness** | Inherited from the loaded context | Must be **passed in** — subagents start fresh (see Context Packet) |

The zero-false-positive guarantee is preserved. It moves from *self-censorship at generation* to *independent adjudication after generation*. Finders cast wide; the verifier is strict.

---

## Stage 0: The Context Packet (build once, pass to EVERY agent)

**This is the #1 failure mode of fan-out.** Task sub-agents do not inherit the orchestrator's loaded context. A finder that never saw CLAUDE.md will re-flag every intentional pattern the project decided was correct. Before dispatching anything, assemble a compact packet and inline it into every finder prompt **and** the verifier prompt:

```
CONTEXT PACKET (paste verbatim into each agent prompt)
- Stack: <detected frameworks/langs/DB>
- Scope: <files / dirs / globs / "whole repo">
- DO-NOT-FLAG: <CLAUDE.md-mandated patterns, learnings-marked intentional/deferred,
  prior-audit accepted drops, linter-covered rules (ESLint/biome/go vet enabled)>
- MUST-CHECK: <CLAUDE.md anti-patterns, learnings-marked past mistakes,
  the documented plan-vs-reality gaps — these are auto-HIGH>
- False-positive catalog: <the skill's "looks bad, isn't" entries relevant to this lens>
```

Keep it tight — a few hundred tokens. If it's too big, summarize; do not skip it. **A finder without the packet is worse than no finder: it generates confident noise.**

---

## Stage 1: Parallel lens fan-out (the finders)

Dispatch one `Task` agent per lens the skill's mode selected. Run them in parallel (multiple Task calls in one message). Each finder prompt contains: the Context Packet, the lens's mandate (from the skill's lens catalogue), and this generation rule:

> **Be a liberal finder, not a judge.** Surface every plausible issue in your lens with `file:line` evidence. Do NOT self-suppress, do NOT apply a "5 sharp beats 20" filter, do NOT drop because the counter-argument might win — a separate verifier does that. Your job is recall within your lens. BUT: anything on the DO-NOT-FLAG list is out of scope (the project decided it's correct) — don't surface it.

**Scoping method — how to read at repo scale.** Grep is not the enemy of reading; it's how you *find what to read*. The tractable loop is: **(1) grep the lens's signals to locate candidate sites → (2) open each site AND its callers/callees and reason about it → (3) decide.** Stopping at the grep hit (the old failure) misses logic; reading the whole repo top-to-bottom (intractable) wastes the budget. The exception is a lens with no signal list (e.g. a pure logic/correctness lens) — bound *that* one to a code tier (Tier-1 paths) or, on a diff-scoped run, to the changed files + their blast radius. Unbounded reading is only tractable when a diff bounds the surface.

### Required return shape (each finder)

```
For each candidate:
- lens: <lens id>
- file:line
- what: <technical observation — literal value / specific mismatch>
- why_real: <one line: the mechanism that makes this a bug>
- why_maybe: <one line: the strongest reason it might be a false positive — be honest>
- self_confidence: <0-100, your own estimate>
```

`why_maybe` is mandatory — it gives the verifier the counter-argument up front and is itself a recall check (if a finder can't articulate a counter-argument, the finding is usually solid).

### Finder model

Run finders at the session model by default. Reasoning-heavy lenses (logic/correctness, error-handling, type-design) genuinely need a strong model; pattern lenses (injection signals, secrets) tolerate a cheaper one, but mixing models per-lens adds orchestration cost — only bother in DEEP.

---

## Stage 2: Dedupe + cross-lens synthesis (plain orchestrator work, no agent)

1. **Dedupe** candidates by `file:line` + category. When two lenses flag the same line, keep the richer `what` and union the `why_real` lines (agreement across lenses is a confidence signal — note it for the verifier).
2. **Cross-lens synthesis** — the seam pass. Blind single-lens finders each see only their slice; the highest-value bugs often live *between* lenses. Scan the deduped set (plus the scope) for interactions no single lens owns:
   - input validated in handler A, re-used in utility B without re-validation
   - error thrown in layer 1, silently swallowed in layer 2
   - auth enforced at the route but bypassable by a direct function call
   - a multi-write operation that spans helpers and isn't atomic
   - FE/BE or function/caller contract drift across files
   - the same concept implemented inconsistently across similar files

   This is cheap (orchestrator reasoning over already-collected evidence) and recovers the cross-file data-flow capability that a pure single-lens fan-out drops. Promote anything found here to a candidate with `lens: cross-cutting`.

---

## Stage 3: Independent verification (the judge — where precision lives)

Dispatch a verifier that did NOT generate the findings, on a **cheap model (Haiku-class)** — scoring against a rubric is mechanical, and this keeps fan-out affordable. Give it the same Context Packet.

**Granularity matters — do NOT dump the whole list into one call.** A single agent scoring 40 candidates gives each one shallow attention and will score a real-but-non-obvious finding at 50 and drop it — that is the original recall-killer moved one stage downstream. Native review runs one judge *per issue* precisely so each gets full attention. Balance that against cost:
- **Default**: small batches of ~5-8 candidates per verifier call, each candidate getting a required one-line justification for its score. Run the batches in parallel.
- **DEEP**: one verifier per candidate (full attention, native-style).
- **QUICK**: a single batched call is acceptable — the candidate list is short (≤~4 lenses' worth).

A score with no justification is not a verification; require the one-liner so a low score has to be defended.

The verifier scores each candidate 0-100 with this rubric **verbatim** (native Claude Code review rubric):

- **0** — Not confident at all. False positive that doesn't survive light scrutiny, or a pre-existing issue outside the change.
- **25** — Somewhat confident. Might be real, might be a false positive; couldn't verify. If stylistic, not explicitly called out in CLAUDE.md.
- **50** — Moderately confident. Verified it's real, but may be a nitpick or rare in practice; low importance relative to the rest.
- **75** — Highly confident. Double-checked; very likely hit in practice; the current approach is insufficient. Important, or directly named in CLAUDE.md.
- **100** — Certain. Confirmed real, will happen frequently; evidence directly confirms it.

**Verifier instructions:**
- For DO-NOT-FLAG / linter-covered / convention-required candidates → score 0 (the project decided this; the linter already catches it).
- For CLAUDE.md-violation claims → re-read the cited CLAUDE.md and confirm it specifically calls this out before scoring high.
- For "bug on a line the change didn't touch" (diff-scoped skills) → score low unless it's a true latent critical.
- Weigh the finder's `why_maybe` honestly — if the counter-argument wins, score low.

**Filter: keep only candidates scored ≥ 80.** Everything below is dropped (record it for the "Findings NOT reported" transparency section). This single threshold — applied by an agent that didn't generate the finding — is what replaces the old self-suppression and is what keeps precision high without sacrificing recall.

---

## Stage 4 (optional, DEEP only): Codex cross-model voice

Codex is **not** the verifier and **not** the precision gate — it's one additional independent *finder* whose candidates flow back through Stage 2 + Stage 3 like any other. A different model lineage diversifies blind spots; that's a bonus on top of the fresh-context independence that does the real work.

```bash
cxd 'Independent bug/security review of <high-risk dirs>. Report only HIGH-confidence findings with exact file:line and the mechanism. Skip style and linter-caught issues.'
```

If Codex is unavailable, note it and proceed — the protocol stands on its own. **Never make recall depend on Codex being installed.**

---

## Mode / cost scaling

Fan-out + verification costs more than a single sweep. Scale it to intent (the skill's mode selection drives lens count):

| Intent | Finders | Verification | Codex |
|---|---|---|---|
| Quick smoke | ~3-4 highest-risk lenses | 1 batched verifier | no |
| Standard | ~6-8 lenses, stack-gated | parallel batches of ~5-8 candidates | no |
| Deep / pre-release | all lenses | per-candidate verifier + cross-lens synthesis | yes |
| Focused / incremental (diff) | lenses matching changed file types + always the historical and cross-cutting lenses | 1 batched verifier | no |

State the cost posture honestly in narration on long runs ("Running N reviewers in parallel — back in ~2 min"). Do not silently fan out 12 agents on a "quick" request.

---

## What this protocol does NOT change

Convention loading, mode selection, severity/priority math, risk tiers, output format, and non-mutating discipline are owned by the calling skill and are unaffected. This file governs only the find→verify engine between "context loaded" and "findings ranked."
