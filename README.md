# D-Tech — صيانة الثلاجات والغسالات (الإسكندرية)
## دليل النشر الكامل

---

## هيكل الملفات

```
dtech/
├── index.php                  ← الصفحة الرئيسية (Landing Page)
├── config.php                 ← الإعدادات والمتغيرات
├── schema.sql                 ← قاعدة البيانات (نفذ مرة واحدة)
├── sitemap.xml.php            ← Sitemap ديناميكي
├── robots.txt
├── .htaccess                  ← إعادة التوجيه + الأمان + الضغط
│
├── includes/
│   ├── header.php             ← Header + Nav (يُستدعى في كل صفحة)
│   ├── footer.php             ← Footer + Sticky CTA
│   └── form-handler.php      ← معالجة الفورم + Click Tracking
│
├── pages/
│   ├── fridges.php            ← صيانة ثلاجات كريازي
│   ├── washers.php            ← صيانة غسالات كريازي
│   ├── alexandria.php         ← الصفحة الرئيسية للإسكندرية
│   ├── smoha.php              ← جيو: سموحة
│   ├── miami.php              ← جيو: ميامي
│   ├── agami.php              ← جيو: العجمي
│   ├── lauran.php             ← جيو: لوران
│   ├── sidi-bishr.php         ← جيو: سيدي بشر
│   ├── about.php              ← من نحن (مطلوب Google Ads)
│   ├── privacy.php            ← سياسة الخصوصية (مطلوب Google Ads)
│   └── terms.php              ← الشروط والأحكام (مطلوب Google Ads)
│
├── admin/
│   └── index.php              ← لوحة تحكم بسيطة للطلبات
│
└── assets/
    ├── css/main.css
    ├── js/main.js
    └── images/                ← ضع صور WebP هنا
```

---

## خطوات النشر

### 1. إعداد قاعدة البيانات
```sql
-- سجل دخول phpMyAdmin أو MySQL CLI ثم:
source /path/to/schema.sql
-- لو الموقع شغال بالفعل على DB قديمة:
source /path/to/migration-traffic.sql
-- لإضافة نظام المقالات:
source /path/to/migration-blog.sql
```

### 2. تعديل `config.php`
```php
define('PHONE', '01099999999');      // رقمك الحقيقي
define('WHATSAPP_NUMBER', '201099999999'); // بدون +
define('SITE_URL', 'https://your-domain.com'); // الدومين الفعلي
define('MAIL_TO', 'orders@your-domain.com');   // إيميل استقبال الطلبات
define('DB_USER', 'your_db_user');
define('DB_PASS', 'your_db_password');
define('DB_NAME', 'dtech_db');
define('ADMIN_DASH_PASSWORD', 'your_admin_password');
define('FB_POST_ENABLED', false); // true بعد ضبط القيم أسفل
define('FB_PAGE_ID', '');
define('FB_PAGE_ACCESS_TOKEN', '');
define('FB_PAGE_URL', '');
```

### 2.1 نظام المقالات (Blog CMS)
- لوحة الإدارة: `/admin/index.php?tab=blog`
- صفحة المدونة: `/blog/index.php`
- صفحة المقال: `/blog/post.php?slug=...`
- النشر على فيسبوك يتم تلقائياً عند حفظ مقال بحالة `published` إذا كان:
  - `FB_POST_ENABLED = true`
  - `FB_PAGE_ID` و `FB_PAGE_ACCESS_TOKEN` مضبوطين

### 3. تعديل كلمة مرور الأدمن
في `admin/index.php` السطر 5:
```php
$ADMIN_PASS = 'كلمة_مرور_قوية_هنا';
```

### 4. ربط Google Ads Conversion
في `assets/js/main.js` السطرين 13 و45:
```js
gtag('event', 'conversion', { 'send_to': 'AW-XXXXXXXXX/YYYYYYY' });
```
واستبدل `AW-XXXXXXXXX/YYYYYYY` بـ Conversion ID الفعلي من Google Ads.

### 5. إضافة Google Tag في header.php
أضف قبل `</head>`:
```html
<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=AW-XXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'AW-XXXXXXXXX');
</script>
```

### 6. Sitemap
أضف في Google Search Console:
`https://your-domain.com/sitemap.xml.php`

---

## إعدادات Google Ads المقترحة

### هيكل الحملة (مقترح محدث)
```
Campaign: صيانة أجهزة منزلية (Search)
│
├── Ad Group 1: ثلاجات (Brand + Generic)
│   Keywords: صيانة ثلاجات، صيانة ثلاجة كريازي، صيانة ثلاجة LG
│   Landing Page: /pages/fridges.php
│
├── Ad Group 2: غسالات (Brand + Generic)
│   Keywords: صيانة غسالات، صيانة غسالة Beko، صيانة غسالة White Point
│   Landing Page: /pages/washers.php
│
├── Ad Group 3: الإسكندرية
    Keywords: صيانة ثلاجات وغسالات الإسكندرية، صيانة أجهزة سموحة، صيانة ميامي
    Landing Page: /pages/alexandria.php (أو صفحة المنطقة المستهدفة)
```

### Conversion Actions
1. **Phone Call Click** → `trackClick('call', ...)` ← موجود في الكود
2. **WhatsApp Click** → `trackClick('whatsapp', ...)` ← موجود في الكود
3. **Form Submission** → `trackClick('form', ...)` + `dtech_form_submit` في `dataLayer`

### Google referrals successful tracking
- إذا الزيارة فيها `gclid` ثم حصل `call` أو `whatsapp` يتم تسجيلها كـ `is_google_success=1` داخل `click_tracking`.
- تظهر الإحصائية في لوحة الأدمن كبنود:
  - `إحالات Google ناجحة اليوم`
  - `إحالات Google ناجحة (7 أيام)`

---

## تحسينات إضافية مقترحة

- [ ] إضافة صور WebP محسّنة في `/assets/images/`
- [ ] تفعيل Cloudflare (CDN + SSL مجاني)
- [ ] ربط Google Business Profile بالموقع
- [x] إضافة WhatsApp Button (wa.me)
- [ ] إضافة Live Chat (Tawk.to مجاناً)
- [ ] إضافة صفحات جيو إضافية: مصر الجديدة، حلوان، وسط البلد
# PHP
