<div dir="rtl">

<div align="center">

# توثيق Flutter DevTools بالعربي

**دليلك الشامل لأدوات تطوير Flutter — من الصفر للاحتراف**

[![Flutter DevTools](https://img.shields.io/badge/Flutter-DevTools-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://docs.flutter.dev/tools/devtools)
[![اللغة العربية](https://img.shields.io/badge/اللغة-العربية-green?style=for-the-badge)](#)
[![License CC-BY-4.0](https://img.shields.io/badge/License-CC--BY--4.0-blue?style=for-the-badge)](./LICENSE)
[![الملفات](https://img.shields.io/badge/الملفات-29_ملف-orange?style=for-the-badge)](#)
[![الصور](https://img.shields.io/badge/الصور-75_صورة-purple?style=for-the-badge)](#)

<br>

[📖 ابدأ من هنا](./docs/00-overview/01-what-is-devtools.md) &nbsp;·&nbsp;
[🗺️ فهرس كامل](./INDEX.md) &nbsp;·&nbsp;
[🤝 ساهم معنا](./CONTRIBUTING.md)

</div>

---

## ما هو هذا المشروع؟

هذا توثيق شامل بالعربي لـ **Flutter DevTools** — مجموعة أدوات الأداء والتصحيح والتحليل الرسمية من Flutter وDart.

الهدف: تقديم مرجع عربي احترافي يعكس المصدر الرسمي بالكامل، مع شرح واضح وأمثلة عملية وسيناريوهات حقيقية من التطوير.

---

## ماذا ستتعلم؟

<div align="center">

| الأداة | ماذا تحل؟ |
|--------|-----------|
| 🔍 **Flutter Inspector** | تشخيص مشاكل الـ layout وفحص الـ widget tree |
| ⚡ **Performance View** | اكتشاف الـ jank وتحليل كل frame |
| 🧠 **CPU Profiler** | معرفة أي function بتاخد أكتر وقت معالجة |
| 💾 **Memory View** | كشف memory leaks وتحليل استهلاك الذاكرة |
| 🌐 **Network View** | مراقبة كل HTTP request وresponse |
| 📦 **App Size Tool** | تحليل حجم الـ APK/IPA وتصغيره |
| 🔗 **Deep Links Validator** | التحقق من صحة deep links على Android وiOS |
| 🐛 **Debugger** | التصحيح خطوة بخطوة مع breakpoints |
| 📋 **Logging View** | مشاهدة كل الـ logs في مكان واحد |
| 🧩 **DevTools Extensions** | أدوات إضافية من أصحاب الـ packages |

</div>

---

## عندك مشكلة؟ استخدم إيه؟

| المشكلة | الأداة المناسبة |
|---------|----------------|
| التطبيق بيقطع أو فيه jank | [Performance View](./docs/03-performance/01-performance-view.md) |
| الـ UI مش بيظهر صح | [Flutter Inspector](./docs/02-inspector/01-flutter-inspector.md) |
| استهلاك ذاكرة عالي أو memory leak | [Memory View](./docs/03-performance/03-memory-view.md) |
| المعالج مشغول بأكتر من اللازم | [CPU Profiler](./docs/03-performance/02-cpu-profiler.md) |
| API requests بتتأخر أو بتفشل | [Network View](./docs/05-analysis/01-network.md) |
| حجم الـ app أكبر من اللازم | [App Size Tool](./docs/05-analysis/02-app-size.md) |
| Deep links مش بتفتح | [Deep Links Validator](./docs/05-analysis/03-deep-links.md) |
| عايز تتتبع الكود سطر بسطر | [Debugger](./docs/04-debugging/01-debugger.md) |
| عايز تشوف الـ logs والـ errors | [Logging View](./docs/04-debugging/03-logging.md) |
| package معين عنده DevTools tool | [Extensions](./docs/06-extensions/01-extensions.md) |

---

## هيكل التوثيق

```
📁 docs/
├── 🟢 00-overview/       ما هو DevTools + خريطة الأدوات + دليل القرار
├── 🟢 01-setup/          الإعداد على Android Studio + VS Code + CLI
├── 🟡 02-inspector/      Flutter Inspector بالتفصيل
├── 🟠 03-performance/    Performance + CPU Profiler + Memory View
├── 🟠 04-debugging/      Debugger + Console + Logging View
├── 🟡 05-analysis/       Network + App Size + Deep Links
├── 🔴 06-extensions/     DevTools Extensions
└── 📊 07-appendix/       Keyboard Shortcuts + Release Notes + مصادر
```

> 🟢 مبتدئ · 🟡 متوسط · 🟠 متقدم · 🔴 خبير

---

## من أين تبدأ؟

**لو جديد على DevTools:**
1. [ما هو Flutter DevTools؟](./docs/00-overview/01-what-is-devtools.md)
2. [إعداد DevTools مع VS Code](./docs/01-setup/02-vscode.md)
3. [ال Flutter Inspector](./docs/02-inspector/01-flutter-inspector.md)

**لو عندك مشكلة معينة:**
→ اتبع جدول "عندك مشكلة؟" فوق

**لو عايز تتصفح كل حاجة:**
→ [الفهرس الكامل](./INDEX.md)

---

## إحصائيات التوثيق

<div align="center">

| 📄 29 ملف | 🖼️ 75 صورة | 🔤 عربي + أمثلة كود إنجليزي | ✅ مقارَن بالمصدر الرسمي |
|:---------:|:----------:|:---------------------------:|:------------------------:|

</div>

---


<div align="center">

توثيق مجتمعي مستقل بالعربي لـ [Flutter DevTools الرسمي](https://docs.flutter.dev/tools/devtools)

</div>

</div>
