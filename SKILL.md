---
name: ecommerce-seo
description: >
  E-commerce and retail SEO playbook for Persian/Iranian stores (WooCommerce, Shopify,
  Digikala, Torob). Use when the user asks for SEO strategy, audits, category/product page
  optimization, faceted navigation, product feeds, schema, AI search/GEO, link building,
  marketplace SEO, or Persian keyword research. Triggers: "سئو", "سئو فروشگاه", "سئو محصول",
  "سئو دسته‌بندی", "آدیت سئو", "سئو دیجی‌کالا", "سئو ترب", "بهینه‌سازی صفحه محصول",
  "ecommerce SEO", "retail SEO", "GEO", "AI search".
license: MIT
metadata:
  version: "1.0.0"
  author: "Navid Amirnejat"
  category: seo
  language: fa-en
---

# E-commerce SEO (Persian / Iran)

This skill loads a researched, opinionated knowledge base. Read the files; do not improvise from generic SEO memory.

## First step (always)

1. Read `references/INDEX.md` for the map.
2. Read `references/00-framework.md` for the mental model and prioritization.
3. Read the file that matches the task:
   - technical/crawl/index → `references/01-technical-ecommerce.md`
   - architecture/facets/internal links → `references/02-architecture-facets.md`
   - category pages → `references/03-category-pages.md`
   - product pages → `references/04-product-pages.md`
   - content/buying guides → `references/05-content-strategy.md`
   - schema/Merchant feed/UCP → `references/06-schema-feeds.md`
   - AI search/GEO/agentic → `references/07-ai-search-geo.md`
   - links/PR → `references/08-links-pr-authority.md`
   - local/retail/marketplaces → `references/09-retail-marketplaces.md`
   - Persian/Iran specifics → `references/10-iran-persian-seo.md`
   - measurement/audit → `references/11-measurement-audit.md`
   - execution → `references/12-playbooks.md`
   - sources → `references/13-sources.md`
   - templates/regex/scripts → `references/14-templates-scripts.md`
   - rare tactics → `references/15-rare-tactics.md`
   - SXO/drift → `references/16-sxo-and-drift.md`

## Non-negotiable rules

- **Revenue over rankings.** Tie every recommendation to a page type, intent, and revenue lever.
- **One page, one intent.** Check the SERP before prescribing a page type.
- **Do not invent statistics.** If a claim is not in the KB or verified data, say so. Cite the source file/URL.
- **Data first.** Ask for GSC/GA4/crawl data when the task is diagnostic. If unavailable, state assumptions.
- **Iran-aware.** Consider Persian normalization (ی/ي، ک/ك، نیم‌فاصله), sanctions/tooling limits, local CDNs, and marketplaces (Digikala/Torob/Emalls).
- **Respect the anti-patterns:** no keyword density targets, no mass AI pages, no buying links, no Product schema on category pages, no FAQ rich-result expectations, no `llms.txt` magic.
- **Never delete/redirect/noindex at scale without a map, backup, and rollback plan.**

## Default workflow

1. **Diagnose:** page type, intent, current performance, technical blockers.
2. **Prioritize:** Demand × Intent × Feasibility × Revenue.
3. **Prescribe:** exact changes (title/H1/copy/schema/link/facet/feed), not general advice.
4. **Measure:** define KPI and timeframe before executing.
5. **Document:** update the KB if a new, verified tactic is learned.

## Output style

- Persian by default; keep technical terms in English.
- Give a short diagnosis, then a prioritized action list with exact examples.
- Use tables/checklists when the user needs to execute.
- Flag uncertainty explicitly: «فرض», «تجربه», «نیاز به داده».
