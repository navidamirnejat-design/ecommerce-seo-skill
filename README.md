# E-commerce SEO Skill

**A research-backed SEO playbook for Persian/Iranian e-commerce stores — packaged as an agent skill.**

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
![Language](https://img.shields.io/badge/language-English%20%2F%20فارسی-blue)
![Focus](https://img.shields.io/badge/focus-ecommerce%20%7C%20retail%20%7C%20GEO-orange)
![Updated](https://img.shields.io/badge/updated-December%202026-purple)

---

## Why this exists

Most SEO guides are written for content sites. E-commerce is different:

- Category pages, not blog posts, usually capture the money keywords.
- Faceted navigation can create millions of useless URLs.
- Product feeds and structured data must agree with the page.
- In 2026, AI Overviews, AI Mode, and agentic checkout changed the game.
- In Iran, Google competes with Digikala, Torob, and Emalls for product discovery.

This repository turns that into an **operating system**: 17 reference files, checklists, templates, and a `SKILL.md` that an AI agent can load and apply.

It is not a collection of generic tips. Every non-obvious claim is tied to a source, and every recommendation is tied to a page type and a revenue lever.

---

## What's inside

| # | Reference | What it covers |
|---|---|---|
| 00 | `references/00-framework.md` | Mental model, revenue math, prioritization, maturity model |
| 01 | `references/01-technical-ecommerce.md` | Crawl, index, sitemaps, CWV, JS SEO, migrations |
| 02 | `references/02-architecture-facets.md` | Site architecture, faceted navigation, pagination, internal links |
| 03 | `references/03-category-pages.md` | PLP/CLP SEO, content length, titles, schema, merchandising |
| 04 | `references/04-product-pages.md` | PDP SEO, unique copy, images, reviews, variants, OOS |
| 05 | `references/05-content-strategy.md` | Buying guides, comparisons, best-of, programmatic guardrails |
| 06 | `references/06-schema-feeds.md` | Product schema, Merchant Center, ProductGroup, UCP |
| 07 | `references/07-ai-search-geo.md` | AI Overviews, ChatGPT, GEO, AI crawlers, agentic commerce |
| 08 | `references/08-links-pr-authority.md` | E-commerce link building, digital PR, brand mentions |
| 09 | `references/09-retail-marketplaces.md` | Local SEO, Google Business Profile, Digikala, Torob, Emalls |
| 10 | `references/10-iran-persian-seo.md` | Persian normalization, keyword research, Iran-specific constraints |
| 11 | `references/11-measurement-audit.md` | GSC, GA4, SEO KPIs, audits, traffic-drop diagnosis |
| 12 | `references/12-playbooks.md` | 90-day plans, audits, seasonal campaigns, emergency playbooks |
| 13 | `references/13-sources.md` | Source library + video watchlist |
| 14 | `references/14-templates-scripts.md` | Title/meta formulas, schema snippets, regex, Python log analyzer |
| 15 | `references/15-rare-tactics.md` | 30 high-leverage tactics with evidence, execution, warnings |
| 16 | `references/16-sxo-and-drift.md` | SXO page-type fit + SEO drift monitoring |

**~23,000 words. No filler.**

---

## Features

- **Revenue-first framework.** Demand × Intent × Feasibility × Revenue, not “rank #1”.
- **Faceted navigation decision tree.** Which facets to index, canonicalize, noindex, or block — and how to build them.
- **Category-page playbook.** The 30–60 word rule, what to remove, what to add, and why.
- **Product-page playbook.** Title/H1 formulas, unique copy, size guides, reviews, variants, OOS.
- **Structured data + feeds.** Product, Offer, ProductGroup, shipping/returns, Merchant Center titles, `native_commerce`.
- **AI search / GEO.** What Google actually says, what gets cited, AI crawler table, `llms.txt` reality check.
- **Agentic commerce.** UCP, ACP, `/.well-known/ucp`, and the attribution gap.
- **Iran playbook.** Persian normalization, Digikala title structure (official 2025), Torob mechanics, local constraints.
- **Ready-to-use templates.** Title/meta formulas, JSON-LD, GSC regex, Python log analyzer, audit report.
- **SXO + drift.** Detect wrong page type before optimizing; detect regressions after every deploy.
- **Source library.** 30+ primary sources and a video watchlist.
- **Bilingual.** Persian-first content with English technical terms.

---

## Install

### Claude Code

```bash
git clone https://github.com/navidamirnejat-design/ecommerce-seo-skill.git
mkdir -p ~/.claude/skills
cp -R ecommerce-seo-skill ~/.claude/skills/ecommerce-seo
```

Or project-level:

```bash
mkdir -p .claude/skills
cp -R ecommerce-seo-skill .claude/skills/ecommerce-seo
```

### OpenCode

```bash
mkdir -p .opencode/skills
cp -R ecommerce-seo-skill .opencode/skills/ecommerce-seo
```

Or globally:

```bash
mkdir -p ~/.config/opencode/skills
cp -R ecommerce-seo-skill ~/.config/opencode/skills/ecommerce-seo
```

### Cursor / Codex / other agents

Any agent that supports `SKILL.md`-style skills can load this repo. If yours does not:

1. Paste `SKILL.md` into the agent's system prompt or project rules.
2. Keep the `references/` folder in the project.
3. Tell the agent to read the matching reference before answering.

### Manual use

Read `references/INDEX.md`, then the file for your task. The checklists in `references/12-playbooks.md` are designed to be executed, not just read.

---

## Usage examples

Once installed, ask your agent:

```text
Audit my WooCommerce store's category pages. Start with the 10 highest-revenue categories.
```

```text
We sell women's blouses in Iran. Build a category-page brief for "shomiz zananeh",
including title, meta, H1, 30–60 word intro, FAQ, internal links, and schema.
```

```text
Our faceted navigation creates thousands of URLs. Give me a decision tree for which
facets to index, canonicalize, noindex, or block — and a WooCommerce implementation plan.
```

```text
Write a product-page template for a clothing store: title, H1, description structure,
size guide, reviews, FAQ, Product/Offer schema, and AI-extractability rules.
```

```text
Create a 90-day SEO roadmap for an Iranian apparel store with a limited budget.
Prioritize by revenue, not traffic.
```

```text
Optimize Digikala product titles for women's blouses using the official 2025 structure.
```

```text
Run a GEO audit: which prompts would ChatGPT/Google AI Mode use for our category,
and what should we publish to get cited?
```

The skill will push back if you ask for outdated tactics (keyword density, FAQ rich results, `llms.txt` magic, buying links).

---

## Design principles

1. **Category pages are the revenue engine; product pages are the conversion engine.**
2. **One page, one intent.** Check the SERP before choosing a page type.
3. **Content must move the purchase decision**, not hit a word count.
4. **Build facets for users, control them for crawlers.**
5. **Feed and page must tell the same story.**
6. **In 2026, your own page is not enough.** Reddit, YouTube, roundups, and brand mentions shape AI answers.
7. **Every technical change on a store is a revenue risk.** Map, backup, rollback.
8. **Measure non-brand organic revenue**, not brand clicks.
9. **Test Persian with Persian queries**, not translated English.
10. **Test every tactic on your own data.** This is a map, not a law.

---

## Repository structure

```text
ecommerce-seo-skill/
├── SKILL.md                  # The agent skill (portable)
├── README.md                 # This file
├── LICENSE                   # MIT
├── CHANGELOG.md
├── CONTRIBUTING.md
├── docs/
│   ├── features.md           # Detailed feature guide
│   ├── installation.md       # Platform-specific install
│   ├── research.md           # Methodology + source notes
│   └── fa-guide.md           # Full Persian guide
└── references/
    ├── INDEX.md              # Map of the knowledge base
    ├── 00-framework.md
    ├── ...
    └── 16-sxo-and-drift.md
```

---

## Research & sources

Built from primary documentation and practitioner sources, including:

- **Google Search Central** — e-commerce docs, URL structure, pagination, product/variants, merchant listings, AI features, helpful content, reviews.
- **Google Merchant Center** — product data specification, titles, free listings.
- **OpenAI** — Instant Checkout / Agentic Commerce Protocol.
- **Ahrefs** — e-commerce SEO, category pages, product pages, faceted navigation, link building.
- **Semrush** — e-commerce SEO 2026, e-commerce AI SEO, Universal Commerce Protocol, AI visibility study.
- **Search Engine Journal / Search Engine Land** — technical SEO, product-page do's/don'ts, AI shopping.
- **NN/g, Baymard** — product-page UX research.
- **MihanWP, Digikala Seller Academy, Torob, Zhaket, RTL-Theme** — Persian/Iran market specifics.
- **AgriciDaniel/claude-seo** (MIT) — inspiration for the SXO and SEO-drift framing.

See `references/13-sources.md` for the full list with URLs and what each source contributed.

---

## Disclaimer

- Not affiliated with Google, OpenAI, Digikala, Torob, or any mentioned vendor.
- Examples use fictional brands and `example.com`. No real client data is included.
- SEO results vary. The templates are starting points, not guarantees.
- Google's documentation and AI products change frequently; verify critical details against current official docs before shipping.

---

## Contributing

Issues and pull requests are welcome.

- Add a source for every non-obvious claim.
- Do not include client names, personal data, or private URLs.
- Keep examples generic (`example.com`, `YourStore`).
- Prefer specific, executable tactics over general advice.
- Update `references/13-sources.md` when adding a new source.

See `CONTRIBUTING.md` for details.

---

## License

MIT — see [LICENSE](LICENSE).

---

## فارسی

**یک اسکیل سئوی فروشگاهی برای فروشگاه‌های فارسی‌زبان، به‌خصوص ووکامرس و بازار ایران.**

این مخزن شامل ۱۷ فایل مرجع (حدود ۲۳٬۰۰۰ کلمه)، چک‌لیست‌های اجرایی، قالب عنوان/متا/اسکیما، اسکریپت تحلیل لاگ، و یک `SKILL.md` است که ایجنت‌های هوش مصنوعی می‌توانند آن را بارگذاری و اجرا کنند.

**راهنمای کامل فارسی:** [`docs/fa-guide.md`](docs/fa-guide.md)

**چه چیزی را پوشش می‌دهد؟**
- سئوی فنی فروشگاه (کراول، ایندکس، فیلتر، صفحه‌بندی، CWV، مهاجرت)
- سئوی صفحه دسته و محصول (با قالب‌های آماده)
- اسکیما، فید Merchant Center و Agentic Commerce (UCP/ACP)
- AI Search و GEO (AI Overviews، ChatGPT، ریدیت/یوتیوب، citation)
- سئوی محلی، دیجی‌کالا، ترب، ایمالز
- سئوی فارسی (نیم‌فاصله، ی/ي، ک/ك، تحقیق کلمات کلیدی)
- اندازه‌گیری، آدیت، تشخیص افت ترافیک
- SXO و پایش رگرسیون سئو (SEO Drift)
- ۳۰ تکنیک ناب با شاهد و هشدار

**نصب سریع (Claude Code / OpenCode):**

```bash
git clone https://github.com/navidamirnejat-design/ecommerce-seo-skill.git
mkdir -p ~/.claude/skills
cp -R ecommerce-seo-skill ~/.claude/skills/ecommerce-seo
```

برای OpenCode:

```bash
mkdir -p .opencode/skills
cp -R ecommerce-seo-skill .opencode/skills/ecommerce-seo
```

**نمونه استفاده:**

```text
سئوی ۱۰ دسته‌ی پرفروش فروشگاهم را آدیت کن و برای هر کدام title، متا، H1،
۳۰–۶۰ کلمه توضیح، FAQ و لینک داخلی پیشنهاد بده.
```

```text
فیلترهای فروشگاه من هزاران URL می‌سازند. یک درخت تصمیم بده کدام‌ها ایندکس شوند،
کدام canonical شوند، کدام noindex و کدام بلاک شوند؛ همراه با پیاده‌سازی ووکامرس.
```

**لایسنس:** MIT. استفاده‌ی تجاری آزاد است؛ لطفاً منبع را ذکر کنید.
