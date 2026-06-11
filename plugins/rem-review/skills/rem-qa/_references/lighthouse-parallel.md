# Lighthouse Audit + Parallel Dispatch

> Phase 2.5 (parallel dispatch for full-mode QA) and Phase 4 (Lighthouse audit).

---

## Lighthouse Audit (Phase 4)

Run on "full" mode or specific URL. Skip for "diff" mode unless performance changes are suspected.

### Chrome DevTools MCP (preferred — native integration)

`mcp__chrome-devtools__lighthouse_audit` — returns scores directly. No CLI dependency.

### Playwright fallback — use `npx lighthouse` CLI

```bash
npx lighthouse https://example.com \
  --output=json \
  --output-path=tmp-screenshots/lighthouse.json \
  --chrome-flags="--headless --no-sandbox" 2>/dev/null

node -e "
const r = require('./tmp-screenshots/lighthouse.json');
console.log(JSON.stringify({
  performance: r.categories.performance.score * 100,
  accessibility: r.categories.accessibility.score * 100,
  bestPractices: r.categories['best-practices'].score * 100,
  seo: r.categories.seo.score * 100
}))
"
```

### Extract and report

- Performance score
- Accessibility score
- Best Practices score
- SEO score
- Core Web Vitals (LCP, CLS, TBT)
- Top 3 opportunities with estimated savings

### Thresholds

- 90-100: Good
- 50-89: Needs Improvement
- <50: Poor

Any category <50 = CRITICAL finding.

---

## Parallel QA Dispatch (Phase 2.5 — full mode only)

When running a full QA with 5+ pages, dispatch parallel agents for independent quality dimensions to speed up the process.

### Dispatch pattern

Send both agents in a **single message** for concurrent execution.

**Agent A — Visual & Interaction QA:**

```
Test these pages for visual bugs and interaction issues: [page list].
For each page at mobile (375x667) and desktop (1440x900):
- Screenshot and check for layout breaks, overflow, missing images
- Test navigation links, CTAs, forms
- Check console errors and failed network requests
Return: per-page findings table with screenshots saved to tmp-screenshots/
```

**Agent B — Accessibility QA Sweep:**

```
Run a focused accessibility audit on these pages: [page list].
For each page check: missing alt text, missing labels, color contrast,
focus order, keyboard navigation, ARIA usage, heading hierarchy, touch targets.
Use Playwright. Return findings in format: | Page | Issue | WCAG Rule | Severity |
```

### Integration

Integrate findings from both agents in Phase 5 (Cross-Page Consistency).

### When to skip parallel dispatch

- **"diff" mode** — overhead not worth it for a few pages
- **single-URL mode** — run all checks inline

---

## Codex Second Opinion (Phase 6)

If Codex CLI is available, dispatch a parallel review:

```bash
codex exec "Review these screenshots and findings for visual bugs I may have missed: [summary of pages tested and issues found]. Also check the following files for rendering issues: [list of component files for tested pages]"
```

### Synthesize with your findings

- **Both agree** → HIGH confidence finding
- **Only Codex found it** → verify in browser before reporting
- **Only you found it** → report with your evidence (screenshot)
- **Codex disagrees** → present both perspectives

If Codex is unavailable: "Codex second opinion: unavailable"
