<div dir="rtl">

# DevTools Extensions

> 🔴 خبير

---

## ما هي DevTools Extensions؟

الـ DevTools Extensions هي أدوات تطوير بيوفرها أصحاب الـ packages على pub.dev، وبتتضمّن في الـ DevTools تلقائياً لما تستخدم الـ package ده في مشروعك.

مثلاً: لو بتستخدم `provider` package أو `riverpod`، ممكن يكون عندهم extension بيعرض state الـ providers بشكل مرئي في DevTools.

---

## كيف تشتغل؟

<div dir="ltr">

```
Added a package with extension to pubspec.yaml
          ↓
flutter pub get
          ↓
Opened DevTools while app is running
          ↓
New tab appears automatically in DevTools
```

</div>

---

## تفعيل Extension

### أول مرة

أول ما تفتح DevTools وتلاقي extension جديد، بيظهرلك **enablement prompt** — لازم تفعّله يدوياً قبل ما يتحمّل.

> 💡 لو الـ extension بيحتاج اتصال بـ app شغّال، الـ prompt مش هيظهر إلا بعد ما DevTools يتصل بالـ app.

> ⚠️ **مهم:** قبل ما تفعّل أي extension، تأكد إنه من مصدر موثوق. Extensions بتشتغل جوه DevTools وبتتصل بالـ app.

### إدارة الـ Extensions

1. اضغط على زرار **DevTools Extensions** في الـ toolbar
2. هيظهرلك dialog بكل الـ extensions المتاحة
3. فعّل أو عطّل حسب احتياجك

---

## ملف الإعدادات: devtools_options.yaml

الـ extension states بتتحفظ في ملف `devtools_options.yaml` في root المشروع:

<div dir="ltr">

```yaml
description: This file stores settings for Dart & Flutter DevTools.
documentation: https://docs.flutter.dev/tools/devtools/extensions#configure-extension-enablement-states
extensions:
  - provider: true
  - riverpod: true
  - shared_preferences: false
```

</div>

### استراتيجيات إدارة الملف

| الاستراتيجية | الاستخدام |
|-------------|----------|
| **حطّه في Git** | نفس الإعدادات لكل أعضاء الفريق |
| **أضفه لـ .gitignore** | كل شخص يختار إعداداته بنفسه |

---

## الـ Extensions المعروفة

| الـ Package | الـ Extension | الوظيفة |
|------------|--------------|---------|
| `provider` | Provider DevTools | مشاهدة state الـ providers |
| `shared_preferences` | SharedPreferences Editor | عرض وتعديل البيانات المحفوظة |
| `drift` | Drift Inspector | فحص الـ database |
| `patrol` | Patrol DevTools | مساعدة في الـ integration tests |

---

## بناء Extension (للمطورين)

لو عندك package وعايز تبني DevTools extension ليه، بتستخدم `devtools_extensions` package:

<div dir="ltr">

```yaml
# pubspec.yaml
dependencies:
  devtools_extensions: ^0.x.x
```

</div>

مصادر التعلم:
- مقال [Dart and Flutter DevTools extensions](https://blog.flutter.dev/dart-flutter-devtools-extensions-c8bc1aaf8e5f) — دليل شامل
- فيديو "Building DevTools extensions | Flutter Build Show" على YouTube

---

## مصادر

- [DevTools Extensions](https://docs.flutter.dev/tools/devtools/extensions) — التوثيق الرسمي
- [devtools_extensions package](https://pub.dev/packages/devtools_extensions) — pub.dev

---

← [فهرس الفصل](./README.md) | [الملاحق](../07-appendix/) →

</div>
