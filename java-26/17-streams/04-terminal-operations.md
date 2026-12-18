---
title: "عملیات پایانی"
section: "Stream"
document: "Java"
order: 4
---

# عملیات پایانی

## اجتناب از استفاده از متد Reduce

یک استریم اگر با یک عملیات پایانی تمام نشود، هیچ داده‌ای پردازش نمی‌کند. قبلاً عملیات پایانی [`reduce()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#reduce\(java.util.function.BinaryOperator\)) را پوشش داده‌ایم و چندین عملیات پایانی دیگر را در مثال‌های مختلف دیدید. اکنون عملیات‌های پایانی دیگری که می‌توانید روی یک استریم استفاده کنید را معرفی می‌کنیم.

استفاده از متد [`reduce()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#reduce\(java.util.function.BinaryOperator\)) ساده‌ترین راه برای کاهش یک استریم نیست. باید مطمئن شوید عملگر دوتایی شما associative است، سپس باید بدانید آیا عنصر همانی (identity element) دارد یا نه. نکات زیادی برای بررسی وجود دارد تا مطمئن شوید کد شما درست است و نتایج مورد انتظار را تولید می‌کند. اگر می‌توانید از استفاده از متد [`reduce()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#reduce\(java.util.function.BinaryOperator\)) اجتناب کنید، حتماً این کار را بکنید، چون اشتباه کردن با آن بسیار آسان است.

خوشبختانه، Stream API راه‌های بسیار دیگری برای کاهش استریم‌ها به شما ارائه می‌دهد: [`sum()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/IntStream.html#sum\(\))، [`min()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/IntStream.html#min\(\)) و [`max()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/IntStream.html#max\(\)) که هنگام معرفی استریم‌های تخصصی اعداد پوشش دادیم متدهای راحتی هستند که می‌توانید به جای فراخوانی‌های معادل [`reduce()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#reduce\(java.util.function.BinaryOperator\)) از آن‌ها استفاده کنید. متدهای بیشتری را در این بخش پوشش خواهیم داد که باید بشناسید تا از استفاده از متد [`reduce()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#reduce\(java.util.function.BinaryOperator\)) اجتناب کنید. در واقع، باید از این متد [`reduce()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#reduce\(java.util.function.BinaryOperator\)) به عنوان آخرین راه‌حل استفاده کنید، فقط وقتی راه دیگری ندارید.

## شمارش عناصر پردازش‌شده توسط یک Stream

متد [`count()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#count\(\)) در تمام رابط‌های استریم موجود است: هم در استریم‌های تخصصی و هم در استریم‌های اشیاء. فقط تعداد عناصر پردازش‌شده توسط آن استریم را به صورت یک `long` برمی‌گرداند. این عدد می‌تواند بسیار بزرگ باشد، در واقع بزرگتر از [`Integer.MAX_VALUE`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Integer.html#MAX_VALUE)، چون یک `long` است. پس یک استریم می‌تواند بیشتر از آنچه در یک [`ArrayList`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/ArrayList.html) قرار دهید بشمارد.

شاید بپرسید چرا به چنین عدد بزرگی نیاز دارید. در واقع، می‌توانید استریم‌هایی از منابع متعدد بسازید، از جمله منابعی که حجم عظیمی عناصر، بیشتر از [`Integer.MAX_VALUE`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Integer.html#MAX_VALUE) تولید می‌کنند. حتی اگر این‌طور نباشد، ایجاد یک عملیات میانی که تعداد عناصر استریم شما را ضرب کند آسان است. متد [`flatMap()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#flatMap\(java.util.function.Function\)) که قبلاً در این آموزش پوشش دادیم می‌تواند این کار را انجام دهد. راه‌های زیادی وجود دارد که ممکن است در نهایت بیشتر از [`Integer.MAX_VALUE`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Integer.html#MAX_VALUE) عنصر برای پردازش داشته باشید. به همین دلیل Stream API از آن پشتیبانی می‌کند.

مثالی از متد [`count()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#count\(\)) در عمل به صورت زیر است.

```java
Collection<String> strings =
        List.of("one", "two", "three", "four", "five", "six", "seven", "eight", "nine", "ten");

long count =
        strings.stream()
               .filter(s -> s.length() == 3)
               .count();
IO.println("count = " + count);
```

اجرای این کد نتیجه زیر را تولید می‌کند.

```
count = 4
```

## مصرف هر عنصر یکی‌یکی

متد [`forEach()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#forEach\(java.util.function.Consumer\)) Stream API به شما امکان می‌دهد هر عنصر استریم را به یک نمونه از رابط [`Consumer`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/Consumer.html) منتقل کنید. این متد برای چاپ عناصر پردازش‌شده توسط یک استریم بسیار مفید است. این دقیقاً کاری است که کد زیر انجام می‌دهد.

```java
Stream<String> strings = Stream.of("one", "two", "three", "four");

strings.filter(s -> s.length() == 3)
       .map(String::toUpperCase)
       .forEach(IO::println);
```

اجرای این کد خروجی زیر را چاپ می‌کند.

```
ONE
TWO
```

این متد آنقدر ساده است که ممکن است وسوسه شوید در موارد نادرست از آن استفاده کنید.

به یاد داشته باشید که عبارات lambda شما باید از تغییر حوزه‌ی بیرونی خود اجتناب کنند. گاهی تغییر state بیرونی *انجام effect های جانبی* نامیده می‌شود. مورد consumer خاص است چون consumer بدون effect جانبی کار زیادی انجام نمی‌دهد. در واقع، فراخوانی [`System.out.println()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/io/PrintStream.html#println\(\)) یا [`IO.println()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/IO.html#println\(java.lang.Object\)) یک effect جانبی روی کنسول برنامه شما ایجاد می‌کند.

بیایید مثال زیر را در نظر بگیریم.

```java
Stream<String> strings = Stream.of("one", "two", "three", "four");

List<String> result = new ArrayList<>();
   strings.filter(s -> s.length() == 3)
          .map(String::toUpperCase)
          .forEach(result::add);
IO.println("result = " + result);
```

اجرای کد قبلی خروجی زیر را چاپ می‌کند.

```
result = [ONE, TWO]
```

پس ممکن است وسوسه شوید از این کد استفاده کنید چون ساده است و «فقط کار می‌کند». خب، چندین چیز نادرست در این کد وجود دارد. بیایید آن‌ها را بررسی کنیم.

فراخوانی `result::add` تمام عناصر پردازش‌شده توسط آن استریم را به لیست خارجی `result` با تغییر آن لیست از داخل استریم اضافه می‌کند. این consumer یک effect جانبی به متغیری خارج از حوزه‌ی خود استریم ایجاد می‌کند.

دسترسی به چنین متغیری عبارت lambda شما را به یک *capturing lambda expression* تبدیل می‌کند. ایجاد چنین عبارات lambda کاملاً قانونی است؛ فقط باید بدانید انجام این کار **hit عملکردی مهمی** دارد. اگر عملکرد در برنامه شما مهم است، باید از نوشتن capturing lambda ها اجتناب کنید.

علاوه بر این، این نحوه‌ی نوشتن مانع از موازی کردن این استریم می‌شود. اگر این کار را انجام دهید، thread های متعددی همزمان به لیست result شما دسترسی خواهند داشت. این لیست نمونه‌ای از [`ArrayList`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/ArrayList.html) است، نه کلاسی که برای مدیریت دسترسی همزمان طراحی شده.

دو الگو برای ذخیره‌ی عناصر یک استریم در یک لیست دارید. مثال زیر الگوی اول را نشان می‌دهد که از شیء Collector استفاده می‌کند.

```java
Stream<String> strings = Stream.of("one", "two", "three", "four");

List<String> result =
    strings.filter(s -> s.length() == 3)
           .map(String::toUpperCase)
           .collect(Collectors.toList());
IO.println("result = " + result);
```

اجرای کد قبلی خروجی زیر را چاپ می‌کند.

```
result = [ONE, TWO]
```

این collector یک نمونه از [`ArrayList`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/ArrayList.html) ایجاد می‌کند و عناصر پردازش‌شده توسط استریم شما را به آن اضافه می‌کند. بنابراین این الگو هیچ effect جانبی‌ای ایجاد نمی‌کند و hit عملکردی ندارد.

موازی‌سازی و همزمانی توسط Collector API خود مدیریت می‌شود، پس می‌توانید با خیال راحت این استریم را موازی کنید.

این الگوی کد به همان اندازه ساده و خوانا کد قبلی است. هیچ یک از معایب ایجاد effect های جانبی در یک شیء consumer را ندارد. این قطعاً الگویی است که باید در کد خود استفاده کنید.

از Java SE 16 به بعد، الگوی دوم و حتی ساده‌تر وجود دارد.

```java
Stream<String> strings = Stream.of("one", "two", "three", "four");

List<String> result =
    strings.filter(s -> s.length() == 3)
           .map(String::toUpperCase)
           .toList();
IO.println("result = " + result);
```

نتیجه مشابه است.

```
result = [ONE, TWO]
```

این الگو نمونه‌ی خاصی از [`List`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/List.html) تولید می‌کند که **غیرقابل تغییر** (unmodifiable) است. اگر به لیست قابل تغییر نیاز دارید، باید به الگوی اول collector پایبند باشید. همچنین ممکن است از جمع‌آوری استریم شما در یک نمونه از [`ArrayList`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/ArrayList.html) بهتر عمل کند. این نکته در پاراگراف بعدی پوشش داده می‌شود.

## جمع‌آوری عناصر Stream در Collection یا Array

Stream API راه‌های متعددی برای جمع‌آوری تمام عناصر پردازش‌شده توسط یک استریم در یک collection به شما می‌دهد. در بخش قبلی دو الگو از آن‌ها را دیدید. بقیه را ببینیم.

چندین سؤال وجود دارد که قبل از انتخاب الگوی مورد نیاز باید از خود بپرسید.

-   آیا به لیست غیرقابل تغییر نیاز دارید؟
-   با نمونه‌ی [`ArrayList`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/ArrayList.html) راحت هستید؟ یا [`LinkedList`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/LinkedList.html) ترجیح می‌دهید؟
-   آیا تقریباً می‌دانید استریم شما چند عنصر پردازش خواهد کرد؟
-   آیا نیاز دارید عناصر خود را در پیاده‌سازی دقیق و شاید شخص ثالث از [`List`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/List.html) جمع‌آوری کنید؟

Stream API می‌تواند تمام این شرایط را مدیریت کند.

### جمع‌آوری در ArrayList ساده

قبلاً در مثال قبلی از این الگو استفاده کرده‌اید. ساده‌ترین الگویی است که می‌توانید استفاده کنید و عناصر را در نمونه‌ای از [`ArrayList`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/ArrayList.html) برمی‌گرداند.

اگر تعداد زیادی عنصر وجود داشته باشد که آرایه‌ی داخلی [`ArrayList`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/ArrayList.html) نتواند آن‌ها را ذخیره کند، آرایه فعلی در آرایه‌ی بزرگتری کپی می‌شود و توسط garbage collector مدیریت می‌شود. این مکانیزم توسط [`ArrayList`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/ArrayList.html) پیاده‌سازی شده.

اگر می‌خواهید از این کار اجتناب کنید و تعداد عناصری که استریم شما تولید خواهد کرد را می‌دانید، می‌توانید از collector [`Collectors.toCollection()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collectors.html#toCollection\(java.util.function.Supplier\)) استفاده کنید که یک supplier به عنوان آرگومان می‌گیرد تا collection را ایجاد کند.

### جمع‌آوری در لیست غیرقابل تغییر

الگوی زیر استفاده می‌کند:

```
result = [ONE, TWO]
```

در این مثال، `result` یک لیست غیرقابل تغییر است.

از Java SE 16 به بعد، راه بهتری برای جمع‌آوری داده در لیست غیرقابل تغییر وجود دارد که در برخی موارد می‌تواند کارآمدتر باشد. الگو به صورت زیر است.

```
result = [ONE, TWO]
```

چگونه می‌تواند کارآمدتر باشد؟ الگوی اول، بر اساس استفاده از collector، ابتدا عناصر شما را در یک [`ArrayList`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/ArrayList.html) ساده جمع‌آوری و سپس آن را مهر می‌زند تا غیرقابل تغییر شود. [`Stream.toList()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#toList\(\)) که به Java SE 16 اضافه شده این بهینه‌سازی را پیاده‌سازی کرده.

### جمع‌آوری در لیست شخصی

اگر نیاز دارید داده را در لیست خود یا لیست شخص ثالث خارج از JDK جمع‌آوری کنید، می‌توانید از الگوی [`Collectors.toCollection()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collectors.html#toCollection\(java.util.function.Supplier\)) استفاده کنید.

### جمع‌آوری در Set

چون رابط [`Set`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Set.html) از رابط [`Collection`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Collection.html) ارث‌بری می‌کند، می‌توانید از الگوی `Collectors.toCollection(HashSet::new)` استفاده کنید. اما Collector API الگوی تمیزتری به شما می‌دهد: [`Collectors.toSet()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collectors.html#toSet\(\)).

برای Set غیرقابل تغییر، [`Collectors.toUnmodifiableSet()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collectors.html#toUnmodifiableSet\(\)) وجود دارد.

### جمع‌آوری در Array

Stream API مجموعه‌ی خود از overload های متد [`toArray()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#toArray\(\)) را دارد. دو مورد وجود دارد. اولی [`toArray()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#toArray\(\)) ساده است که نمونه‌ای از `Object[]` برمی‌گرداند. دومی [`IntFunction<A[]>`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/IntFunction.html) می‌گیرد. نوشتن پیاده‌سازی این تابع در واقع بسیار آسان است: `String[]::new`.

## استخراج حداکثر و حداقل یک Stream

### محاسبه‌ی حداکثر و حداقل استریم اشیاء

Stream API متدهای متعددی برای این کار به شما می‌دهد. متدهای [`max()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/IntStream.html#max\(\)) و [`min()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/IntStream.html#min\(\)) از استریم‌های تخصصی اعداد قبلاً پوشش داده شدند. این عملیات‌ها عنصر همانی ندارند، پس تعجب نکنید که همگی object های optional برمی‌گردانند.

رابط [`Stream`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html) نیز متدهای [`max()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#max\(java.util.Comparator\)) و [`min()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#min\(java.util.Comparator\)) دارد که آن‌ها نیز optional برمی‌گردانند. تفاوت با استریم اشیاء این است که عناصر [`Stream`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html) واقعاً می‌توانند هر نوعی باشند. برای محاسبه‌ی حداکثر یا حداقل، پیاده‌سازی باید این اشیاء را مقایسه کند. به همین دلیل برای این متدها باید یک [`Comparator`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Comparator.html) ارائه دهید.

```java
Stream<String> strings = Stream.of("one", "two", "three", "four");

List<String> result =
    strings.filter(s -> s.length() == 3)
           .map(String::toUpperCase)
           .collect(Collectors.toList());
IO.println("result = " + result);
```

خروجی زیر را در کنسول چاپ می‌کند.

```
longest = three
```

> به یاد داشته باشید تلاش برای باز کردن یک شیء optional خالی [`NoSuchElementException`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/NoSuchElementException.html) ایجاد می‌کند. فقط وقتی مطمئنید استریم شما داده‌ای برای پردازش ندارد این اتفاق می‌افتد. در این مثال ساده، استریم شما چندین رشته‌ی کاراکتر بدون عملیات filter پردازش می‌کند. این استریم نمی‌تواند خالی باشد.

### محاسبه‌ی حداکثر و حداقل استریم اعداد

چون پیاده‌سازی‌های تخصصی استریم اعداد می‌دانند چگونه اعداد را مقایسه کنند، نیازی به ارسال [`Comparator`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Comparator.html) نیست.

## یافتن یک عنصر در یک Stream

Stream API دو عملیات پایانی برای یافتن یک عنصر به شما می‌دهد: [`findFirst()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#findFirst\(\)) و [`findAny()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#findAny\(\)). این دو متد هیچ آرگومانی نمی‌گیرند و یک عنصر واحد از استریم شما برمی‌گردانند. برای مدیریت صحیح مورد استریم‌های خالی، این عنصر در یک شیء optional پیچیده شده.

درک اینکه کدام عنصر برگردانده می‌شود مستلزم درک این موضوع است که استریم‌ها می‌توانند *مرتب* باشند. یک استریم مرتب به سادگی استریمی است که ترتیب عناصر مهم است و توسط Stream API حفظ می‌شود. به طور پیش‌فرض، استریمی که از هر منبع مرتب ایجاد می‌شود خودش مرتب است.

روی چنین استریمی، داشتن اولین، دومین یا سومین عنصر معنادار است. یافتن *اولین* عنصر چنین استریمی پس کاملاً منطقی است.

اگر استریم شما مرتب نیست، یا اگر ترتیب در پردازش استریم شما از بین رفته، یافتن اولین عنصر **نامعلوم** است و فراخوانی [`findFirst()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#findFirst\(\)) در واقع هر عنصر تصادفی از استریم برمی‌گرداند.

توجه کنید فراخوانی [`findFirst()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#findFirst\(\)) بررسی‌هایی در پیاده‌سازی استریم انجام می‌دهد تا مطمئن شود اولین عنصر آن استریم را دریافت می‌کنید. اگر استریم شما یک استریم موازی باشد، این می‌تواند **هزینه‌بر** باشد. در بسیاری موارد که یافتن اولین عنصر یافت‌شده مهم نیست، باید از [`findAny()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#findAny\(\)) به جای [`findFirst()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#findFirst\(\)) استفاده کنید.

## بررسی تطبیق عناصر Stream با Predicate

سه متد وجود دارد:

-   [`anyMatch(predicate)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#anyMatch\(java.util.function.Predicate\)): اگر یک عنصر پیدا شود که با predicate مطابقت داشته باشد `true` برمی‌گرداند. برای استریم خالی `false` برمی‌گرداند.
-   [`allMatch(predicate)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#allMatch\(java.util.function.Predicate\)): اگر تمام عناصر استریم با predicate مطابقت داشته باشند `true` برمی‌گرداند. برای استریم خالی `true` برمی‌گرداند.
-   [`noneMatch(predicate)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#noneMatch\(java.util.function.Predicate\)): اگر هیچ عنصری با predicate مطابقت نداشته باشد `true` برمی‌گرداند. برای استریم خالی `true` برمی‌گرداند.

## مسدودسازی پردازش یک Stream

شاید متوجه تفاوت مهمی بین عملیات‌های پایانی مختلفی که اینجا پوشش دادیم شده باشید.

برخی از آن‌ها نیاز به پردازش تمام داده مصرف‌شده توسط استریم شما دارند. این مورد عملیات‌های *COUNT*، *MAX*، *MIN*، *AVERAGE* و همچنین فراخوانی‌های [`forEach()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#forEach\(java.util.function.Consumer\))، [`toList()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#toList\(\)) یا [`toArray()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#toArray\(\)) است.

برای آخرین عملیات‌های پایانی که پوشش دادیم این‌طور نیست. متدهای [`findFirst()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#findFirst\(\)) یا [`findAny()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#findAny\(\)) به محض یافتن یک عنصر پردازش داده شما را متوقف می‌کنند، بدون توجه به اینکه چند عنصر باقی مانده. همین مورد برای [`anyMatch()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#anyMatch\(java.util.function.Predicate\))، [`allMatch()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#allMatch\(java.util.function.Predicate\)) و [`noneMatch()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#noneMatch\(java.util.function.Predicate\)) صادق است.

هنوز مواردی وجود دارد که این متدهای آخر باید تمام عناصر را پردازش کنند:

-   برگرداندن یک optional خالی برای [`findFirst()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#findFirst\(\)) و [`findAny()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#findAny\(\)) فقط وقتی ممکن است که تمام عناصر پردازش شده باشند.
-   برگرداندن `false` برای [`anyMatch()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#anyMatch\(java.util.function.Predicate\)) نیز نیاز به پردازش تمام عناصر استریم دارد.
-   برگرداندن `true` برای [`allMatch()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#allMatch\(java.util.function.Predicate\)) و [`noneMatch()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#noneMatch\(java.util.function.Predicate\)) نیز نیاز به پردازش تمام عناصر استریم دارد.

این متدها در Stream API *short-circuiting* (مسدودکننده) نامیده می‌شوند چون می‌توانند بدون نیاز به پردازش تمام عناصر استریم شما نتیجه تولید کنند.

```java
Stream<Integer> ints = IntStream.range(0, 10_000).boxed();
List<String> result =
   ints.map(i -> Integer.toString(i))
       .collect(Collectors.toCollection(() -> new ArrayList<>(10_000)));
IO.println("# result = " + result.size());
```

برخی موارد وجود دارد که باید عناصر خود را در یک لیست غیرقابل تغییر انباشته کنید. ممکن است این موضوع متناقض به نظر برسد، چون جمع‌آوری شامل اضافه کردن عناصر به یک container قابل تغییر است. در واقع، نحوه‌ی کار Collector API به همین صورت است. در انتهای این عملیات انباشت، Collector API می‌تواند یک عملیات اختیاری آخر انجام دهد که در این مورد شامل مهر زدن لیست قبل از برگرداندن آن است.

برای این کار، کافی است از الگوی زیر استفاده کنید.

```java
Stream<String> strings = Stream.of("one", "two", "three", "four");
List<String> result =
   strings.filter(s -> s.length() == 3)
          .map(String::toUpperCase)
          .collect(Collectors.toUnmodifiableList());
IO.println("result = " + result);
```

اجرای این کد نتیجه زیر را تولید می‌کند.

```
result = [ONE, TWO]
```

در این مثال، `result` یک لیست غیرقابل تغییر است.

از Java SE 16 به بعد، راه بهتری برای جمع‌آوری داده در لیست غیرقابل تغییر وجود دارد که در برخی موارد می‌تواند کارآمدتر باشد. الگو به صورت زیر است.

```java
Stream<String> strings = Stream.of("one", "two", "three", "four");
List<String> result =
    strings.filter(s -> s.length() == 3)
           .map(String::toUpperCase)
           .toList();
IO.println("result = " + result);
```

چگونه می‌تواند کارآمدتر باشد؟ الگوی اول که بر پایه‌ی استفاده از collector ساخته شده، ابتدا عناصر شما را در یک [`ArrayList`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/ArrayList.html) ساده جمع‌آوری می‌کند و سپس آن را مهر می‌زند تا هنگام اتمام پردازش غیرقابل تغییر شود. آنچه کد شما می‌بیند فقط لیست غیرقابل تغییر ساخته شده از این [`ArrayList`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/ArrayList.html) است.

همان‌طور که می‌دانید، نمونه‌ای از [`ArrayList`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/ArrayList.html) بر پایه‌ی یک آرایه‌ی داخلی با اندازه ثابت ساخته شده. این آرایه می‌تواند پر شود. در آن صورت، پیاده‌سازی [`ArrayList`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/ArrayList.html) آن را تشخیص داده و در آرایه‌ی بزرگتری کپی می‌کند. این مکانیزم برای کلاینت شفاف است، اما هزینه‌ی اضافی دارد: کپی کردن این آرایه زمان‌بر است.

در برخی موارد Stream API می‌تواند تعداد عناصری که باید پردازش شوند را قبل از مصرف کل استریم ردیابی کند. در آن صورت، ایجاد آرایه‌ی داخلی با اندازه‌ی مناسب کارآمدتر است چون از هزینه‌ی کپی کردن آرایه‌های کوچک به آرایه‌های بزرگتر اجتناب می‌کند.

این بهینه‌سازی در متد [`Stream.toList()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#toList\(\)) پیاده‌سازی شده که به Java SE 16 اضافه شده. اگر آنچه نیاز دارید لیست غیرقابل تغییر است، باید از این الگو استفاده کنید.

### جمع‌آوری در لیست شخصی

اگر نیاز دارید داده را در لیست خود یا لیست شخص ثالث خارج از JDK جمع‌آوری کنید، می‌توانید از الگوی [`Collectors.toCollection()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collectors.html#toCollection\(java.util.function.Supplier\)) استفاده کنید. Supplier ای که برای تنظیم اندازه‌ی اولیه‌ی نمونه‌ی [`ArrayList`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/ArrayList.html) خود استفاده کردید، می‌تواند برای ساخت هر پیاده‌سازی از [`Collection`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Collection.html) نیز استفاده شود، از جمله پیاده‌سازی‌هایی که بخشی از JDK نیستند. فقط کافی است یک supplier ارائه دهید. در مثال زیر، supplier ای برای ایجاد نمونه‌ای از [`LinkedList`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/LinkedList.html) فراهم می‌کنیم.

```java
Stream<String> strings = Stream.of("one", "two", "three", "four");
List<String> result =
    strings.filter(s -> s.length() == 3)
           .map(String::toUpperCase)
           .collect(Collectors.toCollection(LinkedList::new));
IO.println("Class of result = " + result.getClass());
IO.println("result = " + result);
```

اجرای مثال قبلی خروجی زیر را چاپ می‌کند.

```
Class of result = class java.util.LinkedList
result = [ONE, TWO]
```

### جمع‌آوری در Set

چون رابط [`Set`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Set.html) از رابط [`Collection`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Collection.html) ارث‌بری می‌کند، می‌توانید از الگوی [`Collectors.toCollection(HashSet::new)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collectors.html#toCollection\(java.util.function.Supplier\)) برای جمع‌آوری داده در نمونه‌ای از [`Set`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Set.html) استفاده کنید. این خوب است، اما Collector API همچنان الگوی تمیزتری به شما می‌دهد: [`Collectors.toSet()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collectors.html#toSet\(\)).

```java
Stream<String> strings = Stream.of("one", "two", "three", "four");
Set<String> result =
   strings.filter(s -> s.length() == 3)
          .map(String::toUpperCase)
          .collect(Collectors.toSet());
IO.println("Class of result = " + result.getClass());
IO.println("result = " + result);
```

اجرای کد قبلی خروجی زیر را چاپ می‌کند.

```
Class of result = class java.util.HashSet
result = [ONE, TWO]
```

ممکن است بپرسید آیا تفاوتی بین این دو الگو وجود دارد. پاسخ بله است، تفاوت ظریفی وجود دارد که بعداً در این آموزش خواهید دید.

اگر آنچه نیاز دارید Set غیرقابل تغییر است، Collector API الگوی دیگری برای شما دارد: [`Collectors.toUnmodifiableSet()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collectors.html#toUnmodifiableSet\(\)).

```java
Stream<String> strings = Stream.of("one", "two", "three", "four");
Set<String> result =
   strings.filter(s -> s.length() == 3)
          .map(String::toUpperCase)
          .collect(Collectors.toUnmodifiableSet());
IO.println("Class of result = " + result.getClass());
IO.println("result = " + result);
```

اجرای کد قبلی خروجی زیر را چاپ می‌کند.

```
Class of result = class java.util.ImmutableCollections$Set12
result = [ONE, TWO]
```

### جمع‌آوری در Array
