<div dir="rtl">

# Deep Links Validator

> 🟡 متوسط

---

## ليه محتاج Deep Links Validator؟

إعداد الـ deep links يدوياً صعب — محتاج تضبط حاجات في الـ server (`.well-known` file)، وفي الـ AndroidManifest.xml، وفي الـ Info.plist على iOS. أي خطأ في أي مكان والـ links مش هتشتغل.

Deep Links Validator بيفحص كل الـ chain دي ويقولك فين بالظبط المشكلة.

> 💡 **ملاحظة:** الأداة دي متاحة من **Flutter 3.27** وبتشتغل على **Android وiOS** بس.

---

## أنواع الـ Deep Links

| النوع | المنصة | الوصف |
|-------|--------|-------|
| **App Links** | Android | روابط HTTPS بتفتح الـ app مباشرة |
| **Universal Links** | iOS | روابط HTTPS بتفتح الـ app مباشرة |
| **Custom Scheme** | الاتنين | روابط من نوع `myapp://path` |

> 💡 **App Links وUniversal Links أفضل** من Custom Scheme — بتشتغل كـ HTTPS عادي لو الـ app مش مثبت.

---

## استخدام الأداة

### الخطوات:

1. افتح **DevTools**
2. اضغط تبويبة **Deep Links**
3. اضغط **Import project** واختار مجلد المشروع
4. الأداة هتحلل الـ configuration وتعرض النتايج

![Deep Links Validator](https://docs.flutter.dev/assets/images/docs/tools/devtools/deep-link-validator.png)

---

## ما اللي بتفحصه الأداة؟

### Android
- ملف `AndroidManifest.xml` — الـ intent filters
- ملف `assetlinks.json` على الـ server
- إعداد الـ app signing

### iOS
- ملف `Info.plist` — الـ Associated Domains
- ملف `apple-app-site-association` على الـ server

---

## أكثر الأخطاء شيوعاً

| الخطأ | السبب | الحل |
|-------|-------|------|
| الـ `assetlinks.json` مش موجود | لم يتم رفعه على الـ server | ارفع الملف على `https://yourdomain.com/.well-known/assetlinks.json` |
| خطأ في الـ fingerprint | الـ SHA-256 غلط | تأكد من fingerprint الـ app signing |
| الـ `autoVerify` مش موجود | نسيان في الـ manifest | ضيف `android:autoVerify="true"` في الـ intent filter |
| الـ Associated Domain خطأ | خطأ إملائي في الـ domain | تأكد من تطابق الـ domain في الـ Info.plist والـ server |

---

## مصادر

- [Validate Deep Links](https://docs.flutter.dev/tools/devtools/deep-links) — التوثيق الرسمي
- [Set up deep linking](https://docs.flutter.dev/ui/navigation/deep-linking) — دليل إعداد الـ deep links
- [Set up app links for Android](https://docs.flutter.dev/cookbook/navigation/set-up-app-links) — خطوات Android
- [Set up universal links for iOS](https://docs.flutter.dev/cookbook/navigation/set-up-universal-links) — خطوات iOS
- [Google I/O 2024 — Deep Links Validator demo](https://www.youtube.com/watch?v=BGAoYKdPnY8) — عرض عملي للأداة

---

← [App Size Tool](./02-app-size.md) | [فهرس الفصل](./README.md) →

</div>
