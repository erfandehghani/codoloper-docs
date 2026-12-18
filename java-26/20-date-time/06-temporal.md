---
title: "Temporal و Adjuster"
section: "تاریخ و زمان"
document: "Java"
order: 6
---

# Temporal و Adjuster

پکیج [`java.time.temporal`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/temporal/package-summary.html) مجموعه‌ای از Interface ها، کلاس‌ها و Enum ها را ارائه می‌دهد که از کد تاریخ و زمان — و به‌ویژه محاسبات تاریخ و زمان — پشتیبانی می‌کنند.

این Interface ها برای استفاده در پایین‌ترین سطح طراحی شده‌اند. کد برنامه‌ی معمولی باید متغیرها و پارامترها را بر اساس نوع Concrete مانند [`LocalDate`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/LocalDate.html) یا [`ZonedDateTime`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/ZonedDateTime.html) تعریف کند، نه بر اساس Interface [`Temporal`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/temporal/Temporal.html). این دقیقاً مثل تعریف یک متغیر از نوع [`String`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/String.html) به جای [`CharSequence`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/CharSequence.html) است.

## Temporal و TemporalAccessor

Interface [`Temporal`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/temporal/Temporal.html) چارچوبی برای دسترسی به اشیاء مبتنی بر Temporal فراهم می‌کند و توسط کلاس‌های مبتنی بر Temporal مانند [`Instant`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/Instant.html)، [`LocalDateTime`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/LocalDateTime.html) و [`ZonedDateTime`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/ZonedDateTime.html) پیاده‌سازی می‌شود. این Interface متدهایی برای اضافه یا کم کردن واحدهای زمانی ارائه می‌دهد که حساب‌های مبتنی بر زمان را در کلاس‌های مختلف تاریخ و زمان آسان و یکپارچه می‌کند. Interface [`TemporalAccessor`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/temporal/TemporalAccessor.html) نسخه‌ی فقط-خواندنی Interface [`Temporal`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/temporal/Temporal.html) را ارائه می‌دهد.

اشیاء [`Temporal`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/temporal/Temporal.html) و [`TemporalAccessor`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/temporal/TemporalAccessor.html) هر دو بر اساس Field تعریف شده‌اند، همان‌طور که در Interface [`TemporalField`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/temporal/TemporalField.html) مشخص شده است. Enum [`ChronoField`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/temporal/ChronoField.html) پیاده‌سازی Concrete Interface [`TemporalField`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/temporal/TemporalField.html) است و مجموعه‌ی غنی‌ای از ثابت‌های تعریف‌شده مانند [`DAY_OF_WEEK`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/temporal/ChronoField.html#DAY_OF_WEEK)، [`MINUTE_OF_HOUR`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/temporal/ChronoField.html#MINUTE_OF_HOUR) و [`MONTH_OF_YEAR`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/temporal/ChronoField.html#MONTH_OF_YEAR) را ارائه می‌دهد.

واحدهای این Field ها توسط Interface [`TemporalUnit`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/temporal/TemporalUnit.html) مشخص می‌شوند. Enum [`ChronoUnit`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/temporal/ChronoUnit.html) Interface [`TemporalUnit`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/temporal/TemporalUnit.html) را پیاده‌سازی می‌کند. Field [`ChronoField.DAY_OF_WEEK`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/temporal/ChronoField.html#DAY_OF_WEEK) ترکیبی از [`ChronoUnit.DAYS`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/temporal/ChronoUnit.html#DAYS) و [`ChronoUnit.WEEKS`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/temporal/ChronoUnit.html#WEEKS) است. Enum های [`ChronoField`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/temporal/ChronoField.html) و [`ChronoUnit`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/temporal/ChronoUnit.html) در بخش‌های بعدی مورد بحث قرار می‌گیرند.

متدهای حسابی در Interface [`Temporal`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/temporal/Temporal.html) پارامترهایی بر اساس مقادیر [`TemporalAmount`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/temporal/TemporalAmount.html) نیاز دارند. کلاس‌های [`Period`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/Period.html) و [`Duration`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/Duration.html) (که در بخش [Period و Duration](../period-duration/index.html) مورد بحث قرار گرفته‌اند) Interface [`TemporalAmount`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/temporal/TemporalAmount.html) را پیاده‌سازی می‌کنند.

## ChronoField و IsoFields

Enum [`ChronoField`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/temporal/ChronoField.html) که Interface [`TemporalField`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/temporal/TemporalField.html) را پیاده‌سازی می‌کند، مجموعه‌ی غنی‌ای از ثابت‌ها برای دسترسی به مقادیر تاریخ و زمان ارائه می‌دهد. چند مثال: [`CLOCK_HOUR_OF_DAY`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/temporal/ChronoField.html#CLOCK_HOUR_OF_DAY)، [`NANO_OF_DAY`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/temporal/ChronoField.html#NANO_OF_DAY) و [`DAY_OF_YEAR`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/temporal/ChronoField.html#DAY_OF_YEAR). این Enum می‌تواند جنبه‌های مفهومی زمان مانند هفته‌ی سوم سال، ساعت یازدهم روز یا اولین دوشنبه‌ی ماه را بیان کند. وقتی با یک `Temporal` از نوع ناشناخته مواجه شدید، می‌توانید از متد [`TemporalAccessor.isSupported(TemporalField)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/temporal/TemporalAccessor.html#isSupported\(java.time.temporal.TemporalField\)) برای بررسی پشتیبانی یک Field خاص استفاده کنید. خط کد زیر false برمی‌گرداند که نشان می‌دهد [`LocalDate`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/LocalDate.html) از [`ChronoField.CLOCK_HOUR_OF_DAY`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/temporal/ChronoField.html#CLOCK_HOUR_OF_DAY) پشتیبانی نمی‌کند:

```java
boolean isSupported = LocalDate.now().isSupported(ChronoField.CLOCK_HOUR_OF_DAY);
```

فیلدهای اضافی مختص سیستم تقویم ISO-8601 در کلاس [`IsoFields`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/temporal/IsoFields.html) تعریف شده‌اند. مثال‌های زیر نحوه‌ی دریافت مقدار یک Field با استفاده از [`ChronoField`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/temporal/ChronoField.html) و [`IsoFields`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/temporal/IsoFields.html) را نشان می‌دهند:

```java
time.get(ChronoField.MILLI_OF_SECOND)
int qoy = date.get(IsoFields.QUARTER_OF_YEAR);
```

دو کلاس دیگر فیلدهای اضافی مفیدی تعریف می‌کنند: [`WeekFields`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/temporal/WeekFields.html) و [`JulianFields`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/temporal/JulianFields.html).

## ChronoUnit

Enum [`ChronoUnit`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/temporal/ChronoUnit.html) Interface [`TemporalUnit`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/temporal/TemporalUnit.html) را پیاده‌سازی می‌کند و مجموعه‌ای از واحدهای استاندارد بر اساس تاریخ و زمان، از میلی‌ثانیه تا هزاره، ارائه می‌دهد. توجه کنید که تمام [`ChronoUnit`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/temporal/ChronoUnit.html) ها توسط همه‌ی کلاس‌ها پشتیبانی نمی‌شوند. به‌عنوان مثال، کلاس [`Instant`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/Instant.html) از [`ChronoUnit.MONTHS`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/temporal/ChronoUnit.html#MONTHS) یا [`ChronoUnit.YEARS`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/temporal/ChronoUnit.html#YEARS) پشتیبانی نمی‌کند. کلاس‌های Date-Time API متد `isSupported(TemporalUnit)` دارند که برای بررسی پشتیبانی یک کلاس از واحد زمانی خاص مفید است. فراخوانی زیر `isSupported()` false برمی‌گرداند که تأیید می‌کند کلاس [`Instant`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/Instant.html) از [`ChronoUnit.DAYS`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/temporal/ChronoUnit.html#DAYS) پشتیبانی نمی‌کند:

```java
Instant instant = Instant.now();
boolean isSupported = instant.isSupported(ChronoUnit.DAYS);
```

## Temporal Adjuster

Interface [`TemporalAdjuster`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/temporal/TemporalAdjuster.html) در پکیج [`java.time.temporal`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/temporal/package-summary.html) متدهایی ارائه می‌دهد که مقداری از نوع [`Temporal`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/temporal/Temporal.html) می‌گیرند و مقدار تنظیم‌شده برمی‌گردانند. Adjuster ها با هر نوع مبتنی بر Temporal قابل استفاده هستند.

اگر یک Adjuster با [`ZonedDateTime`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/ZonedDateTime.html) استفاده شود، تاریخ جدیدی محاسبه می‌شود که مقادیر اصلی زمان و منطقه‌ی زمانی را حفظ می‌کند.

### Adjuster های ازپیش‌تعریف‌شده

کلاس [`TemporalAdjusters`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/temporal/TemporalAdjusters.html) (با s انتهایی) مجموعه‌ای از Adjuster های ازپیش‌تعریف‌شده برای پیدا کردن اولین یا آخرین روز ماه، اولین یا آخرین روز سال، آخرین چهارشنبه‌ی ماه یا اولین سه‌شنبه پس از یک تاریخ مشخص ارائه می‌دهد. این Adjuster ها به‌صورت متدهای Static تعریف شده‌اند و برای استفاده با دستور Static Import طراحی شده‌اند.

مثال زیر از چندین متد [`TemporalAdjusters`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/temporal/TemporalAdjusters.html) همراه با متد with تعریف‌شده در کلاس‌های مبتنی بر Temporal استفاده می‌کند تا تاریخ‌های جدیدی بر اساس تاریخ اصلی ۱۵ اکتبر ۲۰۰۰ محاسبه کند:

```java
LocalDate date = LocalDate.of(2000, Month.OCTOBER, 15);
DayOfWeek dotw = date.getDayOfWeek();
System.out.printf("%s is on a %s%n", date, dotw);

System.out.printf("first day of Month: %s%n",
                  date.with(TemporalAdjusters.firstDayOfMonth()));
System.out.printf("first Monday of Month: %s%n",
                  date.with(TemporalAdjusters.firstInMonth(DayOfWeek.MONDAY)));
System.out.printf("last day of Month: %s%n",
                  date.with(TemporalAdjusters.lastDayOfMonth()));
System.out.printf("first day of next Month: %s%n",
                  date.with(TemporalAdjusters.firstDayOfNextMonth()));
System.out.printf("first day of next Year: %s%n",
                  date.with(TemporalAdjusters.firstDayOfNextYear()));
System.out.printf("first day of Year: %s%n",
                  date.with(TemporalAdjusters.firstDayOfYear()));
```

خروجی:

```
2000-10-15 is on a SUNDAY
first day of Month: 2000-10-01
first Monday of Month: 2000-10-02
last day of Month: 2000-10-31
first day of next Month: 2000-11-01
first day of next Year: 2001-01-01
first day of Year: 2000-01-01
```

### Adjuster های سفارشی

می‌توانید Adjuster سفارشی خودتان را هم بسازید. برای این کار کلاسی می‌نویسید که Interface [`TemporalAdjuster`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/temporal/TemporalAdjuster.html) را با متد [`adjustInto(Temporal)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/temporal/TemporalAdjuster.html#adjustInto\(java.time.temporal.Temporal\)) پیاده‌سازی کند. مثال زیر Adjuster سفارشی `PaydayAdjuster` است. این Adjuster تاریخ دریافتی را ارزیابی کرده و روز حقوق بعدی را برمی‌گرداند، با فرض اینکه روز حقوق دو بار در ماه است: ۱۵ و آخر ماه. اگر تاریخ محاسبه‌شده در روز تعطیل باشد، جمعه‌ی قبل در نظر گرفته می‌شود. سال تقویمی فعلی فرض شده است.

```java
public class PaydayAdjuster implements TemporalAdjuster {
    /**
     * متد adjustInto یک نمونه‌ی Temporal می‌گیرد
     * و یک LocalDate تنظیم‌شده برمی‌گرداند.
     * اگر پارامتر ورودی LocalDate نباشد، DateTimeException پرتاب می‌شود.
     */
    public Temporal adjustInto(Temporal input) {
        LocalDate date = LocalDate.from(input);
        int day;
        if (date.getDayOfMonth() < 15) {
            day = 15;
        } else {
            day = date.with(TemporalAdjusters.lastDayOfMonth()).getDayOfMonth();
        }
        date = date.withDayOfMonth(day);
        if (date.getDayOfWeek() == DayOfWeek.SATURDAY ||
                date.getDayOfWeek() == DayOfWeek.SUNDAY) {
            date = date.with(TemporalAdjusters.previous(DayOfWeek.FRIDAY));
        }

        return input.with(date);
    }
}
```

این Adjuster دقیقاً مثل یک Adjuster ازپیش‌تعریف‌شده و با استفاده از متد `with()` فراخوانی می‌شود. مثال زیر را در نظر بگیرید:

```java
LocalDate nextPayday = date.with(new PaydayAdjuster());
```

در سال ۲۰۱۳ هر دو تاریخ ۱۵ ژوئن و ۳۰ ژوئن در روز تعطیل قرار دارند. اجرای مثال بالا با تاریخ‌های ۳ ژوئن و ۱۸ ژوئن (در سال ۲۰۱۳) نتایج زیر را تولید می‌کند:

```
Given the date:  2013 Jun 3
the next payday: 2013 Jun 14

Given the date:  2013 Jun 18
the next payday: 2013 Jun 28
```

## Temporal Query

[`TemporalQuery`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/temporal/TemporalQuery.html) می‌تواند برای بازیابی اطلاعات از یک شیء مبتنی بر Temporal استفاده شود.

### Query های ازپیش‌تعریف‌شده

کلاس [`TemporalQueries`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/temporal/TemporalQueries.html) (با s انتهایی) چندین Query ازپیش‌تعریف‌شده ارائه می‌دهد، از جمله متدهایی که وقتی برنامه نمی‌تواند نوع شیء مبتنی بر Temporal را شناسایی کند مفید هستند. مانند Adjuster ها، Query های ازپیش‌تعریف‌شده به‌صورت متدهای Static تعریف شده‌اند و برای استفاده با دستور Static Import طراحی شده‌اند.

Query مربوط به دقیق‌بودن (Precision)، به‌عنوان مثال، کوچک‌ترین [`ChronoUnit`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/temporal/ChronoUnit.html) را که یک شیء مبتنی بر Temporal خاص می‌تواند برگرداند، نشان می‌دهد. مثال زیر از Query Precision روی چند نوع شیء مبتنی بر Temporal استفاده می‌کند:

```java
TemporalQuery<TemporalUnit> query = TemporalQueries.precision();
System.out.printf("LocalDate precision is %s%n",
                  LocalDate.now().query(query));
System.out.printf("LocalDateTime precision is %s%n",
                  LocalDateTime.now().query(query));
System.out.printf("Year precision is %s%n",
                  Year.now().query(query));
System.out.printf("YearMonth precision is %s%n",
                  YearMonth.now().query(query));
System.out.printf("Instant precision is %s%n",
                  Instant.now().query(query));
```

خروجی:

```
LocalDate precision is Days
LocalDateTime precision is Nanos
Year precision is Years
YearMonth precision is Months
Instant precision is Nanos
```

### Query های سفارشی

می‌توانید Query سفارشی خودتان را هم بسازید. یک روش نوشتن کلاسی است که Interface [`TemporalQuery`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/temporal/TemporalQuery.html) را با متد [`queryFrom(TemporalAccessor)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/temporal/TemporalQuery.html#queryFrom\(java.time.temporal.TemporalAccessor\)) پیاده‌سازی کند. اولین Query سفارشی در کلاس `FamilyVacations` پیاده‌سازی شده که Interface [`TemporalQuery`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/temporal/TemporalQuery.html) را اعمال می‌کند. متد `queryFrom()` تاریخ دریافتی را با تاریخ‌های تعطیلات برنامه‌ریزی‌شده مقایسه کرده و اگر تاریخ در آن بازه‌ها قرار داشته باشد `true` برمی‌گرداند.

```java
public class FamilyVacations implements TemporalQuery<Boolean> {
    // اگر تاریخ دریافتی در یکی از تعطیلات خانوادگی باشد، true برمی‌گرداند.
    // چون Query فقط ماه و روز را مقایسه می‌کند، حتی اگر نوع Temporal
    // متفاوت باشد هم بررسی با موفقیت انجام می‌شود.
    public Boolean queryFrom(TemporalAccessor date) {
        int month = date.get(ChronoField.MONTH_OF_YEAR);
        int day = date.get(ChronoField.DAY_OF_MONTH);

        // دیزنی‌لند در تعطیلات بهاری
        if ((month == Month.APRIL.getValue()) && ((day >= 3) && (day <= 8)))
            return Boolean.TRUE;

        // دور هم جمعی خانواده اسمیت در دریاچه ساگاتاک
        if ((month == Month.AUGUST.getValue()) && ((day >= 8) && (day <= 14)))
            return Boolean.TRUE;

        return Boolean.FALSE;
    }
}
```

می‌توانید از این [`TemporalQuery`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/temporal/TemporalQuery.html) با الگوی زیر استفاده کنید:

```java
// تعریف یک سال، یک ماه و یک روز
LocalDate = date = LocalDate.of(year, month, day);
boolean isFamilyVacation = date.query(new FamilyVacations());
```

Query سفارشی دوم در کلاس `FamilyBirthdays` پیاده‌سازی شده. این کلاس متد `isFamilyBirthday()` دارد که تاریخ دریافتی را با چندین تاریخ تولد مقایسه کرده و اگر مطابقت داشته باشد TRUE برمی‌گرداند.

```java
public class FamilyBirthdays {
    // اگر تاریخ دریافتی با یکی از تولدهای خانوادگی یکسان باشد، true برمی‌گرداند.
    // چون Query فقط ماه و روز را مقایسه می‌کند، حتی اگر نوع Temporal
    // متفاوت باشد هم بررسی با موفقیت انجام می‌شود.
    public static Boolean isFamilyBirthday(TemporalAccessor date) {
        int month = date.get(ChronoField.MONTH_OF_YEAR);
        int day = date.get(ChronoField.DAY_OF_MONTH);

        // تولد آنژی در ۳ آوریل است
        if ((month == Month.APRIL.getValue()) && (day == 3))
            return Boolean.TRUE;

        // تولد سو در ۱۸ ژوئن است
        if ((month == Month.JUNE.getValue()) && (day == 18))
            return Boolean.TRUE;

        // تولد جو در ۲۹ مه است
        if ((month == Month.MAY.getValue()) && (day == 29))
            return Boolean.TRUE;

        return Boolean.FALSE;
    }
}
```

کلاس `FamilyBirthdays` Interface [`TemporalQuery`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/temporal/TemporalQuery.html) را پیاده‌سازی نمی‌کند و می‌تواند به‌عنوان بخشی از یک Lambda Expression استفاده شود. کد زیر نحوه‌ی فراخوانی هر دو Query سفارشی را نشان می‌دهد.

```java
// فراخوانی Query بدون استفاده از Lambda Expression
Boolean isFamilyVacation = date.query(new FamilyVacations());

// فراخوانی Query با استفاده از Lambda Expression
Boolean isFamilyBirthday = date.query(FamilyBirthdays::isFamilyBirthday);

if (isFamilyVacation.booleanValue() || isFamilyBirthday.booleanValue())
    System.out.printf("%s is an important date!%n", date);
else
    System.out.printf("%s is not an important date.%n", date);
```
