# Output Format — QA Report

> Full report template. Produce all sections that apply.

---

## Section order

```
1. QA Summary
2. Health Score (8 dimensions)
3. Lighthouse Scores (if run)
4. Bugs Found (ID-tagged, severity-sorted)
5. Bugs NOT Reported (transparency)
6. Console Error Summary
7. Network Issue Summary
8. Screenshots Taken
9. Completion Status
10. Regression Test Suggestions
11. Next Steps
```

---

## 1. QA Summary

| Metric | Value |
|--------|-------|
| Pages tested | N |
| Viewports tested | Mobile, Desktop (+ Tablet if full) |
| Mode | Full / Diff / Specific URL |
| Browser tool | Playwright / Chrome DevTools MCP |
| Bugs found | N (X fixed, Y need user input) |
| Console errors | N |
| Failed requests | N |

---

## 2. Health Score

Rate each category 0-10:

| Category | Score | Notes |
|----------|-------|-------|
| Visual Integrity | X/10 | Layouts, images, typography |
| Interactivity | X/10 | Clicks, forms, navigation |
| Mobile UX | X/10 | Touch targets, layout, nav |
| Performance | X/10 | Load time, CLS, LCP |
| Error-Free | X/10 | Console errors, network failures |
| Accessibility | X/10 | Alt text, labels, focus |
| Consistency | X/10 | Cross-page patterns |
| Content | X/10 | No missing / broken content |

**Overall Health: X/80**

- Good: 65+
- OK: 50-64
- Needs Work: <50

---

## 3. Lighthouse Scores (if run)

| Category | Score |
|----------|-------|
| Performance | X |
| Accessibility | X |
| Best Practices | X |
| SEO | X |

---

## 4. Bugs Found

For each bug:

| Field | Content |
|-------|---------|
| ID | QA-001, QA-002... |
| Severity | CRITICAL / HIGH / MEDIUM / LOW |
| Page | URL where found |
| Viewport | Mobile / Desktop / Both |
| Category | Visual / Interaction / Console / Network / Performance / A11y / Content |
| Description | What's wrong (user perspective) |
| Evidence | Screenshot reference or console error |
| Status | FIXED (commit hash) / NEEDS USER INPUT / DEFERRED |
| Fix | What was changed (if fixed) |

Sort by severity descending, then by page.

### Severity rubric

- **CRITICAL** — blocks primary task, data loss risk, feature unusable
- **HIGH** — significantly degrades UX, frequent user confusion, failing CTAs
- **MEDIUM** — noticeable friction, suboptimal patterns, minor a11y gaps
- **LOW** — polish issues, minor inconsistencies

---

## 5. Bugs NOT Reported (transparency)

| Potential bug | Reason skipped |
|---|---|
| [Pattern X] | CLAUDE.md: intentional design decision |
| [Visual quirk Y] | learnings.md: known, deferred |

---

## 6. Console Error Summary

| Level | Count | Sample |
|-------|-------|--------|
| Error | N | [First error message] |
| Warning | N | [First warning] |

---

## 7. Network Issue Summary

| Issue | Count | Sample URL |
|-------|-------|-----------|
| 404 | N | /path/to/missing |
| 5xx | N | /api/broken |
| Slow (>3s) | N | /api/slow-endpoint |

---

## 8. Screenshots Taken

| Page | Viewport | File | Notes |
|------|----------|------|-------|
| Homepage | Mobile | tmp-screenshots/qa-home-mobile.png | Clean |
| Homepage | Desktop | tmp-screenshots/qa-home-desktop.png | Layout issue in hero |

---

## 9. Completion Status

One of:

- **DONE** — all pages tested, no issues found or all issues fixed
- **DONE_WITH_CONCERNS** — testing complete but some issues need user input (list them)
- **BLOCKED** — could not complete testing (site down, auth required, etc.)
- **NEEDS_CONTEXT** — need user input to determine if findings are bugs or intentional (list questions)

---

## 10. Regression Test Suggestions

Based on bugs found, suggest tests to prevent regression:

| Bug ID | Suggested Test | Type |
|--------|---------------|------|
| QA-001 | Test mobile nav toggle opens / closes | E2E |
| QA-003 | Test CTA click sends analytics event | E2E |

---

## 11. Next Steps / Handoff

- Run `/rem-review-code` on fixed files to verify code quality
- Run `/rem-test` to create regression tests for found bugs
- Run `/rem-learn` to capture QA findings as learnings
- Run `/rem-seo` if metadata or structured data issues surfaced
- Run `/rem-review-ux` for deeper heuristic evaluation on pages with UX findings
- Run `/rem-verify` after fixes to confirm build + tests still pass
