<div dir="rtl">

# التشغيل من Command Line

> 🟢 مبتدئ

---

## متى تستخدم الـ CLI؟

- مش بتستخدم IDE
- بتشتغل على Dart CLI app مش Flutter
- عايز تشغّل DevTools على server أو CI machine
- عايز تتحكم في الـ port يدوياً

---

## الخطوة الأولى: التأكد من تثبيت Dart

<div dir="ltr">

```bash
dart --version
```

</div>

لو Dart مثبت صح، هيظهرلك رقم الإصدار. Dart بييجي مدمج مع Flutter SDK تلقائياً.

---

## الخطوة الثانية: تشغيل DevTools

<div dir="ltr">

```bash
dart devtools
```

</div>

الـ output هيكون كده:

<div dir="ltr">

```
Serving DevTools at http://127.0.0.1:9100
```

</div>

افتح الرابط ده في **Chrome**.

---

## الخطوة الثالثة: تشغيل الـ App

في terminal تاني، شغّل الـ Flutter app:

<div dir="ltr">

```bash
cd path/to/your/flutter/app
flutter run
```

</div>

الـ output هيحتوي على رابطين:

<div dir="ltr">

```
An Observatory debugger and profiler on iPhone is available at:
http://127.0.0.1:51830/u37pq71Re0k=/

The Flutter DevTools debugger and profiler is available at:
http://127.0.0.1:9100?uri=http://127.0.0.1:51830/u37pq71Re0k=/
```

</div>

افتح الرابط التاني (اللي فيه `?uri=`) في Chrome — هيفتح DevTools متصل بالـ app مباشرة.

---

## Security Token

لاحظ الـ URL فيه جزء زي `u37pq71Re0k=` — ده **security token** بيتغير مع كل تشغيل للـ app.

> ⚠️ **مهم:** كل مرة بتعمل restart للـ app، لازم تفتح الـ URL الجديد اللي فيه الـ token الجديد.

---

## لو DevTools فقد الاتصال

لو الاتصال انقطع، هيظهرلك **Connect dialog** تقدر تحط فيه الـ Dart VM Service URL يدوياً:

<div dir="ltr">

```
http://127.0.0.1:51830/u37pq71Re0k=/
```

</div>

---

## تسجيل الـ Network Requests من أول تشغيل الـ App

لو عايز تسجل الـ network requests حتى اللي بتحصل في أول ثانية من تشغيل الـ app:

### الخطوة الأولى: شغّل الـ app في حالة pause

<div dir="ltr">

```bash
# Flutter app
flutter run --start-paused

# or Dart CLI app
dart run --pause-isolates-on-start --observe your_app.dart
```

</div>

### الخطوة الثانية: افتح DevTools وروح لـ Network screen

تأكد إن الـ recording شغال (الزرار الأحمر ظاهر).

### الخطوة الثالثة: استأنف الـ app

اضغط زرار الـ resume في DevTools أو في الـ terminal.

الآن كل الـ network traffic من أول لحظة بيتسجل.

---

## تحديث DevTools

DevTools بيتحدث تلقائياً مع تحديث Flutter SDK:

<div dir="ltr">

```bash
flutter upgrade
```

</div>

---

## مصادر

- [Run DevTools from CLI](https://docs.flutter.dev/tools/devtools/cli) — التوثيق الرسمي

---

← [VS Code](./02-vscode.md) | [فهرس الفصل](./README.md) →

</div>
