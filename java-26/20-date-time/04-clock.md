---
title: "Clock"
section: "تاریخ و زمان"
document: "Java"
order: 4
---

# Clock

بیشتر اشیاء مبتنی بر Temporal یک متد بدون پارامتر `now()` دارند که تاریخ و زمان فعلی را با استفاده از ساعت سیستم و منطقه‌ی زمانی پیش‌فرض برمی‌گرداند. این اشیاء همچنین متد `now(Clock)` با یک پارامتر دارند که امکان ارسال یک [`Clock`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/Clock.html) جایگزین را فراهم می‌کند.

تاریخ و زمان فعلی به منطقه‌ی زمانی بستگی دارد و برای برنامه‌های جهانی، وجود یک [`Clock`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/Clock.html) برای اطمینان از ایجاد تاریخ/زمان با منطقه‌ی زمانی صحیح ضروری است. بنابراین اگرچه استفاده از کلاس [`Clock`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/Clock.html) اختیاری است، این ویژگی به شما امکان تست کد با مناطق زمانی دیگر یا با استفاده از یک Clock ثابت (که زمان تغییر نمی‌کند) را می‌دهد.

کلاس [`Clock`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/Clock.html) انتزاعی (Abstract) است، بنابراین نمی‌توانید نمونه‌ای از آن بسازید. متدهای فابریکی زیر برای تست کاربرد دارند:

-   [`Clock.offset(Clock, Duration)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/Clock.html#offset\(java.time.Clock,java.time.Duration\)) ساعتی برمی‌گرداند که به اندازه‌ی [`Duration`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/Duration.html) مشخص‌شده جابه‌جا شده است.
-   [`Clock.systemUTC()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/Clock.html#systemUTC\(\)) ساعتی نماینده‌ی منطقه‌ی زمانی گرینویچ/UTC برمی‌گرداند.
-   [`Clock.fixed(Instant, ZoneId)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/Clock.html#fixed\(java.time.Instant,java.time.ZoneId\)) همیشه یک Instant ثابت برمی‌گرداند. در اینجا زمان متوقف است.
