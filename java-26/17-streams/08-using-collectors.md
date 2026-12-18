---
title: "استفاده از Collectors"
section: "Stream"
document: "Java"
order: 8
---

# استفاده از Collectors

## جمع‌آوری عناصر Stream با Collector

تا الان از الگوی بسیار مفید `collect(Collectors.toList())` برای جمع‌آوری عناصر پردازش‌شده توسط یک استریم در [`List`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/List.html) استفاده کرده‌اید. متد [`collect()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#collect\(java.util.stream.Collector\)) یک متد پایانی است که در رابط [`Stream`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html) تعریف شده و شیء‌ای از نوع [`Collector`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collector.html) را به عنوان آرگومان می‌گیرد. این رابط [`Collector`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collector.html) API خود را دارد که می‌توانید برای ایجاد هر نوع ساختار حافظه‌ای برای ذخیره‌ی داده‌های پردازش‌شده توسط یک استریم استفاده کنید. جمع‌آوری می‌تواند در هر نمونه‌ای از [`Collection`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Collection.html) یا [`Map`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html) انجام شود، می‌تواند برای ایجاد رشته‌های کاراکتر استفاده شود، و می‌توانید نمونه‌ی شخصی خود از رابط [`Collector`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collector.html) را برای اضافه کردن ساختارهای خود به این فهرست ایجاد کنید.

اکثر collector هایی که استفاده خواهید کرد با یکی از متدهای factory کلاس [`Collectors`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collectors.html) قابل ایجاد هستند. این دقیقاً کاری است که هنگام نوشتن [`Collectors.toList()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collectors.html#toList\(\)) یا [`Collectors.toSet()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collectors.html#toSet\(\)) انجام دادید. برخی collector های ساخته‌شده با این متدها قابل ترکیب هستند و به collector های بیشتری منجر می‌شوند.

> API Collector در رابط [`Stream`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html) و استریم‌های تخصصی اعداد: [`IntStream`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/IntStream.html)، [`LongStream`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/LongStream.html) و [`DoubleStream`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/DoubleStream.html) متفاوت عمل می‌کند. رابط [`Stream`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html) دو overload متد `collect()` دارد، در حالی که استریم‌های اعداد فقط یکی دارند. آن یکی دقیقاً همانی است که شیء collector به عنوان آرگومان می‌گیرد. پس نمی‌توانید از شیء collector با استریم تخصصی اعداد استفاده کنید.

## جمع‌آوری در Collection

کلاس [`Collectors`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collectors.html) سه متد به شما می‌دهد تا عناصر استریم خود را در نمونه‌ای از رابط [`Collection`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Collection.html) جمع‌آوری کنید.

1.  [`toList()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collectors.html#toList\(\)) آن‌ها را در شیء [`List`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/List.html) جمع‌آوری می‌کند.
2.  [`toSet()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collectors.html#toSet\(\)) آن‌ها را در شیء [`Set`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Set.html) جمع‌آوری می‌کند.
3.  اگر به هر پیاده‌سازی [`Collection`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Collection.html) دیگری نیاز دارید، می‌توانید از [`toCollection(supplier)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collectors.html#toCollection\(java.util.function.Supplier\)) استفاده کنید، که آرگومان [`supplier`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/Supplier.html) برای ایجاد شیء [`Collection`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Collection.html) مورد نیاز استفاده می‌شود. اگر به جمع‌آوری داده‌ها در نمونه‌ای از [`LinkedList`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/LinkedList.html) نیاز دارید، این متدی است که باید استفاده کنید.

کد شما نباید به پیاده‌سازی دقیق [`List`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/List.html) یا [`Set`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Set.html) اتکا کند، چون بخشی از مشخصات نیست.

همچنین می‌توانید پیاده‌سازی‌های غیرقابل تغییر [`List`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/List.html) و [`Set`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Set.html) را با دو متد [`toUnmodifiableList()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collectors.html#toUnmodifiableList\(\)) و [`toUnmodifiableSet()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collectors.html#toUnmodifiableSet\(\)) بدست آورید.

```java
List<Integer> numbers =
   IntStream.range(0, 10)
            .boxed()
            .collect(Collectors.toList());
IO.println("numbers = " + numbers);
```

```
numbers = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
```

این کد از متد میانی [`boxed()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/IntStream.html#boxed\(\)) استفاده می‌کند تا یک [`Stream<Integer>`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html) از [`IntStream`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/IntStream.html) ایجادشده توسط [`IntStream.range()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/IntStream.html#range\(int,int\)) بسازد، با boxing کردن تمام عناصر آن استریم. اجرای این کد خروجی زیر را چاپ می‌کند.

```
numbers = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
```

این مثال دوم یک [`HashSet`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/HashSet.html) ایجاد می‌کند و تکرارهای ایجادشده توسط نگاشت را حذف می‌کند.

```java
Set<Integer> noDuplicates =
   IntStream.range(0, 10)
            .map(number -> number / 2)
            .boxed()
            .collect(Collectors.toSet());
IO.println("No more duplicates = " + noDuplicates);
```

```
No more duplicates = [0, 1, 2, 3, 4]
```

اجرای این کد نتیجه زیر را به شما می‌دهد.

```
No more duplicates = [0, 1, 2, 3, 4]
```

و این مثال آخر از یک شیء [`Supplier`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/Supplier.html) برای ایجاد نمونه‌ی [`LinkedList`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/LinkedList.html) استفاده می‌کند که عناصر استریم در آن جمع‌آوری می‌شوند.

```java
LinkedList<Integer> linkedList =
   IntStream.range(0, 10)
            .boxed()
            .collect(Collectors.toCollection(LinkedList::new));
IO.println("linked list = " + linkedList);
```

```
linked list = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
```

## شمارش با Collector

کلاس [`Collectors`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collectors.html) چندین متد برای ایجاد collector هایی دارد که همان کار متدهای پایانی ساده را انجام می‌دهند. این مورد متد factory [`Collectors.counting()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collectors.html#counting\(\)) است.

اجرای این کد نتیجه زیر را به شما می‌دهد.

```
linked list = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
```

 

## جمع‌آوری در رشته کاراکتر

collector دیگر بسیار مفیدی که کلاس [`Collectors`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collectors.html) ارائه می‌دهد [`joining()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collectors.html#joining\(\)) است. این collector فقط روی استریم رشته‌های کاراکتر کار می‌کند و عناصر آن را به یک رشته‌ی واحد متصل می‌کند.

-   اولین overload جداکننده به عنوان آرگومان می‌گیرد.
-   دومی جداکننده، پیشوند و پسوند می‌گیرد.

```java
String joined = 
   IntStream.range(0, 10)
            .boxed()
            .map(Object::toString)
            .collect(Collectors.joining());

IO.println("joined = " + joined);
```

```
joined = 0123456789
```

اجرای این کد نتیجه زیر را تولید می‌کند.

```
joined = 0123456789
```

می‌توانید جداکننده‌ای به این رشته با کد زیر اضافه کنید.

```java
String joined = 
   IntStream.range(0, 10)
            .boxed()
            .map(Object::toString)
            .collect(Collectors.joining(", "));

IO.println("joined = " + joined);
```

```
joined = 0, 1, 2, 3, 4, 5, 6, 7, 8, 9
```

نتیجه به صورت زیر است.

```
joined = 0, 1, 2, 3, 4, 5, 6, 7, 8, 9
```

بیایید آخرین overload را در عمل ببینیم که جداکننده، پیشوند و پسوند می‌گیرد.

```java
String joined = 
   IntStream.range(0, 10)
            .boxed()
            .map(Object::toString)
            .collect(Collectors.joining(", ", "{", "}"));

IO.println("joined = " + joined);
```

```
joined = {0, 1, 2, 3, 4, 5, 6, 7, 8, 9}
```

توجه کنید این collector موارد خاص جایی که استریم شما خالی است یا فقط یک عنصر پردازش می‌کند را به درستی مدیریت می‌کند.

## تجزیه عناصر با Predicate

API Collector سه الگو برای ایجاد نقشه از عناصر استریم ارائه می‌دهد. اولین موردی که پوشش می‌دهیم نقشه‌ای با کلیدهای boolean ایجاد می‌کند. با متد factory [`partitioningBy()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collectors.html#partitioningBy\(java.util.function.Predicate\)) ایجاد می‌شود.

نتیجه به صورت زیر است.

```
joined = {0, 1, 2, 3, 4, 5, 6, 7, 8, 9}
```

توجه کنید این collector موارد خاص جایی که استریم شما خالی است یا فقط یک عنصر پردازش می‌کند را به درستی مدیریت می‌کند.

این collector هنگامی که نیاز به تولید این نوع رشته‌ی کاراکتر دارید بسیار مفید است. شاید وسوسه شوید حتی وقتی داده‌های شما اصلاً در یک collection نیستند یا فقط چند عنصر دارند، از آن استفاده کنید. در چنین موردی، شاید استفاده از کلاس factory [`String.join()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/String.html#join\(java.lang.CharSequence,java.lang.CharSequence...\)) یا شیء [`StringJoiner`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/StringJoiner.html) به همان خوبی کار کند، بدون پرداخت هزینه‌ی ایجاد یک استریم.

 

## جمع‌آوری در نقشه با Grouping By

دومین collector ای که معرفی می‌کنیم بسیار مهم است چون به شما امکان ایجاد **هیستوگرام** را می‌دهد.

### گروه‌بندی عناصر Stream در نقشه

collector ای که می‌توانید برای ایجاد هیستوگرام استفاده کنید با متد [`Collectors.groupingBy()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collectors.html#groupingBy\(java.util.function.Function\)) ایجاد می‌شود. این collector نقشه‌ای ایجاد می‌کند که برای هر عنصر استریم یک کلید با اعمال نمونه‌ای از [`Function`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/Function.html) محاسبه می‌شود. این تابع *classifier* نامیده می‌شود.

اجرای این کد نتیجه زیر را تولید می‌کند.

```
false :: [one, two, four, five, six, nine, ten]
true :: [three, seven, eight, eleven, twelve]
```

این متد factory یک overload دارد که collector دیگری به عنوان آرگومان اضافی می‌گیرد. این collector به نام *downstream collector* شناخته می‌شود. این downstream collector ها را در پاراگراف بعدی این آموزش پوشش می‌دهیم، هنگامی که collector [`groupingBy()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collectors.html#groupingBy\(java.util.function.Function\)) را معرفی می‌کنیم.

 

### پردازش نهایی مقادیر ایجادشده با Grouping By

#### شمارش لیست‌های مقادیر

متد [`groupingBy()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collectors.html#groupingBy\(java.util.function.Function,java.util.stream.Collector\)) آرگومان دیگری نیز می‌پذیرد که collector دیگری است. این *downstream collector* نامیده می‌شود.

classifier استفاده‌شده در این مثال تابعی است که طول هر رشته را از آن استریم برمی‌گرداند.پس نقشه رشته‌ها را بر اساس طولشان در لیست‌ها گروه‌بندی کرد. نوع آن [`Map<Integer, List<String>>`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html) است.

اجرای این کد خروجی زیر را چاپ می‌کند.

```
3 :: [one, two, six, ten]
4 :: [four, five, nine]
5 :: [three, seven, eight]
6 :: [eleven, twelve]
```

#### اتصال لیست‌های مقادیر

اجرای این کد خروجی زیر را چاپ می‌کند.تعداد رشته‌ها بر اساس طول را به شما می‌دهد، که همان هیستوگرام رشته‌ها بر اساس طول آن‌هاست.

```
3 :: 4
4 :: 3
5 :: 3
6 :: 2
```

### کنترل نمونه‌ی Map

سومین overload متد [`groupingBy()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collectors.html#groupingBy\(java.util.function.Function,java.util.function.Supplier,java.util.stream.Collector\)) یک نمونه از [`Supplier`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/Supplier.html) به عنوان آرگومان می‌گیرد تا کنترل نمونه‌ی [`Map`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html) را به شما بدهد.

## جمع‌آوری در نقشه با To Map

API Collector الگوی دومی برای ایجاد نقشه ارائه می‌دهد: [`Collectors.toMap()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collectors.html#toMap\(java.util.function.Function,java.util.function.Function\)).

اجرای این کد نتیجه زیر را تولید می‌کند.

```
3 :: one, two, six, ten
4 :: four, five, nine
5 :: three, seven, eight
6 :: eleven, twelve
```

اگر انتظار دارید چند عنصر استریم کلید یکسان تولید کنند، می‌توانید آرگومان سومی به متد [`toMap()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collectors.html#toMap\(java.util.function.Function,java.util.function.Function\)) بدهید.

اجرای کد قبلی نتیجه زیر را تولید می‌کند.

```
Map size = 4
Keys = [1, 2, 3, 4]
```

آرگومان اول: `User::id` تابعی است که روی عناصر استریم اعمال می‌شود. برای تولید یک کلید استفاده می‌شود.

آرگومان دوم: [`Function.identity()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/Function.html#identity\(\)) همچنین تابعی است که روی عناصر استریم اعمال می‌شود و برای تولید یک مقدار استفاده می‌شود.

از این دو عنصر، این collector یک جفت کلید-مقدار ایجاد می‌کند که به نقشه‌ی نتیجه اضافه می‌شود.

اگر انتظار دارید چند عنصر استریم کلید یکسان تولید کنند، می‌توانید آرگومان اضافی به متد [`toMap()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collectors.html#toMap\(java.util.function.Function,java.util.function.Function\)) بدهید. این آرگومان از نوع [`BinaryOperator`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/BinaryOperator.html) است. پیاده‌سازی این آرگومان را روی عناصر متعارض هنگام شناسایی اعمال می‌کند. سپس عملگر دوتایی شما نتیجه‌ای تولید می‌کند که به جای مقدار قبلی در نقشه قرار می‌گیرد.

موارد زیر نحوه‌ی استفاده از این collector با مقادیر متعارض را نشان می‌دهد. مقادیر با جداکننده به هم متصل می‌شوند.

```java
Collection<String> strings =
    List.of("one", "two", "three", "four", "five", "six", "seven", "eight", "nine",
            "ten", "eleven", "twelve");

Map<Integer, String> map =
    strings.stream()
           .collect(
               Collectors.toMap(
                   element -> element.length(),
                   element -> element,
                   (element1, element2) -> element1 + ", " + element2));

map.forEach((key, value) -> IO.println(key + " :: " + value));
```

```
3 :: one, two, six, ten
4 :: four, five, nine
5 :: three, seven, eight
6 :: eleven, twelve
```

## استخراج مقادیر بیشینه از هیستوگرام

[`groupingBy()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collectors.html#groupingBy\(java.util.function.Function\)) بهترین الگوی شما برای محاسبه هیستوگرام روی داده‌هایی است که باید تحلیل کنید.

### استخراج بیشینه‌ی مبهم نبوده

در این مثال، سه آرگومان ارسال‌شده به متد [`toMap()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collectors.html#toMap\(java.util.function.Function,java.util.function.Function,java.util.function.BinaryOperator\)) به صورت زیر هستند:

1.  `element -> element.length()` *key mapper* است.
2.  `element -> element` *value mapper* است.
3.  `(element1, element2) -> element1 + ", " + element2` *merge function* است، که با دو عنصری که کلید یکسان تولید کرده‌اند فراخوانی می‌شود.

اجرای این کد نتیجه زیر را تولید می‌کند.

```
3 :: one, two, six, ten
4 :: four, five, nine
5 :: three, seven, eight
6 :: eleven, twelve
```

مشابه collector [`groupingBy()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collectors.html#groupingBy\(java.util.function.Function,java.util.function.Supplier,java.util.stream.Collector\))، می‌توانید supplier را به عنوان آرگومان به متد [`toMap()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collectors.html#toMap\(java.util.function.Function,java.util.function.Function,java.util.function.BinaryOperator,java.util.function.Supplier\)) بدهید تا نمونه‌ی [`Map`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html)‌ای که این collector استفاده می‌کند را کنترل کنید.

collector [`toMap()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collectors.html#toMap\(java.util.function.Function,java.util.function.Function,java.util.function.BinaryOperator\)) یک متد دوقلو به نام [`toConcurrentMap()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collectors.html#toConcurrentMap\(java.util.function.Function,java.util.function.Function,java.util.function.BinaryOperator\)) دارد که داده‌های شما را در یک نقشه‌ی concurrent جمع‌آوری می‌کند. نوع دقیق نقشه توسط پیاده‌سازی تضمین نمی‌شود.

 

### استخراج بیشینه‌ی مبهم

وقتی چند کلید-مقدار با بیشینه‌ی مشترک دارید، می‌توانید نقشه را معکوس کنید و از [`Collectors.mapping()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collectors.html#mapping\(java.util.function.Function,java.util.stream.Collector\)) استفاده کنید.

چاپ این هیستوگرام نتیجه زیر را تولید می‌کند.

```
3 :: 4
4 :: 3
5 :: 3
6 :: 2
```

می‌توانید پرتکرارترین طول را با استخراج جفت کلید-مقداری که بیشترین مقدار را از این هیستوگرام دارد به دست آورید. نتیجه `3 :: 4` است. Stream API تمام ابزارهایی که برای استخراج چنین مقدار بیشینه‌ای نیاز دارید را دارد. متأسفانه متد `stream()` در رابط [`Map`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html) وجود ندارد. پس برای ایجاد یک استریم روی نقشه، ابتدا باید یکی از collection هایی که از نقشه قابل دریافت هستند را بگیرید.

1.  مجموعه‌ی entry ها با متد [`entrySet()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html#entrySet\(\)).
2.  مجموعه‌ی کلیدها با متد [`keySet()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html#keySet\(\)).
3.  یا collection مقادیر با متد [`values()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html#values\(\)).

اینجا هم کلید و هم مقدار بیشینه را نیاز دارید، پس انتخاب درست استریم کردن مجموعه‌ی بازگردانده‌شده توسط [`entrySet()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html#entrySet\(\)) است.

کدی که نیاز دارید به صورت زیر است.

```java
Collection<String> strings =
    List.of("one", "two", "three", "four", 
            "five", "six", "seven", "eight", 
            "nine", "ten", "eleven", "twelve");

Map<Integer, Long> histogram =
   strings.stream()
          .collect(
             Collectors.groupingBy(
                String::length,
                Collectors.counting()));

Map.Entry<Integer, Long> maxValue =
    histogram.entrySet().stream()
             .max(Map.Entry.comparingByValue())
             .orElseThrow();

IO.println("maxValue = " + maxValue);
```

## استفاده از Collector های میانی

Collector API collector هایی برای عملیات‌های میانی نیز دارد: [`mapping()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collectors.html#mapping\(java.util.function.Function,java.util.stream.Collector\))، [`filtering()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collectors.html#filtering\(java.util.function.Predicate,java.util.stream.Collector\)) و [`flatMapping()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collectors.html#flatMapping\(java.util.function.Function,java.util.stream.Collector\)). این collector ها **نمی‌توانند به تنهایی** ایجاد شوند و همیشه به یک downstream collector نیاز دارند.

اجرای این مثال خروجی زیر را چاپ می‌کند.

```
maxValue = 3=4
```

می‌توانید ببینید این کد از متد [`max()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#max\(java.util.Comparator\)) رابط [`Stream`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html) استفاده می‌کند که یک [`Comparator`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Comparator.html) به عنوان آرگومان می‌گیرد. رابط [`Map.Entry`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.Entry.html) چندین متد factory برای ایجاد چنین comparator‌ای دارد. آنچه در این مثال استفاده می‌کنیم comparator‌ای می‌سازد که می‌تواند نمونه‌های [`Map.Entry`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.Entry.html) را مقایسه کند، با استفاده از مقدار این جفت‌های کلید-مقدار. این مقایسه فقط در صورتی کار می‌کند که مقدار رابط [`Comparable`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Comparable.html) را پیاده‌سازی کرده باشد.

این الگوی کد بسیار عمومی است و می‌تواند روی هر نقشه‌ای که مقادیر comparable دارد استفاده شود. می‌توانیم آن را کمتر عمومی و خواناتر کنیم، به لطف معرفی record ها در Java SE 16.

بیایید record ای برای مدل‌سازی جفت‌های کلید-مقدار این نقشه ایجاد کنیم. ایجاد record یک خطی است. چون record های محلی در زبان مجاز هستند، می‌توانید این خطوط را در هر متدی کپی کنید.

```java
record NumberOfLength(int length, long number) {

    static NumberOfLength fromEntry(Map.Entry<Integer, Long> entry) {
        return new NumberOfLength(entry.getKey(), entry.getValue());
    }

    static Comparator<NumberOfLength> comparingByNumber() {
        return Comparator.comparing(NumberOfLength::number);
    }
}

Collection<String> strings = 
   List.of("one", "two", "three", "four",
           "five", "six", "seven", "eight",
           "nine", "ten", "eleven", "twelve");

Map<Integer, Long> histogram =
   strings.stream()
      .collect(
         Collectors.groupingBy(
            String::length,
            Collectors.counting()));

NumberOfLength maxNumberOfLength =
   histogram.entrySet().stream()
            .map(NumberOfLength::fromEntry)
            .max(NumberOfLength.comparingByNumber())
            .orElseThrow();

IO.println("maxNumberOfLength = " + maxNumberOfLength);
```

```
result = [TWO, THREE, FOUR, FIVE, SIX, SEVEN, EIGHT, NINE, TEN, ELEVEN, TWELVE]
```

## استفاده از Collector های پایانی

API Collector همچنین چندین عملیات پایانی ارائه می‌دهد:

-   [`maxBy()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collectors.html#maxBy\(java.util.Comparator\)) و [`minBy()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collectors.html#minBy\(java.util.Comparator\)).
-   [`summingInt()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collectors.html#summingInt\(java.util.function.ToIntFunction\))، [`summingLong()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collectors.html#summingLong\(java.util.function.ToLongFunction\)) و [`summingDouble()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collectors.html#summingDouble\(java.util.function.ToDoubleFunction\)).
-   [`averagingInt()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collectors.html#averagingInt\(java.util.function.ToIntFunction\))، [`averagingLong()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collectors.html#averagingLong\(java.util.function.ToLongFunction\)) و [`averagingDouble()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collectors.html#averagingDouble\(java.util.function.ToDoubleFunction\)).

```java
Collection<String> strings =
    List.of("two", "three", "four", 
            "five", "six", "seven", "eight", 
            "nine", "ten", "eleven", "twelve");

Map<Integer, Long> histogram =
    strings.stream()
           .collect(
               Collectors.groupingBy(
               String::length,
               Collectors.counting()));

histogram.forEach((key, value) -> IO.println(key + " :: " + value));
```

چاپ این هیستوگرام نتیجه زیر را به شما می‌دهد.

```
3 :: 3
4 :: 3
5 :: 3
6 :: 2
```

اکنون همان‌طور که می‌بینید، سه جفت کلید-مقدار برای بیشترین مقدار داریم. اگر از الگوی کد قبلی برای استخراج آن استفاده کنید، یکی از این سه انتخاب و برگردانده می‌شود و دو مورد دیگر پنهان می‌مانند.

راه‌حلی برای مقابله با این مشکل ایجاد نقشه‌ای دیگر است، جایی که کلیدها تعداد رشته‌ها با طول مشخص هستند و مقدارها طول‌هایی هستند که با آن تعداد مطابقت دارند. به عبارت دیگر: باید این نقشه را معکوس کنید. این مورد استفاده‌ی خوبی برای collector [`groupingBy()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collectors.html#groupingBy\(java.util.function.Function\)) است. این مثال بعداً در این بخش پوشش داده می‌شود، چون به یک عنصر دیگر نیاز داریم تا این کد را بنویسیم.
