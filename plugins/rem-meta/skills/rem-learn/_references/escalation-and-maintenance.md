# Escalation & Maintenance (Steps 3–4, Step 8)

> Loaded from SKILL.md Step 3 (dedup + escalation), Step 4 (maintain + prune), Step 8 (CLAUDE.md auto-revise).
>
> Core insight: the knowledge base grows. Without pruning + escalation, it becomes an unsearchable graveyard of stale lessons. Maintenance is not optional.

---

## Step 3 — Dedup and conflict resolution

For each extracted lesson, do ONE of these actions based on the existing state of the KB:

| Situation | Action |
|-----------|--------|
| **New lesson** — not in any existing file | Add to the appropriate file (learnings.md / auto-memory / CLAUDE.md) |
| **Exists but session adds nuance** | Enhance existing entry, update date, add a "Confirmed with new context:" sub-bullet |
| **Contradicts existing** | Update entry with explicit history: `Previously: X → Corrected YYYY-MM-DD: Y (reason)` |
| **Already well-captured** | SKIP. No duplicates. |
| **Existing entry is stale / wrong** | Delete or correct it. Don't leave misinformation. |
| **Session confirms existing** | Append `Confirmed YYYY-MM-DD` to the existing entry (lets you see "this has held up for N months" later) |

### Before writing, read

1. Project's `CLAUDE.md` (cwd or repo root)
2. Project's memory dir (find via `ls ~/.claude/projects/`):
   - `MEMORY.md` — index
   - `learnings.md` — archive
   - Individual files (`feedback_*.md`, `project_*.md`, etc.)
3. `~/.claude/CLAUDE.md` (global) — for lessons that might already be globally encoded

Dedup checks happen BEFORE write. A session that appends to a full KB without checking produces drift.

---

## Escalation triggers — patterns worth promoting

When the KB shows a pattern, promote. Escalation rules:

| Pattern detected | Action |
|------------------|--------|
| **3+ entries about the same tool / library** | Consolidate into ONE comprehensive entry with compressed bullets underneath |
| **3+ entries revealing the same bad habit** | Escalate to project CLAUDE.md as a convention ("NEVER X because Y") |
| **Entries that are subsets of others** | Absorb into the broader entry; delete the subsets |
| **Related entries forming a pattern** | Consolidate with cross-references ("See also: <entry>") |
| **Entries now encoded in CLAUDE.md** | Remove from learnings.md (single source of truth — CLAUDE.md wins) |
| **Same gotcha hit in 2+ projects** | Promote from learnings.md to `~/.claude/CLAUDE.md` (global scope) |

### Why escalation matters

Unescalated patterns stay in learnings.md as 3-8 separate entries. Escalated, they become 1 CLAUDE.md rule that guides future code automatically. The 3-entry threshold balances "too eager" (1-entry promotion creates CLAUDE.md noise) and "too cautious" (waiting for 10 entries means the pattern keeps biting).

### The "it's in CLAUDE.md" test

If a lesson is now enforced by CLAUDE.md, it must be REMOVED from learnings.md. Duplication = drift when CLAUDE.md updates.

---

## Step 4 — Maintenance

Before adding new entries, perform maintenance. These checks run each time rem-learn fires, so the KB stays healthy without a separate cleanup session.

### File size management

**learnings.md triggers**:
- Exceeds ~100 entries
- Can't be read in one tool call (~25K tokens)
- Takes more than 10 seconds to grep (meaningful delay)

Actions when triggered (in order):
1. **Compress** related entries into consolidated bullet-list format (see entry-templates.md § Compressed)
2. **Archive** old low-frequency entries to `learnings-archive-YYYY.md`
3. **Delete** entries now encoded in CLAUDE.md (CLAUDE.md wins)
4. Update file header: `> Last updated: YYYY-MM-DD`

### MEMORY.md hygiene

MEMORY.md is LOADED INTO EVERY SESSION — limited to ~200 lines (after that, truncation).

Rules:
- Only Critical / High impact items
- Only Common frequency items (things that actually fire often)
- Remove anything obvious or rarely applicable
- Count lines at the start of every rem-learn run: if > 180, prune before adding

### Staleness check — what to remove

| Signal | Action |
|--------|--------|
| Entry dated > 12 months ago, mentions a specific tool version | Verify the tool still behaves that way OR remove |
| Entry mentions a bug fixed upstream | Delete with note: "was: X — fixed in <lib>@<ver>" |
| Entry mentions a pattern the project abandoned | Delete |
| Entry undated AND from before last major refactor | Verify relevance OR remove |
| Entry links to a resource that 404s | Update link or remove |

### Staleness ≠ age

An entry from 2 years ago may still be correct. Age is a signal, not a verdict. Always verify before removing.

**Anti-pattern**: bulk-deleting all entries > 1 year old. Many are still valid.

---

## Step 8 — Auto-continue: Revise project CLAUDE.md

After writing lessons + report, automatically proceed to revise the project's CLAUDE.md. This is not optional — lessons without CLAUDE.md promotion stay as isolated KB entries instead of shaping future code.

### The revise protocol

1. **Re-read the project's CLAUDE.md in full** — always a fresh read (CLAUDE.md drifts).
2. **Update sections affected by the session's work**:
   - Add new conventions discovered or established during the session
   - Update stale instructions that no longer apply
   - Add learnings that were escalated (3+ entries about the same pattern)
   - Remove or correct instructions contradicted by session findings
3. **Check for staleness**:
   - References to files / routes / patterns that no longer exist?
   - Instructions about dependencies or tools that have been updated?
   - Sections that duplicate what's now in learnings.md? (remove duplication — single source of truth)
4. **Preserve structure** — match existing CLAUDE.md style. Don't reorganize — only update content.
5. **Report what changed** — list each section modified with a 1-line summary.

### When to skip Step 8

If the session produced ONLY:
- Auto-memory files (feedback / project / reference) — these don't need CLAUDE.md mirrors
- Low-impact / Low-frequency lessons
- Lessons that don't generalize (one-off quirks)

Skip Step 8 with explicit note in the report: "CLAUDE.md: no updates needed (this session's lessons don't generalize to project-wide conventions)."

### Escalation paths summary

```
Error→Fix chain → learnings.md (full entry)
                     ↓ (3+ similar)
                project CLAUDE.md rule
                     ↓ (applies to 2+ projects)
                ~/.claude/CLAUDE.md (global rule)
                     ↓ (affects Codex edit/test workflows)
                ~/.codex/instructions.md
```

Each upward step requires EVIDENCE of broader applicability. Don't skip steps.

---

## Maintenance anti-patterns

### Deleting before deduping

Wrong: seeing a "similar" entry and deleting the new one without checking it adds nuance.

Right: compare. If new adds info, enhance the existing entry; don't silently drop new knowledge.

### Promoting after 1 occurrence

Wrong: first time you hit a gotcha, write a CLAUDE.md rule.

Right: write a learnings.md entry. Wait for the 3rd occurrence. Then promote. Single-occurrence rules pollute CLAUDE.md — most are Rare/Edge.

### Promoting without removing the source entries

Wrong: add to CLAUDE.md, leave the 3 learnings.md entries in place.

Right: after CLAUDE.md promotion, remove the learnings.md source entries (or consolidate them into a single "see CLAUDE.md § X" stub). Duplication = drift when CLAUDE.md rule evolves.

### Never pruning

Wrong: "we might need that lesson someday" — accumulation without deletion.

Right: if a lesson hasn't been relevant in 12 months AND doesn't describe a rare-but-critical edge case, archive or delete. An unfindable KB is a dead KB.

### Appending to MEMORY.md without budget check

Wrong: every `rem-learn` adds to MEMORY.md, which eventually exceeds 200 lines and truncates.

Right: check line count first. If approaching 180, prune before adding. Highest-value entries survive.

### CLAUDE.md reorganization during `rem-learn`

Wrong: "while I'm here, let me restructure the sections."

Right: only update content in existing structure. Reorganization needs its own session + sign-off — not a `rem-learn` side-effect.
