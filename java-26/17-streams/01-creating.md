---
title: "ایجاد Stream"
section: "Stream"
document: "Java"
order: 1
---

# ایجاد Stream

## ایجاد یک Stream

تا الان در این آموزش، استریم‌های زیادی ساخته‌اید و همه‌ی آن‌ها با فراخوانی متد [`stream()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Collection.html#stream\(\)) از رابط [`Collection`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Collection.html) ایجاد شده‌اند. این متد بسیار راحت است: ایجاد استریم با این روش فقط به دو خط کد ساده نیاز دارد و می‌توانید از این استریم برای آزمایش تقریباً هر ویژگی از Stream API استفاده کنید.

همان‌طور که خواهید دید، راه‌های بسیار دیگری برای ایجاد استریم روی اشیاء مختلف وجود دارد. دانستن این راه‌ها به شما امکان می‌دهد از Stream API در بخش‌های مختلف برنامه‌ی خود استفاده کنید و کد خواناتر و قابل نگهداری‌تری بنویسید.

بیایید پیش از ورود به جزئیات هر کدام، مروری سریع بر روش‌هایی که در این آموزش خواهید دید داشته باشیم.

دسته اول از الگوها از متدهای factory رابط [`Stream`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html) استفاده می‌کنند. با آن‌ها می‌توانید استریم را از عناصر زیر بسازید:

-   یک آرگومان vararg؛
-   یک Supplier؛
-   یک UnaryOperator که عنصر بعدی را از عنصر قبلی تولید می‌کند؛
-   یک Builder.

حتی می‌توانید یک استریم خالی ایجاد کنید که در برخی شرایط می‌تواند مفید باشد.

دیدید که می‌توانید روی یک collection استریم بسازید. اگر فقط یک iterator و نه یک collection کامل دارید، الگوی مناسب شما وجود دارد: می‌توانید روی یک iterator استریم بسازید. اگر یک آرایه دارید، الگوی دیگری برای ساخت استریم از عناصر آرایه نیز وجود دارد.

اما این‌ها تنها گزینه‌ها نیستند. الگوهای بسیاری برای اشیاء شناخته‌شده‌ی JDK نیز اضافه شده‌اند. می‌توانید استریم را از عناصر زیر بسازید:

-   کاراکترهای یک رشته؛
-   خطوط یک فایل متنی؛
-   عناصر تولیدشده از جداسازی یک رشته‌ی کاراکتر با عبارت باقاعده؛
-   یک متغیر تصادفی که می‌تواند استریمی از اعداد تصادفی بسازد.

همچنین می‌توانید با الگوی Builder استریم بسازید.

## ایجاد Stream از یک Collection یا Iterator

می‌دانید که متد [`stream()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Collection.html#stream\(\)) در رابط [`Collection`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Collection.html) موجود است. این احتمالاً کلاسیک‌ترین روش ایجاد استریم است.

در برخی موارد ممکن است بخواهید روی محتوای یک map استریم بسازید. رابط [`Map`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html) متد `stream()` ندارد، بنابراین نمی‌توانید مستقیماً چنین استریمی ایجاد کنید. اما می‌توانید از طریق سه collection به محتوای map دسترسی پیدا کنید:

-   مجموعه کلیدها، با [`keySet()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html#keySet\(\))
-   مجموعه جفت‌های کلید-مقدار، با [`entrySet()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html#entrySet\(\))
-   مجموعه مقادیر، با [`values()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html#values\(\)).

الگوی صحیح این است که یکی از این collection ها را بگیرید و روی آن استریم بسازید.

Stream API الگویی برای ایجاد استریم از یک iterator ساده به شما می‌دهد. یک iterator شیء بسیار ساده‌ای برای ساختن است، بنابراین می‌تواند راه بسیار مناسبی برای ایجاد استریم روی یک منبع داده‌ی غیراستاندارد باشد. الگو به صورت زیر است.

```java
Iterator&lt;Integer&gt; iterator = new Iterator&lt;&gt;() {
    private int index = 0;
    public boolean hasNext() {
        return index &lt; 10;
    }
    public Integer next() {
        return index++;
    }
};

long estimateSize = 10L;
int characteristics = 0;
Spliterator&lt;Integer&gt; spliterator = Spliterators.spliterator(iterator, estimateSize, characteristics);

boolean parallel = false;
Stream&lt;Integer&gt; stream = StreamSupport.stream(spliterator, parallel);

List&lt;Integer&gt; ints = stream.toList();
IO.println("ints = " + ints);
```

اجرای کد قبلی نتیجه زیر را تولید می‌کند.

```
ints = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
```

این الگو چند عنصر جادویی دارد که بعداً در این آموزش پوشش داده می‌شوند. بیایید مروری سریع بر آن‌ها داشته باشیم.

`estimateSize` تعداد عناصری است که فکر می‌کنید این استریم مصرف خواهد کرد. مواردی وجود دارد که این اطلاعات به سادگی قابل دریافت است: مثلاً اگر روی یک آرایه یا collection استریم می‌سازید. اما مواردی هم هست که این اطلاعات نامعلوم است.

پارامتر `characteristics` بعداً در این آموزش پوشش داده می‌شود. برای بهینه‌سازی پردازش داده‌های شما استفاده می‌شود.

آرگومان `parallel` به API می‌گوید آیا استریمی که می‌خواهید بسازید یک استریم موازی است یا نه. استریم‌های موازی نیز بعداً پوشش داده می‌شوند.

## ایجاد یک Stream خالی

بیایید با ساده‌ترین الگو شروع کنیم: ایجاد یک استریم خالی. رابط [`Stream`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html) یک متد factory برای این کار دارد. می‌توانید به صورت زیر استفاده کنید.

```java
Stream&lt;String&gt; empty = Stream.empty();
List&lt;String&gt; strings = empty.toList();
IO.println("strings = " + strings);
```

اجرای این کد خروجی زیر را نشان می‌دهد.

```
strings = []
```

مواردی وجود دارد که ایجاد یک استریم خالی می‌تواند بسیار مفید باشد. در واقع، در [بخش قبلی این آموزش](../intermediate-operation/index.html#flatmap-and-mapmulti) یکی دیدید. الگویی که دیدید از استریم‌های خالی و flatmap برای حذف عناصر نامعتبر از یک استریم استفاده می‌کند. از Java SE 16 به بعد، این الگو با الگوی [`mapMulti()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#mapMulti\(java.util.function.BiConsumer\)) جایگزین شده است.

## ایجاد Stream از Vararg یا Array

این دو الگو بسیار شبیه به هم هستند. الگوی اول از متد factory [`of()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#of\(T...\)) در رابط [`Stream`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html) استفاده می‌کند. الگوی دوم از متد factory [`stream()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Arrays.html#stream\(int%5B%5D\)) کلاس [`Arrays`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Arrays.html) استفاده می‌کند. و در واقع، اگر کد [`Stream.of()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#of\(T...\)) را بررسی کنید، خواهید دید که [`Arrays.stream()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Arrays.html#stream\(int%5B%5D\)) را فراخوانی می‌کند.

الگوی اول به صورت زیر عمل می‌کند.

```java
Stream&lt;Integer&gt; intStream = Stream.of(1, 2, 3);
List&lt;Integer&gt; ints = intStream.toList();
IO.println("ints = " + ints);
```

اجرای این مثال اول خروجی زیر را به شما می‌دهد:

```
ints = [1, 2, 3]
```

و این دومی است.

```java
String[] stringArray = {"one", "two", "three"};
Stream&lt;String&gt; stringStream = Arrays.stream(stringArray);
List&lt;String&gt; strings = stringStream.collect(Collectors.toList());
IO.println("strings = " + strings);
```

اجرای این مثال دوم خروجی زیر را به شما می‌دهد:

```
strings = [one, two, three]
```

## ایجاد Stream از یک Supplier

در رابط [`Stream`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html) دو متد factory برای این کار وجود دارد.

متد اول [`generate()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#generate\(java.util.function.Supplier\)) است که یک supplier به عنوان آرگومان می‌گیرد. هر بار که عنصر جدیدی نیاز باشد، این supplier فراخوانی می‌شود.

می‌توانید چنین استریمی با کد زیر بسازید، اما این کار را نکنید!

```java
Stream&lt;String&gt; generated = Stream.generate(() -&gt; "+");
List&lt;String&gt; strings = generated.limit(5L).toList();
IO.println("strings = " + strings);
```

اجرای مثال قبلی نتیجه زیر را تولید می‌کند.

```
strings = [+, +, +, +, +]
```

اگر این کد را بدون `limit()` اجرا کنید، خواهید دید که هرگز متوقف نمی‌شود. اگر این کار را انجام دهید و صبور باشید، شاید یک [`OutOfMemoryError`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/OutOfMemoryError.html) ببینید. اگر نباشید، بهتر است برنامه را از طریق IDE خود متوقف کنید. این استریم عناصر تولید می‌کند و هرگز متوقف نمی‌شود. واقعاً یک استریم نامتناهی تولید می‌کند.

هنوز این نکته را پوشش نداده‌ایم، اما داشتن چنین استریم‌هایی کاملاً قانونی است! شاید بپرسید چه استفاده‌ای می‌توان از آن‌ها کرد؟ در واقع استفاده‌های زیادی دارد. برای استفاده از آن‌ها، باید در نقطه‌ای این استریم را قطع کنید و Stream API راه‌های مختلفی برای این کار به شما می‌دهد. اضافه کردن یک عملیات میانی `limit()` یکی از آن‌هاست، و راه‌های بیشتری در راه است.

متد [`limit()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#limit\(long\)) یک متد *short-circuiting* نامیده می‌شود: می‌تواند مصرف عناصر یک استریم را متوقف کند. شاید به یاد داشته باشید که در استریم داده‌ها یک عنصر در یک زمان پردازش می‌شوند: هر عنصر از تمام عملیات‌های تعریف‌شده در استریم شما عبور می‌کند، از اولین تا آخرین. به همین دلیل عملیات limit می‌تواند تولید عناصر بیشتر را متوقف کند.

## ایجاد Stream از UnaryOperator و Seed

استفاده از supplier عالی است اگر به تولید استریم‌های ثابت نیاز دارید. اگر به استریم نامتناهی با مقادیر متفاوت نیاز دارید، می‌توانید از الگوی [`iterate()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#iterate\(T,java.util.function.UnaryOperator\)) استفاده کنید.

این الگو با یک seed کار می‌کند، که اولین عنصر تولیدی است. سپس از یک [`UnaryOperator`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/UnaryOperator.html) برای تولید عنصر بعدی استریم با تبدیل عنصر قبلی استفاده می‌کند.

```java
Stream&lt;String&gt; iterated = Stream.iterate("+", s -&gt; s + "+");
iterated.limit(5L).forEach(IO::println);
```

نتیجه زیر را باید ببینید.

```
+
++
+++
++++
+++++
```

هنگام استفاده از این الگو، فراموش نکنید تعداد عناصر پردازش‌شده توسط استریم خود را محدود کنید.

از Java SE 9 به بعد، این الگو یک overload دارد که یک predicate به عنوان آرگومان می‌گیرد. متد [`iterate()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#iterate\(T,java.util.function.UnaryOperator\)) وقتی این predicate false شود، تولید عناصر را متوقف می‌کند. کد قبلی می‌تواند به صورت زیر از این الگو استفاده کند.

```java
Stream&lt;String&gt; iterated = Stream.iterate("+", s -&gt; s.length() &lt;= 5, s -&gt; s + "+");
iterated.forEach(IO::println);
```

اجرای این کد نتیجه‌ی مشابه مثال قبلی را به شما می‌دهد.

## ایجاد Stream از بازه‌ی اعداد

ایجاد یک بازه اعداد با الگوی قبلی آسان است. اما با استریم‌های تخصصی اعداد و متدهای factory [`range()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/IntStream.html#range\(int,int\)) آن‌ها حتی آسان‌تر است.

متد [`range()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/IntStream.html#range\(int,int\)) مقدار اولیه و حد بالای بازه را می‌گیرد، که حد بالا محاسبه نمی‌شود. می‌توانید حد بالا را با متد [`rangeClosed()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/IntStream.html#rangeClosed\(int,int\)) نیز شامل کنید. فراخوانی [`LongStream.range(0L, 10L)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/LongStream.html#range\(long,long\)) به سادگی استریمی از long های بین 0 تا 9 تولید می‌کند.

این متد [`range()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/IntStream.html#range\(int,int\)) همچنین می‌تواند برای تکرار روی عناصر یک آرایه استفاده شود. نحوه‌ی انجام آن به صورت زیر است.

```java
String[] letters = {"A", "B", "C", "D"};

List&lt;String&gt; listLetters =
    IntStream.range(0, 10)
             .mapToObj(index -&gt; letters[index % letters.length])
             .collect(Collectors.toList());
IO.println("listLetters = " + listLetters);
```

نتیجه به صورت زیر است.

```
listLetters = [A, B, C, D, A, B, C, D, A, B]
```

کارهای زیادی بر اساس این الگو می‌توانید انجام دهید. توجه داشته باشید که چون [`IntStream.range()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/IntStream.html#range\(int,int\)) یک [`IntStream`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/IntStream.html) ایجاد می‌کند، باید از متد [`mapToObj()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/IntStream.html#mapToObj\(java.util.function.IntFunction\)) برای نگاشت آن به استریمی از اشیاء استفاده کنید.

## ایجاد Stream از اعداد تصادفی

کلاس [`Random`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Random.html) برای ایجاد سری‌های تصادفی اعداد استفاده می‌شود. از Java SE 8 به بعد، چندین متد به این کلاس اضافه شده تا استریم‌هایی از اعداد تصادفی با انواع مختلف: `int`، `long` و `double` ایجاد کند.

می‌توانید یک نمونه از [`Random`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Random.html) با ارائه‌ی یک seed بسازید. این seed یک پارامتر `long` است. اعداد تصادفی به آن seed بستگی دارند. برای یک seed مشخص، همیشه توالی یکسانی از اعداد دریافت خواهید کرد. این می‌تواند در بسیاری از شرایط مفید باشد، از جمله نوشتن تست‌ها. در آن صورت می‌توانید روی توالی‌ای از اعداد که از پیش شناخته‌شده است تکیه کنید.

سه متد برای تولید چنین استریمی وجود دارد، همه در کلاس [`Random`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Random.html) تعریف شده‌اند: [`ints()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Random.html#ints\(\))، [`longs()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Random.html#longs\(\)) و [`doubles()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Random.html#doubles\(\)).

چندین overload برای همه‌ی این متدها موجود است که آرگومان‌های زیر را می‌پذیرند:

-   تعداد عناصری که این استریم تولید خواهد کرد؛
-   حد بالایی و پایینی اعداد تصادفی تولیدشده. توجه داشته باشید حد پایینی در بازه لحاظ شده و حد بالایی لحاظ نشده.

الگوی کد اول که 10 عدد صحیح تصادفی بین 1 تا 4 تولید می‌کند به صورت زیر است.

```java
Random random = new Random(314L);

List&lt;Integer&gt; randomInts = 
    random.ints(10, 1, 5)
          .boxed()
          .toList();
IO.println("randomInts = " + randomInts);
```

اگر از همان seed مثال استفاده کنید، خروجی کنسول شما به صورت زیر خواهد بود.

```
randomInts = [3, 3, 3, 2, 1, 2, 2, 3, 1, 3]
```

توجه کنید از متد [`boxed()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/IntStream.html#boxed\(\)) که در استریم تخصصی اعداد موجود است استفاده کردیم که به سادگی این استریم را به استریم معادل wrapper type نگاشت می‌کند. بنابراین [`IntStream`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/IntStream.html) توسط این متد به [`Stream<Integer>`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html) نگاشت می‌شود.

الگوی دوم که استریمی از boolean های تصادفی تولید می‌کند به صورت زیر است. هر عنصر آن استریم با احتمال 80% برابر true است.

```java
Random random = new Random(314L);

List&lt;Boolean&gt; booleans =
    random.doubles(1_000, 0d, 1d)
          .mapToObj(rand -&gt; rand &lt;= 0.8) // you can tune the probability here
          .toList();

// Let us count the number of true in this list
long numberOfTrue =
   booleans.stream()
           .filter(b -&gt; b)
           .count();
IO.println("Number of true = " + numberOfTrue);
```

اگر از همان seed استفاده کنید، نتیجه زیر را خواهید دید.

```
numberOfTrue = 773
```

می‌توانید این الگو را برای تولید هر نوع شیء با احتمال مورد نیاز خود تطبیق دهید. مثال دیگری که استریمی با حروف A، B، C و D تولید می‌کند به صورت زیر است. احتمال هر حرف به صورت زیر است:

-   50% A؛
-   30% B؛
-   10% C؛
-   10% D.

```java
Random random = new Random(314L);

List&lt;String&gt; letters =
    random.doubles(1_000, 0d, 1d)
          .mapToObj(rand -&gt;
                    rand &lt; 0.5 ? "A" : // 50% of A
                    rand &lt; 0.8 ? "B" : // 30% of B
                    rand &lt; 0.9 ? "C" : // 10% of C
                                 "D")  // 10% of D
          .toList();

Map&lt;String, Long&gt; map =
   letters.stream()
          .collect(Collectors.groupingBy(Function.identity(), Collectors.counting()));
map.forEach((letter, number) -&gt; IO.println(letter + " :: " + number));
```

با همان seed، نتیجه زیر را دریافت خواهید کرد.

```
A :: 470
B :: 303
C :: 117
D :: 110
```

ساختن نقشه با این [`groupingBy()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collectors.html#groupingBy\(java.util.function.Function,java.util.stream.Collector\)) ممکن است در این مرحله برای شما نامفهوم به نظر برسد. نگران نباشید؛ این الگو بعداً در این آموزش پوشش داده خواهد شد.

## ایجاد Stream از کاراکترهای یک String

کلاس [`String`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/String.html) در Java SE 8 متد [`chars()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/String.html#chars\(\)) را دریافت کرد. این متد یک [`IntStream`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/IntStream.html) برمی‌گرداند که کاراکترهای آن رشته را به شما می‌دهد.

هر کاراکتر به صورت یک code point، عدد صحیحی که شاید شما را به یاد کدهای ASCII بیندازد، داده می‌شود. در برخی موارد ممکن است بخواهید این عدد صحیح را به رشته‌ای تبدیل کنید که فقط همان کاراکتر را داشته باشد.

بسته به نسخه‌ی JDK که استفاده می‌کنید، دو الگو برای این کار دارید.

تا Java SE 10 می‌توانید از کد زیر استفاده کنید.

```java
String sentence = "Hello Duke";

List&lt;String&gt; letters =
    sentence.chars()
            .mapToObj(codePoint -&gt; (char)codePoint)
            .map(Object::toString)
            .toList();
IO.println("letters = " + letters);
```

اجرای کد قبلی نتیجه زیر را به شما می‌دهد.

```
letters = [H, e, l, l, o,  , D, u, k, e]
```

متد factory [`toString()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Character.html#toString\(int\)) در Java SE 11 به کلاس [`Character`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Character.html) اضافه شد که می‌توانید برای ساده‌تر کردن این کد از آن استفاده کنید.

```java
String sentence = "Hello Duke";

List&lt;String&gt; letters =
    sentence.chars()
            .mapToObj(Character::toString)
            .toList();
IO.println("letters = " + letters);
```

این کد خروجی مشابهی تولید می‌کند.

```
letters = [H, e, l, l, o,  , D, u, k, e]
```

## ایجاد Stream از خطوط یک فایل متنی

توانایی باز کردن یک استریم روی یک فایل متنی یک الگوی بسیار قدرتمند است.

API ورودی-خروجی جاوا الگویی برای خواندن یک خط از یک فایل متنی دارد: [`BufferedReader.readLine()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/io/BufferedReader.html#readLine\(\)). می‌توانید این متد را از داخل یک حلقه فراخوانی کنید و کل فایل متنی خود را خط‌به‌خط برای پردازش بخوانید.

توانایی پردازش این خطوط با Stream API کد خواناتر و قابل نگهداری‌تری به شما می‌دهد.

الگوهای متعددی برای ایجاد چنین استریمی وجود دارد.

اگر نیاز به بازسازی کد موجود بر اساس استفاده از یک buffered reader دارید، می‌توانید از متد [`lines()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/io/BufferedReader.html#lines\(\)) تعریف‌شده روی این شیء استفاده کنید. اگر کد جدیدی برای پردازش محتوای فایل متنی می‌نویسید، می‌توانید از متد factory [`Files.lines()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/nio/file/Files.html#lines\(java.nio.file.Path\)) استفاده کنید. این متد آخر یک [`Path`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/nio/file/Path.html) به عنوان آرگومان می‌گیرد و یک overload نیز دارد که یک [`Charset`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/nio/charset/Charset.html) می‌گیرد، در صورتی که فایلی که می‌خوانید با UTF-8 کدگذاری نشده باشد.

شاید بدانید که یک منبع فایل، مانند هر منبع I/O دیگری، وقتی دیگر به آن نیاز ندارید باید بسته شود. از آنجا که از این منبع فایل از طریق Stream API استفاده می‌کنید، شاید بپرسید چگونه این را مدیریت خواهید کرد.

خبر خوب این است که رابط [`Stream`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html) از رابط [`BaseStream`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/BaseStream.html) ارث‌بری می‌کند که خودش از رابط [`AutoCloseable`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/AutoCloseable.html) ارث‌بری می‌کند. استریم خودش یک منبع است که در صورت نیاز می‌توانید آن را ببندید. این واقعاً در تمام مثال‌های حافظه‌ای که دیدید لازم نبود، اما هنگام کار با منابع I/O اجباری می‌شود.

مثالی که تعداد هشدارها (warnings) را در یک فایل گزارش می‌شمارد به صورت زیر است. توجه داشته باشید به دلیل محدودیت‌های Playground، نمی‌توانید این کد را در مرورگر خود اجرا کنید. برای اجرای آن، باید کپی کنید، در IDE خود جایگذاری کنید و مسیر را متناسب با نصب محلی خود تنظیم کنید.

```java
Path log = Path.of("/tmp/debug.log"); // adjust to fit your installation
try (Stream&lt;String&gt; lines = Files.lines(log)) {
    long warnings = 
        lines.filter(line -&gt; line.contains("WARNING"))
             .count();
    IO.println("Number of warnings = " + warnings);
} catch (IOException e) {
   // do something with the exception
}
```

الگوی try-with-resources متد [`close()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/AutoCloseable.html#close\(\)) استریم شما را فراخوانی می‌کند، که به نوبه‌ی خود فایل متنی تحلیل‌شده را به درستی می‌بندد.

## ایجاد Stream از یک عبارت باقاعده

آخرین مثال از این مجموعه الگوها، متدی است که به کلاس [`Pattern`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/regex/Pattern.html) اضافه شده تا استریمی از عناصر تولیدشده از اعمال یک عبارت باقاعده روی یک رشته‌ی کاراکتر ایجاد کند.

فرض کنید نیاز دارید یک رشته را با یک جداکننده‌ی مشخص جدا کنید. دو الگو برای این کار دارید.

-   می‌توانید متد [`String.split()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/String.html#split\(java.lang.String\)) را فراخوانی کنید؛
-   یا از الگوی [`Pattern.compile().split()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/regex/Pattern.html#split\(java.lang.CharSequence\)) استفاده کنید.

هر دو الگو یک آرایه از رشته‌ها به شما می‌دهند، شامل عناصر نتیجه‌ی جداسازی.

الگوی ایجاد استریم از این آرایه را دیدید. بیایید این کد را بنویسیم.

```java
String sentence = "For there is good news yet to hear and fine things to be seen";

String[] elements = sentence.split(" ");
Stream&lt;String&gt; stream = Arrays.stream(elements);
IO.println("Words = " + stream.toList());
```

اجرای کد قبلی خروجی زیر را چاپ می‌کند.

```
Words = [For, there, is, good, news, yet, to, hear, and, fine, things, to, be, seen]
```

کلاس [`Pattern`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/regex/Pattern.html) همچنین متدی برای شما دارد. کاری که می‌توانید انجام دهید فراخوانی [`Pattern.compile().splitAsStream()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/regex/Pattern.html#splitAsStream\(java.lang.CharSequence\)) است. مثال کدی که می‌توانید با این متد بنویسید به صورت زیر است.

```java
String sentence = "For there is good news yet to hear and fine things to be seen";

Pattern pattern = Pattern.compile(" ");
Stream&lt;String&gt; stream = pattern.splitAsStream(sentence);
List&lt;String&gt; words = stream.toList();
IO.println("Words = " + words);
```

اجرای این کد نتیجه مشابهی تولید می‌کند.

```
Words = [For, there, is, good, news, yet, to, hear, and, fine, things, to, be, seen]
```

شاید بپرسید کدام الگو بهتر است. برای پاسخ به این سؤال، باید نگاه دقیقی به الگوی اول بیندازید. ابتدا یک آرایه برای ذخیره‌ی نتیجه‌ی جداسازی ایجاد می‌کنید، سپس روی این آرایه استریم می‌سازید.

در الگوی دوم هیچ آرایه‌ای ایجاد نمی‌شود، بنابراین overhead کمتری دارد.

قبلاً دیدید که برخی استریم‌ها می‌توانند از عملیات‌های *short-circuit* استفاده کنند (درباره‌ی این نکته بعداً بیشتر خواهیم دید). اگر چنین استریمی دارید، جداسازی کل رشته و ایجاد آرایه‌ی نتیجه می‌تواند overhead مهم اما بی‌فایده‌ای باشد. مشخص نیست پایپلاین استریم شما تمام عناصرش را برای تولید نتیجه مصرف کند.

حتی اگر استریم شما نیاز به مصرف تمام عناصر برای تولید نتیجه داشته باشد، ذخیره‌ی تمام این عناصر در یک آرایه همچنان overhead حافظه‌ای است که نیازی به پرداخت آن نیست.

بنابراین در هر دو مورد، استفاده از الگوی [`splitAsStream()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/regex/Pattern.html#splitAsStream\(java.lang.CharSequence\)) بهتر است. از نظر حافظه بهینه‌تر است و در برخی موارد از نظر CPU هم بهتر عمل می‌کند.

## ایجاد Stream با الگوی Builder

ایجاد استریم با این الگو یک فرآیند دو مرحله‌ای است. ابتدا عناصری که استریم مصرف خواهد کرد را به builder اضافه می‌کنید. سپس استریم را از این builder می‌سازید. وقتی builder شما برای ایجاد استریم استفاده شد، نمی‌توانید عناصر بیشتری به آن اضافه کنید و نه می‌توانید دوباره از آن برای ساختن استریم دیگری استفاده کنید. اگر این کار را انجام دهید، یک [`IllegalStateException`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/IllegalStateException.html) دریافت خواهید کرد.

الگو به صورت زیر است.

```java
Stream.Builder&lt;String&gt; builder = Stream.&lt;String&gt;builder();
builder.add("one")
       .add("two")
       .add("three")
       .add("four");
Stream&lt;String&gt; stream = builder.build();

List&lt;String&gt; list = stream.toList();
IO.println("list = " + list);
```

اجرای این کد خروجی زیر را چاپ می‌کند.

```
list = [one, two, three, four]
```

## ایجاد Stream روی یک منبع HTTP

آخرین الگویی که در این آموزش پوشش می‌دهیم درباره‌ی تحلیل بدنه‌ی یک پاسخ HTTP است. دیدید که می‌توانید روی خطوط یک فایل متنی استریم بسازید، همین کار را می‌توانید روی بدنه‌ی یک پاسخ HTTP انجام دهید. این الگو توسط HTTP Client API که به JDK 11 اضافه شده ارائه می‌شود.

نحوه‌ی کار به صورت زیر است. از آن روی متنی که به صورت آنلاین در دسترس است استفاده خواهیم کرد: *The Tale of Two Cities* اثر Charles Dickens که توسط پروژه‌ی Gutenberg در اینجا در دسترس است: [https://www.gutenberg.org/files/98/98-0.txt](https://www.gutenberg.org/files/98/98-0.txt)

ابتدای فایل متنی اطلاعاتی درباره‌ی خود متن به شما می‌دهد. کتاب از خطی که شامل «A TALE OF TWO CITIES» است شروع می‌شود. انتهای فایل مجوزی است که این فایل تحت آن توزیع شده.

فقط به متن کتاب نیاز داریم و می‌خواهیم header و footer این فایل توزیعی را حذف کنیم. توجه داشته باشید نمی‌توانید این کد را در مرورگر خود اجرا کنید. باید کپی کنید و در IDE خود جایگذاری کنید.

```java
// The URI of the file
URI uri = URI.create("https://www.gutenberg.org/files/98/98-0.txt");

// The code to open create an HTTP request
try (HttpClient client = HttpClient.newHttpClient();) {
     HttpRequest request = HttpRequest.newBuilder(uri).build();

    // The sending of the request
    HttpResponse&lt;Stream&lt;String&gt;&gt; response = client.send(request, HttpResponse.BodyHandlers.ofLines());
    List&lt;String&gt; lines;
    try (Stream&lt;String&gt; stream = response.body()) {
        lines = stream
              .dropWhile(line -&gt; !line.equals("A TALE OF TWO CITIES"))
              .takeWhile(line -&gt; !line.equals("*** END OF THE PROJECT GUTENBERG EBOOK A TALE OF TWO CITIES ***"))
              .toList();
    }
    IO.println("# lines = " + lines.size());
} catch (IOException | InterruptedException _) {
    IO.println("You need to handle this exception properly.");
}
```

اجرای این کد خروجی زیر را چاپ می‌کند.

```
# lines = 15902
```

استریم توسط body handler ایجاد می‌شود که به عنوان آرگومان متد [`send()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.net.http/java/net/http/HttpClient.html#send\(java.net.http.HttpRequest,java.net.http.HttpResponse.BodyHandler\)) ارائه می‌دهید. HTTP Client API چندین body handler به شما می‌دهد. آنچه برای مصرف بدنه به صورت استریم نیاز دارید، آنی است که توسط متد factory [`HttpResponse.BodyHandlers.ofLines()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.net.http/java/net/http/HttpResponse.BodyHandlers.html#ofLines\(\)) ایجاد می‌شود. این روش مصرف بدنه پاسخ بسیار از نظر حافظه کارآمد است. اگر استریم خود را به دقت بنویسید، بدنه پاسخ هرگز در حافظه ذخیره نمی‌شود.

تصمیم گرفتیم تمام خطوط متن را در یک لیست قرار دهیم، اما بسته به پردازشی که نیاز دارید روی این داده انجام دهید، لزوماً نیازی به این کار ندارید. در واقع، در اکثر موارد احتمالاً ذخیره‌ی این داده در حافظه ایده‌ی بدی است.
