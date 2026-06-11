# Bug Fix Workflow

> Phase 7 of rem-qa. When QA finds bugs, fix them atomically with verification.

---

## Fix Process (per bug)

1. **Diagnose** — trace the bug to the source file / component
2. **Fix** — make the minimal fix
3. **Verify** — re-test the page to confirm the fix works (screenshot before / after)
4. **Commit** — atomic commit with descriptive message

---

## Fix Priority Order

1. **Broken functionality** — dead clicks, broken forms, missing content (user can't complete core tasks)
2. **Console errors** — uncaught exceptions, failed API calls
3. **Layout breaks** — overflow, overlapping elements, missing images
4. **Mobile-specific issues** — horizontal scroll, hit-area violations, mobile nav bugs
5. **Performance issues** — slow loads, large CLS, layout shift
6. **Minor visual issues** — spacing, alignment

---

## Don't Fix

- **Intentional patterns from CLAUDE.md DO NOT FLAG list** — these are design decisions, not bugs
- **Issues that need design decisions** — ask user, don't assume
- **Issues in third-party code** — flag the dependency; don't patch around it
- **Nitpicks users wouldn't notice** — self-regulate: "would a real user notice AND care?"

---

## Verify Every Fix

Every fix needs a visual confirmation:

1. Screenshot the bug BEFORE the fix → `tmp-screenshots/qa-bug-N-before.png`
2. Apply the fix
3. Reload the page
4. Screenshot the same viewport AFTER → `tmp-screenshots/qa-bug-N-after.png`
5. Compare — did the fix work? Any side effects?

**If you can't verify the fix visually, don't commit it.**

---

## Commit Discipline

**Atomic commits** — one bug = one commit. Don't batch unrelated fixes. This makes it easy to revert if a fix causes problems.

### Commit message format

```
fix(qa): [component or page] — [what was wrong]

Before: [what the user saw]
After: [what the user sees now]

Evidence: tmp-screenshots/qa-bug-N-before.png → qa-bug-N-after.png

Fixes: QA-00X (from /rem-qa output)
```

---

## Regression Test Suggestions

After fixing bugs, suggest tests to prevent regression:

| Bug Type | Test Type | Example |
|---|---|---|
| Dead CTA | E2E | Playwright: click primary CTA, assert response |
| Broken form | E2E | Playwright: fill form, submit, assert success state |
| Missing alt | Lint / unit | eslint-plugin-jsx-a11y or per-component unit test |
| Layout overflow | Visual | Percy / Chromatic / Playwright visual diff |
| Console error | Integration | Playwright: assert no console errors on page load |
| 4xx network | Integration | Playwright: assert all responses <400 on page load |

Hand off to `/rem-test` to actually generate the test scaffolding.

---

## When to Stop Fixing

- **Budget exhausted** — agreed-upon fix budget (time, scope) is hit
- **Needs product decision** — issue is a bug in a feature the user owns
- **Third-party root cause** — fix belongs upstream, not in this repo
- **Requires design input** — fix requires a design decision, not an engineering decision

Surface unfixed bugs in the report with **Status: NEEDS USER INPUT** or **DEFERRED** + reason.
