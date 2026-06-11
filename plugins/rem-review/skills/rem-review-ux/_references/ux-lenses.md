# UX Lens Catalogue — rem-review-ux's Fan-Out Map

Mechanics (Context Packet, fan-out, dedupe + synthesis, verification rubric) live in the shared `fanout-review-protocol.md`. This file is the UX-specific part: which heuristic lenses exist, what each reads, and which reference each draws from.

**Key constraint this design solves:** the Chrome DevTools MCP is a single browser session — parallel finders cannot each drive it. So the orchestrator runs the **Capture pass once** (Steps 2-5: multi-viewport + dark/light screenshots, performance trace, the automated a11y script, the interaction log) and the lens finders reason over those **captured artifacts** — no finder touches the live browser. This is what makes fan-out feasible here.

Each finder is one `Task` agent. Prompt = the Context Packet (SKILL.md Step 0) + the capture artifacts (or paths to them) + the lens mandate below + the shared "liberal finder" rule + required return shape.

---

## The lenses (one bounded page → run all 5)

### UL1 — Nielsen's 10 usability heuristics
Ref: `nielsen-heuristics.md` (full signals per heuristic). Reads: the per-viewport screenshots + the DOM snapshot. Cite the heuristic number ("H4 Consistency & standards: nav label differs from page title"). Covers visibility of status, match to real world, user control/freedom, consistency, error prevention, recognition-over-recall, flexibility, minimalist design, error recovery, help/docs.

### UL2 — Visual hierarchy, interaction & mobile
Ref: `visual-interaction-mobile.md`. Reads: screenshots across mobile 375 / tablet 768 / desktop 1440 + dark/light captures + the interaction log (hover/focus states). Layout, typography, color, spacing, imagery · tap targets, affordances, transitions, scroll, forms · mobile-first, touch, mobile perf. Flag breakpoint-specific breakage (tablet is the commonly-forgotten one).

### UL3 — Accessibility (manual WCAG 2.1 AA+, beyond the script)
Ref: `accessibility-wcag.md`. Reads: the **a11y-script results** (do NOT re-flag what the script already caught — alt/labels/touch-targets/landmarks/etc.), the DOM snapshot (ARIA correctness, reading order), the screenshots (contrast), and the keyboard/Tab/Escape interaction log (focus visibility, keyboard traps). Cite the specific success criterion ("WCAG 2.1 SC 1.4.3 — normal-text contrast 3.8:1, needs 4.5:1").

### UL4 — Content, trust, conversion & state coverage
Ref: `content-flow-states.md`. Reads: screenshots + DOM text + the degraded-network / loading-state captures. Content & IA (scannability, microcopy, wayfinding, density) · emotional design & trust (first impressions, trust signals) · conversion & flow (primary flow, funnel leaks) · state coverage (empty, loading, partial, error, success, disabled, offline — flag any state the capture pass couldn't reach as "unverified state").

### UL5 — i18n, dark patterns & psychology
Ref: `i18n-ethics-psychology.md`. Reads: screenshots + the user-flow understanding (Step 1). i18n readiness (text overflow, RTL, hardcoded strings, pluralization) · the 10 named dark patterns (confirmshaming, roach motel, forced continuity, etc.) · psychological principles (Fitts, Hick, Jakob, Miller, Doherty, Von Restorff, Serial Position, Peak-End, Zeigarnik, Aesthetic-Usability). Cite the named pattern/principle ("Hick's Law: 7 CTAs on hero" beats "too many buttons").

---

## Routing

A UX review targets ONE page (bounded surface), so the default runs **all 5 lenses** in parallel over the captures. A **quick review** (`$ARGUMENTS` says "quick") runs UL1 + UL2 + UL3 (the highest-signal trio) and a single batched verifier. Gate: skip UL3's contrast/keyboard sub-checks if the capture pass was code-only (no live URL); skip UL4 state-coverage for states the captures couldn't reach (flag them as unverified, don't fabricate).

## Cross-lens synthesis (the seams)

After dedupe, hunt issues that span lenses: a Nielsen H4 consistency problem that's also a UL2 visual-hierarchy break · a UL5 dark pattern that's also a UL4 conversion-flow leak · a UL3 contrast failure that's also a UL2 color-system problem · a state (UL4) that has no accessible status announcement (UL3). Promote as a `cross-cutting` candidate — these are often the highest-value because they recur across the page.
