# Entry Templates + Bad/Good Gallery

> Loaded from SKILL.md Step 5. Exact formats for every entry type + quality checklist + concrete bad/good examples.
>
> Rule of thumb: if a grep of the error message wouldn't find the entry, it's not discoverable. Every entry is written to be found again.

---

## Format selector

| Lesson shape | Use format |
|--------------|------------|
| Has code / command / error message | **Full entry** |
| Is a 1-line behavioral observation | **Compressed entry** |
| Is a user correction / preference | **Auto-memory (feedback)** |
| Is a project decision or context | **Auto-memory (project)** |
| Points to where info lives (Linear, Grafana, etc.) | **Auto-memory (reference)** |
| Applies to all projects | **Global scope** (~/.claude/CLAUDE.md) |

---

## Full entry format (learnings.md)

```markdown
### [Short title — include error message, tool, or concept name]
- **Date**: YYYY-MM-DD
- **Trigger**: Specific situation where this bites you
- **Wrong**: What fails / what NOT to do
  ```
  exact code or command that fails
  // → exact error message
  ```
- **Right**: What works / what TO do
  ```
  exact code or command that works
  ```
- **Why**: Root cause — the underlying reason it works this way
- **Signal**: [if applicable] Early warning sign — how to detect BEFORE it breaks
- **Keywords**: comma, separated, searchable, terms
- **See also**: [if part of a chain] Related lesson titles
```

### Field purposes

- **Title**: should contain the grep terms someone would search for (error message, function name, tool name)
- **Trigger**: when this applies — scopes the lesson so it fires only in relevant contexts
- **Wrong**: what NOT to do, with exact failing code — pattern recognition
- **Right**: copy-pasteable fix — no ambiguity on what works
- **Why**: root cause explanation — lets future reader generalize to similar situations, not just exact-match
- **Signal**: early warning — often the single most valuable field (detect before breaking)
- **Keywords**: synonyms someone might search — "JWT expiry" / "token expired" / "401 unauthorized" all finding the same entry
- **See also**: chain linking — the root lesson gets referenced by its symptom lessons

---

## Compressed entry format (learnings.md)

For simple facts, behavioral observations, or when consolidating multiple related entries:

```markdown
- **Bold key phrase**: concise lesson in one line (YYYY-MM-DD)
```

### Examples

```markdown
- **Prisma `findUnique` on composite key**: expects `{foo_bar: {foo, bar}}` not `{foo, bar}` (2026-04-01)
- **Radix Accordion `type` prop**: must be string `'single'` or `'multiple'`, not boolean (2026-04-12)
- **Next.js 16 `params`**: now a Promise — must `await` in Server Components (2026-04-17)
```

Use compressed when:
- The lesson fits in one line without losing information
- No multi-step reproduction needed
- Related-entries consolidation (5 similar gotchas become 5 compressed bullets under one heading)

---

## Auto-memory file format

Auto-memory files live at `~/.claude/projects/.../memory/<name>.md` and auto-load in future sessions. They DIFFER from learnings.md — learnings.md is a searchable archive, auto-memory is session context.

### feedback type (user corrections / preferences)

```markdown
---
name: feedback_[topic]
description: [one-line — specific enough to judge relevance later]
type: feedback
---

[The rule]. **Why:** [reason the user gave]. **How to apply:** [when/where this kicks in].
```

**Example**:
```markdown
---
name: feedback_em_dash
description: Never use em dashes in user-facing copy
type: feedback
---

Never use em dashes (—); always use plain hyphen ( - ) in all copy. **Why:** the user edits them out manually every time, prefers hyphen aesthetically. **How to apply:** blog posts, marketing copy, emails, chat replies — all user-facing text.
```

### project type (project decisions / context)

```markdown
---
name: project_[topic]
description: [one-line]
type: project
---

[Fact or decision]. **Why:** [motivation / constraint / deadline]. **How to apply:** [how this shapes future decisions].
```

### reference type (where info lives externally)

```markdown
---
name: reference_[topic]
description: [one-line — what this points to]
type: reference
---

[Where the info lives + how to access it].
```

### user type (who the user is, how to work with them)

```markdown
---
name: user_[topic]
description: [one-line]
type: user
---

[User's role / preferences / working style].
```

After creating any memory file, add a pointer to `MEMORY.md` (the index).

---

## Project CLAUDE.md promotion

Add to CLAUDE.md ONLY if the lesson:

- Is a **project-wide convention** (affects how ALL code should be written)
- Would prevent a **class of bugs**, not just one instance
- Is **stable** (verified across sessions, or clearly fundamental)
- Was **escalated** — 3+ learnings.md entries revealed the same underlying pattern

Match the existing CLAUDE.md style and section structure. Don't reorganize — only update content.

Anti-pattern: promoting 1 session's insight to CLAUDE.md. Wait for the 3rd occurrence; then promote.

---

## Global scope (~/.claude/CLAUDE.md)

Promote to global IF the lesson has `Scope: Universal` — applies across all projects:

- Framework behavior (affects every Next.js project)
- Tool / CLI quirks (affects every session using that tool)
- AI behavior observations (affects all Claude / Codex usage)

Also propagate to `~/.codex/instructions.md` if relevant to Codex's edit/test workflows.

These are the most valuable entries — they compound across every future session everywhere.

---

## Quality checklist — every full entry must pass

Before saving a full entry, run this filter:

- [ ] **Grep-able**: would someone grep-ing the error message find this? (Include the literal error text)
- [ ] **Wrong is recognizable**: is "Wrong" specific enough to spot the mistake? (Code / command present?)
- [ ] **Right is copy-pasteable**: is "Right" specific enough to apply directly? (Code / command present?)
- [ ] **Why is root-cause**: not restating the symptom; explains the underlying reason
- [ ] **Dated**: has YYYY-MM-DD
- [ ] **Keywords include synonyms**: alternative phrases someone might search

Rewrite any entry that fails any check before saving. A lesson that can't be found is a lesson that doesn't exist.

---

## Bad → Good Gallery

Concrete before/after. Each pair shows a lesson that someone wrote, why it's bad, and how to rewrite.

### Gallery 1 — "Be careful" non-lesson

**BAD**:
```markdown
### Be careful with types
- **Date**: 2026-04-10
- **Wrong**: Passing wrong types into functions
- **Right**: Check types before passing
- **Why**: Types matter
```

**Problem**: Zero grep terms. Zero code. Zero mechanism. "Types matter" is tautology. Will never be found, and if found, teaches nothing.

**GOOD**:
```markdown
### Prisma `where: { id: undefined }` crashes with P2009
- **Date**: 2026-04-10
- **Trigger**: Building filter objects from optional URL params
- **Wrong**:
  ```ts
  const id = searchParams.get('id') ?? undefined;
  await prisma.user.findFirst({ where: { id } });
  // → PrismaClientValidationError P2009: Invalid value undefined for filter
  ```
- **Right**:
  ```ts
  const id = searchParams.get('id');
  const where = id ? { id } : {};
  await prisma.user.findFirst({ where });
  ```
- **Why**: Prisma rejects `undefined` in filter positions; null is also rejected for non-nullable fields. Must branch on presence.
- **Signal**: P2009 error mentions the field name that was undefined
- **Keywords**: prisma, P2009, undefined where, findFirst, findUnique, filter
```

---

### Gallery 2 — Missing error text

**BAD**:
```markdown
### Next.js build fails
- **Wrong**: Using `export const revalidate` on dynamic pages
- **Right**: Remove the export
```

**Problem**: No exact error. No date. No why. "Build fails" doesn't tell you HOW it fails — next session hits a different build failure and wonders if this lesson applies.

**GOOD**:
```markdown
### `revalidate` export on force-dynamic pages causes build error in Next.js 16
- **Date**: 2026-04-01
- **Trigger**: Adding ISR to a page that was previously `force-dynamic`
- **Wrong**:
  ```ts
  export const dynamic = 'force-dynamic';
  export const revalidate = 3600;  // ← conflict
  // → Error: "Page with `force-dynamic` export cannot have `revalidate` export"
  ```
- **Right**: Pick one. Either remove `force-dynamic` (then `revalidate` applies) OR remove `revalidate` (page stays dynamic).
- **Why**: Next.js 16 made the conflict explicit. Previously silent. `force-dynamic` disables ISR.
- **Signal**: error fires at build time (`yarn build`), NOT at `yarn tsc` — type-check doesn't catch it.
- **Keywords**: next.js 16, force-dynamic, revalidate, ISR, build error
```

---

### Gallery 3 — Undated → stale risk

**BAD**:
```markdown
### Turbopack NFT trace broke
- **Wrong**: Using `import()` with dynamic strings
- **Right**: Use static imports
- **Why**: Turbopack can't trace dynamic imports
```

**Problem**: No date. Turbopack tracing improves rapidly — this may have been fixed in the next release. Without a date, no way to know if lesson is still accurate.

**GOOD**:
```markdown
### Turbopack NFT trace drops files imported via template-literal paths
- **Date**: 2026-04-01 (verify against current Next.js version — Turbopack changes fast)
- **Trigger**: Dynamic import like `import(\`./locales/\${lang}\`)` in server code
- **Wrong**:
  ```ts
  const mod = await import(`./locales/${lang}`);
  // build succeeds, but files/locales/en.ts not in output → 404 at runtime
  ```
- **Right**: static imports in a lookup map:
  ```ts
  const locales = { en: () => import('./locales/en'), es: () => import('./locales/es') };
  const mod = await locales[lang]();
  ```
- **Why**: Turbopack's NFT tracer can't statically resolve template-literal imports → files excluded from build output.
- **Signal**: `yarn build` succeeds; runtime throws "Module not found" in prod only.
- **Keywords**: turbopack, NFT, dynamic import, template literal, Next.js 16, build trace
```

---

### Gallery 4 — Root cause vs symptom

**BAD**:
```markdown
### Auth broken
- **Wrong**: JWT not working
- **Right**: Re-generate JWT secret
```

**Problem**: "Not working" is a symptom, not a root cause. "Re-generate secret" may or may not actually fix it — next time auth breaks for a different reason, this lesson misleads.

**GOOD**:
```markdown
### `NEXTAUTH_SECRET` env var was renamed to `AUTH_SECRET` in v5
- **Date**: 2026-04-01
- **Trigger**: Upgrading next-auth v4 → v5
- **Wrong**: session reads return null despite valid cookie; no obvious error
- **Right**: rename env var `NEXTAUTH_SECRET` → `AUTH_SECRET` in `.env.*` AND deployment env. Not a code change.
- **Why**: v5 migration doc renamed; backwards-compat shim was removed. Without `AUTH_SECRET`, JWT can't be signed/verified → session silently null.
- **Signal**: authenticated requests return null session; no error in logs (JWT verify fails silently on missing secret).
- **Keywords**: NextAuth v5, Auth.js, AUTH_SECRET, NEXTAUTH_SECRET, session null, v4 migration
```

---

### Gallery 5 — Missing signal (most valuable field)

**BAD**:
```markdown
### Prisma seed wiped admin data
- **Wrong**: Running seed in production
- **Right**: Don't run seed in production
```

**Problem**: "Don't do X" doesn't help when X isn't obviously dangerous. The seed had looked safe. The actual value is the detection signal.

**GOOD**:
```markdown
### Prisma `deleteMany + createMany` on junction tables wipes manual admin links
- **Date**: 2026-04-10
- **Trigger**: Seed script "resetting" a junction table to match a known list
- **Wrong**:
  ```ts
  await db.userRole.deleteMany({ where: { userId } });
  await db.userRole.createMany({ data: seedRoles });
  // → admin-assigned roles not in seedRoles are now gone
  ```
- **Right**:
  ```ts
  await db.userRole.createMany({
    data: seedRoles,
    skipDuplicates: true,  // idempotent, preserves admin-assigned rows
  });
  ```
- **Why**: admin may have assigned additional roles not in the seed set. deleteMany + createMany is a reset, not an upsert.
- **Signal**: any junction/assignment table owned partly by admin + partly by seed. Rule: if admin can write to a table, seed must NEVER delete from it.
- **Keywords**: prisma, seed, junction table, deleteMany, createMany, skipDuplicates, admin data loss, reset vs upsert
```

---

### Gallery 6 — Vague trigger

**BAD**:
```markdown
### Hydration mismatch
- **Trigger**: React SSR
- **Wrong**: Using Date.now()
- **Right**: Use useEffect
```

**Problem**: "React SSR" is so broad the trigger doesn't narrow anything. The specific condition that causes the mismatch matters.

**GOOD**:
```markdown
### Hydration mismatch: `Date.now()` / `Math.random()` / `typeof window` in render body
- **Date**: 2026-04-01
- **Trigger**: Rendering data that differs between server (build time) and client (hydration time)
- **Wrong**:
  ```tsx
  function Greeting() {
    return <p>Generated at {Date.now()}</p>;
    // → Warning: Text content did not match. Server: "...123" Client: "...456"
  }
  ```
- **Right**: defer client-only values to `useEffect` or use stable values:
  ```tsx
  function Greeting() {
    const [ts, setTs] = useState<number | null>(null);
    useEffect(() => setTs(Date.now()), []);
    return <p>Generated at {ts ?? '...'}</p>;
  }
  ```
- **Why**: SSR renders once at build/request time with server's Date.now; client hydrates with a different Date.now. React compares the two and errors.
- **Signal**: browser console warning "Text content did not match" + "Hydration failed". Strict mode makes this an error.
- **Keywords**: hydration mismatch, Date.now, Math.random, typeof window, SSR, Next.js, React
```

---

## Consolidation rule

If you find yourself writing 3+ similar full entries, stop and consolidate into ONE heading with compressed entries underneath:

```markdown
## Prisma gotchas

- **`findUnique` on composite key**: expects `{foo_bar: {foo, bar}}` (2026-04-01)
- **`update` on missing row**: throws P2025 — use `updateMany` or catch with `isNotFound(err)` (2026-04-05)
- **`where: { id: undefined }`**: crashes P2009 — branch on presence (2026-04-10)
- **Seed `deleteMany + createMany`**: wipes admin data — use `{ skipDuplicates: true }` (2026-04-10)
```

One full entry (root lesson) + N compressed (symptoms) is the cleanest shape.
