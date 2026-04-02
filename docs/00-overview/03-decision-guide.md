<div dir="rtl">

# دليل القرار

> 🟢 مبتدئ

---

## عندي مشكلة → أستخدم إيه؟

### مشاكل الأداء

| المشكلة | الأداة | الرابط |
|---------|--------|--------|
| الـ app بطيء أو في تقطيع (jank) في الـ animations | Performance View | [→](../03-performance/01-performance-view.md) |
| المعالج مشغول بشكل غير طبيعي | CPU Profiler | [→](../03-performance/02-cpu-profiler.md) |
| الـ app بياخد ذاكرة كتير مع الوقت | Memory View | [→](../03-performance/03-memory-view.md) |
| في memory leak مش عارف مصدره | Memory View → Diff Snapshots | [→](../03-performance/03-memory-view.md) |
| الـ images بتاخد ذاكرة أكتر من اللازم | Flutter Inspector → Highlight Oversized Images | [→](../02-inspector/01-flutter-inspector.md) |

### مشاكل الـ UI

| المشكلة | الأداة | الرابط |
|---------|--------|--------|
| Widget مش بيظهر صح أو في مسافات غريبة | Flutter Inspector → Show Guidelines | [→](../02-inspector/01-flutter-inspector.md) |
| Row أو Column مش بتتوزع صح | Flutter Inspector → Flex Explorer | [→](../02-inspector/01-flutter-inspector.md) |
| النص مش متوازي صح | Flutter Inspector → Show Baselines | [→](../02-inspector/01-flutter-inspector.md) |
| الـ app بيعيد رسم أجزاء كتير من غير سبب | Flutter Inspector → Highlight Repaints | [→](../02-inspector/01-flutter-inspector.md) |
| الـ animation سريعة وصعبة تتابعها | Flutter Inspector → Slow Animations | [→](../02-inspector/01-flutter-inspector.md) |

### مشاكل الـ Network

| المشكلة | الأداة | الرابط |
|---------|--------|--------|
| Network requests بتتأخر أو بترجع error | Network View | [→](../05-analysis/01-network.md) |
| عايز تشوف الـ request/response headers | Network View → Request Details | [→](../05-analysis/01-network.md) |
| عايز تسجل الـ requests من أول تشغيل الـ app | Network View → Startup Recording | [→](../05-analysis/01-network.md) |

### مشاكل الكود

| المشكلة | الأداة | الرابط |
|---------|--------|--------|
| عايز توقف عند سطر معين وتتابع التنفيذ | Debugger | [→](../04-debugging/01-debugger.md) |
| عايز تقيّم expression وانت في الـ debug session | Console | [→](../04-debugging/02-console.md) |
| عايز تشوف الـ logs والأحداث | Logging View | [→](../04-debugging/03-logging.md) |
| في exception مش فاهم مصدره | Debugger → Break on Exceptions | [→](../04-debugging/01-debugger.md) |

### مشاكل الحجم والنشر

| المشكلة | الأداة | الرابط |
|---------|--------|--------|
| حجم الـ APK أو IPA كبير | App Size Tool | [→](../05-analysis/02-app-size.md) |
| عايز تعرف إيه الكود اللي بيزود الحجم | App Size Tool → Dominator Tree | [→](../05-analysis/02-app-size.md) |
| Deep links مش بتشتغل على Android أو iOS | Deep Links Validator | [→](../05-analysis/03-deep-links.md) |

---

## مسار التعلم المقترح

<div dir="ltr">

```
🟢 Start here
│
├── 01. Flutter Inspector     ← Foundation — understanding the widget tree
│
├── 02. Performance View      ← Diagnosing jank
│
├── 03. Network View          ← Monitoring requests
│
├── 04. Debugger              ← Debugging code
│
├── 05. CPU Profiler          ← Deeper performance analysis
│
├── 06. Memory View           ← Hardest tool — start after practice
│
└── 07. App Size Tool         ← Before release
```

</div>

---

← [فهرس الفصل](./README.md) | [الإعداد والتشغيل](../01-setup/) →

</div>
