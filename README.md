# 📚 نظام تعلم الإنجليزية اليومي — مجاني 100%

نظام مؤتمت يرسل لك **10 كلمات إنجليزية يومياً** عبر GitHub Issues.
يعمل بـ **Google Gemini** المجاني — لا يحتاج بطاقة بنكية.

---

## ⚙️ خطوات الإعداد

### 1️⃣ احصل على مفتاح Gemini المجاني
1. اذهب إلى [aistudio.google.com](https://aistudio.google.com)
2. سجّل بحساب Google العادي
3. اضغط **Get API Key** ← **Create API key**
4. انسخ المفتاح واحفظه

### 2️⃣ أنشئ Repository على GitHub
- اذهب إلى [github.com/new](https://github.com/new)
- اسمه: `english-daily`
- اضغط **Create repository**

### 3️⃣ ارفع الملفات
ارفع محتوى هذا المجلد كاملاً داخل الـ Repository

### 4️⃣ أضف مفتاح Gemini كـ Secret
1. **Settings** ← **Secrets and variables** ← **Actions**
2. اضغط **New repository secret**
3. الاسم: `GEMINI_API_KEY`
4. القيمة: المفتاح الذي نسخته في الخطوة 1
5. اضغط **Add secret**

### 5️⃣ فعّل وجرّب
1. اذهب إلى تبويب **Actions**
2. اضغط **Enable Actions**
3. اختر **كلمات إنجليزية يومية** ← **Run workflow**
4. انتظر دقيقة → ستجد Issue جديد بالكلمات! 🎉

---

## 📱 استقبال الكلمات على هاتفك

1. حمّل تطبيق **GitHub** من Play Store
2. افتح الـ Repository
3. اضغط **Watch** ← **Issues** لتفعيل الإشعارات
4. ستصلك إشعار كل يوم الساعة **8 صباحاً** تلقائياً

---

## 💰 التكلفة
| الخدمة | التكلفة |
|--------|---------|
| GitHub Actions | مجاني |
| Google Gemini API | مجاني (1500 طلب/يوم) |
| **الإجمالي** | **$0** |
