# Research Notes & Methodology

This document explains how the knowledge base was built, what was verified, and what remains uncertain.

---

## Goal

Build an e-commerce SEO playbook that is:

1. **Specific** enough to execute on a real store.
2. **Current** for December 2026.
3. **Relevant** to Persian/Iranian stores.
4. **Honest** about what is verified vs practitioner experience.

---

## Method

### 1. Start with primary sources
- Google Search Central e-commerce documentation.
- Google Merchant Center product data specification.
- Google AI features documentation.
- OpenAI Agentic Commerce Protocol announcement.
- Official Digikala Seller Academy and Torob seller pages.

### 2. Cross-check with tool vendors
- Ahrefs (category pages, product pages, faceted navigation, link building).
- Semrush (e-commerce SEO 2026, e-commerce AI SEO, UCP, AI visibility study).
- Screaming Frog / Onely (technical SEO).

### 3. Add practitioner/agency sources
- Search Engine Journal, Search Engine Land.
- NN/g and Baymard for product-page UX.
- Sam Underwood / Builtvisible for faceted navigation.

### 4. Localize for Iran
- MihanWP, RTL-Theme, Zhaket, Seoiran.
- Digikala Seller Academy title structure (2025).
- Torob seller flow.

### 5. Learn from open-source SEO skills
- `AgriciDaniel/claude-seo` (MIT): SXO framework and SEO drift monitoring.
- `Illyism/seo-skills`, `zubair-trabzada/geo-seo-claude`: structure and guardrail ideas.

### 6. Separate facts from heuristics
- **Fact:** a documented Google rule or official spec.
- **Evidence:** a study/case with numbers (e.g., Ahrefs category-page case).
- **Practice:** industry experience, labeled as such.
- **Opinion:** the author’s recommendation, labeled as such.

---

## Source quality tiers

| Tier | Examples | Use |
|---|---|---|
| A — Official | Google, OpenAI, Digikala, Torob | Rules/specs |
| B — Tool vendors | Ahrefs, Semrush, Moz, Screaming Frog, Onely | Data/experience |
| C — Trade media | SEJ, SEL, Practical Ecommerce | Synthesis/interviews |
| D — Consultants | Sam Underwood, Aleyda, Builtvisible | Practical nuance |
| E — Local blogs | MihanWP, RTL-Theme, Zhaket | Localization |
| F — Videos | YouTube, webinars | Inspiration |

Decisions should rest on A + B + your own data. E and F are for context.

---

## What was verified

- Google’s e-commerce site structure, URL, pagination, and product structured data rules.
- Product vs merchant listing markup.
- ProductGroup/variesBy for variants.
- Merchant Center title limits (1–150 characters) and product data fields.
- Google’s statement that AI features require no additional technical optimization.
- AI crawler user-agents (Google, OpenAI, Anthropic, Perplexity, Apple, Meta).
- OpenAI ACP / Instant Checkout basics.
- Semrush UCP 2026 details (launch, March 2026 update, `native_commerce`, `/.well-known/ucp`).
- Digikala’s official title structure for women’s blouses (2025).
- Torob’s seller flow (eNamad, automatic crawl, no commission, CPC ads).

---

## What is practitioner experience (labeled)

- Exact word counts for category/product content.
- “30–60 words above the fold” as a default.
- Facet combinations that usually have search demand.
- Digikala ranking factors beyond what is public.
- Persian normalization behavior in Google (varies; test).
- The 40% unique-content threshold for programmatic pages.
- The 100/500 page programmatic guardrails.

These are starting points, not laws.

---

## What was not covered

- **Video transcripts.** YouTube was not reachable from the research environment. `references/13-sources.md` includes a watchlist instead.
- **Live tool data.** No Ahrefs/Semrush API access; no client GSC/GA4 data.
- **Marketplace internals.** Digikala/Torob ranking algorithms are not fully public.
- **International/hreflang.** Out of scope for a single-market Persian store.
- **Paid ads.** Out of scope.

---

## Known uncertainties

- AI citation behavior changes monthly. Treat the AI chapter as a snapshot, not a permanent model.
- Google’s AI features and Merchant Center policies evolve. Re-check before shipping.
- Persian search volumes in global tools are often underreported. Use relative demand and SERP analysis.
- “Best” content length is contextual. Test on your own pages.

---

## Update cadence

Recommended:

- **Monthly:** AI search section, crawler table, Merchant Center changes.
- **Quarterly:** Google documentation, schema deprecations, platform changes.
- **Seasonally:** Iran calendar, marketplace rules, product categories.
- **After every project:** add verified tactics and remove what failed.

---

## How to challenge a claim

If something in this repo feels wrong:

1. Check the cited source in `references/13-sources.md`.
2. Test on your own site with a controlled change.
3. Open an issue with data (before/after, dates, page type).
4. If verified, update the reference and changelog.

The goal is not to be right; it is to be useful and correctable.

---

## Acknowledgements

- Google Search Central and Merchant Center teams for public documentation.
- Ahrefs, Semrush, Search Engine Journal, Search Engine Land, NN/g, Baymard.
- MihanWP, Digikala Seller Academy, Torob, Zhaket, RTL-Theme for local context.
- AgriciDaniel/claude-seo (MIT) for the SXO/drift framing.
- The open-source SEO community for sharing checklists and experiments.

---

## License of this research

The text is original synthesis, released under MIT. Facts and quoted material belong to their respective sources; links are provided for verification. No copyrighted article text is reproduced wholesale.
