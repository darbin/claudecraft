# Content / Information Architecture / Trust / Conversion / State Coverage

> Phases 6-9 of the review. Load when reviewing content quality, trust signals, conversion flows, and state handling.

---

## Phase 6 — Content & Information Architecture

### Content Quality

- Scannable: headings, bullet points, short paragraphs?
- Above-the-fold: most important content appears first?
- Call-to-action: clear, specific, compelling?
- Microcopy (button labels, tooltips, placeholders): helpful and specific?
- Error messages: written for humans, not developers?
- Empty states: helpful guidance, not just "No items found"?

### Navigation & Wayfinding

- User always knows where they are (breadcrumbs, active nav)?
- User can always get home / to main navigation?
- Search available for content-heavy sites?
- Sitemap or footer links for discoverability?
- URL structure: meaningful, readable, shareable?

### Information Density

- Appropriate for the audience and context?
- Data tables: sortable, filterable, paginated?
- Long lists: searchable or categorized?
- Dense pages: progressive disclosure (expand/collapse, tabs)?

---

## Phase 7 — Emotional Design & Trust

### First Impressions (<3 seconds)

- Value proposition immediately clear?
- Does the design feel professional and trustworthy?
- Is the visual quality consistent (no mixed design languages)?
- Does it feel fast (perceived performance)?

### Trust Signals

- Contact information or support accessible?
- Privacy policy / terms linked?
- Social proof: reviews, ratings, testimonials visible?
- Security indicators for transactions (HTTPS, badges)?
- Content freshness: dates visible, content clearly maintained?

### Delight & Polish

- Micro-interactions that feel responsive?
- Thoughtful empty states, 404 pages, error states?
- Consistent voice and tone?
- Details: favicon, Open Graph, smooth transitions?
- No broken images, placeholder text, or "Lorem ipsum"?

---

## Phase 8 — Conversion & User Flow Analysis

### Primary Flow

- What is the #1 thing the user should do on this page?
- How many clicks/taps to complete the primary action?
- Are there unnecessary steps that could be removed?
- Is the happy path frictionless?
- What could cause the user to abandon?

### Funnel Leaks

- Distractions from the primary CTA?
- Confusing navigation leading users away?
- Missing information forcing users to leave (pricing, availability)?
- Broken or unclear state transitions?
- Dead ends: pages with no clear next action?

### Re-engagement

- Saved state for returning users?
- Reminders or nudges for incomplete actions?
- Easy return to where user left off?

---

## Phase 9 — State Coverage Analysis

Every UI must handle all states gracefully. For each key component, verify:

| State | What to Check |
|---|---|
| **Empty** | Helpful message, illustration, CTA to populate? Not just blank. |
| **Loading** | Skeleton, spinner, or progress? Not a blank flash. |
| **Partial** | 1-2 items look good (not just optimized for full grids)? |
| **Full / Overflow** | Long text, many items, pagination, truncation handled? |
| **Error** | Clear message, retry option, data preserved? |
| **Success** | Confirmation visible, clear next step? |
| **Disabled** | Visually muted but readable? Tooltip explaining why? |
| **Offline** | Graceful degradation? Cached content shown? |

Common missed states in audits:
- Forms that clear on error (data loss)
- Tables designed only for "many rows" with no empty-state
- Buttons with no hover or active feedback
- Modals with no close state (Escape, X, click-outside)
- Lists that break layout on a single item
