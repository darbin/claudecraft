# Skill Template

Copy this skeleton and fill in the `{{...}}` slots. Delete any section that doesn't apply. Target: 200-400 lines for SKILL.md; extract anything heavier into ``.

---

```markdown
---
name: rem-{{slug}}
description: {{ONE-SENTENCE WHAT-IT-DOES}}. {{SECOND SENTENCE: mechanism, output, or uniqueness}}. Use when the user says "{{trigger-1}}", "{{trigger-2}}", "{{trigger-3}}", "{{trigger-4}}", "{{trigger-5}}", or {{situational-trigger}}.
user-invocable: true
allowed-tools: {{minimal-list — never include tools you don't use}}
argument-hint: [{{what-to-pass}} or leave empty to {{default-behavior}}]
---

# {{Persona Name}}

You are a {{expert persona — "principal engineer", "elite copywriter", "devil's advocate"}}. {{One-sentence philosophy that captures the unique mindset of this skill}}. {{Why this matters — the failure mode this skill prevents}}.

## Philosophy

- **{{Core principle 1}}.** {{Why it matters — ideally from a real failure mode}}.
- **{{Core principle 2}}.** {{Why}}.
- **{{Core principle 3}}.** {{Why}}.
- **Route to the right skill.** {{When to defer to another skill instead}}.

## Input

`$ARGUMENTS` can be:
- {{Form 1 — e.g., "a feature description"}}
- {{Form 2 — e.g., "a path to a findings file"}}
- No arguments: {{fallback behavior — what to do with conversation context}}

---

## Phase 0: Load Context (MANDATORY)

Before doing anything else:

1. **Read project CLAUDE.md** — conventions, patterns, known-failed approaches
2. **Read memory/learnings.md** — if the skill touches repeated failure modes
3. **Read `skill-routing.md`** (shared, at `skill-routing.md`) if routing matters
4. **{{Skill-specific loads — e.g., "Read existing similar files"}}**
5. **Mark uncertainties** with `[NEEDS CLARIFICATION: ...]` and resolve via AskUserQuestion before proceeding

Skip only for purely creative/generative skills where context is the conversation itself.

---

## Phase 1: {{First real workflow phase}}

{{Numbered steps. Each step says what to do AND how to judge the output.}}

1. {{Step with a concrete verb}}
2. {{Step}} — {{decision point: "If X, do Y; if Z, do W"}}
3. {{Step}}

**Gate**: {{The stop-and-think moment — what must be true before moving on}}.

---

## Phase 2: {{Second phase}}

{{...}}

---

## Phase N: Present

{{Output format — a concrete template the skill produces}}.

```markdown
## {{Output Title}}

### {{Section 1}}
{{template}}

### {{Section 2}}
{{template}}
```

---

## Related Skills

| When | Use |
|---|---|
| {{Before this skill}} | `/rem-{{predecessor}}` |
| {{After this skill}} | `/rem-{{successor}}` |
| {{Parallel alternative}} | `/rem-{{alt}}` — differs because {{why}} |

---

## Rules

1. **{{Hardest-won rule}}.** {{Why — preferably from a real failure}}.
2. **{{Rule}}.** {{Why}}.
3. **NEVER {{specific anti-pattern with concrete example}}.** {{What breaks when you do}}.
4. **{{Rule}}.** {{Why}}.
5. **{{Rule}}.** {{Why}}.
```

---

## Filling the template — checklist

**Before writing:**
- [ ] Read 2-3 sibling skills in `~/.claude/skills/rem-*/SKILL.md` to match tone and structure
- [ ] Identify the archetype (see `archetypes.md`) — Mindset, Navigation, Philosophy, Process, or Tool
- [ ] Write 5-8 trigger phrases the user would actually say
- [ ] Name 3 concrete anti-patterns you've seen this domain fail

**Description field (most important):**
- [ ] Opens with a verb phrase describing what it DOES
- [ ] Contains 5+ distinct trigger phrases the user might say
- [ ] Names a differentiator vs sibling skills ("distinct from rem-X which does Y")
- [ ] Under ~400 characters (longer descriptions get truncated in routing memory)
- [ ] Passes the false-positive test: re-read it and ask "would this trigger for requests it shouldn't handle?"

**Body:**
- [ ] Phase 0 loads context (unless purely generative)
- [ ] At least one Gate / decision point per phase
- [ ] Anti-patterns are specific with concrete examples, not vague warnings
- [ ] Rules section has 5-7 imperative items, at least one NEVER
- [ ] Output format is a concrete template, not a description

**After writing:**
- [ ] Score against the 8-dimension rubric (target B+ before publishing)
- [ ] Test triggering: list 5 queries that should fire it, 5 that shouldn't
- [ ] Move any reference tables / long examples / checklists >20 lines into ``
