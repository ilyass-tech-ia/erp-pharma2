# ERP Pharma — Collections

نظام تحصيل ومطابقة للصيدليات. ملف واحد، يعمل على الهاتف والحاسوب، مع مزامنة اختيارية إلى Supabase.

> هذا الملف هو المرجع الكامل للمشروع. لا تظهر هذه الشروحات داخل الموقع، حفاظا على واجهة احترافية ونظيفة.

---

## نظرة عامة

يساعد النظام على تسجيل الإيصالات اليومية، ومطابقتها مع فواتير الصيدليات، وتأكيدها، وتصديرها.

- **الواجهة:** ملف واحد `index.html` — عربي، RTL، متجاوب مع الهاتف.
- **التخزين الأساسي:** `localStorage` في المتصفح — يعمل دون إنترنت.
- **التخزين السحابي (اختياري):** Supabase — للمزامنة والنسخ الاحتياطي.
- **الاستضافة المقترحة:** GitHub Pages.

---

## المميزات

### 1. إيصالات سريعة
- إدخال بالمبلغ فقط أو بالرقم فقط. الرقم اختياري.
- بحث حي أثناء الكتابة بالرقم أو بالمبلغ.
- إضافة بـ `Enter`، والانتقال تلقائيا إلى المبلغ التالي.
- حفظ الإدخال عند تحديث الصفحة: لا يضيع ما كتبته إذا حدّثت المتصفح.

### 2. مطابقة ذكية
- الرقم أولى من المبلغ.
- لا تقترح فاتورة تاريخها بعد تاريخ الإيصال.
- الأفضلية للفاتورة التي يأتي الإيصال في نفس يومها أو بعدها بيوم أو يومين.
- عند مطابقة مبلغ، يقترح النظام أرقام الصيدلية المسجلة لاختيار الرقم الذي تم الاستلام منه.
- إذا لم تختر صيدلية، يحفظ النظام أفضل 5 مرشحين مع الإيصال لتختار منهم لاحقا.

### 3. مراجعة بالكيبورد
- جدول مضغوط: سطر واحد لكل إيصال.
- `Tab` للتنقل بين المقترحات والسطور، `↑ ↓` لاختيار سطر.
- `O` أو `→` للتأكيد، `N` أو `←` للحذف.
- `OK` يقفل الفاتورة إذا كان المبلغ مساويا أو قريبا. القريب = فرق لا يتجاوز `500 MRU` أو `2%` من مبلغ الفاتورة، أيهما أكبر. إذا كان الفرق أكبر، يسأل قبل القفل.
- `NO` يحذف الإيصال فقط، ولا يحذف الصيدلية ولا الهاتف.

### 4. بيانات تراكمية
- رفع الفواتير تراكمي: ملف كل يوم يضاف إلى القديم دون حذف.
- منع التكرار حسب رقم الفاتورة، وحسب الهاتف بعد التنظيف.
- تصدير اليوم / الشهر / الكل إلى Excel.

### 5. تنظيف الهاتف
- إزالة كل ما ليس رقما، وإزالة بادئة `00222` أو `222`، والاحتفاظ بآخر 8 أرقام.
- مثال: `+222 36541234` و `0022236541234` و `2236541234` تصبح `36541234`.

---

## بنية المشروع

```
ERP-Pharma/
├── index.html   # التطبيق كاملا — الواجهة والمنطق
└── README.md    # هذا الملف — التوثيق الكامل
```

لا توجد خطوة بناء. `index.html` يعمل مباشرة.

---

## التشغيل محليا

### الطريقة 1: فتح مباشر
1. افتح مجلد المشروع.
2. افتح `index.html` في المتصفح.

### الطريقة 2: VS Code + Live Server (موصى بها)
1. افتح المجلد في VS Code.
2. ثبّت إضافة **Live Server**.
3. اضغط بزر الفأرة الأيمن على `index.html` ثم **Open with Live Server**.

---

## ربط GitHub بـ Supabase

الفكرة الأساسية: **GitHub يستضيف الواجهة، و Supabase يستضيف قاعدة البيانات.**

```
المتصفح  →  GitHub Pages (index.html)  →  HTTPS + Anon Key  →  Supabase (Postgres + RLS)
```

لا يتواصل GitHub مباشرة مع Supabase. المتصفح هو الذي يتصل بـ Supabase عندما يفتح الموقع المستضاف على GitHub.

### الخطوة 1 — إنشاء مستودع GitHub

1. أنشئ مستودعا جديدا على GitHub، مثلا `erp-pharma`.
2. ارفع الملفين `index.html` و `README.md` إلى المستودع.
3. لا ترفع أي ملف يحتوي على مفتاح سري.

```bash
git init
git add index.html README.md
git commit -m "ERP Pharma — Collections"
git branch -M main
git remote add origin https://github.com/<username>/erp-pharma.git
git push -u origin main
```

### الخطوة 2 — تفعيل GitHub Pages

1. من المستودع: **Settings → Pages**.
2. **Source:** Deploy from a branch.
3. **Branch:** `main` — **Folder:** `/ (root)`.
4. احفظ. سيصبح الرابط: `https://<username>.github.io/erp-pharma/`

### الخطوة 3 — إنشاء مشروع Supabase

1. من [supabase.com](https://supabase.com) أنشئ مشروعا جديدا.
2. من لوحة المشروع: **SQL Editor → New query**، ثم نفّذ SQL الموجود في الموقع: **الإعداد → SQL — إنشاء الجداول**.
3. أو نفّذ هذا المختصر:

```sql
create table if not exists pharmacies (
  id uuid primary key default gen_random_uuid(),
  name text not null,
  phone_cleaned text not null unique,
  phone_raw text,
  owner_name text,
  created_at timestamptz default now()
);

create table if not exists invoices (
  id text primary key,
  pharmacy_name text not null,
  amount numeric not null,
  date date not null,
  paid boolean default false,
  created_at timestamptz default now()
);

create table if not exists receipts (
  id text primary key,
  date date not null,
  amount numeric not null,
  phone_raw text,
  phone_cleaned text,
  pharmacy_name text,
  invoice_id text,
  match_type text,
  status text,
  explanation text,
  created_at timestamptz default now()
);

create table if not exists confirmed (
  id text primary key,
  date date,
  amount numeric,
  phone_raw text,
  phone_cleaned text,
  pharmacy_name text,
  invoice_id text,
  close_note text,
  confirmed_at timestamptz
);
```

### الخطوة 4 — ربط الموقع بـ Supabase

1. من Supabase: **Settings → API**، انسخ **Project URL** و **Anon / Publishable Key**.
2. افتح الموقع (محليا أو من GitHub Pages).
3. اذهب إلى **الإعداد → Supabase**، الصق الـ URL والمفتاح، ثم **حفظ واتصال**.
4. تحقق من ظهور حالة **متصل**.

> **مهم — الأمان:** المفتاح لا يكتب داخل `index.html` ولا يرفع إلى GitHub. يدخله المستخدم داخل الموقع فقط، ويحفظ في متصفحه (`localStorage`). إذا تسرب مفتاح سابقا، أنشئ مفتاحا جديدا من Supabase واستبدله.

### الخطوة 5 — سياسات الأمان RLS

للتطوير، يمكن تفعيل RLS مع سياسات تسمح بالقراءة والكتابة للمفتاح المجهول. للإنتاج، قيّد السياسات حسب الحاجة، ولا تستخدم `service_role` في الواجهة أبدا.

```sql
alter table pharmacies enable row level security;
alter table invoices enable row level security;
alter table receipts enable row level security;
alter table confirmed enable row level security;

create policy "allow anon all" on pharmacies for all to anon using (true) with check (true);
create policy "allow anon all" on invoices for all to anon using (true) with check (true);
create policy "allow anon all" on receipts for all to anon using (true) with check (true);
create policy "allow anon all" on confirmed for all to anon using (true) with check (true);
```

### الخطوة 6 — التحديث بعد التعديل

كل تعديل على `index.html` يرفع إلى GitHub، ويظهر تلقائيا على رابط GitHub Pages خلال دقيقة تقريبا.

```bash
git add index.html
git commit -m "تحديث"
git push
```

---

## الاستخدام اليومي

1. افتح **إيصال جديد**.
2. أدخل تاريخ الإيصال، ثم المبلغ، ثم الرقم إذا كان متوفرا.
3. اضغط `Enter`. يظهر الإيصال في جدول اليوم.
4. كرر حتى تنتهي من كل الإيصالات.
5. راجع الجدول: اضغط على سطر لتحديده، ثم `O` للتأكيد أو `N` للحذف.
6. إذا كان الإيصال بلا صيدلية، اضغط مرتين على السطر، اختر من المرشحين أو من الأرقام المقترحة، ثم أكّد.
7. صدّر اليوم من **المؤكدة والتصدير**.

---

## نموذج البيانات

### الصيدليات `pharmacies`
| الحقل | النوع | ملاحظة |
|---|---|---|
| `name` | text | اسم الصيدلية |
| `phone_cleaned` | text | آخر 8 أرقام — فريد |
| `phone_raw` | text | كما أدخل |
| `owner_name` | text | اختياري |

### الفواتير `invoices`
| الحقل | النوع | ملاحظة |
|---|---|---|
| `id` | text | رقم الفاتورة — المفتاح الأساسي |
| `pharmacy_name` | text | اسم الصيدلية |
| `amount` | numeric | مبلغ الفاتورة |
| `date` | date | تاريخ الفاتورة |
| `paid` | boolean | مقفلة أم مفتوحة |

### الإيصالات `receipts`
| الحقل | النوع | ملاحظة |
|---|---|---|
| `id` | text | معرف داخلي |
| `date` | date | تاريخ الإيصال — تاريخ الوصول |
| `amount` | numeric | مبلغ الإيصال |
| `phone_cleaned` | text | اختياري |
| `pharmacy_name` | text | قد يكون فارغا حتى الاختيار |
| `invoice_id` | text | الفاتورة المرشحة |
| `candidates` | json | أفضل 5 مرشحين |
| `status` | text | `Suggested Confirmed` / `Needs Confirmation` / `Unknown` |

---

## قواعد المطابقة — ملخص

1. **الرقم أولى من المبلغ.** صيدلية الرقم تبقى، حتى لو طابق المبلغ فاتورة صيدلية أخرى.
2. **لا فاتورة بعد الإيصال.** يستبعد كل فاتورة تاريخها بعد تاريخ الإيصال.
3. **القرب الزمني أولى.** نفس اليوم > بعد يوم > بعد يومين > بعد ذلك.
4. **القرب في المبلغ.** مطابق تماما > قريب ضمن `max(500, 2%)` > غير ذلك.
5. **الترتيب النهائي** يجمع النقاط ويأخذ أفضل 5 مرشحين.

---

## ملاحظات تقنية

- لا توجد تبعيات بناء. كل شيء في `index.html`.
- يعمل دون إنترنت في الوضع المحلي.
- `localStorage` مفتاحه `pharmaDB` للبيانات، و `pharmaDraft` للمسودة غير المحفوظة.
- المسودة تحفظ: التاريخ، المبلغ، الهاتف، حقول الصيدلية الجديدة، وحقول البحث — وتستعاد عند تحديث الصفحة.
- عند تسرب مفتاح Supabase، أعد إنشاء المفتاح من لوحة Supabase واستبدله من إعدادات الموقع.

---

## الترخيص

للاستخدام الداخلي.
