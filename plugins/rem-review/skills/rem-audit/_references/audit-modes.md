# Audit Modes — Scope, Time Budget, and Routing

> Load from SKILL.md Phase 0.3. The mode determines which categories to run, which time budget to respect, and which output variant to emit.
> A full 24-category audit on every invocation is wasteful and noisy. Routing by intent + scope makes the skill proportional.

---

## Mode selection decision tree

```
Does $ARGUMENTS contain "--harness" / "harness" / "my claude setup" / "skill usage" / "claude config"?
  YES → HARNESS MODE (audits ~/.claude/, not the codebase — see harness-mode.md)
  NO ↓
Is $ARGUMENTS a plan file (docs/plans/*.md)?
  YES → PLAN-AWARE MODE
  NO ↓
Is $ARGUMENTS a file list or glob (src/**/*.ts)?
  YES → FOCUSED MODE (scope limited to listed files + their blast radius)
  NO ↓
Does $ARGUMENTS contain "quick" / "health" / "fast" / "smoke"?
  YES → QUICK MODE
  NO ↓
Does $ARGUMENTS contain "deep" / "thorough" / "full" / "pre-release"?
  YES → DEEP MODE
  NO ↓
Does $ARGUMENTS contain "since-last" / "incremental" AND a prior audit exists?
  YES → INCREMENTAL MODE (diff from last audit)
  NO → STANDARD MODE (default)
```

INCREMENTAL is triggered ONLY by the explicit "since-last" / "incremental" keyword — never auto-inferred from change size.

The user can override by explicit intent: `"audit in deep mode"`, `"quick smoke audit"`, `"incremental since last"`.

---

## Mode definitions

### QUICK MODE (≈ 5 min, 200-500 LOC of tool output)

**When**: "is this broken right now", "smoke test", "before pushing"
**Lenses run** (L1, L2, L3, L5 — see `audit-lenses.md`): `AUD-PIPE` (orchestrator-run pipeline check) + `AUD-SEC-INJ` (L1) + `AUD-SEC-AUTH`/`AUD-SEC-AUTHZ` (L2) + silent-failure/error-handling slice of `AUD-QUAL-BE`/`AUD-RESIL` (L3) + Tier-1 correctness/logic + stack-gated framework pitfalls (L5)
**Not covered in QUICK** (their lenses don't run): `AUD-SEC-SEC` (secrets/rate-limiting — L8) and `AUD-PLN-GAP-*` (L9) — say so in the verdict if the user expected them
**Time budget**: single pass, no cross-file tracing
**Output shape**: 1-page report, top 5 findings, GO / NO-GO verdict
**Skips**: DRY, tech-debt inventory, container audit, a11y (unless Tier 1 file touched), supply chain, observability
**Codex dispatch**: skip

### STANDARD MODE (≈ 20-30 min, default)

**When**: default when no mode is signaled
**Categories run**: ALL except: container (unless Dockerfile exists), a11y (unless UI in scope), supply chain (spot-check only)
**Time budget**: full Phase 1-5 of SKILL.md, up to ~50 findings
**Output shape**: full report per `audit-output-spec.md`
**Cross-file analysis**: yes
**Codex dispatch**: no (per `audit-lenses.md` § Mode → lens routing — Codex is DEEP-only)

### DEEP MODE (≈ 60-90 min, unbounded)

**When**: pre-release, security-driven, new-owner-taking-over, after a prod incident
**Categories run**: ALL 24. No shortcuts.
**Cross-file analysis**: exhaustive
**Codex dispatch**: yes — one additional cross-model finder, never the verifier (skip gracefully if unavailable)
**Extra phases**:
- Organic exploration extends to ~10 min (per SKILL.md Phase 0.5)
- Data-flow tracing for every Tier 1 code path
- Supply chain: `npm audit`, `yarn npm audit`, license scan
- A11y: read every user-facing page
**Output**: full report + trend comparison + fix-dependency graph

### FOCUSED MODE (`$ARGUMENTS = file list`)

**When**: user points at specific files/glob
**Scope**: the specified files + their direct importers (blast radius)
**Categories run**: all applicable to the scope (infer from file types)
**Skipping rules**: skip pipeline health (user didn't ask for build check)
**Output**: compact per-file findings

### PLAN-AWARE MODE (`$ARGUMENTS = plan file`)

**When**: user points at a `docs/plans/*.md` file (before executing OR after shipping)
**Additional scope**: the plan's File Map + Acceptance Criteria + Non-Goals
**Categories run**: STANDARD MODE + cross-check against plan:
- Non-Goals violated?
- Acceptance Criteria's implied risks covered?
- Plan's File Map = actual touched files?
- Plan-vs-reality gaps (AUD-PLN-GAP-*) auto-HIGH
**Output additions**: plan-conformance section, list of plan assumptions that the audit calls into question

### INCREMENTAL MODE

**When**: user explicitly says "since-last" / "incremental" AND a prior audit exists (never auto-triggered by change size)
**Scope**: `git diff <last-audit-commit>..HEAD` as the changeset
**Categories run**: categories relevant to the touched areas (security if auth files, a11y if UI files, schema if migrations)
**Output additions**: new findings vs resolved vs still-open (trend comparison)

### HARNESS MODE

**When**: `$ARGUMENTS` contains "--harness" / "harness" / "my claude setup" / "skill usage" / "claude config"
**Scope**: `~/.claude/` configuration, NOT the codebase. Self-contained — skip all other phases and follow `harness-mode.md` (read files → score 5 dimensions → scorecard). No findings, no fan-out engine, no `docs/audits/` save.

---

## Stack detection → which framework-pitfalls section to load

Run all detectors, load union:

| Detector | Load |
|----------|------|
| `package.json` has `next` | `framework-pitfalls.md` § Next.js/React |
| `package.json` has `react` (no Next) | § Next.js/React (React parts) |
| `package.json` has `prisma` or `prisma/schema.prisma` | § Prisma / Database |
| `package.json` has `next-auth` | § Auth.js / NextAuth v5 |
| `package.json` has `stripe` | § Payments (Stripe) |
| `public/sw.js` / `service-worker.ts` exists | § Service Workers |
| `go.mod` exists | § Go |
| `package.json` has `typescript` (no Next) | § TypeScript / Node |
| Any user-facing HTML | § SEO |
| `astro.config.*` exists | (Astro — use Next/React section + framework quirks from docs) |

---

## Time budget enforcement

If audit exceeds its mode's time budget by 2x:
- Emit WARNING: "Audit exceeded <mode> time budget — narrowing scope"
- Drop remaining low-priority categories
- Emit `Completion Status: DONE_WITH_CONCERNS` citing narrowed scope

Never silently drop findings without telling the user.

---

## Mode-appropriate tone

| Mode | Tone |
|------|------|
| QUICK | Binary (GO / NO-GO), terse, top 5 only |
| STANDARD | Thorough + proportionate, full output |
| DEEP | Principal-engineer voice, all findings + rationale |
| FOCUSED | Per-file deep dive, ignore ambient issues |
| PLAN-AWARE | Contract-centric, plan conformance first |
| INCREMENTAL | Delta-focused, celebrate resolved findings |

---

## Mode routing examples

| User says | Mode | Scope |
|-----------|------|-------|
| `/rem-audit` | STANDARD | Full repo |
| `/rem-audit quick` | QUICK | Full repo, fast slice |
| `/rem-audit deep` | DEEP | Full repo, max depth |
| `/rem-audit src/auth` | FOCUSED | Files + importers |
| `/rem-audit docs/plans/2026-04-17-payments.md` | PLAN-AWARE | Plan File Map + conformance checks |
| `/rem-audit since-last` | INCREMENTAL | Diff from last audit |
| `/rem-audit --harness` | HARNESS | `~/.claude/` config, not the codebase |
| `/rem-audit security` | FOCUSED + security categories only | Full repo, security slice |

Shorthand parsing: match `$ARGUMENTS` against known mode keywords, path extensions, and glob patterns before defaulting to STANDARD.
