<div dir="rtl">

# Debug Console

> 🟠 متقدم

---

## ما هو الـ Debug Console؟

الـ Debug Console في DevTools بيديك طريقة تتفاعل مع الـ app وانت مشغله — بدون ما تغير الكود وتعمل hot reload.

---

## 1. مراقبة الـ Output

الـ Console بيعرض كل الـ `stdout` و`stderr` من الـ app في الـ real time:

<div dir="ltr">

```dart
print('User logged in: ${user.email}');
debugPrint('Widget built: ${widget.runtimeType}');
```

</div>

كل ده بيظهر في الـ Console فور تنفيذه.

---

## 2. تقييم Expressions

لو الـ app واقف عند **breakpoint** أو شغّال في **debug mode**، تقدر تكتب أي Dart expression في الـ Console وتشوف نتيجته فوراً.

### أمثلة:

<div dir="ltr">

```dart
// Evaluate a simple expression
2 + 2
// → 4

// Inspect a variable value
user.email
// → "ahmed@example.com"

// Call a method
list.length
// → 42

// Even complex expressions work
items.where((item) => item.price > 100).length
// → 7
```

</div>

---

## 3. حفظ القيم في متغيرات مؤقتة

الـ Console بيديك 6 متغيرات مؤقتة (`$0` لـ `$5`) تحفظ فيهم نتايج:

<div dir="ltr">

```dart
// Save result to $0
user.profile
// → UserProfile object

// Now you can use $0
$0.fullName
// → "Ahmed Mohamed"

$0.age
// → 28
```

</div>

---

## 4. فحص الـ Widgets

لما تضغط على widget في شاشة **Flutter Inspector**، الـ variable المقابلة بتظهر في الـ Console وتقدر تفحصها.

---

## 5. تصفح الـ Heap Snapshot

من **Memory View → Diff Snapshots**، تقدر تحفظ instances من الـ heap كـ Console variables:

- **حفظ instance واحدة:** اضغط على الـ instance واختار "Store as Console Variable"
- **حفظ كل instances لـ class:** من الـ class، اختار "Store all instances"

بعدين تقدر تفحص الـ instances دي في الـ Console:

<div dir="ltr">

```dart
// After saving an instance as $0
$0.someField
// → the field value

// Inspect inbound references (who is pointing to this object)
$0
```

</div>

---

## الـ Console متاح من

- **Inspector** screen
- **Debugger** screen
- **Memory** screen

---

## مصادر

- [Debug Console view](https://docs.flutter.dev/tools/devtools/console) — التوثيق الرسمي

---

← [Debugger](./01-debugger.md) | [Logging View](./03-logging.md) →

</div>
