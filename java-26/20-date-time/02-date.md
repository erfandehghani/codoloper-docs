---
title: "LocalDate"
section: "تاریخ و زمان"
document: "Java"
order: 2
---

# LocalDate

رابط Date-Time چهار کلاس دارد که به‌طور اختصاصی با اطلاعات تاریخ سروکار دارند و به زمان یا منطقه‌ی زمانی توجهی ندارند. نام این کلاس‌ها نشان‌دهنده‌ی کاربردشان است: [`LocalDate`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/LocalDate.html)، [`YearMonth`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/YearMonth.html)، [`MonthDay`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/MonthDay.html) و [`Year`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/Year.html).

## کلاس LocalDate

[`LocalDate`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/LocalDate.html) یک تاریخ سال-ماه-روز در تقویم ISO را نمایش می‌دهد و برای نمایش تاریخ بدون زمان مفید است. مثلاً می‌توانید از [`LocalDate`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/LocalDate.html) برای ثبت یک رویداد مهم مانند تاریخ تولد یا ازدواج استفاده کنید. مثال‌های زیر از متدهای of و with برای ایجاد نمونه‌های [`LocalDate`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/LocalDate.html) استفاده می‌کنند:

```java
LocalDate date = LocalDate.of(2000, Month.NOVEMBER, 20);
LocalDate nextWed = date.with(TemporalAdjusters.next(DayOfWeek.WEDNESDAY));
```

برای اطلاعات بیشتر درباره‌ی رابط [`TemporalAdjuster`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/temporal/TemporalAdjuster.html)، بخش [Temporal Adjuster](../temporal/index.html#temporal-adjusters) را ببینید.

علاوه بر متدهای معمول، کلاس [`LocalDate`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/LocalDate.html) متدهای Getter برای دریافت اطلاعات درباره‌ی یک تاریخ مشخص دارد. متد [`getDayOfWeek()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/LocalDate.html#getDayOfWeek\(\)) روز هفته‌ی یک تاریخ خاص را برمی‌گرداند. مثال زیر مقدار «MONDAY» را برمی‌گرداند:

```java
DayOfWeek dotw = LocalDate.of(2012, Month.JULY, 9).getDayOfWeek();
```

مثال زیر از یک [`TemporalAdjuster`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/temporal/TemporalAdjuster.html) برای بازیابی اولین چهارشنبه پس از یک تاریخ مشخص استفاده می‌کند:

```java
LocalDate date = LocalDate.of(2000, Month.NOVEMBER, 20);
TemporalAdjuster adj = TemporalAdjusters.next(DayOfWeek.WEDNESDAY);
LocalDate nextWed = date.with(adj);
System.out.printf("For the date of %s, the next Wednesday is %s.%n",
                  date, nextWed);
```

خروجی کد فوق به صورت زیر است:

```
For the date of 2000-11-20, the next Wednesday is 2000-11-22.
```

بخش [Period و Duration](../period-duration/index.html) نیز شامل مثال‌هایی با کلاس [`LocalDate`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/LocalDate.html) است.

## کلاس YearMonth

کلاس [`YearMonth`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/YearMonth.html) ماه یک سال مشخص را نمایش می‌دهد. مثال زیر از متد [`lengthOfMonth()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/YearMonth.html#lengthOfMonth\(\)) برای تعیین تعداد روزهای چند ترکیب سال و ماه استفاده می‌کند:

```java
YearMonth date = YearMonth.now();
System.out.printf("%s: %d%n", date, date.lengthOfMonth());

YearMonth date2 = YearMonth.of(2010, Month.FEBRUARY);
System.out.printf("%s: %d%n", date2, date2.lengthOfMonth());

YearMonth date3 = YearMonth.of(2012, Month.FEBRUARY);
System.out.printf("%s: %d%n", date3, date3.lengthOfMonth());
```

خروجی کد فوق به صورت زیر است:

```
2013-06: 30
2010-02: 28
2012-02: 29
```

## کلاس MonthDay

کلاس [`MonthDay`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/MonthDay.html) روز یک ماه مشخص را نمایش می‌دهد، مانند روز اول ژانویه به‌عنوان روز سال نو.

مثال زیر از متد [`isValidYear()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/MonthDay.html#isValidYear\(int\)) برای تعیین اعتبار ۲۹ فوریه در سال ۲۰۱۰ استفاده می‌کند. متد false برمی‌گرداند که تأیید می‌کند ۲۰۱۰ سال کبیسه نیست.

```java
MonthDay date = MonthDay.of(Month.FEBRUARY, 29);
boolean validLeapYear = date.isValidYear(2010);
```

## کلاس Year

کلاس [`Year`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/Year.html) یک سال را نمایش می‌دهد. مثال زیر از متد [`isLeap()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/Year.html#isLeap\(\)) برای تعیین کبیسه بودن سال استفاده می‌کند. متد `true` برمی‌گرداند که تأیید می‌کند ۲۰۱۲ سال کبیسه است.

```java
boolean validLeapYear = Year.of(2012).isLeap();
```
