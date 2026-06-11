# Visual Design / Interaction Design / Mobile UX

> Phases 2-4 of the review. Load when checking visual hierarchy, interaction affordances, or mobile-specific UX.

---

## Phase 2 — Visual Design & Hierarchy

### Layout & Composition

- Clear visual hierarchy — most important content most prominent?
- Scan path: F-pattern (text-heavy) or Z-pattern (landing pages) or focal point?
- Grid alignment: consistent columns, gutters, margins?
- Content grouping: related items visually grouped (Gestalt proximity)?
- Card/section boundaries clear without excessive borders?

### Typography

- Type scale: clear hierarchy (heading / subheading / body / caption)?
- Line length: 45-75 characters for body text (readability)?
- Line height: 1.4-1.6 for body text?
- Font weight: used meaningfully (not just bold everything)?
- Text truncation: ellipsis handled gracefully? Expandable?

### Color & Contrast

- Color palette consistent and purposeful?
- Semantic color usage: red = error, green = success, amber = warning?
- Brand colors applied consistently?
- Dark mode: colors adapted (not just inverted)? No pure white on pure black?
- Color NOT the sole indicator of state (always paired with text/icon)?

### Spacing & Rhythm

- Consistent spacing scale (4px / 8px grid)?
- Padding appropriate for touch vs. mouse targets?
- Vertical rhythm: consistent spacing between sections?
- Breathing room: content not cramped or floating in too much space?

### Imagery & Icons

- Icons consistent in style, size, weight?
- Images: appropriate aspect ratios, no distortion?
- Alt text present and descriptive?
- Placeholder/fallback states for missing images?
- Favicon and Open Graph images present?

---

## Phase 3 — Interaction Design

### Click / Tap Targets

- Minimum 44×44px touch targets on mobile (48×48px recommended)?
- Adequate spacing between adjacent targets (minimum 8px)?
- Tap targets extend beyond visible element (padding, not just icon)?
- Links in body text: underlined or clearly distinguishable?

### Affordances & Signifiers

- Clickable elements look clickable (cursor, color, underline)?
- Hover states provide feedback?
- Active/pressed states confirm interaction?
- Disabled states visually distinct but still readable?
- Draggable items have grab handles?

### Transitions & Animation

- Page transitions: smooth or jarring?
- Loading transitions: skeleton → content graceful?
- Micro-interactions: confirm actions without being distracting?
- Animation respects `prefers-reduced-motion`?
- No animation-induced layout shifts (CLS)?

### Scroll Behavior

- Scroll position preserved on back navigation?
- Infinite scroll: "back to top" available? Item count shown?
- Sticky headers/footers: don't obscure too much viewport?
- Horizontal scroll: intentional (carousel) or broken layout?
- Scroll depth: critical content above the fold?

### Forms

- Input types match content (email, tel, url, number)?
- Labels always visible (not just placeholders)?
- Autofill / autocomplete attributes set correctly?
- Tab order logical?
- Submit button labeled with action ("Save changes"), not generic ("Submit")?
- Form state preserved on validation failure?
- Multi-step forms: progress indicator visible?

---

## Phase 4 — Mobile UX (Critical)

### Mobile-First Assessment

- Content readable without zooming?
- Navigation accessible (hamburger, bottom nav, or visible)?
- Primary actions reachable with thumb (bottom half of screen)?
- No horizontal overflow or broken layout?
- Font size minimum 16px for body text (prevents iOS zoom)?
- Input fields: no zoom on focus (font-size ≥ 16px)?

(Touch target sizing is covered in Phase 3 — don't duplicate.)

### Touch Interactions

- Swipe gestures discoverable?
- No hover-dependent functionality on mobile?
- Pull-to-refresh if applicable?
- Momentum scrolling enabled?
- No double-tap to zoom issues?

### Mobile Performance

- Images responsive (srcset or next/image)?
- Above-fold content renders without JavaScript?
- Critical CSS inlined or prioritized?
- No layout shifts during load?
- Total page weight reasonable for mobile (< 1MB initial)?
