<div dir="rtl">

# التشغيل من Android Studio و IntelliJ

> 🟢 مبتدئ

---

## المتطلبات

- Android Studio أو IntelliJ IDEA مثبت على جهازك
- **Flutter plugin** مثبت في الـ IDE

---

## الخطوة الأولى: تثبيت Flutter Plugin

1. افتح **Android Studio**
2. روح لـ **Settings** (أو **Preferences** على macOS)
3. اختار **Plugins** من القائمة الجانبية
4. ابحث عن **Flutter**
5. اضغط **Install** وأعد تشغيل الـ IDE

> 💡 **ملاحظة:** تثبيت Flutter plugin بيثبت Dart plugin تلقائياً.

---

## الخطوة الثانية: تشغيل الـ App

1. افتح مشروع Flutter في Android Studio
2. تأكد إن في device متصل (emulator أو جهاز حقيقي)
3. اضغط زرار **Run** ▶ أو **Debug** 🐛 من الـ toolbar

---

## الخطوة الثالثة: فتح DevTools

بعد ما الـ app اشتغل، في 3 طرق تفتح DevTools:

### الطريقة الأولى: من الـ Run View
في تبويبة **Run** اللي بتظهر في أسفل الـ IDE:

![Open DevTools from Run view](https://docs.flutter.dev/assets/images/docs/tools/devtools/android_studio_open_devtools.png)

اضغط على زرار **Open DevTools** في الـ toolbar.

### الطريقة الثانية: من الـ Debug View
لو شغّلت الـ app في **Debug mode**، في تبويبة **Debug** اضغط **Open DevTools**.

### الطريقة الثالثة: من Find Action
1. افتح **Find Action**:
   - macOS: `Cmd + Shift + A`
   - Windows/Linux: `Ctrl + Shift + A`
2. ابحث عن **Open DevTools**
3. اضغط **Enter**

> 💡 **ملاحظة:** لو فتحت DevTools من غير ما يكون في app شغّال، هيظهرلك dialog تكتب فيه الـ service protocol port عشان تتصل بـ app شغّال.

---

## النتيجة

DevTools هيفتح في **browser** تلقائياً وهيكون متصل بالـ app اللي شغّاله.

---

## مصادر

- [Run DevTools from Android Studio](https://docs.flutter.dev/tools/devtools/android-studio) — التوثيق الرسمي

---

← [فهرس الفصل](./README.md) | [VS Code](./02-vscode.md) →

</div>
