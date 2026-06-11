# Browser Tooling — Playwright + Chrome DevTools MCP

> Load at Phase 0 to decide which browser automation path to use.
> Playwright is primary; Chrome DevTools MCP is fallback.

---

## Tool Selection Logic

```
Is Playwright available? (npx playwright --version)
  YES → Use Playwright for all testing
  NO ↓
Is Chrome DevTools MCP available? (mcp__chrome-devtools__list_pages)
  YES → Use Chrome DevTools MCP
  NO → BLOCKED — inform user, provide manual test checklist
```

**Detection commands:**

```bash
# Check Playwright
npx playwright --version 2>/dev/null && echo "playwright OK"

# If Playwright missing: try MCP
# mcp__chrome-devtools__list_pages — if it errors, neither is available
```

---

## Playwright Patterns (primary)

Playwright is available via `npx playwright` and provides headless browser automation with screenshots, interaction testing, console capture, and network monitoring.

### Basic test script

```bash
node -e "
const { chromium } = require('playwright');
(async () => {
  const browser = await chromium.launch();
  const context = await browser.newContext({
    viewport: { width: 375, height: 667 },
    userAgent: 'Mozilla/5.0 (iPhone; CPU iPhone OS 16_0 like Mac OS X) ...'
  });
  const page = await context.newPage();

  // Capture console errors
  const consoleErrors = [];
  page.on('console', msg => {
    if (msg.type() === 'error') consoleErrors.push(msg.text());
  });

  // Capture failed network requests
  const failedRequests = [];
  page.on('response', resp => {
    if (resp.status() >= 400) failedRequests.push({ url: resp.url(), status: resp.status() });
  });

  await page.goto('https://example.com', { waitUntil: 'networkidle' });
  await page.screenshot({ path: 'tmp-screenshots/home-mobile.png', fullPage: true });

  // ... interactions, assertions ...

  console.log(JSON.stringify({ consoleErrors, failedRequests }, null, 2));
  await browser.close();
})();
"
```

### Key Playwright API

| Method | Purpose |
|---|---|
| `page.screenshot({ path, fullPage })` | Take screenshots |
| `page.click(selector)` | Click elements |
| `page.tap(selector)` | Touch tap (mobile) |
| `page.fill(selector, value)` | Fill form fields |
| `page.waitForSelector(selector)` | Wait for elements |
| `page.evaluate(() => { ... })` | Run JS in page context |
| `page.on('console', ...)` | Capture console messages |
| `page.on('response', ...)` | Monitor network responses |
| `context.newContext({ viewport, userAgent })` | Set viewport / device |
| `playwright.devices['iPhone 13']` | Use device presets |
| `page.locator(selector).boundingBox()` | Check element size / position |
| `page.accessibility.snapshot()` | Accessibility tree |

### Multi-viewport pattern

```bash
node -e "
const { chromium, devices } = require('playwright');
(async () => {
  const browser = await chromium.launch();

  // Mobile
  const mobile = await browser.newContext({ ...devices['iPhone 13'] });
  const mPage = await mobile.newPage();
  await mPage.goto(URL, { waitUntil: 'networkidle' });
  await mPage.screenshot({ path: 'tmp-screenshots/page-mobile.png' });

  // Desktop
  const desktop = await browser.newContext({ viewport: { width: 1440, height: 900 } });
  const dPage = await desktop.newPage();
  await dPage.goto(URL, { waitUntil: 'networkidle' });
  await dPage.screenshot({ path: 'tmp-screenshots/page-desktop.png' });

  await browser.close();
})();
"
```

### Device presets (prefer these for accurate emulation)

- `devices['iPhone 13']` — standard mobile
- `devices['iPhone SE']` — small mobile
- `devices['iPad']` — tablet
- `devices['Pixel 5']` — Android

---

## Chrome DevTools MCP (fallback)

If Playwright is not installed or fails, fall back to Chrome DevTools MCP tools:

| MCP Tool | Purpose |
|---|---|
| `mcp__chrome-devtools__navigate_page` | Navigate |
| `mcp__chrome-devtools__take_screenshot` | Screenshot |
| `mcp__chrome-devtools__take_snapshot` | DOM snapshot |
| `mcp__chrome-devtools__evaluate_script` | Run JS |
| `mcp__chrome-devtools__list_console_messages` | Console errors |
| `mcp__chrome-devtools__list_network_requests` | Network health |
| `mcp__chrome-devtools__click` / `hover` / `fill` | Interactions |
| `mcp__chrome-devtools__resize_page` | Viewport changes |
| `mcp__chrome-devtools__lighthouse_audit` | Lighthouse scores (native) |
| `mcp__chrome-devtools__emulate` | Device emulation |

**When DevTools MCP WINS over Playwright:** when you need `lighthouse_audit` natively (no CLI dependency). Lighthouse is Chrome DevTools MCP's only clear advantage.
