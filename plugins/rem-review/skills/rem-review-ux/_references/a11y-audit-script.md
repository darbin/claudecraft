# Automated Accessibility Audit Script

> Run via `mcp__chrome-devtools__evaluate_script` during Phase 4 of the review.
> Collects measurable a11y data in a single pass — images, buttons, links, headings, form labels, touch targets, landmarks, lang, skip-link, duplicate IDs, viewport meta.
> Report results BEFORE proceeding to manual review. Subsequent phases should NOT re-flag what this script catches.

---

## The Script

```javascript
() => {
  const results = {};

  // Missing alt text
  const imgs = document.querySelectorAll('img');
  results.images = {
    total: imgs.length,
    missingAlt: [...imgs].filter(i => !i.hasAttribute('alt')).length
  };

  // Empty links/buttons
  const buttons = document.querySelectorAll('button, [role="button"]');
  results.buttons = {
    total: buttons.length,
    empty: [...buttons].filter(b =>
      !b.textContent.trim() &&
      !b.getAttribute('aria-label') &&
      !b.getAttribute('aria-labelledby')
    ).length
  };
  const links = document.querySelectorAll('a');
  results.links = {
    total: links.length,
    empty: [...links].filter(a =>
      !a.textContent.trim() &&
      !a.getAttribute('aria-label') &&
      !a.querySelector('img[alt]')
    ).length
  };

  // Heading hierarchy
  const headings = [...document.querySelectorAll('h1,h2,h3,h4,h5,h6')].map(h => ({
    level: parseInt(h.tagName[1]),
    text: h.textContent.trim().slice(0, 50)
  }));
  results.headings = headings;
  results.h1Count = headings.filter(h => h.level === 1).length;
  const levels = headings.map(h => h.level);
  results.skippedLevels = levels.some((l, i) => i > 0 && l > levels[i-1] + 1);

  // Form labels
  const inputs = document.querySelectorAll('input:not([type="hidden"]), select, textarea');
  results.formInputs = {
    total: inputs.length,
    unlabeled: [...inputs].filter(i => {
      const id = i.id;
      return !i.getAttribute('aria-label') &&
             !i.getAttribute('aria-labelledby') &&
             !(id && document.querySelector(`label[for="${id}"]`)) &&
             !i.closest('label');
    }).length
  };

  // Touch targets (elements smaller than 44x44)
  const interactive = document.querySelectorAll('a, button, input, select, textarea, [role="button"], [role="link"], [tabindex]');
  const small = [...interactive].filter(el => {
    const r = el.getBoundingClientRect();
    return r.width > 0 && r.height > 0 && (r.width < 44 || r.height < 44);
  });
  results.touchTargets = {
    total: interactive.length,
    tooSmall: small.length,
    smallest: small.slice(0, 5).map(el => ({
      tag: el.tagName,
      text: (el.textContent || '').trim().slice(0, 30),
      width: Math.round(el.getBoundingClientRect().width),
      height: Math.round(el.getBoundingClientRect().height)
    }))
  };

  // Landmarks
  results.landmarks = {
    main: document.querySelectorAll('main, [role="main"]').length,
    nav: document.querySelectorAll('nav, [role="navigation"]').length,
    header: document.querySelectorAll('header').length,
    footer: document.querySelectorAll('footer').length
  };

  // Language attribute
  results.htmlLang = document.documentElement.lang || 'MISSING';

  // Skip link
  results.skipLink = !!document.querySelector(
    'a[href="#main"], a[href="#content"], a.skip-link, a.skip-to-content'
  );

  // Duplicate IDs
  const allIds = [...document.querySelectorAll('[id]')].map(el => el.id);
  const dupes = allIds.filter((id, i) => allIds.indexOf(id) !== i);
  results.duplicateIds = [...new Set(dupes)];

  // Color scheme
  results.colorScheme = getComputedStyle(document.documentElement).colorScheme || 'not set';

  // Viewport meta
  const vp = document.querySelector('meta[name="viewport"]');
  results.viewport = vp ? vp.content : 'MISSING';

  return results;
};
```

---

## How to Interpret Results

| Field | Flag if | Severity |
|---|---|---|
| `images.missingAlt` | > 0 | HIGH per image on content pages, LOW on decorative |
| `buttons.empty` | > 0 | HIGH — icon-only buttons without aria-label |
| `links.empty` | > 0 | HIGH — screen-reader users hit "unlabeled link" |
| `h1Count` | 0 or > 1 | MEDIUM — exactly 1 H1 per page |
| `skippedLevels` | true | MEDIUM — breaks outline |
| `formInputs.unlabeled` | > 0 | HIGH per input |
| `touchTargets.tooSmall` | > 0 | HIGH on mobile — list smallest 5 |
| `landmarks.main` | 0 | MEDIUM — no main landmark |
| `htmlLang` | 'MISSING' | MEDIUM — screen readers mispronounce |
| `skipLink` | false | LOW — keyboard users have no bypass |
| `duplicateIds` | non-empty | HIGH — breaks ARIA and label associations |
| `viewport` | 'MISSING' | HIGH — mobile rendering broken |
| `viewport` includes `maximum-scale=1` or `user-scalable=no` | present | MEDIUM — blocks user zoom (a11y violation) |

## Once This Script Runs

Report findings in the output under "Automated Audit Results" section. Then skip re-flagging any of these items in manual Phase 5 (Accessibility). Manual phase should focus on items the script CANNOT catch:

- Color contrast (requires rendered pixel inspection, not DOM)
- Focus indicator visibility (requires Tab navigation)
- Keyboard trap detection (requires interaction)
- ARIA correctness for custom widgets (requires understanding of widget pattern)
- Reading order mismatch (requires visual + DOM comparison)
- Screen reader announcement quality (requires SR test)
