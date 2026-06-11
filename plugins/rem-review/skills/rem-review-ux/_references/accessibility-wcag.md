# Accessibility (WCAG 2.1 AA+ Manual Review)

> Phase 5 of the review. The automated script in `a11y-audit-script.md` catches DOM-level issues (alt, labels, landmarks, duplicate IDs, heading hierarchy, touch targets). This file covers what the script CANNOT catch — contrast, focus, keyboard behavior, ARIA correctness, reading order.

---

## Perceivable

- **Color contrast**: 4.5:1 for normal text, 3:1 for large text (18px+ or 14px+ bold)?
- **Non-text contrast**: 3:1 for UI components and graphical objects?
- **Text resizable** to 200% without loss of content or functionality?
- Images have **meaningful alt text** (or `alt=""` for decorative)?
- **Audio/video**: captions and/or transcripts available?
- **No information conveyed by color alone**?

## Operable

- All functionality **keyboard accessible**?
- **No keyboard traps** (except modals with Escape)?
- **Focus indicators visible** and high-contrast?
- **Skip navigation link** for keyboard users?
- **Focus order matches visual order**?
- **Timing**: no time-limited interactions without extension option?
- No content that **flashes more than 3 times per second**?
- **Target size**: minimum 24×24px (WCAG 2.2), preferably 44×44px?

## Understandable

- **Language attribute** set on `<html>` element?
- **Consistent navigation** across pages?
- **Error identification**: fields in error clearly marked?
- **Labels**: every form input has a visible, associated label?
- **Instructions**: input format requirements stated upfront?

## Robust

- **Valid HTML** (no duplicate IDs, proper nesting)?
- **ARIA roles used correctly** (not ARIA-overloaded)?
- **`aria-live`** regions for dynamic content updates?
- **`aria-expanded`, `aria-selected`, `aria-checked`** for stateful widgets?
- Custom widgets: **full keyboard interaction pattern** implemented?
- **Semantic HTML**: `<button>` not `<div onClick>`, `<a>` not `<span onClick>`?

## Screen Reader Flow

- **Heading hierarchy**: single `<h1>`, no skipped levels?
- **Landmark regions**: `<main>`, `<nav>`, `<header>`, `<footer>`?
- **Lists**: `<ul>` / `<ol>` for groups of related items?
- **Tables**: `<th>` with scope, `<caption>` if needed?
- **Decorative elements hidden** from screen readers (`aria-hidden="true"`)?

---

## WCAG SC Reference (for findings)

When writing findings, cite the specific success criterion for legitimacy:

| Area | WCAG SC | Level |
|---|---|---|
| Text alternative for images | 1.1.1 | A |
| Color contrast (normal text) | 1.4.3 | AA |
| Color contrast (UI components) | 1.4.11 | AA |
| Resize text | 1.4.4 | AA |
| Text spacing | 1.4.12 | AA |
| Keyboard accessible | 2.1.1 | A |
| No keyboard trap | 2.1.2 | A |
| Bypass blocks (skip links) | 2.4.1 | A |
| Focus visible | 2.4.7 | AA |
| Focus appearance (WCAG 2.2) | 2.4.11 | AA |
| Target size (WCAG 2.2) | 2.5.8 | AA |
| Language of page | 3.1.1 | A |
| Consistent navigation | 3.2.3 | AA |
| Labels or instructions | 3.3.2 | A |
| Error identification | 3.3.1 | A |
| Error suggestion | 3.3.3 | AA |
| Parsing (duplicate IDs) | 4.1.1 | A (obsolete in 2.2, still flagged by validators) |
| Name, role, value (ARIA) | 4.1.2 | A |
| Status messages (aria-live) | 4.1.3 | AA |
