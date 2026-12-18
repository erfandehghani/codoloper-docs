---
title: "Collectorهای سفارشی"
section: "Stream"
document: "Java"
order: 11
---

# Collectorهای سفارشی

## درک نحوه‌ی کار Collector

همان‌طور که قبلاً اشاره کردیم، کلاس [`Collectors`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collectors.html) فقط استریم‌های اشیاء را پوشش می‌دهد چون متد [`collect()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#collect\(java.util.stream.Collector\)) که شیء collector به عنوان آرگومان می‌گیرد فقط در [`Stream`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html) وجود دارد. اگر نیاز به جمع‌آوری استریم اعداد دارید، باید عناصر سازنده‌ی collector را بشناسید.

به زبان ساده، collector از چهار جزء اصلی ساخته شده. دو اولی برای جمع‌آوری عناصر استریم استفاده می‌شوند. سومی فقط برای استریم‌های موازی نیاز است. چهارمی برای برخی انواع collector ها نیاز است که پردازش نهایی روی container ساخته‌شده نیاز دارند.

اولین جزء برای ایجاد container ای است که عناصر استریم در آن جمع‌آوری می‌شوند. مثلاً [`ArrayList`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/ArrayList.html)، [`HashSet`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/HashSet.html) یا [`HashMap`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/HashMap.html). ایجاد چنین container توسط نمونه‌ای از [`Supplier`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/Supplier.html) مدل‌سازی می‌شود. این اولین جزء *supplier* نامیده می‌شود.

دومین جزء اضافه‌ی یک عنصر از استریم به این container را مدل‌سازی می‌کند. این عملیات توسط پیاده‌سازی Stream API بارها فراخوانی می‌شود تا تمام عناصر استریم یکی‌یکی به container اضافه شوند.

در API Collector، این جزء توسط نمونه‌ای از [`BiConsumer`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/BiConsumer.html) مدل‌سازی می‌شود. این biconsumer دو آرگومان می‌گیرد.

1.  اولی خود container است که با عناصر قبلی استریم نیمه‌پر شده.
2.  دومی عنصر استریم است که باید به این container نیمه‌پر اضافه شود.

این biconsumer در بافت API Collector *accumulator* نامیده می‌شود.

این دو جزء باید برای کار collector کافی باشند، اما Stream API محدودیتی می‌آورد که دو جزء دیگر را نیز ضروری می‌کند.

شاید به یاد داشته باشید Stream API از موازی‌سازی پشتیبانی می‌کند. موازی‌سازی عناصر استریم شما را به substream هایی تقسیم می‌کند که هر کدام توسط هسته‌ی CPU پردازش می‌شوند. API Collector می‌تواند در چنین بافتی کار کند: هر substream در نمونه‌ی جداگانه‌ای از container ایجادشده توسط collector شما جمع‌آوری می‌شود.

وقتی این substream ها پردازش شدند، چندین container دارید که هر کدام عناصر substream پردازش‌شده را دارند. این container ها یکسان هستند چون با *supplier* یکسان ایجاد شده‌اند. حالا به راهی برای ادغام آن‌ها در یکی نیاز دارید. API Collector به یک سومین جزء نیاز دارد، *combiner*، که این container ها را با هم ادغام می‌کند.

دو راه برای ایجاد [`Collector`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collector.html) خود دارید:

-   [`Collector.of(supplier, biconsumer, binaryoperator, characteristics)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collector.html#of\(java.util.function.Supplier,java.util.function.BiConsumer,java.util.function.BinaryOperator,java.util.stream.Collector.Characteristics...\))
-   [`Collector.of(supplier, biconsumer, binaryoperator, function, characteristics)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collector.html#of\(java.util.function.Supplier,java.util.function.BiConsumer,java.util.function.BinaryOperator,java.util.function.Function,java.util.stream.Collector.Characteristics...\)) که *finisher* اضافی نیز می‌گیرد.

سومین جزء *combiner* است. توسط نمونه‌ای از [`BinaryOperator`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/BinaryOperator.html) مدل‌سازی می‌شود که دو container نیمه‌پر می‌گیرد و یکی برمی‌گرداند.

چهارمین جزء در overload دوم *finisher* نامیده می‌شود که بعداً پوشش داده خواهد شد.

پارامتر آخر *characteristics* collector نامیده می‌شود که vararg از [`Collector.Characteristics`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collector.Characteristics.html) است.

همچنین می‌توانید [`Stream`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html) را با ارسال این عناصر به متد [`Stream.collect(supplier, accumulator, combiner)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#collect\(java.util.function.Supplier,java.util.function.BiConsumer,java.util.function.BiConsumer\)) جمع‌آوری کنید. در این مورد نیازی به ایجاد collector نیست.

## جمع‌آوری انواع اولیه در Collection

با سه جزء اول، می‌توانید از متد [`collect()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/IntStream.html#collect\(java.util.function.Supplier,java.util.function.ObjIntConsumer,java.util.function.BiConsumer\)) از استریم‌های تخصصی اعداد استفاده کنید.

```java
Supplier<List<Integer>> supplier                  = ArrayList::new;
ObjIntConsumer<List<Integer>> accumulator         = Collection::add;
BiConsumer<List<Integer>, List<Integer>> combiner = Collection::addAll;

List<Integer> collect =
   IntStream.range(0, 10)
            .collect(supplier, accumulator, combiner );

IO.println("collect = " + collect);
```

```
collect = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
```

## جمع‌آوری انواع اولیه در String

اجرای این کد نتیجه زیر را تولید می‌کند.

```
collect = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
```

جمع‌آوری این داده در یک Set فقط نیاز به تغییر پیاده‌سازی [`supplier`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/Supplier.html) و تنظیم انواع متناسب با آن دارد.

 

## استفاده از Finisher برای پردازش نهایی Collector

کدی که در پاراگراف قبل نوشتید تقریباً آنچه نیاز دارید انجام می‌دهد: رشته‌های کاراکتر را در نمونه‌ای از [`StringBuffer`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/StringBuffer.html) متصل می‌کند. اما [`Collectors.joining()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collectors.html#joining\(\)) مستقیماً [`String`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/String.html) تولید می‌کند. پس چطور انجام می‌شود؟

API Collector چهارمین جزء برای این مورد تعریف می‌کند که *finisher* نامیده می‌شود. finisher نمونه‌ای از [`Function`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/Function.html) است که container را تبدیل می‌کند.

```java
Function<StringBuffer, String> finisher = stringBuffer -> stringBuffer.toString();
```

متدهای [`collectingAndThen()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collectors.html#collectingAndThen\(java.util.stream.Collector,java.util.function.Function\)) یک collector و یک finisher می‌گیرد. این امکان ترکیب collector ها و ساخت collector های پیچیده‌تر را فراهم می‌کند.

اجرای این کد نتیجه زیر را تولید می‌کند.

```
collect = 0123456789
```

 

## ترکیب نتایج دو Collector با Teeing Collector

متد [`Collectors.teeing()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collectors.html#teeing\(java.util.stream.Collector,java.util.stream.Collector,java.util.function.BiFunction\)) در Java SE 12 اضافه شد و دو downstream collector و یک تابع ادغام می‌گیرد. داده‌ها در یک نوبت پردازش می‌شوند.

بیایید یک مورد استفاده را بررسی کنیم. فرض کنید `Car` و `Truck` record دارید.

کد قبلی خروجی زیر را چاپ می‌کند.

```
maxValue = 3=4
```

در مرحله‌ی اول، هیستوگرامی از نوع [`Map<Integer, Long>`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html) ساختید و در مرحله‌ی دوم، مقدار بیشینه‌ی این هیستوگرام را با مقایسه‌ی جفت‌های کلید-مقدار بر اساس مقدار استخراج کردید.

این مرحله‌ی دوم در واقع تبدیل یک نقشه به جفت کلید/مقدار خاصی از آن نقشه است. می‌توانید آن را با تابع زیر مدل‌سازی کنید.

```java
Function<Map<Integer, Long>, Map.Entry<Integer, Long>> finisher = 
    map -> map.entrySet().stream()
              .max(Map.Entry.comparingByValue())
              .orElseThrow();
```

نوع این تابع ممکن است در نگاه اول پیچیده به نظر برسد. در واقع، فقط یک جفت کلید-مقدار را از یک نقشه استخراج می‌کند. پس نمونه‌ای از [`Map`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html) با نوع مشخصی می‌گیرد و یک جفت کلید-مقدار از آن نقشه برمی‌گرداند که نمونه‌ای از [`Map.Entry`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.Entry.html) با همان نوع است.

اکنون که این تابع را دارید، می‌توانید مرحله‌ی استخراج مقدار بیشینه را در خود collector با استفاده از [`collectingAndThen()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collectors.html#collectingAndThen\(java.util.stream.Collector,java.util.function.Function\)) ادغام کنید. الگو به صورت زیر در می‌آید.

```java
Collection<String> strings =
        List.of("one", "two", "three", "four", 
                "five", "six", "seven", "eight", 
                "nine", "ten", "eleven", "twelve");

Function<Map<Integer, Long>, Map.Entry<Integer, Long>> finisher =
    map -> map.entrySet().stream()
              .max(Map.Entry.comparingByValue())
              .orElseThrow();

Map.Entry<Integer, Long> maxValue =
    strings.stream()
           .collect(
               Collectors.collectingAndThen(
                   Collectors.groupingBy(
                       String::length,
                       Collectors.counting()),
                   finisher
));

IO.println("maxValue = " + maxValue);
```

```
Electric vehicles = [Car[color=BLUE, engine=ELECTRIC, drive=WD2, passengers=4]]
```

اجرای کد قبلی خروجی زیر را چاپ می‌کند.

```
maxValue = 3=4
```

ممکن است بپرسید چرا باید این کد که نسبتاً پیچیده به نظر می‌رسد را بنویسید؟

اکنون که یک استخراج‌کننده‌ی مقدار بیشینه مدل‌شده توسط یک collector واحد دارید، می‌توانید آن را به عنوان downstream collector برای collector دیگری استفاده کنید. توانایی انجام این کار امکان ترکیب collector های بیشتر برای اجرای محاسبات پیچیده‌تر روی داده‌های شما را فراهم می‌کند.
