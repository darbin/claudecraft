# Code Review Output Specification

> Loaded from SKILL.md Output Format section. The canonical artifact shape — consistent structure lets downstream skills (rem-refactor, rem-test, rem-learn) parse findings reliably.

---

## Section order

Emit in this order. Predictable structure helps the user scan top-to-bottom.

1. Header (mode, plan path, findings counts, Codex status, confidence)
2. Convention Context Loaded
3. Plan Verification (Plan mode only)
4. Critical + High Findings (verbose blocks)
5. Medium / Low / Info (compact table)
6. Findings NOT Reported (transparency)
7. Summary
8. Fix Plan
9. Completion Status
10. Next Steps (including recurring-pattern escalation)

---

## Section 1 — Header

```markdown
## Code Review - Mode: [Plan Verification | Diff Review | File Review]
Plan: <path if applicable> · Confidence: HIGH / MEDIUM / LOW
Findings: N critical · N high · N medium · N low · N info (N dropped)
Codex second opinion: [available / unavailable]
```

---

## Section 2 — Convention Context Loaded

Transparency about what was used to filter findings.

```markdown
### Convention Context Loaded
- **CLAUDE.md rules applied**: [3-5 most relevant conventions]
- **Learnings applied**: [relevant learnings]
- **DO NOT FLAG list**: [patterns recognized as intentional]
- **Stack detected**: [list - drives which framework-pitfalls section was loaded]
```

---

## Section 3 — Plan Verification (Plan mode only)

```markdown
### Plan Verification
- **Tasks implemented vs claimed**: N/N match · N skipped · N partial
- **File Map ↔ diff**: N matches · N planned-not-touched · N touched-not-planned
- **Acceptance Criteria met**: N/N (list any unmet with reference)
- **Non-Goals respected**: Yes / No (cite any violation)
- **TDD discipline** (for `Kind: test` tasks): RED evidence present: N/N
- **Plan-vs-reality gap hits**: [list PLN-GAP codes or "none"]
- **Positive anchors**: [tasks whose commit + verify evidence is clean - celebrate what's right]
```

Full commit-matching + per-Kind evidence rules: `plan-verification.md`.

---

## Section 4 — Critical + High Findings

Per-finding verbose blocks. Group by category.

```markdown
### Finding CR-<CAT>-NNN - [SEVERITY]

**Category**: [Logic / Error / Security / Performance / Concurrency / DataIntegrity / DRY / Leak / API / Overengineering / Plan-Conformance / Scope-Drift]
**File**: `path/to/file.ts:42`
**Confidence**: HIGH (>90%) / MEDIUM (80-90%)

**Issue**: [1-2 sentences, specific - include exact data flow]

**Why**: [impact, blast radius]

**Fix**:
\`\`\`ts
[concrete snippet the user can copy-paste]
\`\`\`

**Fix risk**: Safe / Low / Medium / High + [what specifically could break]
**Mode**: AUTO-FIX / ASK / INFORM

**Convention check**: "Verified not in DO-NOT-FLAG list" OR "Matches pattern in <file>"
```

### Categories

Valid category codes:

- `LOGIC` - logic errors, off-by-one, boolean precedence
- `ERROR` - error handling gaps
- `SECURITY` - auth, injection, data exposure
- `PERF` - performance regressions
- `CONCURRENCY` - races, shared state
- `DATA-INT` - data integrity, transactions
- `DRY` - duplication
- `LEAK` - memory / resource leaks
- `API` - contract drift
- `OVERENG` - over-engineering, unjustified complexity
- `PLAN-*` - plan-conformance findings (Plan mode)
- `SCOPE-DRIFT` - out-of-scope changes

Finding IDs are `CR-<CAT>-NNN` starting at 001 per category per review.

---

## Section 5 — Medium / Low / Info

Compact table — NOT per-finding verbose blocks.

```markdown
### Medium / Low / Info Findings

| ID | Severity | Category | Issue | Recommendation | Fix risk | Mode |
|----|----------|----------|-------|----------------|----------|------|
| CR-PERF-001 | MEDIUM | PERF | N+1 at users.ts:45 | Batch via `in: [...]` | Medium | ASK |
| CR-NIT-003 | LOW | Consistency | `userId` vs `user_id` | Unify in refactor | Safe | INFORM |
```

---

## Section 6 — Findings NOT Reported (Transparency)

Mandatory. Shows reviewer discipline — acknowledges candidates considered and dropped.

```markdown
### Findings NOT Reported

| Potential finding | Reason dropped |
|-------------------|----------------|
| `throw new Error()` not typed | CLAUDE.md: project convention is plain Errors normalized in middleware |
| Missing circuit breaker on Stripe call | Scale-to-project: 5 RPS, theoretical |
| `dangerouslySetInnerHTML` on blog post | Content sanitized upstream via `unified` rehype-sanitize |
| `.only` on a test | Linter's job - `jest/no-focused-tests` catches |
```

Empty Drops = suspicious - the verifier scored nothing below 80, which almost never happens; confirm the verifier actually ran on the full candidate list.

---

## Section 7 — Summary

```markdown
### Summary

**Findings by severity**: N critical · N high · N medium · N low · N info (N dropped)
**Overall**: SOLID / NEEDS WORK / RISKY
**Top 3 priorities**: [IDs]
**Riskiest file**: `path/file.ts` (N high, 1 critical)
**Cleanest file**: `path/other.ts` (0 findings)
**Mode ratio** (AUTO-FIX / ASK / INFORM): N% / N% / N% - [flag if miscalibrated]
```

---

## Section 8 — Fix Plan

```markdown
### Fix Plan

| Order | IDs | Description | Scope | Files | Risk |
|-------|-----|-------------|-------|-------|------|
| 1 | CR-SEC-001 | Parameterize SQL in login | One-liner | `api/login.ts` | Safe |
| 2 | CR-LEAK-001, CR-LEAK-002 | Clear intervals on unmount | Small <30m | `dashboard.tsx`, `header.tsx` | Safe |
| 3 | CR-PERF-001 | N+1 → batch query | Medium <2h | `posts/route.ts` | Medium |
```

Scope: One-liner · Small (<30min) · Medium (<2h) · Large (>2h route to /rem-refactor or /rem-plan).

---

## Section 9 — Completion Status

```markdown
### Completion Status
- **DONE** - all findings reported with fixes; nothing blocks.
- **DONE_WITH_CONCERNS** - review complete but user judgment needed (list IDs).
- **PARTIAL** (plan mode) - <100% of tasks have commit + verify evidence. Report what's covered + what's missing; don't claim plan is done.
- **BLOCKED** - couldn't complete review (explain: missing access, ambiguous diff, rem-verify not run).
- **NEEDS_CONTEXT** - unresolved questions that would change findings (list them).
```

---

## Section 10 — Next Steps + Routing

```markdown
### Next Steps

- `/rem-refactor` for structural findings (DRY, file splits, dead code)
- `/rem-test` for coverage gaps
- `/rem-learn` if patterns worth remembering
- `/rem-plan` or `/rem-execute` if plan-conformance findings restructure the work
- `/rem-audit` if systemic issues appear beyond the reviewed files

**Recurring-pattern escalation**: see SKILL.md § Next Steps for the 4-threshold table and the Systemic Pattern Detected template.
```

---

## Output rules

1. **Plan-conformance findings before code-quality findings** — if the plan says "don't touch X" and X was touched, that matters more than a null-check. Section 3 (Plan Verification) appears before Section 4 (Critical + High).

2. **Transparency section is mandatory**. Empty Drops section = suspicious. Even a clean review should list 1-2 "considered but intentional" items.

3. **Positive anchors when applicable**. Don't make every review feel like a hit-list. In Summary, name the cleanest file.

4. **Finding IDs are stable within a review**. `CR-<CAT>-NNN` starts at 001 per category per run. Across reviews, match by category + file:line, not by ID (IDs are run-local).

5. **Mode ratio alerts**. If AUTO-FIX is >70% of findings, reviewer is being sloppy; if ASK is >70%, reviewer is under-confident. Flag in Summary.

6. **When PARTIAL in Plan mode, don't claim done**. Evidence for `Kind: X` must match the per-Kind evidence rules; anything less = PARTIAL.
