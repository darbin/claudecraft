# Audit Output Specification

> The canonical artifact shape rem-audit produces. SKILL.md references this file; don't re-derive.
> Consistent output shape = downstream skills (rem-plan, rem-refactor, rem-test) can consume findings without heuristic parsing.

---

## Output header

```markdown
## Audit - Mode: [QUICK | STANDARD | DEEP | FOCUSED | PLAN-AWARE | INCREMENTAL]
Scope: [path(s) or "full repo"] · Stack: [detected frameworks]
Findings: N critical · N high · N medium · N low · N info · (N dropped in Phase 4)
Codex second opinion: [available/unavailable] · Prior audit: [date or "none"]
Confidence (overall): HIGH/MEDIUM/LOW
```

---

## Section 1 - Convention Context Loaded

Always include. Transparency builds trust.

```markdown
### Convention Context Loaded
- **CLAUDE.md rules applied** (top 3-5 most relevant):
  - [rule]
- **Learnings applied** (prevented false flags):
  - [learning]
- **DO NOT FLAG list** built from above:
  - [pattern]
- **Stack detected**: [list]
- **Framework pitfalls loaded**: [which sections of framework-pitfalls.md]
```

---

## Section 2 - Mode-Specific Output

### QUICK mode

```markdown
### Verdict: [GO | NO-GO | GO-WITH-CAVEATS]

Top 5 findings (priority-ordered):

| ID | Sev | Category | File:Line | Issue | Fix |
|----|-----|----------|-----------|-------|-----|
| AUD-SEC-INJ-001 | CRIT | SQLi | src/api/login.ts:42 | User email concatenated into raw SQL | Use parameterized query |
| ... | ... | ... | ... | ... | ... |

**If NO-GO**: the specific findings that block shipping: [list of IDs]
```

Nothing else in QUICK mode. No risk matrix, no heatmap, no trend comparison.

### STANDARD / DEEP / PLAN-AWARE modes - full output

Proceed with Sections 3-10 below.

---

## Section 3 - Plan Verification (PLAN-AWARE only)

```markdown
### Plan Verification
- **Plan**: `docs/plans/YYYY-MM-DD-<name>.md`
- **File Map ↔ actual diff**: N match · N planned-not-touched · N touched-not-planned
- **Non-Goals respected**: Yes / No (cite violations)
- **Acceptance Criteria verifiable**: N/N (list missing)
- **Plan-vs-reality gap hits**: [list AUD-PLN-GAP-* IDs]
- **Positive anchors**: [what the plan got right - keeps review fair]
```

---

## Section 4 - Critical + High Findings

One entry per finding. Field names follow the shared Explainable Finding contract at `finding-format.md` (What / Why it matters / Fix / Effort + Risk); the remaining fields are audit-specific metadata.

```markdown
### Finding AUD-<CAT>-NNN - [SEVERITY]

**Category**: [Security / Architecture / Logic / ...]
**File**: `path/to/file.ts:42`
**Tier**: 1 (public API) / 2 (business logic) / 3 (internal) / 4 (dev)
**Confidence**: HIGH (>90%) / MEDIUM (80-90%)
**Exploitability**: Easy / Moderate / Hard
**Blast Radius**: All / Most / Some / Few
**Detection**: Immediate / Delayed / Silent

**What**: [1-2 sentences of fact - file:line, literal value, specific mismatch. Not "security could be improved" but "user input from `req.body.slug` at handlers/video.go:45 reaches `db.Where()` at line 52 without sanitization"]

**Why it matters**: [plain-English consequence - what breaks in production, who notices, how bad. Translate jargon; don't restate "What"]

**Fix**: [concrete action - diff or code snippet if small, exact command if applicable; name the file(s) to change]

**Effort**: XS (<30m) / S (30-90m) / M (half-day) / L (multi-day) / XL (multi-week)

**Risk**: None / Low / Medium / High - [what specifically could break]

**Blocks**: [other finding IDs that should be fixed after this]

**Convention check**: Verified not in DO-NOT-FLAG list. [If applicable: matches pattern in `other/file.ts`]

**Priority Score**: [computed per risk-tiers.md formula]
```

---

## Section 5 - Medium / Low / Info

Compact table (not per-finding verbose blocks):

```markdown
### Medium / Low / Info Findings

| ID | Sev | Cat | File:Line | Issue | Fix | Effort |
|----|-----|-----|-----------|-------|-----|--------|
| AUD-DRY-001 | MED | DRY | src/api/users.ts + src/api/orgs.ts | Duplicated pagination logic | Extract `paginate()` util | S |
| ... | | | | | | |
```

---

## Section 6 - Findings NOT Reported (Transparency)

Always include. Zero false positives is the goal - showing what was considered AND dropped demonstrates discipline.

```markdown
### Findings NOT Reported

| Potential finding | Reason dropped | Reference |
|-------------------|----------------|-----------|
| `sk_live_...` in config.ts | Stripe publishable key, designed for public use | false-positives.md § FP-SEC-4 |
| `formatCurrency` export unused | Imported via dynamic import in `app/[locale]/page.tsx` | false-positives.md § FP-DEAD-1 |
| `dangerouslySetInnerHTML` in BlogPost | `content` sanitized by `unified` rehype-sanitize pipeline | false-positives.md § FP-SEC-1 |
| `console.log` in `scripts/seed.ts` | Tier-4 dev script; expected output | Tier adjustment |
| Missing circuit breaker | Micro-SaaS scale; would be theoretical | Scale-to-project adjustment |
```

---

## Section 7 - Healthy Areas

Balance the critique. Build confidence in what's done well.

```markdown
### Healthy Areas

| Area | What's done well |
|------|------------------|
| `src/lib/auth/` | Middleware-first auth with consistent session shape, good coverage (87%) |
| Prisma schema | All relations explicit with onDelete specified, unique constraints present |
| Error handling | Consistent `AppError` pattern with global middleware |
```

---

## Section 8 - Summary Statistics

```markdown
### Summary

**Findings by severity**:
- CRITICAL: N [(N dropped)]
- HIGH: N
- MEDIUM: N
- LOW: N
- INFO: N

**Findings by category**: [histogram or list]

**Top 5 riskiest files** (weighted by severity × count):
1. `path/a.ts` - N findings, 1 CRIT, 2 HIGH
2. `path/b.ts` - N findings, 3 HIGH
3. ...

**Overall health**: SOLID / NEEDS WORK / RISKY

**Health Scores** (0-10 each):
- Supply chain: X/10
- DRY: X/10
- Dead code: X/10
- Production resilience: X/10
- API contract consistency: X/10
- A11y compliance: X/10
- Test coverage: X/10
- Security hygiene: X/10
- Schema integrity: X/10
- Observability: X/10
```

---

## Section 9 - Visual Aids (DEEP / STANDARD modes)

### Coverage Heatmap

```markdown
### Coverage Heatmap

Findings per directory, severity-colored:

src/
├── api/           ████████ 8 findings (1 C, 2 H, 3 M, 2 L)
├── components/    ███ 3 findings (2 M, 1 L)
├── lib/           █ 1 finding (1 L)
└── pages/         ██████████ 10 findings (3 H, 5 M, 2 L)
```

### Risk Matrix (Severity × Fix Effort)

```markdown
### Risk Matrix - Quick Wins in top-left

            | XS        | S         | M         | L         | XL
-----------+-----------+-----------+-----------+-----------+-----------
CRITICAL   | AUD-001   |           |           |           |
HIGH       | AUD-003   | AUD-007   | AUD-012   |           |
MEDIUM     | AUD-004   | AUD-008   | AUD-011   | AUD-015   |
LOW        | AUD-005   | AUD-009   |           |           |
INFO       | AUD-006   |           |           |           |
```

Top-left (CRITICAL, XS) = drop-everything quick wins. Bottom-right (INFO, XL) = likely ignore.

### Fix Dependency Graph

```markdown
### Fix Dependencies

AUD-SEC-INJ-001 (SQL injection in login)
    ↓ blocks
AUD-SEC-AUTH-003 (session fixation on login)
    ↓ blocks
AUD-SEC-AUTHZ-002 (IDOR on profile)

AUD-SCHEMA-001 (missing unique on email)
    ↓ blocks
AUD-CONSISTENCY-004 (email normalization drift)
```

---

## Section 10 - Fix Sequencing Plan

```markdown
### Fix Sequencing Plan

**Batch 1 - Drop-everything (priority 20+)**:
- AUD-SEC-INJ-001 - SQL injection, login - fix SAME DAY
- AUD-SEC-AUTH-003 - Missing JWT exp - fix SAME DAY
- (suggest: `/rem-root-cause` → fix → `/rem-verify`)

**Batch 2 - This sprint (priority 10-19)**:
- [grouped fixes]
- (suggest: `/rem-plan` → `/rem-execute` if multi-file)

**Batch 3 - Quick wins (high-priority, low-effort XS)**:
- [batch of XS fixes as single PR]

**Batch 4 - Supply chain batch**:
- [all dep updates in one PR]

**Batch 5 - DRY refactors**:
- (suggest: `/rem-refactor`)

**Batch 6 - Dead code cleanup**:
- [single PR for all dead code]

**Batch 7 - A11y sprint**:
- (suggest: `/rem-review-ux` for detailed UX work)

**Batch 8 - Test debt**:
- (suggest: `/rem-test` for coverage gaps)

For each batch: effort range, regression risk, testing needs, suggested PR title.
```

---

## Section 11 - Codex Second Opinion (if run)

```markdown
### Codex Second Opinion

Dispatched: `codex exec "Security + quality audit of [high-risk dirs]..."`

**Both Claude and Codex found**:
- AUD-SEC-INJ-001 - confirmed HIGH confidence

**Only Codex found** (Claude verify first):
- [finding] - Claude verification: [result]

**Only Claude found** (report as primary):
- [finding]

**Disagreements** (present both for user judgment):
- Finding X: Claude says Y, Codex says Z - [brief analysis]

If Codex unavailable: "Codex second opinion unavailable; proceeded with Claude analysis alone."
```

---

## Section 12 - Trend Comparison (if prior audit exists)

```markdown
### Trend Comparison

**Previous audit**: `docs/audits/YYYY-MM-DD-audit.md` (N findings, N CRIT, N HIGH)

- **Resolved since last**: [N findings] (list IDs + where fix landed)
- **Still open**: [N findings]
- **New since last**: [N findings]
- **Recurring** (new instance of same pattern): [N findings] - indicates a systemic issue; suggest CLAUDE.md rule

**Severity trend**: IMPROVING / STABLE / DEGRADING
```

---

## Section 13 - Completion Status

```markdown
### Completion Status

**DONE** - all categories scanned, all findings validated, no blocking questions.
**DONE_WITH_CONCERNS** - scan complete but [list unassessed areas + reasons].
**BLOCKED** - couldn't complete audit: [reason; missing access, ambiguous scope, build broken].
**NEEDS_CONTEXT** - unresolved questions that would change findings: [list].
```

---

## Section 14 - Next Steps & Routing

MUST follow the shared contract at `next-steps-contract.md`: cluster findings into 2-3 named paths, exactly one `→ RECOMMENDED FIRST` with a one-sentence why, a Deferred row covering every remaining finding, and a final invitational action line. A flat "route to /rem-X if Y" list is banned.

```markdown
### Next Steps - Choose Your Path

**→ Option A: [memorable bundle name, e.g. "Security Hardening Bundle"]** `[RECOMMENDED FIRST]`
- Findings: [AUD-SEC-INJ-001, AUD-SEC-AUTH-003, ...]
- Effort: [XS/S/M/L/XL]
- Impact: [concrete consequence, e.g. "closes the two exploitable holes before next deploy"]
- Handoff: [self / `/rem-plan` → `/rem-execute` / `/rem-refactor` / `/rem-root-cause`]
- Why recommended: [one sentence answering "what do I do Monday morning?" - impact-per-effort, unblocking, or risk reduction]

**Option B: [memorable name, e.g. "DRY + Dead Code Cleanup"]**
- Findings: [IDs]
- Effort: [XS/S/M/L/XL]
- Impact: [concrete]
- Handoff: [self / `/rem-X`]
- Why deferred: [one sentence - depends on A, lower ROI, etc.]

**Option C: [memorable name]** (only if a third coherent bundle exists)
- [same fields as B]

**Deferred** (valid but lower priority): [remaining finding IDs]. [One sentence on why they're parked.]

Want me to start the recommended path now? `/[skill]` would [what running it does]. Or I can [adjust scope / re-run after X].
```

**Bundle-building raw material** (collapse these routes into the named paths above - never emit this matrix as the final answer):
- Coordinated multi-file changes (5+ HIGH/CRITICAL or 3+-file blast radius) → `/rem-plan` (pass AUD IDs so Prior Art cites them) → `/rem-execute`
- Localized structural findings (DRY, file splits, dead code) → `/rem-refactor`
- Coverage gaps (AUD-DEBT-*) → `/rem-test`
- A11y cluster → `/rem-review-ux` · SEO / metadata → `/rem-seo`
- Root cause unclear → `/rem-root-cause` · Recurring patterns / FP-catalog additions → `/rem-learn`

**Save report**: `docs/audits/YYYY-MM-DD-audit.md` for trend comparison next time.

---

## Section 15 - Learning Capture Prompt

```markdown
### Learning Capture

The following patterns are candidates for permanent rules. Consider running `/rem-learn` to save them.

**Patterns that repeated across findings**:
- [Pattern] appeared in [N findings] - candidate for CLAUDE.md rule
- [Other pattern] - already in learnings.md (no action)

**False-positives dropped but worth documenting**:
- [Pattern the audit almost flagged] - [why it's intentional] - candidate for false-positives.md addition

**Unresolved questions for the team**:
- [Question] - could become a CLAUDE.md convention if answered
```

---

## "No code changes" reminder

Always end with a reminder that audit is non-mutating:

```markdown
---
**Non-mutating audit.** Output is report + fix plan only. Route to `/rem-refactor` or `/rem-plan` → `/rem-execute` to make changes.
```
