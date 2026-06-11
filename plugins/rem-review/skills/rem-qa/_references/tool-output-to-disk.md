# Tool Output to Disk — Context Discipline Pattern

Shared pattern for every skill and ad-hoc action that produces non-trivial tool output. The pattern: **write big output to disk, read back only what you need.** This is the poor-man's context-mode without the MCP proxy.

> **The goal.** Keep Claude's context window lean without adding an MCP layer. Tool output lives on disk. Claude reads slices, greps for patterns, and only pulls what reasoning actually needs into context.

---

## The rule

If a single tool call or command produces more than **~5 KB / ~80 lines** of output, pipe it to a file under `/tmp/` and have Claude Read from there - don't dump it into the response stream.

Threshold is a guideline, not a hard rule. If the output is dense (token-heavy) even at 3 KB, use disk. If it's sparse (mostly whitespace) at 10 KB, inline is fine.

---

## Naming

```
/tmp/claude-<skill-or-purpose>-<ISO-date-or-unix-ts>.<ext>
```

Examples:

- `/tmp/claude-rem-audit-2026-04-23.md`
- `/tmp/claude-playwright-snapshot-1745417520.html`
- `/tmp/claude-grep-auth-handlers.txt`
- `/tmp/claude-curl-api-response.json`

Timestamp prevents collision when a skill runs twice in one session.

---

## Lifetime

- **`/tmp/*`** — ephemeral, OS cleans up. Use for within-session output.
- **`<repo>/.claude-cache/*`** — project-local, survives sessions. Use when a later skill or session needs the same output. Git-ignore this directory.
- **Never use `~/.claude/*`** for tool output — that's user config, pollution hurts.

---

## Three canonical patterns

### Pattern A — Capture-then-slice (most common)

Big command output you'll query multiple ways:

```bash
rem-audit --mode DEEP > /tmp/claude-audit-2026-04-23.md 2>&1
```

Then Claude uses Read with offset/limit to pull sections, or Bash+grep to search:

```
Read file_path=/tmp/claude-audit-2026-04-23.md offset=1 limit=100
Bash command="grep -n 'HIGH' /tmp/claude-audit-2026-04-23.md | head -20"
```

Context cost: the lines you actually read, not the full output.

### Pattern B — Write-then-summarize

When the user eventually wants a summary but you need the full detail to write one:

```bash
find . -name "*.test.ts" -exec wc -l {} + > /tmp/claude-test-sizes.txt
python3 -c "
import re, pathlib
lines = pathlib.Path('/tmp/claude-test-sizes.txt').read_text().splitlines()
# ... analysis ...
print(summary)
" > /tmp/claude-test-summary.md
```

Claude reads only the summary. Raw data stays on disk, available if the user asks follow-up questions.

### Pattern C — Stream-to-file (long-running)

Background processes or commands that stream output:

```bash
yarn test --watch > /tmp/claude-test-watch.log 2>&1 &
# Check periodically with tail:
tail -50 /tmp/claude-test-watch.log
```

Let `Bash run_in_background=true` handle the process; use the BashOutput tool to poll. Disk is the buffer.

---

## When NOT to use disk

- Output is **under ~3 KB** - disk roundtrip is wasted effort.
- Claude needs **the whole thing in one reasoning pass** (e.g. a 2000-line file the user asked to summarize end-to-end) - writing to disk and re-reading doesn't save context, just adds a step.
- Output is **already structured** (JSON, small YAML) and Claude will process it immediately - let it flow.

---

## Hard rules

1. **Never pipe secrets to `/tmp/*` files.** `.env`, API keys, auth tokens stay out. `/tmp` is world-readable on many systems.
2. **Strip ANSI colors** when capturing command output (`2>&1 | sed 's/\x1b\[[0-9;]*m//g'`) - they waste tokens and break grep.
3. **Include the command that produced the file** as the first line or a comment - future Claude (or the user) can reproduce.
4. **Delete or truncate** when a skill explicitly finishes, if the file won't be useful to later work. `/tmp` cleanup happens anyway, but being tidy matters for the project-local `.claude-cache/` case.

---

## Skills that should default to this pattern

Any skill whose output is predictably large:

- **rem-audit** - repo-wide audit = 24 categories of findings
- **rem-review-code** - multi-pass review output per file
- **rem-qa** - Playwright snapshots, screenshots metadata, console logs
- **rem-canary** - rolling event log post-deploy
- **rem-observability** - metric / trace schema dumps
- **rem-research** - multi-source briefs with citations
- **rem-verify** - full build + test logs when they fail
- **rem-seo** - Lighthouse + CrUX + schema output
- **rem-parse** - extracted document text

For ad-hoc work (user runs a command outside a skill), apply Pattern A by default when output looks big.

---

## Why this beats context-mode MCP for this setup

- **No new tool schema** - doesn't eat startup token budget.
- **No hook conflicts** - user's PreToolUse stack (rem-careful, rem-freeze, doc-read logger) stays intact.
- **Transparent debugging** - the file is right there, `cat` it.
- **No sandbox semantics** - Bash still behaves like Bash, `cd` persists within a compound command.
- **Zero install** - `/tmp` exists. Done.
- **Skill-level opt-in** - skills that don't need it don't pay for it.

Context-mode does things this pattern can't (semantic indexing, intent-driven retrieval, SQLite session continuity). When you need those specifically, revisit. Until then, disk is enough.
