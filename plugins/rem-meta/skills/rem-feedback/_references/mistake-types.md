# Mistake Type Taxonomy

Deep reference for the six canonical types. Load when classification is ambiguous or a new edge case arises.

---

## 1. misrouted

**Definition**: The skill routing layer picked the wrong skill for the user's request, or failed to pick a skill that should have fired.

**Two sub-shapes**:
- **Wrong-fire**: User said X, `rem-A` fired, but `rem-B` would have been correct
- **No-fire**: User said X, no skill fired, but `rem-A` should have

**Detection signals**:
- User had to re-invoke with a different skill name
- User manually invoked a skill after the first one's output was off-topic
- The fired skill's body triggered an abort (`✗ Abort signals` in its Handoffs block)

**Fix target in the failing skill**:
- Description: add missing trigger phrases, remove overly-broad triggers
- Description: tighten the differentiator line ("distinct from rem-X because Y")
- `skill-routing.md`: add a Confusion Pair row

**Examples**

| what_happened | what_should_have | Fix |
|---|---|---|
| User said "review this plan"; `rem-review-product` fired instead of `rem-review-plan` | `rem-review-plan` should fire for plan-review; `rem-review-product` is for shipped product review | Add "review the plan", "plan review" to rem-review-plan triggers; add confusion pair entry |
| User said "help me write a cold email"; no skill fired | `rem-outreach` should fire for cold email | Add "cold email", "outreach email" to rem-outreach description |
| User said "analyze competitors"; `rem-research` fired instead of `rem-competitor` | `rem-competitor` is the specialist; `rem-research` is general-purpose | Narrow rem-research description; add confusion pair |

---

## 2. wrong-output

**Definition**: The skill fired correctly but produced factually wrong output — a false claim, a hallucinated file path, a broken command, or advice that contradicts the project state.

**Sub-shapes**:
- **Hallucination**: Named a file/function/flag that doesn't exist
- **Contradicted reality**: Claim was refuted by easily-verifiable project state (code, git log, package.json)
- **Bad advice**: Recommendation that would break something if followed
- **Wrong verdict**: Judgment call that the user had to override (too-loose or too-strict)

**Fix target**:
- Body rules: add verification step ("verify before claiming X")
- Anti-patterns section: add concrete before/after with the real mistake
- ``: add worked example showing the pitfall

**Examples**

| what_happened | what_should_have | Fix |
|---|---|---|
| `rem-review-code` claimed `src/utils/auth.ts` exports `validateToken()`, but the file doesn't exist | Should have read the file before making the claim; or said "unknown" | Add anti-pattern: "NEVER cite a function without reading the file it lives in" |
| `rem-pricing` recommended a $49 tier for a B2B SaaS with existing data showing median ACV $5k | Should have checked project context before suggesting consumer-scale pricing | Add Step 0: "read project-type signal (B2B vs B2C) before anchoring pricing" |

---

## 3. missed

**Definition**: The skill was supposed to catch X but didn't. A reviewer skill missed a bug; a plan skill missed a breaking change; a QA skill missed an edge case.

**Sub-shapes**:
- **False negative**: issue was present, skill said "no issue"
- **Under-scoped check**: skill checked surface; real issue was deeper
- **Overlooked trigger**: skill has the rule, but didn't apply it this time

**Fix target**:
- Checklist: add the missed check
- Detection heuristic: articulate the pattern that should have triggered the check
- `checklists/`: extend the failure-mode list

**Examples**

| what_happened | what_should_have | Fix |
|---|---|---|
| `rem-review-code` missed a SQL injection in a string-concatenated query | Should have flagged any `${...}` inside a query string as Critical | Add detection heuristic: template-literal inside SQL string → flag |
| `rem-qa` missed that a new migration lacked a down-migration | Should check every migration has both `up` and `down` | Add migration completeness check to rem-qa |

---

## 4. over-flagged

**Definition**: The skill flagged X as a problem, but X was actually fine. The skill is too aggressive, miscalibrated, or applying a rule outside its scope.

**Sub-shapes**:
- **False positive**: flagged a non-issue
- **Mis-severity**: flagged a low issue as Critical
- **Wrong scope**: applied rule from context A to context B incorrectly

**Fix target**:
- Severity rubric: tighten the definition of Critical/High
- Body rules: add confidence gate before flagging
- Scope-defining phrase: "only flag when X"

**Examples**

| what_happened | what_should_have | Fix |
|---|---|---|
| `rem-review-code` flagged `any` type in a test file as Critical | Tests get more `any` latitude than production code | Add rule: "downgrade `any`-use severity in `*.test.ts` files" |
| `rem-seo` flagged a personal blog for missing schema.org/Product markup | Schema rules are content-type specific | Add scope clause: "only flag Product schema on pages with price/SKU signals" |

---

## 5. context-ignored

**Definition**: The skill produced output that contradicts project conventions, saved preferences, CLAUDE.md rules, or auto-memory content. The skill didn't load context it should have.

**Sub-shapes**:
- **Missed CLAUDE.md**: project rule existed, skill violated it
- **Missed memory**: user preference saved to `~/.claude/projects/*/memory/`, skill ignored
- **Missed convention**: code-level pattern obvious from the codebase, skill deviated

**Fix target**:
- Add explicit "Step 0: Load context" phase
- Reference the context-loading utility (when `common-patterns.md` exists)
- Rule: "before producing output, check [specific location]"

**Examples**

| what_happened | what_should_have | Fix |
|---|---|---|
| `rem-copy` used em-dashes despite `memory/feedback_em_dash.md` saying "never use em-dashes" | Should load auto-memory before generating | Add Step 0: read auto-memory feedback_* files |
| `rem-qa` recommended Jest when project uses Vitest (visible from package.json) | Should read package.json for test runner | Add Step 0: detect runtime conventions |
| `rem-plan` suggested creating a new `utils/` directory when project already has `lib/` | Should grep for existing conventions before proposing new ones | Add Step 0: convention scan |

---

## 6. stale

**Definition**: The skill's advice references information that is no longer current — deleted files, old API versions, deprecated flags, past framework behavior that's since changed.

**Sub-shapes**:
- **File-stale**: cites a file that no longer exists
- **API-stale**: uses a flag/method that was removed
- **Fact-stale**: states a fact that was true in 2024 but isn't in 2026
- **Self-stale**: skill's own `` contradicts its SKILL.md

**Fix target**:
- Add date stamps to time-sensitive claims
- Add freshness check: "verify this still applies before citing"
- Prune outdated `` sections

**Examples**

| what_happened | what_should_have | Fix |
|---|---|---|
| `rem-seo` cited "Google E-A-T" when the current acronym is "E-E-A-T" (extra E for Experience added 2022) | Should reflect current Google guidance | Update SKILL.md; add date stamp to guidance block |
| `rem-research` used `--deep` flag on `gh` CLI, which doesn't exist | Should verify CLI flags against current version | Add rule: "verify CLI flags before suggesting" |
| `rem-review-ux` referenced `rem-review-product-v1` (old skill name) | Should reflect current skill names | Update cross-reference; add to stale-reference cleanup list |

---

## Primary Leverage Rule (Multi-Type Failures)

When one failure manifests as multiple types, pick the **root cause** — the type whose fix prevents the most similar future failures.

**Examples**:

1. Skill fired wrong AND output was wrong →
   - Primary: `misrouted` (if fixing routing would mean the right skill produced the right output)
   - Primary: `wrong-output` (if the right skill fired but then hallucinated)

2. Skill ignored CLAUDE.md AND produced wrong advice →
   - Primary: `context-ignored` (root cause; wrong-output is symptom)

3. Skill missed an issue AND over-flagged a non-issue in the same run →
   - Two independent entries — different root fixes. Split.

4. Skill gave stale advice AND the advice was wrong even in its time →
   - Primary: `wrong-output` (stale is coincidence if the advice was never right)

**Tie-breaker when unclear**: pick the type whose fix target is **in the skill's description** over one whose fix is in the body. Description changes have larger routing effects and compound over time.
