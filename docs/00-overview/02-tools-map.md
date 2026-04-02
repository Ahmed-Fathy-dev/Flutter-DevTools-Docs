<div dir="rtl">

# خريطة الأدوات

> 🟢 مبتدئ

---

## جدول الأدوات الكامل

| الأداة | Flutter Mobile | Flutter Desktop | Flutter Web | Dart CLI |
|--------|:--------------:|:---------------:|:-----------:|:--------:|
| Flutter Inspector | ✅ | ✅ | ✅ | ❌ |
| Performance View | ✅ | ✅ | ❌ | ❌ |
| CPU Profiler | ✅ | ✅ | ❌ | ✅ |
| Memory View | ✅ | ✅ | ❌ | ✅ |
| Network View | ✅ | ✅ | ❌ | ✅ |
| Debugger | ✅ | ✅ | ✅ | ✅ |
| Logging View | ✅ | ✅ | ✅ | ✅ |
| Console | ✅ | ✅ | ✅ | ✅ |
| App Size Tool | ✅ | ✅ | ✅ | ❌ |
| Deep Links Validator | ✅ | ❌ | ❌ | ❌ |

> ⚠️ **ملاحظة:** Flutter web apps — استخدم **Chrome DevTools** بدل Performance View و Network View و CPU Profiler.

---

## الأدوات مجمعة حسب الغرض

### 🔍 فحص الـ UI
```
Flutter Inspector
  ├── Widget tree visualization
  ├── Layout debugging
  ├── Flex Explorer (Row/Column)
  └── Visual debugging tools
```

### ⚡ تحليل الأداء
```
Performance View
  ├── Frames chart (UI + Raster threads)
  ├── Jank detection
  └── Timeline events

CPU Profiler
  ├── Recording CPU samples
  ├── Bottom-up / Call tree / Flame chart
  └── Method table

Memory View
  ├── Heap chart
  ├── Profile tab
  ├── Diff snapshots
  └── Trace instances
```

### 🐛 التصحيح
```
Debugger
  ├── Breakpoints
  ├── Step in / Step over / Step out
  └── Call stack + Variables

Console
  ├── stdout monitoring
  ├── Expression evaluation
  └── Heap snapshot browsing

Logging View
  ├── GC events
  ├── Flutter framework events
  └── Custom app logs
```

### 📡 تحليل البيانات
```
Network View
  ├── HTTP / HTTPS / WebSocket
  ├── Request/Response headers + body
  └── Timing data

App Size Tool
  ├── Treemap visualization
  ├── Dominator tree
  └── Build comparison (diff)

Deep Links Validator
  ├── Android App Links
  └── iOS Universal Links
```

---

## Dart vs Flutter

بعض الأدوات بتشتغل مع Dart بدون Flutter:

| الأداة | Dart CLI | ملاحظة |
|--------|:--------:|--------|
| CPU Profiler | ✅ | مفيد لـ Dart server-side apps |
| Memory View | ✅ | نفس المفاهيم |
| Debugger | ✅ | source-level debugging |
| Logging View | ✅ | كل الـ logs |
| Network View | ✅ | HTTP من dart:io |
| Flutter Inspector | ❌ | Flutter فقط |
| Performance View | ❌ | Flutter فقط |

---

← [فهرس الفصل](./README.md) | [دليل القرار](./03-decision-guide.md) →

</div>
