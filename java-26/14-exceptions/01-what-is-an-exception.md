---
title: "استثنا چیست؟"
section: "استثناها"
document: "Java"
order: 1
---

# استثنا چیست؟

استثنا رویدادی است که در طول اجرای برنامه رخ می‌دهد و جریان عادی دستورات را مختل می‌کند. استفاده از استثناها مکانیزمی قدرتمند برای مدیریت خطا ارائه می‌دهد.

### انواع استثنا

-   **Error** — مشکلات جدی (OutOfMemoryError, StackOverflowError) که معمولاً قابل بازیابی نیستند
-   **Checked Exception** — استثناهایی که کامپایلر بررسی می‌کند و باید مدیریت شوند (IOException, SQLException)
-   **Unchecked Exception (RuntimeException)** — استثناهایی که کامپایلر بررسی نمی‌کند (NullPointerException, ArrayIndexOutOfBoundsException)

### ساختار Inheritance

```
Throwable
├── Error (عدم بازیابی)
│   ├── OutOfMemoryError
│   └── StackOverflowError
└── Exception
    ├── RuntimeException (Unchecked)
    │   ├── NullPointerException
    │   ├── ArrayIndexOutOfBoundsException
    │   └── IllegalArgumentException
    └── IOException (Checked)
        ├── FileNotFoundException
        └── SQLException
```
