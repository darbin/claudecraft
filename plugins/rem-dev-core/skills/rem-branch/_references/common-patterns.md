# Common Skill Patterns — Shared Reference

Canonical versions of the cross-cutting patterns that multiple skills need. When you see one of these sub-sections duplicated in a skill's own ``, replace it with a link here.

**Purpose**: DRY up the skill library. When we upgrade a pattern, we upgrade it once — not 44 times.

---

## 1. Convention Check — "load CLAUDE.md + learnings before judging"

Any skill that produces verdicts (review, audit, QA, pricing decisions) MUST check project conventions first, or it will flag intentional patterns as problems.

### Protocol

```bash
# Always-present
cat CLAUDE.md 2>/dev/null                              # project root
cat ~/.claude/CLAUDE.md 2>/dev/null                    # user global

# Project-specific
find . -maxdepth 3 -name "learnings*.md" -type f | head -3 | xargs cat 2>/dev/null
ls ~/.claude/projects/"$(pwd | tr / -)"/memory/ 2>/dev/null

# Domain-scoped (for review/audit/qa)
cat docs/conventions.md 2>/dev/null || true
```

### Where to apply

- BEFORE the first verdict in any review-class skill
- BEFORE suggesting conventions in any plan-class skill (already-established patterns must be preferred)
- BEFORE proposing changes to code style, file layout, naming

### Anti-pattern

Flagging `as any` in a file when `CLAUDE.md` says "we use `as any` in generated code under `/gen/` — don't flag". The convention check catches this before it reaches output.

---

## 2. Load Learnings — "check for prior lessons on this exact topic"

A variant of Convention Check, but scoped to a specific topic (e.g., "before touching Prisma, read Prisma learnings").

### Protocol

```bash
# Grep project learnings + global learnings for the topic keywords
grep -l -i "prisma\|next.js\|stripe" ~/.claude/projects/"$(pwd | tr / -)"/memory/*.md 2>/dev/null
grep -l -i "prisma\|next.js\|stripe" ~/.claude/CLAUDE.md 2>/dev/null
```

### Where to apply

- At the start of any skill touching a framework / library / tool that might have cross-project lessons saved
- Before recommending an approach that has been tried before
- Especially valuable for rem-plan, rem-refactor, rem-root-cause

### Escalation rule

If 3+ projects have saved lessons about the same topic, it should be in global `~/.claude/CLAUDE.md`, not scattered across project memories. `/rem-learn` handles the promotion (see `rem-learn/SKILL.md` Step 3 escalation triggers).

---

## 3. Output Severity Rubric

Consistent severity across all review/audit skills. Don't invent local definitions — that's how "everything is Critical" happens.

| Level | Meaning | Action |
|---|---|---|
| **CRITICAL** | Would cause data loss, security breach, or production outage. Must fix before merge. | BLOCKING — do not proceed |
| **HIGH** | Would cause user-visible bug, significant performance regression, or violate core invariant. Should fix before merge. | STRONG recommendation |
| **MEDIUM** | Best-practice violation, moderate maintainability issue, missing test coverage on non-critical path. | Fix if touching nearby code |
| **LOW** | Style nit, minor optimization, optional improvement. | Optional |

**Inflation guardrails**:
- If >20% of your output is CRITICAL, you're miscalibrated — re-read the rubric
- CRITICAL requires a specific mechanism (what breaks, who notices, how bad)
- When in doubt between HIGH and CRITICAL, pick HIGH. CRITICAL is a high bar.

**Downgrade triggers** (apply after initial classification):
- Issue is in `*.test.*` / `**/fixtures/**` → downgrade 1 level
- Issue is in generated code (`.next/`, `dist/`, `build/`) → skip entirely
- Issue is in code explicitly waived by CLAUDE.md → skip and note "waived by project convention"

---

## 4. Handoff Block Format

Every skill with cross-skill relationships must have a `## Handoffs` section with these four subsections:

```markdown
## Handoffs

**← Upstream** (who hands work here)
- `rem-X` — trigger condition that routes from X to this skill
- Direct user invocation after [situation]

**→ Downstream** (conditional)
- IF <condition> → `/rem-X` (why)
- IF <condition> → edit [file] manually (why)

**∥ Parallel** (runs alongside)
- `rem-X` — can run concurrently when [situation]
- None — if this skill is a single-purpose step

**✗ Abort signals**
- IF <signal> → stop; route to [alternative]
- IF <signal> → don't write output; ask user instead
```

**Rules**:
- Every arrow needs a CONDITION, not just a target. "→ rem-X" is useless without the "IF" that triggers it.
- "∥ Parallel — None" is a valid and common entry. Not every skill has parallel peers.
- Abort signals are the most load-bearing section — they prevent bad handoffs. Write them first when drafting.

Full canonical routing map: `skill-routing.md`.

---

## 5. Codex Second Opinion

When to pair a Claude-run review with a Codex (GPT-5.3) review for independent verification.

### Use pattern

```bash
# After Claude completes a code review
ai-review  # runs Codex against current diff — different model, different bugs
```

### When it's worth it

- Security-sensitive code (auth, payments, input handling, crypto)
- Before merging anything with >200 changed lines
- When Claude review surfaced nothing but you expected issues (silent-failure risk)
- When stakes are high enough that "two models agree" materially reduces risk

### When it's NOT worth it

- Trivial changes (typos, doc updates, dependency bumps)
- Code that was already Codex-generated (same-model review is near-zero signal)
- Time-critical fixes where the second review would miss the deploy window

### Anti-pattern

"I'll run ai-review on every PR to be thorough." Over-use desensitizes you to its output and burns time. Reserve for the high-stakes cases where independent verification materially reduces risk.

---

## 6. Completion Status

When a skill completes work, it should produce a consistent status signal that downstream skills / the user can parse.

### Format

```markdown
## Status: <VALUE>

**Evidence**:
- <specific verification: build output, test pass, file created, etc.>
- <second evidence>

**Next**:
- <suggested follow-up skill or manual action>
```

### Valid values

| Value | Meaning | Downstream unblocked |
|---|---|---|
| **Complete** | All acceptance criteria met with fresh verification evidence | Next phase can proceed |
| **Blocked** | Ran into obstacle that requires user input | User must resolve before next phase |
| **Abandoned** | Decided to stop; reasoning captured | rem-learn should capture the abandonment reason |
| **Ready for Review** | Output ready for /rem-review-code or /rem-review-plan | Review skill can pick up |
| **Ready for Merge** | Tests pass, review done, awaiting human merge | rem-branch can finalize |

### Anti-pattern: "should pass" / "probably works"

These phrases are banned in Completion Status output. If the skill can't cite fresh verification evidence (build output, test result, file existence check), the status is **Blocked** with reason "unable to verify", NOT **Complete**. See rem-verify for the verification discipline.

---

## How skills should reference this file

In a skill's SKILL.md body, replace duplicated pattern prose with a link:

```markdown
Before producing findings, run the Convention Check —
see `common-patterns.md` § 1.
```

The skill's own `` should contain ONLY skill-specific patterns — not copies of these six.

---

## Maintenance

When a pattern here is updated, grep for references and notify the user if any skill explicitly inlines the old version:

```bash
grep -rl "common-patterns.md" ~/.claude/skills/*/SKILL.md
```

New pattern candidates: when 3+ skills inline the same sub-protocol, promote it here. Don't promote patterns used in only 1-2 skills — that's premature abstraction.
