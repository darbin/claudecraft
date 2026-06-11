# Feedback Entry Write Format

Canonical JSONL schema + jq templates for every field combination. Load when writing entries or when downstream analyzers need the schema contract.

---

## Full Schema

```json
{
  "ts":              "ISO-8601 UTC (required)",
  "skill":           "skill name without leading / (required)",
  "mistake_type":    "one of: misrouted | wrong-output | missed | over-flagged | context-ignored | stale (required)",
  "severity":        "low | medium | high (required)",
  "what_happened":   "1-3 sentences, includes exact quotes / paths / commands (required)",
  "what_should_have":"1-2 sentences, concrete not aspirational (required)",
  "context":         "optional: project name, CLAUDE.md section, triggering prompt",
  "linked_usage":    "optional: {ts, session_id} pointing to ~/.claude/skill-usage.jsonl entry",
  "status":          "open | addressed | duplicate | invalid — defaults to open",
  "addressed_by":    "optional: commit SHA or date when skill was updated to address this",
  "notes":           "optional: anything the analyze phase should know"
}
```

All optional fields omit when empty — don't write `null` or `""`.

---

## Status Lifecycle

| Status | Meaning | Set by |
|---|---|---|
| `open` | New feedback, not yet addressed | rem-feedback (default) |
| `addressed` | `/rem-skill improve` ran and changed the skill | rem-skill improve |
| `duplicate` | Same pattern as another `open` entry already aggregated | rem-skill analyze (auto) |
| `invalid` | On closer look, not a skill mistake (user error / expected behavior) | User via rem-feedback with `--invalidate` flag (future) |

Entries never go back to `open` once addressed. If the same mistake recurs after `addressed`, write a NEW entry — that signals the earlier fix didn't stick.

---

## jq Write Templates

### Minimal entry (required fields only)

```bash
jq -cn \
  --arg ts "$(date -u +"%Y-%m-%dT%H:%M:%SZ")" \
  --arg skill "rem-copy" \
  --arg type "context-ignored" \
  --arg sev "high" \
  --arg what "Generated em-dashes despite feedback_em_dash.md in auto-memory" \
  --arg should "Load auto-memory before generation; use plain hyphens" \
  '{ts:$ts, skill:$skill, mistake_type:$type, severity:$sev,
    what_happened:$what, what_should_have:$should, status:"open"}' \
  >> ~/.claude/skill-feedback.jsonl
```

### Full entry with linked_usage + context

```bash
jq -cn \
  --arg ts "$(date -u +"%Y-%m-%dT%H:%M:%SZ")" \
  --arg skill "rem-review-code" \
  --arg type "missed" \
  --arg sev "high" \
  --arg what "Missed SQL injection via \${...} in template-literal query at src/db/users.ts:42" \
  --arg should "Flag any \${...} inside a query string as Critical; rule exists but didn't trigger" \
  --arg ctx "a production project project; security-sensitive PR review" \
  --arg link_ts "2026-04-18T21:45:12Z" \
  --arg link_sid "abc123" \
  '{ts:$ts, skill:$skill, mistake_type:$type, severity:$sev,
    what_happened:$what, what_should_have:$should, context:$ctx,
    linked_usage:{ts:$link_ts, session_id:$link_sid}, status:"open"}' \
  >> ~/.claude/skill-feedback.jsonl
```

### Why `jq -cn` (not string concatenation)

- `jq -c` — compact JSON on one line (required for JSONL format)
- `jq -n` — start from null, build via `--arg` flags
- `--arg` handles all quote escaping for you
- Embedded `"` or `\` in what_happened / what_should_have is safe without manual escaping

**Anti-pattern** (never do this):
```bash
echo "{\"skill\": \"$skill\", \"what\": \"$what\"}" >> file
```
This breaks on any `"` or `\` in `$what` — and feedback descriptions frequently contain quoted file paths, code snippets, error messages.

---

## Read Queries (for reference by rem-skill analyze)

### All open entries for a skill

```bash
jq -c 'select(.skill == "rem-copy" and .status == "open")' ~/.claude/skill-feedback.jsonl
```

### Count by mistake_type for a skill

```bash
jq -s 'map(select(.skill == "rem-copy" and .status == "open")) |
       group_by(.mistake_type) |
       map({type: .[0].mistake_type, count: length})' \
  ~/.claude/skill-feedback.jsonl
```

### Top 5 skills by open feedback count

```bash
jq -s 'map(select(.status == "open")) |
       group_by(.skill) |
       map({skill: .[0].skill, count: length}) |
       sort_by(-.count) |
       .[0:5]' \
  ~/.claude/skill-feedback.jsonl
```

### Join with skill-usage.jsonl on session_id

```bash
# All invocations that got feedback
jq -s 'map(select(.status == "open")) |
       map(.linked_usage.session_id) |
       unique' \
  ~/.claude/skill-feedback.jsonl
```

---

## Migration Notes

If schema evolves (e.g., adding new mistake types), the forward path:

1. Append new type to taxonomy in `mistake-types.md`
2. Existing entries keep their old types — don't rewrite history
3. Update `rem-skill analyze` to handle both old and new types
4. Add a `schema_version` field ONLY if breaking changes happen (not for additions)

JSONL append-only is the contract. Never rewrite the file in place — readers that parse the file during a write can see partial lines.
