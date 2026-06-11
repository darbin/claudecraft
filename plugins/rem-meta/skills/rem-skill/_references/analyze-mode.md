# ANALYZE Mode: Feedback Aggregation & Close-the-Loop

Deep reference for ANALYZE mode. Load in Phase 2+ when generating edit proposals, or in IMPROVE mode when closing addressed feedback.

---

## Aggregation Queries

### Open feedback for one skill

```bash
jq -c 'select(.skill == "rem-copy" and .status == "open")' \
  ~/.claude/skill-feedback.jsonl
```

### Grouped by mistake_type, with entries

```bash
jq -s 'map(select(.skill == "rem-copy" and .status == "open")) |
       group_by(.mistake_type) |
       map({
         type: .[0].mistake_type,
         count: length,
         severity_mix: (map(.severity) | group_by(.) | map({(.[0]): length}) | add),
         entries: .
       })' \
  ~/.claude/skill-feedback.jsonl
```

### Cross-skill: top 5 by open-feedback volume

```bash
jq -s 'map(select(.status == "open" and .mistake_type != "_transition")) |
       group_by(.skill) |
       map({skill: .[0].skill, open_count: length}) |
       sort_by(-.open_count) |
       .[0:5]' \
  ~/.claude/skill-feedback.jsonl
```

### Effective status (latest transition wins)

When IMPROVE writes `_transition` rows with `addresses.ts` pointing at originals, the read query must reduce them:

```bash
jq -s '
  # Split into originals vs transitions
  (map(select(.mistake_type != "_transition"))) as $originals |
  (map(select(.mistake_type == "_transition"))) as $transitions |

  # Build map: addressed_ts -> latest transition
  ($transitions | group_by(.addresses.ts) | map({(.[0].addresses.ts): (max_by(.ts))}) | add // {}) as $tmap |

  # Apply transitions to originals
  $originals | map(
    . as $orig |
    ($tmap[$orig.ts] // null) as $t |
    if $t then . + {status: $t.status, addressed_by: $t.addressed_by} else . end
  ) |
  map(select(.status == "open"))' \
  ~/.claude/skill-feedback.jsonl
```

---

## Mistake Type → Fix Mapping (15 Worked Examples)

Each example shows: cluster signal → diagnosis → specific edit.

### misrouted

**Example 1** — 3 flags say "said 'review the plan' but rem-review-product fired instead of rem-review-plan"
- **Diagnosis**: rem-review-product description contains "review" without disambiguating "plan" vs "product"
- **Edit**: Add to `skill-routing.md` Confusion Pair matrix:
  > `"review this plan"` → rem-review-plan (plan review) / ← rem-review-product (shipped-product review)
- **And**: Add to rem-review-plan description: `"plan review", "review the plan", "pre-execute review"`

**Example 2** — 4 flags say "wanted to write cold email, no skill fired"
- **Diagnosis**: rem-outreach description doesn't contain "cold email" as a leading trigger
- **Edit**: Move "cold email" to first-position trigger in rem-outreach description

**Example 3** — 2 flags say "asked to compare competitors, rem-research fired instead of rem-competitor"
- **Diagnosis**: rem-research is too broad; overlaps rem-competitor's specialist domain
- **Edit**: rem-research description: add "distinct from rem-competitor (which is the competitive-analysis specialist)"; rem-competitor description: add "competitive analysis", "compare competitors"

---

### wrong-output

**Example 4** — 3 flags: "rem-review-code cited functions that don't exist"
- **Diagnosis**: No rule forces file verification before claims
- **Edit**: Add Rule to rem-review-code SKILL.md:
  > **NEVER cite a function/file/flag without reading it this session.** Anti-pattern: claiming `src/utils/auth.ts exports validateToken()` without verification. Fix: Read the file or grep for the symbol before asserting.

**Example 5** — 2 flags: "rem-pricing recommended consumer $5-10 pricing for enterprise B2B SaaS"
- **Diagnosis**: Skill didn't detect project B2B-vs-B2C signal before anchoring
- **Edit**: Add Phase 0 to rem-pricing: "Detect project type (B2B / B2C / prosumer / marketplace) from package.json + README before any price recommendation"

---

### missed

**Example 6** — 3 flags: "rem-review-code missed SQL injection in template-literal queries"
- **Diagnosis**: Checklist doesn't include template-literal injection pattern
- **Edit**: Add to `checklists/security.md`:
  > - [ ] Flag any `` `...${...}...` `` inside `query()`, `raw()`, `$queryRaw`, or string-concatenated SQL as Critical injection

**Example 7** — 2 flags: "rem-qa missed layout shift on product cards"
- **Diagnosis**: CLS check only runs on viewports tested; product cards were below the fold
- **Edit**: Expand rem-qa default crawl to scroll full page before CLS measurement

**Example 8** — 3 flags: "rem-audit missed env var exposed in `next.config.js`"
- **Diagnosis**: Secrets check only scans `.env*` files
- **Edit**: Extend secret-scan glob to `*.config.{js,ts,mjs}` + `src/**/*.{ts,tsx}`

---

### over-flagged

**Example 9** — 4 flags: "rem-review-code flags `any` in test files as Critical"
- **Diagnosis**: Severity rule doesn't distinguish test code from production code
- **Edit**: Add to severity rubric:
  > **Downgrade** `any`-type flags in `**/*.test.{ts,tsx}`, `**/*.spec.{ts,tsx}`, `**/fixtures/**` to Low severity — test code has intentional flexibility

**Example 10** — 2 flags: "rem-seo flagged personal blog for missing Product schema"
- **Diagnosis**: Schema check runs regardless of content type
- **Edit**: Add scope clause: "Only flag Product schema when page contains price / SKU / availability markers"

---

### context-ignored

**Example 11** — 3 flags across projects: "rem-copy used em-dashes despite feedback_em_dash.md in memory"
- **Diagnosis**: rem-copy doesn't read auto-memory before generating
- **Edit**: Insert Step 0 in rem-copy:
  > **Step 0: Load User Preferences**
  > Before generating: read `~/.claude/projects/[sanitized-cwd]/memory/feedback_*.md` + project CLAUDE.md. Apply any tone/style constraints found. Don't skip — user preferences defeat default behavior.

**Example 12** — 2 flags: "rem-qa recommended Jest when project uses Vitest"
- **Diagnosis**: Skill doesn't detect test runner before recommending
- **Edit**: Add Step 0: "Read `package.json` for test runner (`jest` / `vitest` / `playwright`); recommend fixes in the detected runner's idiom"

---

### stale

**Example 13** — 2 flags: "rem-seo cites 'E-A-T' instead of 'E-E-A-T'"
- **Diagnosis**: Acronym updated by Google 2022; skill hasn't been refreshed
- **Edit**: Global replace E-A-T → E-E-A-T; add date stamp `<!-- Last verified: 2026-04-18 -->` to the Google guidance block

**Example 14** — 3 flags: "rem-research suggested --deep flag on gh CLI (doesn't exist)"
- **Diagnosis**: Skill documented a flag without verification
- **Edit**: Add Rule: "Before citing any CLI flag in output, verify with `<cli> --help 2>&1 | grep <flag>`"

**Example 15** — 2 flags: "rem-review-ux references old skill rem-review-product-v1"
- **Diagnosis**: Internal cross-reference wasn't updated during rename
- **Edit**: Global replace rem-review-product-v1 → rem-review-product; add to skill-creation checklist: "After renaming a skill, grep all SKILL.md files for the old name"

---

## Close-the-Loop: Writing `addressed` Transitions

When IMPROVE applies an edit that resolves feedback entries, append a transition row. Do NOT rewrite original entries in place — JSONL is append-only for consumers reading partial files.

### Per-entry transition

```bash
jq -cn \
  --arg ts "$(date -u +"%Y-%m-%dT%H:%M:%SZ")" \
  --arg orig_ts "2026-04-18T21:45:12Z" \
  --arg skill "rem-copy" \
  --arg commit "$(git -C ~/.claude/skills rev-parse HEAD 2>/dev/null || echo manual)" \
  --arg note "Added Step 0: Load User Preferences; resolves em-dash cluster" \
  '{ts:$ts, skill:$skill, mistake_type:"_transition", status:"addressed",
    addresses:{ts:$orig_ts}, addressed_by:$commit, notes:$note}' \
  >> ~/.claude/skill-feedback.jsonl
```

### Batch: all entries in one cluster

If a single edit resolves a cluster of N entries (e.g., all `context-ignored` flags on rem-copy), write N transition rows — one per original. Don't write one transition "for the cluster" — readers can't reconstruct which originals were addressed.

### Transition Schema

```json
{
  "ts":           "when the transition was written (required)",
  "skill":        "skill name, matches original (required)",
  "mistake_type": "ALWAYS '_transition' — sentinel that marks this as metadata, not a new flag",
  "status":       "new status: addressed | duplicate | invalid (required)",
  "addresses":    {"ts": "original entry's ts"} (required),
  "addressed_by": "git SHA of the SKILL.md change, or 'manual' (recommended)",
  "notes":        "what the fix was, human-readable (recommended)"
}
```

The `_transition` sentinel ensures the type filter (`mistake_type != "_transition"`) excludes these rows from aggregation counts.

---

## Rollback Procedure

If an IMPROVE edit turns out to be wrong (e.g., regresses other skill behavior, introduces new misfires):

1. **Revert the SKILL.md change** (git revert, or manual Edit)
2. **Write reopen transitions** for every `_transition` row the bad edit produced:
   ```bash
   jq -cn \
     --arg ts "$(date -u +"%Y-%m-%dT%H:%M:%SZ")" \
     --arg orig_ts "<original entry ts>" \
     --arg skill "<name>" \
     --arg reason "Reverted improvement: edit caused <new problem>" \
     '{ts:$ts, skill:$skill, mistake_type:"_transition", status:"open",
       addresses:{ts:$orig_ts}, notes:$reason}' \
     >> ~/.claude/skill-feedback.jsonl
   ```
3. **Record the regression** as a new feedback entry (not a transition) — the revert itself is a learning that should factor into next ANALYZE pass.

---

## When to Skip ANALYZE

- **< 2 entries per cluster** — signal too weak; false-positive risk > improvement value
- **All entries < 1 week old** — user may still be calibrating expectations; wait for pattern to stabilize
- **All entries from single session** — could be one noisy session, not a systemic skill issue
- **Feedback describes philosophical disagreement, not mistakes** — route to a conversation about skill redesign, not a mechanical fix

---

## Phase 4: Analysis Report Format

When presenting the analysis to the user, use this format:

```markdown
## Skill Analysis: [name]

### Open Feedback: N entries across M types

| Mistake Type | Count | Severity Mix | Est. Fix Risk |
|---|---|---|---|
| misrouted | 5 | 3 high / 2 medium | low (add triggers) |
| context-ignored | 3 | 3 high | medium (add Step 0) |
| missed | 2 | 2 medium | low (extend checklist) |

### Proposed Edits (priority order)

1. **[high-leverage] Add Step 0: Load Context** — addresses 3 context-ignored flags
   - Target: insert between Phase 0 and Phase 1
   - Draft: [literal markdown to insert]
   - Risk: medium (changes execution order)
   - Feedback entries addressed: [list of ts/session_id]

2. **[low-risk] Add missing trigger phrases** — addresses 5 misrouted flags
   - Target: description field
   - Additions: "review the plan", "pre-execute review", "plan review"
   - Risk: low (additive; re-run 10-query triggering test after)
   - Feedback entries addressed: [list]

3. **[low-risk] Extend detection checklist** — addresses 2 missed flags
   - Target: checklists/security.md § Injection
   - Addition: "Flag any `${...}` inside a query string as Critical"
   - Risk: low
   - Feedback entries addressed: [list]

### Next Step

Run `/rem-skill improve [name]` to apply these edits (applies proposals 1-3 after re-confirmation) — or cherry-pick by saying "apply proposal 2 only".
```

---

## Pairing with Skill Health Dashboard

The skill health dashboard (generated separately) reads the same JSONL and visualizes:
- Open feedback count by skill (sorted)
- Mistake-type distribution per skill
- Days since last feedback (freshness)
- Addressed-per-week rate (feedback-loop throughput)

ANALYZE mode consumes the dashboard's top-N list as an auto-prioritized queue. A skill at the top of the dashboard is the next analyze candidate.
