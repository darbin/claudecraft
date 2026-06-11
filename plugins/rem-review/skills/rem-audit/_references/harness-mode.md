# HARNESS MODE — Audit the Claude Setup, Not the Codebase

Triggered when `$ARGUMENTS` contains `--harness` | `harness` | `my claude setup` | `skill usage` | `claude config`. Skip all other audit phases; run only this. Does NOT produce `AUD-CAT-NNN` findings, does NOT run the fan-out/verification engine, does NOT save to `docs/audits/`. Outputs a scorecard only.

## Read these files

```bash
cat ~/.claude/settings.json
wc -l ~/.claude/skill-usage.jsonl 2>/dev/null
tail -200 ~/.claude/observations/sessions.jsonl 2>/dev/null
tail -100 ~/.claude/memory/cost-tracking.md 2>/dev/null
wc -l ~/.claude/projects/*/memory/MEMORY.md 2>/dev/null
which cxd cx cxf ai-check ai-test 2>/dev/null
```

## Score five dimensions (each 0-10)

| # | Dimension | What it checks |
|---|---|---|
| 1 | **Tool Coverage** | Common read-only tools (Grep, Glob, LS, Read, git) in allow-list; estimated permission-prompt frequency from missing entries |
| 2 | **Cost Efficiency** | Opus/Sonnet split from cost-tracking.md; any session >$2 without clear justification; evidence of Codex dispatch in sessions.jsonl |
| 3 | **Memory Health** | MEMORY.md line count per project (<180 ok, 180-195 warn, >195 critical); memory files >90 days stale |
| 4 | **Skill Coverage** | Skills with 0 fires in last 30 days (skill-usage.jsonl); name-similar skills that may overlap |
| 5 | **Codex Integration** | `cxd`/`cx`/`cxf` in PATH; `ai-check`/`ai-test` in PATH; recent sessions show Codex use |

## Output format

Save to `~/.claude/observations/harness-audit-YYYY-MM-DD.md`:

```markdown
## Harness Audit — YYYY-MM-DD

| Dimension | Score | Finding |
|---|---|---|
| Tool Coverage | X/10 | [missing tools or "allow-list complete"] |
| Cost Efficiency | X/10 | [Opus N% / Sonnet N% or anomalies] |
| Memory Health | X/10 | [MEMORY.md at N lines; N stale files] |
| Skill Coverage | X/10 | [N skills unused 30d: list] |
| Codex Integration | X/10 | [cxd: yes/no, ai-check: yes/no] |
| **Total** | **X/50** | |

### Top 3 Actions
1. [highest-impact fix with exact change]
2. [second]
3. [third]
```
