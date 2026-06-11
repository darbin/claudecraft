# i18n Readiness / Dark Patterns / Psychological Principles

> Phases 10-12 of the review. These are the less-common but high-signal checks.

---

## Phase 10 — Internationalization & Resilience

Even if i18n isn't implemented yet, check for readiness:

- **Text overflow**: would 30-50% longer strings (German, French) break layouts?
- **RTL readiness**: layouts flexbox/grid-based (easy to flip) or position-absolute (hard)?
- **Hardcoded strings**: text in components vs. externalized?
- **Number / date formats**: locale-aware or hardcoded US format?
- **Icon / emoji with text**: would they work with different scripts?
- **Concatenated strings**: "Hello " + name + "!" patterns break in many languages
- **Pluralization**: "1 item" / "2 items" — handled, or always plural?

**Scale to project**: for micro-SaaS with US-only audience, i18n readiness is INFO-severity at most. Only flag if user base is international or the product targets global launch.

---

## Phase 11 — Dark Patterns & Ethical UX

Flag any manipulative patterns. These are reputation risks, not just UX issues.

| Pattern | Description |
|---|---|
| **Confirmshaming** | "No, I don't want to save money" — guilt-tripping opt-out text |
| **Roach motel** | Easy to subscribe, impossible to cancel |
| **Misdirection** | Visual design draws attention away from important options |
| **Forced continuity** | Free trial → paid without clear warning |
| **Hidden costs** | Fees revealed late in checkout |
| **Trick questions** | Double negatives, confusing toggles |
| **Nagging** | Persistent popups / banners that can't be permanently dismissed |
| **Obstruction** | Making undesirable actions difficult (hidden unsubscribe, delete account) |
| **Sneaking** | Pre-checked boxes, items added to cart silently |
| **Privacy zuckering** | Confusing privacy settings that default to maximum exposure |

Any dark pattern = HIGH severity minimum. If payment-related (forced continuity, hidden costs): CRITICAL.

---

## Phase 12 — Psychological Principles

Evaluate against cognitive science. These are named laws backed by decades of research — cite by name in findings.

| Principle | Meaning | UX Application |
|---|---|---|
| **Fitts's Law** | Time to acquire a target is a function of distance and size | Important/frequent actions should have large, close targets |
| **Hick's Law** | Decision time increases logarithmically with number of choices | Reduce options — one primary CTA per section |
| **Jakob's Law** | Users spend most time on *other* sites | Follow conventions; don't reinvent where conventions work |
| **Miller's Law** | Working memory holds 7±2 items | Chunk information into 5±2 groups |
| **Doherty Threshold** | Response <400ms feels instant | Anything slower needs explicit feedback (spinner, progress) |
| **Von Restorff Effect** | The distinctive thing is remembered | Make the important thing visually different |
| **Serial Position Effect** | First and last items remembered best | Put key items at start or end of lists |
| **Peak-End Rule** | Users judge experience by its peak moment and end | Optimize those specifically — happy checkout, delightful confirmation |
| **Zeigarnik Effect** | Incomplete tasks are remembered | Use progress bars, checklists, partial completion indicators |
| **Aesthetic-Usability Effect** | Beautiful designs perceived as more usable | Visual quality affects tolerance for minor friction |

When flagging, cite the principle: "Hick's Law violation — 7 CTAs on the hero, reducing action clarity." More credible than "too many buttons."
