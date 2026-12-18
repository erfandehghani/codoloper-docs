---
title: "معرفی Reflection"
section: "معرفی Reflection"
document: "Java"
order: 1
---

# معرفی Reflection

Reflection API امکان بررسی و تغییر رفتار زمان اجرای برنامه‌های در حال اجرا در JVM را فراهم می‌کند.

### کاربردها

-   بررسی ساختار کلاس‌ها، متدها، فیلدها و Constructorها در زمان اجرا
-   فراخوانی متدها و دسترسی به فیلدها به‌صورت دینامیک
-   پیاده‌سازی frameworks مانند Spring و Hibernate
-   ابزارهای تست و دیباگ

### کلاس‌های اصلی

```java
// دریافت Class
Class<?> clazz = Class.forName("com.example.MyClass");
Class<?> clazz2 = MyClass.class;
Class<?> clazz3 = obj.getClass();
```

### ملاحظات امنیتی

-   Reflection **کندتر** از فراخوانی مستقیم است
-   کنترل دسترسی متفاوت عمل می‌کند
-   ممکن است با security manager ناسازگار باشد
