---
title: "Interface Collector"
section: "Stream"
document: "Java"
order: 7
---

# Interface Collector

## چرا رابط Collector را پیاده‌سازی می‌کنید؟

سه راه برای ایجاد collector خود وجود دارد.

ما اولین را در این آموزش بررسی کردیم. شامل ترکیب collector های موجود با مکانیزم‌های مختلف ارائه‌شده توسط کلاس factory [`Collectors`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collectors.html)، یعنی ارسال collector به عنوان downstream collector به collector دیگر یا استفاده از finisher با collector [`collectingAndThen()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collectors.html#collectingAndThen\(java.util.stream.Collector,java.util.function.Function\)) است.

همچنین می‌توانید متد [`collect()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/IntStream.html#collect\(java.util.function.Supplier,java.util.function.ObjIntConsumer,java.util.function.BiConsumer\)) را فراخوانی کنید که سه عنصری که collector بر اساس آن ساخته شده را می‌گیرد. این متدها هم در استریم‌های انواع اولیه و هم در استریم‌های اشیاء موجود هستند.

1.  *supplier* برای ایجاد container قابل تغییری که عناصر استریم در آن انباشته می‌شوند.
2.  *accumulator*، که توسط biconsumer مدل‌سازی می‌شود.
3.  *combiner*، که همچنین توسط bi-consumer مدل‌سازی می‌شود، برای ترکیب دو container نیمه‌پر، که در مورد استریم‌های موازی استفاده می‌شود.

سومین راه شامل پیاده‌سازی مستقیم رابط [`Collector`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collector.html) است. پیاده‌سازی collector خود به شما حداکثر انعطاف‌پذیری می‌دهد اما فنی‌تر نیز هست.

## درک انواع پارامترهای Collector

بیایید پارامترهای این رابط را بررسی کنیم.

```java
interface Collector&lt;T, A, R&gt; {

    // content of the interface
}
```

بیایید ابتدا انواع زیر را بررسی کنیم: `T` و `R`.

نوع اول `T` است و معادل نوع عناصر استریمی است که این collector پردازش می‌کند.

نوع آخر `R` است و نوعی است که توسط این collector تولید می‌شود.

برای collector [`toList()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collectors.html#toList\(\)) که روی نمونه‌ای از [`Stream`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html) فراخوانی می‌شود، نوع `R` برابر [`List<T>`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/List.html) خواهد بود. برای collector [`toSet()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collectors.html#toSet\(\)) برابر [`Set<T>`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Set.html) خواهد بود.

متد [`groupingBy()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collectors.html#groupingBy\(java.util.function.Function\)) تابعی برای محاسبه‌ی کلیدهای نقشه‌ی برگردانده‌شده می‌گیرد. اگر در حال جمع‌آوری [`Stream`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html) با این collector هستید، باید تابعی بدهید که بتواند نمونه‌های `T` را نگاشت کند. نوع نقشه‌ی نتیجه [`Map<K, List<T>>`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html) خواهد بود.

نوع `A` پیچیده‌تر است. اگر سعی کرده‌اید با IDE collector هایی که ساختید ذخیره کنید، احتمالاً متوجه شده‌اید IDE مقدار صریحی برای این نوع نمی‌دهد.

```java
Collection&lt;String&gt; strings =
        List.of("two", "three", "four", "five", "six", "seven", "eight", "nine",
                "ten", "eleven", "twelve");

Collector&lt;String, ?, List&lt;String&gt;&gt; listCollector = Collectors.toList();
List&lt;String&gt; list = strings.stream().collect(listCollector);
IO.println("Size of list = " + list.size());

Collector&lt;String, ?, Set&lt;String&gt;&gt; setCollector = Collectors.toSet();
Set&lt;String&gt; set = strings.stream().collect(setCollector);
IO.println("Size of set = " + set.size());

Collector&lt;String, ?, Map&lt;Integer, Long&gt;&gt; groupingBy =
   Collectors.groupingBy(String::length, Collectors.counting());
Map&lt;Integer, Long&gt; map = strings.stream().collect(groupingBy);
IO.println("Size of map = " + map.size());
```

اجرای کد قبلی خروجی زیر را چاپ می‌کند.

```
Size of list = 11
Size of set = 11
Size of map = 4
```

برای تمام این collector ها، نوع پارامتر دوم فقط `?` است.

اگر نیاز به پیاده‌سازی رابط [`Collector`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collector.html) دارید، باید مقدار صریحی به `A` بدهید. نوع `A` نوع container موقت قابل تغییری است که این collector استفاده می‌کند. برای collector [`toList()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collectors.html#toList\(\)) برابر [`ArrayList`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/ArrayList.html) است و برای collector [`toSet()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collectors.html#toSet\(\)) برابر [`HashSet`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/HashSet.html).

## درک ویژگی‌های Collector

یک collector ویژگی‌های داخلی تعریف می‌کند که توسط پیاده‌سازی استریم برای بهینه‌سازی استفاده از این collector استفاده می‌شوند.

سه ویژگی وجود دارد:

1.  **[`IDENTITY_FINISH`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collector.Characteristics.html#IDENTITY_FINISH):** نشان می‌دهد finisher این collector تابع همانی است. پیاده‌سازی برای collector با این ویژگی finisher را فراخوانی نمی‌کند.
2.  **[`UNORDERED`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collector.Characteristics.html#UNORDERED):** نشان می‌دهد این collector ترتیب پردازش عناصر را حفظ نمی‌کند. این مورد collector [`toSet()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collectors.html#toSet\(\)) است. اما collector [`toList()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collectors.html#toList\(\)) این ویژگی را ندارد.
3.  **[`CONCURRENT`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collector.Characteristics.html#CONCURRENT):** نشان می‌دهد container که accumulator عناصر پردازش‌شده را در آن ذخیره می‌کند از دسترسی همزمان پشتیبانی می‌کند. این نکته برای استریم‌های موازی مهم است.

## پیاده‌سازی Collector های toList() و toSet()

با این عناصر، اکنون می‌توانید پیاده‌سازی collector ای که مانند [`toList()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collectors.html#toList\(\)) کار می‌کند بازسازی کنید.

```java
class ToList&lt;T&gt; implements Collector&lt;T, List&lt;T&gt;, List&lt;T&gt;&gt; {

    public Supplier&lt;List&lt;T&gt;&gt; supplier() {
        return ArrayList::new;
    }

    public BiConsumer&lt;List&lt;T&gt;, T&gt; accumulator() {
        return Collection::add;
    }

    public BinaryOperator&lt;List&lt;T&gt;&gt; combiner() {
        return (list1, list2) -&gt; {list1.addAll(list2); return list1; };
    }

    public Function&lt;List&lt;T&gt;, List&lt;T&gt;&gt; finisher() {
        return Function.identity();
    }

    public Set&lt;Characteristics&gt; characteristics() {
        return Set.of(Characteristics.IDENTITY_FINISH);
    }
}

Collection&lt;String&gt; strings =
   List.of("one", "two", "three", "four", "five") ;

List&lt;String&gt; result = strings.stream().collect(new ToList&lt;&gt;());
IO.println("result = " + result);
```

این کد خروجی زیر را چاپ می‌کند.

```
result = [one, two, three, four, five]
```

پیاده‌سازی collector ای که مانند [`toSet()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collectors.html#toSet\(\)) کار می‌کند فقط دو تغییر نیاز دارد:

-   متد [`supplier()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collector.html#supplier\(\)) `HashSet::new` برمی‌گرداند.
-   متد [`characteristics()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collector.html#characteristics\(\)) [`Characteristics.UNORDERED`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collector.Characteristics.html#UNORDERED) به مجموعه‌ی برگردانده‌شده اضافه می‌کند.

## پیاده‌سازی Collectorjoining()

بازسازی پیاده‌سازی این collector جالب است چون فقط روی رشته‌ها عمل می‌کند و finisher آن تابع همانی نیست.

این collector رشته‌هایی را که پردازش می‌کند در نمونه‌ای از [`StringBuffer`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/StringBuffer.html) انباشته و سپس متد [`toString()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/StringBuffer.html#toString\(\)) را روی این accumulator فراخوانی می‌کند تا نتیجه‌ی نهایی تولید شود.

مجموعه‌ی ویژگی‌ها برای این collector خالی است: ترتیب حفظ می‌شود (پس ویژگی *UNORDERED* ندارد)، finisher تابع همانی نیست، و نمی‌تواند همزمان استفاده شود.

```java
class Joining implements Collector&lt;String, StringBuffer, String&gt; {

    public Supplier&lt;StringBuffer&gt; supplier() {
        return StringBuffer::new;
    }

    public BiConsumer&lt;StringBuffer, String&gt; accumulator() {
        return StringBuffer::append;
    }

    public BinaryOperator&lt;StringBuffer&gt; combiner() {
        return StringBuffer::append;
    }

    public Function&lt;StringBuffer, String&gt; finisher() {
        return Object::toString;
    }

    public Set&lt;Characteristics&gt; characteristics() {
        return Set.of();
    }
}

Collection&lt;String&gt; strings =
        List.of("one", "two", "three", "four", "five") ;

String result = strings.stream().collect(new Joining());
IO.println("result = " + result);
```

اجرای این کد نتیجه زیر را تولید می‌کند.

```
result = onetwothreefourfive
```

پشتیبانی از جداکننده، پیشوند و پسوند از [`StringJoiner`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/StringJoiner.html) به جای [`StringBuilder`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/StringBuilder.html) استفاده می‌کند که از این عناصر پشتیبانی می‌کند.
