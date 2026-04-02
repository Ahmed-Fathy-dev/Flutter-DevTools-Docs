<div dir="rtl">

# Logging View

> 🟡 متوسط

---

## ما هو الـ Logging View؟

الـ Logging View بيجمع كل الأحداث والـ logs في مكان واحد — من Dart runtime، و Flutter framework، ومن كودك أنت.

![Logging View](https://docs.flutter.dev/assets/images/docs/tools/devtools/logging_log_entries.png)

---

## الأحداث اللي بتظهر تلقائياً

| النوع | المصدر | مثال |
|-------|--------|------|
| **GC Events** | Dart VM | `GC: old space: 12.3MB → 8.1MB` — بتظهر تلقائياً لأي garbage collection |
| **Frame Events** | Flutter framework | إنشاء frames |
| **stdout / stderr** | كودك | نتيجة `print()` |
| **Custom logs** | كودك | logs من `dart:developer` |

---

## إضافة Logs من كودك

### الطريقة الأبسط: print

<div dir="ltr">

```dart
print('Something happened');
```

</div>

بتظهر في الـ Logging View وفي الـ Console.

### الطريقة الاحترافية: dart:developer

#### مستويات الـ Log (Levels)

| المستوى | القيمة | الاستخدام |
|---------|:------:|----------|
| `FINEST` | 300 | تفاصيل دقيقة جداً للـ debugging |
| `FINER` | 400 | تفاصيل دقيقة |
| `FINE` | 500 | معلومات debugging عامة |
| `CONFIG` | 700 | معلومات الإعداد |
| `INFO` | 800 | رسائل معلوماتية عادية |
| `WARNING` | 900 | تحذيرات — مشكلة محتملة |
| `SEVERE` | 1000 | أخطاء خطيرة |
| `SHOUT` | 1200 | أخطاء بالغة الخطورة |

<div dir="ltr">

```dart
import 'dart:developer';

// simple log (level: INFO = 800 by default)
log('User logged in');

// log with extra info
log(
  'API request failed',
  name: 'NetworkService',
  error: exception,
  stackTrace: stackTrace,
  level: 900, // WARNING level
);

// log with custom data (shown as JSON)
log(
  'User action',
  name: 'Analytics',
  error: {
    'action': 'button_tap',
    'screen': 'home',
    'timestamp': DateTime.now().toIso8601String(),
  },
);
```

</div>

### الفرق بين print وdart:developer log

| | `print()` | `dart:developer log()` |
|--|:---------:|:---------------------:|
| بيظهر في Logging View | ✅ | ✅ |
| بيظهر في Console | ✅ | ✅ |
| دعم levels | ❌ | ✅ |
| دعم error + stackTrace | ❌ | ✅ |
| اسم مخصص للـ logger | ❌ | ✅ |
| بيانات مخصصة (JSON) | ❌ | ✅ |

---

## مسح الـ Logs

اضغط زرار **Clear logs** عشان تمسح كل الـ entries الموجودة.

---

## مصادر

- [Use the Logging view](https://docs.flutter.dev/tools/devtools/logging) — التوثيق الرسمي
- [Debugging Flutter apps programmatically](https://docs.flutter.dev/testing/code-debugging) — logging بالكود
- [Mastering DevTools — Logging View](https://medium.com/@fluttergems/mastering-dart-flutter-devtools-logging-view-part-5-of-8-b634f3a3af26) — مقال تفصيلي

---

← [Console](./02-console.md) | [فهرس الفصل](./README.md) →

</div>
