# ۰۶ — اسکیما، فید و داده‌ی محصول

> در ۲۰۲۶، اسکیما و فید دو روی یک سکه‌اند. اسکیما به گوگل می‌گوید صفحه چه چیزی است؛ فید به گوگل می‌گوید محصول چه چیزی است و چطور خریدنی است. تناقض بین این دو = بی‌اعتمادی.

---

## ۱. کدام اسکیما برای چه صفحه‌ای؟

| صفحه | اسکیما |
|---|---|
| محصول | Product + Offer (+ AggregateRating/Review) |
| محصول چندواریانتی | ProductGroup + Product/Offer + variesBy |
| دسته | BreadcrumbList + CollectionPage/ItemList |
| خانه/برند | Organization + WebSite |
| فروشگاه فیزیکی | LocalBusiness |
| مقاله | Article/BlogPosting |
| ویدیو | VideoObject |
| FAQ | FAQPage (محدود) |
| مرجوعی/ارسال | MerchantReturnPolicy / OfferShippingDetails (زیر Organization/Offer) |

**قانون:** فقط چیزی را mark up کن که در صفحه قابل مشاهده و واقعی است. اسکیما جای محتوای پنهان نیست.

---

## ۲. Product snippet vs Merchant listing

گوگل دو کلاس اصلی دارد:

| نوع | برای چه صفحه‌ای | ویژگی |
|---|---|---|
| Product snippet | صفحه‌ای که خرید مستقیم ندارد (مقاله/بررسی) | امتیاز، نقد، pros/cons |
| Merchant listing | صفحه‌ای که می‌شود خرید کرد | قیمت، موجودی، ارسال، مرجوعی، واریانت |

- برای فروشگاه، **Merchant listing** اولویت است.
- اگر propertyهای merchant listing را کامل بدهی، معمولاً واجد Product snippet هم می‌شوی.
- برای حداکثر شانس: هم اسکیما، هم فید Merchant Center. بعضی تجربه‌ها داده‌ها را ترکیب می‌کنند.
[Google: product structured data intro]

---

## ۳. Propertyهای مهم Product/Offer

### ۳.۱. اجباری/پایه
- `name`
- `image` (آرایه‌ی URL)
- `description`
- `sku` یا `mpn`
- `brand` (Brand → name)
- `offers`:
  - `url`
  - `price`
  - `priceCurrency` (IRR/IRT؟ گوگل IRR را می‌شناسد؛ تومان را باید در فید/سایت یکسان کنی)
  - `availability` (`InStock`, `OutOfStock`, `PreOrder`, `BackOrder`)
  - `itemCondition` (`NewCondition`)

### ۳.۲. توصیه‌شده برای rich result
- `gtin` / `gtin14` (اگر داری)
- `aggregateRating` (ratingValue, reviewCount)
- `review` (فقط واقعی)
- `priceValidUntil`
- `shippingDetails`
- `hasMerchantReturnPolicy`
- `color`, `size`, `material`, `pattern`
- `audience` (برای پوشاک)
- `weight`

### ۳.۳. قیمت
- قیمت فعال: `offers.price`
- قیمت خط‌خورده: `priceSpecification` با `priceType: StrikethroughPrice`
- قیمت اعضا: `validForMemberTier`
- `price` و `priceSpecification` را همزمان برای یک قیمت استفاده نکن (گوگل `price` را می‌گیرد).
[Google merchant listing]

---

## ۴. نمونه‌ی JSON-LD محصول

```json
{
  "@context": "https://schema.org/",
  "@type": "Product",
  "name": "شومیز حریر زنانه برند نمونه مدل MODEL-001",
  "image": [
    "https://example.com/wp-content/uploads/shomiz-harir-toolika-MODEL-001-1.jpg",
    "https://example.com/wp-content/uploads/shomiz-harir-toolika-MODEL-001-2.jpg"
  ],
  "description": "شومیز حریر زنانه با آستین بلند، یقه برگردان و تنخور معمولی؛ مناسب استایل روزمره و مهمانی.",
  "sku": "MODEL-001",
  "mpn": "MODEL-001",
  "brand": { "@type": "Brand", "name": "برند نمونه" },
  "color": "مشکی",
  "size": "M",
  "material": "حریر",
  "audience": { "@type": "PeopleAudience", "suggestedGender": "female" },
  "aggregateRating": {
    "@type": "AggregateRating",
    "ratingValue": "4.6",
    "reviewCount": "38"
  },
  "offers": {
    "@type": "Offer",
    "url": "https://example.com/p/shomiz-harir-toolika-MODEL-001",
    "priceCurrency": "IRR",
    "price": "2450000",
    "availability": "https://schema.org/InStock",
    "itemCondition": "https://schema.org/NewCondition",
    "priceValidUntil": "2027-03-20",
    "shippingDetails": {
      "@type": "OfferShippingDetails",
      "shippingRate": { "@type": "MonetaryAmount", "value": "0", "currency": "IRR" },
      "shippingDestination": { "@type": "DefinedRegion", "addressCountry": "IR" },
      "deliveryTime": {
        "@type": "ShippingDeliveryTime",
        "handlingTime": { "@type": "QuantitativeValue", "minValue": 0, "maxValue": 1, "unitCode": "DAY" },
        "transitTime": { "@type": "QuantitativeValue", "minValue": 2, "maxValue": 5, "unitCode": "DAY" }
      }
    },
    "hasMerchantReturnPolicy": {
      "@type": "MerchantReturnPolicy",
      "applicableCountry": "IR",
      "returnPolicyCategory": "https://schema.org/MerchantReturnFiniteReturnWindow",
      "merchantReturnDays": 7,
      "returnMethod": "https://schema.org/ReturnByMail",
      "returnFees": "https://schema.org/FreeReturn"
    }
  }
}
```

**نکته‌ها:**
- `price` را با واحد پول درست بده. اگر سایت تومان است و فید ریال، یکسان‌سازی کن.
- `image` باید URL واقعی و قابل کراول باشد.
- `aggregateRating` را فقط وقتی بگذار که نظرات واقعی داری؛ وگرنه حذف کن.
- `shippingDetails` و `hasMerchantReturnPolicy` را می‌توان زیر `Organization` هم تعریف کرد و در Offer به آن ارجاع داد.

---

## ۵. واریانت‌ها: ProductGroup

```json
{
  "@context": "https://schema.org/",
  "@type": "ProductGroup",
  "name": "شومیز حریر زنانه برند نمونه",
  "productGroupID": "MODEL-001",
  "brand": { "@type": "Brand", "name": "برند نمونه" },
  "variesBy": ["https://schema.org/size", "https://schema.org/color"],
  "hasVariant": [
    {
      "@type": "Product",
      "sku": "MODEL-001-M-BLK",
      "name": "شومیز حریر برند نمونه سایز M مشکی",
      "size": "M",
      "color": "مشکی",
      "image": "https://example.com/.../MODEL-001-m-black.jpg",
      "offers": {
        "@type": "Offer",
        "url": "https://example.com/p/shomiz-harir-toolika-MODEL-001?size=M&color=black",
        "price": "2450000",
        "priceCurrency": "IRR",
        "availability": "https://schema.org/InStock"
      }
    }
  ]
}
```

- `variesBy` فقط ویژگی‌هایی که واقعاً واریانت می‌سازند.
- `productGroupID` = کد والد.
- برای هر واریانت `sku` و `image` جدا.
[Google product variants]

---

## ۶. نظرات و امتیاز

### ۶.۱. قوانین
- `Review` باید نظر واقعی کاربر/کارشناس باشد.
- `AggregateRating` باید از نظرات واقعی محاسبه شود.
- «Self-serving review» (نظر درباره‌ی کسب‌وکار خودت) برای rich result واجد شرایط نیست؛ برای محصول، نظر مشتری درباره‌ی محصول مجاز است.
- نظر/امتیاز جعلی = ریسک اقدام دستی.

### ۶.۲. چرا مهم است
- CTR بالاتر
- اعتماد
- محتوای یکتا
- سیگنال برای AI

---

## ۷. Breadcrumb و Organization

### ۷.۱. Breadcrumb
- مسیر خانه → دسته → زیردسته → محصول.
- در SERP نمایش داده می‌شود و به گوگل ساختار می‌دهد.

### ۷.۲. Organization
- `name`, `url`, `logo`, `sameAs` (اینستاگرام، تلگرام، ویکی‌دیتا، لینکدین)
- `contactPoint`
- `address` (اگر فروشگاه فیزیکی داری)
- `hasMerchantReturnPolicy` (اگر سیاست کلی داری)
- برای اعتبار برند و knowledge panel مهم است.

---

## ۸. FAQ، HowTo و چیزهایی که منقضی شده‌اند

| مورد | وضعیت ۲۰۲۶ |
|---|---|
| FAQ rich result | فقط سایت‌های معتبر دولتی/بهداشتی؛ برای بقیه نمایش داده نمی‌شود |
| HowTo rich result | حذف شده (۲۰۲۳) |
| Sitelinks Search Box | حذف شده (۲۰۲۴) |
| Review snippet برای خود کسب‌وکار | مجاز نیست |
| Product schema روی دسته | توصیه نمی‌شود |
| `rel=next/prev` | استفاده نمی‌شود |
| AMP | دیگر مزیت سئو ندارد |

**نکته:** FAQPage را می‌توانی نگه داری؛ برای کاربر و AI مفید است، اما انتظار rich result نداشته باش.

---

## ۹. فید Merchant Center

### ۹.۱. چرا؟
- نمایش در Search، Images، Lens، YouTube، Gemini، Shopping، AI Mode
- free listings
- پایه‌ی UCP/agentic checkout

### ۹.۲. فیلدهای کلیدی
| فیلد | قاعده |
|---|---|
| `title` | ۱–۱۵۰ کاراکتر؛ برند + محصول + ویژگی؛ بدون ALL CAPS/تبلیغ |
| `description` | تا ۵۰۰۰ کاراکتر؛ مزیت + مشخصات + کاربرد |
| `link` | URL محصول (با UTM نکن؛ فید تمیز بماند) |
| `image_link` | تصویر اصلی، پس‌زمینه‌ی تمیز، حداقل ۱۰۰×۱۰۰ (توصیه ۸۰۰×۸۰۰+) |
| `additional_image_link` | تا ۱۰ تصویر |
| `availability` | in_stock / out_of_stock / preorder / backorder |
| `price` | قیمت فعال + ارز |
| `sale_price` | فقط اگر واقعی و بازه دارد |
| `gtin` | ۸/۱۲/۱۳/۱۴ رقم؛ برای محصولات برنددار مهم |
| `mpn` | اگر GTIN نداری |
| `brand` | اجباری برای برنددار |
| `condition` | new/refurbished/used |
| `google_product_category` | دسته‌ی گوگل |
| `product_type` | دسته‌ی خودت |
| `size`, `color`, `gender`, `age_group` | پوشاک |
| `shipping` | هزینه/زمان/مقصد |
| `return_policy` | روز/روش/هزینه |
| `native_commerce` | برای UCP (۲۰۲۶، early access) |

[Google Merchant Center title spec; Semrush UCP guide]

### ۹.۳. قواعد فید
- عنوان و توضیحات را با صفحه هم‌خوان نگه دار.
- قیمت/موجودی را روزانه (یا چندبار در روز) sync کن.
- محصول ناموجود را حذف نکن؛ `out_of_stock` بگذار.
- variantها را جدا بده (size/color).
- خطاهای disapproval را هفتگی بررسی کن.
- برای پوشاک، `size`/`color`/`gender`/`age_group` را کامل پر کن.

### ۹.۴. فید vs اسکیما
- اسکیما = صفحه؛ فید = کاتالوگ.
- هر دو را بده.
- تناقض = ریسک.
- از supplemental feed برای `native_commerce` استفاده کن تا فید اصلی خراب نشود. [Semrush]

---

## ۱۰. UCP و ACP (۲۰۲۶)

### ۱۰.۱. UCP گوگل
- مانیفست در `/.well-known/ucp` منتشر کن؛ capabilityها را اعلام می‌کند.
- Merchant Center فعال + فید تمیز + `native_commerce`.
- سیاست مرجوعی/پشتیبانی شفاف.
- `merchant_item_id` اگر ID فید با checkout یکی نیست.
- `consumer_notice` برای هشدارهای قانونی.
- UCP checkout فعلاً early access/آمریکا؛ گسترش ۲۰۲۶.
[Semrush UCP guide]

### ۱۰.۲. ACP اوپن‌ای‌آی
- فید در ChatGPT merchant portal.
- ACP: کشف محصول + checkout در ChatGPT.
- Merchant of record خودت می‌مانی.
- فیلدهای اصلی: title, price, availability, images, seller, return policy.
[OpenAI announcement]

### ۱۰.۳. پیامد سئو
- داده‌ی محصول باید «ماشین‌خوان» و «زنده» باشد.
- صفحه‌ی محصول باید SSR باشد (AI crawlerها JS اجرا نمی‌کنند).
- تراکنش‌های agentic ممکن است در GA4 دیده نشوند؛ attribution سرورساید لازم است. [Semrush UCP]

---

## ۱۱. خطاهای رایج اسکیما

- قیمت schema با قیمت صفحه فرق دارد.
- `availability` همیشه InStock است، حتی وقتی ناموجود است.
- `aggregateRating` بدون نظر واقعی.
- `image` نسبی/بلاک‌شده.
- چند Product تکراری در یک صفحه.
- Product schema روی دسته.
- `offers` بدون `priceCurrency`.
- `brand` به‌صورت متن ساده، نه `Brand`.
- `sku` تکراری بین واریانت‌ها.
- اسکیما با JS تزریق می‌شود و در HTML اولیه نیست.

**تست:** Rich Results Test + Schema Markup Validator + URL Inspection.

---

## ۱۲. چک‌لیست

- [ ] هر PDP یک Product/Offer معتبر دارد.
- [ ] ProductGroup برای واریانت‌ها.
- [ ] قیمت/موجودی با صفحه و فید یکی است.
- [ ] AggregateRating فقط با نظرات واقعی.
- [ ] BreadcrumbList درست است.
- [ ] Organization + sameAs کامل است.
- [ ] FAQ/HowTo انتظار rich result ندارند.
- [ ] Merchant Center فعال و فید بدون خطای بحرانی.
- [ ] title/description فید با سایت هم‌خوان.
- [ ] `native_commerce`/UCP بررسی شده (اگر eligible).
- [ ] اسکیما در HTML اولیه (نه فقط JS).
- [ ] تست Rich Results و Schema Validator.

---

## ۱۳. منابع
- Google: Product structured data, Merchant listing, Product variants, Reviews system.
- Google Merchant Center: product data specification, title, free listings.
- Semrush: Ecommerce AI SEO; Universal Commerce Protocol guide.
- OpenAI: Buy it in ChatGPT / Agentic Commerce Protocol.
