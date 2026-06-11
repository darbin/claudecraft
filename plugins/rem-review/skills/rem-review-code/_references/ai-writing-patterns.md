# AI Writing Patterns Reference

> Supplementary checklist for rem-copy Phase 6 (Banned Phrase Sweep).
> Based on Wikipedia's "Signs of AI writing" guide and the Humanizer skill by @blader.
> rem-copy's 15 Anti-AI Rules (R1-R15) cover STYLE patterns (sentence rhythm, contractions, opinion-first, etc.).
> This file covers CONTENT and LANGUAGE patterns that overlap ~30% with those rules.
> Load this file for a deeper second-pass sweep when maximum human-passing quality is needed.

---

## Content Patterns

**1. Inflated Significance** — AI overemphasizes importance, legacy, and broader trends.
- Tells: "pivotal moment", "testament to", "profound impact", "shaped the landscape"
- Fix: State the fact. Let the reader decide significance. "Revenue grew 40%" not "achieved a transformative revenue milestone."

**2. Undue Notability Claims** — AI frontloads how famous/covered/recognized something is.
- Tells: "widely recognized", "garnered significant attention", "acclaimed by critics and audiences alike"
- Fix: Show evidence (specific awards, specific numbers) or drop the claim entirely.

**3. Superficial -ing Analyses** — AI uses present participles as pseudo-analysis.
- Tells: "highlighting the importance of", "showcasing the potential", "reflecting broader trends", "underscoring the need for"
- Fix: Replace with actual analysis. What specifically does it highlight? What's the mechanism?

**4. Promotional/Ad-Like Language** — AI defaults to marketing-speak.
- Tells: "vibrant", "nestled", "breathtaking", "groundbreaking", "cutting-edge", "state-of-the-art"
- Fix: Use specific, measurable descriptors. "Loads in 1.2s" not "blazing fast."

**5. Vague Attributions** — AI cites authority without specifics.
- Tells: "Industry experts suggest", "Studies have shown", "According to reports", "Research indicates"
- Fix: Name the expert, cite the study, link the report. Or drop the claim.

**6. Formulaic Section Structure** — AI generates outline-like "Challenges and Future Prospects" sections.
- Tells: Sections titled "Key Takeaways", "Challenges and Opportunities", "Looking Ahead", "The Bottom Line"
- Fix: Use section headings that reflect the actual content, not generic structural labels.

---

## Language & Grammar Patterns

**7. AI Vocabulary** (high-frequency markers, sorted by detection weight)
- CRITICAL (>30x human frequency): delve, furthermore, it's worth noting, additionally
- HIGH (15-30x): align, crucial, enhance, foster, garner, intricate, landscape, pivotal, tapestry, underscore
- MEDIUM (8-15x): comprehensive, encompass, facilitate, leverage, multifaceted, robust, seamless, utilize
- Fix: Replace with plain English. See rem-copy Phase 6 for the full replacement table.

**8. Copula Avoidance** — AI avoids "is/are/was" by using fancier verbs.
- Tells: "serves as" (instead of "is"), "boasts" (instead of "has"), "stands as" (instead of "is"), "functions as" (instead of "is")
- Fix: Use "is", "has", "was." Simple copulas are human.

**9. Negative Parallelisms** — AI overuses the "Not only X, but Y" construction.
- Tells: "Not only...but also...", "It's not just about X, it's about Y", "Beyond just X, it also Y"
- Fix: State both things directly. "It does X and Y." Simpler.

**10. Rule of Three Overuse** — AI defaults to lists of three.
- Tells: Three adjectives, three examples, three benefits in every sentence. "Fast, reliable, and secure."
- Fix: Sometimes use two. Sometimes four. Vary it.

**11. Elegant Variation / Synonym Cycling** — AI's repetition penalty creates unnatural synonym chains.
- Tells: "the platform... the tool... the solution... the service" all referring to the same thing in consecutive sentences.
- Fix: Humans repeat words. Repeat the actual name. "Slack... Slack... it... Slack."

**12. False Ranges** — AI creates "from X to Y" constructions where X and Y aren't on a meaningful scale.
- Tells: "from beginners to experts", "from small businesses to enterprises", "from casual users to power users"
- Fix: Be specific about who. Name the actual segment.

---

## Style Patterns

**13. Em Dash Overuse** — AI uses em dashes as a universal connector.
- Tells: 3+ em dashes per paragraph. Em dash replacing commas, colons, and parentheses.
- Fix: Use commas, colons, parentheses, or periods. Reserve em dashes for genuine interruptions.
- NOTE: Project may ban em dashes entirely (check CLAUDE.md).

**14. Boldface Overuse** — AI bolds key terms as if writing study notes.
- Tells: 5+ bold phrases per section. Every paragraph has a bolded term.
- Fix: Bold only what truly needs emphasis. Most text should be unformatted.

**15. Inline-Header Vertical Lists** — AI creates lists with bolded pseudo-headers.
- Tells: "**Speed**: Our platform...", "**Security**: We implement...", "**Support**: Our team..."
- Fix: Use proper headings for sections, or write prose. The inline-bold-list is a strong AI tell.

**16. Consistent Title Case** — AI title-cases all headings identically.
- Tells: Every H2/H3 is Title Case with no variation.
- Fix: Mix. Some headings are questions. Some are sentence case. Some are provocative fragments.

**17. Emoji Decoration** — AI uses emojis as bullet markers or section decorators.
- Tells: Every section has a leading emoji. Every list item has an emoji. Emoji in headings.
- Fix: Zero emojis in professional content. Sparingly in social (max 0-3 per post, line-start only).

---

## Communication Patterns

**18. Collaborative Artifacts** — AI includes conversational leftovers.
- Tells: "I hope this helps!", "Would you like me to...", "Let me know if you need..."
- Fix: Delete. Published content has no conversation with the reader's AI assistant.

**19. Knowledge-Cutoff Disclaimers** — AI hedges with temporal caveats.
- Tells: "As of my last update", "As of [date], this may have changed"
- Fix: State facts with confidence. Add a "Last verified: [date]" footer if needed.

**20. Sycophantic Tone** — AI validates the reader excessively.
- Tells: "Great question!", "You're absolutely right!", "That's an excellent point!"
- Fix: Delete. Start with the answer, not the praise.

---

## Filler & Hedging Patterns

**21. Filler Phrases** — AI pads sentences with unnecessary lead-ins.
- Tells: "In order to" (use "to"), "Due to the fact that" (use "because"), "It is important to note that" (just say it), "At the end of the day" (delete), "In today's digital age" (delete)
- Fix: Delete the filler. Start with the substance.

**22. Excessive Hedging** — AI stacks qualifiers.
- Tells: "could potentially possibly", "might be somewhat beneficial", "arguably one of the more significant"
- Fix: Commit. "This works." or "This doesn't work." Hedge only when genuinely uncertain.

**23. Generic Positive Conclusions** — AI wraps up with empty optimism.
- Tells: "The future looks bright", "As we continue to evolve", "With the right approach, anything is possible"
- Fix: End with a specific recommendation, a concrete next step, or a provocative question. Never with empty hope.

**24. Symmetrical Structure** — AI produces unnaturally balanced content.
- Tells: Every section is the same length. Every pros list has the same count as the cons list. Every paragraph has 3-4 sentences.
- Fix: Let content length match content importance. Short sections for simple points. Long sections for complex ones. Let some mess in - perfect structure feels algorithmic.

---

## The Meta-Rule: Personality and Soul

Removing AI patterns is necessary but not sufficient. Sterile, voiceless writing is just as detectable as slop - it's the other side of the same coin.

After cleaning:
- **Have opinions.** Say "I think" when you think something.
- **Be specific.** Replace any remaining abstract nouns with concrete details from your research.
- **Vary rhythm.** A 3-word sentence. Then a 25-word one that builds and qualifies and circles back. Then medium.
- **Acknowledge complexity.** "This is messier than it looks" is more human than clean taxonomies.
- **Let some mess in.** A mid-thought correction, a caveat, a "well, actually" - these are human signals.
