<div dir="rtl">

# التشغيل من VS Code

> 🟢 مبتدئ

---

## المتطلبات

لازم تثبت extensions اتنين:

| الـ Extension | الوصف | الإلزامية |
|--------------|-------|-----------|
| **Dart** | دعم لغة Dart (syntax, debugging, analysis) | إلزامي ✅ |
| **Flutter** | دعم Flutter (hot reload, device management) | مستحسن ✅ |

---

## الخطوة الأولى: تثبيت الـ Extensions

1. افتح VS Code
2. اضغط `Ctrl+Shift+X` (أو `Cmd+Shift+X` على macOS) لفتح Extensions panel
3. ابحث عن **Dart**، ثبّته
4. ابحث عن **Flutter**، ثبّته

---

## الخطوة الثانية: فتح المشروع

افتح الـ folder اللي فيه `pubspec.yaml` بتاع المشروع:

<div dir="ltr">

```
File → Open Folder → [select project folder]
```

</div>

> ⚠️ **مهم:** لازم تفتح الـ **root folder** اللي فيه `pubspec.yaml` مباشرة، مش مجلد أعلى منه أو أقل.

---

## الخطوة الثالثة: تشغيل الـ App

اضغط `F5` أو روح لـ **Run → Start Debugging**.

---

## الخطوة الرابعة: فتح DevTools

بعد ما الـ debug session تبدأ، في طريقتين:

### الطريقة الأولى: Command Palette
1. اضغط `F1` لفتح Command Palette
2. اكتب **Open DevTools**
3. اختار الأداة اللي عايزها

### الطريقة الثانية: Language Status Area
في أسفل يمين VS Code، فيه أيقونة `{}` جنب **Dart**. اضغط عليها وهتلاقي روابط لفتح DevTools.

---

## إعدادات مفيدة

### تضمين DevTools داخل VS Code أو في Browser

بشكل افتراضي DevTools بيفتح **داخل VS Code**. لو عايزه يفتح في الـ browser:

<div dir="ltr">

```json
// settings.json
{
  "dart.embedDevTools": false
}
```

</div>

### التحكم في موقع الـ window

<div dir="ltr">

```json
// settings.json
{
  "dart.devToolsLocation": "beside"  // "beside" or "active"
}
```

</div>

---

## ملاحظة على الـ Debugger

> ⚠️ **مهم:** لو شغّلت الـ app من VS Code، DevTools **بتخفي تبويبة الـ Debugger** — لأن VS Code عنده debugger مدمج أقوى. استخدم debugger الـ VS Code مباشرة.

---

## مصادر

- [Run DevTools from VS Code](https://docs.flutter.dev/tools/devtools/vscode) — التوثيق الرسمي
- [Dart extension settings](https://dartcode.org/docs/settings/) — كل إعدادات الـ Dart extension

---

← [Android Studio](./01-android-studio.md) | [Command Line](./03-cli.md) →

</div>
