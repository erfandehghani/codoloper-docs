---
title: "Instant"
section: "تاریخ و زمان"
document: "Java"
order: 5
---

# Instant

## کلاس Instant

یکی از کلاس‌های اصلی Date-Time API، کلاس [`Instant`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/Instant.html) است که شروع یک نانوثانیه روی خط زمانی (Timeline) را نمایش می‌دهد. این کلاس برای تولید Time Stamp جهت نمایش زمان ماشین (Machine Time) مفید است.

```java
Instant timestamp = Instant.now();
```

مقدار برگردانده توسط کلاس [`Instant`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/Instant.html) شمارش زمان را از اولین ثانیه‌ی ۱ ژانویه ۱۹۷۰ (1970-01-01T00:00:00Z) آغاز می‌کند که [`EPOCH`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/Instant.html#EPOCH) نیز نامیده می‌شود. لحظه‌ای که قبل از Epoch رخ دهد مقدار منفی دارد و لحظه‌ای که بعد از Epoch رخ دهد مقدار مثبت.

ثابت‌های دیگر ارائه‌شده توسط کلاس Instant شامل [`MIN`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/Instant.html#MIN) (کوچک‌ترین لحظه‌ی ممکن — دوران بسیار گذشته) و [`MAX`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/Instant.html#MAX) (بزرگ‌ترین لحظه — دوران بسیار آینده) است.

فراخوانی `toString()` روی یک [`Instant`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/Instant.html) خروجی به شکل زیر تولید می‌کند:

```
2013-05-30T23:38:23.085Z
```

این قالب از استاندارد ISO-8601 برای نمایش تاریخ و زمان پیروی می‌کند.

کلاس [`Instant`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/Instant.html) متدهای مختلفی برای کار با یک [`Instant`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/Instant.html) دارد. متدهای [`plus()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/Instant.html#plus\(java.time.temporal.TemporalAmount\)) و [`minus()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/Instant.html#minus\(java.time.temporal.TemporalAmount\)) برای اضافه یا کم کردن زمان استفاده می‌شوند. کد زیر ۱ ساعت به زمان فعلی اضافه می‌کند:

```java
Instant oneHourLater = Instant.now().plus(1, ChronoUnit.HOURS);
```

متدهایی برای مقایسه‌ی لحظات وجود دارد، مانند [`isAfter()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/Instant.html#isAfter\(java.time.Instant\)) و [`isBefore()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/Instant.html#isBefore\(java.time.Instant\)). متد [`until()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/Instant.html#until\(java.time.temporal.Temporal,java.time.temporal.TemporalUnit\)) مدت زمان بین دو شیء [`Instant`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/Instant.html) را برمی‌گرداند. خط کد زیر تعداد ثانیه‌های سپری‌شده از ابتدای Epoch را گزارش می‌دهد:

```java
long secondsFromEpoch = Instant.ofEpochSecond(0L).until(Instant.now(),
                        ChronoUnit.SECONDS);
```

کلاس [`Instant`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/Instant.html) با واحدهای زمانی مبتنی بر انسان مانند سال، ماه یا روز کار نمی‌کند. اگر بخواهید محاسباتی با این واحدها انجام دهید، می‌توانید یک [`Instant`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/Instant.html) را با یک منطقه‌ی زمانی به کلاس دیگری مانند [`LocalDateTime`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/LocalDateTime.html) یا [`ZonedDateTime`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/ZonedDateTime.html) تبدیل کنید. سپس می‌توانید به مقدار مورد نظر با واحد دلخواه دسترسی پیدا کنید. کد زیر یک [`Instant`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/Instant.html) را با استفاده از متد [`ofInstant()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/LocalDateTime.html#ofInstant\(java.time.Instant,java.time.ZoneId\)) و منطقه‌ی زمانی پیش‌فرض به شیء [`LocalDateTime`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/LocalDateTime.html) تبدیل کرده و سپس تاریخ و زمان را به شکل خواناتری چاپ می‌کند:

```java
Instant timestamp;

LocalDateTime ldt = LocalDateTime.ofInstant(timestamp, ZoneId.systemDefault());
System.out.printf("%s %d %d at %d:%d%n", ldt.getMonth(), ldt.getDayOfMonth(),
                  ldt.getYear(), ldt.getHour(), ldt.getMinute());
```

خروجی به صورت زیر خواهد بود:

```
MAY 30 2021 at 18:21
```

هر یک از شیءهای [`ZonedDateTime`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/ZonedDateTime.html) یا [`OffsetDateTime`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/OffsetDateTime.html) قابل تبدیل به شیء [`Instant`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/Instant.html) هستند، چون هر کدام یک لحظه‌ی دقیق روی خط زمانی را نمایش می‌دهند. اما عکس آن صادق نیست. تبدیل شیء [`Instant`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/Instant.html) به [`ZonedDateTime`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/ZonedDateTime.html) یا [`OffsetDateTime`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/OffsetDateTime.html) نیاز به ارائه‌ی اطلاعات منطقه‌ی زمانی یا Offset دارد.
