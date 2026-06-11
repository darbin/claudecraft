# TDD Discipline Reference

> Shared reference for all skills that enforce Test-Driven Development.
> Referenced by: rem-test (tdd mode), rem-plan (task structure), rem-execute (enforcement).
> One source of truth — do not duplicate TDD rules in individual skills.

---

## The Cycle: RED → GREEN → REFACTOR

### RED — Write a Failing Test

1. Write a test that describes the **desired behavior** (not the implementation)
2. The test name should read as a specification: `"returns 404 when user does not exist"`
3. Run the test — it **MUST fail**
4. Read the failure message — it should clearly describe what's missing
5. If the test **passes immediately** → **DELETE IT**. A test that can't fail proves nothing.

### GREEN — Write Minimal Code to Pass

1. Write the **smallest amount of code** that makes the test pass
2. No optimization. No cleanup. No "while I'm here." Just make it green.
3. Run the test — it **MUST pass**
4. Run **ALL tests** — nothing else should break
5. If other tests break → your change has unintended side effects. Fix before proceeding.

### REFACTOR — Clean Up While Green

1. Eliminate duplication introduced in the GREEN step
2. Improve naming, simplify logic, extract helpers if needed
3. Run tests **after each change** — stay green throughout
4. Commit when clean

---

## Non-Negotiable Rules

1. **No production code without a failing test first.** If you wrote code before the test, delete the code and start over.
2. **If a test passes on first run, it's worthless.** Delete it and write one that actually fails. A test that never failed has never been proven to detect a real problem.
3. **3+ tests pass immediately in a row = you're not doing TDD.** You're writing tests after code. Stop. Reset. Write the next test FIRST.
4. **One behavior per test.** If a test failure could mean multiple things, split it.
5. **Test behavior, not implementation.** Assert on outputs, side effects, and state changes — not on internal method calls or private structure.

---

## Verification Checkpoints

Before claiming a TDD cycle is complete:

- [ ] Test was written BEFORE the implementation
- [ ] Test was run and FAILED (RED confirmed)
- [ ] Failure message clearly described the missing behavior
- [ ] Implementation was minimal — only enough to pass
- [ ] Test was re-run and PASSED (GREEN confirmed)
- [ ] All other tests still pass
- [ ] Code was refactored (if needed) while staying green
- [ ] Commit message references the behavior added

---

## Common Rationalizations (Catch and Reject)

| Rationalization | Why It's Wrong | What to Do Instead |
|---|---|---|
| "This is too simple to need a test first" | Simple code breaks too. And TDD is a discipline, not a judgment call. | Write the test. It'll take 30 seconds. |
| "I'll write the test right after" | Post-implementation tests can pass by accident. You can't prove they catch real bugs. | Delete the code. Write the test. Watch it fail. Rewrite the code. |
| "The test would be trivial" | Trivial tests catch trivial bugs — which are the most common kind. | Write it anyway. |
| "I need to see the shape of the code first" | You're designing the API through the test. That IS seeing the shape. | Write the test as if the ideal API existed. Then make it real. |
| "Manual testing is faster" | Manual testing isn't repeatable, isn't automated, and doesn't prevent regressions. | Invest the 2 minutes. It pays back on every future change. |

---

## Mocking Rules

Mock ONLY at system boundaries. Never mock your own code.

**When to mock (system boundaries):**
- External APIs (Stripe, Twilio, SendGrid) - you don't control them
- Databases - use in-memory alternatives when available (PGLite, SQLite, in-memory Prisma)
- Time/randomness - inject `Date.now()` and `Math.random()` as dependencies
- File system - use in-memory FS or temp directories
- Network requests - mock the HTTP layer, not your API client

**When NOT to mock (your own code):**
- Internal modules, classes, or functions - test through the real code path
- Your own database layer - use a test database or in-memory alternative
- Adjacent components - if testing A requires B, use real B (unless B is a system boundary)

**Why**: Mocking internal collaborators means your tests pass when the mock behaves correctly, but you have zero evidence the real collaborator behaves that way. Tests become assertions about your assumptions, not about your code.

**Prefer SDK-style interfaces over generic fetchers:**
```
// BAD: Generic fetcher that needs complex mocking
const data = await fetch('/api/users').then(r => r.json())

// GOOD: SDK-style function with clear contract
const user = await getUser(id)  // Easy to mock at the boundary
```

Each mock should return one specific shape. If a mock needs complex conditional logic, you're testing too much in one test.

---

## Deep Modules (Design During REFACTOR)

During the REFACTOR step, evaluate your module design:

**Deep module** = small interface hiding lots of implementation. GOOD.
**Shallow module** = big interface hiding thin implementation. AVOID.

Ask three questions:
1. **Can I reduce methods?** Fewer public methods = simpler interface. Combine related methods.
2. **Can I simplify parameters?** Fewer params = easier to use. Accept objects/configs instead of many args.
3. **Can I hide more complexity?** If callers need to know implementation details to use the module correctly, the abstraction is leaking.

**Interface design for testability:**
- Accept dependencies, don't create them (dependency injection)
- Return results, don't produce side effects (when possible)
- Small surface area - fewer public methods = fewer tests needed = better coverage

---

## What to Refactor (After GREEN)

Look for these during the REFACTOR step:
- **Duplication** introduced by the current cycle (extract shared logic)
- **Long methods** doing multiple things (split into focused functions)
- **Shallow modules** with big interfaces hiding nothing (deepen by combining)
- **Logic in the wrong place** - move logic to where the data lives
- **Missing value objects** - replace primitive obsession with named types

**NEVER refactor while RED.** The test must pass before you touch structure.

---

## TDD Per Task Format (for plans)

When writing plan tasks that follow TDD, use this structure:

```
### Task N: [title]
**File**: path/to/file
**Test file**: path/to/test
**Test**: [test name — reads as spec: "should X when Y"]
**Assertion**: [what the test checks — expected output/behavior]
**RED**: Run: [exact command]. Expected: FAIL with "[expected failure message]"
**Implement**: [specific change — what to add/modify, which file, which function]
**GREEN**: Run: [exact command]. Expected: PASS
**Commit**: "type(scope): description of behavior added"
```
