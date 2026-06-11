# Prior Art & Existing Capabilities Audit (Phase 0.3)

> The single highest-value phase in rem-plan. Loaded from SKILL.md Phase 0.3.
> **The most common and most expensive plan failure is proposing new code for needs already met by an existing admin toggle, feature flag, config value, or utility.** This file is the guard.

---

## The question to answer (literal)

> "Does this need already have a solution in the codebase — an admin panel toggle, a feature flag, a config value, an env var, an existing utility, a similar feature that can be extended, or a deprecated-but-live implementation that can be revived?"

If yes, the plan is 1 task: "change setting X from A to B" — not a 15-task feature. STOP and surface the existing capability before writing anything else.

---

## Plan type classification

Declare plan type in the Prior Art table. rem-execute branches on this, rem-review-plan applies different rigor per type.

| Plan type | Signal | What it affects downstream |
|-----------|--------|----------------------------|
| **new-capability** | adds feature, endpoint, page, flow | Full review rigor |
| **behavior-change** | modifies existing feature behavior | Full review rigor |
| **config-toggle** | changes behavior without new code | Early-exit if admin toggle satisfies need |
| **revival** | re-enabling / rebuilding something previously shipped | Require git-history evidence of prior attempt |
| **refactor** | pure behavior-preserving restructure | rem-review-plan relaxes "new-abstraction-justified" — refactors move existing code |
| **bug-fix** | fix specific broken behavior | Requires root-cause evidence in Riskiest Assumption |
| **migration** | schema / data migration | Triggers data-integrity specialist review |
| **other** | — | Default rigor |

**Classify first, then search — but run all 6 searches regardless of type.** A "refactor" might touch an area with an admin toggle that changes its scope; a "bug-fix" often has a config-value alternative. Under-reading costs 10x the token cost of over-searching.

---

## The 6 searches (run all 6 for every plan)

### 1. Admin panel

Grep for admin-configurable settings touching this concern.

**Where to look**:
- Admin UI pages: `grep -rn "admin" --include="*.tsx" --include="*.ts" app/admin src/app/admin pages/admin`
- Admin schemas (Zod): `grep -rn "adminSchema\|settingsSchema\|configSchema"`
- Settings model: `grep -rn "SiteConfig\|AppConfig\|FeatureFlag\|Settings" prisma/schema.prisma`

**Example**:
```bash
# Plan wants to add "configurable install prompt timing"
grep -rn "promptSequence\|installPromptDismissHours" src/
# ↓ hit: SiteConfig.installPromptDismissHours already exists in admin
```

### 2. Feature flags and env vars

Grep config + env for existing toggles.

```bash
cat .env.example
grep -rn "process.env\." src/lib/env.ts
grep -rn "featureFlags\|flags\." src/
ls config/
```

### 3. Existing utilities / helpers

Grep for functions / helpers matching the problem verb.

```bash
# Plan wants to add "rate limiting to endpoint X"
grep -rn "rateLimit\|rate_limit\|throttle\|debounce" src/
```

### 4. Similar existing features

Find 1-2 features that solve an analogous problem. Can they be extended instead of duplicated?

**Heuristic**: if the plan is "add pagination to table Y", check how pagination is implemented on table X. Use that pattern, don't invent a new one.

### 5. Deprecated-but-live implementations

```bash
grep -rn "@deprecated\|LEGACY_\|OLD_\|\"remove after" src/
git log --all --oneline --grep="deprecate\|disable\|remove"
```

Old implementations may already do what's needed — revival is often cheaper than rebuild.

### 6. Recent git history

```bash
git log --oneline --since='60 days ago' -- <relevant paths>
git log --all --oneline --grep="<topic keyword>"
```

Someone may have already attempted / partially built this.

---

## Prior Art table (goes into the plan header)

```markdown
## Prior Art & Existing Capabilities

| Capability | Location | Satisfies? | Reuse / Extend / Rejected |
|------------|----------|------------|---------------------------|
| `SiteConfig.installPromptDismissHours` (admin-configurable) | `prisma/schema.prisma:412` + admin settings page | Partially - controls dismiss cooldown but not per-mode | Extend - add cooldown per install mode (pwa/bookmark) |
| `rateLimit()` utility | `src/lib/rate-limit.ts` | Yes for IP-based | Reuse as-is |
| Old `exitIntentHandler` (disabled) | `src/lib/exit-intent.ts` (unused since commit abc123) | No - different trigger semantics | Rejected - revival considered in Complexity Check |
```

Paste each search's command + findings into the table. Reviewers re-run the same searches in parallel and flag any discrepancy between claimed and actual results.

---

## Decision gate

After the table, answer explicitly:

### If existing capabilities satisfy the need

The plan is 1 task — "change setting X from A to B" or "re-enable feature Y". STOP. Do not proceed to a full plan structure. Surface to the user:

> "Prior Art Audit found an existing capability that satisfies this need: `<capability>` at `<location>`. Proposed plan: change `<setting>` from `<current>` to `<desired>`. No new code required. Proceed?"

### If existing capabilities partially satisfy

Extend them rather than duplicate. Every new file/abstraction in the plan must explain why extending the existing capability was rejected (goes in Complexity Check — see `complexity-check.md`).

### If nothing relevant exists

Proceed to Phase 0.4 with a clean conscience — but the plan must still cite the searches performed so reviewers can verify.

---

## Greenfield-fallacy anti-patterns (NEVER do this)

Concrete examples of failures caught in prior plans:

### Anti-pattern 1 — inventing config that already exists

**Wrong**: plan proposes "add `INSTALL_PROMPT_SEQUENCE_HOURS` env var + config loader + admin UI field".

**Right**: `SiteConfig.installPromptDismissHours` already exists. Plan = "change the default from 24 to 48" (1 task).

**Why it failed**: author didn't grep the SiteConfig model. Phase 0.3 search 1 (admin panel) would have caught it.

### Anti-pattern 2 — duplicating a utility

**Wrong**: plan proposes `src/lib/rateLimitMiddleware.ts` with custom in-memory counter.

**Right**: `rateLimit()` exists in `src/lib/rate-limit.ts` with Redis-backed store. Plan = "wrap handler X with `rateLimit()`".

**Why it failed**: author searched for `middleware` not for the verb (`throttle`, `limit`). Search 3 (utilities — by verb) catches this.

### Anti-pattern 3 — new feature-flag system

**Wrong**: plan proposes installing LaunchDarkly SDK + creating `useFeatureFlag()` hook + adding admin UI.

**Right**: the project has env-based flags in `src/lib/env.ts` with 12 existing flags. Plan = "add `ENABLE_NEW_CHECKOUT` to env schema + 1 consumer".

**Why it failed**: author assumed "feature flags need a platform". Search 2 (env + config) catches this.

### Anti-pattern 4 — rebuilding a revived-but-disabled feature

**Wrong**: plan proposes building "exit-intent popup" from scratch — new listener, new component, new analytics.

**Right**: `src/lib/exit-intent.ts` exists (disabled 6 months ago). Git log shows it was disabled due to CSP issue, not functional problem. Plan = "re-enable + fix CSP entry for inline handler".

**Why it failed**: author didn't grep deprecated code. Search 5 catches this.

---

## Reviewer verification (what rem-review-plan does)

rem-review-plan re-runs the same 6 searches in parallel via Task subagents, then compares:

| Outcome | Finding |
|---------|---------|
| Plan's claim matches reality | No finding |
| Plan missed something the reviewer found | `PLN-DUP` or `PLN-EXT` HIGH |
| Plan listed a capability that doesn't exist at the cited location | `PLN-FABRICATED` CRITICAL — premise may be wrong |
| Plan has NO Prior Art table at all | `PLN-MISS-PROCESS` HIGH |

This is why the searches MUST be truthful — reviewers verify, they don't trust.

---

## When to skip this phase

Never. Even "pure refactor" plans run Phase 0.3 — a refactor that doesn't check for an existing admin toggle may end up re-implementing a config path that was admin-editable before.

The only legitimate skip is if the user explicitly says: "I've already done the prior-art audit, skip Phase 0.3." And even then, the plan's Prior Art section should say "User-asserted: no prior art exists" so reviewers know to double-check.
