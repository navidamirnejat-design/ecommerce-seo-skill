# ۱۴ — قالب‌ها، اسکریپت‌ها و فرمول‌ها

> این فایل را در پروژه‌ها کپی/استفاده کن. مقادیر نمونه را با داده‌ی واقعی جایگزین کن.

---

## ۱. قالب عنوان و متا

### ۱.۱. دسته
```
title: [کلمه اصلی] | [تنوع/مزیت] | [برند]
meta: [چه چیزی] + [برای چه کسی/موقعیت] + [مزیت خرید] + [CTA نرم]
H1: [کلمه اصلی]
```

### ۱.۲. محصول
```
title: [نام محصول] + [ویژگی متمایز] + [برند]
meta: [نام محصول] + [جنس/ویژگی] + [مناسب چه کسی] + [ارسال/مرجوعی]
H1: [نام کامل محصول]
```

### ۱.۳. مقاله
```
title: [کلمه اصلی] + [فایده/عدد] | [برند]
meta: [چه چیزی یاد می‌گیری] + [برای چه کسی] + [CTA]
H1: [کلمه اصلی + فایده]
```

### ۱.۴. فرمول فید Merchant
```
[برند] + [محصول] + [ویژگی کلیدی] + [سایز/رنگ] 
حداکثر ۱۵۰ کاراکتر؛ ۷۰–۱۰۰ کاراکتر توصیه‌شده.
بدون ALL CAPS، بدون «حراج»، بدون ایموجی.
```

---

## ۲. اسکیما (حداقلی)

### ۲.۱. Product + Offer
```json
{
  "@context": "https://schema.org/",
  "@type": "Product",
  "name": "{{name}}",
  "image": ["{{image}}"],
  "description": "{{description}}",
  "sku": "{{sku}}",
  "brand": {"@type": "Brand", "name": "{{brand}}"},
  "offers": {
    "@type": "Offer",
    "url": "{{url}}",
    "priceCurrency": "IRR",
    "price": "{{price}}",
    "availability": "https://schema.org/InStock",
    "itemCondition": "https://schema.org/NewCondition"
  }
}
```

### ۲.۲. Breadcrumb
```json
{
  "@context": "https://schema.org/",
  "@type": "BreadcrumbList",
  "itemListElement": [
    {"@type":"ListItem","position":1,"name":"خانه","item":"{{home}}"},
    {"@type":"ListItem","position":2,"name":"{{category}}","item":"{{categoryUrl}}"},
    {"@type":"ListItem","position":3,"name":"{{product}}","item":"{{productUrl}}"}
  ]
}
```

### ۲.۳. Organization
```json
{
  "@context": "https://schema.org/",
  "@type": "Organization",
  "name": "{{brand}}",
  "url": "{{site}}",
  "logo": "{{logo}}",
  "sameAs": [
    "{{instagram}}",
    "{{telegram}}",
    "{{linkedin}}"
  ],
  "contactPoint": {
    "@type": "ContactPoint",
    "telephone": "{{phone}}",
    "contactType": "customer service",
    "areaServed": "IR",
    "availableLanguage": "fa"
  }
}
```

### ۲.۴. ProductGroup (واریانت)
```json
{
  "@context": "https://schema.org/",
  "@type": "ProductGroup",
  "name": "{{groupName}}",
  "productGroupID": "{{groupID}}",
  "brand": {"@type": "Brand", "name": "{{brand}}"},
  "variesBy": ["https://schema.org/size", "https://schema.org/color"],
  "hasVariant": [
    {
      "@type": "Product",
      "sku": "{{sku}}",
      "name": "{{variantName}}",
      "size": "{{size}}",
      "color": "{{color}}",
      "image": "{{image}}",
      "offers": {
        "@type": "Offer",
        "url": "{{variantUrl}}",
        "price": "{{price}}",
        "priceCurrency": "IRR",
        "availability": "https://schema.org/InStock"
      }
    }
  ]
}
```

---

## ۳. Regexهای GSC

### ۳.۱. برند
```
فروشگاه شما|yourbrand|your brand
```

### ۳.۲. غیربرند
- فیلتر: Query **does not match** regex برند.

### ۳.۳. محصول
```
^https://example\.com/(p|product)/
```

### ۳.۴. دسته
```
/product-category/|/category/
```

### ۳.۵. بلاگ
```
/blog/
```

### ۳.۶. فارسی
```
[آ-ی]
```

### ۳.۷. Striking distance
- Position: 4–15
- Impressions: > 100
- CTR: < 2%

---

## ۴. Screaming Frog: استخراج محصول

### ۴.۱. Custom Extraction (XPath)
- H1: `//h1`
- قیمت: `//*[contains(@class,"price")]`
- SKU: `//*[contains(@class,"sku")]`
- موجودی: `//*[contains(@class,"stock")]`
- Breadcrumb: `//*[contains(@class,"breadcrumb")]`

### ۴.۲. Regex قیمت
```
[0-9,۰-۹]{3,}
```

### ۴.۳. فیلتر URLهای بی‌ارزش
```
.*(\?|&)(orderby|filter|sort|color|size|price)=.*
```

---

## ۵. اسکریپت تحلیل لاگ (Python)

```python
#!/usr/bin/env python3
"""
تحلیل ساده لاگ دسترسی برای Googlebot.
usage: python analyze_log.py access.log
"""
import re
import sys
from collections import Counter, defaultdict

LOG_RE = re.compile(
    r'(?P<ip>\S+) \S+ \S+ \[(?P<time>[^\]]+)\] '
    r'"(?P<method>\S+) (?P<path>\S+) [^"]*" '
    r'(?P<status>\d{3}) (?P<bytes>\S+)'
)

def is_googlebot(ua):
    return "Googlebot" in ua

def main(path):
    total = 0
    google = 0
    status = Counter()
    paths = Counter()
    by_type = defaultdict(int)

    with open(path, "r", encoding="utf-8", errors="ignore") as f:
        for line in f:
            m = LOG_RE.match(line)
            if not m:
                continue
            total += 1
            status[m.group("status")] += 1

            # user-agent is after the quoted request; simple check
            if "Googlebot" in line:
                google += 1
                p = m.group("path").split("?")[0]
                paths[p] += 1
                if "/p/" in p or "/product/" in p:
                    by_type["product"] += 1
                elif "/category/" in p or "/product-category/" in p:
                    by_type["category"] += 1
                elif "/blog/" in p:
                    by_type["blog"] += 1
                elif "?" in m.group("path"):
                    by_type["parameter"] += 1
                else:
                    by_type["other"] += 1

    print(f"total lines: {total}")
    print(f"googlebot hits: {google} ({google/max(total,1):.1%})")
    print("status:", status.most_common(10))
    print("googlebot by type:", dict(by_type))
    print("top googlebot paths:")
    for p, c in paths.most_common(20):
        print(f"  {c:6d}  {p}")

if __name__ == "__main__":
    main(sys.argv[1])
```

**نکته:** فرمت لاگ سرورها متفاوت است؛ regex را با نمونه‌ی خودت تست کن.

---

## ۶. نقشه‌ی ریدایرکت (CSV)

```csv
old_url,new_url,status,note
https://example.com/old-product,https://example.com/p/new-product,301,محصول جایگزین
https://example.com/old-category,https://example.com/product-category/new,301,ادغام دسته
```

**قواعد:**
- ۱:۱، نه همه به homepage.
- ۳۰۱ برای دائمی.
- بدون زنجیره.
- بعد از لانچ، ۴۰۴ها را چک کن.

---

## ۷. بریف محتوا

```md
# بریف: [عنوان]

## هدف
- کلمه اصلی:
- نیت:
- صفحه هدف:
- CTA:

## مخاطب
- چه کسی:
- چه سؤالی:
- چه مانعی:

## ساختار
- H1:
- BLUF (۲–۳ خط):
- H2ها:
- FAQ:
- محصولات پیشنهادی:

## سئو
- کلمه‌های فرعی:
- لینک داخلی:
- منابع:
- اسکیما:

## کیفیت
- تجربه‌ی دست‌اول:
- عکس/ویدیو:
- نویسنده/بازبین:
```

---

## ۸. گزارش آدیت (قالب)

```md
# آدیت سئو — [دامنه] — [تاریخ]

## خلاصه مدیریتی
- ۳ نکته

## اعداد کلیدی
- کلیک/نمایش/CTR/رتبه
- درآمد ارگانیک
- CVR

## مشکلات بحرانی (Top 5)
| # | مشکل | اثر | راه‌حل | اولویت |

## فرصت‌های سریع (Top 10)
| # | صفحه | کلمه | اقدام |

## برنامه ۳۰/۶۰/۹۰
...

## ریسک‌ها
...
```

---

## ۹. پایش پرامپت‌های AI (CSV)

```csv
date,platform,prompt,brand_mentioned,link_cited,competitors,cited_sources,notes
2026-12-11,ChatGPT,"بهترین شومیز مجلسی زیر ۵۰۰ هزار",,,,,
2026-12-11,Google AI Mode,"شومیز برای قد کوتاه",,,,,
2026-12-11,Perplexity,"بهترین فروشگاه شومیز زنانه",,,,,
```

---

## ۱۰. گزارش هفتگی (قالب کوتاه)

```md
# هفته [تاریخ]

## خوب
- ...

## بد
- ...

## اقدامات
- ...

## هفته بعد
- ۱.
- ۲.
- ۳.
```

---

## ۱۱. چک‌لیست پیش از انتشار صفحه

- [ ] title/meta/H1
- [ ] محتوا/BLUF/FAQ
- [ ] تصاویر/alt/حجم
- [ ] لینک داخلی/خارجی
- [ ] اسکیما
- [ ] canonical
- [ ] ایندکس
- [ ] موبایل
- [ ] سرعت
- [ ] CTA
- [ ] اندازه‌گیری (event)

---

## ۱۲. دستورهای سریع

### ۱۲.۱. بررسی ایندکس یک URL
```
GSC → URL Inspection → Enter URL → Test live URL → View crawled page
```

### ۱۲.۲. بررسی اسکیما
```
https://search.google.com/test/rich-results
https://validator.schema.org/
```

### ۱۲.۳. بررسی سرعت
```
https://pagespeed.web.dev/
```

### ۱۲.۴. بررسی robots
```
https://www.google.com/robots.txt
https://example.com/robots.txt
```

### ۱۲.۵. بررسی فید
```
Merchant Center → Products → Needs attention
```
