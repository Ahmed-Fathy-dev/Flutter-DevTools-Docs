<div dir="rtl">

# ما هو Flutter DevTools؟

> 🟢 مبتدئ

---

## المشكلة

تخيل إنك شغال على Flutter app وفجأة:

- الـ app بطيء والـ animations مش سلسة
- الـ UI مش بيتعرض صح وفي مسافات غريبة
- الـ app بياخد ذاكرة كتير ومش عارف ليه
- الNetwork requests بتاخد وقت طويل مش واضح السبب
- حجم الـ APK كبير أكتر من اللازم

في كل الحالات دي، محتاج أدوات متخصصة تساعدك تشوف إيه اللي بيحصل جوه الـ app.

---

## الحل: Flutter DevTools

**ايه هو Flutter DevTools** هو مجموعة أدوات متكاملة من Flutter وDart بتساعدك على:

- **فحص** الـ widget tree بتاع الـ app
- **تشخيص** مشاكل الأداء والـ jank
- **تحليل** استهلاك المعالج والذاكرة
- **مراقبة** الـ network requests
- **تصحيح** الكود خطوة بخطوة
- **قياس** حجم الـ app وتحسينه
- **التحقق** من إعداد الـ deep links

---

## الأدوات الموجودة في DevTools

| الأداة | الوظيفة | المستوى |
|--------|---------|---------|
| **Flutter Inspector** | فحص الـ widget tree وتصحيح الـ layout | 🟡 متوسط |
| **Performance View** | تشخيص الـ jank وتحليل الـ frames | 🟠 متقدم |
| **CPU Profiler** | تحليل استهلاك المعالج | 🟠 متقدم |
| **Memory View** | تحليل الذاكرة واكتشاف الـ memory leaks | 🟠 متقدم |
| **Network View** | مراقبة الـ HTTP وWebSocket requests | 🟡 متوسط |
| **Debugger** | تصحيح الكود خطوة بخطوة | 🟠 متقدم |
| **Logging View** | عرض الـ logs والأحداث | 🟡 متوسط |
| **Console** | تقييم expressions وفحص الـ heap | 🟠 متقدم |
| **App Size Tool** | تحليل حجم الـ app | 🟠 متقدم |
| **Deep Links Validator** | التحقق من صحة الـ deep links | 🟡 متوسط |

---

## على إيه بيشتغل DevTools؟

<div dir="ltr">

```
✅ Flutter mobile apps (Android + iOS)
✅ Flutter desktop apps (Windows, macOS, Linux)
✅ Flutter web apps (some tools only)
✅ Dart CLI applications
❌ Some tools don't work on web (use Chrome DevTools instead)
```

</div>

---

## إصدار DevTools

ال DevTools بيتحدث تلقائياً مع Flutter SDK. عشان تعرف الإصدار اللي عندك:

<div dir="ltr">

```bash
dart devtools --version
```

</div>

تقدر تتحقق من الإصدار المثبت عندك بالأمر أعلاه.

### إزاي تاخد أحدث المميزات؟

| الطريقة | الوصف |
|---------|-------|
| `flutter upgrade` | يحدث DevTools مع الـ stable channel |
| `flutter channel beta` | مميزات جديدة قبل الـ stable release |
| `flutter channel main` | أحدث تغييرات — للتجربة فقط |

---

## استكشاف المشاكل الشائعة

### المشكلة: الـ app بطيء أو في تقطيع

**الحل:**
1. افتح **Performance View → Timeline** عشان تكتشف الـ frames البطيئة
2. استخدم **CPU Profiler** عشان تعرف الكود اللي بياخد أكتر وقت
3. راجع [دليل الأداء](https://docs.flutter.dev/perf) للتفاصيل الكاملة

### المشكلة: كثرة أحداث الـ Garbage Collection

**الإجابة:** كثرة الـ GC events في الـ Memory chart مش مشكلة في الغالب. لما الـ app يكون في وقت فراغ، Flutter بيستغل الوقت ده لتنظيف الـ objects من غير أثر على الأداء.

---

## المصادر الأخرى

| المصدر | الرابط |
|--------|--------|
| دليل التصحيح الشامل | https://docs.flutter.dev/testing/debugging |
| DevTools على dart.dev | https://dart.dev/tools/dart-devtools |
| الإبلاغ عن مشكلة | https://github.com/flutter/devtools/issues |

---

## الفصل الجاي

في الفصل الجاي هنشوف كل الأدوات بالتفصيل في جدول واحد مع الـ platform support لكل أداة.

---

← [فهرس الفصل](./README.md) | [خريطة الأدوات](./02-tools-map.md) →

</div>
