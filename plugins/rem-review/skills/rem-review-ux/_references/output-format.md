# Output Format — UX Review Report

> Full report template. Produce all sections that apply; skip N/A sections (e.g., i18n if not relevant to the product stage).

---

## Section order

```
1. Convention Context Loaded
2. Executive Summary (2-3 sentences)
3. UX Score Card (9 dimensions, 🟢/🟡/🔴)
4. Automated Audit Results (from a11y script + perf trace)
5. Findings Report (ID-tagged, priority-sorted)
6. Findings NOT Reported (transparency table)
7. UX Strengths (what works well)
8. Quick Wins
9. Mobile-Specific Issues
10. Accessibility Gaps
11. State Coverage Gaps
12. User Flow Analysis
13. Design Recommendations
14. Competitive Context (if applicable)
15. Cross-Lens Findings
16. Fix Sequencing Plan
17. Completion Status
18. Next Steps
```

---

## Section templates

### 1. Convention Context Loaded

```
- CLAUDE.md design rules: [list]
- Learnings applied: [list]
- DO NOT FLAG list: [patterns recognized as intentional]
```

### 3. UX Score Card

| Dimension | Score | Notes |
|---|---|---|
| Usability (Nielsen) | 🟢 / 🟡 / 🔴 | |
| Visual Design | 🟢 / 🟡 / 🔴 | |
| Accessibility | 🟢 / 🟡 / 🔴 | |
| Mobile UX | 🟢 / 🟡 / 🔴 | |
| Performance UX | 🟢 / 🟡 / 🔴 | |
| Content & IA | 🟢 / 🟡 / 🔴 | |
| Trust & Polish | 🟢 / 🟡 / 🔴 | |
| State Coverage | 🟢 / 🟡 / 🔴 | |
| Ethical UX | 🟢 / 🟡 / 🔴 | |

- 🟢 Good (minor issues only)
- 🟡 Needs Work (notable gaps)
- 🔴 Poor (critical issues)

### 4. Automated Audit Results

Report data from the Phase 4 a11y script and Phase 3 performance trace:

- Images: X total, Y missing alt
- Buttons: X total, Y unlabeled
- Links: X total, Y empty
- Form inputs: X total, Y unlabeled
- Touch targets: X total, Y undersized (list smallest 5)
- Headings: hierarchy list, skipped levels?
- Landmarks: main / nav / header / footer counts
- Duplicate IDs: list
- LCP: Xms · CLS: X · INP: Xms
- Page weight: X KB · requests: Y

### 5. Findings Report

Per finding:

| Field | Content |
|---|---|
| ID | UX-001, UX-002... |
| Severity | CRITICAL / HIGH / MEDIUM / LOW / INFO |
| Confidence | High (>90%) / Medium (80-90%) — nothing below 80% reported |
| Category | Usability / Visual / Accessibility / Mobile / Performance / Content / Trust / Interaction / Flow / State / i18n / Ethics |
| Heuristic | Nielsen # / WCAG SC / Fitts / Hick / etc. |
| Location | Component / page / element (file:line if reviewing code) |
| Viewport | Mobile / Tablet / Desktop / All |
| Problem | What's wrong and why it matters to the user (1-2 sentences) |
| User Impact | What the user experiences — frustration, confusion, abandonment, exclusion |
| Evidence | Screenshot viewport / automated audit data / code reference |
| Recommendation | Specific fix with concrete details (code pattern, CSS change, component swap) |
| Fix Effort | XS (<30 min) / S (<2h) / M (<1 day) / L |
| Convention check | "Verified: not an intentional design decision" |
| Priority Score | Severity(1-5) × UserImpact(1-3) ÷ Effort(1-4) |

Sort by Priority Score descending.

Only findings the **independent verifier** (SKILL.md Step 8) scored ≥80 reach this report — precision is enforced there, by a separate agent, NOT by self-dropping at report time. The verifier already applied the convention / consistency / taste-not-problem drops; do not re-run a self-suppression pass here. Verifier-dropped candidates (<80) go in Section 6 with their scores.

### 6. Findings NOT Reported (Transparency)

| Potential Finding | Reason Dropped |
|---|---|

### 7. UX Strengths

| Area | What Works Well |
|---|---|

### 8. Quick Wins

Bulleted list of fast improvements that meaningfully improve UX. Include specific implementation guidance.

### 9. Mobile-Specific Issues

Dedicated section — most common source of user frustration.

### 10. Accessibility Gaps

For each WCAG violation:
- Success criterion reference (e.g., WCAG 2.1 SC 1.4.3)
- Current state
- Required fix
- Impact on affected user group

### 11. State Coverage Gaps

Components / pages missing critical states (empty, loading, error, etc.)

### 12. User Flow Analysis

For the primary user journey:
- Step-by-step flow (text-based diagram)
- Friction points at each step
- Drop-off risk assessment
- Recommended flow improvements

### 13. Design Recommendations

Beyond fixing issues:
- Pattern suggestions with references to established design systems (Material, Apple HIG, GOV.UK)
- Information architecture improvements
- Micro-interaction opportunities
- Content strategy suggestions

### 14. Competitive Context (if applicable)

How does this compare to standard UX patterns for this type of interface? What are users conditioned to expect from similar products?

### 15. Cross-Lens Findings

Issues that span lenses (from SKILL.md Step 7 synthesis) — often the highest-value because they recur across the page. List the candidates promoted as `cross-cutting` (e.g., a Nielsen consistency issue that's also a visual-hierarchy break, a dark pattern that's also a conversion-flow leak), noting which lenses agreed (cross-lens agreement is a confidence signal the verifier already weighed).

### 16. Fix Sequencing Plan

1. Critical blockers
2. Accessibility barriers (legal / ethical)
3. Mobile fixes
4. Quick wins (high priority score, low effort)
5. State coverage gaps
6. Visual polish
7. Enhancement opportunities

Per group:
- Combined effort estimate
- Suggested PR / batch title
- Testing approach (manual, a11y audit tool, viewport testing, screen reader)

### 17. Completion Status

One of:
- **DONE** — review complete, all findings reported
- **DONE_WITH_CONCERNS** — review complete, some areas untestable (auth-gated, etc.)
- **BLOCKED** — could not complete review
- **NEEDS_CONTEXT** — need user input to determine if findings are bugs or intentional

### 18. Next Steps — Choose Your Path

Follow the shared Next Steps contract (`next-steps-contract.md`): cluster findings into 2-3 named paths, exactly one `→ RECOMMENDED FIRST` with a one-sentence why, a Deferred row, and a final action line. A flat list of `/rem-*` commands FAILS this contract.

Example shape (build from the actual findings, don't emit verbatim):

> **A. A11y Critical Fixes** `→ RECOMMENDED FIRST` — findings UX-003, UX-007 (WCAG SC 1.4.3, 2.4.7). Effort: S · Impact: unblocks keyboard + low-vision users. Handoff: `/rem-review-code` for the code-level fixes.
> **B. Mobile UX Sweep** — findings UX-011, UX-012 (tablet breakpoint). Effort: M · Impact: the forgotten 768px tier. Handoff: `/rem-qa` to regression-check after.
> **Deferred:** UX-018 microcopy polish → `/rem-copy` when convenient.
>
> Recommend starting with A. Want me to route the code-level a11y fixes to `/rem-review-code`?

---

## Severity Rubric

- **CRITICAL**: blocks primary user task, causes data loss, or makes feature unusable. Accessibility barrier preventing access for user groups.
- **HIGH**: significantly degrades UX, causes frequent confusion or errors. WCAG AA violations on key interactive elements.
- **MEDIUM**: noticeable usability friction, inconsistency, or suboptimal pattern. Minor accessibility gaps.
- **LOW**: polish issues, minor inconsistencies, nice-to-have improvements.
- **INFO**: observations, best-practice suggestions, future enhancement ideas.
