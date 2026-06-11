# GEO / AEO / AI Discoverability Reference (2026)

> Shared reference used by rem-copy (content creation) and rem-seo (content audit).
> rem-copy applies these patterns AT WRITE TIME.
> rem-seo audits EXISTING content against these patterns.
> One source of truth. When the research updates, update this file — not both skills.

---

## The Big Picture (April 2026)

- Google AI Overviews appear on **60%+ of searches** (desktop), higher on mobile
- **~65% desktop / ~75% mobile searches end without a click** when AI summaries appear
- Only **8% click traditional blue-link results** when AI summaries render above them
- **47% of AI Overview citations** come from pages ranked below position 5 — AI citation is a separate game from classical rank
- **96% of AI Overview content** comes from E-E-A-T verified sources
- **Domain Authority correlation with AI citation dropped** from r=0.43 (2024) to r=0.18 (2026). Content patterns > domain strength

## Princeton GEO Study — Ranked Impact

Peer-reviewed at ACM SIGKDD. 10K queries. These lifts apply to visibility in AI-generated responses.

| Strategy | Lift | Action |
|---|---|---|
| **Quotation Addition** | **+41%** | 1-2 expert quotes per piece with named attribution |
| **Statistics** | **+32-37%** | 3+ sentences containing specific numbers |
| **Fluency Optimization** | **+29%** | Readable prose, not keyword soup |
| **Cite Sources** | **+28%** | External authoritative references |
| **Technical Terminology** | **+18%** | Domain vocabulary at appropriate density |
| **Easy-to-Understand** | **+14%** | FK grade appropriate for audience |
| **Authoritative Tone** | **+12%** | First-person "we tested", methodology statements |
| **Unique Words** | **+6%** | Vocabulary diversity (lexical uniqueness) |
| **Keyword Stuffing** | **-9 to -10%** | **Actively hurts.** Never do it. |

Lower-ranked sites (positions 4-5) saw **+97 to +115%** improvement when applying these patterns. This is the biggest equalizer for sites without domain authority.

## AI Overview Source Selection — Wellows 2026 Study

Correlation coefficients with selection as AI Overview source:

| Signal | Correlation | Effect |
|---|---|---|
| Multi-modal content (text + image + video) | r=0.92 | **+317% with schema** |
| Factual verification | r=0.89 | 34.9% vs 3.2% selection rate |
| Semantic completeness (answers ALL aspects of query) | r=0.87 | Score 8.5+/10 = **4.2x more likely** |
| Vector embedding alignment | r=0.84 | Cosine >0.92 = **+889%** |
| E-E-A-T signals | r=0.81 | 96% citations from verified sources |
| Entity density | r=0.76 | 15-20 entities/1000 words = **+381%** |
| Structured data | — | **+73% selection rate** |

## The Extractable Sentence Formula

AI engines extract sentences that follow this pattern for citation:

`[Named entity] [specific verb] [quantified claim] [temporal anchor] [comparison baseline]`

**FAIL:** "This tool has many features and is popular."
**PASS:** "Acme processed 12,000 requests in March 2026, roughly 3x more than the next competitor (Competitor-B: 4,100)."

**Target:** 3+ extractable sentences per piece. 1+ per FAQ answer.

## Entity Density

Target: **15-20 named entities per 1,000 words.**

Sites hitting this threshold are **4.8x more likely** to appear in AI Overviews.

Count: product names, company names, people, dates, specific numbers, version numbers, technical terms, place names, standards (ISO/RFC/etc.).

## Optimal Passage Lengths by Engine

| Engine | Optimal Passage Length | Why |
|---|---|---|
| Google AI Overview | 134-167 words | Passage Ranking algorithm target |
| ChatGPT browsing | 120-180 words | Retrieval chunk size |
| Perplexity | 30-80 word capsules | Answer snippet format |
| Featured Snippets (classic) | 40-50 words | Traditional SERP box |
| FAQ answer (AI extraction) | ~45 words | 21% more featured snippets at this length |

**40-Word Extraction Rule:** AI extracts answer-sentences under 40 words at **2.7x the rate** of longer sentences. Key factual claims go in short sentences.

## Quick Answer Block (Inverted Pyramid)

First 50-70 words after the H1. No preamble. Template:

```
[Subject] is [type] that [value prop]. [Key fact with number]. Best for [user type]. [Caveat]. [Pricing or access].
```

Highest single lever for AI Overview inclusion.

## Content Freshness

AI engines heavily weight recency:

- **13-week rule**: 50% of AI-cited content is less than 13 weeks old
- **30-day window**: highest citation probability
- **90-day cliff**: measurable citation decay beyond this
- **53%** of ChatGPT citations come from content updated within the last 6 months

**Month-level dating mandatory.** Include "[Month] [Year]" at least 2x in body. Visible "Last Updated: [date]" + `dateModified` in schema.

**Fake-freshness detection:** Google identifies cosmetic date bumps without substance updates. Update content meaningfully, not cosmetically.

## Q-A-E Pattern (Question / Answer / Evidence)

Every H2/H3 on informational pages:

```
## [Direct question as heading]
[1-2 sentence direct answer]
[Evidence: stat, named expert quote, or specific comparison]
[Reader implication — what this means for them]
```

Question-as-heading content is **40% more likely** to be cited than declarative headings.

## FAQ Schema — Biggest Lever

**FAQPage JSON-LD = 3.2x AI Overview appearance** (41% vs 15% citation rate).

Only **12.4% of sites** implement it correctly. Low-hanging fruit.

**Optimal:**
- 5-10 questions per page
- ~45 word answers (40-60 range)
- First 10 words of every answer = direct response (Yes/No/number/fact)
- Each answer stands alone without the question
- 1+ extractable sentence per answer
- Each page has a unique `name` on the FAQPage (prevents dedup)
- Answers in plain text (HTML in answers fails GSC validation)

## Third-Party Brand Signals

AI engines cite these domains disproportionately:

| Domain | Share of AI Overview citations |
|---|---|
| Reddit | ~40% (#1) |
| Wikipedia | ~26% (#2) |
| YouTube | ~14% |
| Quora | ~7% |
| Industry directories (G2, Crunchbase) | varies |

**Implication:** Presence in these ecosystems matters more than many on-site signals. A Wikipedia entry + active Reddit mentions for your brand outranks most on-page tweaks.

## AI Crawler Categories (2026)

Three categories with different implications:

| Category | Bots | If Blocked |
|---|---|---|
| **Training** | GPTBot, ClaudeBot, Google-Extended, CCBot, Bytespider, meta-externalagent, Applebot-Extended | Content doesn't enter model training data |
| **Search/Index** | OAI-SearchBot (ChatGPT Search), PerplexityBot, Amazonbot | No citation in AI search results |
| **Real-Time User** | ChatGPT-User, Perplexity-User | No live retrieval when a user asks |

**Critical:** Blocking `GPTBot` blocks training AND browse. `OAI-SearchBot` vs `GPTBot` are separate — you can allow one and block the other.

**Duke University 2025:** Several AI crawlers never request robots.txt. Enforcement is by convention only. Assume leakage.

## llms.txt Standard

- **844K+ sites** have adopted as of early 2026
- Placed at site root: `/llms.txt`
- Format: H1 (site name, required) + blockquote (summary, required) + structured markdown sections with links
- **No major AI platform has confirmed proactive fetching** as of April 2026. Google Search does not use it.
- **Status: LOW to MEDIUM opportunity.** Signal of hygiene, not a proven ranking lever. Implement if docs are substantial.
- `llms-full.txt` = extended variant for sites with deep documentation

## Related Standards

- **`/.well-known/tdmrep.json`** — W3C data mining rights (ODRL). Doesn't affect search. Flag for sites with valuable proprietary content.
- **`ai.txt`** — Not honored by any major provider as of April 2026. INFO only, don't waste effort.
- **RSS/Atom feeds** — Content sites MUST have these. Used by Perplexity, ChatGPT Browse, Google News, and aggregators. `<link rel="alternate" type="application/rss+xml">` for autodiscovery.

## Cross-References

- Content creation patterns → rem-copy applies these at write time
- Content audit against these patterns → rem-seo Phase 8
- Anti-AI writing patterns (separate concern) → `ai-writing-patterns.md` in this directory
