# Complexity Check (Phase 1.5)

> Loaded from SKILL.md Phase 1.5. Audits the plan for its own over-engineering BEFORE tasks are written.
> Core question: "is every new file / dependency / pattern / abstraction in this plan genuinely necessary, or would a simpler alternative work?"

---

## The table every plan must produce

For EVERY new file, new dependency, new pattern, or new abstraction in the plan, fill in a row justifying WHY the simpler alternative doesn't work.

```markdown
## Complexity Check

| Decision | Why not simpler? | Rejected alternative |
|----------|------------------|----------------------|
| New middleware `withRateLimit()` | 3 routes need identical auth+rate-limit, all 3 require Redis-backed counter, inline code would DRY-violate 3x | Inline per-route — rejected; triplicated logic, no central config |
| New dep: `zod` | Runtime validation at API boundary, TS types alone don't enforce at runtime, existing `joi` has known CVE | Manual `if (!x) throw` validation — rejected; error-prone, inconsistent shape |
```

**If this table is empty**: write explicitly: "No complexity deviations — all tasks follow established patterns."

**If you can't write a justification for a row**: remove that complexity from the plan. Use the simpler alternative.

---

## Red flags — always require justification

Any plan item matching these needs a row in the Complexity Check table:

| Red flag | Why it's a red flag |
|----------|---------------------|
| **New file** that could be a function added to an existing file | Files have indirection cost — extra import, navigation, test setup |
| **New npm / go / cargo dep** | Supply-chain risk + version pinning + bundle size + build time |
| **New pattern** not already in the codebase | Next developer has to learn it; inconsistency cost |
| **New abstraction** (helper, util, hook, middleware, base class) | Abstractions only pay off with ≥3 concrete uses ("rule of three") |
| **"Config-driven"** design ("set `enabled: true` to activate") | Config surface = maintenance burden + test combinatorics |
| **"Pluggable"** design (registry, plugin hook, strategy pattern) | Extensibility for hypothetical future needs — YAGNI |
| **Generic** naming (`Manager`, `Service`, `Handler`, `Processor`) | Often a signal the abstraction is premature |
| **Separate package / module** for what could be a single file | Packaging overhead without meaningful reuse |

---

## Valid justification patterns

A row's "Why not simpler?" column must match one of these patterns. Anything else is probably unjustified.

| Pattern | Example |
|---------|---------|
| **Concrete DRY with ≥3 sites** | "Logic appears in handlers for orders, refunds, and subscriptions — inlining means 3 copies with drift risk" |
| **Runtime safety gap TS can't close** | "API request body can be anything at runtime; TS types only check what we wrote, not what the client sent" |
| **Cross-cutting concern** | "Every authenticated route needs session rehydration; middleware is the only place that applies to ALL routes atomically" |
| **External contract** | "Third party expects header `X-Request-Id`; signal crosses process boundary, helper alone can't satisfy" |
| **Testability** | "Current implementation has 4 branching conditions that can't be unit-tested without extracting the predicate" |

### Invalid justifications (flagged by rem-review-plan)

| Invalid | Why |
|---------|-----|
| "Cleaner" | Subjective — cleaner than what? For whom? |
| "More readable" | Same — reads easier to you ≠ reads easier to a new engineer |
| "Future-proofing" | YAGNI. Build for what the ticket says, not what might exist in Q4 |
| "Best practice" | Whose practice? In what context? Show the concrete benefit |
| "Convention in other projects I've worked on" | Not this project's convention — if useful, propose adding to CLAUDE.md first |
| "Easier to extend later" | Premature generalization. Three concrete users > one speculative one |

---

## Worked examples

### Example 1 — justified complexity

**Plan proposes**: new `@/lib/email/templates.ts` with typed template rendering.

**Complexity Check row**:

| Decision | Why not simpler? | Rejected alternative |
|----------|------------------|----------------------|
| New `email/templates.ts` | 6 email types (welcome, password-reset, invoice, trial-expiring, subscription-renewed, account-deleted) with shared layout + variables. Inlining means 6 copies of layout HTML + manual variable interpolation prone to XSS. | Inline HTML per handler — rejected, 6 copies + XSS risk from naive string interpolation |

✓ Justified — concrete 6 use cases, real XSS concern.

### Example 2 — unjustified complexity (should be removed)

**Plan proposes**: new `@/lib/api/base-client.ts` abstract class for HTTP calls.

**Attempted Complexity Check row**:

| Decision | Why not simpler? | Rejected alternative |
|----------|------------------|----------------------|
| New `BaseAPIClient` abstract class | "Easier to extend later when we add more APIs" | "Use fetch directly — rejected because we might swap to axios later" |

✗ Unjustified — "easier to extend later" is YAGNI. "Might swap to axios later" is speculation. Current state: 1 API client. Rule of three not met. **Remove from plan; use `fetch` directly.**

### Example 3 — partial justification (tighten before shipping)

**Plan proposes**: new `useOptimisticUpdate()` hook.

**Row**:

| Decision | Why not simpler? | Rejected alternative |
|----------|------------------|----------------------|
| New `useOptimisticUpdate()` hook | 2 components need optimistic UI | Inline per-component — rejected, DRY |

✗ Only 2 sites — rule of three not met. Tighten to: "2 sites today, 3rd planned in this same plan (task 8)" OR remove and inline.

---

## Complexity Check interacts with Prior Art

Phase 0.3 and Phase 1.5 work together:

1. Phase 0.3 finds existing capability → plan should extend, not duplicate.
2. Phase 1.5 asks: "Why are we creating NEW instead of extending the existing?"
3. If Phase 0.3 surfaced an extendable capability, Phase 1.5 row must explain the extension was tried AND rejected.

**Example**:

- Phase 0.3 found: `rateLimit()` exists in `src/lib/rate-limit.ts` (IP-based).
- Plan proposes: new `userRateLimit()` in `src/lib/user-rate-limit.ts`.
- Phase 1.5 row must explain: "Extending `rateLimit()` rejected because — [concrete reason, e.g., existing API is keyed on string, user-based key needs structured composite key with schema changes that break all 12 existing callers]."

Without that row, the plan gets flagged by rem-review-plan as `PLN-EXT-*` HIGH.

---

## Anti-pattern: the "hedge" row

Beware rows like:

> | New wrapper module | "Just in case the underlying lib changes" | Direct use — but we might need to swap later |

This is hedge-driven design. If there's no current reason to abstract, don't abstract. The day the lib actually changes, you can extract the wrapper in 15 minutes — that's a much smaller risk than the ongoing cost of maintaining an unused abstraction.

**Rule**: if the justification contains "just in case" / "might" / "could" / "future" without a dated commitment, the row is invalid.

---

## When Complexity Check shows every row is justified

Ship the plan with confidence. The table IS the evidence for rem-review-plan's Phase 6.5 Complexity Justification Audit. A reviewer who re-runs the check finds the same justifications and the plan passes.

## When Complexity Check reveals most rows are hedge-driven

Pause. The plan is over-engineered relative to the actual requirement. Options:

1. **Tighten the plan** — remove unjustified items, re-generate the task list with fewer files
2. **Re-scope the requirement** — maybe the Goal is bigger than it needs to be (route to `/rem-review-product` for scope review)
3. **Route to `/rem-challenge`** — stress-test the premise; the plan may be solving a hypothetical need

Better to kill complexity before the tasks are written than to unwind it during code review.
