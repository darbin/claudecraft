# DOCTOR Mode — Why a Skill Won't Load or Trigger

Loaded in DOCTOR mode. Diagnoses the gap between "I wrote a skill" and "Claude actually used it." The key distinction the whole mode turns on:

> **Loaded ≠ Triggered.** Two independent conditions must BOTH hold. (1) The skill must be *discoverable + enabled* so it enters the available-skills list. (2) Its *description must match* the user's phrasing so the router picks it. A load failure and a trigger failure have completely different fixes — diagnose which one before touching anything.

Run the ladder top-down (cheapest/most-common first) and **stop at the first failure** — it's almost always the cause. Report the failed step + its specific fix.

---

## Step 1 — Location & existence (the #1 silent failure)

A `SKILL.md` outside a recognized skills directory is invisible — no error, just absent.

```bash
# Personal scope (the user's rem-* live here):
ls ~/.claude/skills/<name>/SKILL.md
# Project scope:
ls ./.claude/skills/<name>/SKILL.md
# Bundled in a plugin:
ls ~/.claude/plugins/cache/*/<plugin>/skills/<name>/SKILL.md
```
If it's not at one of these, it can't load. Fix: move it into a real skills dir. Confirm the file is literally named `SKILL.md` (case-sensitive), not `skill.md` / `README.md`.

## Step 2 — Frontmatter validity (load-breaking syntax)

Broken frontmatter = silent non-load. Run the deterministic validators (full runner: `eval-harness.md` § Part 2). The load-breakers:
- Opening `---` on line 1, a closing `---`, and parseable YAML between them.
- `name:` matches `^[a-z0-9-]+$`, ≤40 chars, and **equals the directory name** (mismatch → loads under a name nobody invokes, or not at all).
- `description:` present, non-empty, and contains **no `<` or `>`** (angle brackets can break frontmatter parsing → silent non-load).

```bash
SKILL=~/.claude/skills/<name>/SKILL.md; DIR=<name>
NAME=$(awk -F': ' '/^name:/{print $2; exit}' "$SKILL"|tr -d ' ')
[[ "$NAME" =~ ^[a-z0-9-]+$ ]] || echo "FAIL name format: $NAME"
[[ "$NAME" == "$DIR" ]] || echo "FAIL name != dir: $NAME vs $DIR"
awk -F'description: ' '/^description:/{print $2}' "$SKILL" | grep -q '[<>]' && echo "FAIL angle brackets in description"
head -1 "$SKILL" | grep -qx -- '---' || echo "FAIL no opening frontmatter fence"
```

## Step 3 — Added/edited THIS session? (stale list)

A skill created or renamed mid-session does **not** appear in the available-skills list until the session reloads — the list is built at session start. If the skill was just added and steps 1-2 pass, this is the cause and there is no bug: **start a new session (or reload) and it appears.** (Editing the *body* of an already-listed skill takes effect immediately; only add/rename/description-change needs the reload to re-register.)

## Step 4 — Enablement (PLUGIN skills only — personal skills skip this)

Personal skills under `~/.claude/skills/` need no enablement. Plugin-distributed skills need the whole chain intact — any broken link = installed-but-silently-absent (the classic trap):

```bash
cat ~/.claude/plugins/known_marketplaces.json   # is the marketplace added?
cat ~/.claude/plugins/installed_plugins.json     # is the plugin installed?
# Enabled? settings.json must have it TRUE, not false:
grep -A20 '"enabledPlugins"' ~/.claude/settings.json
ls ~/.claude/plugins/cache/                       # stale cache can mask an update
```
- Marketplace not in `known_marketplaces.json` → `/plugin marketplace add <url>`.
- Plugin not in `installed_plugins.json` → `/plugin install <name>@<marketplace>`.
- `"<plugin>@<marketplace>": false` in `enabledPlugins` → flip to `true` (this is the silent one — installed, listed nowhere, no error).
- Suspected stale cache after an update → re-add/reinstall to refresh `cache/`.

## Step 5 — Loaded but won't TRIGGER (routing, not loading)

If steps 1-4 pass and the skill IS in the available-skills list but never fires on the user's wording, it's a **description/routing problem** — the router never reads the body. Hand to the existing machinery:
- Run the **10-query triggering test** (`description-patterns.md`): does the user's actual phrase appear, or semantically match, in the description? If 5 should-fire queries don't fire, the description is the bug.
- Apply the **description-optimization loop** (`eval-harness.md` § Part 1) — add the missing literal trigger phrases the user actually types.
- Sanity check: a too-simple one-step query ("write a function") may not trigger *any* skill — that's expected, not a defect.

## Step 6 — Routing competition (a sibling steals the route)

Two skills sharing 3+ trigger phrases make the router pick ~randomly — your skill "doesn't fire" because a sibling wins. Detect:
```bash
grep -rl "<contested trigger phrase>" ~/.claude/skills/*/SKILL.md
```
If 2+ skills match the user's phrasing, **narrow one description** (add a differentiator clause, e.g. "distinct from rem-X because Y") rather than making both broader. This is the STOCKTAKE OVERLAP flag at single-pair resolution.

---

## Output template

```markdown
## Skill Doctor: <name>

**Diagnosis:** [Load failure | Trigger failure] at Step N — [one-line cause]

**Evidence:**
- [the failed check + its output]

**Fix:**
- [the specific action; command if applicable]

**Then verify:** [reload the session / re-run the triggering test / re-invoke with "<phrase>"]
```

Lead with whether it's a **load** failure (steps 1-4) or a **trigger** failure (steps 5-6) — that one word tells the user which half of the problem they have. If multiple steps fail, report the earliest (it usually causes the rest).
