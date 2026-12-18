---
title: "Period و Duration"
section: "تاریخ و زمان"
document: "Java"
order: 8
---

# Period و Duration

هنگام نوشتن کد برای مشخص کردن یک مقدار زمانی، از کلاس یا متدی استفاده کنید که بهترین نیاز شما را برآورده می‌کند: کلاس [`Duration`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/Duration.html)، کلاس [`Period`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/Period.html) یا متد [`ChronoUnit.between()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/temporal/ChronoUnit.html#between\(java.time.temporal.Temporal,java.time.temporal.Temporal\)). [`Duration`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/Duration.html) مقدار زمانی را با مقادیر مبتنی بر زمان (ثانیه، نانوثانیه) اندازه‌گیری می‌کند. [`Period`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/Period.html) از مقادیر مبتنی بر تاریخ (سال، ماه، روز) استفاده می‌کند.

> **نکته:** یک [`Duration`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/Duration.html) به مدت یک روز دقیقاً ۲۴ ساعت است. اما یک [`Period`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/Period.html) به مدت یک روز هنگام اضافه شدن به یک [`ZonedDateTime`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/ZonedDateTime.html) ممکن است بسته به منطقه‌ی زمانی متفاوت باشد، مثلاً اگر در اولین یا آخرین روز ساعت تابستانی رخ دهد.

## Duration

[`Duration`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/Duration.html) مناسب‌ترین گزینه برای شرایطی است که زمان مبتنی بر ماشین را اندازه‌گیری می‌کند، مانند کدی که از شیء [`Instant`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/Instant.html) استفاده می‌کند. شیء [`Duration`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/Duration.html) بر حسب ثانیه یا نانوثانیه اندازه‌گیری می‌شود و از ساختارهای مبتنی بر تاریخ مانند سال، ماه و روز استفاده نمی‌کند، اگرچه این کلاس متدهایی برای تبدیل به روز، ساعت و دقیقه دارد. [`Duration`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/Duration.html) می‌تواند مقدار منفی داشته باشد، مثلاً اگر نقطه‌ی پایان قبل از نقطه‌ی شروع ایجاد شده باشد.

کد زیر مدت زمان بین دو لحظه را بر حسب نانوثانیه محاسبه می‌کند:

```java
Instant t1 = ...;
Instant t2 = ...;

long ns = Duration.between(t1, t2).toNanos();
```

کد زیر ۱۰ ثانیه به یک [`Instant`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/Instant.html) اضافه می‌کند:

```java
Instant start= ...;

Duration gap = Duration.ofSeconds(10);
Instant later = start.plus(gap);
```

[`Duration`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/Duration.html) به خط زمانی متصل نیست و مناطق زمانی یا ساعت تابستانی را ردیابی نمی‌کند. اضافه کردن [`Duration`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/Duration.html) معادل یک روز به یک [`ZonedDateTime`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/ZonedDateTime.html) دقیقاً ۲۴ ساعت اضافه می‌کند، صرف‌نظر از ساعت تابستانی یا سایر تفاوت‌های زمانی.

## ChronoUnit

Enum [`ChronoUnit`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/temporal/ChronoUnit.html) که در پکیج [`Temporal`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/temporal/Temporal.html) مورد بحث قرار گرفت، واحدهای مورد استفاده برای اندازه‌گیری زمان را تعریف می‌کند. متد [`ChronoUnit.between()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/temporal/ChronoUnit.html#between\(java.time.temporal.Temporal,java.time.temporal.Temporal\)) وقتی مفید است که بخواهید مقدار زمانی را فقط در یک واحد زمانی واحد مانند روز یا ثانیه اندازه‌گیری کنید. متد [`between()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/temporal/ChronoUnit.html#between\(java.time.temporal.Temporal,java.time.temporal.Temporal\)) با تمام اشیاء مبتنی بر Temporal کار می‌کند اما مقدار را فقط در یک واحد برمی‌گرداند. کد زیر فاصله‌ی زمانی بین دو Time Stamp را بر حسب میلی‌ثانیه محاسبه می‌کند:

```java
Instant previous = ...;
Instant current = ...;

long gap = 0L;

current = Instant.now();
if (previous != null) {
    gap = ChronoUnit.MILLIS.between(previous,current);
}
```

## Period

برای تعریف یک مقدار زمانی با مقادیر مبتنی بر تاریخ (سال، ماه، روز)، از کلاس [`Period`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/Period.html) استفاده کنید. کلاس [`Period`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/Period.html) متدهای Get متعددی مانند [`getMonths()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/Period.html#getMonths\(\))، [`getDays()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/Period.html#getDays\(\)) و [`getYears()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/Period.html#getYears\(\)) دارد تا بتوانید مقدار زمانی را از Period استخراج کنید.

کل بازه‌ی زمانی توسط هر سه واحد با هم نمایش داده می‌شود: ماه، روز و سال. برای نمایش مقدار زمانی در یک واحد واحد مانند روز، می‌توانید از متد [`ChronoUnit.between()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/temporal/ChronoUnit.html#between\(java.time.temporal.Temporal,java.time.temporal.Temporal\)) استفاده کنید.

کد زیر سن شما را با فرض تولد در ۱ ژانویه ۱۹۶۰ گزارش می‌دهد. کلاس [`Period`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/Period.html) برای تعیین زمان به سال، ماه و روز استفاده شده. همان بازه بر حسب کل روزها با استفاده از متد [`ChronoUnit.between()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/temporal/ChronoUnit.html#between\(java.time.temporal.Temporal,java.time.temporal.Temporal\)) محاسبه و در پرانتز نمایش داده شده است:

```java
LocalDate today = LocalDate.now();
LocalDate birthday = LocalDate.of(1960, Month.JANUARY, 1);

Period p = Period.between(birthday, today);
long p2 = ChronoUnit.DAYS.between(birthday, today);
IO.println("You are " + p.getYears() + " years, " + p.getMonths() +
                   " months, and " + p.getDays() +
                   " days old. (" + p2 + " days total)");
```

خروجی کد به صورت زیر است:

```
You are 53 years, 4 months, and 29 days old. (19508 days total)
```

برای محاسبه‌ی مدت زمان باقی‌مانده تا تولد بعدی، می‌توانید از کد زیر استفاده کنید. کلاس [`Period`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/Period.html) برای تعیین مقدار به ماه و روز استفاده شده. متد [`ChronoUnit.between()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/temporal/ChronoUnit.html#between\(java.time.temporal.Temporal,java.time.temporal.Temporal\)) مقدار را بر حسب کل روزها برمی‌گرداند و در پرانتز نمایش داده شده است.

```java
LocalDate birthday = LocalDate.of(1960, Month.JANUARY, 1);

LocalDate nextBDay = birthday.withYear(today.getYear());

// اگر تولد امسال قبلاً گذشته باشد، ۱ به سال اضافه کنید
if (nextBDay.isBefore(today) || nextBDay.isEqual(today)) {
    nextBDay = nextBDay.plusYears(1);
}

Period p = Period.between(today, nextBDay);
long p2 = ChronoUnit.DAYS.between(today, nextBDay);
IO.println("There are " + p.getMonths() + " months, and " +
                   p.getDays() + " days until your next birthday. (" +
                   p2 + " total)");
```

خروجی کد به صورت زیر است:

```java
There are 7 months, and 2 days until your next birthday. (216 total)
```

این محاسبات تفاوت‌های منطقه‌ی زمانی را در نظر نمی‌گیرند. به‌عنوان مثال اگر در استرالیا متولد شده‌اید اما الان در بنگلور زندگی می‌کنید، این موضوع محاسبه‌ی دقیق سن شما را کمی تحت تأثیر قرار می‌دهد. در این شرایط، از [`Period`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/Period.html) همراه با کلاس [`ZonedDateTime`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/ZonedDateTime.html) استفاده کنید. وقتی [`Period`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/Period.html) را به یک [`ZonedDateTime`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/ZonedDateTime.html) اضافه می‌کنید، تفاوت‌های زمانی رعایت می‌شوند.
