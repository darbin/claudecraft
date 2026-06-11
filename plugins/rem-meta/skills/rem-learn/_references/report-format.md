# Report Format (Step 7)

> Loaded from SKILL.md Step 7. The canonical output shape. A user reading the report should see: what was captured, what was skipped, what was consolidated, what was escalated, and what CLAUDE.md changes happened (or didn't).

---

## Section order

Emit in this exact order — the user scans top-to-bottom:

1. Lessons Captured
2. Lesson Chains
3. Maintenance Actions
4. Updated Files
5. Prevention Rules
6. Session Knowledge Score

Empty sections get explicit "none" markers, not omitted headers. Predictable structure helps the user quickly see state.

---

## Section 1 — Lessons Captured

```markdown
### Lessons Captured

| # | Lesson | Category | Impact | ~Cost | Destination | Action |
|---|--------|----------|--------|-------|-------------|--------|
| 1 | JWT_EXP env var parsed as seconds not days | Config Trap | Critical | 40m | learnings.md | New |
| 2 | Running `prisma generate` changes type files | Framework Gotcha | Medium | 5m | learnings.md | New |
| 3 | Use `user_*` prefix for auto-memory feedback files | Agent/Tool Insight | Low | - | MEMORY.md | New |
| 4 | Rate limiter util already exists at lib/rate-limit.ts | Architecture Pattern | Medium | 10m | learnings.md | Confirmed 2026-04-17 |
| 5 | Stop using `useMemo` for object literals | Convention | High | 15m | CLAUDE.md | Escalated (3rd entry) |

**Total session knowledge cost**: ~70m on avoidable mistakes
**Confirmed existing lessons**: 1 (existing KB is still valid)
```

If zero lessons: "Clean session — no avoidable mistakes. Existing knowledge verified."

### Action column values

| Action | Meaning |
|--------|---------|
| New | First time this pattern captured |
| Enhanced | Existing entry; added nuance / updated date |
| Corrected | Previous entry was wrong; updated with corrected version + history |
| Confirmed YYYY-MM-DD | Session reinforces existing entry — append confirmation date |
| Escalated | Promoted from learnings.md to CLAUDE.md (or CLAUDE.md to global) |
| Consolidated | Merged with N other entries into one comprehensive entry |
| Removed | Stale / wrong / superseded; deleted with reason |

---

## Section 2 — Lesson Chains

When lessons form causal chains (Step 2 output), surface them as trees:

```markdown
### Lesson Chains

**Chain 1** — root: #1 (JWT_EXP parsed as seconds)

```
JWT_EXP=5 misinterpreted as seconds (Root — 40m impact)
  ├─ Misled to debug DB connection (symptom — 15m of 40m)
  ├─ Misled to swap Prisma adapter (symptom — 10m of 40m)
  └─ Ran `prisma generate`, cascaded TS errors (regression — 5m of 40m)
       └─ Captured separately as #2 (runs prisma generate changes types)
```

**Chain 2** — no chain (lessons #3, #4, #5 are independent)
```

If no chains: "No chains — lessons were independent."

### Why chains matter

Chains show the root cause vs symptoms. Future sessions recognize the chain by seeing the symptoms first, then jump to the root — saving the full chain's time budget.

---

## Section 3 — Maintenance Actions

What happened to the KB during this rem-learn run, beyond adding new entries:

```markdown
### Maintenance Actions

| Action | Detail |
|--------|--------|
| Consolidated | Merged 3 Prisma entries into `## Prisma gotchas` section with compressed bullets |
| Removed/corrected | Deleted `feedback_old_api.md` (deprecated API no longer in use) |
| Escalated to CLAUDE.md | #5 — now a project convention: "Never `useMemo` object literals" |
| Propagated cross-AI | None this run (no universal-scope lessons) |
| MEMORY.md lines | 142 / 200 max |
| learnings.md | 6 sections × 47 entries (archived 12 entries > 18 months old to `learnings-archive-2025.md`) |
```

Always report file sizes — lets the user spot approaching limits before truncation hits.

---

## Section 4 — Updated Files

List every file touched + a 1-line summary. Enables quick git-diff review.

```markdown
### Updated Files

- `learnings.md` — Added entries #1, #2; consolidated 3 Prisma entries; removed 12 archived entries
- `MEMORY.md` — Added #3; trimmed 2 stale pointers
- `CLAUDE.md` — Added #5 convention under `## Conventions` section
- `feedback_em_dash.md` — No change (confirmed still accurate)
- `learnings-archive-2025.md` — Created; moved 12 stale entries
```

If no files updated: "No files updated — clean session."

---

## Section 5 — Prevention Rules

For each lesson, emit ONE imperative sentence — the rule a future session should follow. Format templates:

- "ALWAYS X before Y"
- "NEVER X — use Y instead"
- "WHEN you see X, check Y first"
- "IF X fails with Y, the cause is Z"

```markdown
### Prevention Rules

- ALWAYS include time unit suffix in env var names (`JWT_EXP_DAYS`, not `JWT_EXP`) — misinterpreted units caused 40m debug session
- WHEN `prisma generate` is run, commit generated type files OR expect TS errors
- NEVER `useMemo` for object literals — they're cheap to re-create; memoization cost > gain (promoted to CLAUDE.md)
- WHEN building filter objects from optional URL params, branch on presence; `undefined` crashes Prisma P2009
- WHEN seeding junction tables with admin-writable rows, use `skipDuplicates: true` — never `deleteMany + createMany`
```

Prevention Rules are the single most actionable output — they go straight into the next session's context if needed.

---

## Section 6 — Session Knowledge Score

A meta-summary of the session's knowledge production:

```markdown
### Session Knowledge Score

- **Lessons**: 5 new · 0 enhanced · 1 confirmed · 12 pruned
- **Quality**: High (all have code + exact errors + dates)
- **Chains**: 1 root-cause chain identified (saves ~40m in future similar sessions)
- **Escalations**: 1 to CLAUDE.md (no global this run)
- **Time saved next session**: ~70m (sum of avoidable costs if repeat occurs)
- **Blind spots**: `src/components/Billing/*` was touched but no lessons extracted — smooth work OR unexamined assumptions
```

### Quality levels

| Level | Criteria |
|-------|----------|
| High | All entries have code + exact errors + dates + keywords |
| Medium | Most entries specific, a few are compressed-but-fine |
| Low | Some entries are vague, missing fields, or incomplete rewrite-pending |

If Quality = Low, flag explicitly: "X entries need rewrite — save disabled until quality checklist passes."

### Blind spots

Files that were edited but produced NO lessons. Two interpretations:
1. **Smooth work** — the author knew what they were doing; no gotchas hit
2. **Unexamined assumptions** — the author's work "just happened to be correct"; future sessions might not be so lucky

Naming the blind spots lets a reader judge which interpretation applies.

---

## Empty-session handling

If the session had zero extractable lessons (rare but valid):

```markdown
## Lessons captured: 0

**Verdict**: Clean session — no avoidable mistakes.

**What was verified**:
- Confirmed #3 (existing JWT env-var lesson) — behavior still matches
- Confirmed #7 (Prisma lazy singleton pattern) — still works

**Blind spots**:
- Touched auth flow without triggering any existing learnings — worth a focused review next session

No updates to learnings.md, MEMORY.md, or CLAUDE.md.
```

Explicit empty-session output is valuable — tells the user the KB is current, not that rem-learn skipped its job.

---

## Anti-patterns in reporting

### Reporting without Updated Files

Wrong: report lessons captured but not which files changed.

Right: always list files. Lets the user git-diff for review before committing the KB changes.

### Hiding consolidation / deletion

Wrong: only report additions. Deletions feel scary to report.

Right: deletions are the most valuable maintenance — report them prominently. Hiding makes the KB feel "always growing" which masks drift.

### Skipping Prevention Rules

Wrong: "the lesson body says what to do — why repeat?"

Right: Prevention Rules are the compressed trigger-form a future session can scan quickly. The lesson body is the reference; Prevention Rules are the automation.

### Claiming time saved when the lesson is rare

Wrong: "Time saved next session: ~40m" when the lesson is Rare/Edge.

Right: scale claimed time by frequency. Rare lesson = "Time saved WHEN this recurs: ~40m (frequency: Rare)." Honest accounting prevents Inflation of the KB's claimed value.

### No blind-spot callout

Wrong: report lessons and stop.

Right: name the files/areas touched without producing lessons. Blind spots are where future incidents lurk.
