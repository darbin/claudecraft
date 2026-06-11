# Per-Page Test Playbook

> Phase 3 of rem-qa. For each page in the test plan, run these checks in order.

---

## 3.1 Visual Inspection

1. **Navigate** to the page
2. **Wait** for content (`networkidle` or specific element)
3. **Screenshot** at current viewport → save to `tmp-screenshots/`
4. **Check** screenshot for visual issues

### Visual checklist

- [ ] Content renders (not blank, not error page)
- [ ] No obvious layout breaks (overlapping elements, overflow, missing images)
- [ ] Text is readable (not truncated, not overflowing containers)
- [ ] Images load (no broken image placeholders)
- [ ] Dark mode renders correctly (if applicable)
- [ ] No horizontal scroll at mobile width
- [ ] Sticky elements don't obscure critical content

---

## 3.2 Console Errors

### Playwright

```javascript
const consoleErrors = [];
const consoleWarnings = [];
page.on('console', msg => {
  if (msg.type() === 'error') consoleErrors.push(msg.text());
  if (msg.type() === 'warning') consoleWarnings.push(msg.text());
});
```

### Chrome DevTools MCP

`mcp__chrome-devtools__list_console_messages`

### Severity

- **CRITICAL** — uncaught errors, failed API calls (4xx / 5xx)
- **HIGH** — React hydration warnings, unhandled promise rejections
- **MEDIUM** — deprecation warnings, minor warnings
- **SKIP** — expected warnings (e.g., third-party script warnings)

---

## 3.3 Network Health

### Playwright

```javascript
const failedRequests = [];
const slowRequests = [];
page.on('response', async resp => {
  if (resp.status() >= 400) {
    failedRequests.push({ url: resp.url(), status: resp.status() });
  }
});
page.on('requestfinished', req => {
  const timing = req.timing();
  if (timing.responseEnd > 3000) {
    slowRequests.push({ url: req.url(), ms: Math.round(timing.responseEnd) });
  }
});
```

### Chrome DevTools MCP

`mcp__chrome-devtools__list_network_requests`

### Flag

- Failed requests (4xx, 5xx)
- Slow requests (>3s for API, >5s for assets)
- Missing resources (404s)
- Excessive requests (>50 on page load)
- Large payloads (>1MB individual resources)

---

## 3.4 Interactive Testing

### Navigation

- Click main navigation links — do they work?
- Click logo — goes to homepage?
- Back button works after navigation?

### CTAs

- Click primary CTA — does it respond?
- Hover states visible?
- Outbound links — do they open in new tab?

### Forms (if present)

- Fill form fields — do they accept input?
- Submit empty form — validation works?
- Submit valid form — success feedback?

### Mobile-specific

- Mobile nav opens / closes
- Touch targets are large enough (>44px)
- No horizontal scroll on the page
- Sticky elements don't obscure content

### Touch target size check

```javascript
const buttons = await page.locator('button').all();
for (const btn of buttons) {
  const box = await btn.boundingBox();
  if (box && (box.width < 44 || box.height < 44)) {
    issues.push({
      type: 'small-touch-target',
      size: `${box.width}x${box.height}`,
      text: await btn.textContent()
    });
  }
}
```

### Horizontal overflow check

```javascript
const hasHScroll = await page.evaluate(() =>
  document.documentElement.scrollWidth > document.documentElement.clientWidth
);
```

---

## 3.5 Layout Shift Detection

```javascript
await page.evaluate(() => {
  return new Promise((resolve) => {
    let cls = 0;
    const observer = new PerformanceObserver((list) => {
      for (const entry of list.getEntries()) {
        if (!entry.hadRecentInput) cls += entry.value;
      }
    });
    observer.observe({ type: 'layout-shift', buffered: true });
    setTimeout(() => {
      observer.disconnect();
      resolve({ cls: Math.round(cls * 1000) / 1000 });
    }, 3000);
  });
});
```

Flag: CLS > 0.1 (Needs Improvement), CLS > 0.25 (Poor).

---

## 3.6 Accessibility Quick Check

```javascript
await page.evaluate(() => {
  const issues = [];

  document.querySelectorAll('img:not([alt])').forEach(img => {
    issues.push({ type: 'missing-alt', src: img.src?.slice(0, 80) });
  });

  document.querySelectorAll('button, a').forEach(el => {
    if (!el.textContent?.trim() && !el.getAttribute('aria-label')) {
      issues.push({
        type: 'no-accessible-name',
        tag: el.tagName,
        html: el.outerHTML.slice(0, 100)
      });
    }
  });

  if (!document.documentElement.lang) {
    issues.push({ type: 'missing-lang' });
  }

  return issues;
});
```

For a deeper a11y audit (touch targets, landmarks, duplicate IDs, heading hierarchy, form labels), hand off to `/rem-review-ux` which runs the full a11y script.
