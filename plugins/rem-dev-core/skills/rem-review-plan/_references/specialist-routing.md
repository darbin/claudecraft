# Specialist Routing (Phase 7.5)

> Loaded from SKILL.md Phase 7.5. Which specialists to dispatch based on plan surface, their prompts, and aggregation rules.
>
> The value of specialists: a generalist reviewer flags 10 weak findings; 4 specialists flag 4 strong findings in their respective domains. Specialization > breadth when reviewing.

---

## When to dispatch specialists

Dispatch when the plan touches security-sensitive surface, data integrity, migrations, shared types, or new API contracts.

### When NOT to dispatch

- **Docs-only plans** — nothing to specialize on.
- **Pure config-toggle plans** — 1-task change; overhead > value.
- **Trivial behavior-change on non-critical surface** — standard review is enough.
- **Re-review rounds (Phase 9)** — only re-dispatch specialists whose domain was affected by the restructure.

Be explicit in the output about which specialists were dispatched AND which were skipped with reasons.

---

## Specialist selection matrix

| Plan touches... | Dispatch |
|-----------------|----------|
| Auth / session / user data / secrets / PII | `security-specialist` |
| Migrations, schema changes, transactions, cascade deletes | `data-integrity-specialist` |
| New endpoints, changed response shapes, API versioning | `api-contract-specialist` |
| Query changes, new indexes, loops of queries, new dependencies | `performance-specialist` |
| Test tasks | `test-design-specialist` |
| Multiple of the above | Dispatch ALL relevant specialists in parallel (single message, N Agent calls) |

Parallel dispatch is mandatory when 2+ apply — serial wastes wall time.

---

## Specialist prompts (verbatim — don't paraphrase)

Each prompt is tuned to catch domain-specific failures. Modify only if a real production failure shows the prompt missed something.

### security-specialist

Model: **opus** (reasoning-heavy; auth bypass arguments require tracing multi-step paths).

```
Review this plan as a security specialist. Check:

- Any endpoint/handler added without auth middleware?
- Input validation at boundaries (Zod / equivalent)?
- IDOR risk — any handler taking a user-supplied ID without ownership check?
- Mass assignment — any `{ data: req.body }` without field whitelist?
- Secrets exposure — any new log statements that could emit tokens/PII?
- Rate limiting missing on auth / mutation / expensive endpoints?
- CSRF / SSRF (user-controlled URLs in server fetches)?
- Timing-unsafe comparisons on tokens/passwords?
- Cookie flags (HttpOnly, Secure, SameSite) on any new cookie?
- Auto-admin patterns (role accepted from request body, email-based admin promotion)?

Emit findings only where the plan creates risk. Load `plan-review-patterns.md` § Security for pattern signatures.

Output format: same as main review — table with ID, Severity, Affected, Issue, Fix.
```

### data-integrity-specialist

Model: **opus** (transactions and cascade behavior require careful reasoning).

```
Review this plan as a data-integrity specialist. Check:

- Multi-write sequences without transactions?
- Read-modify-write without lock (TOCTOU)?
- Cascade behavior — missing `onDelete` or over-broad cascade causing data loss?
- Missing unique constraints where business logic assumes uniqueness?
- Migration safety — destructive changes without forward+reverse verification?
- NULL handling in composite unique indexes (MySQL: NULL != NULL)?
- Idempotency keys on webhook/retry endpoints?
- `update: {}` in upserts (silent no-op)?
- Seed/upsert logic overwriting admin-set fields?
- `deleteMany` + `createMany` on junction tables wiping manual assignments?

Load `plan-review-patterns.md` § Data Integrity + `framework-pitfalls.md` § Prisma / Database.

Output: same format as main review.
```

### api-contract-specialist

Model: **sonnet** (mostly pattern-matching; opus not required).

```
Review this plan as an API-contract specialist. Check:

- Response shape changes breaking existing frontend consumers?
- Request schema changes breaking existing callers?
- Event/message schema changes breaking subscribers?
- Error response shape consistent with existing patterns (e.g., not some 200+error-in-body when others are 4xx)?
- Missing error handling on new fetch/axios calls?
- Type contract drift (handler declared to return X but actually returns X + extras)?
- Implicit coercions at boundary (URL `id` params typed string vs DB `id` as number)?
- Inconsistent date formats across endpoints?
- Missing versioning on breaking-change endpoints?

Output: same format as main review.
```

### performance-specialist

Model: **sonnet**.

```
Review this plan as a performance specialist. Check:

- N+1 queries (loop of fetches instead of batch)?
- Missing pagination on unbounded collections (`findMany` without `take`)?
- Missing DB indexes for new query patterns?
- Over-fetching (missing `.select()`)?
- Blocking operations in hot paths (sync I/O, heavy CPU in request handler)?
- Bundle-size impact from new client-side dependencies?
- Missing debounce/throttle on frequent events?
- Cache invalidation gaps after mutations?
- Missing memoization on hot-path render paths?

Also check performance-budget tasks: if the plan touches hot paths, is there a Task that measures/asserts latency or payload size?

Output: same format as main review.
```

### test-design-specialist

Model: **sonnet**.

```
Review the test-design of this plan. For each `Kind: test` task, check:

- Is the test name a spec (behavior) or an implementation detail?
  - Good: "returns 404 when user not found"
  - Bad: "calls findUnique with id"
- Does the RED state actually fail meaningfully?
  - Good: RED fails with "expected 404, got undefined" — test has real assertions
  - Bad: RED fails with "function is not defined" — test can't distinguish "missing" from "broken"
- Are assertions specific enough?
  - Good: `expect(response.status).toBe(404); expect(response.body.error).toMatch(/not found/)`
  - Bad: `expect(response).toBeDefined()`
- Test coverage of edge cases: empty, null, max, error path, not just the happy path?
- Is there at least one test per Acceptance Criterion?
- Are tests independent (no shared mutable state between tests)?

For non-`test` tasks, check that the verification primitive is honest — not a `test` disguising as `config`.

Output: same format as main review.
```

---

## Aggregation rules

After all specialists return findings:

### 1. Dedupe

Two specialists may flag the same underlying issue from different angles. Merge to one finding; combine reasoning. Example: security-specialist flags "no auth on /api/admin", api-contract-specialist flags "endpoint missing authenticated-user context" — same finding, different framing.

### 2. Severity escalation

If 2+ specialists flag the same issue independently → escalate by 1 severity level (cap at CRITICAL). Reason: cross-domain concern = higher confidence the issue is real.

### 3. Cross-cutting flag

If 3+ specialists emit CRITICAL findings independently (not on the same issue):

> `PLN-CROSS-CUTTING-RISK (CRITICAL)`: plan has load-bearing issues on multiple axes (security + data-integrity + API-contract). This is signal the plan is premature. Recommend: route to `/rem-solve` to reconsider approach.

### 4. Sibling plan conflicts

If two specialists disagree on the fix (e.g., security says "add rate limiting here", performance says "rate limiting here would tank latency"), surface BOTH views:

```markdown
### Cross-specialist disagreement on AUD-RATE-001
- **security-specialist (HIGH)**: add rate limiting; endpoint is auth'd but accepts heavy payloads
- **performance-specialist (MEDIUM)**: rate limiting adds 15ms p99 latency; consider size-cap instead

User judgment: pick fix or request re-specialist-dispatch with more context.
```

### 5. Re-dispatch trigger

After user fixes CRITICAL/HIGH findings, re-dispatch ONLY the specialists whose domain was affected by the restructure. Example: if only `security-specialist` flagged CRITICAL and the fix was in auth middleware, re-run security-specialist alone — not all 4.

---

## Parallel-dispatch pattern

Single message with N Task tool calls:

```python
# Pseudocode — actual invocation is N parallel Task tool calls
Task(subagent_type="general-purpose", prompt="<security-specialist prompt>")
Task(subagent_type="general-purpose", prompt="<data-integrity-specialist prompt>")
Task(subagent_type="general-purpose", prompt="<api-contract-specialist prompt>")
Task(subagent_type="general-purpose", prompt="<performance-specialist prompt>")
```

Each specialist subagent receives: the plan file path + its scoped prompt + the **Context Packet** (MUST-RESPECT conventions + DO-NOT-FLAG list + detected stack + plan scope - mandatory for every subagent per SKILL.md Rule 17) + a pointer to load `plan-review-patterns.md` and `framework-pitfalls.md` for its domain. Subagent returns findings; main reviewer aggregates.

A specialist dispatched WITHOUT the Context Packet re-flags convention-required patterns - the documented #1 fan-out retrofit failure. Inline the packet into every specialist prompt; never assume the subagent will read CLAUDE.md itself.

**Don't serialize.** If you run them one after another, wall time becomes 4x without any quality gain. Parallel is the whole point.
