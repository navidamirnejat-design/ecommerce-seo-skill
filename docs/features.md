# Features & Guide

This document explains what the skill does, who it is for, and how to get the most out of it.

---

## Who it is for

- **Store owners** on WooCommerce, Shopify, or custom platforms who want a prioritized SEO plan.
- **SEO consultants** who need a repeatable audit and execution system for e-commerce clients.
- **Content teams** who need to write category/product pages that rank and convert.
- **Developers** who need to implement facets, schema, feeds, and redirects correctly.
- **Persian/Iranian teams** who need local nuances that global guides miss.

---

## What problems it solves

| Problem | Where the skill helps |
|---|---|
| “Our category pages don’t rank.” | `03-category-pages.md`, `15-rare-tactics.md` |
| “Our filters create thousands of URLs.” | `02-architecture-facets.md`, `01-technical-ecommerce.md` |
| “Product pages get traffic but don’t convert.” | `04-product-pages.md`, `16-sxo-and-drift.md` |
| “Our feed and site disagree.” | `06-schema-feeds.md` |
| “AI answers mention competitors, not us.” | `07-ai-search-geo.md` |
| “We don’t know which Digikala/Torob levers matter.” | `09-retail-marketplaces.md` |
| “Persian keywords behave differently.” | `10-iran-persian-seo.md` |
| “Traffic dropped and we don’t know why.” | `11-measurement-audit.md` |
| “We need a 90-day plan.” | `12-playbooks.md` |
| “We need templates, not theory.” | `14-templates-scripts.md` |

---

## Core capabilities

### 1. Strategy & prioritization
- Revenue-first prioritization (Demand × Intent × Feasibility × Revenue).
- Maturity model from “absent” to “agentic”.
- KPI tree: impressions → clicks → sessions → CVR → AOV → revenue.
- Anti-patterns that waste budget.

### 2. Technical e-commerce SEO
- Crawl → render → index → serve model.
- Index bloat detection and crawl budget triage.
- Faceted navigation decision tree.
- Pagination, canonical, noindex, robots.txt tradeoffs.
- JavaScript SEO and SSR requirements.
- Core Web Vitals thresholds and store-specific fixes.
- Migration/launch checklists.

### 3. Category pages (PLP/CLP)
- SERP intent validation before choosing page type.
- Title/meta/H1 formulas.
- The 30–60 word intro rule and why 800-word blocks backfire.
- FAQ, buying guides, internal links, schema.
- Merchandising and product-card information.
- Seasonal and thin-category handling.

### 4. Product pages (PDP)
- Title/H1/description templates.
- Unique copy vs manufacturer copy.
- Size guides, fit content, images, video, reviews, Q&A.
- Variant strategy and ProductGroup schema.
- Out-of-stock/discontinued decision tree.
- AI-extractability rules (HTML tables, BLUF, self-contained passages).

### 5. Content strategy
- Buying guides, comparisons, best-of lists.
- Topical clusters and internal linking.
- Programmatic content guardrails and scaled-content-abuse risk.
- E-E-A-T for stores.
- Seasonal calendars for Iran.

### 6. Schema & feeds
- Product vs Product snippet vs Merchant listing.
- Product/Offer/ProductGroup/Breadcrumb/Organization.
- Shipping and return policies.
- Merchant Center title/description/image/GTIN/availability rules.
- Feed-site consistency.
- UCP `native_commerce` and `/.well-known/ucp`.

### 7. AI search / GEO
- How AI Overviews, AI Mode, ChatGPT, and Perplexity retrieve and cite.
- What actually gets cited (third-party consensus, data, quotes).
- AI crawler table and access policy.
- `llms.txt` reality check.
- Measurement and attribution gaps.

### 8. Links & authority
- Product feedback, unlinked mentions, digital PR, data studies.
- Best-of lists and affiliate/comparison sites.
- What not to do (buying links, PBNs, spam).
- Brand mentions for AI.

### 9. Retail, local & marketplaces
- Google Business Profile, local inventory, store locator.
- Digikala title structure and attributes.
- Torob crawl, eNamad, pricing, categorization.
- Emalls/Basalam notes.
- Multi-channel pricing and brand protection.

### 10. Persian & Iran
- ی/ي, ک/ك, نیم‌فاصله, transliteration, slang.
- Persian keyword research process.
- Title/meta length in characters/pixels.
- CDN, hosting, sanctions, GSC access.
- AI in Persian.

### 11. Measurement & audit
- GSC segments and regex.
- GA4 e-commerce events.
- Monthly audit checklist.
- Traffic-drop decision tree.
- Reporting template and forecasting.

### 12. Playbooks
- 90-day new store plan.
- Full audit.
- Category/product optimization.
- Facet cleanup.
- Out-of-stock handling.
- Seasonal campaign.
- AI visibility sprint.
- Digikala/Torob optimization.
- Emergency traffic drop.

### 13. Rare tactics
30 specific tactics with evidence, execution steps, and warnings. Examples:
- Remove 800-word category blocks.
- AJAX facets without `<a href>`.
- Real subcategories from facet demand.
- Product URLs independent of category.
- Review pagination with self-canonical.
- 410 vs 301 for discontinued products.
- Sitemap `lastmod` without `changefreq`.
- Merchant feed + schema cross-validation.
- UCP manifest.
- AI crawler access checks.
- BLUF + HTML tables.
- Product feedback link building.
- Digikala attribute-driven titles.
- Persian normalization tests.

### 14. SXO & drift
- SERP page-type consensus and mismatch severity.
- 7-dimension SXO gap score.
- Persona scoring (relevance/clarity/trust/action).
- SEO drift baseline/diff after deploys.
- Snapshot script and comparison rules.

---

## How to use it in a real project

### Week 1 — Diagnose
1. Read `00-framework.md`.
2. Collect GSC/GA4/crawl data.
3. Run the audit checklist in `12-playbooks.md`.
4. Identify the top 10 revenue pages and their intents.

### Week 2 — Fix the foundation
1. Fix crawl/index/canonical/robots issues.
2. Clean up facets.
3. Fix schema/feed mismatches.
4. Fix CWV on money pages.

### Week 3–4 — Optimize pages
1. Rewrite the top 10 category pages.
2. Rewrite the top 10 product pages.
3. Add internal links.
4. Add reviews/size guides/FAQ.

### Month 2 — Content & authority
1. Publish 3 buying guides/comparisons.
2. Build 1 data study.
3. Pitch 5 best-of lists.
4. Start AI visibility tracking.

### Month 3 — Measure & iterate
1. Compare non-brand organic revenue.
2. Refresh underperformers.
3. Double down on what worked.
4. Plan the next season.

---

## Limitations

- **No live data.** The skill cannot access your GSC/GA4 unless you provide exports or connect tools.
- **No automatic crawling.** Use Screaming Frog/Sitebulb or your own scripts.
- **No guaranteed rankings.** SEO depends on competition, authority, product, price, and execution.
- **Vendor docs change.** Verify critical details (schema, feeds, AI crawlers) against current official docs.
- **Video content is a watchlist**, not a transcript. The research is article/document-based.

---

## Design choices

- **Persian-first** because the primary audience is Iranian stores.
- **E-commerce-only** to avoid generic SEO filler.
- **Source-backed** so you can verify claims.
- **Opinionated** because “it depends” is not a playbook.
- **Executable** because checklists beat essays.

---

## Extending the skill

Add a new reference file when you learn something verified and reusable:

1. Create `references/17-your-topic.md`.
2. Add it to `references/INDEX.md`.
3. Add it to `SKILL.md`’s “First step” list.
4. Add sources to `references/13-sources.md`.
5. Update `CHANGELOG.md`.

Keep examples generic. No client names.
