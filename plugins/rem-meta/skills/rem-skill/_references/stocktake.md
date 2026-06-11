# STOCKTAKE Mode — Full Implementation

## Phase 1: Inventory

```bash
ls ~/.claude/skills/rem-*/SKILL.md ~/.claude/skills/*/SKILL.md 2>/dev/null | sort
wc -l ~/.claude/skills/rem-*/SKILL.md | sort -rn | head -20
```

For each skill: name, line count, `` file count.

## Phase 2: Usage Analysis

```python
import json, os
from datetime import datetime, timedelta

log = os.path.expanduser('~/.claude/skill-usage.jsonl')
now = datetime.utcnow()
cutoff_30 = now - timedelta(days=30)
cutoff_90 = now - timedelta(days=90)

counts_30, counts_90 = {}, {}
if os.path.exists(log):
    for line in open(log):
        try:
            e = json.loads(line)
            ts = datetime.fromisoformat(e['ts'].replace('Z',''))
            s = e.get('skill', '')
            if not s: continue
            if ts > cutoff_30: counts_30[s] = counts_30.get(s, 0) + 1
            if ts > cutoff_90: counts_90[s] = counts_90.get(s, 0) + 1
        except: pass

stale = [s for s in counts_90 if counts_30.get(s, 0) == 0]
never_fired_90 = []  # skills not in counts_90 at all
print('Stale (0 fires/30d, had fires/90d):', stale)
print('\nTop 10 by 90d fires:')
for s, c in sorted(counts_90.items(), key=lambda x: -x[1])[:10]:
    print(f'  {c:4d}  {s}')
```

Also check observations for session-level data:
```bash
python3 -c "
import json, os
from collections import Counter
log = os.path.expanduser('~/.claude/observations/sessions.jsonl')
if not os.path.exists(log): exit()
counts = Counter()
for line in open(log):
    try:
        e = json.loads(line)
        for s in e.get('skills_fired', []): counts[s] += 1
    except: pass
for s, c in counts.most_common(15): print(f'{c:4d}  {s}')
" 2>/dev/null
```

## Phase 3: Health Checks

For each skill in the inventory, apply these checks:

| Check | Flag as | Suppress for |
|---|---|---|
| 0 fires in 30 days (AND in skill-usage.jsonl) | **STALE** | rem-legal, rem-freeze, rem-onboard, rem-new-project (rarely needed by design) |
| SKILL.md > 400 lines | **OVERSIZE** | None — must extract to `` |
| `grep ` in SKILL.md vs `ls ` mismatch | **ORPHAN REF** | None — always a bug |
| Description < 150 chars | **INVISIBLE** | None — routing model may not trigger it |
| 2+ skills share 3+ identical trigger phrases in description | **OVERLAP** | Only flag if genuinely ambiguous routing |
| Process-type skill (has Phase N sections) missing any Verify step | **MISSING VERIFY** | Mindset/Philosophy archetypes |

Orphan ref check:
```bash
for skill_dir in ~/.claude/skills/rem-*/ ~/.claude/skills/*/; do
  skill="$skill_dir/SKILL.md"
  [ -f "$skill" ] || continue
  name=$(basename "$skill_dir")
  grep -o '[^)` ]*' "$skill" 2>/dev/null | while read ref; do
    [ -f "${skill_dir}${ref}" ] || echo "ORPHAN [$name]: $ref"
  done
done
```

## Phase 4: Report Output

Save to `~/.claude/observations/skill-stocktake-YYYY-MM-DD.md`:

```markdown
## Skill Library Stocktake — YYYY-MM-DD

**Library**: N skills | N total lines | N with  dirs

### Usage (last 30 / 90 days)
| Skill | 30d | 90d | Status |
|---|---|---|---|
| rem-plan | 23 | 67 | Healthy |
| rem-freeze | 0 | 1 | Stale-ok (rare-use) |
| rem-sync | 0 | 0 | STALE |

### Flags
| Flag | Skill | Detail |
|---|---|---|
| STALE | rem-sync | 0 fires/90d |
| OVERSIZE | rem-skill | 509 lines |
| ORPHAN REF | rem-plan | complexity-check.md not found |
| OVERLAP | rem-solve / rem-council | both trigger on "decide" |

### Recommendations
1. [highest-impact: e.g. fix orphan refs first — they silently break skills]
2. [second: extract oversize skills to ]
3. [third: consider archiving or merging STALE skills with 0 fires/90d]

### Next Steps
Run `/rem-skill improve [skill]` for OVERSIZE or ORPHAN REF flags.
Run `/rem-skill analyze [skill]` for STALE skills with past feedback.
```
