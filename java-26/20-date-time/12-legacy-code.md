---
title: "کد قدیمی"
section: "تاریخ و زمان"
document: "Java"
order: 12
---

# کد قدیمی

پیش از انتشار Java SE 8، مکانیزم تاریخ و زمان جاوا توسط کلاس‌های [`java.util.Date`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Date.html)، [`java.util.Calendar`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Calendar.html) و [`java.util.TimeZone`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/TimeZone.html) و زیرکلاس‌هایشان مانند [`java.util.GregorianCalendar`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/GregorianCalendar.html) فراهم می‌شد. این کلاس‌ها چندین نقیصه داشتند، از جمله:

-   کلاس [`Calendar`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Calendar.html) Type-Safe نبود.
-   چون کلاس‌ها Mutable بودند، در برنامه‌های Multi-Threaded قابل استفاده نبودند.
-   باگ‌ها در کد برنامه به دلیل شماره‌گذاری غیرمعمول ماه‌ها و فقدان Type Safety رایج بودند.

## سازگاری با کد قدیمی

شاید کد قدیمی‌ای دارید که از کلاس‌های تاریخ و زمان [`java.util`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/package-summary.html) استفاده می‌کند و می‌خواهید با حداقل تغییرات از قابلیت‌های [`java.time`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/package-summary.html) بهره‌مند شوید.

در انتشار JDK 8 چندین متد برای تبدیل بین اشیاء [`java.util`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/package-summary.html) و [`java.time`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/package-summary.html) اضافه شد:

-   [`Calendar.toInstant()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Calendar.html#toInstant\(\)) شیء [`Calendar`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Calendar.html) را به [`Instant`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/Instant.html) تبدیل می‌کند.
-   [`GregorianCalendar.toZonedDateTime()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/GregorianCalendar.html#toZonedDateTime\(\)) نمونه‌ی [`GregorianCalendar`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/GregorianCalendar.html) را به [`ZonedDateTime`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/ZonedDateTime.html) تبدیل می‌کند.
-   [`GregorianCalendar.from(ZonedDateTime)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/GregorianCalendar.html#from\(java.time.ZonedDateTime\)) با استفاده از Locale پیش‌فرض از نمونه‌ی [`ZonedDateTime`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/ZonedDateTime.html) شیء [`GregorianCalendar`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/GregorianCalendar.html) می‌سازد.
-   [`Date.from(Instant)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Date.html#from\(java.time.Instant\)) شیء [`Date`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Date.html) را از یک [`Instant`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/Instant.html) می‌سازد.
-   [`Date.toInstant()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Date.html#toInstant\(\)) شیء [`Date`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Date.html) را به [`Instant`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/Instant.html) تبدیل می‌کند.
-   [`TimeZone.toZoneId()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/TimeZone.html#toZoneId\(\)) شیء [`TimeZone`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/TimeZone.html) را به [`ZoneId`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/ZoneId.html) تبدیل می‌کند.

مثال زیر نمونه‌ی [`Calendar`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Calendar.html) را به نمونه‌ی [`ZonedDateTime`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/ZonedDateTime.html) تبدیل می‌کند. توجه کنید برای تبدیل از [`Instant`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/Instant.html) به [`ZonedDateTime`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/ZonedDateTime.html) باید منطقه‌ی زمانی ارائه شود:

```java
Calendar now = Calendar.getInstance();
ZonedDateTime zdt = ZonedDateTime.ofInstant(now.toInstant(), ZoneId.systemDefault());
```

مثال زیر تبدیل بین Date و Instant را نشان می‌دهد:

```java
Instant inst = date.toInstant();

Date newDate = Date.from(inst);
```

مثال زیر از GregorianCalendar به ZonedDateTime و سپس از ZonedDateTime به GregorianCalendar تبدیل می‌کند. کلاس‌های مبتنی بر Temporal دیگر از نمونه‌ی ZonedDateTime ساخته می‌شوند:

```java
GregorianCalendar cal = ...;

TimeZone tz = cal.getTimeZone();
int tzoffset = cal.get(Calendar.ZONE_OFFSET);

ZonedDateTime zdt = cal.toZonedDateTime();

GregorianCalendar newCal = GregorianCalendar.from(zdt);

LocalDateTime ldt = zdt.toLocalDateTime();
LocalDate date = zdt.toLocalDate();
LocalTime time = zdt.toLocalTime();
```

## نگاشت قابلیت‌های قدیمی تاریخ و زمان به Date-Time API

چون پیاده‌سازی جاوا برای تاریخ و زمان در انتشار Java SE 8 کاملاً بازطراحی شده، نمی‌توانید یک مетод را با متد دیگر جابه‌جا کنید. اگر می‌خواهید از قابلیت‌های غنی پکیج [`java.time`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/package-summary.html) استفاده کنید، ساده‌ترین راه‌حل استفاده از متدهای `toInstant()` یا `toZonedDateTime()` ذکرشده در بخش قبلی است. اما اگر نمی‌خواهید از این رویکرد استفاده کنید یا برای نیازهای شما کافی نیست، باید کد تاریخ-زمان خود را بازنویسی کنید.

[جدول](../intro/index.html#methods) معرفی‌شده در صفحه‌ی [نمای کلی](../standard-calendar/index.html#intro) نقطه‌ی شروع خوبی برای ارزیابی کلاس‌های [`java.time`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/package-summary.html) متناسب با نیازهای شماست.

نگاشت یک‌به‌یک بین دو API وجود ندارد، اما جدول زیر دید کلی از نگاشت قابلیت‌های کلاس‌های تاریخ و زمان [`java.util`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/package-summary.html) به [`java.time`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/package-summary.html) ارائه می‌دهد.

### نگاشت Date قدیمی و Instant

کلاس‌های [`Instant`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/Instant.html) و [`Date`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Date.html) مشابه هم هستند. هر کدام:

-   نقطه‌ی لحظه‌ای زمان روی خط زمانی (UTC) را نمایش می‌دهند
-   زمانی مستقل از منطقه‌ی زمانی ذخیره می‌کنند
-   به صورت Epoch Seconds (از 1970-01-01T00:00:00Z) به اضافه‌ی نانوثانیه نمایش داده می‌شوند

متدهای [`Date.from(Instant)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Date.html#from\(java.time.Instant\)) و [`Date.toInstant()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Date.html#toInstant\(\)) امکان تبدیل بین این کلاس‌ها را فراهم می‌کنند.

### نگاشت GregorianCalendar و ZonedDateTime

کلاس [`ZonedDateTime`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/ZonedDateTime.html) جایگزین [`GregorianCalendar`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/GregorianCalendar.html) است. نمایش زمان انسانی به صورت زیر است:

-   [`LocalDate`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/LocalDate.html): سال، ماه، روز
-   [`LocalTime`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/LocalTime.html): ساعت، دقیقه، ثانیه، نانوثانیه
-   [`ZoneId`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/ZoneId.html): منطقه‌ی زمانی
-   [`ZoneOffset`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/ZoneOffset.html): Offset فعلی نسبت به GMT

متدهای [`GregorianCalendar.from(ZonedDateTime)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/GregorianCalendar.html#from\(java.time.ZonedDateTime\)) و [`GregorianCalendar.toZonedDateTime()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/GregorianCalendar.html#toZonedDateTime\(\)) تبدیل بین این کلاس‌ها را انجام می‌دهند.

### نگاشت TimeZone قدیمی و ZoneId یا ZoneOffset

کلاس [`ZoneId`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/ZoneId.html) شناسه‌ی منطقه‌ی زمانی را مشخص کرده و به قوانین هر منطقه‌ی زمانی دسترسی دارد. کلاس [`ZoneOffset`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/ZoneOffset.html) فقط Offset نسبت به گرینویچ/UTC را مشخص می‌کند. برای اطلاعات بیشتر [کلاس‌های منطقه‌ی زمانی و Offset](../zoneid-zone-offset/index.html) را ببینید.

### نگاشت GregorianCalendar با تاریخ ۱۹۷۰-۰۱-۰۱ و LocalTime

کدی که در نمونه‌ی [`GregorianCalendar`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/GregorianCalendar.html) تاریخ را روی ۱۹۷۰-۰۱-۰۱ تنظیم می‌کند تا از اجزای زمان استفاده شود، قابل جایگزینی با نمونه‌ی [`LocalTime`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/LocalTime.html) است.

### نگاشت GregorianCalendar با ساعت ۰۰:۰۰ و LocalDate

کدی که در نمونه‌ی [`GregorianCalendar`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/GregorianCalendar.html) ساعت را روی ۰۰:۰۰ تنظیم می‌کند تا از اجزای تاریخ استفاده شود، قابل جایگزینی با نمونه‌ی [`LocalDate`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/LocalDate.html) است. (این رویکرد GregorianCalendar ناقص بود، چون نیمه‌شب در برخی کشورها به دلیل انتقال به ساعت تابستانی یک‌بار در سال رخ نمی‌دهد.)

## فرمت‌بندی تاریخ و زمان

اگرچه [`java.time.format.DateTimeFormatter`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/format/DateTimeFormatter.html) مکانیزم قدرتمندی برای فرمت‌بندی مقادیر تاریخ و زمان ارائه می‌دهد، می‌توانید کلاس‌های مبتنی بر Temporal [`java.time`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/package-summary.html) را مستقیماً با [`java.util.Formatter`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Formatter.html) و [`String.format()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/String.html#format\(java.lang.String,java.lang.Object...\)) با استفاده از همان فرمت‌بندی الگویی که با کلاس‌های تاریخ و زمان [`java.util`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/package-summary.html) به کار می‌بردید، استفاده کنید.
