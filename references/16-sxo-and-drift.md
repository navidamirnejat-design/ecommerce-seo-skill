# ۱۶ — SXO و SEO Drift (دو تکنیک عملیاتی کمترشناخته‌شده)

> این دو، از دل «اسکیل‌های سئو»ی متن‌باز (Claude SEO) بیرون آمدند و در عمل خیلی کاربردی‌اند:
> SXO = «آیا اصلاً صفحه‌ی درستی برای این کلمه ساخته‌ایم؟»
> Drift = «آیا دیپلوی/تغییر امروز، سئوی دیروز را خراب کرد؟»

---

## بخش A — SXO (Search Experience Optimization)

### ۱. بینش اصلی
یک صفحه می‌تواند فنی ۹۵/۱۰۰ باشد و رتبه نگیرد، چون **نوع صفحه اشتباه** است.

مثال:
- کلمه: «بهترین شومیز مجلسی»
- SERP: ۸ نتیجه مقاله‌ی مقایسه/لیست، ۲ صفحه‌ی دسته.
- اگر تو با صفحه‌ی محصول رقابت کنی، شکست می‌خوری — حتی با محصول عالی.

**قانون:** قبل از بهینه‌سازی، ببین گوگل چه **نوع صفحه‌ای** را برای این کلمه پاداش می‌دهد.

---

### ۲. تحلیل SERP (SERP Backwards)

برای کلمه‌ی هدف، ۱۰ نتیجه‌ی اول را ثبت کن:

| فیلد | چه چیزی |
|---|---|
| URL/Domain | برند/authority/ناشناس |
| Page type | دسته، محصول، مقاله، مقایسه، ابزار، ویدیو |
| Format | long-form، listicle، how-to، comparison، tool |
| Depth | تعداد کلمه‌ی تقریبی |
| Schema | Product، Article، FAQ (اگر هنوز) |
| Media | ویدیو، image pack، جدول |
| SERP features | Featured snippet، PAA، Ads، Related، Shopping، AI Overview |

### ۳. اجماع SERP (SERP Consensus)
- **> ۶۰٪ یک نوع صفحه** → اجماع قوی؛ باید همان نوع را بسازی.
- **۴۰–۶۰٪** → مختلط؛ می‌توانی با یک نوع بهتر تمایز بدهی.
- **< ۴۰٪** → پراکنده؛ فرصت تمایز (اما ریسک).

### ۴. تشخیص عدم‌تطابق (Mismatch)

| صفحه‌ی تو | SERP انتظار دارد | شدت | اقدام |
|---|---|---|---|
| مقاله | صفحه محصول | بحرانی | صفحه محصول بساز |
| مقاله | مقایسه | بالا | به مقایسه بازطراحی کن |
| محصول | اطلاعاتی | بالا | لایه‌ی آموزشی اضافه کن |
| لندینگ | ابزار/ماشین‌حساب | بالا | ابزار تعاملی بساز |
| خدمت | نتایج محلی | متوسط | سیگنال محلی + اسکیما |
| هم‌نوع | — | منطبق | عمق/UX را بهتر کن |

---

### ۵. امتیاز شکاف SXO (۰–۱۰۰)

| بُعد | چه چیزی مقایسه شود | امتیاز |
|---|---|---|
| Page Type | نوع صفحه vs نوع غالب SERP | ۰–۱۵ |
| Content Depth | کلمه، H2، پوشش موضوع | ۰–۱۵ |
| UX Signals | CTA، above-fold، موبایل | ۰–۱۵ |
| Schema | نوع/کامل بودن | ۰–۱۵ |
| Media | تصویر/ویدیو/تعاملی | ۰–۱۵ |
| Authority | E-E-A-T، نظرات، اعتبار | ۰–۱۵ |
| Freshness | تاریخ/به‌روزبودن | ۰–۱۰ |

**تفسیر:** < ۶۰ = شکاف بزرگ؛ ۶۰–۸۰ = قابل بهبود؛ > ۸۰ = منطبق.

---

### ۶. پرسونا و امتیاز

از SERP ۴–۷ پرسونا بساز (بر اساس PAA/Ads/Related):
```
As a [پرسونا]،
I want to [هدف]،
because [انگیزه]،
but I'm blocked by [مانع].
```

برای هر پرسونا ۴ بُعد (۲۵ امتیاز):
- Relevance: نیاز را جواب می‌دهد؟
- Clarity: در ۱۰ ثانیه جواب را می‌بیند؟
- Trust: سیگنال اعتماد کافی؟
- Action: قدم بعدی واضح؟

**خروجی:** ضعیف‌ترین پرسونا = بزرگ‌ترین فرصت.

---

### ۷. مثال پوشاک (فارسی)

کلمه: «شومیز برای قد کوتاه»

- SERP: مقاله‌های استایل + چند دسته.
- نوع غالب: مقاله (۶۰٪).
- اگر صفحه‌ی دسته داری: SXO mismatch متوسط.
- اقدام: یک مقاله‌ی «شومیز مناسب قد کوتاه: ۷ نکته + ۱۰ مدل» بساز؛ از آن به دسته/محصول لینک بده.
- در مقاله: جدول قد/تنخور، عکس روی مدل، FAQ، محصولات پیشنهادی.
- KPI: کلیک مقاله + کلیک به محصول + assisted conversion.

---

### ۸. چه زمانی SXO؟
- صفحه‌ای که «بهینه است» اما رتبه ندارد.
- صفحه‌ای که رتبه دارد اما CTR/CVR پایین است.
- قبل از ساخت صفحه‌ی جدید.
- بعد از تغییر نیت SERP (مثلاً ورود AI Overview).

---

## بخش B — SEO Drift (پایش رگرسیون)

### ۱. مسئله
تیم فنی قالب را آپدیت می‌کند؛ titleها عوض می‌شوند؛ canonical می‌پرد؛ schema می‌شکند. هیچ‌کس متوجه نمی‌شود تا ترافیک بیفتد.

**SEO Drift = Git برای سئو:** از وضعیت «خوب» snapshot بگیر، بعد از هر دیپلوی diff کن.

---

### ۲. چه چیزی را snapshot کن؟

| عنصر | چرا |
|---|---|
| Title | مهم‌ترین |
| Meta description | CTR |
| Canonical | ایندکس |
| Meta robots | ایندکس |
| H1/H2/H3 | ساختار/محتوا |
| JSON-LD | rich result/فید |
| Open Graph | اشتراک‌گذاری |
| CWV | تجربه |
| Status code | دسترسی |
| HTML hash | تشخیص تغییر کل صفحه |

---

### ۳. قواعد مقایسه (نمونه)

| تغییر | شدت | اقدام |
|---|---|---|
| Title حذف/خالی | بحرانی | فوری برگردان |
| Canonical به URL دیگر | بحرانی | بررسی |
| noindex اضافه شده | بحرانی | فوری |
| Schema حذف/نامعتبر | هشدار | بررسی |
| H1 عوض شده | هشدار | بررسی نیت |
| Meta description حذف | اطلاع | بهبود |
| CWV بدتر | هشدار | بررسی |
| Status 200→404/500 | بحرانی | فوری |

(این‌ها نمونه‌اند؛ قاعده‌های دقیق را با تیم/ابزار خودت تنظیم کن.)

---

### ۴. اجرا بدون ابزار خاص

#### روش A — Screaming Frog
1. قبل از دیپلوی: crawl کامل → export `title/meta/canonical/robots/H1/schema`.
2. بعد از دیپلوی: crawl دوباره.
3. Compare دو CSV (با Python/pandas یا Excel).
4. تغییرات بحرانی را فوری بررسی کن.

#### روش B — اسکریپت ساده
```python
#!/usr/bin/env python3
"""
snapshot.py — ذخیره‌ی عناصر سئوی یک URL
usage: python snapshot.py https://example.com/page > snapshot.json
"""
import json, sys, hashlib, re
import urllib.request

def fetch(url):
    req = urllib.request.Request(url, headers={"User-Agent": "Mozilla/5.0"})
    with urllib.request.urlopen(req, timeout=30) as r:
        return r.status, r.read().decode("utf-8", "ignore")

def grab(pattern, html, flags=re.I|re.S):
    m = re.search(pattern, html, flags)
    return re.sub(r"\s+", " ", m.group(1)).strip() if m else None

def main(url):
    status, html = fetch(url)
    data = {
        "url": url,
        "status": status,
        "title": grab(r"<title[^>]*>(.*?)</title>", html),
        "meta_description": grab(r'<meta[^>]+name=["\']description["\'][^>]+content=["\'](.*?)["\']', html),
        "canonical": grab(r'<link[^>]+rel=["\']canonical["\'][^>]+href=["\'](.*?)["\']', html),
        "robots": grab(r'<meta[^>]+name=["\']robots["\'][^>]+content=["\'](.*?)["\']', html),
        "h1": re.findall(r"<h1[^>]*>(.*?)</h1>", html, re.I|re.S),
        "h2": re.findall(r"<h2[^>]*>(.*?)</h2>", html, re.I|re.S),
        "jsonld_count": len(re.findall(r'application/ld\+json', html, re.I)),
        "html_hash": hashlib.sha256(html.encode()).hexdigest(),
    }
    print(json.dumps(data, ensure_ascii=False, indent=2))

if __name__ == "__main__":
    main(sys.argv[1])
```

**نکته:** این اسکریپت ساده است؛ برای سایت‌های JS-heavy، از Screaming Frog/Playwright استفاده کن.

#### روش C — GSC + URL Inspection
- برای ۲۰ صفحه‌ی پول‌ساز، بعد از هر دیپلوی، URL Inspection → HTML خام.
- کند است، اما برای صفحات حساس کافی است.

---

### ۵. چک‌لیست Drift بعد از دیپلوی

- [ ] ۲۰ صفحه‌ی پول‌ساز: title/canonical/robots
- [ ] schema صفحات محصول
- [ ] sitemap/robots
- [ ] ۴۰۴/۵۰۰
- [ ] CWV صفحات اصلی
- [ ] فید/Merchant
- [ ] رتبه/کلیک ۷ روز بعد
- [ ] گزارش تغییرات بحرانی

---

### ۶. ترکیب SXO + Drift
- **SXO** می‌گوید «صفحه‌ی درست را بساز».
- **Drift** می‌گوید «صفحه‌ی درست را خراب نکن».
- با هم: رشد پایدار.

---

### ۷. منابع
- AgriciDaniel/claude-seo — `skills/seo-sxo/SKILL.md` (SXO framework, 2026).
- AgriciDaniel/claude-seo — `skills/seo-drift/SKILL.md` (SEO drift monitoring, 2026).
- Google SERP/helpful content (برای تحلیل نیت).
- تجربه‌ی عملی.
