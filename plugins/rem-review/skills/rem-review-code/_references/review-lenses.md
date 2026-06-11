# Review Lens Catalogue — rem-review-code's Fan-Out Map

Mechanics (Context Packet, fan-out, dedupe + synthesis, verification rubric) live in the shared `fanout-review-protocol.md`. This file is the review-specific part: which lenses exist, what each reads, which cue sections it draws from, and which modes run which lenses.

Each finder is one `Task` agent. Prompt = Context Packet (SKILL.md Phase 0) + the lens mandate below + the shared "liberal finder" generation rule + required return shape.

**Why fan-out is a natural fit here:** a diff (or a named file list) *bounds the surface*. Unlike a repo-wide audit, finders here can read the changed code and its blast radius end-to-end without the surface exploding — this is exactly the case native review is built for. The scoping loop is still **locate → read sites + callers → reason**, but the "locate" is mostly "the diff already located it."

---

## The lenses

> Cue refs point at `review-cues.md` sections for the fast scan net; canonical patterns are in the shared `plan-review-patterns.md` and `framework-pitfalls.md`.

### RL1 — Correctness & logic (primary)
- **Reads**: changed lines + 5 above/below, removed code (broken callers?), new code (matches surrounding patterns?), moved code (subtle mutations?). Reasons about off-by-one, wrong variable, inverted condition, null/undefined edges, unhandled state, broken invariants. Cues: § Logic & Edge Cases.
- Mirror of rem-audit L5 (diff-scoped here, repo-scoped there) - when adding cues or false-positive fixes, update both.

### RL2 — Convention & CLAUDE.md compliance
- **Reads** (native agent #1): the diff against the project's explicit rules — import patterns, error-handling style, naming, framework conventions, testing practices. Flags only what CLAUDE.md/learnings actually require; CLAUDE.md is guidance for *writing*, so not every line applies during review.

### RL3 — Silent-failure & error-handling
- **Reads** (native silent-failure-hunter; absorbs the old "silent failure sub-pass"): swallowed catches returning empty/null, missing `await` on writes, calls without timeouts, broad catches hiding unrelated errors, fallbacks to defaults/mocks in prod, `?.` skipping an operation that should have surfaced. Cues: § Error Handling, § Silent Failures.
- Mirror of rem-audit L3 (diff-scoped here, repo-scoped there) - when adding cues or false-positive fixes, update both.

### RL4 — Security
- **Reads**: untrusted input on changed paths to its sink (injection/XSS/SSRF/path-traversal), authz on changed routes (the missing-guard class), secrets, mass assignment. Cues: § Security. Only dispatch if the diff touches request handling, auth, queries, or external calls.
- Mirror of rem-audit L1-L2 (diff-scoped here, repo-scoped there) - when adding cues or false-positive fixes, update both.

### RL5 — Type design & API contracts
- **Reads** (native type-design-analyzer): FE/BE response-shape drift, function-signature vs call-site drift across the diff, enum/union completeness (a new variant rejected by validation), types that fail to make illegal states unrepresentable. Cues: § API Contract & Integration.
- Mirror of rem-audit L6 (diff-scoped here, repo-scoped there) - when adding cues or false-positive fixes, update both.

### RL6 — Cross-file & data-flow (blast radius)
- **Reads across files** (the old Phase 3 + protocol Stage 2): for removed/changed signatures, grep and read every caller — does the change break them? Input validated in A re-used unvalidated in B; error thrown in layer 1 swallowed in layer 2; auth at route bypassed by direct call; type transformed in step 1 but step 3 expects original; multi-write spanning helpers not atomic. This is the lens diff-review most needs and single-lens finders structurally miss.
- Mirror of rem-audit L10 (diff-scoped here, repo-scoped there) - when adding cues or false-positive fixes, update both.

### RL7 — Historical & contextual
- **Reads** (native agents #3/#4/#5): `git blame` on changed lines (recently introduced/reverted?), prior PRs touching these files **and their review comments** (already flagged once?), inline code comments the change now contradicts. Cheap and high-yield on a diff.
- Mirror of rem-audit L9 (diff-scoped here, repo-scoped there) - when adding cues or false-positive fixes, update both.

### RL8 — Scope drift (Diff + Plan modes)
- **Reads** (old Phase 2B): changes outside the stated intent (plan Goal / commit message / PR title). Classifies: harmless cleanup (note) · risky tangent (HIGH) · scope creep (MEDIUM) · Non-Goals violation (HIGH, cite the line). Report separately from code-quality findings.

### RL9 — Test coverage
- **Reads** (native pr-test-analyzer): does the change have behavioral tests for the new/changed paths, or only happy-path/snapshot? Identifies critical gaps, not raw coverage %. Note coverage status so other findings can carry the "no safety net" upgrade.

### RL10 — Plan conformance (Plan Verification mode only)
- **Reads**: the Plan ↔ Reality map (SKILL.md Phase 0.5) against the conformance table — File Map vs touched, AC coverage, Non-Goals, per-task Verify evidence, TDD discipline, Rollback viability. Emits `CR-PLAN-*`. Binding rules + Kind×Evidence table: `plan-verification.md`. **These findings rank FIRST in output.**

### RL11 — DRY, over-engineering & simplification
- **Reads** (native code-simplifier): duplicated logic introduced by the diff, unnecessary complexity, abstraction that earns nothing. Cues: § DRY & Maintainability, § Overengineering. Suggestion-level unless it's a real maintainability risk.
- Mirror of rem-audit L7 (diff-scoped here, repo-scoped there) - when adding cues or false-positive fixes, update both.

---

## Mode → lens routing

| Mode | Lenses (finders) | Verification | Codex |
|---|---|---|---|
| Tiny Diff (≤ ~30 changed lines in ≤2 files) | RL1, RL3, RL7 only | single batched pass | no |
| Diff Review | RL1, RL2, RL3, RL6, RL7, RL8, RL11 + RL4 (if security surface touched) + RL5 (if types/contracts touched) + RL9 (if behavior changed) | small batches | optional |
| File Review | RL1, RL2, RL3, RL5, RL6, RL7, RL11 (+ RL4 if relevant) — no RL8 (no stated intent) | small batches | optional |
| Plan Verification | Diff Review set + **RL10** (ranked first) | small batches | optional |

**Gating**: RL4 only if the diff touches a security surface; RL5 only if types/contracts/signatures changed; RL9 only if behavior (not just refactor/docs) changed; RL8 only when there's a stated intent to drift from.

Because reviews are bounded, lens count can run higher than a repo audit without much cost — but still drop a lens rather than dispatch an empty finder. Build/typecheck/test/lint are NOT run here — that's `rem-verify`'s job (SKILL.md Rule 13).

---

## What stays orchestrator-owned (not a finder)

- **Phase 0 / 0.5** — context load + Plan↔Reality map (feeds RL10's prompt).
- **Phase 1** — the scoping read that bounds the diff and assigns risk tiers; its output seeds every finder's scope.
- **Dedupe + cross-lens synthesis** — protocol Stage 2.
- **Phase 5 (fix risk), Phase 6 (fix-first flow), severity, output** — run on the *verified* findings only.
