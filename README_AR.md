# 🏗️ موقع خدمات الصيانة والبناء

موقع إلكتروني احترافي مبني باستخدام **Astro** لشركة خدمات صيانة وبناء، مُحسّن بشكل متقدم لمحركات البحث (SEO).

## ✨ المميزات الرئيسية

### 🚀 أداء فائق
- **HTML ثابت** يتم توليده مسبقاً لسرعة تحميل خارقة
- **Tailwind CSS** مُحسّن يولد فقط الـ CSS المستخدم
- **ضغط HTML** تلقائي
- **Core Web Vitals** محسّنة

### 🔍 SEO متقدم
- ✅ Meta Tags شاملة (Title, Description, Keywords)
- ✅ Open Graph & Twitter Cards
- ✅ Schema.org JSON-LD (Organization, Service, ContactPage)
- ✅ Sitemap تلقائي
- ✅ Robots.txt محسّن
- ✅ Canonical URLs
- ✅ Semantic HTML5
- ✅ دعم كامل للغة العربية (RTL)

### 🎨 تصميم احترافي
- تصميم responsive يعمل على جميع الأجهزة
- ألوان متناسقة ومريحة للعين
- تأثيرات hover وانتقالات سلسة
- قائمة mobile منسدلة
- أيقونات SVG محسّنة

### 📄 الصفحات المتوفرة
1. **الصفحة الرئيسية** - Hero, المميزات, الخدمات, الإحصائيات
2. **صفحة الخدمات** - عرض تفصيلي لجميع الخدمات
3. **صفحة الاتصال** - نموذج اتصال + معلومات التواصل

## 🛠️ التقنيات المستخدمة

- **Astro v5.15.2** - إطار العمل الأساسي
- **TypeScript** - للكتابة الآمنة
- **Tailwind CSS v4** - للتصميم
- **@astrojs/sitemap** - لتوليد Sitemap
- **Vite** - أداة البناء

## 📦 التثبيت والتشغيل

### المتطلبات
- Node.js 18+
- pnpm (أو npm/yarn)

### التثبيت
```bash
# استنساخ المشروع
git clone <repository-url>
cd construction-services-site

# تثبيت الحزم
pnpm install
```

### التشغيل

#### وضع التطوير
```bash
pnpm dev
```
الموقع سيعمل على: `http://localhost:4321`

#### البناء للإنتاج
```bash
pnpm build
```
الملفات المبنية ستكون في مجلد `dist/`

#### معاينة البناء
```bash
pnpm preview
```

## 📁 بنية المشروع

```
construction-services-site/
├── src/
│   ├── components/       # المكونات القابلة لإعادة الاستخدام
│   │   ├── Header.astro
│   │   └── Footer.astro
│   ├── layouts/          # القوالب الأساسية
│   │   └── Layout.astro
│   ├── pages/            # صفحات الموقع
│   │   ├── index.astro
│   │   ├── services.astro
│   │   └── contact.astro
│   └── styles/           # ملفات الأنماط
│       └── global.css
├── public/               # الملفات الثابتة
│   └── robots.txt
└── astro.config.mjs      # تكوين Astro
```

## 🎯 الخدمات المعروضة

1. **🏗️ خدمات البناء** - بناء الفلل والمباني السكنية والتجارية
2. **🔧 الصيانة العامة** - صيانة شاملة للمباني والمنشآت
3. **🏠 الترميم والتجديد** - إعادة الحياة للمباني القديمة
4. **🎨 التشطيبات** - تشطيبات فاخرة بأعلى معايير الجودة

## 🔧 التخصيص

### تحديث المعلومات
1. **معلومات الشركة**: عدّل `src/layouts/Layout.astro`
2. **معلومات الاتصال**: عدّل `src/components/Footer.astro` و `src/pages/contact.astro`
3. **الخدمات**: عدّل `src/pages/services.astro`
4. **الدومين**: عدّل `astro.config.mjs` و `public/robots.txt`

### إضافة صفحات جديدة
أنشئ ملف `.astro` جديد في مجلد `src/pages/`

## 📈 SEO Checklist

- [x] Meta tags محسّنة لكل صفحة
- [x] Open Graph tags
- [x] Twitter Cards
- [x] Schema.org JSON-LD
- [x] Sitemap تلقائي
- [x] Robots.txt
- [x] Canonical URLs
- [x] Semantic HTML
- [x] Alt text للصور
- [x] دعم RTL للعربية
- [ ] Google Analytics (قم بإضافته)
- [ ] Google Search Console (قم بربطه)

## 🚀 النشر

### Vercel (موصى به)
```bash
# ربط المشروع بـ Vercel
vercel

# نشر للإنتاج
vercel --prod
```

### Netlify
```bash
# تثبيت Netlify CLI
npm install -g netlify-cli

# نشر
netlify deploy --prod
```

### GitHub Pages
```bash
# بناء المشروع
pnpm build

# نشر مجلد dist
```

## 📝 التحديثات المستقبلية

- [ ] إضافة صفحة "من نحن"
- [ ] إضافة صفحة "المشاريع" مع معرض صور
- [ ] إضافة مدونة
- [ ] ربط نموذج الاتصال بـ API
- [ ] إضافة نظام حجز مواعيد
- [ ] إضافة حاسبة تقديرية
- [ ] تحسين الصور (WebP, lazy loading)
- [ ] إضافة PWA support

## 📞 الدعم

للمساعدة أو الاستفسارات:
- 📧 Email: info@example.com
- 📱 Phone: +966 XX XXX XXXX

## 📄 الترخيص

هذا المشروع مفتوح المصدر ومتاح للاستخدام الحر.

---

**بُني بـ ❤️ باستخدام Astro**
