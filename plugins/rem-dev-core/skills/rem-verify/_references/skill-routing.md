# Skill Routing Guide

> Canonical "which skill when" map for the rem-* ecosystem.
> Any skill can reference this file to route work to the optimal neighbor.
> When adding a new skill: update Confusion Pairs · Surface Matrices · any relevant Workflow Chain · ensure reciprocity with neighboring skills' Handoff blocks.

---

## First Time? Start Here

If you don't know where to start, match your intent to one of these:

| Intent | Run |
|---|---|
| I have an idea — should I build it? | `/rem-challenge` then `/rem-prd` |
| I have a feature spec — ship it | `/rem-review-product` → `/rem-plan` → `/rem-review-plan` → `/rem-execute` |
| Something's broken | `/rem-root-cause` |
| I want to audit my codebase | `/rem-audit` |
| I want to know if my site works | `/rem-qa` (live) or `/rem-seo` (markup + SEO + GEO + agent-protocol scan) or `/rem-review-ux` (single page heuristics) |
| I want to make my site AI/agent-ready | `/rem-seo` first (full audit + isitagentready.com scan), then `/rem-agent-ready` (implement protocol surfaces) |
| I need research on something | `/rem-research` |
| I need marketing for my product | `/rem-context` first, then the specific marketing skill |
| I want to capture lessons learned | `/rem-learn` |
| Starting a new project | `/rem-new-project` or `/rem-startup-idea` if no idea yet |
| Docs are stale | `/rem-sync` |

---

## Confusion Pairs — Common Ambiguities

Similar-sounding skills that often get confused. Pick by intent.

| Pair | Pick this | When |
|---|---|---|
| **rem-audit vs rem-review-code** | `/rem-audit` | Repo-wide health check across 24 categories |
| | `/rem-review-code` | File-scoped or diff-scoped deep review |
| **rem-review-plan vs rem-review-code** | `/rem-review-plan` | Validate plan BEFORE writing code |
| | `/rem-review-code` | Review code AFTER it's been written |
| **rem-review-product vs rem-review-plan** | `/rem-review-product` | "Are we building the right thing?" (scope) |
| | `/rem-review-plan` | "Is the plan technically sound?" (execution) |
| **rem-review-product vs rem-challenge** | `/rem-challenge` | Should this EXIST at all? |
| | `/rem-review-product` | It will exist — at what SCOPE? |
| **rem-qa vs rem-review-ux** | `/rem-qa` | Many pages · cross-page functional sweep with real clicks |
| | `/rem-review-ux` | Single page · deep heuristic evaluation (Nielsen + WCAG + dark patterns) |
| **rem-qa vs rem-verify** | `/rem-qa` | Live browser · user perspective · visual bugs |
| | `/rem-verify` | Build / typecheck / test · engineer perspective |
| **rem-copy vs rem-social** | `/rem-copy` | Long-form content (blog / review / landing / FAQ / email / docs) |
| | `/rem-social` | Short-form platform-specific (LinkedIn / X / IG / TikTok) |
| **rem-copy vs rem-email-sequence** | `/rem-copy` | One-off email or newsletter |
| | `/rem-email-sequence` | Automated multi-email drips (welcome / nurture / dunning / win-back) |
| **rem-copy vs rem-content-strategy** | `/rem-content-strategy` | WHAT to write (planning, calendar, clusters) |
| | `/rem-copy` | The actual WORDS |
| **rem-book vs rem-copy** | `/rem-book` | Book-length work — novels, memoirs, non-fiction books (structure, Bible, chapter-by-chapter) |
| | `/rem-copy` | Short-to-mid-form prose (blog, landing, review, email). Called BY rem-book for chapter prose drafting |
| **rem-book vs rem-prd** | `/rem-book` | Fiction or non-fiction BOOK (story bible or thesis + chapter plan) |
| | `/rem-prd` | Software product requirements (engineering spec with acceptance criteria) |
| **rem-book vs rem-content-strategy** | `/rem-book` | ONE book: deep structure + chapters |
| | `/rem-content-strategy` | MANY pieces: editorial calendar, topic clusters, series plan |
| **rem-seo vs rem-agent-ready** | `/rem-seo` | SEO, GEO, structured data, CWV — Google/Bing/AI-citation signals + agent-protocol presence audit; includes isitagentready.com scan |
| | `/rem-agent-ready` | Agent-protocol surface implementation — MCP/A2A discovery, Content-Signal, Link headers, markdown negotiation; run after rem-seo surfaces the gaps |
| **rem-seo vs rem-review-ux** | `/rem-seo` | Markup · discoverability · structured data · CWV for SEO |
| | `/rem-review-ux` | User-experience heuristics · a11y for users |
| **rem-startup-idea vs rem-ideate** | `/rem-startup-idea` | Pick a COMPANY to build (zero state) |
| | `/rem-ideate` | Pick NEXT FEATURE inside an existing product |
| **rem-research vs rem-solve** | `/rem-research` | Gather evidence (systematic multi-source) |
| | `/rem-solve` | Pick an approach after research |
| **rem-research vs rem-competitor** | `/rem-competitor` | Competition-specific with JTBD framework |
| | `/rem-research` | Broader topic research |
| **rem-pricing vs rem-cro** | `/rem-pricing` | SET the pricing strategy |
| | `/rem-cro` | TEST the pricing page conversions |
| **rem-pricing vs rem-churn** | `/rem-pricing` | Right pricing prevents churn |
| | `/rem-churn` | Retention mechanics AFTER pricing is set |
| **rem-handoff vs rem-learn** | `/rem-handoff` | Save current session state for resumption |
| | `/rem-learn` | Save permanent lessons so mistakes aren't repeated |
| **rem-onboard vs rem-sync** | `/rem-onboard` | CREATE CODEBASE.md from scratch (or >50% rewrite) |
| | `/rem-sync` | UPDATE existing docs to match current codebase |
| **rem-audit vs rem-sync** | `/rem-audit` | FIND doc-drift as findings |
| | `/rem-sync` | FIX doc-drift |
| **rem-solve vs rem-council** | `/rem-solve` | Problem space unclear — find and compare approaches |
| | `/rem-council` | Options already named — arbitrate between them with 3 subagents |
| **rem-loop vs built-in /loop** | `/rem-loop` | PATTERN — autonomous agentic loop blueprints (PR loop, De-Sloppify) |
| | `/loop` | SCHEDULER — run a command on a recurring interval |
| **rem-audit vs rem-audit --harness** | `/rem-audit` | Codebase health — 24 categories, findings, fix plan |
| | `/rem-audit --harness` | Claude setup health — skill coverage, cost, memory, Codex integration |
| **rem-skill analyze vs rem-skill stocktake** | `/rem-skill analyze [name]` | One skill — aggregate feedback, propose targeted edits |
| | `/rem-skill stocktake` | Whole library — inventory, usage, flag stale/oversize/overlapping |
| **rem-incident vs rem-root-cause** | `/rem-incident` | LIVE outage — severity, stabilize (rollback/flag/scale), comms, post-mortem |
| | `/rem-root-cause` | Deep single-bug trace (no live-fire). rem-incident delegates the trace to it |
| **rem-incident vs rem-canary** | `/rem-incident` | Something is ALREADY broken in prod — active response |
| | `/rem-canary` | Pre-release rollout safety — catch it BEFORE it's an incident |
| **rem-schema vs rem-audit** | `/rem-schema` | DB-deep — one schema/migration, design + lock/lock-safety + expand-contract |
| | `/rem-audit` | Repo-wide health — all tables/N+1s/indexes as findings |
| **rem-schema vs rem-review-code** | `/rem-schema` | Schema/migration file — migration-safety primitives, ORM discipline |
| | `/rem-review-code` | General code file/diff review |
| **rem-changelog vs rem-branch** | `/rem-changelog` | Turn git history into user-facing release notes |
| | `/rem-branch` | Merge/PR mechanics to finish a branch |
| **rem-changelog vs rem-sync** | `/rem-changelog` | "What changed for users" — release announcement |
| | `/rem-sync` | Sync internal docs to match current code |
| **rem-marketplace vs rem-skill** | `/rem-marketplace` | Package a SET of skills as an installable plugin for distribution |
| | `/rem-skill` | Build/evaluate/doctor ONE skill |
| **rem-marketplace vs rem-mcp** | `/rem-marketplace` | Publish skills as a Claude Code plugin marketplace |
| | `/rem-mcp` | Build an MCP server |

---

## Surface Priority Matrices

When multiple skills touch the same surface, this is the first-choice ordering. Escalate to the next skill only if the first surfaces unresolvable issues.

### Performance Surface

| Query: "is my site slow?" / "optimize performance" |
|---|
| **1st → rem-qa** — live browser measurement (LCP / CLS / INP with real screenshots) |
| **2nd → rem-seo** — CWV audit in SEO context + CrUX field data + markup-side fixes |
| **3rd → rem-review-code** — code-level perf (bundle size / N+1 / async patterns) if browser measurement points at code |
| **4th → rem-audit** — if perf is one symptom among broader code health concerns |
| **5th → rem-refactor** — if the fix requires behavior-preserving restructuring |

### Review Surface

| Query: "review this" / "is this ready?" |
|---|
| **If it's a plan (pre-code)** → rem-review-plan · then rem-review-product if scope is in question |
| **If it's code (post-write)** → rem-review-code |
| **If it's UI / UX** → rem-review-ux (single page) or rem-qa (cross-page) |
| **If it's a feature decision (existence)** → rem-challenge |
| **If it's a feature decision (scope)** → rem-review-product |
| **If it's the whole repo** → rem-audit |

### Content Surface

| Query: "write X" / "content for Y" |
|---|
| **Book-length work** (novel / memoir / non-fiction book / manuscript) → rem-book (structure + Bible + briefs), then rem-copy for chapter prose |
| **Long-form prose** (blog / review / landing / FAQ / docs / email) → rem-copy |
| **Short-form platform-native** (LinkedIn / X / IG / TikTok) → rem-social |
| **Automated email drips** (welcome / nurture / dunning / win-back) → rem-email-sequence |
| **Sales collateral** (pitch deck / one-pager / battlecard) → rem-sales |
| **Cold outreach / partnerships** → rem-outreach |
| **Content PLAN first** (before knowing what to write) → rem-content-strategy |
| **Legal copy** → rem-legal |
| **Presentation slides** → rem-deck |

### Agent Readiness Surface

| Query: "is my site agent ready?" / "MCP discovery" / "agent protocol" / "make site AI-ready" / "isitagentready" |
|---|
| **1st → rem-seo** — full SEO + GEO + isitagentready.com scan; audits presence of all agent-protocol signals; produces Agent-Protocol Scorecard |
| **2nd → rem-agent-ready** — implement the protocol surfaces rem-seo flagged (MCP card, A2A card, Content-Signal, Link headers, markdown negotiation) |
| **Then → rem-copy** — if rem-seo also surfaced GEO content gaps; runs in parallel with rem-agent-ready |

### Research / Decision Surface

| Query: "research X" / "investigate Y" / "should we X?" |
|---|
| **Gather multi-source evidence** → rem-research |
| **Pick approach after evidence is gathered** → rem-solve |
| **Competitive deep-dive** → rem-competitor (uses research patterns) |
| **Find the idea itself** (zero state) → rem-startup-idea |
| **Find next feature in existing product** → rem-ideate |
| **Challenge whether to do it at all** → rem-challenge |
| **Evaluate scope of a decided feature** → rem-review-product |

### Database / Schema Surface

| Query: "schema" / "migration" / "add a column" / "add an index" / "zero-downtime" / "db:push" |
|---|
| **1st → rem-schema** — design tables, review a schema/migration, plan an expand-contract migration with lock estimates + forward/reverse + checksum validation |
| **2nd → rem-audit** — repo-wide DB health (every table, all N+1s, all missing indexes) if it's a whole-surface pass, not one artifact |
| **Then → rem-execute** — to run a populated-table migration as a checkpointed plan |
| **If a migration caused a live outage → rem-incident** (stabilize first), then `/rem-learn` → your learnings doc |

---

## Situation-Based Routing

### "I need to understand or decide something"

| Situation | Use | NOT |
|---|---|---|
| Complex problem, multiple viable approaches | `/rem-solve` | Don't jump to `/rem-plan` — you'll plan the wrong approach |
| Quick question about existing code | Answer inline | Don't invoke any skill for a 30-second lookup |
| Should we build this at all? | `/rem-challenge` | Don't skip to `/rem-plan` without challenging |
| Why is this breaking? | `/rem-root-cause` | Not `/rem-review-code` — that's quality, not debugging |
| Production is DOWN right now | `/rem-incident` | Not `/rem-root-cause` first — stabilize, then it delegates the trace |
| What features next? | `/rem-ideate` | Not `/rem-solve` — ideate is divergent, solve is convergent |

### "I need to plan work"

| Situation | Use | NOT |
|---|---|---|
| 1-2 file change, clear what to do | Just do it | Don't waste time on `/rem-plan` for trivial changes |
| 3+ files, needs TDD, clear requirements | `/rem-plan` | Skip `/rem-solve` if approach is obvious |
| 3+ files but requirements unclear | `/rem-solve` → `/rem-plan` | Don't plan against vague requirements |
| Refactoring 1-4 files, behavior-preserving | `/rem-refactor` | Lighter than a full plan |
| Refactoring 5+ files OR public API changes | `/rem-plan` → `/rem-execute` | rem-refactor's step flow doesn't capture Risk/Reversibility |
| New project from scratch | `/rem-new-project` | Don't use `/rem-plan` — new-project handles stack selection |
| Schema design / migration / add column-index-FK | `/rem-schema` | Not `/rem-plan` — rem-schema owns the migration-safety primitives |

### "I need to implement"

| Situation | Use | NOT |
|---|---|---|
| Following a structured plan | `/rem-execute` | Don't implement inline if you have a plan file |
| Mechanical bulk changes across many files | Codex: `cxf 'task'` | Don't burn Opus tokens on renames / formatting |
| Small inline change (<30 min) | Just do it | Don't invoke `/rem-execute` for one-off edits |

### "I need to verify or review"

| Situation | Use | NOT |
|---|---|---|
| Build / tests / lint passing? | `/rem-verify` or `ai-check && ai-test` | Don't use `/rem-audit` for a quick health check |
| Full repo health, security, tech debt | `/rem-audit` | Not `/rem-review-code` — audit is repo-wide, review is file-scoped |
| Review specific files for bugs | `/rem-review-code` | Not `/rem-audit` for 2-3 files |
| Review a plan before implementing | `/rem-review-plan` | Don't skip this for complex plans |
| Product / scope decisions | `/rem-review-product` | Not `/rem-challenge` — product review evaluates scope, challenge questions existence |
| UI / UX quality (single page) | `/rem-review-ux` | Not `/rem-qa` — UX uses heuristics, QA uses a real browser across pages |
| Visual bugs, cross-page browser testing | `/rem-qa` | Not `/rem-review-ux` for broken layouts — QA screenshots and tests interactively |
| SEO / structured data audit | `/rem-seo` | Separate from `/rem-audit`; routes to `/rem-agent-ready` for agent-protocol implementation |

### "I need to finish or maintain"

| Situation | Use | NOT |
|---|---|---|
| Branch is done, need to merge/PR | `/rem-branch` | Don't manually push |
| Release cut — need changelog/release notes | `/rem-changelog` | Not `/rem-sync` — changelog is user-facing "what's new", not doc-sync |
| Production incident / outage | `/rem-incident` | Not `/rem-root-cause` alone — incident owns severity, comms, post-mortem |
| Docs are stale | `/rem-sync` | Don't manually update each doc |
| Capture session learnings | `/rem-learn` | Don't skip after debugging sessions |
| Map/understand a codebase | `/rem-onboard` | Creates CODEBASE.md from scratch |
| Writing marketing/blog copy | `/rem-copy` | Separate from code skills |
| Generate tests for existing code | `/rem-test` | Not `/rem-verify` — test generates tests, verify runs them |

### "I need to market, sell, or grow"

| Situation | Use | NOT |
|---|---|---|
| First time marketing for this project | `/rem-context` FIRST | All marketing skills depend on this |
| Competitive landscape | `/rem-competitor` | Not `/rem-ideate` — competitor is external, ideate is internal |
| Planning a launch | `/rem-launch` | Don't jump to `/rem-ads` without a launch plan |
| Setting or changing pricing | `/rem-pricing` | Don't skip `/rem-competitor` — pricing needs competitive context |
| Paid ads | `/rem-ads` | Don't run without `/rem-analytics` tracking |
| Email sequences (automated) | `/rem-email-sequence` | Not `/rem-outreach` — sequences automated, outreach 1-to-1 |
| Cold outreach / partnerships / press | `/rem-outreach` | Not `/rem-email-sequence` — outreach personal |
| Social media content | `/rem-social` | Not `/rem-copy` — social platform-specific short-form |
| Improving conversions | `/rem-cro` | Not `/rem-review-ux` — CRO measures conversions, UX usability |
| Content plan (what to write) | `/rem-content-strategy` | Don't jump to `/rem-copy` without strategy |
| Reducing churn | `/rem-churn` | Not `/rem-email-sequence` — churn covers cancel flows, health scores |
| Analytics setup | `/rem-analytics` | Don't skip before running campaigns |
| Sales collateral | `/rem-sales` | Not `/rem-deck` — sales makes collateral, deck makes presentations |

### "I need business / productivity tasks"

| Situation | Use | NOT |
|---|---|---|
| Multi-source research | `/rem-research` | Not `/rem-solve` — research gathers, solve picks |
| Presentation / pitch deck | `/rem-deck` | Not `/rem-sales` — deck makes slides |
| Technical diagram | `/rem-diagram` | Not `/rem-onboard` — diagram is one diagram |
| Privacy / terms / legal | `/rem-legal` | Always get attorney review — this generates drafts |
| Write PRD before planning | `/rem-prd` | Not `/rem-plan` — PRD defines WHAT, plan defines HOW |
| Build an MCP server | `/rem-mcp` | |
| Publish skills as an installable plugin | `/rem-marketplace` | Not `/rem-mcp` — marketplace packages a skill SET, not a server |
| Save session state for later | `/rem-handoff` | Not `/rem-learn` — handoff saves state, learn saves lessons |
| Resume previous session | `/rem-handoff resume` | |
| Create / improve a skill | `/rem-skill` | Meta-skill |

---

## Workflow Chains — With Continue + Branch + Exit Signals

Every chain has: entry signal · happy-path sequence · branch points · exit/abort conditions.

### The Plan Triad (canonical)

```
Entry: "I need to build something non-trivial"

rem-plan (Status: Draft)
 → rem-review-plan
   IF Status=Approved → rem-execute
   IF Status=Needs Fixes → iterate on plan
   IF Status=Needs Rethink → rem-challenge OR rem-solve → rem-learn (capture reasoning gap)
   ✗ IF Status=Abandoned → rem-learn (capture "we almost reinvented X") → exit chain
 → rem-execute (Status: Executing → Ready for merge)
 → rem-verify (per task + final)
 → rem-branch (Status: PR Open → Deployed)
 → rem-learn (post-ship lessons)
```

Shared artifact: `docs/plans/*.md` (schema: `plan-contract.md`).

### Ship a Feature (end-to-end)

```
Entry: "Ship this feature"

rem-prd (define WHAT)
 → rem-review-product (evaluate SCOPE)
   ✗ IF verdict=DON'T BUILD → exit chain (save weeks)
   ✗ IF verdict=DEFER → document trigger, exit
   IF verdict=BUILD WITH CHANGES → revise PRD, re-review
   IF verdict=BUILD → continue
 → rem-plan → rem-review-plan → rem-execute → rem-verify
 → rem-qa (live browser QA of shipped feature)
 → rem-branch
 → rem-changelog (turn the merged commits into user-facing release notes)
 → rem-learn
```

Branch points: after rem-review-product (may route to rem-challenge if existence in doubt) · after rem-qa (may route to rem-review-ux for deeper UX issues) · after rem-branch (rem-changelog feeds release notes to rem-copy for a launch announcement).

### Simple Bug Fix

```
Entry: "Fix this bug"

rem-root-cause
 IF root cause is architectural → rem-plan → rem-review-plan → rem-execute
 IF root cause is localized → fix inline → rem-verify
 → rem-verify
 → rem-learn (if bug was non-obvious — root-cause insight worth capturing)
```

### Production Incident (live-fire)

```
Entry: "production is down" / "outage" / "sev1" / alert spike pasted

rem-incident
 → classify severity (SEV1-4)
 → stabilize via fastest safe path (rollback / flag-disable / scale / config / failover / hotfix)
   ↘ deep cause needed mid-incident → rem-root-cause (delegated trace) → back to rem-incident
 → audience-tiered comms (status page / internal / exec / customer)
 → resolve → blameless post-mortem (incident-report.md)
 → rem-learn (promote the rule that prevents recurrence → CLAUDE.md / your learnings doc)
   ↘ if the trigger was a migration → rem-schema owns the prevention primitive
```

Branch points: if stabilization needs a real fix (not a rollback), the hotfix forks into the Simple Bug Fix chain under incident time-pressure. rem-canary is the upstream preventive — a clean canary stage stops most incidents before this chain ever starts.

### Audit → Refactor (localized) or Plan (structural)

```
Entry: "Audit the repo"

rem-audit
 IF only style drift → rem-refactor (1-4 files)
 IF structural issues → rem-plan → rem-review-plan → rem-execute
 IF recurring findings (3+ audits with same pattern) → rem-learn (promote to CLAUDE.md)
 ✗ IF audit reveals premise is wrong (feature shouldn't exist) → rem-challenge → may abort
```

### Content Pipeline

```
Entry: "Publish content for a URL"

(optional) rem-content-strategy (plan WHAT to write)
 → rem-copy (write the words)
 → rem-seo (validate markup / schema / llms.txt / CWV)
   IF content-side GEO gaps found → back to rem-copy (rewrite)
   IF markup-only issues → fix directly
 → rem-review-ux (optional — if it's a page, not just prose)
 → rem-cro (optional — if conversion matters, set up experiments)
 → rem-analytics (instrument the page)
 → ship
```

Branch points: after rem-seo (may route back to rem-copy for GEO content rewrites; routes to rem-agent-ready for agent-protocol gaps).

### Full Web Presence (SEO + GEO + Agent Readiness)

```
Entry: "audit my site" / "make my site AI-ready" / "best SEO and agent readiness" / "isitagentready"

rem-seo (SEO + GEO + agent-protocol presence scan via isitagentready.com)
  IF agent-protocol level <3 → rem-agent-ready (implement MCP/A2A/Content-Signal/markdown)
  IF GEO content gaps → rem-copy (rewrite content)
  IF CWV/perf issues → rem-review-code (fix code-level perf)
  ∥ rem-agent-ready + rem-copy can run in parallel after rem-seo completes
  ∥ Run rem-agent-ready verify mode after implementing to confirm level increase
```

Branch points: rem-seo is the gate — run it first; all downstream forks from its findings. rem-agent-ready and rem-copy run in parallel (they own separate surfaces and don't conflict).

### Marketing Launch (GTM)

```
Entry: "Launch this product/feature"

rem-context (ONCE per project, prerequisite)
 → rem-competitor (understand landscape)
 → rem-pricing (if paid)
 → rem-launch (GTM sequencing)
 ∥ parallel execution:
   - rem-copy (landing/emails/FAQ)
   - rem-ads (paid)
   - rem-social (organic)
   - rem-email-sequence (welcome/nurture)
   - rem-analytics (instrumentation)
 → rem-cro (optimize conversions post-launch)
 → rem-churn (if subscription — retention kicks in)
```

### Research → Decision → Build

```
Entry: "Research before deciding"

rem-research (gather evidence, produce brief)
 IF brief overall confidence HIGH → rem-solve (pick approach)
 IF brief overall confidence LOW or gaps too big → more research OR primary research (prototype / survey)
 ✗ IF brief reveals question is wrong → pivot, don't continue
 → rem-solve (structured decision)
 → rem-plan → rem-review-plan → rem-execute
```

### New Project From Zero

```
Entry: "I want to start a project"

IF no idea yet → rem-startup-idea (pick ONE with validation experiment)
 ✗ IF kill criteria hit during experiment → back to rem-startup-idea
 → rem-new-project (scaffold)
 → rem-onboard (document CODEBASE.md)
 → rem-prd (first feature)
 → feature chain (see "Ship a Feature")
```

### The Learn Loop (feedback-driven)

```
Signals that trigger rem-learn:

After rem-audit → if finding appears in 3+ audits → promote to CLAUDE.md
After rem-review-plan → if Status=Abandoned → capture reasoning gap
After rem-review-plan → if Status=Needs Rethink + specialist CRITICAL → capture
After rem-execute → if drift counters tripped → capture friction pattern
After rem-branch → post-ship observations
After any debugging session → capture non-obvious root cause

rem-learn escalation rule:
- 1 entry → learnings.md
- 3+ entries on same pattern → CLAUDE.md (project) or ~/.claude/CLAUDE.md (global)
- Entry in CLAUDE.md → REMOVE from learnings.md (single source)
```

---

## Rem-audit ↔ Rem-learn Loop (preserved)

Bidirectional feedback between audit and learn — not a cycle, a feedback loop.

- **rem-audit** produces `docs/audits/*.md` with recurring-finding detection in trend-comparison mode
- **rem-learn** mines `docs/audits/*.md` when a category appears in 3+ audits → promotes to CLAUDE.md convention
- Subsequent audits see the rule and don't re-flag
- rem-audit's `false-positives.md` grows via `/rem-learn` when the audit drops patterns a future audit should recognize

This is the self-improving mechanism — each audit makes the next one smarter.

---

## Scale-Appropriate Routing

| Change Size | Lines | Files | Approach |
|---|---|---|---|
| Trivial | <10 | 1 | Just do it inline (or `cxf` if pattern-match across files) |
| Small | 10-50 | 1-2 | Do it inline or `/rem-plan` if TDD needed |
| Medium | 50-200 | 3-5 | `/rem-plan` → `/rem-execute` |
| Large | 200+ | 5+ | `/rem-solve` → `/rem-plan` → `/rem-execute` |
| Uncertain | Any | Any | `/rem-solve` first to clarify approach |

### Risk / Reversibility Overrides

Scale-by-size is a FLOOR, not a ceiling. Escalate regardless of line count when:
- **Risk: high** (auth · payments · user data · security · migrations · external APIs) → `/rem-plan` minimum
- **Reversibility: destructive** (schema drops · data migrations · one-way config) → `/rem-plan` + `/rem-review-plan` required
- **Delegate: codex** (mechanical · pattern-matching · no business logic) → dispatch via `cxf` — save Opus tokens

See `plan-contract.md` Task Template for the full field set.

---

## Adding a New Skill — Checklist

When you add a new rem-* skill, update in this order:

1. **Add to Confusion Pairs** if it resembles any existing skill
2. **Add to relevant Surface Priority Matrix** (performance / review / content / research)
3. **Add to any Workflow Chain** it participates in (with entry / continue / branch / exit signals)
4. **Update adjacent skills' Handoff blocks** — if your skill feeds X, X must have `← [your skill]` in its upstream list
5. **Verify reciprocity** — every "pairs with X" in your skill must have reciprocal in X

Skip ANY of these steps and the system drifts. The maintainability property is reciprocity — everything else derives from it.

---

## Meta — Why This File Exists

Three problems this file solves:

1. **Routing ambiguity** — descriptions alone can't always disambiguate (especially for overlapping surfaces). Confusion Pairs + Surface Matrices resolve ambiguity with priority ordering.

2. **Chain visibility** — users don't know which skills chain together. Workflow Chains make the sequences explicit with exit conditions (so chains don't continue when they should abort).

3. **Self-consistency over time** — the ecosystem evolves. Reciprocity checks + per-skill Handoff blocks make drift visible.

Per-skill Handoff blocks handle EXECUTION-time routing (when skill X ends, where does it hand off?). This file handles ROUTING-time decisions (when user asks X, which skill?) AND meta-understanding (how does this all fit together?).
