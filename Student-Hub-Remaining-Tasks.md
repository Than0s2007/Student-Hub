# Student Hub — توثيق المهام المتبقية (Remaining Tasks)

> مرجع المشروع: `Studenthubcss.pdf` — خطة شغل Student Hub (6 أعضاء / 6 تاسكات / 6 صفحات).
> **نسخة العمل الرسمية للفريق:** `/home/elboshy/Documents/Student-Hub-main`
> الحالة الحالية: **ملف `css/style.css` تم تنفيذه كاملًا** (الأساس + كل المكوّنات المشتركة: Navbar / Cards / Filters / Buttons / Footer) وموجود في:
> - `/home/elboshy/Documents/Student-Hub-main/css/style.css` (نسخة العمل الرسمية).
> - `/home/elboshy/Student-Hub/css/style.css` (نسخة قديمة من المشروع — مش نسخة العمل).
>
> هذا الملف موجود في مكانين بنفس المحتوى:
> - `/home/elboshy/Documents/Student-Hub-main/Student-Hub-Remaining-Tasks.md` (داخل المشروع).
> - `/home/elboshy/Desktop/Student-Hub-Remaining-Tasks.md` (نسخة على الديسكتوب).
>
> المتبقي: **ملفات CSS الخاصة بكل صفحة + الصور + المراجعة النهائية**، مع مراجعة HTML والتأكد من استخدام الأسماء النهائية.

---

## 0) ملاحظات تنفيذية مهمة قبل البدء

1. **`css/style.css` جاهز ومكتمل** — المكوّنات المشتركة كلها منفذة، وملفات الصفحات لسه محتاجة تنفيذ:
   ```
   Student-Hub/
   └── css/
       ├── style.css        ✅ تم (الأساس + المكوّنات المشتركة)
       ├── home.css         🟡 موجود ومتنفذ جزئيًا (متبقي تعديلات بسيطة)
       ├── resources.css    ⬜ متبقي (تعليقات فقط)
       ├── courses.css      ⬜ متبقي (تعليقات فقط)
       ├── clubs.css        ⬜ متبقي (تعليقات فقط)
       ├── events.css       ⬜ متبقي (تعليقات فقط)
       └── contact.css      ⬜ متبقي (تعليقات فقط)
   ```
   - ممنوع تكرار أي تنسيق موجود في `style.css` داخل أي ملف صفحة.
   - أي تعديل على الكروت/الفلاتر يرجع لصاحبها (الشخص 2)، والأزرار (الشخص 5)، والنافبار (الشخص 3)، والفوتر (الشخص 4)، والأساس (الشخص 1).
   - أي `class` مشترك جديد لازم يتحدد ويتوافق عليه الفريق قبل إضافته.

2. **نسخة العمل الرسمية للفريق:**
   - **`/home/elboshy/Documents/Student-Hub-main`** = **النسخة الكاملة من HTML** (الصفحات الستة: `index.html` — `resources.html` — `courses.html` — `clubs.html` — `events.html` — `contact.html` بالأسماء النهائية المطابقة للـ PDF ولـ `style.css`)، وهي مطابقة لفرع **`origin/Abdallah`** (آخر كوميت `e7656a8`).
   - تم وضع `style.css` فيها، و`home.css` منفذ جزئيًا.
   - **ملاحظة:** يوجد على الجهاز أيضًا `/home/elboshy/Student-Hub` لكنه clone قديم من فرع `main` (HTML قديم بالأسماء القديمة وناقص صفحات) — **مش نسخة العمل**.

3. **ترتيب تحميل CSS في كل صفحة (إلزامي):**
   ```html
   <link rel="stylesheet" href="css/style.css">
   <link rel="stylesheet" href="css/<page>.css">
   ```
   أي صفحة لازم يكون فيها `style.css` الأول ثم ملف الصفحة.

4. **ممنوعات عامة:**
   - ممنوع JavaScript أو أي framework.
   - ممنوع تثبيت ارتفاع (height ثابت) للكروت أو الأقسام؛ النص يلف طبيعي.
   - ممنوع IDs للتنسيق (الـ ID للـ anchor أو الـ label فقط).
   - ممنوع أسماء عامة زي `content` / `image` / `box` / `left` / `right` / `wrapper` / `item`.
   - ممنوع `class="active"` — النافبار يستخدم `aria-current="page"` فقط، والفلاتر `is-active`، والتعطيل `disabled` أو `aria-disabled="true"`.
   - ممنوع زرار شكله شغال وملوش وظيفة.
   - ممنوع أي تمرير أفقي (horizontal scroll) على 375 / 768 / 1440.
   - ممنوع قص أو تداخل نصوص.
   - `:focus-visible` لازم يبان: **إطار 3px + مسافة 3px**.
   - الـ breakpoints: `@media (max-width: 768px)` للتابلت و `@media (max-width: 480px)` للموبايل.

---

## 1) المرجع السريع للتصميم (Design Tokens) — الموجود في `style.css`

### الألوان
| الاستخدام | الكود | المتغير في `style.css` |
|---|---|---|
| الأساسي | `#4E46C8` | `--color-primary` |
| الثانوي | `#176B5D` | `--color-secondary` |
| خلفية الصفحة | `#F7F8FC` | `--color-bg` |
| خلفية الكروت | `#FFFFFF` | `--color-surface` |
| النص الأساسي | `#17243C` | `--color-text` |
| النص الثانوي | `#596579` | `--color-text-muted` |
| الحدود | `#E3E6EE` | `--color-border` |
| خلفية Hero / بطاقة المعلومات | `#EEEDFC` | `--color-tint` |
| خلفية Popular Resources / Why Clubs | `#F0F2F8` | `--color-section-alt` |
| خلفية الفوتر | `#16243B` | `--color-footer-bg` |
| نص الفوتر | `#CBD2E1` | `--color-footer-text` |

### الخط والمقاسات
- الخط: `"Inter", system-ui, ...` (معرفة في `--font-sans`).
- نص عادي: `16px / 24px`.
- نص صغير: `14px / 21px`.
- عنوان كارت: `20px / 28px` (`.card-title` جاهز).
- عنوان قسم: `32px / 40px` (`.section-heading h2` جاهز).
- عنوان صفحة داخلية: `44px / 54px`، وموبايل `36px / 44px` (`.page-hero h1` جاهز).
- عنوان Hero في Home: `56px / 64px`، وأصغر `40px / 45px` (يتعمل في `home.css`).

### المسافات والحاوية
- المسافات: `4 / 8 / 12 / 16 / 24 / 32 / 48 / 64 / 80px` (متغيرات `--space-1` ... `--space-20`).
- `.container`: أقصى عرض `1200px`، هوامش جانبية `32px`، وعند `480px` تبقى `24px` → المحتوى `704px` على التابلت و`327px` على الموبايل.
- `.grid`: الفاصل `24px`.
- `.grid-3` / `.grid-4`: عند `768px` أو أقل يتحولوا لعمود واحد.
- `.section`: padding رأسي `80px` (يتقلل تلقائيًا في `style.css` إلى `64px` عند 768 و`48px` عند 480).

---

## 2) الموجود بالفعل في `style.css` (لا يُعاد تعريفه في ملفات الصفحات)

| القسم | الكلاسات الجاهزة |
|---|---|
| Accessibility | `.sr-only` / `.skip-link` |
| Layout | `.container` / `.section` / `.grid` / `.grid-3` / `.grid-4` |
| عناوين | `.section-heading` / `.section-description` / `.eyebrow` / `.eyebrow-dot` / `.eyebrow-light` |
| مقدمة الصفحات | `.page-hero` / `.page-hero-inner` / `.page-lead` / `.page-note` / `.result-count` |
| Navbar | `.site-header` / `.navbar` / `.logo` / `.nav-links` / `.nav-links a[aria-current="page"]` |
| Cards | `.card` / `.card--interactive` / `.card-media` / `.card-body` / `.card-meta` / `.card-title` / `.card-text` / `.card-author` / `.card-action` / `.card-link` / `.card-footer` / `.member-count` |
| Filters | `.filter-row` / `.filter-pill` / `.filter-pill.is-active` |
| Buttons | `.btn` / `.btn-primary` / `.btn-secondary` / `.btn-text` / `.btn-outline-light` + حالات `:hover` / `:active` / `:focus-visible` / `:disabled` / `[aria-disabled="true"]` |
| Footer | `.footer` / `.footer-container` / `.footer-about` / `.footer-logo` / `.footer-links` / `.footer-bottom` + focus فاتح على الخلفية الكحلي |

### تفاصيل مهمة يجب أن يعرفها أصحاب الصفحات
- **`.card`** = أبيض + حد `1px #E3E6EE` + زوايا `16px` + ظل `0 4px 18px rgba(23,36,60,.05)` + `overflow: hidden`.
- **`.card-media`** = الغلاف/الصورة فوق، والصورة تملأ العرض بدون تشويه.
- **`.card-body`** = Flex column + **padding 24px** + `flex: 1` → فممنوع إضافة padding تاني على الكارت في ملف الصفحة (إلا لو الكارت مش فيه `.card-body` زي `.event-card`).
- **`.card-action` / `.card-footer` / `.card-body > .card-link`** = `margin-top: auto` → الإجراء دايمًا في آخر الكارت و الأزرار تتساوى داخل الصف.
- **`.card--interactive`**: يرفع الكارت `4px` + ظل أقوى خلال `180ms`، داخل `@media (hover: hover)`، ومتوقف مع `prefers-reduced-motion`.
- **الفاريانتس** تُكتب دائمًا مع `.card` في HTML:
  ```html
  class="card card--interactive service-card"
  class="card card--interactive resource-card"
  class="card card--interactive course-card"
  class="card card--interactive club-card"
  class="card event-card"
  ```
- **`.event-card`** مش هياخد `card--interactive` (كارت أفقي ثابت).
- **`.navbar`** في `style.css` بياخد نفس عرض/هوامش `.container` من غير ما تحتاج تضيف كلاس `container` على الـ `<nav>`.
- **`.footer-container`** لازم يكون معاه `.container` في HTML (موجود بالفعل: `class="container footer-container"`).
- **`.result-count`**: له `margin-bottom: 24px` افتراضيًا، وبيتصفّر تلقائيًا لما يكون جوه `.section-heading` (الكورسات/الأندية/الأحداث).
- **`.filter-row`**: فيه `margin-bottom: 24px` جاهز.
- **`.btn`** يشتغل على `<a>` و`<button>` بنفس الشكل. لا تعيد تعريف ألوان/حالات الأزرار في صفحاتك.

---

## 3) التاسك 1 (المتبقي منه): الصفحة الرئيسية Home — `css/home.css`

- **الصفحة:** `index.html`
- **الملف المتبقي:** `css/home.css`
- **المسؤول:** الشخص 1 (الأساس + Home)
- **الحالة في النسخة الكاملة:** `home.css` منفذ جزئيًا (Hero + service-number + popular-resources + responsive). المتبقي: إضافة `margin-top` لزر Hero (`24px`) ومراجعة `service-grid`/`resource-grid`/`club-grid` (معظمها يعتمد على المشترك).

### كلاسات الصفحة
`hero` — `hero-inner` — `hero-copy` — `hero-media` — `hero-caption` — `page-note` (مشترك) — `services` — `service-grid` — `service-card` — `service-number` — `popular-resources` — `resource-grid` — `find-your-people` — `club-grid`

### المطلوب إضافته في `home.css`

#### 1. الـ Hero
- `.hero`: خلفية `#EEEDFC` (`var(--color-tint)`) + padding رأسي مناسب (مثل `80px` ديسكتوب).
- `.hero-inner`: يعمل 2 columns على الديسكتوب، النص أولًا والصورة جانبه، بفاصل **`64px`**، ومحاذاة رأسية في المنتصف (`display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 64px; align-items: center;`).
- `.hero-copy`:
  - `.hero-copy .eyebrow` موجود من `style.css`.
  - `.hero-copy h1`: **`56px / 64px`** ديسكتوب، ووزن ثقيل.
  - `.hero-copy .page-lead`: يستخدم المشترك (فيه `margin-top: 12px`).
  - زر `Explore Student Hub` يستخدم `.btn .btn-primary` من `style.css` — أضف مسافة مناسبة فوقه (مثل `margin-top: 24px`) واجعله `align-self: flex-start` أو `width: fit-content` لو داخل Flex.
  - `.hero-copy .page-note`: مسافة علوية مناسبة (مثل `24px`).
- `.hero-media`: الصورة تملأ العمود، زوايا ناعمة (مثل `16px`)، و`min-width: 0` لمنع التمدد الزائد.
- `.hero-caption`: تحت الصورة بفاصل `12px`، حجم صغير `14px / 21px`، لون النص الثانوي.
- **عند `@media (max-width: 768px)`:**
  - `.hero-inner`: عمود واحد، **النص أولًا ثم الصورة تحته**، والفاصل **`32px`**.
  - `.hero-copy h1`: **`40px / 45px`**.
  - قلل padding القسم (مثل `64px`).
- لا تثبت ارتفاع Hero أو الصورة.

#### 2. قسم الخدمات (6 كروت)
- الهيكل موجود بالكلاسات المشتركة: `article.card.card--interactive.service-card` > `.card-body` > `.service-number` + `.card-title` + `.card-text` + `.card-link`.
- في `home.css` أضف فقط الخاص بالصفحة:
  - `.service-number`: بادج رقم صغير (مثل `min-width: 40px; min-height: 40px`، خلفية `#EEEDFC`، لون `#4E46C8`، خط `14/21` عريض، زوايا `10px`، مسافة تحت `16px`، توسيط).
  - باقي شكل الكارت والـ padding والـ link جايين من `style.css` — **متضيفش padding تاني على `.service-card`**.
- الشبكة: `<div class="grid grid-3 service-grid">` — لا تحتاج تعريف جديد غير لو فيه تعديل خاص (الأفضل تسيبها للمشترك).

#### 3. Popular Resources
- `.popular-resources`: خلفية **`#F0F2F8`** (`var(--color-section-alt)`).
- 3 كروت موارد بالكلاسات المشتركة `card card--interactive resource-card` والترتيب:
  `card-media` ← `card-body` (`card-meta` ← `card-title` ← `card-author` ← `card-action` > `card-link`).
- `.section-heading` فيه العنوان + رابط «View all resources →» (`.card-link` مشترك) — على التابلت/الموبايل الرابط ينزل تحت العنوان تلقائيًا من `style.css`.

#### 4. Find Your People
- 3 كروت أندية بالكلاسات المشتركة `card card--interactive club-card`:
  `card-media` ← `card-body` (`card-meta` ← `card-title` ← `card-text` ← `card-footer` > `member-count` + `card-link`).
- نفس كارت الأندية بالظبط المستخدم في صفحة Student Clubs — **ممنوع أي نسخة ثانية من شكل الكارت**.

### تسليم التاسك
- [ ] `home-1440.png` / `home-768.png` / `home-375.png` (ظهور كامل للصفحة).
- [ ] `style.css` مفيهوش أي تنسيق خاص بـ Home.
- [ ] كل الكروت مستخدمة `.card` والفاريانت الصحيح بدون تكرار تنسيق.
- [ ] الصفحة كاملة وواضحة على المقاسات الثلاثة بدون تمرير أفقي.

---

## 4) التاسك 2: Study Resources — `css/resources.css` (الكروت + الفلاتر جاهزين في `style.css`)

- **الصفحة:** `resources.html`
- **الملف:** `css/resources.css`
- **المسؤول:** الشخص 2
- **المشترك الجاهز:** `card` + `card--interactive` + `card-media` + `card-body` + `card-meta` + `card-title` + `card-author` + `card-action` + `card-link` + `filter-row` + `filter-pill` + `is-active` + `result-count`

### كلاسات الصفحة الخاصة (تُضاف في `resources.css`)
`resources-section` — `search-field` — `search-input` — `resource-grid`

### المطلوب إضافته في `resources.css`

#### 1. مقدمة الصفحة
- تستخدم `.page-hero` + `.page-hero-inner` + `.eyebrow` + `.page-lead` من `style.css` — **مفيش تنسيق جديد مطلوب** إلا لو الفريق اتفق على خلفية خاصة.

#### 2. شريط البحث
- `.search-field`: بعرض الحاوية بالكامل + مسافة سفلية مناسبة (مثل `16px–24px`).
- `.search-input`:
  - `width: 100%` + `min-height: 48px` (أو ارتفاع مريح للكيبورد).
  - `padding` مناسب (مثل `12px 16px`).
  - خلفية بيضاء + حد `1px` بلون `#E3E6EE` + زوايا ناعمة (مثل `10px`).
  - `font: inherit` + لون النص الأساسي.
  - `::placeholder` بلون النص الثانوي `#596579`.
  - `:focus-visible` واضح (المشترك 3px + 3px يشتغل، وممكن تغيّر لون الحد لـ `#4E46C8`).
  - **ممنوع** فلترة وهمية بـ JavaScript — البحث للعرض/الكتابة فقط.

#### 3. التصنيفات
- `.filter-row` / `.filter-pill` / `.is-active` **جاهزين في `style.css` — ممنوع إعادة تعريفهم هنا.**
- التصنيفات للعرض فقط (Static)، مش أزرار فلترة شغالة.
- تأكد إنها تلف طبيعي على الموبايل من غير تمرير أفقي.

#### 4. العدّاد
- `.result-count` جاهز (نص صغير `14/21` + لون ثانوي + `margin-bottom: 24px`).
- يظهر قبل الكروت: `8 resources to keep you moving forward`.

#### 5. شبكة الـ 8 كروت
- `<div class="grid grid-4 resource-grid">` — **4 أعمدة ديسكتوب**، وعمود واحد عند `768px` (المشترك بيعمل ده).
- 8 كروت كاملة بالترتيب:
  1. `.card-media`
  2. `.card-body`
     - `.card-meta`
     - `.card-title`
     - `.card-author`
     - `.card-action` > `.card-link` (Download →)
- كل كارت: `class="card card--interactive resource-card"`.
- **ممنوع تكرار أي تنسيق للكارت هنا** (أساسيات الكارت في `style.css`).
- `.resource-grid` يمكن إضافة تنسيق بسيط فقط لو محتاج (مثل تأكيد `min-width: 0` للأعمدة) — الفاصل `24px` من `.grid`.
- الكروت متساوية في الارتفاع داخل الصف تلقائيًا من Grid + Flex الداخلي بدون تثبيت height.

### مراجعة التسليم
- [ ] 8 كروت كاملة.
- [ ] الفلاتر مشتركة في `style.css` ومفيش نسخة منها في `resources.css` أو `clubs.css`.
- [ ] نفس كارت `.card` جاهز للاستخدام في Home / Courses / Clubs.
- [ ] `resources-1440.png` / `resources-768.png` / `resources-375.png`.
- [ ] مفيش تمرير أفقي ولا نص مقصوص على 375px.
- [ ] كل الروابط قابلة للوصول بالكيبورد.

---

## 5) التاسك 3: Courses — `css/courses.css` (الـ Navbar جاهز في `style.css`)

- **الصفحة:** `courses.html`
- **الملف:** `css/courses.css`
- **المسؤول:** الشخص 3
- **المشترك الجاهز:** `site-header` + `navbar` + `logo` + `nav-links` + `aria-current="page"` + `section-heading` + `result-count` + `card` + `course-card` (فاريانت) + `card-media` + `card-body` + `card-title` + `card-text` + `card-action` + `card-link`

### كلاسات الصفحة الخاصة (تُضاف في `courses.css`)
`courses-section` — `course-grid` — `course-meta` — `course-level` — `course-duration`

### أ) مراجعة الـ Navbar (جاهز في `style.css` — تأكد فقط من HTML)
- خلفية بيضاء + حد سفلي خفيف. ✅
- نفس عرض `.container`. ✅
- ديسكتوب: الشعار والروابط في صف واحد. ✅
- عند `768px`: الشعار فوق والروابط تحته وتلف. ✅
- ترتيب الروابط الستة ثابت في كل الصفحات:
  `Home → Study Resources → Courses → Student Clubs → Events → Contact`.
- الرابط الحالي بيتحدد بـ `aria-current="page"` فقط (لون بنفسجي + وزن أعلى) — **ممنوع class اسمه active**. ✅
- ممنوع hamburger وممنوع أي رابط يختفي — كل الروابط ظاهرة على `375px`. ✅
- تأكد في كل صفحة من الصفحات الست إن الرابط الخاص بها هو اللي عليه `aria-current="page"`.

### ب) المطلوب إضافته في `courses.css`

#### 1. مقدمة الصفحة
- `.page-hero` + `.page-hero-inner` + `.eyebrow` + `.page-lead` من `style.css` — مفيش تنسيق إضافي مطلوب.

#### 2. شريط العنوان والعدد
- `.section-heading` + `.section-description` + `.result-count` كلهم جاهزين.
- العنوان + الوصف على الشمال، والعدّاد `6 courses` على اليمين (عند ضيق العرض ينزل تحت تلقائيًا).

#### 3. شبكة الـ 6 كورسات
- `<div class="grid grid-3 course-grid">` — **3 أعمدة ديسكتوب**، عمود واحد عند `768px`.
- 6 كروت: `class="card card--interactive course-card"`.
- ترتيب الكارت:
  1. `.card-media`
  2. `.card-body`:
     - `.course-meta` (جواه `.course-level` + `.course-duration`)
     - `.card-title`
     - `.card-text`
     - `.card-action` > `.card-link` (Enroll →)
- **ممنوع تكرار تنسيق الكارت هنا** — الشكل والـ padding والإجراء في آخر الكارت كلهم من `style.css`.

#### 4. صف المستوى والمدة
- `.course-meta`: صف Flex بفاصل مناسب (مثل `8px`) + `flex-wrap: wrap` + `align-items: center`، ويظهر قبل عنوان الكارت.
- `.course-level` و `.course-duration`: شكل خفيف ومقروء (مثل خلفية `#EEEDFC` + نص بنفسجي للمستوى، وحد/خلفية هادية للمدة)، زوايا ناعمة، مقاس صغير `14/21`.
- **ممنوع تثبيت عرض الصف**، ولازم يلف لو المساحة ضاقت.
- **ممنوع** أي class جديد خارج الاتفاقية (زي `level-badge` أو `active`).

### مراجعة التسليم
- [ ] `courses-1440.png` / `courses-768.png` / `courses-375.png`.
- [ ] النافبار بنفس الشكل في الصفحات الست.
- [ ] كل روابط النافبار باينة على `375px`.
- [ ] مفيش class اسمه `active`.
- [ ] 6 كورسات كاملة وعمود واحد على `768px`.

---

## 6) التاسك 4: Student Clubs — `css/clubs.css` (الـ Footer جاهز في `style.css`)

- **الصفحة:** `clubs.html`
- **الملف:** `css/clubs.css`
- **المسؤول:** الشخص 4
- **المشترك الجاهز:** `page-hero` + `page-note` + `result-count` + `filter-row` + `filter-pill` + `is-active` + `card` + `club-card` + `card-media` + `card-body` + `card-meta` + `card-title` + `card-text` + `card-footer` + `member-count` + `card-link` + `btn` / `btn-primary` / `btn-secondary` / `btn-outline-light` + كل Footer

### كلاسات الصفحة الخاصة (تُضاف في `clubs.css`)
`clubs-hero` (مع `page-hero`) — `clubs-hero-grid` — `clubs-hero-copy` — `clubs-hero-media` — `hero-actions` — `hero-stats` — `hero-note` — `note-icon` — `clubs-section` — `club-grid` — `why-clubs` — `why-heading` — `why-grid` — `why-card` — `why-icon` — `clubs-cta` — `cta-inner` — `cta-text` — `cta-actions`

### أ) مراجعة الـ Footer (جاهز في `style.css` — تأكد فقط من HTML)
- خلفية `#16243B`، نص ثانوي `#CBD2E1`، الشعار والروابط بالأبيض. ✅
- `.footer-container` مع `.container` + padding رأسي `40px`. ✅
- الترتيب: الشعار ← الوصف ← الروابط الستة ← حقوق النشر. ✅
- الروابط تلف بفاصل أفقي `24px` ورأسي `12px`. ✅
- Focus واضح على الخلفية الكحلي. ✅
- نفس الفوتر في الست صفحات من غير نسخ مختلفة. ✅

### ب) المطلوب إضافته في `clubs.css`

#### 1. Hero الصفحة
- العنصر: `<section class="page-hero clubs-hero">` ثم `<div class="container clubs-hero-grid">`.
- `.clubs-hero-grid`: عمودان على الديسكتوب (النص + الميديا) بفاصل مناسب (مثل `48px–64px`) ومحاذاة جيدة، وعمود واحد عند `768px` **النص أولًا ثم الصورة/الميديا تحته** بفاصل `32px`.
- `.clubs-hero-copy`: يحتوي `.eyebrow` (جواه `.eyebrow-dot`) + `h1` + `.page-lead` + `.hero-actions` + `.hero-stats`.
  - `.hero-actions`: صف Flex + `flex-wrap: wrap` + فاصل مناسب (مثل `12px–16px`)، ومسافة فوق (مثل `24px`).
  - `.hero-stats`: شبكة/صف لـ 3 إحصائيات (`<dl>` فيه 3 `<div>` كل واحد فيه `<dt>` رقم و`<dd>` وصف)، ارقام بارزة بلون أساسي/كبير ووصف صغير ثانوي، وتلف بشكل طبيعي على الموبايل.
- `.clubs-hero-media`: الصورة جانبية على الديسكتوب، زوايا ناعمة، `min-width: 0`.
- `.hero-note`: الصندوق الأبيض فوق/جنب الصورة (خلفية بيضاء + ظل/حد خفيف + زوايا + padding) — جواه `.note-icon` + `<p class="page-note">`. النص نفسه يأخذ شكله من `.page-note` في `style.css`.
  - `.note-icon`: أيقونة/رمز صغير بلون أساسي أو خلفية `#EEEDFC`.
- لا تثبت ارتفاع القسم، وتأكد من المحاذاة على 768 و375.

#### 2. شبكة الأندية
- `<section class="section clubs-section" id="clubs">` وفيها `.container`.
- `.section-heading` فيه العنوان + `.result-count` (`8 clubs`).
- `.filter-row` + `.filter-pill` + `.is-active` **من `style.css` — ممنوع إعادة تعريفهم**.
- `<div class="grid grid-3 club-grid">` — **3 أعمدة ديسكتوب**، عمود واحد عند `768px`، 8 أندية.
- كل كارت: `class="card card--interactive club-card"` بنفس ترتيب كارت Home بالظبط:
  `card-media` ← `card-body` (`card-meta` ← `card-title` ← `card-text` ← `card-footer` > `member-count` + `card-link`).
- **ممنوع تعديل أساسيات الكارت هنا** وممنوع نسخة تانية في `home.css`.
- `.card-footer` يلف بشكل طبيعي لو المساحة ضاقت (جاهز في `style.css`).

#### 3. Why Join
- `.why-clubs`: قسم بخلفية ممكن تكون `#F0F2F8` + padding من `.section` (أضف `.section` على العنصر أو padding في `clubs.css`).
- `.why-heading`: تسمية `.eyebrow` + عنوان + `.section-description`.
- `.why-grid`: 3 أعمدة على الديسكتوب، عمود واحد عند `768px` (استخدم `grid grid-3 why-grid` أو Grid في `clubs.css`).
- `.why-card`: 3 بطاقات، كل واحدة فيها `.why-icon` + عنوان + وصف. شكل البطاقة (حد + خلفية بيضاء + زوايا 16px + padding) من عندك في `clubs.css` لأن `.why-card` مش فاريانت من `.card` (مش مطلوب استخدام `.card` هنا).
- `.why-icon`: أيقونة SVG داخل صندوق مناسب (مثل `44px–48px`، خلفية `#EEEDFC`، لون أساسي، زوايا ناعمة، `flex-shrink: 0`) مع التأكد إنها مش بتكسر التخطيط وإن `svg` حجمه مناسب.

#### 4. CTA
- `.clubs-cta`: قسم دعوة لاتخاذ إجراء بخلفية غامقة (بنفسجي أساسي أو كحلي).
- `.cta-inner`: جوه `.container`، padding مناسب، محاذاة مناسبة.
- `.eyebrow-light` من `style.css` (أبيض).
- عنوان + `.cta-text` + `.cta-actions`.
- `.cta-actions`: صف Flex + `flex-wrap: wrap` + فاصل مناسب (الأزرار تلف على الموبايل).
- الأزرار:
  - `Talk to the team →`: `class="btn btn-secondary"` (جاهز في `style.css`).
  - `Browse clubs again`: `class="btn btn-outline-light"` (جاهز في `style.css`).
- **مهم:** على الخلفية الغامقة لازم يبان الـ focus؛ أضف في `clubs.css`:
  ```css
  .clubs-cta .btn:focus-visible {
    outline-color: var(--color-surface);
  }
  ```
  وتأكد إن التباين كافي.

### مراجعة التسليم
- [ ] `clubs-1440.png` / `clubs-768.png` / `clubs-375.png`.
- [ ] كروت الأندية متطابقة في Home و Student Clubs.
- [ ] 8 أندية بنفس كارت `.card`.
- [ ] الفلاتر والعدّاد مستخدمين من `style.css` بدون تكرار.
- [ ] Why / CTA يعملوا بشكل سليم على 768 و375.

---

## 7) التاسك 5: Events — `css/events.css` (الأزرار جاهزة في `style.css`)

- **الصفحة:** `events.html`
- **الملف:** `css/events.css`
- **المسؤول:** الشخص 5
- **المشترك الجاهز:** `card` + `event-card` (فاريانت) + `event-details` (صفحة) و`card-meta` / `card-title` / `card-text` + `result-count` + `btn` + `btn-primary`

### كلاسات الصفحة الخاصة (تُضاف في `events.css`)
`events-section` — `event-list` — `event-date` — `event-month` — `event-day` — `event-year` — `event-details` — `event-meta` — `event-action`

### أ) الأزرار الجاهزة في `style.css` (للمراجعة فقط — ممنوع إعادة تعريفها في `events.css`)
| الكلاس | الشكل |
|---|---|
| `.btn` | أساسي: `min-height: 44px`، زوايا `10px`، انتقال `160ms`، Flex متمركز |
| `.btn-primary` | خلفية بنفسجية `#4E46C8` + نص أبيض |
| `.btn-secondary` | خلفية بيضاء + حد ظاهر + نص أساسي |
| `.btn-text` | نص بنفسجي بدون خلفية |
| `.btn-outline-light` | شفاف + حد ونص فاتح — للخلفيات الغامقة |
| الحالات | `hover` / `focus-visible` (3px + 3px) / `active` / `disabled` و `aria-disabled="true"` |

- استخدم في زر Register: `class="btn btn-primary"`.
- نفس الشكل ينفع لرابط تنقل (`<a>`) أو زر إرسال فورم (`<button>`).

### ب) المطلوب إضافته في `events.css`

#### 1. مقدمة الصفحة
- `.page-hero` + `.page-hero-inner` + `.eyebrow` + `.page-lead` من `style.css`.

#### 2. شريط العنوان والعدد
- `.section-heading` + `.section-description` + `.result-count` (`5 events`) من `style.css`.

#### 3. قائمة الـ 5 أحداث
- `.event-list`: قائمة رأسية (Flex column أو Grid) بفاصل **`20px`** بين الكروت.
- كل حدث: `class="card event-card"` — `.card` يدّي الشكل الأبيض والحد والزوايا والظل، و`.event-card` في `events.css` يدّي:
  - **`padding: 24px`** (لأن كارت الحدث مش فيه `.card-body`).
  - التخطيط الأفقي على الديسكتوب.
- ترتيب عناصر الكارت:
  1. `<time class="event-date">` (بداخله `.event-month` + `.event-day` + `.event-year` + `.sr-only` للتاريخ الكامل)
  2. `.event-details`: `.card-meta` (الفئة) ← `.card-title` (العنوان) ← `.event-meta` (المكان + الوقت) ← `.card-text` (الوصف)
  3. `.event-action`: `<a class="btn btn-primary">Register</a>`

#### 4. شارة التاريخ
- `.event-date`: حوالي **`88 × 98px`** تقريبًا، خلفية **`#EEEDFC`**، نص بلون بنفسجي أساسي، زوايا ناعمة، `flex-shrink: 0`، تستخدم Flex column لتوسيط المحتوى.
- `.event-month`: صغير/عريض (حروف كبيرة أو حجم صغير مناسب).
- `.event-day`: رقم كبير بارز (مثل `28px–32px` عريض).
- `.event-year`: حجم صغير ثانوي/بنفسجي.
- تتوسط رأسيًا مع بداية التفاصيل على الديسكتوب.

#### 5. تفاصيل الحدث
- `.event-details`: `min-width: 0` (مهم لمنع تمدد الشبكة) ومسافات مناسبة بين العناصر.
- `.event-meta`: صف Flex + `flex-wrap: wrap` + فاصل مناسب (مثل `8px 16px`) للمكان والوقت، حجم صغير/لون ثانوي، ولا يخرج عن الكارت.
- `.card-title` / `.card-text` / `.card-meta` من `style.css`.
- العناوين الطويلة تلف طبيعي بدون قص.

#### 6. إجراء الحدث
- `.event-action`: الزر داخله لا يخرج عن الكارت؛ على الديسكتوب يكون في نفس الصف (آخر عمود).
- الزر `.btn .btn-primary` من `style.css`.

#### 7. التخطيط على 3 مقاسات (مهم)
- **ديسكتوب:** التاريخ + التفاصيل + الزر في **نفس الصف**:
  ```css
  display: grid;
  grid-template-columns: auto minmax(0, 1fr) auto;
  gap: 24px;
  align-items: start; /* أو center */
  ```
- **تابلت `@media (max-width: 768px)`:**
  - التاريخ جنب التفاصيل.
  - الزر **تحت التفاصيل** (مش جنبها).
  - مثال: عمودين `auto minmax(0, 1fr)` والـ `.event-action { grid-column: 2; }`.
- **موبايل `@media (max-width: 480px)`:**
  - التاريخ ثم التفاصيل ثم الزر **تحت بعض** (عمود واحد).
  - الفاصل لا يقل عن `16px`.
- الزر ميخرجش عن الكارت على أي مقاس.

### مراجعة التسليم
- [ ] `events-1440.png` / `events-768.png` / `events-375.png`.
- [ ] كل الأحداث تتقرأ بسهولة على التلات مقاسات.
- [ ] زر Register مستخدم `.btn .btn-primary` من `style.css`.
- [ ] الأزرار المشتركة جاهزة لباقي الصفحات بدون تكرار.
- [ ] مفيش تمرير أفقي على 375.

---

## 8) التاسك 6: Contact — `css/contact.css` فقط

- **الصفحة:** `contact.html`
- **الملف:** `css/contact.css` **فقط** (مفيش أي تعديل مطلوب على `style.css` لهذا التاسك)
- **المسؤول:** الشخص 6
- **المشترك المستخدم:** `page-hero` + `page-hero-inner` + `eyebrow` + `page-lead` + `btn` + `btn-primary`

### كلاسات الصفحة الخاصة (تُضاف في `contact.css`)
`contact-section` — `contact-layout` — `contact-form` — `form-field` — `form-control` — `form-note` — `contact-info` — `contact-list` — `contact-label`

### المطلوب إضافته في `contact.css`

#### 1. مقدمة الصفحة
- `.page-hero` + `.page-hero-inner` + `.eyebrow` + `.page-lead` من `style.css`.

#### 2. تخطيط العمودين
- `<section class="section contact-section">` > `<div class="container contact-layout">`.
- `.contact-layout`: عمودان على الديسكتوب + فاصل **`32px`**.
  - `.contact-form`: خلفية بيضاء، عرضه حوالي **`720px`** (نسبة مرنة كبيرة).
  - `.contact-info`: خلفية **`#EEEDFC`**، عرضه حوالي **`448px`**.
  - استخدم نسب مرنة (`fr`) مش عرض ثابت. مثال:
    ```css
    grid-template-columns: minmax(0, 720fr) minmax(0, 448fr);
    ```
- عند **`768px`**: عمود واحد — **النموذج فوق، ومعلومات التواصل تحته**.
- padding البطاقتين: **`32px`** ديسكتوب، و**`24px`** موبايل.
- لا تثبت ارتفاع أي بطاقة.

#### 3. النموذج (`.contact-form`)
- `.contact-form`: خلفية بيضاء + زوايا `16px` + حد خفيف/ظل مناسب + padding `32px` (و`24px` موبايل) + ترتيب رأسي للحقول بفاصل مناسب (مثل `20px`).
- `.form-field`: حقل لكل عنصر (Label فوق الحقل).
- `label`: يظهر فوق الحقل + وزن مناسب (مثل `600`) + مسافة تحت (مثل `8px`) + `display: block`.
- `.form-control` على `input` و `textarea`:
  - `width: 100%`.
  - حد `1px` بلون **`#E3E6EE`** + زوايا **`8px`**.
  - ارتفاع أدنى **`48px`** للحقول.
  - padding مناسب + خلفية بيضاء + `font: inherit` + لون النص.
  - `::placeholder` بلون النص الثانوي.
  - **`:focus-visible`** واضح (المشترك 3px + 3px، وممكن تغيير لون الحد للأساسي).
- `textarea.form-control`: مساحة أكبر (مثل `min-height: 140px`) + **`resize: vertical`** فقط (تمدد رأسي).
- زر الإرسال: `class="btn btn-primary" type="submit"` من `style.css` — مش محتاج تعريف جديد (ممكن `justify-self: flex-start` / `width: fit-content`).
- `.form-note`: جملة صغيرة تحت الزر، مقاس `14/21`، لون ثانوي، مسافة مناسبة.
- النص الطويل يلف من غير تمرير أفقي.

#### 4. بطاقة معلومات التواصل (`.contact-info`)
- خلفية **`#EEEDFC`** + زوايا `16px` + padding `32px` ديسكتوب / `24px` موبايل.
- عنوان البطاقة + وصف قصير.
- `.contact-list`: قائمة معلومات التواصل (Email / Phone / Address) بفاصل رأسي مناسب.
- `.contact-label`: تسمية صغيرة لكل نوع (مثل `14/21`، وزن عريض، لون أساسي أو ثانوي).
- الروابط واضحة وقابلة للاستخدام بالكيبورد (`mailto:` و `tel:`).
- **مهم:** الإيميل والعنوان الطويل لازم يلفوا بدون تمرير أفقي:
  ```css
  .contact-info h2,
  .contact-list,
  .contact-list li,
  .contact-list a {
    min-width: 0;
    overflow-wrap: anywhere;
  }
  ```

#### 5. حالات التركيز والخطأ (Validation)
- **`focus-visible`**: إطار 3px + مسافة 3px (المشترك جاهز، وتأكد إنه واضح على الحقول).
- **الخطأ يظهر بعد تفاعل المستخدم فقط**:
  - استخدم **`:user-invalid`** وليس `:invalid`.
  - **ممنوع** إن كل الحقول الفاضية تظهر بالأحمر أول ما الصفحة تفتح.
- لون خطأ ثابت ومقروء (مثال حدود حمراء مع نمط إضافي إن أمكن).
- لا تعتمد على اللون فقط لشرح الخطأ — لو أمكن إضافة نص/رسالة خطأ مرتبطة بـ `aria-describedby` في HTML أو أيقونة/نص مساعد بجانب الحقل.
- مثال:
  ```css
  .form-control:user-invalid {
    border-color: #B42318;
  }
  ```

#### 6. مراجعة HTML المطلوبة
- [ ] الحقول المطلوبة عليها `required`.
- [ ] حقل الإيميل `type="email"`.
- [ ] **تنبيه:** `CSS` مش بيبعت الرسالة — الإرسال الفعلي محتاج `action` في `<form>` يوجّه لمكان استقبال الرسائل. النموذج الحالي فيه `method="post"` ومحتاج `action` حقيقي عند الربط بالباك إند.
- [ ] الـ `<label for="...">` مرتبط بكل حقل (موجود في HTML النهائي).

### مراجعة التسليم
- [ ] `contact-1440.png` / `contact-768.png` / `contact-375.png`.
- [ ] النموذج قابل للاستخدام بالكيبورد بالكامل.
- [ ] مفيش قص أو تداخل على `375px`.
- [ ] مفيش ظهور أحمر للحقول أول ما الصفحة تفتح.
- [ ] مفيش تمرير أفقي.

---

## 9) جدول الصفحات والمسؤوليات

| # | الصفحة / المهمة | المسؤول | المشترك في `style.css` | ملف الصفحة |
|---|---|---|---|---|
| 1 | الأساس + Home | الشخص 1 | الأساس + Layout (تم ✅) | `css/home.css` ⬜ |
| 2 | Study Resources | الشخص 2 | Cards + Filters (تم ✅) | `css/resources.css` ⬜ |
| 3 | Courses | الشخص 3 | Navbar (تم ✅) | `css/courses.css` ⬜ |
| 4 | Student Clubs | الشخص 4 | Footer (تم ✅) | `css/clubs.css` ⬜ |
| 5 | Events | الشخص 5 | Buttons (تم ✅) | `css/events.css` ⬜ |
| 6 | Contact | الشخص 6 | لا شيء إضافي (يستخدم المشترك) | `css/contact.css` ⬜ |

### جدول كلاسات كل صفحة (المرجع النهائي)
| الصفحة | الكلاسات |
|---|---|
| Home | `hero` / `hero-inner` / `hero-copy` / `hero-media` / `hero-caption` / `page-note` / `services` / `service-grid` / `service-card` / `service-number` / `popular-resources` / `resource-grid` / `find-your-people` / `club-grid` |
| Study Resources | `resources-section` / `search-field` / `search-input` / `resource-grid` |
| Courses | `courses-section` / `course-grid` / `course-meta` / `course-level` / `course-duration` |
| Student Clubs | `clubs-hero` (مع `page-hero`) / `clubs-hero-grid` / `clubs-hero-copy` / `clubs-hero-media` / `hero-actions` / `hero-stats` / `hero-note` / `note-icon` / `clubs-section` / `club-grid` / `why-clubs` / `why-heading` / `why-grid` / `why-card` / `why-icon` / `clubs-cta` / `cta-inner` / `cta-text` / `cta-actions` |
| Events | `events-section` / `event-list` / `event-date` / `event-month` / `event-day` / `event-year` / `event-details` / `event-meta` / `event-action` / `event-card` (مع `card`) |
| Contact | `contact-section` / `contact-layout` / `contact-form` / `form-field` / `form-control` / `form-note` / `contact-info` / `contact-list` / `contact-label` |

---

## 10) التسليم النهائي — Checklist قبل الدمج

### الصور المطلوبة (18 صورة)
مجلد `screenshots/` وفيه لكل صفحة 3 صور على المقاسات `1440px` و `768px` و `375px`:
- [ ] `home-1440.png` / `home-768.png` / `home-375.png`
- [ ] `resources-1440.png` / `resources-768.png` / `resources-375.png`
- [ ] `courses-1440.png` / `courses-768.png` / `courses-375.png`
- [ ] `clubs-1440.png` / `clubs-768.png` / `clubs-375.png`
- [ ] `events-1440.png` / `events-768.png` / `events-375.png`
- [ ] `contact-1440.png` / `contact-768.png` / `contact-375.png`

### فحوصات إلزامية
- [ ] مفيش تمرير أفقي على أي مقاس من التلاتة.
- [ ] مفيش نص مقصوص أو متداخل.
- [ ] كل الروابط بتتنقل بالكيبورد، والـ focus واضح (3px + 3px).
- [ ] النافبار والفوتر بنفس الشكل في الصفحات الست.
- [ ] كل صفحة بتحمّل `css/style.css` الأول ثم ملف صفحتها.
- [ ] مفيش CSS مكرر للكروت أو الأزرار أو الفلاتر في ملفات الصفحات.
- [ ] مفيش JavaScript ولا frameworks.
- [ ] مفيش زرار شكله شغال وملوش وظيفة.
- [ ] كل `.card` معاها الفاريانت الصح، وكل `.btn` معاه الفاريانت الصح.
- [ ] مفيش أي `class` قديم في أي ملف.

### قائمة الأسماء القديمة الممنوع وجودها (من الـ PDF)
```
content
image
student-life-cards
resource-cards
club-cards
courses
hero-lead
book-cover
resource-info
club-image
club-info
club-media
club-tag
club-body
club-desc
join-btn
btn-ghost
section-desc
section-inner
why-inner
active
club-meets
```
> ملاحظة: `content` و`image` ممنوعين كأسماء classes عامة؛ الأسماء المركبة الواضحة زي `hero-copy` و`card-media` هي البدائل المعتمدة.

---

## 11) ترتيب الدمج والمراجعة (من الـ PDF)

1. **الأساس** — الشخص 1: يخلّص `style.css` (الأساس + الأقسام الخمسة الفاضية). ✅ تم تنفيذها كاملة.
2. **الكروت والفلاتر** — الشخص 2: تخلص عشان Home / Courses / Clubs يستخدموها. ✅ جاهزة في `style.css`.
3. **الأزرار** — الشخص 5: تخلص عشان Events / Contact يستخدموها. ✅ جاهزة في `style.css`.
4. **الشغل بالتوازي** — كل شخص يشتغل في ملفه الخاص (ملفات الصفحات الستة) بالتوازي.
5. **المراجعة النهائية** — الشخص 1: التأكد إن الصفحات بتفتح بنفس النافبار والفوتر، مفيش تعارض، ومفيش أسماء قديمة.

> **القاعدة الذهبية:** أي `class` مشترك جديد يحدده صاحبه ويبلّغ الفريق. أي تعديل على الكروت أو الفلاتر يرجع للشخص 2، وأي تعديل على الأزرار يرجع للشخص 5.

---

## 12) سجل المراجعة والتعارضات (Review Log)

### أ) مراجعة HTML الكامل (`/home/elboshy/Documents/Student-Hub-main`) مع `style.css`
- [x] الصفحات الستة موجودة: `index.html` / `resources.html` / `courses.html` / `clubs.html` / `events.html` / `contact.html`.
- [x] ترتيب تحميل CSS صحيح في الستة: `css/style.css` أولًا ثم `css/<page>.css`.
- [x] كل الكلاسات المشتركة المستخدمة في HTML موجودة في `style.css` ومغطاة.
- [x] الكلاسات غير المغطاة في `style.css` هي فقط كلاسات الصفحات المذكورة في هذا التوثيق (`search-field`, `clubs-hero`, `event-date`, `contact-layout` ... إلخ).
- [x] مفيش أي أسماء قديمة (من القائمة الممنوعة) في HTML أو `style.css`، ومفيش IDs مستخدمة للتنسيق.
- [x] `aria-current="page"` موجود على الرابط الصحيح في كل صفحة من الستة.
- [x] `skip-link` مربوط بـ `#main` و`id="main"` موجود في كل الصفحات.
- [x] كل الصور المشار إليها موجودة في مجلد `images/`.
- [x] `style.css` لا يحتوي أي `class` غير مستخدم في HTML.

### ب) التعارضات اللي اتحلت
- **تعارض padding كارت الخدمة:** `home.css` كان فيه `.service-card { padding: var(--space-6); }` ومعاه `.card-body { padding: var(--space-6); }` في `style.css` → المجموع كان **48px padding** بدل 24px.
  - **الحل:** تم حذف قاعدة `padding` من `.service-card` في `/home/elboshy/Documents/Student-Hub-main/css/home.css`، وبقى padding المحتوى 24px من `.card-body` فقط كما هو موثق في هذا الملف.

### ج) ملاحظات مش تعارض لكنها متبقية
- `.hero-copy .btn` في `home.css` محتاج `margin-top: 24px` حسب التوثيق (حاليًا `margin-top: 0`).
- `resources.css` / `courses.css` / `clubs.css` / `events.css` / `contact.css` لسه تعليقات فقط ومحتاجة التنفيذ.
- `form` في `contact.html` فيه `method="post"` لكن محتاج `action` لاستقبال الرسائل فعليًا.

### د) ملاحظة عن النسخة القديمة `/home/elboshy/Student-Hub` (خارج نطاق العمل)
- النسخة اللي في `/home/elboshy/Student-Hub` هي clone من `main` القديم ومش نسخة العمل:
  - ناقصها `resources.html` و`clubs.html`.
  - `index.html` و`courses.html` و`student resource.html` مفيهمش `<link rel="stylesheet">`.
  - `index.html` لسه فيه كلاسات قديمة (`content`, `image`, `student-life-cards`, `resource-cards`, `club-cards`, `book-cover`, `resource-info`, `club-image`, `club-info`) و`courses.html` فيه `class="courses"`.
- لا تستخدمها للشغل؛ نسخة العمل هي `/home/elboshy/Documents/Student-Hub-main`.
