---
title: "اکلیپس"
section: "اجرای اولین برنامه جاوا"
document: "Java"
order: 6
---

# اکلیپس

## معرفی و نصب

Eclipse IDE (یا به‌اختصار Eclipse) یک نرم‌افزار پرکاربرد است که ابزارهایی برای نوشتن، اجرا و دیباگ کد جاوا فراهم می‌کند.

آسان‌ترین راه نصب Eclipse، دانلود و اجرای نصب‌کننده Eclipse از [این سایت](https://www.eclipse.org/downloads/packages/installer) است. در اکثر موارد، `Eclipse IDE for Java Developers` گزینه خوبی برای توسعه جاوا است.

پس از نصب، یک Workspace انتخاب کنید — دایرکتوری که بیشتر پروژه‌ها در آن قرار دارند. صفحه Welcome با آموزش تعاملی نمایش داده می‌شود. آن را با کلیک روی `Hide` ببندید.

---

## ایجاد پروژه جاوا

از `File > New > Java Project` پروژه جدید بسازید. نامی کنار `Project name:` وارد کنید (مثلاً `HelloWorld`). در بخش `Module`، گزینه `Create module-info.java file` را غیرفعال کنید.

پوشه `src` حاوی کد شماست. کلاس‌ها با راست کلیک و `New > Class` ساخته می‌شوند. نام کلاس (مثلاً `HelloWorld`) و در صورت تمایل Package را وارد کنید.

---

## کمک محتوا (Content Assist)

با **Ctrl+Space** (یا **⌘+Space** در macOS) Eclipse به‌طور خودکار پیشنهادات تکمیل کد ارائه می‌دهد:

-   تایپ `main` و **Ctrl+Space** → پیشنهاد متد main
-   `sysout` و **Ctrl+Space** → `System.out.println();`
-   تکمیل نام کلاس‌ها و متدها

---

## اجرای برنامه

روی کلاس در Package Explorer یا در ویرایشگر راست کلیک و `Run as > Java application`. یا از دکمه Run در نوار ابزار استفاده کنید. خروجی در نمای `Console` نمایش داده می‌شود.

---

## مدیریت خطاهای کامپایل و هشدارها

خطای کامپایل با خط قرمز زیرخط می‌شود. با نگه داشتن ماوس، Eclipse اطلاعات خطا و پیشنهادات تعمیر سریع ارائه می‌دهد. لیست خطاها در نمای `Problems` (`Window > Show View > Problems`).

---

## دیباگ (Debugging)

روی ناحیه سمت چپ خط مورد نظر دوبار کلیک کنید تا **Breakpoint** تنظیم شود (نقطه آبی ظاهر می‌شود).

برنامه را در حالت debug اجرا کنید: دکمه سبز با آیکون باگ یا `Debug As > Java Application`. Eclipse از شما می‌خواهد به **Debug perspective** سوئیچ کنید.

خط سبز نشان‌دهنده خط بعدی اجراست. پنل `Variables` متغیرها و مقادیر فعلی را نمایش می‌دهد:

-   **Step Over** (`F6`) — اجرای یک خط
-   **Step Into** (`F5`) — ورود به متد
-   **Resume** (`F8`) — ادامه تا Breakpoint بعدی

---

## تولید کد (Generating Code)

راست کلیک در کلاس و `Source`:

-   `Generate Getters and Setters...` → ایجاد accessor methods
-   `Generate hashCode() and equals()...`
-   `Generate toString()...`

پس از انتخاب فیلدها و کلیک `Generate`، متدها خودکار اضافه می‌شوند.

---

## بازآفرینی (Refactoring)

روی نام کلاس، متد یا فیلد راست کلیک و `Refactor > Rename`. نام جدید را تایپ و Enter بزنید. تمام مراجع به‌روز می‌شوند.

---

## خلاصه

Eclipse IDE ابزارهای زیادی برای توسعه جاوا فراهم می‌کند. [راهنمای کاربر Java Development](https://help.eclipse.org/latest/index.jsp?nav=%2F1) را ببینید.
