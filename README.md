# 🚀 موقع مدرسة مشيرفة - الخيار الثاني (Netlify CMS)

## 📋 نظرة عامة
نظام إدارة محتوى احترافي باستخدام Netlify CMS مع:
- ✅ واجهة CMS احترافية جاهزة
- ✅ مصادقة آمنة عبر GitHub OAuth
- ✅ رفع صور مباشر
- ✅ معاينة قبل النشر
- ✅ سجل كامل للتغييرات

---

## 🔧 المتطلبات الأساسية

1. **حساب GitHub** (لديك بالفعل ✅)
2. **حساب Netlify** (مجاني - سننشئه معاً)
3. **30 دقيقة وقت** للإعداد

---

## 🚀 خطوات التثبيت التفصيلية

### الخطوة 1: إنشاء Repository على GitHub

1. اذهب إلى [GitHub](https://github.com)
2. اضغط على **New Repository** (المستودع الجديد)
3. املأ البيانات:
   - **Repository name:** `mushirfa-school-cms`
   - **Description:** `موقع مدرسة مشيرفة - نظام CMS`
   - اختر **Public**
   - ✅ أضف README
4. اضغط **Create repository**

### الخطوة 2: رفع ملفات المشروع

```bash
# في الترمينال
cd option2
git init
git add .
git commit -m "Initial commit with Netlify CMS"
git branch -M main
git remote add origin https://github.com/USERNAME/mushirfa-school-cms.git
git push -u origin main
```

### الخطوة 3: إنشاء حساب Netlify

1. اذهب إلى [Netlify.com](https://netlify.com)
2. اضغط **Sign Up**
3. اختر **Sign up with GitHub**
4. سجل الدخول بحساب GitHub
5. اسمح لـ Netlify بالوصول

### الخطوة 4: ربط المستودع بـ Netlify

1. في لوحة Netlify، اضغط **Add new site**
2. اختر **Import an existing project**
3. اختر **GitHub**
4. اختر مستودع `mushirfa-school-cms`
5. اترك الإعدادات الافتراضية
6. اضغط **Deploy site**

🎉 سيبدأ Netlify في بناء موقعك (يستغرق 2-3 دقائق)

### الخطوة 5: تفعيل Netlify Identity

1. في لوحة موقعك على Netlify
2. اذهب إلى **Site settings** > **Identity**
3. اضغط **Enable Identity**
4. تحت **Registration preferences**:
   - اختر **Invite only** (دعوة فقط)
5. تحت **External providers**:
   - فعّل **GitHub**
6. احفظ التغييرات

### الخطوة 6: تفعيل Git Gateway

1. في نفس صفحة **Identity**
2. اذهب إلى **Services** > **Git Gateway**
3. اضغط **Enable Git Gateway**

### الخطوة 7: إنشاء مستخدم

1. في **Identity** tab
2. اضغط **Invite users**
3. أدخل بريدك الإلكتروني
4. ستصلك دعوة عبر البريد
5. افتح الرابط واكمل إنشاء الحساب

---

## 🎨 الوصول إلى لوحة التحكم

بعد اكتمال الخطوات:

1. **رابط الموقع:** `https://YOUR-SITE.netlify.app`
2. **رابط لوحة التحكم:** `https://YOUR-SITE.netlify.app/admin`

### تسجيل الدخول:
- اضغط **Login with Netlify Identity**
- أدخل بريدك الإلكتروني وكلمة المرور
- ستدخل مباشرة إلى لوحة التحكم! 🎉

---

## 📁 هيكل المشروع

```
mushirfa-school-cms/
├── index.html              # الصفحة الرئيسية
├── admin/
│   ├── index.html          # صفحة تسجيل دخول CMS
│   └── config.yml          # إعدادات Netlify CMS
├── _posts/                 # المقالات والمحتوى
├── images/                 # الصور
├── css/
│   └── style.css           # التنسيقات
└── README.md               # هذا الملف
```

---

## 🎯 استخدام لوحة التحكم

### إضافة قسم جديد
1. اذهب إلى **Collections** في القائمة
2. اختر **Posts** (أو أي قسم)
3. اضغط **New Post**
4. املأ البيانات
5. اضغط **Save** ثم **Publish**

### رفع صورة
1. في محرر المحتوى
2. اضغط على أيقونة **Image**
3. اختر **Upload**
4. اختر الصورة من جهازك
5. ستُرفع تلقائياً إلى GitHub

### معاينة قبل النشر
1. بعد التعديل، اضغط **Save**
2. الحالة ستكون **Draft** (مسودة)
3. لمعاينة، افتح في تبويب جديد
4. إذا راضٍ، اضغط **Publish**

### التراجع عن تغيير
1. اذهب إلى GitHub Repository
2. تحت **Commits**، شاهد التاريخ
3. يمكنك Revert أي commit

---

## 🔧 تخصيص config.yml

ملف `admin/config.yml` هو قلب النظام. يمكنك:

### تغيير الأقسام المتاحة
```yaml
collections:
  - name: "achievements"
    label: "الإنجازات"
    folder: "_achievements"
    create: true
    fields:
      - {label: "العنوان", name: "title", widget: "string"}
      - {label: "المحتوى", name: "body", widget: "markdown"}
```

### إضافة أنواع محتوى جديدة
```yaml
  - name: "teachers"
    label: "المعلمون"
    folder: "_teachers"
    fields:
      - {label: "الاسم", name: "name", widget: "string"}
      - {label: "المادة", name: "subject", widget: "string"}
      - {label: "الصورة", name: "image", widget: "image"}
```

---

## 🌟 الميزات المتقدمة

### 1. إضافة مستخدمين جدد
- في Netlify Dashboard > Identity
- اضغط **Invite users**
- أدخل بريد المستخدم الجديد

### 2. صلاحيات المستخدمين
- **Admin:** كامل الصلاحيات
- **Editor:** تحرير فقط
- (يُعد في `config.yml`)

### 3. Workflows (تدفق العمل)
```yaml
publish_mode: editorial_workflow
```
يفعّل:
- Draft (مسودة)
- In Review (قيد المراجعة)
- Ready (جاهز للنشر)

### 4. Media Library (مكتبة الوسائط)
```yaml
media_folder: "images/uploads"
public_folder: "/images/uploads"
```

---

## 🔐 الأمان

### حماية لوحة التحكم
- ✅ مصادقة عبر Netlify Identity
- ✅ OAuth مع GitHub
- ✅ HTTPS تلقائي
- ✅ دعوات محدودة

### النسخ الاحتياطي
- كل تغيير محفوظ في Git
- تاريخ كامل للتعديلات
- يمكن التراجع دائماً

---

## 🚨 حل المشاكل الشائعة

### المشكلة: "Login failed"
**الحل:**
1. تأكد من تفعيل Identity
2. تأكد من تفعيل Git Gateway
3. جرّب تسجيل الخروج والدخول مرة أخرى

### المشكلة: "Can't upload images"
**الحل:**
1. تحقق من مجلد `images/uploads` موجود
2. تحقق من إعدادات media_folder في config.yml

### المشكلة: "Changes not appearing"
**الحل:**
1. انتظر 1-2 دقيقة لإعادة البناء
2. امسح cache المتصفح (Ctrl+F5)

---

## 💰 التكلفة

| الخدمة | المجاني | المدفوع |
|--------|---------|---------|
| Netlify | ✅ 100 GB/شهر | $19/شهر (Pro) |
| GitHub | ✅ مستودعات عامة غير محدودة | $4/شهر (خاصة) |
| **المجموع** | **0$** مجاني تماماً! | حسب الحاجة |

للمدارس، **الخطة المجانية أكثر من كافية!** ✅

---

## 📚 مصادر إضافية

- [توثيق Netlify CMS](https://www.netlifycms.org/docs/)
- [توثيق Netlify](https://docs.netlify.com)
- [مجتمع Netlify](https://answers.netlify.com)

---

## 🎓 دروس فيديو مقترحة

ابحث على YouTube:
- "Netlify CMS tutorial"
- "How to use Netlify CMS"
- "Netlify Identity setup"

---

## ✅ Checklist للتأكد من نجاح التثبيت

- [ ] المستودع منشأ على GitHub
- [ ] الموقع يعمل على Netlify
- [ ] Netlify Identity مفعّل
- [ ] Git Gateway مفعّل
- [ ] مستخدم واحد على الأقل مُنشأ
- [ ] يمكنني الدخول إلى `/admin`
- [ ] يمكنني إضافة محتوى جديد
- [ ] يمكنني رفع صورة
- [ ] التغييرات تظهر على الموقع

---

## 📞 الدعم

إذا واجهتك مشكلة:
1. راجع قسم **حل المشاكل** أعلاه
2. تحقق من [Netlify Status](https://www.netlifystatus.com)
3. تواصل معي للمساعدة

---

## 🎉 الخطوة التالية

بعد التثبيت:
1. خصص `config.yml` حسب احتياجاتك
2. ابدأ بإضافة محتوى
3. ادعُ أعضاء الفريق
4. استمتع بنظام CMS احترافي!

---

© 2025 - موقع مدرسة مشيرفة مع Netlify CMS
