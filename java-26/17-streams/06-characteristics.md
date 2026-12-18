---
title: "ویژگی‌ها"
section: "Stream"
document: "Java"
order: 6
---

# ویژگی‌ها

## ویژگی‌های یک Stream

Stream API بر پایه‌ی شیء خاصی به نام [`Spliterator`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Spliterator.html) استوار است. نام این رابط از این واقعیت آمده که نقش spliterator در Stream API شبیه نقش iterator در Collection API است. علاوه بر آن، چون Stream API پردازش موازی را پشتیبانی می‌کند، شیء spliterator همچنین کنترل می‌کند استریم چگونه عناصر خود را بین CPU های مختلفی که موازی‌سازی را مدیریت می‌کنند تقسیم می‌کند. نام آن ترکیبی از *split* و *iterator* است.

پوشش جزئی این شیء spliterator خارج از محدوده‌ی این آموزش است. آنچه باید بدانید این است که این شیء spliterator **ویژگی‌های** (characteristics) یک استریم را حمل می‌کند. این ویژگی‌ها چیزی نیست که زیاد از آن‌ها استفاده کنید، اما دانستن اینکه چه هستند در برخی موارد به نوشتن پایپلاین‌های بهتر و کارآمدتر کمک می‌کند.

ویژگی‌های یک استریم به شرح زیر هستند:

| Characteristic | Comment |
| --- | --- |
| [*ORDERED*](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Spliterator.html#ORDERED) | ترتیب پردازش عناصر استریم مهم است. |
| [*DISTINCT*](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Spliterator.html#DISTINCT) | تکراری در عناصر پردازش‌شده توسط آن استریم وجود ندارد. |
| [*NONNULL*](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Spliterator.html#NONNULL) | هیچ عنصر null در آن استریم وجود ندارد. |
| [*SORTED*](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Spliterator.html#SORTED) | عناصر آن استریم مرتب شده‌اند. |
| [*SIZED*](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Spliterator.html#SIZED) | تعداد عناصری که این استریم پردازش می‌کند مشخص است. |
| [*SUBSIZED*](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Spliterator.html#SUBSIZED) | تجزیه‌ی این استریم دو استریم [*SIZED*](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Spliterator.html#SIZED) تولید می‌کند. |

دو ویژگی دیگر، [*IMMUTABLE*](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Spliterator.html#IMMUTABLE) و [*CONCURRENT*](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Spliterator.html#CONCURRENT)، در این آموزش پوشش داده نمی‌شوند.

هر استریم تمام این ویژگی‌ها را هنگام ایجاد فعال یا غیرفعال دارد.

به یاد داشته باشید استریم به دو روش قابل ایجاد است:

1.  می‌توانید استریمی از یک منبع داده ایجاد کنید و ما الگوهای مختلف متعددی را پوشش دادیم.
2.  هر بار که یک عملیات میانی روی استریم موجود فراخوانی می‌کنید، استریم جدیدی ایجاد می‌کنید.

ویژگی‌های یک استریم مشخص به منبعی که از آن ایجاد شده بستگی دارد، یا به ویژگی‌های استریمی که با آن ایجاد شده و نوع عملیاتی که آن را ایجاد کرده. اگر استریم شما با یک منبع ایجاد شده، ویژگی‌هایش به آن منبع بستگی دارد و اگر آن را با استریم دیگری ایجاد کرده‌اید، به آن استریم دیگر و نوع عملیاتی که استفاده می‌کنید بستگی دارد.

هر ویژگی در بیت خاصی از کلمه‌ای که توسط spliterator حمل می‌شود ذخیره می‌شود. این کلمه توسط متد [Spliterator.characteristics()](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Spliterator.html#characteristics\(\)) برگردانده می‌شود. پس برای بررسی اینکه آیا استریم ویژگی مشخصی دارد یا نه، باید بررسی کنید آیا بیت مربوطه 0 است یا 1.

خوشبختانه، نیازی به انجام دستی این کار نیست چون رابط [`Spliterator`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Spliterator.html) متد [`Spliterator.hasCharacteristics()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Spliterator.html#hasCharacteristics\(int\)) را به شما می‌دهد که یک ویژگی به عنوان پارامتر می‌گیرد.

مثال زیر predicate ای است که می‌تواند ویژگی `ORDERED` یک استریم را بررسی کند:

```java
Predicate<Stream<?>> isOrdered =
    stream -> 
        ((stream.spliterator().characteristics() & Spliterator.ORDERED) != 0);

Stream<Integer> stream = List.of(1, 2, 3).stream();

boolean ordered  = isOrdered.test(stream);
IO.println("ordered = " + ordered);
```

و این یکی همان کار را با فراخوانی متد [`Spliterator.hasCharacteristics()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Spliterator.html#hasCharacteristics\(int\)) انجام می‌دهد.

```java
Predicate<Stream<?>> isOrdered =
    stream -> 
        ((stream.spliterator().hasCharacteristics(Spliterator.ORDERED)));

Stream<Integer> stream = List.of(1, 2, 3).stream();

boolean ordered  = isOrdered.test(stream);
IO.println("ordered = " + ordered);
```

اجرای کد قبلی خروجی یکسانی چاپ می‌کند.

```
ordered = true
```

اگر `List` را با `Set` در مثال‌های قبلی جایگزین کنید، می‌بینید که ویژگی `ORDERED` دیگر وجود ندارد.

بیایید هر ویژگی را با جزئیات بیشتر معرفی کنیم.

## استریم‌های مرتب (Ordered Streams)

استریم‌های [*ORDERED*](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Spliterator.html#ORDERED) از منابع مرتب داده ایجاد می‌شوند. اولین مثالی که به ذهن می‌رسد هر نمونه‌ای از رابط [`List`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/List.html) است. موارد دیگری هم هست: [`Files.lines(path)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/nio/file/Files.html#lines\(java.nio.file.Path\)) و [`Pattern.splitAsStream(string)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/regex/Pattern.html#splitAsStream\(java.lang.CharSequence\)) نیز استریم‌های *ORDERED* تولید می‌کنند.

حفظ ترتیب عناصر یک استریم می‌تواند برای استریم‌های موازی overhead ایجاد کند. اگر به این ویژگی نیاز ندارید، می‌توانید آن را با فراخوانی متد میانی [`unordered()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/BaseStream.html#unordered\(\)) روی استریم موجود حذف کنید. این استریم جدیدی بدون آن ویژگی برمی‌گرداند. چرا می‌خواهید این کار را انجام دهید؟ حفظ استریم *ORDERED* می‌تواند در برخی موارد پرهزینه باشد، مثلاً هنگام استفاده از استریم‌های موازی.

## استریم‌های مرتب‌شده (Sorted Streams)

استریم [*SORTED*](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Spliterator.html#SORTED) استریمی است که مرتب شده. این استریم می‌تواند از منبعی مرتب مانند نمونه‌ی [`TreeSet`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/TreeSet.html) ایجاد شده یا با فراخوانی متد [`sorted()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#sorted\(\)). دانستن اینکه استریم قبلاً مرتب شده می‌تواند توسط پیاده‌سازی استریم استفاده شود تا از مرتب‌سازی دوباره‌ی استریمی که قبلاً مرتب شده جلوگیری کند.

عملیات‌های میانی وجود دارند که ویژگی *SORTED* را پاک می‌کنند. mapping یا flatmapping استریم *SORTED* این ویژگی را از استریم نتیجه حذف می‌کند.

```java
Predicate<Stream<?>> isSorted =
        stream -> ((stream.spliterator().characteristics() & Spliterator.SORTED) != 0) ;

List<String> strings = List.of("one", "two", "two", "three", "four", "five");
IO.println("Is strings sorted? " + isSorted.test(strings.stream()));

Stream<String> sortedStrings = strings.stream().sorted();
IO.println("Is sortedStrings sorted? " + isSorted.test(sortedStrings));

Stream<String> filtered = strings.stream().sorted().filter(s -> s.length() < 5);
IO.println("Is filtered sorted? " + isSorted.test(filtered));

Stream<Integer> lengths = strings.stream().sorted().filter(s -> s.length() < 5).map(String::length);
IO.println("Is lengths sorted? " + isSorted.test(lengths));
```

اجرای کد قبلی خروجی زیر را چاپ می‌کند.

```
Is strings sorted? false
Is sortedStrings sorted? true
Is filtered sorted? true
Is lengths sorted? false
```

## استریم‌های بدون تکرار (Distinct Streams)

استریم [*DISTINCT*](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Spliterator.html#DISTINCT) استریمی است که تکراری در عناصر پردازش‌شده‌اش ندارد. این ویژگی هنگام ساختن استریم از [`HashSet`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/HashSet.html) یا با فراخوانی [`distinct()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#distinct\(\)) به دست می‌آید.

ویژگی *DISTINCT* هنگام فیلتر کردن حفظ می‌شود اما هنگام mapping یا flatmapping از بین می‌رود.

```java
Predicate<Stream<?>> isDistinct =
        stream -> ((stream.spliterator().characteristics() & Spliterator.DISTINCT) != 0) ;

List<String> strings = List.of("one", "two", "two", "three", "four", "five");
IO.println("Is strings distinct? " + isDistinct.test(strings.stream()));

Stream<String> distinct = strings.stream().distinct();
IO.println("Is distinct distinct? " + isDistinct.test(distinct));

Stream<String> filtered = strings.stream().distinct().filter(s -> s.length() < 5);
IO.println("Is filtered distinct? " + isDistinct.test(filtered));

Stream<Integer> lengths = strings.stream().distinct().filter(s -> s.length() < 5).map(String::length);
IO.println("Is lengths distinct? " + isDistinct.test(lengths));
```

اجرای کد قبلی خروجی زیر را چاپ می‌کند.

```
Is strings distinct? false
Is distinct distinct? true
Is filtered distinct? true
Is lengths distinct? false
```

-   `strings.stream()` *DISTINCT* نیست چون از نمونه‌ی [`List`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/List.html) ساخته شده.
-   `strings.stream().distinct()` *DISTINCT* است چون این استریم با فراخوانی متد میانی [`distinct()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#distinct\(\)) ایجاد شده.
-   `filtered` همچنان *DISTINCT* است: حذف عناصر از استریم نمی‌تواند تکرار ایجاد کند.
-   `length` نگاشت شده، پس ویژگی *DISTINCT* از بین رفته.

## استریم‌های بدون null (Non-Null Streams)

استریم [*NONNULL*](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Spliterator.html#NONNULL) استریمی است که مقدار null ندارد. ساختارهایی از Collection Framework وجود دارند که مقدار null نمی‌پذیرند، از جمله [`ArrayDeque`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/ArrayDeque.html) و ساختارهای همزمان مثل [`ArrayBlockingQueue`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/concurrent/ArrayBlockingQueue.html)، [`ConcurrentSkipListSet`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/concurrent/ConcurrentSkipListSet.html)، و مجموعه‌ی همزمانی که با فراخوانی [`ConcurrentHashMap.newKeySet()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/concurrent/ConcurrentHashMap.html#newKeySet\(\)) برگردانده می‌شود. استریم‌های ساخته‌شده با [`Files.lines(path)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/nio/file/Files.html#lines\(java.nio.file.Path\)) و [`Pattern.splitAsStream(line)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/regex/Pattern.html#splitAsStream\(java.lang.CharSequence\)) نیز استریم‌های *NONNULL* هستند.

فیلتر کردن یا مرتب‌سازی یک استریم *NONNULL* استریم *NONNULL* برمی‌گرداند. فراخوانی [`distinct()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#distinct\(\)) روی استریم *NONNULL* نیز استریم *NONNULL* برمی‌گرداند. اما mapping یا flatmapping استریم *NONNULL* استریمی بدون این ویژگی برمی‌گرداند.

## استریم‌های Sized و Subsized

### استریم‌های Sized

این ویژگی آخر هنگام استفاده از استریم‌های موازی بسیار مهم است.

استریم *SIZED* استریمی است که می‌داند چند عنصر پردازش خواهد کرد. استریم ساخته‌شده از هر نمونه‌ای از [`Collection`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Collection.html) چنین استریمی است چون رابط [`Collection`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Collection.html) متد [`size()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Collection.html#size\(\)) دارد.

از طرف دیگر، مواردی وجود دارد که می‌دانید استریم شما تعداد محدودی عنصر پردازش خواهد کرد، اما این تعداد را نمی‌توانید مگر خود استریم را پردازش کنید بشناسید.

این مورد استریم‌های ساخته‌شده با الگوی [`Files.lines(path)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/nio/file/Files.html#lines\(java.nio.file.Path\)) است. می‌توانید اندازه‌ی فایل متنی را به بایت بدست آورید، اما این اطلاعات به شما نمی‌گوید این فایل متنی چند خط دارد. برای بدست آوردن این اطلاعات باید فایل را تحلیل کنید.

همین مورد برای الگوی [`Pattern.splitAsStream(line)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/regex/Pattern.html#splitAsStream\(java.lang.CharSequence\)) نیز صادق است.

### استریم‌های Subsized

ویژگی *SUBSIZED* مربوط به نحوه‌ی تجزیه‌ی استریم هنگام محاسبه‌ی موازی است. به زبان ساده، مکانیزم موازی‌سازی استریم را به دو بخش تقسیم و محاسبه را بین هسته‌های مختلف موجود توزیع می‌کند. این تجزیه توسط نمونه‌ی [`Spliterator`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Spliterator.html) که استریم استفاده می‌کند پیاده‌سازی می‌شود. این پیاده‌سازی به منبع داده‌ای که استفاده می‌کنید بستگی دارد.

فرض کنید نیاز دارید استریمی روی [`ArrayList`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/ArrayList.html) باز کنید. تمام داده‌های این لیست در آرایه‌ی داخلی نمونه‌ی [`ArrayList`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/ArrayList.html) شما نگهداری می‌شود. شاید به یاد داشته باشید آرایه‌ی داخلی شیء [`ArrayList`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/ArrayList.html) آرایه‌ای متراکم است چون وقتی عنصری از این آرایه حذف می‌شود تمام عناصر بعدی یک سلول به چپ حرکت می‌کنند تا حفره‌ای باقی نماند.

این تجزیه‌ی [`ArrayList`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/ArrayList.html) را ساده می‌کند. برای تجزیه‌ی نمونه‌ای از [`ArrayList`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/ArrayList.html)، فقط کافی است این آرایه‌ی داخلی را به دو بخش با تعداد عناصر یکسان تقسیم کنید. این استریم ساخته‌شده روی نمونه‌ای از [`ArrayList`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/ArrayList.html) را *SUBSIZED* می‌کند.

اکنون فرض کنید نیاز دارید استریمی روی نمونه‌ای از [`HashSet`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/HashSet.html) باز کنید. [`HashSet`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/HashSet.html) عناصرش را در آرایه‌ای ذخیره می‌کند، اما این آرایه متفاوت از [`ArrayList`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/ArrayList.html) استفاده می‌شود. در واقع، بیش از یک عنصر می‌تواند در سلون مشخصی از این آرایه ذخیره شود. تجزیه‌ی این آرایه بدون شمردن عناصر ممکن نیست. به همین دلیل استریم ساخته‌شده روی نمونه‌ای از [`HashSet`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/HashSet.html) *SIZED* است اما *SUBSIZED* نیست.

تبدیل یک استریم می‌تواند ویژگی‌های *SIZED* و *SUBSIZED* استریم برگردانده‌شده را تغییر دهد.

-   mapping و مرتب‌سازی استریم ویژگی‌های *SIZED* و *SUBSIZED* را حفظ می‌کند.
-   flatmapping، فیلتر و فراخوانی [`distinct()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#distinct\(\)) این ویژگی‌ها را پاک می‌کند.

برای محاسبات موازی، داشتن استریم‌های *SIZED* و *SUBSIZED* **همیشه بهتر است**.

### مثال‌هایی از استریم‌های Sized و Subsized

```java
Predicate<Stream<?>> isNonNull =
        stream -> ((stream.spliterator().characteristics() & Spliterator.NONNULL) != 0);

Map<Integer, String> hashMap = new HashMap<>();

Collection<String> values = hashMap.values();
IO.println("Values from hash map is non null? "  + isNonNull.test(values.stream()));

Collection<String> queue = new ArrayDeque<String>();
IO.println("ArrayDeque is non null? "  + isNonNull.test(queue.stream()));
```

اجرای کد قبلی خروجی زیر را چاپ می‌کند.

```
Array list is sized? true
Array list is subsized? true
```

```java
Predicate<Stream<?>> isSized =
        stream -> ((stream.spliterator().characteristics() & Spliterator.SIZED) != 0);
Predicate<Stream<?>> isSubSized =
        stream -> ((stream.spliterator().characteristics() & Spliterator.SUBSIZED) != 0);

List<String> strings = new ArrayList<>();

IO.println("Array list is sized? " + isSized.test(strings.stream()));
IO.println("Array list is subsized? " + isSubSized.test(strings.stream()));
```

اجرای کد قبلی خروجی زیر را چاپ می‌کند.

```
Hash set is sized? true
Hash set is subsized? false
```

```java
Predicate<Stream<?>> isSized =
        stream -> ((stream.spliterator().characteristics() & Spliterator.SIZED) != 0);
Predicate<Stream<?>> isSubSized =
        stream -> ((stream.spliterator().characteristics() & Spliterator.SUBSIZED) != 0);

Set<String> strings = new HashSet<>();
IO.println("Hash set is sized? " + isSized.test(strings.stream()));
IO.println("Hash set is subsized? " + isSubSized.test(strings.stream()));
```

اجرای کد قبلی خروجی زیر را چاپ می‌کند.

```
Pattern split as stream is sized? false
Pattern split as stream is subsized? false
```

```java
Predicate<Stream<?>> isSized =
        stream -> ((stream.spliterator().characteristics() & Spliterator.SIZED) != 0);
Predicate<Stream<?>> isSubSized =
        stream -> ((stream.spliterator().characteristics() & Spliterator.SUBSIZED) != 0);

IO.println("Pattern split as stream is sized? " + 
                   isSized.test(Pattern.compile(" ").splitAsStream("Hello duke!")));
IO.println("Pattern split as stream is subsized? " + 
                   isSubSized.test(Pattern.compile(" ").splitAsStream("Hello duke!")));
```

اجرای کد قبلی خروجی زیر را چاپ می‌کند.

```
Pattern split as stream is sized? false
Pattern split as stream is subsized? false
```
