# 🚀 دليل رفع موقع Athlead على GitHub Pages

دليل خطوة بخطوة (بالعربي والإنجليزي) لرفع الموقع وتحصل على لينك جاهز للمشاركة.

---

## 📋 المتطلبات

قبل ما نبدأ، تأكد عندك:
- [ ] حساب GitHub مجاني → [github.com](https://github.com/signup)
- [ ] متصفح ويب (Chrome / Edge / Firefox)
- [ ] **بدون حاجة لتنزيل Git** — رح نستعمل واجهة GitHub مباشرة

---

## 🪜 الخطوات (15 دقيقة)

### **الخطوة 1: إنشاء Repository جديد**

1. سجل دخول على [github.com](https://github.com)
2. اضغط على زر **"+"** فوق على اليمين → اختر **"New repository"**
3. عبّي البيانات التالية:

| الحقل | القيمة |
|---|---|
| **Repository name** | `athlead` (أو أي اسم تريده) |
| **Description** (اختياري) | `Science-based lifting community by Nabeel Tawabini` |
| **Public / Private** | اختر **Public** (مهم — Pages المجاني للـ public فقط) |
| **Add a README** | ❌ اتركه فارغ (عندنا README جاهز) |
| **gitignore / License** | ❌ اتركهم None |

4. اضغط **"Create repository"**

---

### **الخطوة 2: رفع ملفات الموقع**

1. في صفحة الـ repository الجديد، اضغط على الرابط: **"uploading an existing file"**
   (ستجده في رسالة "Quick setup")

2. افتح مجلد المشروع: `C:\Users\user\Desktop\Athlead-byNabeel\`

3. **اسحب وأفلت** الملفات التالية في صفحة GitHub:
   - `index.html` ← **الموقع نفسه**
   - `README.md` ← **الشرح**
   - `DEPLOYMENT.md` ← **هذا الدليل**
   - `Muscle_Functions.json` ← **البيانات**
   - `Muscle_Functions.xlsx` ← **النسخة الأصلية**

4. تحت الملفات، في خانة **"Commit changes"**:
   - **Title:** `Initial commit - Athlead launch`
   - اترك الباقي كما هو

5. اضغط **"Commit changes"** (الزر الأخضر)

✅ ملفاتك الآن مرفوعة على GitHub!

---

### **الخطوة 3: تفعيل GitHub Pages**

1. في الـ repository، اضغط على تبويب **"Settings"** (فوق على اليمين)

2. من القائمة الجانبية اليسرى، اضغط على **"Pages"**

3. تحت **"Build and deployment"**:

   | الإعداد | الاختيار |
   |---|---|
   | **Source** | Deploy from a branch |
   | **Branch** | `main` |
   | **Folder** | `/ (root)` |

4. اضغط **"Save"**

5. ⏳ انتظر **1-3 دقائق** عشان GitHub ينشر الموقع

---

### **الخطوة 4: الحصول على اللينك**

1. ارجع لنفس صفحة **Settings → Pages**
2. ستظهر رسالة خضراء:
   > ✅ **Your site is live at** `https://[username].github.io/athlead/`

3. **اضغط على اللينك** للتأكد إنه شغال

🎉 **مبروك! الموقع الآن online!**

---

## 🔗 شكل اللينك النهائي

سيكون بهذا الشكل:
```
https://YOUR-GITHUB-USERNAME.github.io/athlead/
```

**أمثلة:**
- لو username: `nabeel-tawabini`
  → اللينك: `https://nabeel-tawabini.github.io/athlead/`
- لو username: `athlead-fit`
  → اللينك: `https://athlead-fit.github.io/athlead/`

---

## 📱 ضع اللينك على Instagram Bio

1. افتح Instagram
2. **Profile → Edit Profile**
3. في خانة **"Website"** الصق اللينك
4. احفظ

✅ كل اللي يضغط على اللينك من البايو راح يفتح الموقع مباشرة!

---

## 🌐 (اختياري) ربط Domain خاص (مثل `athlead.com`)

لو تريد domain احترافي بدل لينك GitHub الطويل:

### **الخطوة 1: شراء Domain**
- [Namecheap](https://www.namecheap.com) (~$10/سنة)
- [GoDaddy](https://www.godaddy.com)
- [Google Domains](https://domains.google)

### **الخطوة 2: إعدادات DNS**
في لوحة تحكم Domain، أضف هذه الـ A Records:
```
185.199.108.153
185.199.109.153
185.199.110.153
185.199.111.153
```
وأضف **CNAME**:
```
www → YOUR-USERNAME.github.io
```

### **الخطوة 3: GitHub Settings**
في **Settings → Pages → Custom domain**:
- اكتب: `athlead.com` (أو الـ domain اللي اشتريته)
- اضغط Save
- ✅ فعّل **"Enforce HTTPS"** بعد ساعة من تغيير DNS

---

## 🔧 تحديث الموقع لاحقاً

كل ما تريد تعدّل:

### **الطريقة السهلة (من المتصفح):**
1. روح للـ repository على GitHub
2. اضغط على `index.html`
3. اضغط أيقونة القلم ✏️ (Edit)
4. عدّل الكود
5. اضغط **"Commit changes"**
6. ⏳ خلال دقيقتين، التحديث يظهر على الموقع المباشر

### **رفع الملفات الجديدة (مثل ملفات Excel للجداول):**

1. **أنشئ مجلد files أولاً:**
   - في الـ repo اضغط **"Add file"** → **"Create new file"**
   - في خانة الاسم اكتب: `files/.gitkeep`
   - Commit changes

2. **ارفع ملفات Excel:**
   - افتح المجلد `files/`
   - اضغط **"Add file"** → **"Upload files"**
   - ارفع `FBEOD.xlsx`, `UL.xlsx`, إلخ
   - Commit changes

3. **عدّل الـ index.html:**
   - افتح `index.html` للتعديل
   - ابحث عن `[DOWNLOAD LINK 1]` (Ctrl+F)
   - غيّر `href="#"` إلى `href="files/FBEOD.xlsx"`
   - كرر للـ 4 ملفات
   - Commit

---

## ❓ مشاكل شائعة وحلولها

| المشكلة | الحل |
|---|---|
| الموقع يطلع 404 | انتظر 5 دقائق، GitHub يحتاج وقت لأول نشر |
| التعديلات ما تظهر | اضغط `Ctrl+Shift+R` لتحديث Cache المتصفح |
| Pages tab مو موجود | تأكد إن الـ repo **Public** (مو Private) |
| اللينك يفتح صفحة README | تأكد إن الملف اسمه `index.html` بالضبط (حروف صغيرة) |
| الـ Favicon ما يظهر | امسح cache المتصفح وأعد التحميل |

---

## ✅ Checklist نهائي قبل الإطلاق

- [ ] الموقع يفتح بدون أخطاء
- [ ] جربت الموقع على الموبايل (responsive)
- [ ] زر Discord يعمل ويفتح السيرفر الصحيح
- [ ] Movement Explorer يعرض الـ anatomy SVGs
- [ ] حاسبة TDEE تطلع نتائج صحيحة
- [ ] الـ Macro Card يطلع PNG
- [ ] اللينك مضاف لـ Instagram bio
- [ ] (اختياري) شاركت اللينك في Discord/Stories

---

## 🎯 خطوات ما بعد الإطلاق

1. **شارك على Stories** بنفس الـ Macro Card اللي طلع من الموقع
2. **ضيف اللينك** لـ Instagram bio
3. **في Discord** اعمل announcement عن الموقع الجديد
4. **اطلب feedback** من 5-10 أعضاء قبل ما تنشر بشكل واسع
5. **احفظ نسخة احتياطية** من ملفات الكود على جهازك

---

## 🆘 محتاج مساعدة؟

- [GitHub Pages Documentation](https://docs.github.com/pages)
- [GitHub Community Forum](https://github.community)

**Built by Nabeel Tawabini · Powered by science · Ready to launch 🚀**
