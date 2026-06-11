# Risk Tiers, Severity Math, and Priority Scoring

> Loaded when classifying findings. Tiers drive severity adjustment; severity + exploitability + blast radius + effort drive priority ranking.

---

## File Risk Tiers

Every finding inherits its file's tier. Tier adjusts severity at emission time.

| Tier | Examples | Severity adjustment |
|------|----------|---------------------|
| **Tier 1** — security-critical | auth routes, session code, password/crypto, payment handlers, webhook receivers, user-PII writes, admin role assignment | +1 severity |
| **Tier 1** — public API | public `/api/*` handlers, server actions exposed to client, GraphQL resolvers, tRPC procedures | +1 severity |
| **Tier 2** — business logic | internal services, background jobs, data mutations, domain workflows, email/SMS senders | baseline |
| **Tier 3** — internal tools | admin-only UI, internal dashboards, utilities called by authenticated staff only | no change |
| **Tier 4** — dev / ops | build scripts, CI config, test helpers, dev-only mock servers, seed scripts | −1 severity |

**Detection rules**:
- Path contains `/auth/`, `/session/`, `/login`, `/signup`, `/reset-password`, `/webhook` → Tier 1 security
- Path contains `/api/` + no `/admin/` → Tier 1 public API
- Path contains `/admin/` + session-guarded → Tier 3
- Path contains `/scripts/`, `/build/`, `jest.setup.*`, `*.test.*`, `*.spec.*` → Tier 4
- Otherwise → Tier 2

**Coverage modifier** (stacks with tier once, capped at +1):
- No tests for the file → +1 (only if tier adjustment was 0 or negative)
- Good test coverage (>70%) → no change

**Cap**: no finding can be bumped more than +1 tier total. A MEDIUM finding in Tier 1 with no tests is HIGH, not CRITICAL.

---

## Severity Rubric

5 levels. Impact is what happens in production, probability is how likely the code path triggers.

| | Impact: Low | Impact: Medium | Impact: High |
|---|---|---|---|
| **Prob: High** | MEDIUM | HIGH | CRITICAL |
| **Prob: Medium** | LOW | MEDIUM | HIGH |
| **Prob: Low** | INFO | LOW | MEDIUM |

### Severity definitions

| Severity | Definition | Examples |
|----------|------------|----------|
| **CRITICAL** | Data loss, security bypass, auth vuln, outage, legal/compliance liability | SQL injection in login, hardcoded production secret in git, missing authz on user-data endpoint |
| **HIGH** | Incorrect business behavior, broken workflows, user-facing regression, supply-chain risk | N+1 on hot-path endpoint, IDOR, wrong cache invalidation causing stale auth'd data, exploitable type coercion |
| **MEDIUM** | Maintainability, perf, reliability degradation not yet user-visible | Missing transaction on multi-write, function too complex, middling DRY violation, over-fetching |
| **LOW** | Hygiene, style, doc drift, minor inefficiency | Magic value without constant, slightly stale doc, minor dead code |
| **INFO** | Observation, opportunity, not a bug | "This module could benefit from documentation", "consider memoizing if perf becomes an issue" |

### Auto-upgrade patterns (from `feedback_plan_vs_reality_gaps.md`)

These patterns auto-upgrade to HIGH regardless of probability:
- `AUD-PLN-GAP-API` — unverified library API
- `AUD-PLN-GAP-BUILD` — `tsc`-only verification on server pages
- `AUD-PLN-GAP-DIST` — retrofitted distribution on user-generated artifact
- `AUD-PLN-GAP-DEPLOY` — missing deploy-readiness check
- `AUD-PLN-GAP-CSS` — custom theme colors not verified with `getComputedStyle`

---

## Priority Score Formula

Once severity is finalized, compute priority for fix sequencing.

```
Priority = (Severity × Exploitability × BlastRadius) / FixEffort
```

### Scoring inputs

**Severity** (from rubric above):
- CRITICAL=5, HIGH=4, MEDIUM=3, LOW=2, INFO=1

**Exploitability** — how hard for an attacker or a bug to surface:
- **Easy=3** — reachable from public input, no auth gate, well-known attack pattern
- **Moderate=2** — requires valid session OR specific timing OR unusual input
- **Hard=1** — requires admin, internal access, or non-trivial chained conditions

**Blast Radius** — who is affected when it triggers:
- **All=4** — all users
- **Most=3** — most users (>50%)
- **Some=2** — a subset (e.g., premium only, specific geography)
- **Few=1** — one user at a time (isolated)

**Fix Effort**:
- **XS=1** — <30 min (rename, add validation, fix typo)
- **S=2** — <2h (add middleware, extract function, fix single bug)
- **M=3** — <1 day (restructure module, add migration, add tests)
- **L=4** — <3 days (refactor subsystem, schema migration)
- **XL=5** — >3 days (architecture change, multi-system)

### Example scoring

| Finding | Sev | Exp | BR | FE | Priority |
|---------|-----|-----|----|----|----------|
| SQL injection in login | CRIT=5 | Easy=3 | All=4 | S=2 | 30 |
| Missing transaction on rare admin op | MED=3 | Hard=1 | Few=1 | M=3 | 1 |
| N+1 on home page | HIGH=4 | Easy=3 | All=4 | S=2 | 24 |
| Stale doc | LOW=2 | N/A=1 | Few=1 | XS=1 | 2 |
| Unused import | INFO=1 | N/A=1 | Few=1 | XS=1 | 1 |

### Priority buckets for fix sequencing

| Score | Bucket | Action |
|-------|--------|--------|
| 20+ | **Drop-everything** | Fix before next deploy |
| 10-19 | **This sprint** | Schedule in current iteration |
| 5-9 | **This quarter** | Track in backlog |
| 1-4 | **Nice-to-have** | Fix opportunistically |

---

## Finding ID Scheme

All findings use the format: `AUD-<CAT>-<NNN>`

Category codes (see `audit-catalogue.md` for full mapping):
- `PIPE` · `SEC-INJ` · `SEC-AUTH` · `SEC-AUTHZ` · `SEC-HEAD` · `SEC-SEC`
- `QUAL-BE` · `QUAL-FE` · `FRAMEWORK`
- `DEAD` · `DRY` · `DEBT` · `SUPPLY`
- `RESIL` · `CONTAINER` · `CONTRACT` · `SCHEMA` · `CACHE` · `CONFIG`
- `A11Y` · `CONSISTENCY` · `OBS` · `CONCURRENCY`
- `PLN-GAP-API` · `PLN-GAP-BUILD` · `PLN-GAP-DIST` · `PLN-GAP-DEPLOY` · `PLN-GAP-CSS`

Numbering starts at 001 within each audit run, per category. E.g., `AUD-SEC-INJ-001` = first injection finding in this audit.

---

## Confidence Requirements

Confidence gating is owned by the **independent verifier** (SKILL.md Phase 4 / `fanout-review-protocol.md` § Stage 3), not by finders or any emitter-side rule. There is exactly ONE threshold: the verifier scores every candidate 0-100 on the shared rubric and only candidates scoring **≥ 80** ship. Finders emit liberally with `file:line` evidence, a `why_real`, and an honest `why_maybe` — they never drop a candidate on confidence grounds; that adjudication belongs to a separate context that did not generate the finding.

How verifier scores map to the report:

| Verifier score | Report as | Note |
|----------------|-----------|------|
| 90-100 | Confidence: HIGH | Verified by reading the code and tracing the path |
| 80-89 | Confidence: MEDIUM | Emit with "Confidence: MEDIUM — <why>" + a concrete verification step the user can run |
| < 80 | Dropped | Recorded (with its score) in the "Findings NOT Reported" transparency section |

Codex is never the verifier or precision gate — in DEEP mode it is one additional *finder* whose candidates flow through the same verification as everyone else's (SKILL.md Phase 6).

Never fabricate false confidence. The user has corrected this before.

---

## Scale-to-Project adjustment

Theoretical issues at micro-SaaS scale don't deserve HIGH.

| Code | Scale-to-project adjustment |
|------|------------------------------|
| Missing circuit breaker | Downgrade 1 level unless user-visible cascading failure observed |
| Missing distributed-tracing | INFO unless project has multi-service arch |
| Unbounded cache | Downgrade unless cache size monitored OR known memory-constrained env |
| Missing retry | Downgrade unless server-to-server hot path |
| Strict CSP with `unsafe-inline` | Downgrade to MEDIUM if no public form input |

Signal: project has < 10k monthly users OR < 10 RPS → apply scale adjustments.
Signal: project is pre-revenue solo-founder → apply scale adjustments aggressively.

**But never downgrade**:
- Injection (any scale)
- Auth bypass (any scale)
- Exposed secrets (any scale)
- Data loss risk (any scale)
- Compliance failures in regulated industries
