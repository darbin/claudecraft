# Prior Art Verification (Phase 2.0)

> Loaded from SKILL.md Phase 2.0. The highest-value review activity — catching duplication of existing capabilities saves 100x the effort of catching a bug after implementation.
>
> Paired with rem-plan's `prior-art-audit.md` — plans produce the table; reviewers verify it.

---

## Core protocol: claim → verify → compare

rem-plan's Phase 0.3 produces a Prior Art table. Your job as reviewer is NOT to trust it — it's to verify it. Do BOTH steps below in every review:

### Step 1 — Read the plan's Prior Art table and extract claims

What did the plan claim to find? What did it claim NOT to find? Both matter.

**Searches declaration check** (plan-contract §6): the Prior Art section MUST declare `Searches run:` / `Searches skipped:` (with reasons per skip). Two findings:

- **Missing declaration** = `PLN-STRUCT` HIGH structural finding. The plan gives no audit trail of which prior-art searches it actually performed.
- **Declared but implausible** = investigate. If the plan claims "Searches run: utilities" but your Search 3 surfaces an obvious unlisted duplicate, the declaration cannot be trusted - treat the claimed searches as not performed, compare every claim against your own results, and emit `PLN-MISS-PROCESS` for searches that were declared but evidently skipped.

### Step 2 — Run ALL 6 searches yourself, in parallel

Dispatch via `Task` subagents for speed. Each subagent returns what it found.

```
Search 1: Admin panel — admin UI pages, admin schemas (Zod), settings model
Search 2: Feature flags & env vars — .env.example, env.ts, feature-flag services, config/*
Search 3: Existing utilities — grep for function names matching what the plan creates
Search 4: Similar existing features — find features solving analogous problems
Search 5: Deprecated-but-live — @deprecated, LEGACY_, OLD_, "remove after" comments
Search 6: Recent git history — git log for commits matching plan's domain
```

Full search details + example greps live at `prior-art-audit.md`. Same 6 searches. Same expected findings. The reviewer re-runs them to verify, not to re-derive.

### Step 3 — Compare claimed vs actual

Three possible outcomes per claim:

| Outcome | Finding | Severity |
|---------|---------|----------|
| Plan's claim matches your search result | No finding | — |
| Your search found something the plan didn't list | `PLN-DUP` or `PLN-EXT` | HIGH or CRITICAL |
| Plan listed a capability that doesn't exist at the cited location | `PLN-FABRICATED` | CRITICAL |

### Step 4 — When the plan has NO Prior Art table

Emit `PLN-MISS-PROCESS` HIGH — the plan skipped its own Phase 0.3. Still run all 6 searches yourself and emit findings for anything you discover.

---

## Finding types

### PLN-DUP — plan duplicates existing capability

**Template**:
> `PLN-DUP-NNN (CRITICAL)`: plan proposes code that duplicates existing capability at `<file:line>`. Specifically: Task N creates `<thing>`, but `<equivalent-thing>` already exists at `<location>`. Recommended alternative: `<1-task change>` OR extend the existing capability.

**Example**:
> `PLN-DUP-001 (CRITICAL)`: Task 3 creates `src/lib/rateLimiter.ts` with custom in-memory counter. `rateLimit()` already exists at `src/lib/rate-limit.ts:12` with Redis-backed store. Recommended: replace Task 3 with "wrap handler X with existing `rateLimit()`".

### PLN-EXT — plan creates new when existing should be extended

**Template**:
> `PLN-EXT-NNN (HIGH)`: plan creates new abstraction when existing one could be extended. Existing: `<abstraction>` at `<location>`. Extension surface: `<what-would-change>`. Plan's Complexity Check does not justify rejecting the extension.

**Example**:
> `PLN-EXT-002 (HIGH)`: Task 7 creates `src/lib/user-rate-limit.ts` (user-keyed rate limiting). Existing `rateLimit()` at `src/lib/rate-limit.ts:12` accepts a `keyFn` parameter — extending with `keyFn: (req) => req.user.id` would satisfy the need. Complexity Check row claims "extending rejected because API is IP-based" but the API accepts arbitrary string keys.

### PLN-MISS — plan's own Prior Art is thin or missing

**Template**:
> `PLN-MISS-NNN (HIGH)`: plan's Prior Art section is missing/thin. Search N (<search-name>) returned <N> hits that should have been documented: `<list>`. This is a process finding — the author skipped their own Phase 0.3.

### PLN-FABRICATED — plan cites capability that doesn't exist

**Template**:
> `PLN-FABRICATED-NNN (CRITICAL)`: Prior Art table row N claims `<capability>` exists at `<location>`. Verification: file does not exist OR capability at that location is different from claimed. The plan has unchecked claims; premise may be wrong. Route to `/rem-challenge` or `/rem-solve`.

**Example**:
> `PLN-FABRICATED-001 (CRITICAL)`: Prior Art row 3 claims `SiteConfig.featureFlags` exists at `prisma/schema.prisma:412`. Verification: `SiteConfig` model has no `featureFlags` field; field only exists on `UserConfig` (different model). Recommendation: re-run Phase 0.3 search 1 carefully.

### PLN-MISLABELED — plan type doesn't match what it does

**Template**:
> `PLN-MISLABELED-NNN (HIGH)`: plan declares type=`refactor` but introduces `<N>` new files + `<M>` new abstractions. A refactor moves existing code, it doesn't create new surface. Re-classify as `new-capability` or revise tasks to true refactor scope.

**When to emit**: plan type claim + task content mismatch.

---

## Riskiest Assumption audit (MANDATORY)

After Prior Art, verify the plan's Riskiest Assumption (Phase 0.5 output from rem-plan) has been validated.

| Plan state | Action | Finding if wrong |
|------------|--------|------------------|
| Validated in-header with evidence | Re-read cited file / re-run cited command. Does evidence support the claim? | If no → `PLN-ASSUMPTION-FALSE` CRITICAL |
| Task 0 pending validation | Verify Task 0 CAN validate: right file scope, right verify primitive, right failure criterion | If no → `PLN-ASSUMPTION-UNVALIDATABLE` HIGH |
| Neither | Plan is not ready for execution | `PLN-ASSUMPTION-UNVALIDATED` CRITICAL |

**Example (PLN-ASSUMPTION-FALSE)**:
> `PLN-ASSUMPTION-FALSE-001 (CRITICAL)`: plan's Riskiest Assumption is "We assume Prisma 7's adapter-pg handles this transaction pattern." Validation claim: "Verified by reading `node_modules/@prisma/adapter-pg/src/transaction.ts`." Re-read: transaction.ts exists but does NOT handle the pattern the plan uses (nested transactions). The validation evidence does not support the claim.

---

## Premise-wrong exit

If Phase 2.0 reveals the entire plan is unnecessary (existing capability already satisfies the need):

- **Verdict**: `PREMISE-WRONG`
- **Action**: surface the existing capability + the one-task alternative
- **Do NOT proceed** with detailed review of a plan that shouldn't exist

**Output template**:
```markdown
## Verdict: PREMISE-WRONG

The premise check revealed the plan is unnecessary.

**Existing capability satisfies the need**: `<capability>` at `<file:line>`.

**One-task alternative**:
  Change `<setting>` from `<current>` to `<desired>`. No new code required.

**What this replaces**: [list of now-unnecessary tasks in the draft plan]

**Recommended action**: discard draft plan. Execute the one-task alternative directly.
```

This is the single most valuable review outcome — the plan is abandoned before a line of code is written.

---

## Worked example — a full Phase 2.0 review

### Plan excerpt

```markdown
## Goal
Add configurable install prompt dismiss window (per-mode: pwa vs bookmark)

## Prior Art & Existing Capabilities
| Capability | Location | Satisfies? | Reuse / Extend / Rejected |
|------------|----------|------------|--------------------------|
| `installPromptConfig` table | `prisma/schema.prisma:412` | No | — |

## Tasks
Task 1: create migration adding `install_prompt_config` table
Task 2: create Zod schema
Task 3: create admin UI page
Task 4: wire config loader
...
```

### Reviewer runs the 6 searches

**Search 1 (admin panel)**: `grep -rn "installPrompt\|install_prompt" src/`

**Finding**: `SiteConfig.installPromptDismissHours` exists at `prisma/schema.prisma:387`. Already admin-configurable at `app/admin/settings/page.tsx:42`. Controls dismiss window globally.

### Compare to plan's claim

Plan claims `installPromptConfig` table exists at `schema.prisma:412`. Verification:
- `schema.prisma:412` has... `accountDeletedAt` field. Not `installPromptConfig`.
- `installPromptConfig` table: not found anywhere in schema.
- `installPromptDismissHours`: exists at `SiteConfig:387`, not listed in plan's Prior Art.

### Findings emitted

```markdown
### PLN-FABRICATED-001 (CRITICAL)
Prior Art row 1 claims `installPromptConfig` table exists at `prisma/schema.prisma:412`. Actual: that line contains `accountDeletedAt`; no such table exists. Plan has unchecked claims.

### PLN-DUP-001 (CRITICAL)
`SiteConfig.installPromptDismissHours` at `prisma/schema.prisma:387` already provides configurable dismiss window. Plan proposes a new table for the same purpose.

**Plan type check**: plan declared type=`new-capability`. But existing capability satisfies 80% of the need (global dismiss window). Per-mode variation would be a small extension, not a new capability. Re-classify as `behavior-change` with 1-2 tasks.

### PLN-MISS-PROCESS-001 (HIGH)
Plan's Prior Art table has 1 row. Search 1 (admin panel) returns the SiteConfig capability that wasn't listed. Search 4 (similar features) returns `UserConfig.notificationDismissHours` — analogous pattern that could inform the per-mode design.

### Verdict: PREMISE-WRONG

The premise check revealed the plan is unnecessary (full replacement) — existing `SiteConfig.installPromptDismissHours` satisfies the global dismiss-window need. Per-mode variation is a simple extension, not a new table.

**One-task alternative**:
  Add `installPromptDismissHoursByMode: Json?` to `SiteConfig` (fallback to `installPromptDismissHours` for null modes). Update admin UI to allow per-mode override.

Recommended: discard draft plan. Re-classify as `behavior-change`. If you want the per-mode variation, run `/rem-plan` again with the SiteConfig extension as the starting point.
```

This review saved 4 planned tasks + associated code + a migration. Phase 2.0 is the highest-value review activity.

---

## Anti-patterns

### Reviewing without re-running the searches

Wrong: trust the plan's Prior Art table and move on.

Right: re-run every search. Authors make honest mistakes; Phase 2.0 verification catches them before implementation.

### Re-deriving the 6 searches from scratch

Wrong: invent your own search queries.

Right: read the 6-search catalogue in `prior-art-audit.md`. Use the same searches. Consistency makes the skill predictable.

### Skipping Phase 2.0 for "simple" plans

Wrong: "This plan is 2 tasks, skip Prior Art."

Right: the smaller the plan, the higher the fraction of it that might be an unnecessary duplicate. Phase 2.0 is fast on small plans — no reason to skip.
