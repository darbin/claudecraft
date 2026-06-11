# Review Output Specification

> The canonical artifact rem-review-plan produces. SKILL.md references this file; don't re-derive.
> Consistent output = rem-plan and rem-execute can parse the findings / verdict / status updates reliably.

---

## Output header

```markdown
## Plan Review - Round [N] of max 3
**Plan**: docs/plans/YYYY-MM-DD-[feature].md
**Verdict**: READY TO IMPLEMENT / NEEDS FIXES / NEEDS RETHINK / PREMISE-WRONG
**Confidence**: HIGH / MEDIUM / LOW
**Findings**: [N critical · N high · N medium · N low · N info (N dropped)]
**Specialists dispatched**: [list - security / data-integrity / api-contract / performance / test-design or "none"]
**Pre-review overlap**: [list of findings also caught by rem-plan's Phase 3 pre-review, OR "none"]
```

---

## Section 1 - Convention Context Loaded

Always include. Transparency about what was used to filter findings.

```markdown
### Convention Context Loaded
- **CLAUDE.md rules applied** (top 3-5 most relevant):
  - [rule]
- **Learnings applied** (prevented false flags):
  - [learning]
- **DO NOT FLAG list** built from above:
  - [pattern]
- **Feedback files consulted**: [list if any]
```

---

## Section 2 - Verdict Summary (FIRST after header)

Lead with the verdict, not with findings. Readers need to know quickly whether the plan ships.

```markdown
### Verdict

[READY TO IMPLEMENT]: [1-2 sentences - what's right about the plan. Name the strongest aspect.]

[NEEDS FIXES]: N critical and N high findings must be addressed before execution. [Highest-priority finding ID + 1-line summary.]

[NEEDS RETHINK]: The plan's [premise / approach / scope] is fundamentally flawed. [1-line why.] Route to `/rem-challenge` or `/rem-solve`.

[PREMISE-WRONG]: The premise check found existing capability `<X>` at `<file:line>` that satisfies the need. Proposed alternative: `<one-task change>`. Discard this plan.
```

---

## Section 3 - Prior Art & Duplication Findings (if any)

Surface BEFORE any other findings. PLN-DUP / PLN-EXT / PLN-MISS / PLN-FABRICATED findings often invalidate the rest of the plan - user needs to see them first.

```markdown
### Prior Art Verification

| ID | Severity | Finding |
|----|----------|---------|
| PLN-DUP-001 | CRITICAL | Task 3 duplicates `rateLimit()` at `src/lib/rate-limit.ts:12`. Recommended: replace Task 3 with "wrap handler X with existing `rateLimit()`". |
| PLN-FABRICATED-001 | CRITICAL | Prior Art row 3 cites `SiteConfig.featureFlags` at `prisma/schema.prisma:412` - verified: no such field exists. |
```

If no findings: "Prior Art verification: PASS. All claims in plan's Prior Art table verified."

---

## Section 4 - Structural Conformance Findings (if any)

From Phase 2.5. Missing sections / mismatched task fields.

```markdown
### Structural Conformance Findings

| ID | Severity | Missing / Mismatched | Fix |
|----|----------|----------------------|-----|
| PLN-STRUCT-001 | CRITICAL | Complexity Check missing (plan adds 5 new files) | Add table per rem-plan/_references/complexity-check.md |
| PLN-STRUCT-002 | HIGH | Task 3 Kind=migration + Verify=yarn test | Replace Verify with forward+reverse SQL dry-run |
```

If no findings: "Structural conformance: PASS. Plan follows plan-contract.md."

---

## Section 5 - Critical + High Findings

Per-finding verbose blocks. Group by category (Prior Art, Structural, Breakage, Bug, Security, Convention, Learnings, Performance, Scope).

For each finding:

```markdown
### PLN-XXX-NNN - [SEVERITY]
**Category**: [Prior Art / Structural / Breakage / Bug / Security / Convention / Learnings / Performance / Scope]
**Affected**: [files, modules, or tasks]
**Confidence**: HIGH (>90%) / MEDIUM (80-90%)

**Issue**: [1-2 sentences - specific mechanism. "Might break" is not acceptable; name what specifically breaks.]

**Impact**: [what happens if implemented as-is]

**Fix**: [specific change to the plan - file + what to edit, or task restructure]

**Fix Effort**: XS (<30m) / S (<2h) / M (<1d) / L (<3d)

**Found by**: [main review / security-specialist / data-integrity-specialist / etc.]
```

---

## Section 6 - Medium / Low / Info Findings

Compact table - not verbose blocks.

```markdown
### Medium / Low / Info Findings

| ID | Severity | Category | Issue | Recommendation |
|----|----------|----------|-------|----------------|
| PLN-PERF-001 | MEDIUM | Performance | Task 5 loops over users with individual DB fetch | Batch with `findMany({ where: { id: { in: [...] } } })` |
| PLN-NIT-003 | LOW | Consistency | Task 7 uses `UserId` while rest of codebase uses `userId` | Rename to match |
```

---

## Section 7 - Findings NOT Reported (Transparency)

Mandatory. Shows reviewer discipline - acknowledges the candidates that were considered and dropped.

```markdown
### Findings NOT Reported

| Potential finding | Reason dropped |
|-------------------|----------------|
| Plan uses `throw new Error()` (not typed errors) | CLAUDE.md: project convention is plain Errors normalized in middleware |
| Missing circuit breaker on external API call | Scale-to-project: pre-revenue, 5 RPS; circuit breaker is theoretical at this scale |
| Task 4 has 80 lines of inline code | Intentional - migration SQL is best linear; not a complexity smell |
```

---

## Section 8 - Positive Anchors

When the plan did something well, SAY SO. Prevents the review feeling like a hit-list.

```markdown
### Positive Anchors

- Phase 0.3 Prior Art table caught 2 existing capabilities and correctly chose extension over duplication
- Task 3's Kind=migration correctly uses forward+reverse SQL primitive (not tsc)
- Complexity Check row for `useOptimisticUpdate()` hook justified by 3 concrete sites with specific rationale
- Non-Goals explicitly exclude SSO - prevents scope creep
```

---

## Section 9 - Cross-Specialist Disagreements (if any)

When specialists suggest conflicting fixes, surface both.

```markdown
### Cross-Specialist Disagreements

**PLN-RATE-001**:
- **security-specialist (HIGH)**: add rate limiting to `/api/bulk-import`; endpoint accepts large payloads from authenticated users
- **performance-specialist (MEDIUM)**: rate limiting adds 15ms p99 at expected load; consider payload size cap + lower-cost throttling
- **Recommendation**: implement both - size cap as first defense (cheap), rate limit as second (only trips under abuse)
```

---

## Section 10 - Write Status to Plan File

`> Status: In Review (round N)` was already appended at round start (SKILL.md § Write Status). After emitting the verdict, append to the plan's header Status block (never overwrite prior lines).

```markdown
### Write Status to Plan File

Appended to docs/plans/YYYY-MM-DD-[feature].md header:

> Status: [Needs Fixes / Approved / Needs Rethink / Abandoned]
> Review-rounds: N
> Round N findings: N critical, N high, N medium
> Specialists dispatched: [list]
> Last-reviewed: YYYY-MM-DD
```

Actual edit uses the `Edit` tool on the plan file - status block grows over time, preserves history.

---

## Section 11 - Verdict & Next Step

Close with the routing.

```markdown
### Next Step

[READY TO IMPLEMENT]: Proceed to `/rem-execute docs/plans/YYYY-MM-DD-[feature].md`

[NEEDS FIXES]: Apply fixes, then:
  - Re-run `/rem-review-plan docs/plans/YYYY-MM-DD-[feature].md` for round N+1 (targeted re-review of changed sections)

[NEEDS RETHINK]: Route to `/rem-challenge` to stress-test the premise, OR `/rem-solve` to re-approach. ALSO suggest `/rem-learn` - NEEDS RETHINK is the highest-leverage moment to capture the reasoning gap before it recurs.

[PREMISE-WRONG]: Discard plan. Execute the one-task alternative directly. Suggest `/rem-learn` - "we almost reinvented <X>" is a CLAUDE.md-worthy lesson that prevents the next greenfield-fallacy plan.

Round count remaining: [3 - current]. After round 3, either ship or rethink.
```

### Recurring-pattern trigger (cross-review escalation)

When the SAME PLN-* finding code has appeared in N+ consecutive plans (scan recent `docs/plans/*.md` for finding patterns), the pattern is systemic - escalate to rem-learn:

| Pattern | Threshold | Action |
|---------|-----------|--------|
| Same PLN-DUP finding type across 3+ plans | 3 | Suggest `/rem-learn` - the team keeps reinventing something; promote to CLAUDE.md |
| Same PLN-STRUCT-* across 3+ plans | 3 | Suggest `/rem-learn` - plan template missing a section reminder; update CLAUDE.md planning-discipline rule |
| Same PLN-GAP-* (plan-vs-reality) across 2+ plans | 2 | Suggest `/rem-learn` - the gap hit twice; encode detection signal in project CLAUDE.md |
| Same author + same failure mode across rounds of ONE plan | 2 within plan | Suggest `/rem-learn` during this review - individual learning gap |

Append to the review output:

```markdown
### Systemic Pattern Detected

`<PLN-CODE>` has fired in N recent plans (see `docs/plans/<list>`).

This is no longer a one-off. Suggest `/rem-learn` to:
  1. Capture the pattern as a project CLAUDE.md rule
  2. Remove the N symptom entries from learnings.md once the CLAUDE.md rule lands
  3. Prevent the next plan from hitting the same review round
```

Don't add this every run - only when the threshold fires. Scan is fast: `grep "PLN-CODE" docs/plans/*.md`.

---

## Output rules

1. **Verdict ALWAYS comes first** (after header). Readers need the top-level answer before the detail.
2. **Prior Art + Structural findings before content findings**. Structural issues make content review moot if the plan needs major restructure.
3. **Transparency section is mandatory**. Drops demonstrate discipline. Empty Drops = suspicious - the verifier scored nothing below 80, which almost never happens; confirm the verifier ran on the full candidate list.
4. **Positive Anchors are mandatory when the plan has ANY correct aspects**. Balance the critique.
5. **Finding IDs are stable within a round**. `PLN-<CAT>-NNN` numbering starts at 001 per category per review run. When comparing across rounds, match by category + affected-file, not by ID.
6. **Write Status LAST**, after all findings emitted. Edit is append-only.
7. **When Verdict = PREMISE-WRONG, skip Sections 5-9**. No point emitting findings on a plan that shouldn't exist.
