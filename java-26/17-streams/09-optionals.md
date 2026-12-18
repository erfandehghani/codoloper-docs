---
title: "Optional"
section: "Stream"
document: "Java"
order: 9
---

# Optional

## پشتیبانی متدهایی که همیشه نمی‌توانند نتیجه تولید کنند

قبلاً چندین استفاده از کلاس [`Optional`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Optional.html) را پوشش داده‌ایم، به خصوص در مورد فراخوانی یک عملیات پایانی روی استریمی که عنصر همانی ندارد. این مورد آسان نیست چون نمی‌توانید هیچ مقداری برگردانید، از جمله 0، و بازگرداندن `null` باعث می‌شود کد شما مجبور به مدیریت مقادیر `null` در جاهایی شود که نمی‌خواهید.

توانایی استفاده از کلاس [`Optional`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Optional.html) برای مواردی که نمی‌توانید مقداری تولید کنید، فرصت‌های زیادی برای الگوهای بهتر، به خصوص مدیریت بهتر خطاها فراهم می‌کند. این دلیل اصلی استفاده از شیءهای Optional است: آن‌ها نشان می‌دهند یک متد ممکن است در شرایط خاصی نتیجه تولید نکند. ذخیره‌ی نمونه‌ای از [`Optional`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Optional.html) در فیلد، لیست، نقشه یا ارسال آن به عنوان آرگومان متد آنچه Optional برای آن ساخته شده نیست.

به زبان ساده، [`Optional<T>`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Optional.html) کلاسی wrapper است که می‌تواند یک مرجع: [`Optional<T>`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Optional.html) یا یک مقدار: [`OptionalInt`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/OptionalInt.html)، [`OptionalLong`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/OptionalLong.html) و [`OptionalDouble`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/OptionalDouble.html) دربر بگیرد. تفاوت با wrapper type های کلاسیک: [`Integer`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Integer.html)، [`Long`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Long.html)، [`Double`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Double.html) و غیره این است که شیء optional می‌تواند **خالی** باشد. چنین نمونه‌ای هیچ چیزی دربر نمی‌گیرد.

## ایجاد شیءهای Optional

کلاس [`Optional`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Optional.html) کلاسی final با سازنده‌ی private است. پس تنها راه ایجاد نمونه‌ی آن فراخوانی یکی از متدهای factory است. سه مورد وجود دارد.

1.  می‌توانید یک Optional خالی با فراخوانی [`Optional.empty()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Optional.html#empty\(\)) ایجاد کنید.
2.  می‌توانید یک عنصر غیرnull را با فراخوانی [`Optional.of()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Optional.html#of\(T\)) دربر بگیرید. ارسال مرجع null به این متد مجاز نیست. در آن صورت [`NullPointerException`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/NullPointerException.html) دریافت خواهید کرد.
3.  می‌توانید هر عنصری را با فراخوانی [`Optional.ofNullable()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Optional.html#ofNullable\(T\)) دربر بگیرید. می‌توانید مرجع null به این متد بدهید. در آن صورت، Optional خالی دریافت خواهید کرد.

این‌ها تنها راه‌های ایجاد نمونه‌ی این کلاس هستند. همان‌طور که می‌بینید، نمی‌توانید مرجع null را با یک شیء optional دربر بگیرید. نتیجه این است که باز کردن یک Optional غیرخالی **همیشه** مرجع غیرnull برمی‌گرداند.

## باز کردن یک شیء Optional

روش‌های متعددی برای استفاده از یک optional و دسترسی به عنصر دربرگرفته‌شده وجود دارد.

> باز کردن یک optional برای دریافت محتوای آن باید با احتیاط انجام شود چون اگر optional خالی باشد [`NoSuchElementException`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/NoSuchElementException.html) ایجاد می‌کند. مگر اینکه مطمئن باشید در optional شما عنصری وجود دارد، باید این عملیات را با ابتدا آزمایش کردن محافظت کنید.

دو متد برای بررسی خالی بودن Optional وجود دارد:

-   [`isPresent()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Optional.html#isPresent\(\))
-   [`isEmpty()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Optional.html#isEmpty\(\))، اضافه‌شده در Java SE 11.

برای باز کردن Optional:

-   [`get()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Optional.html#get\(\)): **deprecated** شده چون شبیه *getter* به نظر می‌رسد اما می‌تواند [`NoSuchElementException`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/NoSuchElementException.html) ایجاد کند.
-   [`orElseThrow()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Optional.html#orElseThrow\(\)): **الگوی ترجیحی** از Java SE 10.
-   [`orElseThrow(Supplier exceptionSupplier)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Optional.html#orElseThrow\(java.util.function.Supplier\)): همان کار قبلی با exception سفارشی.

همچنین می‌توانید سعی کنید محتوای یک شیء optional را بدست آورید و شیئی ارائه دهید که در صورت خالی بودن optional برگردانده شود:

-   [`orElse(T returnedObject)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Optional.html#orElse\(T\)).
-   [`orElseGet(Supplier<T> supplier)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Optional.html#orElseGet\(java.util.function.Supplier\)): supplier فقط در صورت نیاز فراخوانی می‌شود.

در نهایت، می‌توانید اگر این optional خالی است یک optional دیگر ایجاد کنید:

-   [`or(Supplier<Optional> supplier)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Optional.html#or\(java.util.function.Supplier\)).

## پردازش یک شیء Optional

کلاس [`Optional`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Optional.html) الگوهایی ارائه می‌دهد تا پردازش شیءهای optional خود را با پردازش stream یکپارچه کنید. متدهایی دارد که مستقیماً معادل متدهای Stream API هستند: [`map()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Optional.html#map\(java.util.function.Function\))، [`filter()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Optional.html#filter\(java.util.function.Predicate\)) و [`flatMap()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Optional.html#flatMap\(java.util.function.Function\)).

این متدها Optional ای برمی‌گردانند با این قرارداد:

1.  اگر Optional ای که از آن فراخوانی شده خالی باشد، Optional خالی برمی‌گردانند.
2.  اگر خالی نباشد، آرگومان، تابع یا predicate روی محتوای آن اعمال می‌شود و نتیجه در Optional دیگری پیچیده شده و توسط این متد برگردانده می‌شود.

فرض کنید لیستی از نمونه‌های `Customer` با ویژگی `id` دارید. باید نام مشتری با شناسه‌ی مشخص را پیدا کنید.

```java
record Customer(int id, String name) {}

List<Customer> customers = List.of(
   new Customer(1, "Mary"),
   new Customer(2, "James"),
   new Customer(3, "Patricia"),
   new Customer(4, "Michael")
);

int id = 2;
String name =  
   customers.stream()
            .filter(customer->customer.id() == id)
            .findFirst()
            .map(Customer::name)
            .orElse("UNKNOWN");
IO.println("Name of customer with id " + id + ": " + name);
```

```
Name of customer with id 2: James
```

### یافتن دو نویسنده‌ای که بیشترین همکاری را داشته‌اند

فرض کنید مجموعه‌ای از مقالات دارید که باید پردازش کنید. یک مقاله عنوان، سال شروع و لیستی از نویسندگان دارد. نویسنده نام دارد.

باید بدانید کدام نویسندگان بیشترین مقالات را با هم نوشته‌اند.

ایده‌ی اول شما می‌تواند ساختن استریمی از جفت نویسندگان برای یک مقاله‌ی مشخص باشد. در واقع حاصل‌ضرب دکارتی مجموعه‌ی نویسندگان یک مقاله‌ی مشخص است. اما به تمام جفت‌ها نیاز ندارید.

بیایید دو record برای این مدل بنویسیم.

```java
record Author(String name) implements Comparable<Author> {
    public int compareTo(Author other) {
        return this.name.compareTo(other.name);
    }
}

record Article (String title, int inceptionYear, List<Author> authors) {}

record PairOfAuthors(Author first, Author second) {
    public static Optional<PairOfAuthors> of(Author first, Author second) {
        if (first.compareTo(second) > 0) {
            return Optional.of(new PairOfAuthors(first, second));
        } else {
            return Optional.empty();
        }
    }
}
```

ایجاد متد factory در record `PairOfAuthors` به شما امکان می‌دهد نمونه‌های مجاز این record را کنترل کنید. برای نشان دادن اینکه این متد factory ممکن است نتواند نتیجه تولید کند، می‌توانید آن را در Optional پیچید.

بیایید تابعی بنویسیم که [`Stream<PairOfAuthors>`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html) برای یک مقاله‌ی مشخص ایجاد کند.

```java
BiFunction<Article, Author, Stream<PairOfAuthors>> buildPairOfAuthors =
    (article, firstAuthor) ->
        article.authors().stream().flatMap(
            secondAuthor -> PairOfAuthors.of(firstAuthor, secondAuthor).stream());
```

```java
Function<Article, Stream<PairOfAuthors>> toPairOfAuthors =
    article ->
    article.authors().stream()
                     .flatMap(firstAuthor -> buildPairOfAuthors.apply(article, firstAuthor));
```

می‌توانید با یک هیستوگرام که کلیدها جفت نویسندگان و مقادیر تعداد مقالاتی هستند که با هم نوشته‌اند، بدانید کدام دو نویسنده بیشترین همکاری را داشته‌اند.

```java
Stream<PairOfAuthors> pairsOfAuthors =
    articles.stream()
            .flatMap(toPairOfAuthors);
```

```java
Map<PairOfAuthors, Long> numberOfAuthorsTogether =
    articles.stream()
            .flatMap(toPairOfAuthors)
            .collect(Collectors.groupingBy(
                    Function.identity(),
                    Collectors.counting()
            ));
```

```java
Function<Map<PairOfAuthors, Long>, Map.Entry<PairOfAuthors, Long>> maxExtractor =
    map -> map.entrySet().stream()
                         .max(Map.Entry.comparingByValue())
                         .orElseThrow();
```

```
The authors that published the most together are Patricia and Michael, they wrote 4 articles together.
```

### یافتن دو نویسنده‌ای که در هر سال بیشترین همکاری را داشته‌اند

می‌توانید همین پردازش را برای هر سال انجام دهید. این کار با [`flatMapping()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collectors.html#flatMapping\(java.util.function.Function,java.util.stream.Collector\)) collector ممکن است.

### اجتناب از باز کردن Optional ها

الگوی امن‌تر فراخوانی نکردن [`orElseThrow()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Optional.html#orElseThrow\(\)) است. با ایجاد collector ای که Optional برمی‌گرداند، می‌توانید از [`Optional.stream()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Optional.html#stream\(\)) و [`flatMap()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#flatMap\(java.util.function.Function\)) برای حذف آرام Optional های خالی استفاده کنید.

```java
record Author(String name) implements Comparable<Author> {
  public int compareTo(Author other) {
    return this.name.compareTo(other.name);
  }
}

record Article (String title, int inceptionYear, List<Author> authors) {}

record PairOfAuthors(Author first, Author second) {
  public static Optional<PairOfAuthors> of(Author first, Author second) {
    if (first.compareTo(second) > 0) {
      return Optional.of(new PairOfAuthors(first, second));
    } else {
      return Optional.empty();
    }
  }
}

var maria = new Author("Maria");
var james = new Author("James");
var patricia = new Author("Patricia");
var michael = new Author("Michael");

var a0 = new Article("About As You Like It", 2015, List.of(maria));
var a1 = new Article("About King John", 2015, List.of(james));
var a2 = new Article("About The Winter's Tale", 2016, List.of(patricia));
var a3 = new Article("About Richard II", 2017, List.of(michael));
var a4 = new Article("About Richard III", 2019, List.of(maria, patricia));
var a5 = new Article("About Henry VIII", 20219, List.of(patricia, michael));
var a6 = new Article("About Romeo and Juliet", 2020, List.of(maria, patricia, james));
var a7 = new Article("About Macbeth", 2021, List.of(patricia, james, michael));
var a8 = new Article("About Hamlet", 2021, List.of(patricia, james, michael));
var a9 = new Article("About King Lear", 2022, List.of(maria, james, patricia, michael));
var articles = List.of(a0, a1, a2, a3, a4, a5, a6, a7, a8, a9);

BiFunction<Article, Author, Stream<PairOfAuthors>> buildPairOfAuthors =
  (article, firstAuthor) ->
    article.authors()
      .stream()
      .flatMap(secondAuthor -> PairOfAuthors.of(firstAuthor, secondAuthor).stream());

Function<Article, Stream<PairOfAuthors>> toPairOfAuthors =
  article ->
    article.authors()
           .stream()
           .flatMap(firstAuthor -> buildPairOfAuthors.apply(article, firstAuthor));

Map<PairOfAuthors, Long> numberOfAuthorsTogether =
  articles.stream()
          .flatMap(toPairOfAuthors)
          .collect(Collectors.groupingBy(Function.identity(), Collectors.counting()));

Function<Map<PairOfAuthors, Long>, Map.Entry<PairOfAuthors, Long>> maxExtractor =
  map -> map.entrySet().stream().max(Map.Entry.comparingByValue()).orElseThrow();

Map.Entry<PairOfAuthors, Long> pair = maxExtractor.apply(numberOfAuthorsTogether);

IO.println(
  "The authors that published the most together are " +
  pair.getKey().first().name() + " and " + pair.getKey().second().name() +
  ", they wrote " + pair.getValue() + " articles together.");
```

```
Map 1
4 :: Optional[four]
3 :: Optional.empty
2 :: Optional[two]
1 :: Optional.empty
Map 2
2 :: two
4 :: four
```

## مصرف محتوای Optional

-   [`ifPresent(Consumer consumer)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Optional.html#ifPresent\(java.util.function.Consumer\)): اگر Optional خالی نباشد consumer فراخوانی می‌شود.
-   [`ifPresentOrElse(Consumer consumer, Runnable runnable)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Optional.html#ifPresentOrElse\(java.util.function.Consumer,java.lang.Runnable\)): اگر Optional خالی باشد Runnable فراخوانی می‌شود.

## بیان قوانینی برای استفاده‌ی صحیح از Optional

**قانون ۱:** هرگز null برای متغیر Optional یا مقدار بازگشتی استفاده نکنید.

**قانون ۲:** هرگز [`orElseThrow()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Optional.html#orElseThrow\(\)) یا [`get()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Optional.html#get\(\)) فراخوانی نکنید مگر مطمئن باشید Optional خالی نیست.

**قانون ۳:** جایگزین‌هایی به [`ifPresent()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Optional.html#ifPresent\(java.util.function.Consumer\))، [`orElseThrow()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Optional.html#orElseThrow\(\)) یا [`get()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Optional.html#get\(\)) ترجیح دهید.

**قانون ۴:** Optional را برای جلوگیری از بررسی null بودن یک مرجع ایجاد نکنید.

**قانون ۵:** Optional را در فیلدها، پارامترهای متدها، collection ها و نقشه‌ها استفاده نکنید.

**قانون ۶:** عملیات‌های حساس به همانی مثل برابری مرجع، hash code همانی و هماهنگ‌سازی روی شیء optional اعمال نکنید.

**قانون ۷:** فراموش نکنید شیءهای Optional **قابل serialization نیستند**.

```java
Collector<PairOfAuthors, ?, Map<PairOfAuthors, Long>> groupingBy =
        Collectors.groupingBy(
                Function.identity(),
                Collectors.counting()
        );

Function<Map<PairOfAuthors, Long>, Map.Entry<PairOfAuthors, Long>> finisher =
        map -> map.entrySet().stream()
                  .max(Map.Entry.comparingByValue())
                  .orElseThrow();
```

اکنون می‌توانید آن‌ها را در یک collector [`collectingAndThen()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collectors.html#collectingAndThen\(java.util.stream.Collector,java.util.function.Function\)) واحد ادغام کنید. می‌توانید collector [`groupingBy()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collectors.html#groupingBy\(java.util.function.Function,java.util.stream.Collector\)) را به عنوان آرگومان اول و تابع `finisher` را به عنوان آرگومان دوم تشخیص دهید.

```java
Collector<PairOfAuthors, ?, Map.Entry<PairOfAuthors, Long>> pairOfAuthorsEntryCollector =
    Collectors.collectingAndThen(
            Collectors.groupingBy(
                Function.identity(),
                Collectors.counting()
            ),
            map -> map.entrySet().stream()
                      .max(Map.Entry.comparingByValue())
                      .orElseThrow()
    );
```

اکنون می‌توانید الگوی کامل را با عملیات اولیه flatmap و این collector بنویسید.

```java
Map.Entry<PairOfAuthors, Long> numberOfAuthorsTogether =
    articles.stream()
            .flatMap(toPairOfAuthors)
            .collect(pairOfAuthorsEntryCollector);
```

با کمک collector [`flatMapping()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collectors.html#flatMapping\(java.util.function.Function,java.util.stream.Collector\))، می‌توانید این کد را با یک collector واحد بنویسید، با ادغام [`flatMap()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#flatMap\(java.util.function.Function\)) میانی و collector پایانی. کد زیر معادل کد قبلی است.

```java
Map.Entry<PairOfAuthors, Long> numberOfAuthorsTogether =
    articles.stream()
            .collect(
                Collectors.flatMapping(
                    toPairOfAuthors,
                    pairOfAuthorsEntryCollector));
```

یافتن دو نویسنده‌ای که در هر سال بیشترین انتشار را داشته‌اند، فقط به ارسال collector [`flatMapping()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collectors.html#flatMapping\(java.util.function.Function,java.util.stream.Collector\)) به عنوان downstream collector به [`groupingBy()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collectors.html#groupingBy\(java.util.function.Function,java.util.stream.Collector\)) مناسب بستگی دارد.

```java
Collector<Article, ?, Map.Entry<PairOfAuthors, Long>> flatMapping = 
    Collectors.flatMapping(
            toPairOfAuthors,
            pairOfAuthorsEntryCollector
    );

Map<Integer, Map.Entry<PairOfAuthors, Long>> result =
    articles.stream()
            .collect(
                Collectors.groupingBy(
                    Article::inceptionYear,
                    flatMapping
               )
            );
```

شاید به یاد داشته باشید که در عمق collector [`flatMapping()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collectors.html#flatMapping\(java.util.function.Function,java.util.stream.Collector\)) فراخوانی [`Optional.orElseThrow()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Optional.html#orElseThrow\(\)) وجود دارد. بررسی اینکه آیا این فراخوانی ممکن است ناموفق باشد در الگوی قبلی آسان بود، چون حدس زدن اینکه در این نقطه optional خالی باشد کار ساده‌ای بود.

اکنون که از این collector به عنوان downstream collector استفاده کردیم، وضعیت متفاوت است. چگونه می‌توان مطمئن شد که برای هر سال، حداقل یک مقاله با حداقل دو نویسنده وجود دارد؟ ایمن‌تر است این کد را در برابر هرگونه [`NoSuchElementException`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/NoSuchElementException.html) محافظت کنید.

### اجتناب از باز کردن Optional ها

آنچه در بافت اول الگوی قابل قبولی بود، اکنون بسیار خطرناک‌تر است. مقابله با آن شامل فراخوانی نکردن [`orElseThrow()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Optional.html#orElseThrow\(\)) در وهله‌ی اول است.

در آن صورت، collector به صورت زیر در می‌آید. به جای ایجاد یک جفت کلید-مقدار از جفت نویسندگان و یک عدد long، نتیجه را در یک شیء optional پیچیده می‌کند.

```java
Collector<PairOfAuthors, ?, Optional<Map.Entry<PairOfAuthors, Long>>> 
        pairOfAuthorsEntryCollector =
            Collectors.collectingAndThen(
                Collectors.groupingBy(
                    Function.identity(),
                    Collectors.counting()
                ),
                map -> map.entrySet().stream()
                          .max(Map.Entry.comparingByValue())
            );
```

توجه کنید [`orElseThrow()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Optional.html#orElseThrow\(\)) دیگر فراخوانی نمی‌شود، که منجر به optional بودن در امضای collector می‌شود.

این optional همچنین در امضای collector [`flatMapping()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collectors.html#flatMapping\(java.util.function.Function,java.util.stream.Collector\)) ظاهر می‌شود.

```java
Collector<Article, ?, Optional<Map.Entry<PairOfAuthors, Long>>> flatMapping =
        Collectors.flatMapping(
                toPairOfAuthors,
                pairOfAuthorsEntryCollector
        );
```

استفاده از این collector برای ایجاد نقشه‌ی جفت نویسندگان در هر سال، نقشه‌ای از نوع [`Map<Integer, Optional<Map.Entry<PairOfAuthors, Long>>>`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html) ایجاد می‌کند، نوعی که به آن نیاز نداریم: داشتن نقشه‌ای که مقادیرش optional های خالی هستند بی‌فایده و شاید پرهزینه است. این یک antipattern است. متأسفانه راهی وجود ندارد که قبل از محاسبه‌ی این مقدار بیشینه حدس بزنید این optional خالی خواهد بود.

هنگامی که این نقشه‌ی میانی ساخته شد، باید از شر optional های خالی خلاص شوید تا نقشه‌ای که هیستوگرام مورد نیاز شما را نشان می‌دهد بسازید. از همان تکنیک قبلی استفاده خواهیم کرد: فراخوانی متد [`stream()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Optional.html#stream\(\)) روی شیءهای optional در [`flatMap()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#flatMap\(java.util.function.Function\)) تا عملیات [`flatMap()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#flatMap\(java.util.function.Function\)) optional های خالی را به آرامی حذف کند.

الگو به صورت زیر است.

```java
Map<Integer, Map.Entry<PairOfAuthors, Long>> histogram =
    articles.stream()
            .collect(
                Collectors.groupingBy(
                        Article::inceptionYear,
                        flatMapping
                )
            )  // Map<Integer, Optional<Map.Entry<PairOfAuthors, Long>>>
            .entrySet().stream()
            .flatMap(
                entry -> entry.getValue()
                              .map(value -> Map.entry(entry.getKey(), value))
                              .stream())
            .collect(Collectors.toMap(
                    Map.Entry::getKey, Map.Entry::getValue
            )); // Map<Integer, Map.Entry<PairOfAuthors, Long>>
```

تابع flatmap در این الگو را بررسی کنید. این تابع یک `entry` را می‌گیرد که مقدارش از نوع [`Optional<Map.Entry<PairOfAuthors, Long>>`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Optional.html) است و [`map()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Optional.html#map\(java.util.function.Function\)) را روی این optional فراخوانی می‌کند.

اگر optional خالی باشد، این فراخوانی optional خالی برمی‌گرداند. سپس تابع mapping نادیده گرفته می‌شود. فراخوانی بعدی [`stream()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Optional.html#stream\(\)) استریم خالی برمی‌گرداند، که از استریم اصلی حذف می‌شود چون در یک فراخوانی [`flatMap()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#flatMap\(java.util.function.Function\)) هستیم.

اگر مقداری در optional وجود داشته باشد، تابع mapping با این مقدار فراخوانی می‌شود. این تابع mapping یک جفت کلید-مقدار جدید با همان کلید و این مقدار موجود ایجاد می‌کند. این جفت کلید-مقدار از نوع [`Map.Entry<PairOfAuthors, Long>`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.Entry.html) است و توسط متد [`map()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Optional.html#map\(java.util.function.Function\)) در یک شیء optional پیچیده می‌شود. فراخوانی [`stream()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Optional.html#stream\(\)) استریمی با محتوای این optional می‌سازد که سپس توسط فراخوانی [`flatMap()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#flatMap\(java.util.function.Function\)) باز می‌شود.

این الگو [`Stream<Map.Entry<Integer, Optional<Map.Entry<PairOfAuthors, Long>>>>`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html) با optional های خالی را به [`Stream<Map.Entry<Integer, Map.Entry<PairOfAuthors, Long>>>`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html) نگاشت می‌کند و تمام جفت‌های کلید/مقداری که optional خالی داشتند را حذف می‌کند.

بازسازی نقشه را می‌توان به صورت ایمن با collector [`toMap()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collectors.html#toMap\(java.util.function.Function,java.util.function.Function\)) انجام داد، چون می‌دانید که نمی‌توان کلید یکسان دو بار در این استریم داشت.

می‌توانید این الگو را در مثال زیر در عمل ببینید.

```java
Map<Integer, Optional<String>> map =
        Map.of(
                1, Optional.empty(),
                2, Optional.of("two"),
                3, Optional.empty(),
                4, Optional.of("four")
        );
IO.println("Map 1");
map.forEach((key, value) -> IO.println(key + " :: " + value));

Map<Integer, String> map2 =
        map.entrySet().stream()
                .flatMap(entry -> entry.getValue().map(value -> Map.entry(entry.getKey(), value)).stream())
                .collect(Collectors.toMap(Map.Entry::getKey, Map.Entry::getValue));
IO.println("Map 2");
map2.forEach((key, value) -> IO.println(key + " :: " + value));
```

اجرای کد قبلی خروجی زیر را چاپ می‌کند.می‌توانید ببینید optional های خالی از نقشه‌ی نتیجه حذف شده‌اند.

```
Map 1
4 :: Optional[four]
3 :: Optional.empty
2 :: Optional[two]
1 :: Optional.empty
Map 2
2 :: two
4 :: four
```

این الگو از سه نکته‌ی مهم Stream API و optional ها استفاده می‌کند.

1.  متد [`Optional.map()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Optional.html#map\(java.util.function.Function\)) که اگر روی optional خالی فراخوانی شود، optional خالی برمی‌گرداند.
2.  متد [`Optional.stream()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Optional.html#stream\(\)) که استریمی روی محتوای یک optional باز می‌کند. اگر optional خالی باشد، استریم بازگردانده‌شده نیز خالی است. این امکان انتقال بی‌درز از فضای optional به فضای استریم را فراهم می‌کند.
3.  متد [`Stream.flatMap()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#flatMap\(java.util.function.Function\)) که استریم‌های ساخته‌شده از optional ها را باز می‌کند و استریم‌های خالی را به آرامی حذف می‌کند.

 

## مصرف محتوای یک Optional

کلاس [`Optional`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Optional.html) همچنین دو متد دارد که consumer را به عنوان آرگومان می‌گیرند.

-   [`ifPresent(Consumer consumer)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Optional.html#ifPresent\(java.util.function.Consumer\)): این متد consumer ارائه‌شده را با محتوای این optional فراخوانی می‌کند، اگر محتوایی وجود داشته باشد. در واقع معادل متد [`Stream.forEach(Consumer)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#forEach\(java.util.function.Consumer\)) است.
-   [`ifPresentOrElse(Consumer consumer, Runnable runnable)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Optional.html#ifPresentOrElse\(java.util.function.Consumer,java.lang.Runnable\)): این متد اگر optional خالی نباشد همان کار متد قبلی را انجام می‌دهد. اگر خالی باشد، نمونه‌ی ارائه‌شده‌ی [`Runnable`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Runnable.html) را فراخوانی می‌کند.

 

## بیان چند قانون برای استفاده‌ی صحیح از Optional ها

**قانون ۱:** هرگز null برای متغیر Optional یا مقدار بازگشتی استفاده نکنید.

**قانون ۲:** هرگز [`orElseThrow()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Optional.html#orElseThrow\(\)) یا [`get()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Optional.html#get\(\)) فراخوانی نکنید مگر مطمئن باشید Optional خالی نیست.

**قانون ۳:** جایگزین‌هایی به [`ifPresent()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Optional.html#ifPresent\(java.util.function.Consumer\))، [`orElseThrow()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Optional.html#orElseThrow\(\)) یا [`get()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Optional.html#get\(\)) ترجیح دهید.

**قانون ۴:** Optional را برای جلوگیری از بررسی null بودن یک مرجع ایجاد نکنید.

**قانون ۵:** Optional را در فیلدها، پارامترهای متدها، collection ها و نقشه‌ها استفاده نکنید.

**قانون ۶:** عملیات‌های حساس به همانی مثل برابری مرجع، hash code همانی و هماهنگ‌سازی روی شیء optional اعمال نکنید.

**قانون ۷:** فراموش نکنید شیءهای Optional **قابل serialization نیستند**.
