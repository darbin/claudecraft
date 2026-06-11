# Nielsen's 10 Usability Heuristics

> Load this ref when running the core usability review (Phase 1 of SKILL.md).
> Each heuristic lists specific, checkable signals. Flag concrete violations — not abstract concerns.

---

## 1. Visibility of System Status

- Loading states: spinners, skeletons, progress bars — or just blank?
- Form submission feedback: does the user know it worked?
- Navigation: is the current location clear (active nav, breadcrumbs)?
- Background operations: uploads, saves, syncs — any indicator?
- Empty states: what does the user see when there's no data?

## 2. Match Between System and Real World

- Language: jargon-free? Speaks the user's vocabulary?
- Icons: universally understood or ambiguous?
- Metaphors: do they map to user's mental model?
- Data format: dates, currencies, units match user's locale/expectations?
- Sort/filter options: match how users think about the domain?

## 3. User Control and Freedom

- Undo support for destructive actions?
- Back button behavior: works as expected?
- Cancel/close: available on every modal, overlay, multi-step flow?
- Multi-step flows: can users go back to previous steps?
- Bulk actions: can users select/deselect all? Undo bulk operations?

## 4. Consistency and Standards

- Internal consistency: same action = same result everywhere?
- Platform conventions: follows OS/browser/web patterns?
- Visual consistency: buttons, links, interactive elements look the same?
- Terminology: same concept = same word throughout?
- Behavioral consistency: same gesture/click = same type of response?

## 5. Error Prevention

- Dangerous actions guarded (delete, overwrite, send)?
- Inline validation before submission (not just after)?
- Disabled states for invalid actions (vs. clickable but failing)?
- Smart defaults that reduce error opportunity?
- Constraints: date pickers vs. free text, dropdowns vs. open input?

## 6. Recognition Rather Than Recall

- Recently used items, search suggestions, autocomplete?
- Labels on icons (not icon-only buttons)?
- Contextual help visible near complex inputs?
- Persistent navigation — user never has to memorize paths?
- Form fields pre-filled with sensible values?

## 7. Flexibility and Efficiency of Use

- Keyboard shortcuts for power users?
- Search/filter to skip browsing?
- Direct manipulation (drag, inline edit) where appropriate?
- Personalization or saved preferences?
- Accelerators: "buy again", templates, quick actions?

## 8. Aesthetic and Minimalist Design

- Every element earns its place?
- Information density appropriate for the context?
- Whitespace used deliberately (not just "more padding")?
- Content hierarchy clear — primary, secondary, tertiary?
- No competing calls-to-action on same screen?

## 9. Help Users Recognize, Diagnose, Recover from Errors

- Error messages: specific, human-readable, actionable?
- Error location: inline next to the field, not just at the top?
- Recovery: clear path forward ("Try again", "Go back", "Contact support")?
- Destructive error recovery: data preserved after errors (forms not cleared)?
- Network errors: graceful degradation, retry options?

## 10. Help and Documentation

- Contextual tooltips, info icons where needed?
- Onboarding for first-time users?
- Progressive disclosure of help (not all upfront)?
- Search within help content?
- Accessible from the point of need (not buried in a separate section)?
