<div dir="rtl">

# Debugger

> 🟠 متقدم

---

## ليه محتاج الـ Debugger في DevTools؟

`print()` بيساعد لكنه مش كافي دايماً. لما يكون في bug معقد وعايز توقف عند سطر معين، تشوف قيم المتغيرات في اللحظة دي، وتتابع التنفيذ خطوة بخطوة — ده الـ Debugger.

> ⚠️ **ملاحظة:** لو شغّلت الـ app من **VS Code**، DevTools بتخفي تبويبة الـ Debugger تلقائياً. استخدم debugger الـ VS Code المدمج بدلاً منه.

---

## فتح الـ Debugger

1. شغّل الـ app في **debug mode**
2. افتح DevTools
3. اضغط على تبويبة **Debugger**

بمجرد ما تفتحه، بيحمّل تلقائياً كود نقطة الدخول الرئيسية للـ app (`main.dart`).

![Debugger](https://docs.flutter.dev/assets/images/docs/tools/devtools/debugger_screenshot.png)

---

## التنقل في الكود

### فتح ملف
- اضغط على **Libraries** في أعلى يمين الشاشة
- أو اضغط `Ctrl/Cmd + P`
- ابحث عن اسم الملف

---

## الـ Breakpoints

### ضبط Breakpoint

اضغط على **رقم السطر** في يسار منطقة الكود. هتظهر نقطة حمراء — ده الـ breakpoint.

### حذف Breakpoint

اضغط على النقطة الحمراء تاني مرة.

### قايمة الـ Breakpoints

كل الـ breakpoints اللي ضبّتها بتظهر في **Breakpoints** في يسار الشاشة.

> ⚠️ **تحذير:** الـ breakpoints بتتمسح تلقائياً لما تعمل **hot restart**.

---

## لما الـ App يوقف عند Breakpoint

### Call Stack Area

بتعرض سلسلة الاستدعاءات — إيه الـ function اللي استدعت إيه:

<div dir="ltr">

```
▶ myButtonHandler (my_widget.dart:42)
  build (my_widget.dart:38)
  _buildUI (my_widget.dart:25)
  StatefulWidget.build
  ...
```

</div>

اضغط على أي frame في الـ call stack عشان تشوف كودها والمتغيرات بتاعتها.

### Variables Area

بتعرض كل المتغيرات المتاحة في الـ frame الحالية:

- اضغط على object عشان توسعه وتشوف fields بتاعته
- مرّر الـ mouse على object عشان يستدعي `toString()` ويعرض النتيجة

---

## التنفيذ خطوة بخطوة

> 💡 أزرار الـ stepping بتكون **فعّالة فقط لما يكون الـ app واقف عند breakpoint**.

| الزرار | الاختصار | الوظيفة |
|--------|---------|---------|
| **Step In** | F11 | ادخل جوه الـ function المستدعاة |
| **Step Over** | F10 | نفّذ السطر الحالي وتجاوز الاستدعاء |
| **Step Out** | Shift+F11 | اخرج من الـ function الحالية |
| **Resume** | F8 | استمر في التنفيذ العادي |

### الفرق بين Step In وStep Over

<div dir="ltr">

```dart
int result = calculateTotal(items); // ← you are here

// Step In  → enters calculateTotal() and starts tracing its code
// Step Over → executes all of calculateTotal() and stops at the next line
```

</div>

---

## التحكم في الـ Exceptions

من الـ **Ignore** dropdown في أعلى الشاشة:

| الخيار | المعنى |
|--------|--------|
| **Ignore** (افتراضي) | مش بيوقف عند exceptions |
| **Unhandled** | بيوقف بس عند الـ exceptions اللي مش اتـ catch |
| **All** | بيوقف عند كل الـ exceptions حتى اللي اتـ catch |

---

## الـ Console Output

في أسفل منطقة الكود، بيظهر كل الـ `stdout` و`stderr` من الـ app. نفس البيانات بتلاقيها في **Logging View**.

---

## مصادر

- [Use the Debugger](https://docs.flutter.dev/tools/devtools/debugger) — التوثيق الرسمي
- [Debugging Flutter apps](https://docs.flutter.dev/testing/debugging) — دليل شامل للتصحيح

---

← [فهرس الفصل](./README.md) | [Console](./02-console.md) →

</div>
