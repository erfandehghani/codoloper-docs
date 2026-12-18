---
title: "DayOfWeek و Month"
section: "تاریخ و زمان"
document: "Java"
order: 7
---

# DayOfWeek و Month

رابط Date-Time Enum هایی برای مشخص کردن روزهای هفته و ماه‌های سال ارائه می‌دهد.

## DayOfWeek

Enum [`DayOfWeek`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/DayOfWeek.html) از هفت ثابت تشکیل شده که روزهای هفته را توصیف می‌کنند: `MONDAY` تا `SUNDAY`. مقادیر عددی ثابت‌های [`DayOfWeek`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/DayOfWeek.html) از ۱ (دوشنبه) تا ۷ (یکشنبه) است. استفاده از ثابت‌های تعریف‌شده (مانند `DayOfWeek.FRIDAY`) کد شما را خواناتر می‌کند.

این Enum همچنین متدهایی مشابه متدهای ارائه‌شده توسط کلاس‌های مبتنی بر Temporal دارد. به‌عنوان مثال کد زیر ۳ روز به `Monday` اضافه کرده و نتیجه را چاپ می‌کند. خروجی `THURSDAY` است:

```java
System.out.printf("%s%n", DayOfWeek.MONDAY.plus(3));
```

با استفاده از متد [`getDisplayName(TextStyle, Locale)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/DayOfWeek.html#getDisplayName\(java.time.format.TextStyle,java.util.Locale\)) می‌توانید رشته‌ای برای شناسایی روز هفته به Locale کاربر دریافت کنید. Enum [`TextStyle`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/format/TextStyle.html) امکان انتخاب نوع رشته‌ی نمایشی را فراهم می‌کند: `FULL`، `NARROW` (معمولاً یک حرف) یا `SHORT` (مخفف). ثابت‌های `STANDALONE` [`TextStyle`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/format/TextStyle.html) در برخی زبان‌ها استفاده می‌شوند که خروجی هنگام استفاده در ترکیب با تاریخ با استفاده‌ی مستقل متفاوت است. مثال زیر سه فرم اصلی [`TextStyle`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/format/TextStyle.html) برای `Monday` را چاپ می‌کند:

```java
DayOfWeek dow = DayOfWeek.MONDAY;
Locale locale = Locale.getDefault();
IO.println(dow.getDisplayName(TextStyle.FULL, locale));
IO.println(dow.getDisplayName(TextStyle.NARROW, locale));
IO.println(dow.getDisplayName(TextStyle.SHORT, locale));
```

خروجی این کد برای Locale `en` به صورت زیر است:

```
Monday
M
Mon
```

## Month

Enum [`Month`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/Month.html) شامل ثابت‌هایی برای دوازده ماه، از `JANUARY` تا `DECEMBER` است. مانند Enum [`DayOfWeek`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/DayOfWeek.html)، Enum [`Month`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/Month.html) Strongly Typed است و مقدار عددی هر ثابت با بازه‌ی ISO از ۱ (ژانویه) تا ۱۲ (دسامبر) مطابقت دارد. استفاده از ثابت‌های تعریف‌شده (مانند `Month.SEPTEMBER`) کد شما را خواناتر می‌کند.

Enum [`Month`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/Month.html) همچنین متدهای متعددی دارد. خط کد زیر از متد [`maxLength()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/Month.html#maxLength\(\)) برای چاپ حداکثر تعداد روزهای ممکن در ماه فوریه استفاده می‌کند. خروجی «29» است:

```java
System.out.printf("%d%n", Month.FEBRUARY.maxLength());
```

Enum [`Month`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/Month.html) همچنین متد [`getDisplayName(TextStyle, Locale)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/Month.html#getDisplayName\(java.time.format.TextStyle,java.util.Locale\)) را پیاده‌سازی می‌کند تا رشته‌ای برای شناسایی ماه در Locale کاربر با [`TextStyle`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/format/TextStyle.html) مشخص‌شده برگرداند. اگر [`TextStyle`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/format/TextStyle.html) خاصی تعریف نشده باشد، رشته‌ای نمایانگر مقدار عددی ثابت برمی‌گردد. کد زیر ماه آگوست را با سه TextStyle اصلی چاپ می‌کند:

```java
Month month = Month.AUGUST;
Locale locale = Locale.getDefault();
IO.println(month.getDisplayName(TextStyle.FULL, locale));
IO.println(month.getDisplayName(TextStyle.NARROW, locale));
IO.println(month.getDisplayName(TextStyle.SHORT, locale));
```

خروجی این کد برای Locale `en` به صورت زیر است:

```
August
A
Aug
```
