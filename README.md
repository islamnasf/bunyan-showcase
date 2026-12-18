# بنيان · Bunyan

**A website builder for people and companies who need a real site, not a link-in-bio.**

Bunyan turns a form into a fast, bilingual, fully designed website: hero, sections, projects, a live map, a contact form that lands in an inbox, SEO tags, sitemap, and a custom domain. No page builder to learn, no template to fight.

This repository is a **showcase**. It documents what the product does and where to try it. The source code is private.

---

## Live demo

### https://bunyan-site.onrender.com

A finished company site built with Bunyan: Arabic and English, the visitor switches language without leaving the page, and the location is a real Google Maps embed.

The demo runs on a free instance, so the first visit of the day can take up to a minute to wake. Its data is rebuilt from the seeders every 24 hours.

## What it does

**Build the site from a dashboard, not from code**

- Sections you add, reorder, hide and edit: about, services, projects, by the numbers, clients, gallery, contact, map.
- Every field is bilingual (Arabic / English) and the visitor switches language without losing the page.
- Design controls: brand colours, template, font, light or dark mode, hero style, direction (RTL / LTR).
- A real map: pick the location, and the site gets a Google Maps embed plus a directions link.

**Publish properly**

- Public URL, custom domain, SEO title and description, Open Graph image.
- `sitemap.xml` and `robots.txt` generated from the site's own sections.
- Fast pages: server-rendered, no client-side framework to hydrate.

**Talk to visitors**

- A contact form that stores messages in the dashboard and emails the owner.
- Optional self-registration, guarded by a policy you set.

**Two editions from one codebase**

- **Single-tenant**: the site is the product. Ideal for one company that wants its own install.
- **Multi-tenant**: users, sites, roles, admin dashboard, per-site isolation.

## Built with

Laravel 13 · Livewire · Tailwind CSS 4 · Alpine.js · PostgreSQL · Docker

## Status

In active development. The demo above is the current build.

## License

All rights reserved. See [LICENSE](LICENSE). No part of this product may be copied, modified or redistributed without written permission.

---

# بنيان

**بنيان بيبني موقع حقيقي، مش صفحة لينكات.**

من فورم بسيط، بنيان بيطلع موقع سريع بلغتين (عربي وإنجليزي) وبتصميم كامل: هيرو، أقسام، مشاريع، خريطة، فورم تواصل بيوصل على الإيميل، وSEO وsitemap ودومين خاص. من غير ما تتعلم بيج بلدر ولا تحارب تمبلت.

الريبو ده **عرض للمنتج**، مش الكود. الكود خاص.

## التجربة

### https://bunyan-site.onrender.com

موقع شركة جاهز مبني ببنيان: عربي وإنجليزي، والزائر بيقلب اللغة من غير ما يسيب الصفحة، والخريطة خريطة جوجل حقيقية.

الديمو شغّال على استضافة مجانية، فأول زيارة في اليوم ممكن تاخد لحد دقيقة لحد ما يفتح، والبيانات بترجع لحالتها كل ٢٤ ساعة.

## بيعمل إيه

- أقسام تضيفها وترتبها وتخفيها من الداشبورد: عن الشركة، الخدمات، المشاريع، بالأرقام، العملاء، معرض الصور، تواصل، خريطة.
- كل حقل بلغتين، والزائر بيقلب اللغة من غير ما يسيب الصفحة.
- تحكم في التصميم: ألوان البراند، القالب، الخط، لايت أو دارك، شكل الهيرو، اتجاه الصفحة.
- خريطة حقيقية: تحدد المكان، والموقع بيطلع بخريطة جوجل ولينك اتجاهات.
- نشر محترم: رابط عام، دومين خاص، SEO، صورة مشاركة، sitemap وrobots.
- رسائل الزوار بتتخزن في الداشبورد وبتوصل على إيميل صاحب الموقع.
- نسختين من نفس الكود: نسخة موقع واحد، ونسخة منصة متعددة المستأجرين بلوحة أدمن.

## التقنيات

Laravel 13 · Livewire · Tailwind CSS 4 · Alpine.js · PostgreSQL · Docker

## الترخيص

كل الحقوق محفوظة. راجع [LICENSE](LICENSE). ممنوع نسخ أو تعديل أو إعادة نشر أي جزء من المنتج بدون إذن كتابي.
