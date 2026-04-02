<div dir="rtl">

# Memory View

> 🟠 متقدم

---

## ليه محتاج Memory View؟

تخيل إن الـ app بتاعك شغال تمام في الأول، بس بعد ساعة من الاستخدام بدأ يبطأ ثم وقع. ده غالباً **memory leak** — كائنات بتتراكم في الذاكرة ومش بتتشال.

ال Memory View بتساعدك تكتشف ده وتعرف الـ object ده جاي منين.

---

## مفاهيم أساسية

### أنواع الـ Objects في الذاكرة

| النوع | التعريف |
|-------|---------|
| **ال Disposable Object** | أي Dart object عنده `dispose()` method لازم يتم استدعائها لما بيخلص استخدامه — زي `AnimationController`, `StreamSubscription`, `TextEditingController` |
| **ال Memory-Risky Object** | objects ممكن تسبب memory leak لو مش اتـ dispose صح أو مش اتشال بالـ GC |

> 💡 **قاعدة:** كل object عنده `dispose()` — اعتبره memory-risky وتأكد إنك بتستدعيه في `dispose()` بتاع الـ widget.

---

### الـ Heap

الـ heap هو الجزء من الذاكرة اللي بيتخزن فيه كل الـ Dart objects. الـ Dart VM بتدير الـ heap تلقائياً عبر **Garbage Collector (GC)**.

<div dir="ltr">

```
Memory
├── Dart Heap          ← Dart objects
├── Dart Native        ← files, decoded images, native objects
└── Raster Cache       ← Flutter rendering cache
```

</div>

---

### Root Object والـ Reachability

كل Dart app عنده **root object** بيشاور على كل الـ objects الموجودة في الـ heap.

<div dir="ltr">

```
Root Object
├── AppState
│    ├── UserProfile      ← reachable → won't be collected
│    └── Settings         ← reachable → won't be collected
└── (detached)
     └── OldWidget        ← unreachable → GC will collect it
```

</div>

- **Reachable** = الـ GC مش هيشيله
- **Unreachable** = الـ GC ممكن يشيله في أي وقت

---

### Retaining Path

الـ retaining path هو سلسلة الإشارات من الـ root لحد الـ object.

<div dir="ltr">

```dart
class Child {}

class Parent {
  Child? child;
}

Parent parent1 = Parent();

void myFunction() {
  Child? child = Child();
  // Retaining path: root → myFunction → child

  Parent? parent2 = Parent()..child = child;
  parent1.child = child;
  // Now there are 3 retaining paths for child

  child = null;
  parent1.child = null;
  parent2 = null;
  // child is now unreachable → GC will collect it
}
```

</div>

---

### Shallow Size vs Retained Size

| المصطلح | المعنى |
|---------|--------|
| **Shallow Size** | حجم الـ object نفسه + إشاراته فقط |
| **Retained Size** | حجم الـ object + كل الـ objects اللي بيمسكها هو |

> 💡 **قاعدة DevTools:** لو object عنده أكتر من retaining path واحد، حجمه بيُحسب على **أقصر path** فقط عشان يتجنب الحساب المضاعف.

<div dir="ltr">

```dart
class Child {
  final myHugeData = List.filled(1000000, 0); // large data
}

class Parent {
  Child? child;
}

Parent parent = Parent()..child = Child();

// parent.shallowSize = small (just a reference to Child)
// parent.retainedSize = large (includes Child + the large list)
```

</div>

---

### Memory Leak vs Memory Bloat

| | Memory Leak | Memory Bloat |
|--|:-----------:|:------------:|
| التعريف | الذاكرة بتزيد بشكل مستمر | استهلاك ذاكرة عالي بشكل ثابت |
| السبب | objects محتفظ بيها بدون داعي | images كبيرة، streams مفتوحة |
| يُكتشف بـ | Diff Snapshots | Profile tab |

**مثال على Memory Leak:**

<div dir="ltr">

```dart
// ❌ Adding listeners without removing them
class MyWidget extends StatefulWidget {
  @override
  State<MyWidget> createState() => _MyWidgetState();
}

class _MyWidgetState extends State<MyWidget> {
  @override
  void initState() {
    super.initState();
    someStream.listen((event) {
      // Leak here — subscription is never cancelled
    });
  }
}
```

</div>

<div dir="ltr">

```dart
// ✅ Correct — removing the listener in dispose
class _MyWidgetState extends State<MyWidget> {
  StreamSubscription? _subscription;

  @override
  void initState() {
    super.initState();
    _subscription = someStream.listen((event) { });
  }

  @override
  void dispose() {
    _subscription?.cancel();
    super.dispose();
  }
}
```

</div>

---

### تحذير: Closures والـ BuildContext

**BuildContext** هو object كبير وقصير العمر — بيتشال لما الـ widget يتشال من الـ tree. لو حفظته في closure أو في field بتعيش أطول منه، هيحصل leak.

<div dir="ltr">

```dart
// ❌ Danger — the closure captures the entire BuildContext
@override
Widget build(BuildContext context) {
  final handler = () => apply(Theme.of(context)); // context is large
  useHandler(handler);
}
```

</div>

<div dir="ltr">

```dart
// ✅ Safe — extract the value before the closure
@override
Widget build(BuildContext context) {
  final theme = Theme.of(context); // extract only the value you need
  final handler = () => apply(theme); // the closure captures only the value
  useHandler(handler);
}
```

</div>

> ⚠️ **تحذير إضافي:** متخزّيش `BuildContext` في fields بتاعة الـ StatefulWidget — الـ state بتعيش أطول من الـ widget، فالـ context ممكن يبقى invalid وبيسبب leak.

---

## الـ Expandable Chart

![Memory Chart](https://docs.flutter.dev/assets/images/docs/tools/devtools/memory_chart_anatomy.png)

بيعرض استهلاك الذاكرة على مدار الزمن:

| المؤشر | الوصف |
|--------|-------|
| **Dart/Flutter Heap** | الـ objects في الـ heap |
| **Dart/Flutter Native** | ملفات + صور decoded + native objects |
| **Raster Cache** | cache الـ rendering |
| **Allocated** | إجمالي حجم الـ heap المحجوز |
| **RSS** | Resident Set Size — كل الذاكرة المستخدمة من الـ process |

البيانات بتتحدث كل **500ms**.

---

## Profile Memory Tab

بتعرض **الـ allocation الحالية** — إيه الـ classes الموجودة في الـ heap دلوقتي وقد إيه بتاخد.

![Profile Memory Tab](https://docs.flutter.dev/assets/images/docs/tools/devtools/profile-tab.png)

- اضغط **Refresh** لتحديث البيانات
- فعّل **Refresh on GC** لتحديث تلقائي بعد كل garbage collection
- حمّل البيانات كـ CSV لتحليل أعمق

![Memory Filter UI](https://docs.flutter.dev/assets/images/docs/tools/devtools/filter-ui.png)

---

## Diff Snapshots Tab

دي أهم أداة لاكتشاف الـ memory leaks.

### الخطوات:

1. **Take snapshot** قبل الـ interaction
2. نفّذ الـ interaction المشبوهة في الـ app (مثلاً: افتح screen وقفله)
3. **Take snapshot** تاني
4. اختار الـ diff بين الـ snapshot الأول والتاني
5. شوف الـ objects الجديدة اللي اتضافت ومش اتشالت

![Diff Snapshots](https://docs.flutter.dev/assets/images/docs/tools/devtools/diff-tab.png)

> 💡 **نصيحة:** لو فتحت screen وقفلته وفي objects فئة الـ screen دي لسه موجودة في الـ diff — ده memory leak.

تقدر كمان **تحمّل النتايج كـ CSV** من زرار التحميل عشان تحللها خارج DevTools.

---

## Trace Instances Tab

بتتابع إنشاء instances من classes معينة.

![Trace Instances Tab](https://docs.flutter.dev/assets/images/docs/tools/devtools/trace-instances-tab.png)

### الخطوات:

1. اختار الـ classes اللي عايز تتتبعها
2. نفّذ الـ interaction في الـ app
3. اضغط **Refresh**
4. اختار class وشوف الـ instances

![Trace View](https://docs.flutter.dev/assets/images/docs/tools/devtools/trace-view.png)

### طرق العرض:

| العرض | المعنى |
|-------|--------|
| **Call Tree** | من فوق لتحت — إيه الكود اللي أنشأ الـ instances |
| **Bottom Up** | من تحت لفوق — الـ leaf functions |

---

## مصادر

- [Use the Memory view](https://docs.flutter.dev/tools/devtools/memory) — التوثيق الرسمي
- [Mastering DevTools — Memory View](https://medium.com/@fluttergems/mastering-dart-flutter-devtools-memory-view-part-7-of-8-e7f5aaf07e15) — مقال تفصيلي
- [Flutter: Don't fear the garbage collector](https://medium.com/flutter/flutter-dont-fear-the-garbage-collector-d69b3ff1ca30) — عمق في الـ GC

---

← [CPU Profiler](./02-cpu-profiler.md) | [فهرس الفصل](./README.md) →

</div>
