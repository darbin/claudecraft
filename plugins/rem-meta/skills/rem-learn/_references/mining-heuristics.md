# Mining Heuristics — Finding the Lessons

> Loaded from SKILL.md Step 0 + Step 1 + Step 2. How to actually extract lessons from a session rather than "just write what you remember".
>
> The core insight: memory is unreliable, but git + conversation transcript + file state are evidence. Mine the evidence.

---

## Step 0: Session Archaeology (runs BEFORE mining)

Before reading the conversation, gather forensic evidence of what actually happened in the session.

### The commands

```bash
git diff --stat HEAD          # What changed? (by file + line count)
git diff HEAD                 # What specifically changed? (skim for bailouts)
git log --oneline -10         # Recent commits — did we ship anything?
git reflog --no-walk -20      # Abandoned approaches, resets, checkouts, branch moves
git stash list                # Parked work — context-switching pain
git log -p --since='1 hour ago' --all  # If the session was long, what flickered?
```

Also useful:
```bash
# Files touched in the session but NOT currently changed — something was tried and reverted
comm -23 \
  <(git log --since='1 hour ago' --name-only --pretty=format: | sort -u) \
  <(git diff --name-only HEAD | sort -u)
```

### Upstream artifacts (rem-plan / rem-review-plan / rem-audit output)

If the session involved the plan-triad or an audit, the richest lesson sources are the artifacts those skills produced — not just git diff. Mine these BEFORE conversation:

```bash
# Plans created / revised this session
ls -lt docs/plans/*.md 2>/dev/null | head -5

# Audits produced
ls -lt docs/audits/*.md 2>/dev/null | head -5

# For each recent plan, inspect the Status block for round history
grep -A 10 "^> Status:" docs/plans/*.md | head -50
```

For each recent `docs/plans/*.md`:

| Signal in plan file | Lesson to capture |
|---------------------|-------------------|
| `Status: Abandoned` (PREMISE-WRONG) | "We almost reinvented <capability>" — CLAUDE.md candidate for the capability |
| `Status: Needs Rethink` | The reasoning gap that made specialists emit CRITICAL — highest leverage |
| `Review-rounds: 3` (survived 3 rounds) | What the reviewer caught round-by-round — reveals reviewer blind spots |
| `Round N findings: PLN-FABRICATED` | Plan cited a capability that didn't exist — pattern may be recurring |
| `Round N findings: PLN-ASSUMPTION-FALSE` | Riskiest Assumption validation was misleading — signal for better validation |
| `Round 2+ with same finding codes` | Review fix didn't actually fix — systemic problem, escalate to CLAUDE.md |

For each recent `docs/audits/*.md`:

| Signal in audit file | Lesson to capture |
|----------------------|-------------------|
| Same finding category across audits | Project has a recurring class of issue — CLAUDE.md rule candidate |
| Finding marked "DROPPED" that was wrong-flagged before | Add to `false-positives.md` reference (via rem-audit's `false-positives.md`) |
| Auto-HIGH `AUD-PLN-GAP-*` finding | The 5 plan-vs-reality gaps fired — reinforce the rule that caught it |
| Trend comparison: finding marked "recurring" across 3+ audits | Systemic — promote to CLAUDE.md; the audit already suggested this |

### Cross-reference plan artifact with conversation

Conversation shows intent + reasoning. Plan file shows the final state + round history. Gap between the two = lesson:

| Conversation says | Plan file shows | Lesson |
|-------------------|------------------|--------|
| "this should be straightforward" (early) | Status: Needs Rethink after round 2 | Confidence miscalibration — capture the overconfidence signal |
| "the plan looks clean" | PLN-FABRICATED CRITICAL in round 1 | Plan-author blind spot — author didn't verify claims; next session, require Prior Art verification step before presentation |
| "approved in one round" | Status: Approved, round 1 | Positive pattern — what made the plan right-first-time? Replicate conditions |
| No explicit celebration + plan Approved after 3 rounds | Reviewer did a lot of lifting | Reviewer got better OR plan needed more rigor — ambiguous, capture both interpretations |

### Diff heuristics table

Signals that reveal hidden lessons:

| Signal | Meaning | Lesson type |
|--------|---------|-------------|
| File modified 3+ times | Debugging loop | Error→Fix chain hiding here |
| Hunks added then removed in the same file | Wrong approach tried | "Don't X, do Y instead" |
| File created then heavily edited | Trial and error | Framework/API gotcha |
| Large diff, short conversation | Quick fix Claude already knew | Verify it's documented; if not, add it |
| Small diff, long conversation | Diagnosis was hard | Debug technique or misleading error |
| Files discussed but unchanged | Understanding gap OR conscious decision | May reveal architectural insight |
| Reflog shows reset/checkout | Approach abandoned | Capture why it was abandoned |
| Stash created + not popped | Side-quest during main work | Parked context — may be worth documenting |
| Git commit message says "fix" | Something broke previously | Walk back to the break point |
| Multiple commits with `WIP` / `temp` / `fix` | Debugging in progress | Look for the final "what actually worked" |

### Cross-reference conversation with diff

The conversation has intent + reasoning. The diff has outcome. The gap between them is where lessons live:

| Conversation says | Diff shows | Lesson |
|-------------------|------------|--------|
| "Let's try X" (no follow-up) + diff shows X not present | X didn't work | Capture why X was dropped |
| "I'll add Y to fix the error" + diff shows Y + a second fix Z | Y wasn't enough | Y was a symptom-fix; Z is the root cause |
| Multiple "oh wait, actually..." turns | Author backtracked | Each backtrack = a wrong-assumption lesson |
| Explanation focused on one area + diff touches an adjacent area | Hidden coupling revealed | Architecture insight |

---

## Step 1: Mining Taxonomies

### Error→Fix chains (highest value)

For every error, failed attempt, or backtrack in the session, extract:

```
Initial approach → Failure (error message) → Diagnosis (what was wrong) → Fix (what worked)
```

**Each wrong attempt is a separate lesson** if the session tried 3 fixes before landing:

- Attempt 1 failed with error X → captured as "Don't do A — fails with X"
- Attempt 2 failed with error Y → captured as "Don't do B — looks similar to A but fails with Y"
- Attempt 3 worked → captured as "When you see error X, try C (not A or B)"

Capture the exact error message (grep-able!) and exact fix (copy-pasteable).

### Silent failures (hardest to detect — highest leverage)

Code that ran without errors but produced wrong results. No stack trace. No red flag. Signals:

- Test passed but the feature didn't work when tested manually
- Build succeeded but runtime crashed
- Output looked right but missing data (zero rows, empty object silently returned)
- User said "that's not what I meant" after Claude produced plausible-looking output
- Wrong file edited (correct function name, wrong module)

**Why these matter most**: they survive code review. Documenting them is how future sessions catch them earlier.

### Near-misses (would-have-been-catastrophic)

Problems caught BEFORE they caused damage:

- Almost deployed with hardcoded secret → caught in pre-commit review
- Almost pushed a migration without reverse SQL → caught in rem-review-plan
- Almost ran `rm -rf` with wrong scope → caught by shell confirm

**Encode the detection signal**, not just the mistake. The signal is what prevents future repeats.

### Wasted effort

Time spent on an approach that turned out wrong:

- "Spent 30 min on approach X before realizing Y was the right direction"
- "Tried 4 different library configurations before reading the docs showed config isn't the issue"
- "Refactored 3 files thinking X was the problem; turned out to be a typo in one config value"

Document the false lead + the signal that should have pointed the right way earlier.

### Positive patterns

Approaches that worked unusually well. Worth replicating deliberately:

- "Dispatching 4 specialists in parallel caught issues that serial review missed"
- "Using rem-challenge before rem-plan killed 2 bad ideas in 5 min instead of 2 hours of implementation"
- "Characterization tests before refactor caught 3 regressions the diff review missed"

Capture enough to reproduce the conditions that made it work, not just "X worked".

### Discoveries

Framework/library behavior that surprised the author:

- "Accordion prop `collapsible` in Radix must be string 'single' / 'multiple', not boolean"
- "Prisma `findUnique` on composite key expects `{foo_bar: {foo, bar}}` not `{foo, bar}`"
- "Next.js 16 `params` is a Promise — must `await`"

These are pure gotchas. Usually 1 line with code.

### Architecture insights

Cross-file dependencies discovered during debugging:

- "Changing `schema.prisma` requires regenerating types AND updating the seed script"
- "Service workers cache by path — path changes require cache-name bump"
- "Server component → client component JSON serialization strips `Date` to `string`"

Capture the dependency + the failure mode when it's violated.

### Agent / tool insights

Model-specific quirks or tool limitations:

- "Codex's `exec` runs in sandbox — file edits need `--writable` flag explicitly"
- "Haiku tends to forget multi-step instructions past step 3 — break into phases or use Sonnet"
- "WebFetch summarizes JSON-LD — use `curl` for raw structured data inspection"
- "Sonnet writes enum values in camelCase when schema uses SNAKE_CASE — prompt with the exact casing"

These compound across projects — promote to global scope (`~/.claude/CLAUDE.md`) when confirmed.

---

## Step 1: Classification per lesson

For EVERY candidate lesson, classify on 5 axes before writing:

| Axis | Values |
|------|--------|
| **Category** | Framework Gotcha · API Pitfall · Config Trap · Architecture Pattern · Debug Technique · Build Issue · Testing Insight · Agent/Tool Insight · Data Model · Security · Performance · Silent Failure · Near-Miss |
| **Impact** | Critical (crashes / data loss / security) · High (wrong behavior) · Medium (significant time waste) · Low (minor annoyance) |
| **Frequency** | Common (hit often) · Occasional (specific scenarios) · Rare (edge case) |
| **Scope** | Project-specific · Framework-wide · Universal (cross-project) |
| **Time cost** | Estimate minutes spent diagnosing + fixing |

**Why classify**: drives where the lesson goes (Scope), whether MEMORY.md carries it (Impact + Frequency), and whether it promotes to CLAUDE.md / global (pattern detection over time).

---

## Step 2: Detect Lesson Chains

Look for causal chains where one mistake led to another:

```
Mistake A (wrong assumption) → caused Mistake B (wrong fix) → caused Mistake C (regression)
```

When you find a chain:

1. **Capture the ROOT lesson (Mistake A) with elevated priority** — it's the leverage point
2. **Link downstream lessons via "See also" fields** — they're symptoms
3. **Root lesson's impact = sum of all downstream time costs**
4. **Often the root cause is an incorrect mental model** — capture the corrected model, not just the code fix

### Worked chain example

Session: 40 min debugging why user authentication was failing in production.

| Mistake | Wrong move | Outcome |
|---------|------------|---------|
| A — wrong assumption | "The session table isn't populated; must be a DB issue" | Spent 15 min on DB connection + migration checks |
| B — wrong fix | "Maybe Prisma adapter is misconfigured" | Swapped adapter, broke local dev |
| C — regression | Ran `prisma generate` to fix adapter swap | Changed generated types; TS errors cascade through 14 files |
| Root cause found | Logs showed JWT expiry at 5s instead of 5d | Env var `JWT_EXP` was `5` parsed as seconds, not days |

**Lesson entries written**:

1. **Root lesson (Critical)**: "Time-value env vars MUST include unit suffix. `JWT_EXP=5` was interpreted as 5 seconds (lib default), not 5 days (intent). Rename to `JWT_EXP_DAYS` or `JWT_EXP_SECONDS`." + **impact: 40 min wasted**

2. **Symptom lesson (Low)**: "When auth fails in prod but works in dev, check JWT exp FIRST (log `token.exp`); don't chase DB/adapter issues. See also: [root lesson]"

3. **Regression lesson (Medium)**: "Running `prisma generate` changes types — commit the generated files or expect downstream TS errors. See also: [root lesson]"

The chain capture means: next time a similar issue fires, the pattern is recognized and the 40 min becomes 5 min.

---

## Mining anti-patterns

### Mining without archaeology

Wrong: mine lessons from memory of the conversation alone.

Right: run Step 0 commands first. Memory misremembers which attempts failed and in what order. Git reflog doesn't.

### Mining only the errors

Wrong: only capture "we hit error X, fixed by Y."

Right: capture near-misses, silent failures, wasted effort, positive patterns. The non-error categories have the highest leverage per lesson — they're what a new teammate would actually want to know.

### Capturing "be more careful"

Wrong: "Lesson: be careful with types."

Right: "Lesson: `where: { id: undefined }` crashes Prisma P2009 — branch on id presence first OR use `where: { id }` which is valid TS and valid runtime."

Every vague lesson is a wasted lesson. If you can't rewrite it with a concrete code/error/command, don't save it.

### Treating a 1-minute fix as a Critical lesson

Wrong: inflate the Impact field.

Right: classify honestly. A 1-minute typo fix is Low/Rare. Saving it as Critical noise-pollutes MEMORY.md and the next session ignores all of MEMORY.md as a result.

### Forgetting the date

Wrong: entries without dates.

Right: every entry gets YYYY-MM-DD. External tools update. Without dates, future maintenance can't tell which entries are stale.

### Not connecting lessons in a chain

Wrong: write 3 independent lessons from a debugging session.

Right: find the root cause; link the symptoms with "See also"; mark the root with elevated priority. Chains compound — 1 root insight prevents 3 future repeats.
