<div dir="rtl">

# CPU Profiler

> 🟠 متقدم

---

## ليه محتاج CPU Profiler؟

ال Performance View بتقولك إن في frame بطيئة. لكن مش بتقولك إيه الـ function بالظبط اللي بتاخد الوقت ده.

ال CPU Profiler بيجاوب السؤال ده — بيسجل كل الـ function calls وبيقولك كل function أخدت قد إيه من وقت المعالج.

> 💡 **ملاحظة:** CPU Profiler بيشتغل مع Flutter mobile وDesktop وDart CLI. **مش بيشتغل على Flutter web** — استخدم **Chrome DevTools → Performance** بدلاً منه.

---

## كيف يعمل الـ CPU Profiler؟

الـ profiler بيعمل **sampling** — كل فترة صغيرة بيسأل الـ VM "إيه الـ function اللي شغالة دلوقتي؟" وبيسجل الإجابة. بعدين بيجمع كل العينات دي ويعرض تحليل.

<div dir="ltr">

```
Execution time
├─── sample 1: functionA → functionB → functionC
├─── sample 2: functionA → functionB → functionC
├─── sample 3: functionA → functionB → functionD
├─── sample 4: functionX → functionY
└─── sample 5: functionA → functionB → functionC

Result: functionC took 60% of the time
```

</div>

---

## التسجيل

### خطوات التسجيل:

1. افتح **CPU Profiler** في DevTools
2. اضغط **Record** (الزرار الأحمر) لبدء التسجيل
3. نفّذ الـ interaction اللي عايز تحللها في الـ app
4. اضغط **Stop** لإيقاف التسجيل
5. انتظر ريثما يتم تحليل البيانات

### Load All CPU Samples

بدل التسجيل اليدوي، تقدر تضغط **Load all CPU samples** عشان تجيب كل العينات المتاحة في الـ VM buffer.

> 💡 **ملاحظة:** الـ VM بيستخدم **ring buffer** — العينات الجديدة بتكتب فوق القديمة. لو الـ app شغال من فترة، ممكن تاخد بس آخر عينات.

### تسجيل من لحظة بدء التشغيل

لو عايز تحلل الأداء من أول ثانية في الـ app (مش بس بعد ما تفتح DevTools):

<div dir="ltr">

```bash
# Flutter app
flutter run --profile --start-paused

# Dart CLI app — fills the buffer then stops (not a ring buffer)
dart run --profile-startup your_app.dart

# Flutter app — same but with profile mode
flutter run --profile --profile-startup
```

</div>

الفرق:
- `--start-paused`: الـ app بيوقف في الـ main isolate قبل أي كود — تفتح DevTools وتكمّل
- `--profile-startup`: الـ VM بيسجل من البداية ويوقف لما الـ buffer يتملى بدل ما يكتب فوق القديم

---

## الـ Sampling Rate

| الـ Rate | التردد | الاستخدام |
|---------|--------|----------|
| **Low** | 1,000 Hz | تأثير أقل على الأداء، بيانات أخشن |
| **Medium** (افتراضي) | 4,000 Hz | توازن جيد |
| **High** | 20,000 Hz | بيانات أدق، buffer يتملأ أسرع |

![Sampling Rate Menu](https://docs.flutter.dev/assets/images/docs/tools/devtools/cpu-sampling-rate-menu.png)

---

## طرق عرض البيانات

### 1. Bottom Up View

بتعرض الـ **leaf functions** (الـ functions اللي في آخر الـ call stack) كـ roots.

**متى تستخدمه؟** لما عايز تعرف إيه الـ function الأكتر تنفيذاً.

![Bottom Up View](https://docs.flutter.dev/assets/images/docs/tools/devtools/bottom-up-view.png)

| العمود | المعنى |
|--------|--------|
| **Total Time** | وقت الـ function + كل الـ functions اللي استدعتهم |
| **Self Time** | وقت الـ function نفسها بس |

> 💡 **High Self Time** = الـ function دي في أعلى الـ call stack كتير = هي الـ bottleneck.

---

### 2. Call Tree

بتعرض الـ call stack من فوق لتحت — الـ roots هي أول function اتشغلت.

**متى تستخدمه؟** لما عايز تفهم إيه الـ path اللي بياخد أكتر وقت.

![Call Tree](https://docs.flutter.dev/assets/images/docs/tools/devtools/call-tree.png)

| العمود | المعنى |
|--------|--------|
| **Total Time** | وقت الـ function + كل اللي هي استدعتهم |
| **Self Time** | وقتها هي بس |

> 💡 **High Total Time** = الـ function دي في أسفل call stacks طويلة كتير.

---

### 3. Method Table

بتعرض جدول بكل الـ methods مع الوقت الكلي والـ self time.

![Method Table](https://docs.flutter.dev/assets/images/docs/tools/devtools/method-table.png)

لما تضغط على method معينة، بتشوف **call graph** بتاعها:
- كل الـ callers (من استدعاها) مع النسبة المئوية لكل مسار
- كل الـ callees (هي استدعت مين) مع النسبة المئوية
- مقارنة التوزيع الكلي للوقت بين كل المسارات

![Table Element](https://docs.flutter.dev/assets/images/docs/tools/devtools/table-element.png)

---

### 4. Flame Chart

![CPU Flame Chart](https://docs.flutter.dev/assets/images/docs/tools/devtools/cpu-flame-chart.png)

تمثيل مرئي للـ Call Tree. **العرض = الوقت** — كل ما الـ block أعرض، كل ما الـ function أخدت وقت أكتر.

**التنقل:**
- **Scroll** للـ zoom in/out
- **Click + drag** للتحريك
- اضغط **?** لشرح التنقل

![Flame Chart Help](https://docs.flutter.dev/assets/images/docs/tools/devtools/flame-chart-help.png)

---

## مقارنة طرق العرض

| الحالة | الطريقة الأنسب |
|--------|---------------|
| عايز تلاقي الـ function الأبطأ مباشرة | Bottom Up |
| عايز تفهم المسار الكامل للمشكلة | Call Tree |
| عايز نظرة سريعة على كل الـ functions | Method Table |
| عايز تصور مرئي للتنفيذ | Flame Chart |

---

## الفلترة

تقدر تفلتر البيانات حسب:
- **Library** — اعرض بس functions من library معينة
- **Method name** — ابحث عن function بالاسم
- **UserTag** — لو ضبّطت UserTags في كودك

### UserTag بالكود:

<div dir="ltr">

```dart
import 'dart:developer';

final myTag = UserTag('my-feature');
final previousTag = myTag.makeCurrent();

// ... your code to profile

previousTag.makeCurrent(); // restore the previous tag
```

</div>

![Filter by Tag](https://docs.flutter.dev/assets/images/docs/tools/devtools/filter-by-tag.png)

---

## Display Guidelines

فعّل **Display vertical guidelines** عشان تشوف خطوط رأسية بين كل parent وـ children في الـ call tree العميق.

![Display Options](https://docs.flutter.dev/assets/images/docs/tools/devtools/display-options.png)

---

> ⚠️ **تذكير:** استخدم دايماً **profile mode** (`flutter run --profile`) — نتايج debug mode مش بتعبّر عن الأداء الحقيقي.

---

## مصادر

- [Use the CPU profiler view](https://docs.flutter.dev/tools/devtools/cpu-profiler) — التوثيق الرسمي
- [Mastering DevTools — CPU Profiler](https://medium.com/@fluttergems/mastering-dart-flutter-devtools-cpu-profiler-view-part-6-of-8-31e24eae6bf8) — مقال تفصيلي

---

← [Performance View](./01-performance-view.md) | [Memory View](./03-memory-view.md) →

</div>
