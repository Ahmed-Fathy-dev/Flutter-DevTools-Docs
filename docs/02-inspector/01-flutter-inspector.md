<div dir="rtl">

# Flutter Inspector

> 🟡 متوسط

---

## ليه محتاج Flutter Inspector؟

تخيل إنك عامل layout فيه `Row` جوه `Column` جوه `Padding` وفجأة الـ UI مش بيظهر صح. مش عارف إيه الـ widget اللي بيعمل المشكلة ومش عارف الـ constraints بتاعته إيه.

ال Flutter Inspector بيحللك المشكلة دي بيديك نظرة كاملة على كل الـ widget tree وهيبقى واضح فين المشكلة بالظبط.

---

## ما هو Flutter Inspector؟

ال Flutter Inspector هو أداة DevTools بتعرض الـ **widget tree** بتاع الـ app وبتساعدك:

- تفهم الـ layout الحالي
- تشخص مشاكل الـ constraints
- تشوف خصائص كل widget
- تحلل أداء الـ repaints والـ images

> 💡 **ملاحظة:** الـ Inspector الجديد ده هو الافتراضي من **Flutter 3.29+**. تقدر ترجع للـ legacy inspector من الـ Inspector Settings.

---

## الـ Toolbar

![Flutter Inspector Toolbar](https://docs.flutter.dev/assets/images/docs/tools/devtools/inspector_screenshot.png)

| الزرار | الأيقونة | الوظيفة |
|--------|---------|---------|
| **Select Widget Mode** | ![](https://docs.flutter.dev/assets/images/docs/tools/devtools/select-widget-mode-button.png) | اضغط على widget في الـ app عشان تفحصه |
| **Show Implementation Widgets** | ![](https://docs.flutter.dev/assets/images/docs/tools/devtools/show-implementation-widgets-button.png) | اعرض كل الـ widgets حتى اللي من Flutter framework |
| **Refresh Tree** | ![](https://docs.flutter.dev/assets/images/docs/tools/devtools/refresh-tree-icon.png) | حدّث الـ widget tree |
| **Slow Animations** | ![](https://docs.flutter.dev/assets/images/docs/tools/devtools/slow-animations-icon.png) | شغّل الـ animations بسرعة 5x أبطأ |
| **Show Guidelines** | ![](https://docs.flutter.dev/assets/images/docs/tools/devtools/debug-paint-mode-icon.png) | اعرض guidelines للـ layout |
| **Show Baselines** | ![](https://docs.flutter.dev/assets/images/docs/tools/devtools/paint-baselines-icon.png) | اعرض خطوط أساس النص |
| **Highlight Repaints** | ![](https://docs.flutter.dev/assets/images/docs/tools/devtools/repaint-rainbow-icon.png) | لوّن الأجزاء اللي بتتعيد رسمها |
| **Highlight Oversized Images** | ![](https://docs.flutter.dev/assets/images/docs/tools/devtools/invert_oversized_images_icon.png) | اعكس لون الـ images اللي بتاخد ذاكرة زيادة |

---

## فحص Widget معين

### الخطوات:
1. اضغط على زرار **Select Widget Mode** في الـ toolbar
2. اضغط على أي widget في الـ app على جهازك أو الـ emulator
3. الـ widget tree هتتحرك تلقائياً للـ widget ده
4. اضغط على الزرار تاني مرة عشان تخرج من الـ Select Mode

### المعلومات اللي هتلاقيها:
- `size` — أبعاد الـ widget (عرض × ارتفاع)
- `constraints` — الـ constraints الواردة من الـ parent
- خصائص تانية حسب نوع الـ widget

---

## الـ Widget Tree

![Widget Tree](https://docs.flutter.dev/assets/images/docs/tools/devtools/inspector-widget-tree.png)

الـ widget tree بتعرض العلاقات بين الـ widgets:

<div dir="ltr">

```
Scaffold
  └── Column
        ├── AppBar
        │     └── Text ("My App")
        ├── Padding
        │     └── Row
        │           ├── Icon
        │           └── Text ("Hello")
        └── FloatingActionButton
```

</div>

![Widget Tree](https://docs.flutter.dev/assets/images/docs/tools/devtools/widget-tree.png)

### كيف تقرأ الـ Tree؟
- **خط رأسي واحد** — parent عنده child واحد
- **indentation** — parent عنده أكتر من child

### Show Implementation Widgets
بشكل افتراضي، الـ tree بتعرض الـ widgets من كودك أنت بس. لما تضغط **Show Implementation Widgets** هتظهر كمان الـ widgets الداخلية من Flutter framework نفسه — بتظهر **بخط أفتح داخل collapsible groups** عشان ما تزحمش العرض.

![Widget Tree with Implementation Widgets](https://docs.flutter.dev/assets/images/docs/tools/devtools/widget-tree-with-implementation-widgets.png)

---

## Widget Explorer

لما تختار widget من الـ tree، بيظهر على اليمين الـ **Widget Explorer** بـ 3 تبويبات:

![Widget Explorer](https://docs.flutter.dev/assets/images/docs/tools/devtools/inspector-widget-explorer.png)

### تبويبة Widget Properties
بتعرض:
- صورة مصغرة للـ widget مع أبعاده
- قايمة بكل الخصائص (properties)
- علامة على الخصائص اللي قيمتها الافتراضية

![Widget Properties Tab](https://docs.flutter.dev/assets/images/docs/tools/devtools/widget-properties-tab.png)

### تبويبة Render Object
بتعرض كل الخصائص المضبوطة على الـ render object بتاع الـ widget — ده التمثيل الفعلي للـ widget في الـ rendering pipeline.

![Render Object Tab](https://docs.flutter.dev/assets/images/docs/tools/devtools/render-object-tab.png)

### تبويبة Flex Explorer
بتظهر **بس** لو اخترت `Row` أو `Column` أو `Flex` أو أي child منهم.

---

## Flex Explorer

![Flex Explorer — Errors and Device](https://docs.flutter.dev/assets/images/docs/tools/devtools/layout_explorer_errors_and_device.webp)

الـ Flex Explorer بيساعدك تفهم وتعدّل توزيع الـ Row/Column.

### الخصائص اللي تقدر تعدّلها مباشرة:

| الخاصية | الخيارات |
|---------|---------|
| `mainAxisAlignment` | start, end, center, spaceBetween, spaceAround, spaceEvenly |
| `crossAxisAlignment` | start, center, end, stretch |
| `FlexParentData.flex` | null, 0, 1, 2, 3, 4, 5 |
| `Flexible.fit` | loose, tight |

**Main Axis Alignment:**

![Main Axis Alignment](https://docs.flutter.dev/assets/images/docs/tools/devtools/layout_explorer_main_axis_alignment.webp)

**Cross Axis Alignment:**

![Cross Axis Alignment](https://docs.flutter.dev/assets/images/docs/tools/devtools/layout_explorer_cross_axis_alignment.webp)

**Flex:**

![Flex](https://docs.flutter.dev/assets/images/docs/tools/devtools/layout_explorer_flex.webp)

**Fit:**

![Fit](https://docs.flutter.dev/assets/images/docs/tools/devtools/layout_explorer_fit.webp)

> ⚠️ **مهم:** التعديلات اللي بتعملها في الـ Flex Explorer مؤقتة — بتتلغى عند أول **hot reload**.

### تلوين الأخطاء:
- **أحمر** — constraints منتهكة
- **شريط أصفر** — overflow error

---

## أدوات التصحيح المرئي

![Visual Debugging Options](https://docs.flutter.dev/assets/images/docs/tools/devtools/visual_debugging_options.png)

### Slow Animations

بتشغّل الـ animations بسرعة **5x أبطأ** من العادي. مفيد جداً لو الـ animation سريعة وصعبة تشوف تفاصيلها.

| مطفي | مشغّل |
|------|------|
| ![Slow Animations Disabled](https://docs.flutter.dev/assets/images/docs/tools/devtools/debug-toggle-slow-animations-disabled.webp) | ![Slow Animations Enabled](https://docs.flutter.dev/assets/images/docs/tools/devtools/debug-toggle-slow-animations-enabled.webp) |

بتعمل نفس الأثر بالكود:

<div dir="ltr">

```dart
import 'package:flutter/scheduler.dart';

// anywhere in the code (debug mode only)
timeDilation = 5.0;
```

</div>

---

### Show Guidelines

بتعرض guidelines مرئية على الـ UI توضح:

| اللون/الشكل | المعنى | مثال |
|------------|--------|------|
| حدود زرقاء | Render boxes | ![Render Box](https://docs.flutter.dev/assets/images/docs/tools/devtools/debug-toggle-guideline-render-box.png) |
| سهام صفراء | Alignments | ![Alignment](https://docs.flutter.dev/assets/images/docs/tools/devtools/debug-toggle-guidelines-alignment.png) |
| خلفية زرقاء شفافة | Padding | ![Padding](https://docs.flutter.dev/assets/images/docs/tools/devtools/debug-toggle-guidelines-padding.png) |
| سهام خضراء | Scroll views | ![Scroll](https://docs.flutter.dev/assets/images/docs/tools/devtools/debug-toggle-guidelines-scroll.png) |
| خط متقطع وردي + مقص | Clipping | ![Clip](https://docs.flutter.dev/assets/images/docs/tools/devtools/debug-toggle-guidelines-clip.png) |
| خلفية رمادية | Spacers | ![Spacer](https://docs.flutter.dev/assets/images/docs/tools/devtools/debug-toggle-guidelines-spacer.png) |

<div dir="ltr">

```dart
import 'package:flutter/rendering.dart';

// in code
debugPaintSizeEnabled = true;
```

</div>

---

### Show Baselines

بتعرض خطوط أفقية لمحاذاة النصوص:

- **أخضر** — Alphabetic baseline (للنصوص اللاتينية والعربية)
- **أصفر** — Ideographic baseline (للنصوص الصينية/اليابانية)

![Baselines](https://docs.flutter.dev/assets/images/docs/tools/devtools/debug-toggle-guidelines-baseline.png)

<div dir="ltr">

```dart
import 'package:flutter/rendering.dart';

debugPaintBaselinesEnabled = true;
```

</div>

---

### Highlight Repaints

بتحط حدود ملونة حول كل render box — الألوان بتتغير مع كل repaint. لو شفت box بتغير لونه بسرعة، ده معناه إنه بيتعيد رسمه كتير.

| قبل الإصلاح | بعد الإصلاح |
|------------|------------|
| ![Repaints Before](https://docs.flutter.dev/assets/images/docs/tools/devtools/debug-toggle-guidelines-repaint-1.webp) | ![Repaints After](https://docs.flutter.dev/assets/images/docs/tools/devtools/debug-toggle-guidelines-repaint-2.webp) |

**مشكلة شائعة:**

<div dir="ltr">

```dart
// ❌ entire Scaffold repaints on every tick of CircularProgressIndicator
class EverythingRepaintsPage extends StatelessWidget {
  const EverythingRepaintsPage({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: const Center(child: CircularProgressIndicator()),
    );
  }
}
```

</div>

**الحل:**

<div dir="ltr">

```dart
// ✅ only CircularProgressIndicator repaints
class OptimizedPage extends StatelessWidget {
  const OptimizedPage({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: const Center(
        child: RepaintBoundary(
          child: CircularProgressIndicator(),
        ),
      ),
    );
  }
}
```

</div>

> 💡 **ملاحظة:** `RepaintBoundary` بيعمل canvas جديد — محسّن للأداء لكن بياخد ذاكرة إضافية. استخدمه بحكمة.

<div dir="ltr">

```dart
import 'package:flutter/rendering.dart';

debugRepaintRainbowEnabled = true;
```

</div>

---

### Highlight Oversized Images

بتعكس لون وبتقلب الـ images اللي بتاخد ذاكرة أكتر من اللازم. الحد الافتراضي هو **128KB** زيادة عن الحجم المطلوب للعرض.

![Oversized Images](https://docs.flutter.dev/assets/images/docs/tools/devtools/debug-toggle-guidelines-oversized.png)

**مثال على الـ output في الـ console:**

<div dir="ltr">

```
dash.png has a display size of 213×392 but a decode size of 2130×392,
which uses an additional 2542KB.
```

</div>

**الحل:**

<div dir="ltr">

```dart
// Instead of loading the full-size image, specify the required size
Image.asset(
  'assets/dash.png',
  cacheWidth: 213,
  cacheHeight: 392,
)
```

</div>

> ⚠️ **ملاحظة:** `cacheHeight/cacheWidth` بتخلي الـ engine يـ decode بالحجم المطلوب — لكنه أغلى من تصغير الـ asset نفسه في مرحلة الـ build. الحل الأمثل هو تصغير الصورة في المصدر.

<div dir="ltr">

```dart
import 'package:flutter/rendering.dart';

debugInvertOversizedImages = true;
```

</div>

---

## Track Widget Creation

بشكل افتراضي، Flutter بتعمل **instrumentation** للكود عشان تعرف مكان إنشاء كل widget في الـ source code. ده بيخلي الـ widget tree بتعرضه الـ Inspector أقرب لشكل كودك.

| مفعّل (افتراضي) | مطفي |
|----------------|------|
| ![Track Widget Creation Enabled](https://docs.flutter.dev/assets/images/docs/tools/devtools/track_widget_creation_enabled.png) | ![Track Widget Creation Disabled](https://docs.flutter.dev/assets/images/docs/tools/devtools/track_widget_creation_disabled.png) |

لو عايز توقف الـ feature دي:

<div dir="ltr">

```bash
flutter run --no-track-widget-creation
```

</div>

> ⚠️ **تأثير:** بدون الـ flag ده، الـ tree بتبقى أعمق وأصعب تقرأها، وكمان بتمنع الـ const widgets المتطابقة من إنهم يكونوا equal في الـ debug build.

---

## Inspector Settings

![Inspector Settings](https://docs.flutter.dev/assets/images/docs/tools/devtools/flutter-inspector-settings.png)

من الـ **Inspector Settings** (أيقونة الترس) تقدر تضبط:

- **Enable Hover Inspection** — اعرض خصائص الـ widget لما تمر عليه بالـ mouse
- **Enable Widget Tree Auto-refreshing** — حدّث الـ tree تلقائياً بعد hot reload
- **Use Legacy Inspector** — ارجع للـ inspector القديم

### Package Directories

بشكل افتراضي، الـ Inspector بيعرض بس الـ widgets من مجلد الـ root project. لو شغال على **monorepo** وعايز تشوف widgets من packages تانية:

<div dir="ltr">

```
project_foo/
  pkgs/
    project_foo_app/      ← main app
    widgets_A/            ← separate package
    widgets_B/            ← separate package
```

</div>

- ضيف `project_foo/pkgs/widgets_A` عشان تشوف widgets_A بس
- أو ضيف `project_foo` عشان تشوف كل الـ packages

> 💡 **ملاحظة:** الإعدادات دي بتتحفظ وبتفضل موجودة حتى لو أعدت تشغيل الـ Inspector.

---

## مصادر

### التوثيق الرسمي
- [Use the Flutter inspector](https://docs.flutter.dev/tools/devtools/inspector) — التوثيق الرسمي
- [Understanding constraints](https://docs.flutter.dev/ui/layout/constraints) — مرجع أساسي لفهم الـ layout
- [Mastering Flutter DevTools — Inspector](https://medium.com/@fluttergems/mastering-dart-flutter-devtools-flutter-inspector-part-2-of-8-bbff40692fc7) — مقال تفصيلي
- [DartConf 2018 — Flutter Inspector talk](https://www.youtube.com/watch?v=JIcmJNT9DNI) — فيديو تاريخي لأول عرض للـ Inspector

### API References
- [timeDilation property](https://api.flutter.dev/flutter/scheduler/timeDilation.html)
- [RepaintBoundary widget](https://api.flutter.dev/flutter/widgets/RepaintBoundary-class.html)
- [RenderBox class](https://api.flutter.dev/flutter/rendering/RenderBox-class.html)
- [FlexFit enum](https://api.flutter.dev/flutter/rendering/FlexFit.html)
- [ClipRect widget](https://api.flutter.dev/flutter/widgets/ClipRect-class.html)
- [debugInvertOversizedImages](https://api.flutter.dev/flutter/rendering/debugInvertOversizedImages.html)
- [debugPaintSizeEnabled](https://api.flutter.dev/flutter/rendering/debugPaintSizeEnabled.html)
- [debugRepaintRainbowEnabled](https://api.flutter.dev/flutter/rendering/debugRepaintRainbowEnabled.html)

---

← [فهرس الفصل](./README.md) | [Legacy Inspector](./02-legacy-inspector.md) →

</div>
