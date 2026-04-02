<div dir="rtl">

# App Size Tool

> 🟠 متقدم

---

## ليه محتاج App Size Tool؟

حجم الـ APK أو IPA بتاعك 80MB والتيم بيقولوا ده كتير. بس مش عارف إيه اللي بيزود الحجم — كود؟ assets؟ package معين؟

ال App Size Tool بيجاوب السؤال ده بشكل مرئي.

---

![App Size Tab](https://docs.flutter.dev/assets/images/docs/tools/devtools/app_size_tab.png)

---

## ما هي size information؟

ملف JSON بيحتوي على تفاصيل حجم الـ app كاملة:
- حجم كود Dart (مقسّم حسب packages وlibraries وclasses وfunctions)
- حجم الـ native code
- حجم الـ assets والـ fonts

> 💡 **ملاحظة:** الـ AOT compiler بيعمل **tree-shaking** في profile/release builds — بيشيل الكود اللي مش بيتستخدم. ده بيخلي الأرقام في الملف دي دقيقة.

> ⚠️ **مهم:** لا تستخدم **debug build** لتحليل الحجم — debug بيستخدم JIT compilation ومش بيعمل tree-shaking، فالأرقام هتكون كبيرة جداً ومش بتعبر عن الحجم الحقيقي.

---

## الخطوة الأولى: توليد ملف الحجم

<div dir="ltr">

```bash
# Android APK (ARM64 — modern standard)
flutter build apk --analyze-size --target-platform=android-arm64

# Android App Bundle (AAB)
flutter build appbundle --analyze-size

# Android APK (ARM — legacy)
flutter build apk --analyze-size --target-platform=android-arm

# iOS
flutter build ios --analyze-size

# macOS
flutter build macos --analyze-size

# Web
flutter build web --analyze-size

# Windows
flutter build windows --analyze-size
```

</div>

**مثال على الـ output:**

<div dir="ltr">

```
flutter build apk --analyze-size --target-platform=android-arm64

Building with sound null safety
...
app-release.apk (total compressed)                                    6 MB
...
A summary of your APK analysis can be found at:
build/apk-code-size-analysis_01.json
```

</div>

---

## فتح الـ App Size Tool

### الطريقة الأولى: من DevTools متصل بالـ app
1. افتح DevTools
2. اضغط تبويبة **App Size**
3. حمّل الملف

### الطريقة الثانية: من DevTools landing page
افتح DevTools من غير ما تكون متصل بـ app، وروح لـ **App Size** من الصفحة الرئيسية.

![Access from Landing Page](https://docs.flutter.dev/assets/images/docs/tools/devtools/app_size_access_landing_page.png)

---

## Analysis Tab

لتحليل snapshot واحد.

### تحميل الملف
- **Drag and drop** ملف الـ JSON على الـ dialog
- أو استخدم زرار **Open** لاختياره

![Load Analysis File](https://docs.flutter.dev/assets/images/docs/tools/devtools/app_size_load_analysis.png)

### الـ Treemap

![App Size Treemap](https://docs.flutter.dev/assets/images/docs/tools/devtools/app_size_analysis.png)

الـ treemap بيعرض حجم الـ app بشكل هرمي. **كل ما المستطيل أكبر، كل ما الحجم أكبر**.

- **اضغط على مستطيل** عشان تـ drill into (تنزل مستوى أعمق)
- **استخدم الـ breadcrumbs** في الأعلى للرجوع

![Treemap Breadcrumbs](https://docs.flutter.dev/assets/images/docs/tools/devtools/treemap_breadcrumbs.png)

### الـ Dominator Tree

بيجاوب على سؤال: **"ليه الكود ده موجود في الـ build؟"**

![App Size Dominator Tree](https://docs.flutter.dev/assets/images/docs/tools/devtools/app_size_dominator_tree.png)

<div dir="ltr">

```
# if packageX is in the build because of featureY:
packageX ← featureY ← main
```

</div>

مفيد لو لقيت package بحجم كبير وعايز تعرف منين جاي.

### الـ Call Graph

بيعرض العلاقات many-to-many بين الكود — كل function تشاور على مين وإيه اللي بيشاور عليها.

![App Size Call Graph](https://docs.flutter.dev/assets/images/docs/tools/devtools/app_size_call_graph.png)

| السيناريو | الأداة المناسبة |
|-----------|----------------|
| عايز تعرف ليه package معين موجود في الـ build | Dominator Tree |
| عايز تشوف كل المسارات الممكنة لـ function معينة | Call Graph |
| عايز نظرة عامة على توزيع الحجم | Treemap |
| عايز تتابع التغيير في الحجم بعد commit | Diff Tab |

---

## Diff Tab

مقارنة snapshot قديمة بجديدة — بعد إجراء تغيير على الكود:

1. حمّل الـ **old** size file (قبل التغيير)
2. حمّل الـ **new** size file (بعد التغيير)
3. اضغط **Analyze Diff**

![Load Diff Files](https://docs.flutter.dev/assets/images/docs/tools/devtools/app_size_load_diff.png)

الـ treemap هيعرض بس الفرق — الأحمر زيادة في الحجم، الأخضر نقصان.

![App Size Diff](https://docs.flutter.dev/assets/images/docs/tools/devtools/app_size_diff.png)

---

## مصادر

- [Use the App Size tool](https://docs.flutter.dev/tools/devtools/app-size) — التوثيق الرسمي
- [Measuring your app's size](https://docs.flutter.dev/perf/app-size) — دليل تحسين الحجم

---

← [Network View](./01-network.md) | [Deep Links Validator](./03-deep-links.md) →

</div>
