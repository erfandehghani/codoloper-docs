---
title: "تقویم استاندارد"
section: "تاریخ و زمان"
document: "Java"
order: 13
---

# تقویم استاندارد

دو روش اصلی برای نمایش زمان وجود دارد. یک روش زمان را به شکل انسانی نمایش می‌دهد که به آن *زمان انسانی* (Human Time) گفته می‌شود، مانند سال، ماه، روز، ساعت، دقیقه و ثانیه. روش دیگر *زمان ماشینی* (Machine Time) است که زمان را به‌طور پیوسته از یک نقطه‌ی شروع به نام *Epoch* با دقت نانوثانیه اندازه‌گیری می‌کند. پکیج Date-Time مجموعه‌ی غنی‌ای از کلاس‌ها برای نمایش تاریخ و زمان ارائه می‌دهد. برخی کلاس‌های Date-Time API برای نمایش زمان ماشینی و برخی دیگر برای نمایش زمان انسانی مناسب‌تر هستند.

ابتدا مشخص کنید چه جنبه‌هایی از تاریخ و زمان نیاز دارید، سپس کلاس یا کلاس‌هایی را انتخاب کنید که آن نیازها را برآورده می‌کنند. هنگام انتخاب یک کلاس مبتنی بر Temporal، ابتدا تصمیم بگیرید زمان انسانی یا ماشینی می‌خواهید نمایش دهید. سپس مشخص کنید چه جنبه‌هایی از زمان را نیاز دارید. آیا منطقه‌ی زمانی می‌خواهید؟ تاریخ و زمان؟ فقط تاریخ؟ اگر تاریخ نیاز دارید، ماه و روز و سال می‌خواهید یا زیرمجموعه‌ای از آن‌ها؟

> **اصطلاح‌شناسی:** کلاس‌های Date-Time API که مقادیر تاریخ یا زمان را ذخیره و پردازش می‌کنند، مانند [`Instant`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/Instant.html)، [`LocalDateTime`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/LocalDateTime.html) و [`ZonedDateTime`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/ZonedDateTime.html)، در این بخش *مبتنی بر Temporal* (Temporal-Based) نامیده می‌شوند. انواع پشتیبان مانند Interface [`TemporalAdjuster`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/temporal/TemporalAdjuster.html) یا Enum [`DayOfWeek`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/DayOfWeek.html) شامل این تعریف نمی‌شوند.

به‌عنوان مثال ممکن است از شیء [`LocalDate`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/LocalDate.html) برای نمایش تاریخ تولد استفاده کنید، چون بیشتر افراد تولدشان را در همان روز صرف‌نظر از شهر محل تولد یا نقطه‌ی دیگر جهان جشن می‌گیرند. اگر زمان نجومی ردیابی می‌کنید، ممکن است بخواهید از شیء `LocalDateTime` برای نمایش تاریخ و ساعت تولد استفاده کنید، یا از [`ZonedDateTime`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/ZonedDateTime.html) که منطقه‌ی زمانی را نیز شامل می‌شود. اگر Time Stamp می‌سازید، احتمالاً می‌خواهید از [`Instant`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/Instant.html) استفاده کنید که امکان مقایسه‌ی دو نقطه‌ی لحظه‌ای روی خط زمانی را فراهم می‌کند.

جدول زیر کلاس‌های مبتنی بر Temporal در پکیج [`java.time`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/package-summary.html) را خلاصه می‌کند که اطلاعات تاریخ و/یا زمان ذخیره می‌کنند یا برای اندازه‌گیری مقدار زمانی قابل استفاده هستند. تیک در یک ستون نشان‌دهنده‌ی استفاده‌ی کلاس از آن نوع داده‌ی خاص و ستون `toString()` Output خروجی یک نمونه چاپ‌شده با متد `toString()` را نشان می‌دهد. ستون Where Discussed لینکی به صفحه‌ی مرتبط در آموزش است.

| کلاس یا Enum | محتوا | خروجی toString() | کجا مورد بحث قرار گرفت |
| --- | --- | --- | --- |
| [`Instant`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/Instant.html) | ثانیه (۱) | `2013-08-20T15:16:26.355Z` | [کلاس Instant](../instant/index.html) |
| [`LocalDate`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/LocalDate.html) | سال، ماه، روز | `2013-08-20` | [کلاس‌های Date](../date/index.html) |
| [`LocalDateTime`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/LocalDateTime.html) | سال، ماه، روز، ساعت، دقیقه، ثانیه | `2013-08-20T08:16:26.937` | [کلاس‌های Date و Time](../local-time/index.html) |
| [`ZonedDateTime`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/ZonedDateTime.html) | سال، ماه، روز، ساعت، دقیقه، ثانیه، Offset منطقه‌ای، شناسه‌ی منطقه | `2013-08-21T00:16:26.941+09:00[Asia/Tokyo]` | [کلاس‌های منطقه‌ی زمانی و Offset](../zoneid-zone-offset/index.html) |
| [`LocalTime`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/LocalTime.html) | ساعت، دقیقه، ثانیه | `08:16:26.943` | [کلاس‌های Date و Time](../local-time/index.html) |
| [`MonthDay`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/MonthDay.html) | ماه، روز | `--08-20` | [کلاس‌های Date](../date/index.html) |
| [`Year`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/Year.html) | سال | `2013` | [کلاس‌های Date](../date/index.html) |
| [`YearMonth`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/YearMonth.html) | سال، ماه | `2013-08` | [کلاس‌های Date](../date/index.html) |
| [`Month`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/Month.html) | ماه | `AUGUST` | [Enum های DayOfWeek و Month](../dayofweek-month/index.html) |
| [`OffsetDateTime`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/OffsetDateTime.html) | سال، ماه، روز، ساعت، دقیقه، ثانیه، Offset منطقه‌ای | `2013-08-20T08:16:26.954-07:00` | [کلاس‌های منطقه‌ی زمانی و Offset](../zoneid-zone-offset/index.html) |
| [`OffsetTime`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/OffsetTime.html) | ساعت، دقیقه، ثانیه، Offset منطقه‌ای | `08:16:26.957-07:00` | [کلاس‌های منطقه‌ی زمانی و Offset](../zoneid-zone-offset/index.html) |
| [`Duration`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/Duration.html) | روز (۲)، ساعت (۲)، دقیقه (۲)، ثانیه | `PT20H` (۲۰ ساعت) | [Period و Duration](../period-duration/index.html) |
| [`Period`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/Period.html) | سال، ماه، روز (۳) | `P10D` (۱۰ روز) | [Period و Duration](../period-duration/index.html) |

یادداشت‌ها:

(۱): ثانیه‌ها با دقت نانوثانیه ذخیره می‌شوند.

(۲): این کلاس این اطلاعات را ذخیره نمی‌کند، اما متدهایی برای ارائه‌ی زمان در این واحدها دارد.

(۳): وقتی یک Period به [`ZonedDateTime`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/ZonedDateTime.html) اضافه می‌شود، ساعت تابستانی یا سایر تفاوت‌های زمان محلی رعایت می‌شوند.
