# Explainable Finding Format — Shared Contract

The translation layer between technical observations and human decisions. Every finding, bug, gap, or flagged issue that a skill reports must follow this format. Observation-only output forces the operator to do the interpretation work; that's how real problems get ignored and fake ones get prioritized.

---

## The 4 required fields

Every finding has exactly these four, in this order:

| Field | Purpose | What to write |
|---|---|---|
| **What** | The technical observation | One sentence of fact — file:line, specific value, specific mismatch |
| **Why it matters** | Plain-English consequence | What breaks, who notices, how bad. Translate jargon. Scale to real-world impact (users, cost, team-time, compliance) |
| **Fix** | Concrete action | Copy-pasteable if possible. Code snippet, command, or step-by-step. Name the file to change |
| **Effort / Risk** | Tier indicator | `Effort: XS/S/M/L/XL` (XS <30min, S 30-90min, M half-day, L multi-day, XL multi-week) + `Risk: None/Low/Medium/High`. Same scale as `next-steps-contract.md`. |

Severity (Critical/High/Medium/Low) goes in the **heading** of the finding, not inside the fields. That lets readers skim severities without parsing the body.

---

## Canonical example

**Bad** (observation only):
> **CRITICAL: Cardinality issue**
> `src/metrics.ts:42` — `request_counter` has `user_id` label (unbounded)

**Good** (explained):

> ### CRITICAL: High-cardinality metric label
>
> **What**: `src/metrics.ts:42` — the `request_counter` metric uses `user_id` as a Prometheus label. Every unique user creates a new time-series.
>
> **Why it matters**: At 10k users you already have 10k series on this one metric. At 1M users Prometheus runs out of memory and crashes; long before that, Grafana dashboards slow to seconds-per-query. This is one of the top three ways production metrics stacks die — and once series cardinality explodes, you can't roll it back without dropping data.
>
> **Fix**: Remove the `user_id` label from the metric. If you need per-user debugging, put `user_id` in log fields (`logger.info({ user_id, ... })`) or as a trace attribute (`span.setAttribute('enduser.id', user_id)`). Those stores handle unbounded cardinality fine; Prometheus doesn't.
>
> ```diff
> - request_counter.labels({ route, status, user_id }).inc()
> + request_counter.labels({ route, status }).inc()
> + logger.info({ user_id, route, status, msg: 'request' })
> ```
>
> **Effort**: XS (5-15 min). **Risk**: None — metric data before and after is comparable at the route+status level; user-level drill-down moves to logs.

---

## Rules

1. **NEVER write "Why it matters" in jargon.** If the reader already knew the jargon, they'd already know why it matters. Translate to concrete consequence: "Grafana queries take 8s instead of 200ms" beats "high label cardinality causes query degradation."

2. **NEVER skip "Fix" — even when the fix is "requires more investigation."** If there's no actionable next step, say so explicitly: `Fix: Root cause unclear — run /rem-root-cause on this cluster before acting.` Ambiguity is a valid fix when honest.

3. **NEVER write "Why it matters" as a restatement of "What."** If Why = What + extra words, the finding is missing the human translation. Re-read: does a non-expert reader now know *why they should care*?

4. **NEVER inflate Effort/Risk tiers.** Low/Low is fine — don't invent risk to look thorough. A skill that rates everything Medium+ gets ignored.

5. **For auto-fixable findings, show the fix AS A DIFF.** Diff format is reviewable at a glance. Prose descriptions of code changes ("rename X to Y") are harder to verify than a diff showing the actual edit.

6. **Each Fix must name the file(s).** "Update the query" is too abstract. `Fix: edit src/db/users.ts:42 to use parameterized query` is actionable.

7. **Severity calibration matters more than format.** An explained LOW finding is better than an unexplained CRITICAL. If the Why-it-matters is "minor polish", the severity is LOW, even if the technical surface looks scary.

---

## When to relax the format

Three legitimate shortcuts:

- **Sibling findings with identical structure**: If 7 files all have the same issue, write the finding ONCE with full explanation, then list the 7 locations. Don't repeat the same "Why it matters" seven times.
- **Self-evident trivial findings**: Typo in output copy → "What + Fix" suffices; the Why is obvious.
- **Summary at the top**: A scorecard or one-line summary is fine above the explained findings. The explanation format is for the *findings themselves*, not the summary.

---

## Integration in skills

Skills that produce findings reference this file in their Output / Report section:

```markdown
## Report Format

Every finding follows the Explainable Finding format —
see `finding-format.md`.
```

Skills that use both patterns also reference `next-steps-contract.md` for the end-of-report clustering.

---

## Why this format

From the [explainable-findings pattern, established 2026-04-19 across the skill library]:

- Observation-only outputs shift interpretation cost to the operator every time
- "Critical" with no consequence explanation trains operators to dismiss it
- Plain-English translation is the cheapest way to raise actionability — costs ~3 lines of output for 10× comprehension

Source pattern identified across audit / review / observability / QA skills.
