---
title: "مجموعه‌ها"
section: "فریم‌ورک Collections"
document: "Java"
order: 6
---

# مجموعه‌ها

## آشنایی با رابطه‌ی Set

رابطه‌ی [`Set`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Set.html) هیچ متد جدیدی به رابطه‌ی [`Collection`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Collection.html) اضافه نمی‌کند. پیاده‌سازی اصلی [`Set`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Set.html) در Collections Framework کلاس [`HashSet`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/HashSet.html) است. از نظر داخلی، یک [`HashSet`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/HashSet.html) یک نمونه از [`HashMap`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/HashMap.html) (کلاسی که بعداً بررسی خواهد شد) را در خود جای داده و به‌عنوان نماینده‌ی [`HashSet`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/HashSet.html) عمل می‌کند.

همان‌طور که قبلاً دیدید، آنچه یک [`Set`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Set.html) به یک [`Collection`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Collection.html) اضافه می‌کند، **منع تکرار (no duplicates)** است. آنچه نسبت به رابطه‌ی [`List`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/List.html) از دست می‌دهید، این است که عناصر در ترتیب خاصی ذخیره نمی‌شوند. بعید است که عناصر را به همان ترتیبی که به Set اضافه کرده‌اید پیمایش کنید.

این موضوع را در مثال زیر ببینید:

```java
List<String> strings = List.of("one", "two", "three", "four", "five", "six");
Set<String> set = new HashSet<>();
set.addAll(strings);
set.forEach(IO::println);
```

خروجی این کد:

```
six
four
one
two
three
five
```

برخی پیاده‌سازی‌های [`Set`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Set.html) همیشه ترتیب ثابتی هنگام پیمایش ارائه می‌دهند، اما از آنجا که این تضمین شده نیست، کد شما نباید به آن وابسته باشد.

اگر می‌خواهید عناصر را در ترتیب مشخص و تکرارپذیر پیمایش کنید، از پیاده‌سازی [`LinkedHashSet`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/LinkedHashSet.html) استفاده کنید که ترکیبی از یک Set و یک لیست پیوندی داخلی است.

## extends کردن Set با SortedSet

اولین extension از [`Set`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Set.html) رابطه‌ی [`SortedSet`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/SortedSet.html) است. این رابطه عناصرش را بر اساس یک منطق مقایسه‌ای خاص مرتب نگه می‌دارد. Collections Framework یک پیاده‌سازی از [`SortedSet`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/SortedSet.html) ارائه می‌دهد: کلاس [`TreeSet`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/TreeSet.html).

[`TreeSet`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/TreeSet.html) پیاده‌سازی‌ای است که برای مقایسه‌ی اشیاء موجود نیاز به ابزار مقایسه دارد. می‌توانید هنگام ساخت یک [`TreeSet`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/TreeSet.html) یک [`Comparator`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Comparator.html) ارسال کنید، یا رابطه‌ی [`Comparable`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Comparable.html) را برای عناصری که در [`TreeSet`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/TreeSet.html) قرار می‌دهید پیاده‌سازی کنید. اگر هر دو را ارائه دهید، [`Comparator`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Comparator.html) اولویت دارد.

رابطه‌ی [`SortedSet`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/SortedSet.html) متدهای جدیدی به [`Set`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Set.html) اضافه می‌کند:

-   [`first()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/TreeSet.html#first\(\)) و [`last()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/TreeSet.html#last\(\)) به ترتیب کوچک‌ترین و بزرگ‌ترین عنصر مجموعه را برمی‌گردانند
-   [`headSet(toElement)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/TreeSet.html#headSet\(E\)) و [`tailSet(fromElement)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/TreeSet.html#tailSet\(E\)) زیرمجموعه‌هایی شامل عناصر کوچک‌تر از `toElement` یا بزرگ‌تر یا مساوی `fromElement` را برمی‌گردانند
-   [`subSet(fromElement, toElement)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/TreeSet.html#subSet\(E,E\)) زیرمجموعه‌ای از عناصر بین `fromElement` و `toElement` را برمی‌گرداند

مقادیر `toElement` و `fromElement` لزوماً عناصر مجموعه‌ی اصلی نیستند. اگر باشند، طبق قرارداد رایج، `toElement` در نتیجه لحاظ نمی‌شود ولی `fromElement` لحاظ می‌شود.

مثال زیر را در نظر بگیرید:

```java
SortedSet<String> strings = new TreeSet<>(Set.of("a", "b", "c", "d", "e", "f"));
SortedSet<String> subSet = strings.subSet("aa", "d");
IO.println("sub set = " + subSet);
```

خروجی این کد:

```
sub set = [b, c]
```

سه زیرمجموعه‌ای که این متدها برمی‌گردانند، *ویوهایی (views)* روی مجموعه‌ی اصلی هستند. کپی‌ای ساخته نمی‌شود. یعنی هر تغییری که روی این زیرمجموعه‌ها ایجاد کنید، در مجموعه‌ی اصلی منعکس می‌شود و بالعکس.

می‌توانید از طریق این زیرمجموعه‌ها عناصر را از مجموعه‌ی اصلی حذف یا اضافه کنید. اما یک نکته مهم وجود دارد: این سه زیرمجموعه مرزهایی که بر اساس آن‌ها ساخته شده‌اند را به خاطر می‌سپارند. برای حفظ سازگاری، اضافه کردن عنصری خارج از این مرزها از طریق زیرمجموعه غیرمجاز است. مثلاً اگر یک [`headSet`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/SortedSet.html#headSet\(E\)) بگیرید و سعی کنید عنصری بزرگ‌تر یا مساوی `toElement` اضافه کنید، خطای [`IllegalArgumentException`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/IllegalArgumentException.html) دریافت خواهید کرد.

## extends کردن SortedSet با NavigableSet

Java SE 6 توسعه‌ی [`SortedSet`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/SortedSet.html) را با اضافه کردن متدهای بیشتر معرفی کرد. کلاس [`TreeSet`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/TreeSet.html) به‌گونه‌ای بازطراحی شد که رابطه‌ی [`NavigableSet`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/NavigableSet.html) را هم پیاده‌سازی کند. بنابراین می‌توانید از همان کلاس برای هر دو رابطه استفاده کنید.

[`NavigableSet`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/NavigableSet.html) برخی متدها را overloaded می‌کند:

-   [`headSet()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/NavigableSet.html#headSet\(E,boolean\))، [`tailSet()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/NavigableSet.html#tailSet\(E,boolean\)) و [`subSet()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/NavigableSet.html#subSet\(E,boolean,E,boolean\)) می‌توانند یک آرگومان `boolean` اضافی برای مشخص کردن لحاظ شدن یا نشدن مرزها دریافت کنند.

متدهای جدید دیگری هم اضافه شده‌اند:

-   [`ceiling(element)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/NavigableSet.html#ceiling\(E\)) و [`floor(element)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/NavigableSet.html#floor\(E\)) به ترتیب کوچک‌ترین عنصر بزرگ‌تر یا مساوی، و بزرگ‌ترین عنصر کوچک‌تر یا مساوی `element` مورد نظر را برمی‌گردانند. اگر چنین عنصری وجود نداشته باشد، `null` برمی‌گردانند.
-   [`lower(element)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/NavigableSet.html#lower\(E\)) و [`higher(element)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/NavigableSet.html#higher\(E\)) به ترتیب بزرگ‌ترین عنصر کوچک‌تر، و کوچک‌ترین عنصر بزرگ‌تر از `element` مورد نظر را برمی‌گردانند. اگر چنین عنصری وجود نداشته باشد، `null` برمی‌گردانند.
-   [`pollFirst()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/NavigableSet.html#pollFirst\(\)) و [`pollLast()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/NavigableSet.html#pollLast\(\)) به ترتیب کوچک‌ترین و بزرگ‌ترین عنصر مجموعه را برمی‌گردانند و حذف می‌کنند.

علاوه بر این، [`NavigableSet`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/NavigableSet.html) پیمایش عناصر به ترتیب نزولی را هم ممکن می‌سازد. دو روش برای این کار وجود دارد:

-   فراخوانی [`descendingIterator()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/NavigableSet.html#descendingIterator\(\)): یک [`Iterator`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Iterator.html) معمولی برمی‌گرداند که مجموعه را به ترتیب نزولی پیمایش می‌کند.
-   فراخوانی [`descendingSet()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/NavigableSet.html#descendingSet\(\)): یک [`NavigableSet`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/NavigableSet.html) جدید برمی‌گرداند که ویویی روی همین مجموعه است و طوری رفتار می‌کند که گویی مجموعه‌ی اصلی به ترتیب معکوس مرتب شده است.

مثال زیر این موضوع را نشان می‌دهد:

```java
NavigableSet<String> sortedStrings = new TreeSet<>(Set.of("a", "b", "c", "d", "e", "f"));
IO.println("sorted strings = " + sortedStrings);
NavigableSet<String> reversedStrings = sortedStrings.descendingSet();
IO.println("reversed strings = " + reversedStrings);
```

خروجی این کد:

```
sorted strings = [a, b, c, d, e, f]
reversed strings = [f, e, d, c, b, a]
```
