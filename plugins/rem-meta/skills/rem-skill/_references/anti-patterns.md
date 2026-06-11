# Anti-Patterns — With Concrete Before/After

The 9 failure patterns from the SKILL.md scorecard, with real examples of each and the fix.

---

## 1. The Tutorial

**Symptom:** >30% of the skill teaches Claude things it already knows.

**Before:**
```markdown
## Phase 1: Understand the code

First, read the files. Reading a file means using the Read tool with
a file path. The Read tool returns the contents of the file with
line numbers. Then you should understand what the code does by
tracing the function calls...
```

**After:**
```markdown
## Phase 1: Load context
1. Read CLAUDE.md and learnings.md for this domain
2. Grep for the pattern — we want CALLERS, not just definitions
3. If any file >500 lines, skim rather than read; the skill's unique
   knowledge is the decision framework, not how to read a file
```

**Rule of thumb:** If a sentence would be obvious to any competent Claude instance with no skill loaded, delete it.

---

## 2. The Dump

**Symptom:** 800+ lines in SKILL.md, no progressive disclosure.

**Before:** One SKILL.md with a 300-line scoring rubric, a 150-line example library, and a 100-line glossary.

**After:** SKILL.md is 350 lines of workflow. Heavy content moved to:
- `scoring-rubric.md`
- `examples.md`
- `glossary.md`

SKILL.md says: "Reference `scoring-rubric.md` for the full rubric."

**Rule of thumb:** SKILL.md is the hot path — runs every time. References load only when needed.

---

## 3. The Orphan Reference

**Symptom:** SKILL.md mentions a file that doesn't exist or is never loaded.

**Before:**
```markdown
See `patterns.md` for the full pattern library.
```
...but `patterns.md` doesn't exist.

**After:** Either create the file or inline the content. Run `ls ` and grep SKILL.md for `` — every mentioned file must exist.

**How to detect:** `grep -o '[a-z-]*\.md' SKILL.md | sort -u` then check each exists.

---

## 4. The Checkbox Procedure

**Symptom:** Mechanical steps with no thinking or decisions.

**Before:**
```markdown
1. Open the file
2. Make the change
3. Save
4. Verify
```

**After:**
```markdown
1. Read the file — decide: is this the RIGHT file to change, or is
   the real problem upstream? Grep for the symptom's call sites.
2. Make the change — narrowest diff that eliminates the failure
   mode, not the broadest that "cleans things up"
3. Verify — if the test passes AND another test that should break
   ALSO passes, your diff is too broad
```

**Fix:** Every step gets a decision point or a judgment. If a step is purely mechanical, ask: "what could go wrong here?" and add the check.

---

## 5. The Vague Warning

**Symptom:** Anti-patterns without specifics.

**Before:**
```markdown
NEVER be sloppy with types. Be careful with async code.
Watch out for race conditions.
```

**After:**
```markdown
NEVER use `as any` to silence a type error — it hides the real
divergence. If the types are wrong, either the runtime shape is
wrong or the type annotation is wrong. Find which. Reason: last
quarter a type assertion masked a Prisma schema drift for 3 weeks.

NEVER fire-and-forget `promise.then()` after `controller.close()` —
enqueues after close are silently dropped, no error thrown.
```

**Fix:** Every NEVER needs a concrete example and a reason. "Be careful" without a mechanism is zero information.

---

## 6. The Invisible Skill

**Symptom:** Description is so bad the skill never triggers.

**Before:**
```yaml
description: A useful skill for helping with things.
```

**After:**
```yaml
description: Systematic safe refactoring with verification at each step. Resolves DRY violations, splits large files, extracts patterns, removes dead code, and aligns conventions — all while preserving behavior. Use when the user says "refactor", "clean up", "extract", "simplify", "DRY this up", or after rem-audit/rem-review-code identifies issues to fix.
```

**Severity: CRITICAL.** No description, no triggering, no skill. See `description-patterns.md` for the rewrite playbook.

---

## 7. The Wrong Location

**Symptom:** Trigger information is in the body instead of the description.

**Before:**
```yaml
description: A test skill.
```
```markdown
# Body
Use this when the user wants to write tests, add tests, check coverage...
```

**After:** Move trigger phrases INTO the description. The routing model never reads the body.

```yaml
description: Test strategy, generation, and quality audit... Use when the user says "write tests", "add tests", "check coverage"...
```

---

## 8. The Over-Engineered

**Symptom:** Multiple config files, a README, a CHANGELOG, nested subdirectories — for a skill.

**Before:**
```
rem-thing/
├── SKILL.md
├── README.md
├── CHANGELOG.md
├── config.json
├── src/
│   ├── utils/
│   └── validators/
└── tests/
```

**After:**
```
rem-thing/
├── SKILL.md
└── 
    └── deep-content.md
```

**Rule:** A skill is instructions for Claude, not a software project. SKILL.md + optional `` is the entire surface area.

---

## 9. The Freedom Mismatch

**Symptom:** Creative task with rigid templates, or structured-output task with no template.

**Before (creative with rigid template):**
```markdown
## Phase 3: Write the copy
Write exactly 3 paragraphs. Paragraph 1 must be 47 words.
Paragraph 2 must contain 4 sentences...
```
→ Cripples the creative task; the output is wooden.

**Before (structured with no template):**
```markdown
## Phase 3: Produce the PRD
Write a good PRD.
```
→ Output varies wildly; downstream skills can't consume it.

**After (matched):**
- Creative: give *principles* and *forbidden patterns*, let Claude choose structure
- Structured: give an exact template with placeholders

**Heuristic:** If the output will be CONSUMED BY ANOTHER SKILL, use a rigid template. If it will be READ BY A HUMAN, use principles + constraints.

---

## 12. The Boilerplate Stub

**Symptom:** The body is generic advice on a skeleton that a hundred unrelated skills could share — no domain-specific procedure, no decision tables, no anti-patterns from real failures, no ``. Knowledge Delta near zero. This is the single most common failure in large public skill libraries (in one 173-skill repo, 67 skills were the identical empty template).

**Before:**
```markdown
# Database Migrator

## Instructions
1. Understand the requirements.
2. Analyze the current setup.
3. Apply best practices.
4. Deliver a high-quality result.

## Best Practices
- Be thorough.
- Follow industry standards.
- Communicate clearly.

Remember: Focus on delivering value.
```
→ Could have been written by someone who has never migrated a database. Replace the domain word and it's a "Resume Writer" skill. Zero expert knowledge.

**After:**
```markdown
# Database Migrator

## Phase 1: Build the type map
Source→target type mapping is where migrations silently corrupt data.
Postgres `numeric` → MySQL `DECIMAL(65,30)` loses precision past 30 digits;
`timestamptz` → MySQL `DATETIME` drops the zone. Build the full map FIRST and
flag every lossy cast for sign-off before moving a row.

## Phase 2: Order by FK dependency
Topologically sort tables by foreign-key dependency; migrate parents before
children or every child insert fails referential integrity. Cyclic FKs →
defer-constraints transaction or null-then-backfill.

## Phase 3: Validate by checksum, not row count
Row counts match while values are silently truncated. Checksum a sample of
high-cardinality columns on both sides before declaring success.
```
→ Every line is hard-won and domain-specific. An expert nods.

**Detection:** Ask "could this body have been written without ever opening the target domain?" If yes — or if the body is mostly imperatives like "be thorough / follow best practices / deliver value" with no concrete mechanism — it's a stub. **Fix:** either kill the skill (it shouldn't exist; the should-it-exist gate failed) or replace the entire body with real procedure, failure modes, and decision points. A stub is worse than no skill: it loads, disappoints, and erodes trust.

---

## Detection quick-reference

| Pattern | How to detect in under 30 seconds |
|---|---|
| Tutorial | Grep for "means", "is a", "you should" — redundant teaching tone |
| Dump | `wc -l SKILL.md` > 500 |
| Orphan | `grep  SKILL.md` vs `ls ` |
| Checkbox | Phases without any "if X then Y" branches |
| Vague | Grep for "be careful", "watch out", "make sure" without examples |
| Invisible | Description under 150 chars OR contains "helps with" |
| Wrong location | Body contains "use this when" but description doesn't |
| Over-engineered | More than SKILL.md +  at the top level |
| Freedom mismatch | Creative task (copy, design) with exact word counts / structured output (JSON, reports) with "write a good X" |
| Boilerplate stub | Body is "be thorough / follow best practices / deliver value" with no domain procedure, tables, or `` — domain word is swappable |
