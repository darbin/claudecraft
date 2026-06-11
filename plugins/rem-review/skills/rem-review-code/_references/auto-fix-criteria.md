# Auto-Fix Criteria — AUTO-FIX / ASK / INFORM

> Loaded from SKILL.md Phase 6. Every finding gets one of 3 handling modes. The classification drives whether Claude edits the file directly, asks the user, or just reports.
>
> Wrong classification is worse than wrong severity — an unauthorized auto-fix erodes trust faster than a missed bug.

---

## The 3-mode decision

| Mode | Behavior | Criteria |
|------|----------|----------|
| **AUTO-FIX** | Batch-apply without asking per-finding | Safe risk (1-5 lines) + zero caller impact + matches existing pattern |
| **ASK** | Per-finding prompt: explain, offer options, wait for user | Judgment call, architecture decision, possibly-intentional, multi-file |
| **INFORM** | Stay in the report; no edit attempted | INFO-level, future improvement, works-but-could-be-better |

---

## AUTO-FIX criteria (all 4 must hold)

1. **Diff ≤ 5 lines total**
2. **Zero callers affected** (not a signature / type / export change)
3. **Matches an existing pattern in the same file or adjacent files**
4. **`Fix risk: Safe`** per `fix-risk-gallery.md`

Present AUTO-FIX as a batch:

```
I'll auto-fix these 4 findings unless you object:

- CR-LOGIC-003: Add null guard at users.ts:42 (missing `?.`)
- CR-LOGIC-007: Add `await` at email.ts:89 (floating promise)
- CR-LEAK-001: Clear interval on unmount at dashboard.tsx:34
- CR-TYPE-001: Remove unused import in billing.ts:3

Proceed? (y/n/select)
```

The user can accept all, reject all, or select a subset. Batching matters — asking per-finding for 4 trivial fixes burns trust.

### AUTO-FIX examples (from real fixes)

| Finding | Reason it's AUTO-FIX |
|---------|----------------------|
| Unused import `import { foo }` — no references | 1-line delete, zero behavior change |
| Missing `?.` on `user.profile.name` where `profile` may be null | 1-char addition; handles the null path the code was always going to hit |
| Missing `await` on fire-and-forget promise | Function was already async OR caller already handled async |
| Typo in log message or comment | Display-only; no runtime behavior |
| Missing `.select()` when selection object already defined adjacent | Copy-paste the adjacent pattern |
| Remove `.only` / `.skip` left on a test | Linter would catch in CI; just remove |

### AUTO-FIX anti-patterns (NEVER auto-fix these)

| Pattern | Why NOT auto-fix |
|---------|------------------|
| `as any` → proper type | Callers may be passing wrong shape; fix reveals downstream bugs — ASK |
| Error message rewording | User may have specific wording reason (i18n, brand voice) — ASK |
| Rename local variable for "clarity" | Reader preference, not a bug — INFORM |
| Add try/catch around anything | Swallowing errors silently is often wrong; blanket-wrapping breaks bubbling — ASK |
| Change `==` to `===` | 99% right; 1% the `==` is intentional for null-coerce — ASK |
| Remove "unused" export | May be used via dynamic import or barrel re-export; verify first — ASK |

When in doubt: ASK, not AUTO-FIX. The cost of an asking turn < the cost of a wrong auto-fix.

---

## ASK criteria

Dispatch an ASK when:

- **Architecture decision**: "Should this be a middleware or a HOC?"
- **Possibly-intentional behavior**: the code looks odd but might be deliberate — ask the author
- **Perf vs readability trade-off**: user's call
- **Multi-file fix**: signature change + call-site updates (show the full scope, let user approve)
- **Convention dispute**: the fix matches one convention but not another

### ASK template

Present per-finding with options:

```
CR-ARCH-002 (MEDIUM): Handler inline-implements rate limiting.

Options:
  1. Keep inline (matches 2 other handlers; consistent)
  2. Extract `withRateLimit()` middleware (matches the auth middleware pattern)
  3. Leave for /rem-refactor sweep later

Which?
```

Present the options — don't pre-choose. Options must be concrete (not "fix it how you want").

### ASK anti-patterns

| Wrong | Right |
|-------|-------|
| "Want me to fix this?" (no options) | Present 2-3 concrete options + recommendation |
| "How do you want this fixed?" (user has to think) | Show the diff you'd apply |
| ASK on something that's actually Safe | AUTO-FIX it; don't over-ask |

---

## INFORM criteria

Report only; no edit action:

- **INFO-level findings** — "this module could benefit from docs"
- **Future improvements** — "consider memoization if perf becomes an issue"
- **Works-but-could-be-better** — style suggestions, readability
- **Systemic issues** — belong in `/rem-audit`, not this review

### INFORM template

In the Medium / Low / Info findings table:

```markdown
| CR-NIT-001 | INFO | Consistency | `userId` here, `user_id` elsewhere | Unify in future refactor |
| CR-NIT-002 | LOW | Readability | Function could be split at logical boundaries | Flag to /rem-refactor if touched again |
```

INFORM findings DON'T get follow-up edits. They're context for the user's mental model.

---

## The 3-mode ratio heuristic

For a healthy review, the typical ratio is:

| Mode | % of findings |
|------|---------------|
| AUTO-FIX | 30-50% |
| ASK | 20-40% |
| INFORM | 20-40% |

**Signals of miscalibration**:

| Signal | Meaning |
|--------|---------|
| 80%+ AUTO-FIX | Reviewer is being sloppy with auto-fix criteria — over-applying |
| 80%+ ASK | Reviewer is under-confident — should AUTO-FIX more |
| 80%+ INFORM | Reviewer is producing a report, not a review — low action density |
| 0% AUTO-FIX | Suspicious — almost every review has at least 1 typo / unused-import |

If your ratios are wildly off, re-check classifications.

---

## Cross-mode escalation

Within a single review, a finding's mode can escalate:

```
Reviewer starts: "This is AUTO-FIX — unused import"
  ↓ (verify: grep reveals dynamic import usage)
Escalates to: ASK — "Actually, this may be used via template-literal import; confirm before deleting?"
  ↓ (user confirms unused)
Returns to: AUTO-FIX
```

**Lesson**: AUTO-FIX is provisional. If verification reveals caller usage, drop to ASK. Never AUTO-FIX on un-verified assumptions.

---

## Interaction with Fix Risk

Fix Risk (from `fix-risk-gallery.md`) and Mode (this file) work together:

| Fix Risk | Mode |
|----------|------|
| Safe | AUTO-FIX (if criteria 1-3 hold) OR ASK (if any criterion fails) |
| Low Risk | ASK (always) |
| Medium Risk | ASK (always) with explicit breakage note |
| High Risk | NEVER in-review — route to `/rem-plan`. Don't attempt. |

Fix Risk is about the fix's blast radius. Mode is about how Claude delivers it. A Safe fix can still be ASK if it's possibly-intentional.

---

## Anti-patterns

### Auto-fixing without verifying

Wrong: see unused import → delete without grep.

Right: even for "obvious" auto-fix, run the verification (dynamic imports, test files, barrels — see `review-cues.md`). Takes 2 seconds; prevents the most common wrong-auto-fix failure.

### Batch-prompting that buries a risky fix

Wrong: batch of 6 AUTO-FIX items where #4 is actually Low Risk.

Right: if any item in the batch isn't Safe, split — present Safe items as AUTO-FIX batch, list the Low Risk item separately as ASK. User shouldn't have to dissect a batch.

### INFORM for a real bug

Wrong: "This is an INFO-level observation: there's a SQL injection at line 45."

Right: SQL injection is CRITICAL regardless of how polished the rest of the code is. INFORM is for observations that are NOT bugs.

### Asking a question the user can't answer

Wrong: "Should we use Redis or Memcached for the cache?" — in a code review.

Right: that's an architectural question → route to `/rem-solve`. Code review only asks tactical questions (pattern A vs B within an existing architecture).

### Forgetting to offer ASK options

Wrong: emit a MEDIUM finding without options; user has to invent the fix themselves.

Right: every ASK has at least 2 concrete options with the diff of each. Reviewer's job is to make decisions cheap for the user.
