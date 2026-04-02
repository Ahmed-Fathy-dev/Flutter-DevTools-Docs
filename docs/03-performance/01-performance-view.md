<div dir="rtl">

# Performance View

> 🟠 متقدم

---

## ليه محتاج Performance View؟

تخيل إنك بتعرض قايمة فيها 100 عنصر وكل ما تـ scroll بتحس إن الـ app بيقطع. مش عارف هل المشكلة في الـ UI thread ولا في الـ GPU.

ال Performance View بيديك نظرة كاملة على كل frame بيرسمها الـ app وبيقولك بالظبط فين الوقت بيضيع.

> ⚠️ **ملاحظة على الـ Platform:** Performance View بيشتغل مع Flutter mobile وDesktop وDart CLI فقط. لو بتشتغل على **Flutter web**، استخدم **Chrome DevTools** بدلاً منه.

---

## الـ Flutter Rendering Model

قبل ما تستخدم الـ tool، محتاج تفهم إزاي Flutter بيرسم الـ UI:

<div dir="ltr">

```
Your Dart Code
     │
     ▼
┌─────────────────────────────┐
│        UI Thread            │  ← executes Dart code
│  (Dart VM + Flutter Framework) │  ← builds the layer tree
└─────────────┬───────────────┘
              │ Layer Tree
              ▼
┌─────────────────────────────┐
│       Raster Thread         │  ← receives the layer tree
│    (Flutter Engine + GPU)   │  ← draws it to the screen
└─────────────────────────────┘
```

</div>

- **ال UI Thread** — بينفّذ كودك و Flutter framework، وبيبني الـ layer tree
- **ال Raster Thread** — بياخد الـ layer tree وبيرسمه عبر الـ GPU

> ⚠️ **مهم:** لو أي thread واحد فيهم اتأخر، الـ frame كلها بتتأخر.

---

## الـ Frame Rate المستهدف

| الجهاز | الـ Frame Rate | الوقت المسموح لكل Frame |
|--------|:-------------:|:----------------------:|
| معظم الأجهزة | 60 fps | 16ms |
| أجهزة ProMotion (120Hz) | 120 fps | 8ms |

أي frame بتاخد أكتر من الوقت المسموح = **jank** = تقطيع في الـ UI.

---

## الـ Frames Chart

![Performance Frames Chart](https://docs.flutter.dev/assets/images/docs/tools/devtools/flutter-frames-chart.png)

الـ chart بيعرض frame لكل لحظة في الـ app:

- **الشريط الأزرق العلوي** — وقت الـ UI thread
- **الشريط الأزرق السفلي** — وقت الـ Raster thread
- **أحمر** — frame بطيئة (jank)
- **أحمر داكن** — shader compilation jank

> 💡 **Shader Compilation Jank:** أول ما Flutter يرسم widget معين لأول مرة، الـ GPU بيحتاج يـ compile الـ shader بتاعه. ده بييجي في أول تشغيل الـ app أو أول ظهور لـ animation معينة. الحل: استخدم [shader warm-up](https://docs.flutter.dev/perf/rendering-performance) أو اعمل impeller rendering.

![Shader Compilation Jank](https://docs.flutter.dev/assets/images/docs/tools/devtools/shader-compilation-frames-chart.png)

### التحكم في الـ Chart:
- **Pause** — وقّف تحديث الـ chart
- **Collapse** — قلّل حجم الـ chart عشان تشوف بيانات أكتر تحت

---

## Frame Analysis Tab


![Frame Analysis Tab](https://docs.flutter.dev/assets/images/docs/tools/devtools/frame-analysis-tab.png)

لما تضغط على frame حمراء (بطيئة) من الـ chart، تبويبة **Frame Analysis** بتعرض:

- تلميحات لتشخيص سبب الـ jank
- العمليات الأكتر استهلاكاً للوقت في الـ frame دي
- مقترحات للتحسين

---

## Timeline Events Tab

![Timeline Events](https://docs.flutter.dev/assets/images/docs/tools/devtools/timeline-events-tab.png)

بتعرض كل الأحداث اللي حصلت في الـ app:

- بناء الـ frames (`build`, `layout`, `paint`)
- رسم الـ scene
- HTTP requests وتوقيتاتهم
- Garbage collection events
- الأحداث اللي أنت كتبتها بالكود

### إضافة أحداث مخصصة بالكود:

<div dir="ltr">

```dart
import 'dart:developer';

// simple event
Timeline.instantSync('My Event', arguments: {'data': 'value'});

// event with start and end
final task = TimelineTask();
task.start('My Task');
// ... your code here
task.finish();
```

</div>

---

## Enhance Tracing

بتعرض تفاصيل أكتر في الـ timeline:

![Enhance Tracing](https://docs.flutter.dev/assets/images/docs/tools/devtools/enhanced-tracing.png)

| الخيار | الوظيفة |
|--------|---------|
| **Track Widget Builds** | بيعرض كل `build()` call في الـ timeline |
| **Track Layouts** | بيعرض layout events لكل render object |
| **Track Paints** | بيعرض paint events لكل render object |

![Track Widget Builds](https://docs.flutter.dev/assets/images/docs/tools/devtools/track-widget-builds.png)

![Track Layouts](https://docs.flutter.dev/assets/images/docs/tools/devtools/track-layouts.png)

![Track Paints](https://docs.flutter.dev/assets/images/docs/tools/devtools/track-paints.png)

> ⚠️ **تحذير:** تفعيل هذه الخيارات بيأثر على الأداء نفسه. شغّلها بس وانت بتحلل مشكلة معينة.

---

## More Debugging Options

خيارات لتشغيل وإيقاف rendering layers:

![More Debugging Options](https://docs.flutter.dev/assets/images/docs/tools/devtools/more-debugging-options.png)

| الخيار | الاستخدام |
|--------|----------|
| **Render Clip layers** | اكتشف الـ clipping الزيادة |
| **Render Opacity layers** | اكتشف الـ opacity overhead |
| **Render Physical Shape layers** | اكتشف تأثير الـ shadows على الأداء |

**طريقة الاستخدام:**
1. وقّف خيار معين
2. نفّذ الـ interaction اللي بتحلل فيه
3. شوف الـ frames الجديدة — هل تحسنت؟

---

## Import و Export

- **Export** — زرار في أعلى يمين الـ chart، بيحمّل snapshot بصيغة JSON
- **Import** — drag and drop ملف snapshot على DevTools

مفيد لو عايز تحلل مشكلة حصلت على جهاز تاني.

> ⚠️ **ملاحظة:** الـ import بيشتغل بس مع ملفات exported من DevTools نفسه.

---

## نصائح عملية

1. **استخدم profile mode دايماً:**

<div dir="ltr">

```bash
flutter run --profile
```

</div>

2. **ابدأ بالـ jank frames** — اضغط على الـ frames الحمراء وابدأ من Frame Analysis

3. **قارن قبل وبعد** — export snapshot قبل التغيير، ثم بعده، وقارن

---

## مصادر

- [Use the Performance view](https://docs.flutter.dev/tools/devtools/performance) — التوثيق الرسمي
- [Flutter Performance Profiling](https://docs.flutter.dev/perf/ui-performance) — دليل شامل
- [Reduce Shader Compilation Jank](https://docs.flutter.dev/perf/rendering-performance) — تحسين الـ shader
- [Mastering DevTools — Performance View](https://medium.com/@fluttergems/mastering-dart-flutter-devtools-performance-view-part-8-of-8-4ae762f91230) — مقال تفصيلي

---

← [فهرس الفصل](./README.md) | [CPU Profiler](./02-cpu-profiler.md) →

</div>
