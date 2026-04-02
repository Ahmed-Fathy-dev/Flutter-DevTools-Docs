<div dir="rtl">

# Network View

> 🟡 متوسط

---

## ليه محتاج Network View؟

تخيل إن الـ app بيعمل API call وبتاخد 3 ثواني. مش عارف هل الـ request بيتبعت صح؟ الـ headers صح؟ الـ response بييجي كامل؟

ال Network View بيعرضلك كل ده في لحظته.

---

## الـ Traffic اللي بيتسجل

ال Network View بيسجل الـ traffic الجاي من:

| المكتبة / الـ Package | الوصف |
|----------------------|-------|
| `dart:io` HttpClient | الـ HTTP client الأصلي في Dart |
| `dio` package | أشهر HTTP client في Flutter |
| `http_profile` package | أي traffic بيستخدم HTTP profiling API |
| `cupertino_http` package | iOS native HTTP |
| `cronet_http` package | Android Chromium HTTP |
| `ok_http` package | Android OkHttp |

> ⚠️ **ملاحظة:** Flutter web apps مش مدعومة — استخدم Chrome DevTools بدلاً منها.

---

## الاستخدام

### فتح الـ Network View

1. افتح DevTools وهو متصل بالـ app
2. اضغط تبويبة **Network**
3. التسجيل بيبدأ تلقائياً

### التحكم في التسجيل

- **Pause** — وقّف التسجيل مؤقتاً
- **Resume** — استأنف التسجيل

---

## واجهة الـ Network View

![Network View](https://docs.flutter.dev/assets/images/docs/tools/devtools/network_screenshot.png)

### الجانب الأيسر: قايمة الـ Requests

كل request بيظهر كـ row في الجدول. الـ requests اللي لسه مستنية response بتظهر كـ **Pending**.

### الجانب الأيمن: تفاصيل الـ Request

لما تضغط على request:

| التبويبة | المحتوى |
|---------|---------|
| **General** | URL، method، status code، timing |
| **Request Headers** | headers اللي بعتها |
| **Request Body** | الـ body بتاع الـ request |
| **Response Headers** | headers الرد |
| **Response Body** | محتوى الرد |
| **Timing** | تفصيل توقيت كل مرحلة |

---

## البحث والفلترة

### البحث

اكتب أي نص في خانة البحث عشان تفلتر الـ requests — بيبحث في الـ URL، الـ method، الـ status، والـ type.

![Network Search and Filter](https://docs.flutter.dev/assets/images/docs/tools/devtools/network_search_and_filter.png)

### الفلترة المتقدمة

الـ filter keys الرسمية وـ aliases بتاعتها:

| الـ Key الكامل | الاختصار | المثال |
|---------------|---------|--------|
| `method` | `m` | `m:get` أو `method:post` |
| `status` | `s` | `s:200` أو `status:404` |
| `type` | `t` | `t:json` أو `type:html` |

> 💡 أي نص من غير key بيبحث في كل الـ fields (URL، method، status، type).

<div dir="ltr">

```
# Filter by method
m:get
method:post

# Filter by status code
s:200
status:404

# Filter by content type
t:json
type:html

# Combined filter — endpoint + method + status + type
api/users m:get s:200 t:json
```

</div>

![Network Filter Dialog](https://docs.flutter.dev/assets/images/docs/tools/devtools/network_filter_dialog.png)

---

## تسجيل الـ Requests من أول تشغيل الـ App

بشكل افتراضي، Network View بيسجل بس الـ requests اللي حصلت بعد ما فتحته. لو عايز تسجل من أول لحظة:

### الخطوات:

**الخطوة 1:** شغّل الـ app في حالة pause:

<div dir="ltr">

```bash
# Flutter
flutter run --start-paused

# Dart CLI
dart run --pause-isolates-on-start --observe your_app.dart
```

</div>

**الخطوة 2:** افتح DevTools وروح لـ Network View، تأكد إن التسجيل شغّال.

**الخطوة 3:** استأنف الـ app من الزرار في DevTools.

![Network Startup Resume](https://docs.flutter.dev/assets/images/docs/tools/devtools/network_startup_resume.png)

الآن كل الـ network activity من أول ثانية هيتسجل.

---

## التكامل مع Performance View

الـ HTTP requests بتظهر كـ **asynchronous events** في Timeline view في Performance View. مفيد لو عايز تشوف علاقة الـ network requests بالـ frame rendering.

---

## مصادر

- [Use the Network view](https://docs.flutter.dev/tools/devtools/network) — التوثيق الرسمي
- [Mastering DevTools — Network View](https://medium.com/@fluttergems/mastering-dart-flutter-devtools-network-view-part-4-of-8-afce2463687c) — مقال تفصيلي

---

← [فهرس الفصل](./README.md) | [App Size Tool](./02-app-size.md) →

</div>
