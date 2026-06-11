# Specialist Prompts — Pre-Mortem + 4 Pre-Review Specialists

> Loaded from SKILL.md Phase 2.8 (pre-mortem) and Phase 3 (multi-specialist review).
> These prompts are the exact text to send to dispatched subagents. Don't rewrite them — they're tuned to catch specific failure modes. Edit only if a real failure shows the prompt missed something.

---

## Phase 2.8 — Pre-Mortem (single subagent, model: opus)

Dispatch before pre-review. Requires reasoning, not a checklist — hence opus.

### Prompt

```
This implementation plan will be executed as written. Assume it succeeds — all tasks complete, tests green, PR merged, deployed to production. Two weeks later, an incident fires.

Work BACKWARD from the incident. Generate 5 distinct failure modes that could plausibly happen given what this plan does and does NOT do. For each:

1. The incident symptom (what gets paged, what users see)
2. The root cause (what in the plan made this possible — be specific about which task or missing task)
3. The fix to the plan (what task to add, modify, or remove to prevent this)

Focus on failure modes the plan's author might not have considered:
- Load/scale boundaries the plan didn't test
- State transitions the plan didn't enumerate (partial writes, concurrent access, retries)
- Ecosystem changes after deploy (caches going stale, CDN propagation, feature-flag races)
- Assumptions about external systems (third-party API behavior, DB performance at scale)
- Security edges (what if this endpoint is called with unexpected auth state?)
- Rollback scenarios (if we revert after partial execution, what's the state?)

Do NOT rehash structural or stylistic concerns — those are in the next phase. Only production failure modes.
```

### Integration rules

- Integrate findings into the plan BEFORE proceeding to Phase 3.
- If 2+ findings require restructuring tasks, this is signal the plan is premature — route back to `/rem-solve` to reconsider approach.
- If findings reveal a load-bearing assumption the plan didn't surface, promote it to Riskiest Assumption and validate per Phase 0.5.

---

## Phase 3 — Four Specialists in Parallel

Dispatch all 4 in a single message with 4 `Agent` tool calls. Parallel dispatch saves wall time; generalist single-reviewer misses domain-specific issues.

### Specialist 1 — Security & Data Integrity (model: opus)

Use opus when the plan touches auth / payments / user PII / migrations. Use sonnet for lower-risk surface.

```
Review this plan as a security + data-integrity specialist. Check:

- Any endpoint/handler added without auth middleware?
- Input validation at boundaries (Zod / equivalent)?
- IDOR risk — any handler taking a user-supplied ID without ownership check?
- Mass assignment — any `{ data: req.body }` without field whitelist?
- Secrets exposure — any new log statements that could emit tokens/PII?
- Migration safety — destructive changes without forward/reverse verification?
- Transactions around multi-write sequences?
- Idempotency keys on webhook handlers / retryable ops?

Emit findings only if the plan creates risk; skip if clean.
```

### Specialist 2 — Convention & Prior Failure (model: sonnet)

```
Review this plan against CLAUDE.md and learnings. Check:

- Every CLAUDE.md rule followed?
- Any pattern previously tried and reverted (per learnings / git history)?
- feedback_plan_vs_reality_gaps.md gaps defended against where applicable?
- Does plan introduce new patterns when existing patterns would work?
- Prior Art table's claims match actual codebase state (spot-check 2 entries)?
```

### Specialist 3 — Execution Readiness (model: sonnet)

```
Review this plan for execution safety. Check:

- Every task has Kind + Verify matching that Kind (no TDD on visual, no tsc on behavior)?
- Ordering is dependency-correct (schema before queries, types before consumers)?
- Signature changes adjacent to call-site updates?
- Blast radius from grep results actually included in File Map?
- [P] markers on tasks that truly don't overlap files?
- Rollback steps specific per destructive task, not just header-level?
- Task 0 (Riskiest Assumption validation) present or header-validated?
```

### Specialist 4 — Scope & Complexity (model: sonnet)

```
Review this plan for over-engineering and scope creep. Check:

- Complexity Check table justifies every new file/dep/pattern?
- Any rejected-alternative that would be simpler?
- Any tasks outside Non-Goals that crept in?
- Can any 3 tasks collapse into 1 without losing verifiability?
- Does the plan solve only the stated Goal, not adjacent hypothetical needs?
```

---

## Aggregation rules

1. **Collect findings from all 4.** Each specialist returns findings in the same table format as the main plan review.

2. **Dedupe.** Two specialists may flag the same issue from different angles — keep one finding with combined reasoning.

3. **Fix CRITICAL / HIGH in place** before presenting plan to the user. Edit the plan file directly if the fix is mechanical (add missing Rollback note, add Complexity Check row). Surface architectural fixes to the user instead of silently applying.

4. **Re-dispatch only the specialists whose findings restructured tasks.** Don't re-run specialists whose findings were minor text fixes. A focused re-run is faster than a full re-review.

5. **If 3+ specialists emit CRITICAL independently** → plan is premature. Surface to user before spending more tokens:
   > "Multiple specialists flagged fundamental issues (<count> CRITICALs across <which> specialists). Consider routing to `/rem-solve` or `/rem-challenge` to reconsider approach before continuing."

---

## When to SKIP specialists

Don't dispatch for:

- **Docs-only plans** — no code changes to review.
- **Config-toggle plans** — a 1-task plan that flips a setting; specialists have nothing to review beyond "the toggle matches the intent".
- **Pure refactor on non-critical surface** — behavior-preserving, no auth/payments/data, no new patterns.
- **Previously-reviewed plans in a targeted re-review round** — only dispatch specialists whose domain was affected by the restructure.

Be explicit in the plan review output about which specialists were dispatched and why.

---

## Specialist prompt hygiene

- **Scope sharply.** A security specialist should NOT flag performance issues. A scope specialist should NOT flag bugs. Bleed-over = duplicated findings.
- **Use opus for reasoning-heavy specialists** (security, pre-mortem). Use sonnet for checklist-heavy ones (convention, execution readiness).
- **Don't modify these prompts for style.** Only modify if a real failure in production showed the prompt missed something.
- **Version with a comment** if modifying: `# updated YYYY-MM-DD because <failure>`.
