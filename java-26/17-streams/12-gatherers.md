---
title: "Gatherers"
section: "Stream"
document: "Java"
order: 12
---

# Gatherers

## معرفی Gatherers

از JDK 24 به بعد می‌توانید از API خاصی به نام Gatherers API برای مدل‌سازی عملیات‌های میانی در Stream API استفاده کنید. از نظر طراحی مشابه Collector API برای عملیات‌های پایانی Stream است.

چرا Stream API به چنین ویژگی‌ای نیاز داشت؟ Stream API بسیار غنی است و راه‌های زیادی برای پردازش داده‌های حافظه‌ای بر اساس الگوی map-filter-reduce به شما می‌دهد. Stream API روی Spliterator API ساخته شده تا قابلیت موازی‌سازی عملیات را مدل‌سازی کند. تنوع این دو الگو امکانات زیادی می‌دهد. تنها نقطه ضعف این است که Spliterator API استفاده آسانی ندارد و به کد ساده و خوانا منجر نمی‌شود.

### سازمان‌دهی Gatherer API

Gatherer API الگوهای ساده‌تری از Spliterator API با پشتیبانی عالی از موازی‌سازی ارائه می‌دهد. Gatherer API بر دو عنصر اصلی بنا شده: رابط [`Gatherer`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Gatherer.html) و کلاس factory [`Gatherers`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Gatherers.html).

[`Gatherer`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Gatherer.html) شیئی است که می‌توانید به متد [`gather()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#gather\(java.util.stream.Gatherer\)) رابط [`Stream`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html) بدهید. متد [`gather()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#gather\(java.util.stream.Gatherer\)) یک عملیات میانی Stream API است.

### چه زمانی از Gatherers استفاده کنیم؟

Gatherer API یک API ساده نیست و نباید از آن استفاده کنید مگر دلیل خوبی داشته باشید. حتی اگر بتواند ساده‌ترین عملیات Stream مانند map، filter یا flat-map را مدل‌سازی کند، ساختن Gatherer برای این عملیات پیچیده خواهد بود.

Gatherer API برای ایجاد عملیات پیچیده‌ای که قبلاً در Stream API موجود نیستند طراحی شده. نمونه‌ها:

-   ایجاد استریمی از لیست‌های با اندازه ثابت از عناصر متوالی.
-   ایجاد عملیاتی شبیه distinct با روش سفارشی مقایسه‌ی عناصر.
-   ایجاد عملیات map-filter پیچیده‌ای که شامل flat-mapping و مدیریت Optional باشد و می‌خواهید آن را در یک عملیات واحد ادغام کنید.

## یکپارچه‌سازی عناصر در Downstream

آموختن نحوه‌ی کار Gatherer API فرآیند ناامیدکننده‌ای است. باید از سری مثال‌های ساده‌ای عبور کنید.

### اصلاح برخی اصطلاحات

**Upstream:** استریمی که عناصر از آن می‌آیند. **Downstream:** استریمی که Gatherer عناصر را به آن می‌فرستد.

### استفاده از Integrator برای نگاشت Stream

نوشتن Gatherer درباره‌ی پیاده‌سازی رابط [`Gatherer`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Gatherer.html) است که رابط تابعی است. متد [`Gatherer.of()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Gatherer.html#of\(java.util.stream.Gatherer.Integrator\)) را با یک [`Integrator`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Gatherer.Integrator.html) استفاده کنید.

 

می‌توانید mapper ای بنویسید که نگاشت واقعی انجام می‌دهد:

```java
boolean integrate(A state, T element, Downstream<? super R> downstream);
```

```
result = [ONE, TWO, THREE]
```

### استفاده از Gatherer برای فیلتر کردن Stream

مثالی که نوشتید integrator ای از نوع `<Void, String, String>`. نوع اول نوع state داخلی است که اینجا استفاده نمی‌کنیم. نوع دوم نوع عناصر مصرف‌شده از upstream است و نوع سوم نوع عناصر تولیدشده به downstream است.

توجه کنید این متد یک `boolean` برمی‌گرداند. خوشبختانه متد `downstream.push()` نیز `boolean` برمی‌گرداند، به همین دلیل می‌توانید مثال را کامپایل و اجرا کنید. این `boolean` بسیار مهم است و نقش دقیق آن بعداً در این بخش پوشش داده می‌شود.

اکنون می‌توانید mapper ای بنویسید که نگاشت واقعی انجام می‌دهد (به جای تابع همانی). بیایید این gatherer را در یک متد قرار دهیم تا بتوانید mapper خود را به عنوان آرگومان بدهید.

```java
<E, R> Gatherer<E, ?, R> mapping(Function<E, R> mapper) {
    Gatherer.Integrator<Void, E, R> integrator =
            (_, element, downstream) -> downstream.push(mapper.apply(element));
    Gatherer<E, ?, R> gatherer = Gatherer.of(integrator);
    return gatherer;
}

Function<String, String> mapper = String::toUpperCase;
var mappingGatherer = mapping(mapper);
var result = Stream.of("one", "two", "three")
   .gather(mappingGatherer)
   .toList();
IO.println("result = " + result);
```

```
result = [one, two]
```

### استفاده از Gatherer برای Flat-Map کردن Stream

اجرای این کد نتیجه زیر را تولید می‌کند.

```
result = [ONE, TWO, THREE]
```

می‌توانید تابع در خط ۸ را به مورد زیر تغییر دهید. توجه کنید به لطف استفاده از `var` نیازی به تغییر نوع gatherer تولیدشده نیست.

```java
Function<String, Integer> mapper = String::length;
```

```
result = [o, n, e, t, w, o, t, h, r, e, e]
```

### ادغام نگاشت‌ها، فیلترها و Flat-Mapping ها

نتیجه سپس به صورت زیر در می‌آید.

```
result = [3, 3, 5]
```

### نوشتن Flat-Mapper صحیح

سه باگ در `flatMapper.apply(mapped).forEach(downstream::push)` وجود دارد:

1.  **Thread safety:** [`Downstream`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Gatherer.Downstream.html) thread-safe نیست. باید از `flatMapper.apply(mapped).sequential()` استفاده کنید.
2.  **بستن Stream:** باید stream را با try-with-resources ببندید.
3.  **NullPointerException:** flatMapper ممکن است null برگرداند.

## مدیریت State داخلی قابل تغییر

چندین عملیات میانی از state قابل تغییر استفاده می‌کنند:

-   `limit()`: شمارش عناصر پردازش‌شده
-   `distinct()`: ذخیره عناصر دیده‌شده در HashSet
-   `dropWhile()`: تغییر state داخلی

برای Gatherer با state، به یک **initializer** (Supplier) نیاز دارید و باید از [`Gatherer.ofSequential()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Gatherer.html#ofSequential\(java.util.function.Supplier,java.util.stream.Gatherer.Integrator\)) استفاده کنید.

```java
<E, R> Gatherer<E, ?, R> flatMapping(Function<E, Stream<R>> flatMapper) {
    Gatherer.Integrator<Void, E, R> integrator =
            (_, element, downstream) -> {
                flatMapper.apply(element).forEach(downstream::push);
                return true;
            };
    Gatherer<E, ?, R> gatherer = Gatherer.of(integrator);
    return gatherer;
}

Function<String, Stream<String>> flatMapper =
   s -> s.chars().mapToObj(Character::toString);
Gatherer<String, ?, String> mappingGatherer = flatMapping(flatMapper);
var result = Stream.of("one", "two", "three")
   .gather(mappingGatherer)
   .toList();
IO.println("result = " + result);
```

```
result = [4, 5, 4, 3, 2, 1]
```

### حذف تکرارها در Stream

اجرای این کد نتیجه زیر را تولید می‌کند.

```
result = [o, n, e, t, w, o, t, h, r, e, e]
```

توجه کنید خط ۵ این کد: `return true` بسیار مشکوک به نظر می‌رسد. و در واقع، این روش مدیریت boolean بازگردانده‌شده توسط فراخوانی `downstream::push` نیست. بعداً در این بخش خواهید دید چرا این کد اشتباه است و چگونه آن را اصلاح کنید.

همچنین توجه کنید حداقل دو باگ ظریف در نوشتن `flatMapper.apply(element).forEach(downstream::push)` وجود دارد که بعداً بحث خواهیم کرد. با این حال، استفاده از این کد در مثال قبلی مشکلی ندارد.

## قطع یک Stream

سه اصل با state *rejecting* downstream وجود دارد:

1.  downstream جدید همیشه در state *non-rejecting* شروع می‌شود.
2.  downstream فقط از non-rejecting به rejecting تغییر می‌کند. پس downstream ردکننده در آن state باقی می‌ماند.
3.  downstream فقط هنگام ارسال عنصر می‌تواند این state را تغییر دهد.

اجرای این کد نتیجه زیر را تولید می‌کند.

```
result = [O, N, E, T, W, O]
```

یک بار دیگر، این مثال را با احتیاط بررسی کنید، چون `return true` در خط ۱۲ کد صحیح نیست. بیشتر درباره آن بعداً در این بخش خواهیم گفت.

چرا این کد سریع‌تر اجرا می‌شود؟ چون اشیاء کمتری نسبت به کد استریم معادل ایجاد می‌کند. هر فراخوانی متد استریم یک شیء Stream جدید ایجاد می‌کند که overhead محسوب می‌شود. در این کد فقط دو شیء Stream ایجاد شده که می‌تواند یک بهینه‌سازی باشد.

بعداً در این بخش درباره‌ی زنجیره‌ای کردن Gatherer ها بیشتر خواهید آموخت که راه بهتری (و توصیه‌شده!) برای ادغام چندین عملیات Gatherer در یکی ارائه می‌دهد. در هر صورت، قبل از استفاده از آن باید بسنجید آیا این نوع کد در محیط production سودی برایتان دارد.

توجه کنید باگ ظریفی که در مثال قبلی ذکر کردیم هنوز در نوشتن `flatMapper.apply(mapped).forEach(downstream::push)` وجود دارد. پس حالا زمان اصلاح آن است.

### نوشتن Flat-Mapper صحیح

حداقل دو باگ در کد زیر وجود دارد: `flatMapper.apply(mapped).forEach(downstream::push)`، و یک باگ سوم هم هست.

باگ اول این است که نمونه‌ی [`Downstream`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Gatherer.Downstream.html) یک شیء thread-safe نیست. فراخوانی `forEach(downstream::push)` یکی از قوانین Stream API را نقض می‌کند: lambda هایی که در Stream استفاده می‌کنید نباید effect های جانبی داشته باشند. اگر از این قانون پیروی نکنید، باید با استریم‌های موازی بسیار محتاط باشید: می‌توانند race condition ایجاد کنند، که دقیقاً همین مورد اینجاست. راه‌حل این است که از `flatMapper`‌ای که ممکن است استریم موازی برگرداند و race condition در [`Downstream`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Gatherer.Downstream.html) ایجاد کند، محافظت کنید. می‌توانید این کار را با فراخوانی sequential روی استریم بازگردانده‌شده انجام دهید: `flatMapper.apply(mapped).sequential()`. اگر استریم از قبل sequential باشد، این فراخوانی کاری انجام نمی‌دهد و `this` برمی‌گرداند، و اگر استریم موازی باشد، آن را غیرموازی می‌کند.

اما مواردی وجود دارد که stream روی یک منبع I/O (مثل [`Files.lines()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/nio/file/Files.html#lines\(java.nio.file.Path\))) باز شده که فراخوانی نکردن آن منجر به نشت منبع می‌شود. چون [`Stream`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html) رابط [`AutoCloseable`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/AutoCloseable.html) را پیاده‌سازی می‌کند، می‌توانید آن را در یک [عبارت try-with-resources](../../../exceptions/catching-handling/index.html#try-with-resources) باز کنید. الگو به صورت زیر در می‌آید.

```java
try (var flatMapped = flatMapper.apply(mapped)) {
   flatMapped.sequential().forEach(downstream::push);
}
```

```
result = [1, 2, 3]
```

### اصلاح Gatherer متمایزساز

و یکی دیگر هم هست که احتمالاً باید از آن محافظت کنید. دوست قدیمی ما [`NullPointerException`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/NullPointerException.html) معروف که هیچ‌کس انتظارش را ندارد. ممکن است کسی flat-mapper‌ای به متد شما بدهد که null برگرداند. مقابله با چنین مشکلی به برنامه‌ی شما بستگی دارد. شاید باگی باشد که باید گزارش دهید و در آن صورت می‌توانید تصمیم بگیرید سریعاً fail کنید و این [`NullPointerException`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/NullPointerException.html) را دوباره throw کنید. یا می‌توانید آن را نادیده بگیرید و از آنجا که چیزی برای ارسال به [`Downstream`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Gatherer.Downstream.html) وجود ندارد، کاری انجام ندهید.

این بخش آخر مربوط به نحوه‌ی مدیریت boolean بازگردانده‌شده توسط `downstream::push` است، پس الگوی کامل و صحیح را بعداً در این بخش خواهید دید.

 

## مدیریت State داخلی قابل تغییر

دومین کاری که Gatherer می‌تواند انجام دهد مدیریت state داخلی قابل تغییر است. چندین عملیات میانی برای کار در Stream API از state قابل تغییر استفاده می‌کنند.

-   [`limit()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#limit\(long\)) باید تعداد عناصری که قبل از قطع استریم پردازش کرده را بشمارد.
-   [`distinct()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#distinct\(\)) باید عناصری که قبلاً دیده را در HashSet ذخیره کند.
-   [`dropWhile()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#dropWhile\(java.util.function.Predicate\)) باید state داخلی را تغییر دهد تا بداند باز است یا نه.

اصلی در Stream API وجود دارد که می‌گوید هرگز نباید state خارجی قابل تغییری را از داخل استریم تغییر دهید. دو دلیل برای این موضوع وجود دارد. اول: این کار ممکن است مانع اعمال برخی بهینه‌سازی‌ها روی استریم‌ها شود. دوم: از استفاده از استریم‌های موازی جلوگیری می‌کند، چون اگر محتاط نباشید race condition ایجاد می‌شود.

### نادیده گرفتن عناصر اولیه‌ی Stream

بیایید ابتدا یک رفتار شبیه [`dropWhile()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#dropWhile\(java.util.function.Predicate\)) با یک gatherer ایجاد کنیم.

شاید متوجه شده باشید که پارامتر اول integrator هایی که در بخش قبلی نوشتیم را نادیده گرفتیم. خب، حالا زمان در نظر گرفتن آن‌هاست. Gatherer ای که state داخلی قابل تغییر را مدیریت می‌کند باید این state فعلی را بداند تا تصمیم بگیرد چه کند. پس integrator این state را به عنوان پارامتر اول می‌گیرد. چون این state قابل تغییر است، integrator می‌تواند آن را تغییر دهد و اگر این کار را انجام دهد، دفعه‌ی بعدی که فراخوانی شود این تغییر را می‌بیند.

اما این همه‌ی ماجرا نیست: به راهی برای ایجاد نمونه‌ی اولیه‌ی این state قابل تغییر نیز نیاز دارید.

اگر به یک collection قابل تغییر نیاز دارید، می‌توانید از پیاده‌سازی ارائه‌شده توسط JDK استفاده کنید. لازم نیست thread-safe باشد، پس [`ArrayList`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/ArrayList.html) کافی است. اگر به یک شمارنده یا boolean نیاز دارید، باید wrapper قابل تغییر خودتان را روی این شمارنده ایجاد کنید. استفاده از متغیر atomic زیاده‌روی است، چون به thread safety نیاز ندارید. در این مورد، داشتن فقط یک integrator کافی نیست: به supplier ای نیاز دارید که پیاده‌سازی Gatherer بتواند آن را برای ایجاد این container قابل تغییر اولیه فراخوانی کند. در Gatherer API، این supplier *initializer* نامیده می‌شود.

بیایید gatherer ای ایجاد کنیم که می‌تواند دروازه را باز کند تا عناصر جریان یابند هنگامی که predicate نادرست شود.

```java
<E> Gatherer<E, ?, E> dropWhile(Predicate<E> predicate) {
    class Box {
        boolean open = false;
    }
    Supplier<Box> initializer = Box::new;
    Gatherer.Integrator<Box, E, E> integrator =
            (box, element, downstream) -> {
                if (!box.open && !predicate.test(element)) {
                    box.open = true;
                }
                if (box.open) {
                    downstream.push(element);
                }
                return true;
            };
    Gatherer<E, ?, E> gatherer = Gatherer.ofSequential(initializer, integrator);
    return gatherer;
}

Predicate<Integer> predicate = x -> x  < 4;
var result = Stream.of(1, 2, 3, 4, 5, 4, 3, 2, 1)
    .gather(dropWhile(predicate))
    .toList();
IO.println("result = " + result);
```

```
result = [1, 2, 3, 4, 5]
```

### ارسال به Downstream ردکننده

اگر به downstream بگویید که اهمیت نمی‌دهید و به ارسال عناصر ادامه دهید، در واقع اتفاقی نمی‌افتد. عناصری که ارسال می‌کنید به آرامی نادیده گرفته می‌شوند. Exception ای ایجاد نمی‌شود.

## ایجاد Integrator های Greedy

دو متد factory روی رابط [`Integrator`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Gatherer.Integrator.html) وجود دارد.

1.  [`Integrator.of()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Gatherer.Integrator.html#of\(java.util.stream.Gatherer.Integrator\))
2.  [`Integrator.ofGreedy()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Gatherer.Integrator.html#ofGreedy\(java.util.stream.Gatherer.Integrator.Greedy\))

تعریف Integrator به عنوان *greedy* به این معناست که هرگز به تنهایی stream را قطع نمی‌کند. Gatherer API می‌تواند برخی بهینه‌سازی‌ها را فعال کند.

## اضافه کردن Finisher

اجرای کد قبلی خروجی زیر را چاپ می‌کند.

```
result = [4, 5, 4, 3, 2, 1]
```

اولین عنصری که در این متد `dropWhile()` می‌بینید، تعریف box قابل تغییر شماست. این یک کلاس محلی ساده است که می‌توانید آن را در متد خود تعریف کنید. در مرحله‌ی بعدی خواهید دید چگونه می‌توانید آن را به کلاس ناشناس تبدیل کنید. سپس می‌توانید یک [`Supplier`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/Supplier.html) بنویسید تا نمونه‌ای از کلاس `Box` ایجاد کند. این supplier فقط یک بار توسط پیاده‌سازی gatherer شما فراخوانی می‌شود.

پیاده‌سازی integrator شما متفاوت است و نمونه‌ی `Box` ایجادشده را دریافت می‌کند. چون قابل تغییر است، هر کاری که لازم است با آن انجام دهید. اینجا، فقط boolean پیچیده‌شده در آن را هنگام true شدن predicate تغییر می‌دهیم و در آن صورت عناصر را به downstream ارسال می‌کنیم. توجه کنید این integrator همیشه true برمی‌گرداند، که در واقع کار صحیحی نیست. بعداً آن را اصلاح خواهیم کرد.

بزرگترین تفاوت این است که اکنون باید به جای متد factory ساده [`Gatherer.of()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Gatherer.html#of\(java.util.stream.Gatherer.Integrator\)) از متد factory [`Gatherer.ofSequential()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Gatherer.html#ofSequential\(java.util.function.Supplier,java.util.stream.Gatherer.Integrator\)) استفاده کنید. استفاده از `ofSequential()` به جای `of()` به API می‌گوید که این gatherer نمی‌تواند به صورت موازی استفاده شود. بعداً در این بخش درباره‌ی gatherer های موازی و اینکه چرا نمی‌توان این gatherer را به صورت موازی استفاده کرد بیشتر خواهید آموخت.

می‌توانید این gatherer را به روش دیگری با استفاده از کلاس‌های ناشناس و بهره‌برداری از انواع non-denotable بنویسید.

```java
<E> Gatherer<E, ?, E> dropWhile(Predicate<E> predicate) {
    Gatherer<E, ?, E> gatherer = Gatherer.ofSequential(
        () -> new Object() { boolean open = false; },
        (box, element, downstream) -> {
            if (!box.open && predicate.test(element)) {
                box.open = true;
            }
            if (box.open) {
                downstream.push(element);
            }
            return true;
        });
    return gatherer;
}

Predicate<Integer> predicate = x -> x > 3;
var result = Stream.of(1, 2, 3, 4, 5, 4, 3, 2, 1)
    .gather(dropWhile(predicate))
    .toList();
IO.println("result = " + result);
```

```
result = [ONE, TWO, THREE, DONE]
```

### ایجاد Gatherer مرتب‌ساز بدون تکرار با Finisher

اجرای کد قبلی همان نتیجه‌ی قبل را به شما می‌دهد.

```
result = [4, 5, 4, 3, 2, 1]
```

این کد کار می‌کند چون کلاس ناشناس به عنوان نوع non-denotable کامپایل می‌شود، که تا زمانی که این متغیر را در متغیری با نوع غیرقابل استنباط قرار ندهید حفظ می‌شود. اینجا، نوع آرگومان `box` در خط ۴ توسط کامپایلر استنباط می‌شود، این نوع حفظ می‌شود و می‌توانید به فیلد کلاس ناشناس خود دسترسی داشته باشید.

با این حال، اگر نوع صریحی ارائه دهید، نوع non-denotable توسط کامپایلر استفاده نمی‌شود و از بین می‌رود. استفاده از کلاس‌های محلی متد ممکن است خواناتر باشد و همیشه کار می‌کند.

### حذف تکرارها در Stream

بیایید مثال دومی را بررسی کنیم که شامل پیاده‌سازی رفتاری شبیه [`distinct()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#distinct\(\)) است.

هر بار که عنصری مصرف می‌کنید، باید بررسی کنید آیا قبلاً دیده شده یا نه. و در آن صورت، نباید آن را به downstream ارسال کنید. می‌توانید از یک [`HashSet`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/HashSet.html) معمولی به عنوان state قابل تغییر خود استفاده کنید، بدون نیاز به بسته‌بندی یا thread-safe کردن آن، چون در یک thread واحد استفاده خواهد شد.

یکی از ویژگی‌های خوب متد [`Set.add()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Set.html#add\(E\)) این است که اگر شیء اضافه شده باشد `true` برمی‌گرداند، یعنی قبلاً در مجموعه نبوده، و اگر اضافه نشده باشد `false` برمی‌گرداند. پس می‌توانید در این مورد از این ویژگی استفاده کنید.

بیایید این Gatherer را ایجاد کنیم.

```java
<E> Gatherer<E, ?, E> distinct() {
    Supplier<HashSet<E>> initializer = HashSet::new;
    Gatherer.Integrator<HashSet<E>, E, E> integrator =
            (set, element, downstream) -> {
                if (set.add(element)) {
                    downstream.push(element);
                }
                return true;
            };
    Gatherer<E, ?, E> gatherer = Gatherer.ofSequential(initializer, integrator);
    return gatherer;
}

var result = Stream.of(1, 2, 3, 4, 5, 4, 3, 2, 1)
    .gather(distinct())
    .toList();
IO.println("result = " + result);
```

```
result = [one, six, two, five, four, seven, three]
```

### اصلاح Flat-Mapper

اجرای مثال قبلی خروجی زیر را چاپ می‌کند.

```
result = [1, 2, 3, 4, 5]
```

یک بار دیگر، `return true` در خط ۸ کد صحیح نیست، بعداً آن را اصلاح خواهید کرد.

 

## قطع یک Stream

قطع استریم کاری است که توسط چندین عملیات میانی انجام می‌شود، از جمله [`limit()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#limit\(long\)) و [`takeWhile()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#takeWhile\(java.util.function.Predicate\)).

فرض کنید لیستی با یک میلیون عنصر دارید و کد زیر را فراخوانی می‌کنید.

```java
var ints = List.of(/* 1M elements */);

var result = ints.stream()
    .map(/* some complex and costly mapping */)
    .limit(10)
    .toList();
```

```
result = [O, N, E, T, W, O]
```

### Finisher و وضعیت Rejecting Downstream

Gatherer API همیشه finisher را پس از اتمام ارسال عناصر به integrator فراخوانی می‌کند.

## Gatherer های موازی

### اجرا در استریم‌های موازی

Gatherer از [`Gatherer.of()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Gatherer.html#of\(java.util.stream.Gatherer.Integrator\)) می‌تواند موازی باشد. Gatherer از [`Gatherer.ofSequential()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Gatherer.html#ofSequential\(java.util.function.Supplier,java.util.stream.Gatherer.Integrator\)) فقط ترتیبی است.

حتی Gatherer ترتیبی در استریم موازی، از عملکرد موازی بخش‌های قبل و بعد بهره می‌برد. این ویژگی منحصربه‌فرد Gatherer API است.

### ایجاد Gatherer های موازی

سومین الگو `Gatherer.of(initializer, integrator, combiner, finisher)` state را بین thread‌ها اشتراک نمی‌گذارد و **combiner** برای ادغام state ها نیاز دارد.

```java
<E> Gatherer<E, ?, E> limit(long limit) {
    class Box {
        long counter = 0L;
    }
    Supplier<Box> initializer = Box::new;
    Gatherer.Integrator<Box, E, E> integrator =
            (box, element, downstream) -> {
                if (downstream.isRejecting()) {
                    return false;
                } else if (box.counter < limit) {
                    box.counter++;
                    return downstream.push(element);
                } else {
                    return false;
                }
            };
    Gatherer<E, ?, E> gatherer = Gatherer.ofSequential(initializer, integrator);
    return gatherer;
}
```

```
result = [one, six, two, five, four, seven, three]
```

## زنجیره‌ای کردن Gatherer ها

این کد به درستی کار می‌کند، اما بهترین چیزی نیست که می‌توانید بنویسید. سه اصل در مورد state *rejecting* downstream وجود دارد.

1.  Downstream جدید همیشه در state *non-rejecting* شروع می‌شود.
2.  Downstream فقط از non-rejecting به rejecting تغییر می‌کند. پس downstream ردکننده در آن state باقی می‌ماند.
3.  Downstream فقط هنگام ارسال عنصر می‌تواند این state را تغییر دهد.

با رعایت این سه اصل، خطوط اول integrator شما بی‌فایده می‌شوند.

```java
if (downstream.isRejecting()) {
    return false;
}
```

```
result = [THREE, FOUR, FIVE, SEVEN]
```

## ایجاد Gatherer ها با کلاس factory Gatherers

آخرین عنصر Stream API که باید بشناسید کلاس [`Gatherers`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Gatherers.html) است. پنج متود factory دارد.

### Folding

[`fold()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Gatherers.html#fold\(java.util.function.Supplier,java.util.function.BiFunction\)) عملیاتی مشابه `reduce()` اما بدون محدودیت‌های آن اجرا می‌کند.

```java
<E> Gatherer<E, ?, E> limit(long limit) {
    class Box {
        long counter = 0L;
    }
    Supplier<Box> initializer = Box::new;
    Gatherer.Integrator<Box, E, E> integrator =
            (box, element, downstream) -> {
                if (box.counter < limit) {
                    box.counter++;
                    return downstream.push(element);
                } else {
                    return false;
                }
            };
    Gatherer<E, ?, E> gatherer = Gatherer.ofSequential(initializer, integrator);
    return gatherer;
}

var result = Stream.of(1, 2, 3, 4, 5)
                   .gather(limit(3))
                   .toList();
IO.println("result = " + result);
```

```
result = {1234}
```

### Scanning

اجرای این کد نتیجه زیر را تولید می‌کند.

```
result = [1, 2, 3]
```

در خط ۱۰، یک عنصر دیگر ارسال می‌کنید، مقدار بازگردانده‌شده توسط فراخوانی [`downstream.push()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Gatherer.Downstream.html#push\(T\)) را دریافت می‌کنید و فوراً آن را به upstream خود منتقل می‌کنید. اگر boolean بازگردانده‌شده `false` باشد، این integrator دیگر فراخوانی نمی‌شود.

سپس، اگر به خط 12 برسید، به این معناست که عناصر کافی به downstream ارسال کرده‌اید و کار تمام شده. پس در هر صورت `false` برمی‌گردانید.

### اصلاح Gatherer متمایزساز

با در نظر گرفتن این موضوع، اکنون می‌توانید مثال‌های قبلی که با `return true` به عنوان placeholder رها شده بودند را اصلاح کنید. نسخه‌ی صحیح مثال Distinct به صورت زیر است، با فرض اینکه downstream شما نمی‌تواند در state ردکننده شروع شود.

```java
<E> Gatherer<E, ?, E> distinct() {
    Supplier<HashSet<E>> initializer = HashSet::new;
    Gatherer.Integrator<HashSet<E>, E, E> integrator =
            (set, element, downstream) -> {
                if (set.add(element)) {
                    return downstream.push(element);
                } else {
                    return true;
                }
            };
    Gatherer<E, ?, E> gatherer = Gatherer.ofSequential(initializer, integrator);
    return gatherer;
}

var result = Stream.of(1, 2, 3, 4, 5, 4, 3, 2, 1)
    .gather(distinct())
    .toList();
IO.println("result = " + result);
```

```
result = [{1}, {12}, {123}, {1234}]
```

### نگاشت همزمان

[`mapConcurrent()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Gatherers.html#mapConcurrent\(int,java.util.function.Function\)) عناصر را با virtual thread ها به صورت همزمان نگاشت می‌کند. تعداد thread های فعال با `maxConcurrency` کنترل می‌شود.

### Gatherer های پنجره‌ای

دو استراتژی پنجره وجود دارد:

#### پنجره ثابت

اجرای این مثال نتیجه زیر را تولید می‌کند.

```
result = [1, 2, 3, 4, 5]
```

از اصول Gatherer Limit پیروی می‌کند.

1.  هنگامی که نیاز به ارسال عنصر جدید دارید، آن را ارسال کنید و boolean بازگردانده‌شده توسط `downstream.push()` را منتقل کنید. اگر `false` برگردانید، integrator شما دیگر فراخوانی نمی‌شود.
2.  اگر عنصری که پردازش می‌کنید قبلاً دیده شده، آن را ارسال نکنید. اما ممکن است در آینده دوباره چیزی ارسال کنید. پس باید `true` برگردانید. نیازی به بررسی state ردکننده‌ی downstream نیست، چون می‌دانید `false` است. در واقع، integrator شما در حال حاضر فراخوانی شده، پس باید `false` باشد و `downstream.push()` را فراخوانی نکرده‌اید، پس نمی‌تواند تغییر کند.

در هر صورت، باید به یاد داشته باشید که وقتی `false` برمی‌گردانید، نباید تصمیم بگیرید دوباره `true` برگردانید. به عنوان downstream استریم upstream، باید از قانونی پیروی کنید که downstream هرگز نمی‌تواند از state غیرپذیرنده به state پذیرنده تغییر کند.

به یاد داشته باشید وقتی false برمی‌گردانید، integrator شما دیگر فراخوانی نمی‌شود.

### ارسال به Downstream ردکننده

اگر نادیده بگیرید downstream چه می‌گوید و به ارسال عناصر ادامه دهید چه اتفاقی می‌افتد؟ در واقع هیچ چیز. عناصری که ارسال می‌کنید به آرامی نادیده گرفته می‌شوند. Exception ای ایجاد نمی‌شود. فقط هدر دادن منابع و overhead ای است که می‌توانستید از آن اجتناب کنید. در برخی موارد این overhead می‌تواند بسیار پرهزینه باشد.

 

## ایجاد Integrator های Greedy

دو متد factory روی رابط [`Integrator`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Gatherer.Integrator.html) وجود دارد.

1.  [`Integrator.of()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Gatherer.Integrator.html#of\(java.util.stream.Gatherer.Integrator\)) که یک [`Gatherer.Integrator`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Gatherer.Integrator.html) ساده به عنوان پارامتر می‌گیرد.
2.  [`Integrator.ofGreedy()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Gatherer.Integrator.html#ofGreedy\(java.util.stream.Gatherer.Integrator.Greedy\)) که یک [`Gatherer.Integrator.Greedy`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Gatherer.Integrator.Greedy.html) به عنوان پارامتر می‌گیرد.

دو چیز وجود دارد که باید به یاد داشته باشید:

1.  [`Gatherer.Integrator.Greedy`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Gatherer.Integrator.Greedy.html) یک extension از [`Gatherer.Integrator`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Gatherer.Integrator.html) است.
2.  هر دو رابط را می‌توان با همان عبارات lambda پیاده‌سازی کرد.

پس می‌توانید موارد زیر را بنویسید. این دو integrator کاملاً معادل هم هستند.

```java
Gatherer.Integrator<Void, String, String> integrator1 =
    (_, element, downstream) -> downstream.push(element.toUpperCase());
Gatherer.Integrator<Void, String, String> integrator11 =
    Gatherer.Integrator.of(
        (_, element, downstream) -> downstream.push(element.toUpperCase()));
```

```
result = [[one, two], [three, four], [five]]
```

#### پنجره لغزنده

```java
Gatherer.Integrator.Greedy<Void, String, String> greedy1 =
    (_, element, downstream) -> downstream.push(element.toUpperCase());
Gatherer.Integrator.Greedy<Void, String, String> greedy11 =
    Gatherer.Integrator.ofGreedy(
        (_, element, downstream) -> downstream.push(element.toUpperCase()));
```

```
result = [[1, 2, 3], [2, 3, 4], [3, 4, 5], [4, 5, 6], [5, 6, 7], [6, 7, 8], [7, 8, 9]]
```

می‌توانید Gatherer های پنجره‌ای را با Gatherer های دیگر زنجیره‌ای کنید:

علاوه بر این، این چهار integrator به یک شکل کار می‌کنند. از نظر رفتاری، تفاوتی بین آن‌ها وجود ندارد.

تعریف integrator به عنوان *greedy* به این معناست که این integrator هرگز به تنهایی stream را قطع نمی‌کند. همیشه state ردکننده‌ی downstream‌ای که عناصر را به آن ارسال می‌کند را منتقل می‌کند، یا اگر چیزی ارسال نمی‌کند `true`. پس Gatherer API می‌تواند این موضوع را در نظر بگیرد و برخی بهینه‌سازی‌ها را برای اجرای gatherer شما فعال کند. اگر از قرارداد integrator greedy پیروی نکنید، کد شما ممکن است خطا دهد. اگر integrator ساده‌ای با رفتار greedy دارید، کد شما خطا نمی‌دهد اما ممکن است برخی فرصت‌های بهینه‌سازی را از دست بدهید.

پس در مرحله‌ی اول می‌توانید این رفتار greedy را نادیده بگیرید و به integrator های ساده پایبند بمانید. پس از راه‌اندازی pipeline پردازش داده‌ها، می‌توانید هر مرحله را بازبینی کنید و integrator های مربوطه را greedy کنید.

 

## اضافه کردن Finisher

مواردی وجود دارد که gatherer شما باید منتظر تمام عناصر upstream خود بماند تا ارسال عناصر به downstream را شروع کند. این مورد وقتی صدق می‌کند که نیاز به ایجاد gatherer‌ای برای مرتب‌سازی عناصر upstream خود دارید. نمی‌توانید تولید عناصر را شروع کنید مگر همه‌ی آن‌ها را دیده باشید.

چنین gatherer ای باید تمام عناصری که می‌بیند را به یک بافر داخلی اضافه کند. سپس وقتی عناصر دیگری به integrator ارسال نشد، این عناصر را به downstream ارسال کند. تا اینجا هیچ راه‌حلی برای این کار ندیده‌اید. هیچ چیزی به gatherer شما نمی‌گوید که عناصر دیگری از upstream نمی‌آیند. در واقع، upstream عناصر را به integrator gatherer شما ارسال می‌کند و وقتی عناصر دیگری نیست، اتفاقی نمی‌افتد.

به همین دلیل Gatherer API عنصر دیگری به شما می‌دهد، به نام *finisher*، که توسط پیاده‌سازی هنگامی که عناصر دیگری به integrator شما ارسال نمی‌شود فراخوانی می‌شود.

این finisher را می‌توان یک integrator ساده‌شده دید.

1.  State فعلی gatherer شما را می‌گیرد، اگر با ارائه‌ی initializer تعریف کرده باشید.
2.  عنصر فعلی استریم را نمی‌گیرد، فقط به این دلیل که وقتی فراخوانی می‌شود، دیگر عنصری وجود ندارد.
3.  Downstream را می‌گیرد تا بتوانید عناصر را به آن ارسال کنید.
4.  چیزی برنمی‌گرداند، چون پس از فراخوانی این finisher، در هر صورت اتفاقی نمی‌افتد.

پس finisher دو پارامتر می‌گیرد: state شما و downstream، و چیزی برنمی‌گرداند. توسط `BiConsumer<State, Downstream>` مدل‌سازی شده است.

### ایجاد Finisher بدون State

بیایید finisher ساده‌ای بنویسیم، در موردی که gatherer شما هیچ state داخلی قابل تغییری تعریف نمی‌کند.

اینجا یک mapping gatherer تعریف می‌کنیم و به دلیلی نیاز داریم "DONE" در انتهای استریم داشته باشیم. finisher شما یک biconsumer است، اما چون این gatherer هیچ state‌ای تعریف نمی‌کند، پارامتر اول از نوع [`Void`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Void.html) است و نادیده گرفته می‌شود.

```java
<E, R> Gatherer<E, ?, R> mapThenFinish(Function<E, R> mapper, Supplier<R> supplier) {
    Gatherer.Integrator<Void, E, R> integrator =
            (_, element, downstream) -> downstream.push(mapper.apply(element));
    BiConsumer<Void, Gatherer.Downstream<? super R>> finisher = 
        (_, downstream) -> downstream.push(supplier.get());
    Gatherer<E, ?, R> gatherer = Gatherer.of(
        integrator, finisher);
    return gatherer;
}

Gatherer<String, ?, String> gatherer = mapThenFinish(String::toUpperCase, () -> "DONE");
var result = Stream.of("one", "two", "three")
    .gather(gatherer)
    .toList();
IO.println("result = " + result);
```

```
result = [2.0, 3.0, 4.0, 5.0, 6.0, 7.0, 8.0]
```

اجرای کد قبلی نتیجه زیر را تولید می‌کند.

```
result = [ONE, TWO, THREE, DONE]
```

### ایجاد Gatherer مرتب‌ساز بدون تکرار با Finisher

مرتب‌سازی یک استریم نیاز به اضافه کردن تمام عناصر به بافر قبل از شروع ارسال آن‌ها به downstream دارد. این بافر همان state داخلی قابل تغییر gatherer شماست. نقش integrator ذخیره‌ی تمام عناصر در این بافر است. ارسال عناصر سپس توسط finisher انجام می‌شود.

سپس می‌توانید کد زیر را بنویسید. توجه کنید از [`TreeSet`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/TreeSet.html) استفاده می‌کنیم تا کد ساده‌تر شود، که اثر اضافه‌ی حذف تکرارها از استریم شما را نیز دارد.

```java
<E> Gatherer<E, ?, E> sort(Comparator<E> comparator) {
    Supplier<SequencedSet<E>> initializer = () -> new TreeSet<>(comparator);
    Gatherer.Integrator<SequencedSet<E>, E, E> integrator =
            (set, element, downstream) -> {
                set.add(element);
                return true;
            };
    BiConsumer<SequencedSet<E>, Gatherer.Downstream<? super E>> finisher =
            (set, downstream) ->
                set.stream()
                   .takeWhile(_ -> !downstream.isRejecting())
                   .forEach(downstream::push);
    Gatherer<E, SequencedSet<E>, E> gatherer = Gatherer.ofSequential(
            initializer, integrator, finisher
    );
    return gatherer;
}

Gatherer<String, ?, String> sort =
    sort(Comparator.comparing(String::length).thenComparing(Comparator.naturalOrder()));
var result = Stream.of("one", "two", "three", "four", "five", "six", "seven")
    .gather(sort)
    .toList();
IO.println("result = " + result);
```

اجرای این کد خروجی زیر را چاپ می‌کند.

```
result = [one, six, two, five, four, seven, three]
```

چند نکته در این gatherer ارزش توجه دارد.

1.  عناصر به [`TreeSet`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/TreeSet.html) اضافه می‌شوند تا مرتب باقی بمانند. همچنین تکرارها را حذف می‌کند.
2.  Integrator عنصری به downstream ارسال نمی‌کند. چون `downstream.push()` هرگز فراخوانی نمی‌شود، این downstream در state اصلی خود یعنی non-rejecting باقی می‌ماند.
3.  Finisher باید بعد از هر فراخوانی [`downstream.push()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Gatherer.Downstream.html#push\(T\)) بررسی کند آیا downstream هنوز عناصر را می‌پذیرد. استفاده از [`takeWhile()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#takeWhile\(java.util.function.Predicate\)) اینجا بسیار مفید است.

توجه کنید از الگوی زیر برای ارسال عناصر به downstream استفاده می‌کنیم. در واقع، کاری که باید انجام دهید این است: در حالی که در state non-rejecting است، عناصر را به downstream ارسال کنید. این را به لطف بیانگری Stream API می‌توانید به راحتی به این کد ترجمه کنید.

```java
set.stream()
   .takeWhile(_ -> !downstream.isRejecting())
   .forEach(downstream::push);
```

همچنین می‌توانید از الگوی زیر استفاده کنید که همان کار را به روش کارآمدتری انجام می‌دهد.

```java
set.stream()
   .allMatch(downstream::push);
```

### اصلاح Flat-Mapper

همچنین می‌توانید از مثال قبلی برای اصلاح نهایی flat-mapper که قبلاً درباره‌اش صحبت کردیم استفاده کنید. کد کامل و صحیح که با استریم‌های موازی، بستن stream و [`NullPointerException`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/NullPointerException.html) احتمالی سروکار دارد به صورت زیر است.

```java
<E, R, RR> Gatherer<E, ?, RR> fusing(
    Function<E, R> mapper, 
    Predicate<R> filter, 
    Function<R, Stream<RR>> flatMapper) {

    Gatherer.Integrator<Void, E, RR> integrator =
        (_, element, downstream) -> {
            var mapped = mapper.apply(element);
            if (filter.test(mapped)) {
                try (var flatMapped = flatMapper.apply(mapped)) {
                    return flatMapped == null || 
                           flatMapped.sequential().allMatch(downstream::push);                 
                }
            }
            return true;
        };
    Gatherer<E, ?, RR> gatherer = Gatherer.of(integrator);
    return gatherer;
}

Function<String, String> mapper = String::toUpperCase;
Predicate<String> filter = s -> s.length() == 3;
Function<String, Stream<String>> flatMapper =
    s -> s.chars().mapToObj(Character::toString);
Gatherer<String, ?, String> fusedGatherer = fusing(mapper, filter, flatMapper);
var result = Stream.of("one", "two", "three")
    .gather(fusedGatherer)
    .toList();
IO.println("result = " + result);
```

اجرای این کد نتیجه‌ی مشابهی تولید می‌کند.

```
result = [O, N, E, T, W, O]
```

### Finisher و وضعیت Rejecting Downstream

Gatherer API همیشه finisher شما را پس از اتمام ارسال عناصر به integrator فراخوانی می‌کند. ممکن است مواردی وجود داشته باشد که downstream به state ردکننده تغییر کرده باشد در حالی که integrator شما عناصر را به آن ارسال می‌کرده است. پس ممکن است انتخاب کنید ابتدا state ردکننده‌ی downstream خود را بررسی کنید، تا مطمئن شوید محاسبات پرهزینه‌ای در finisher خود بدون دلیل انجام نمی‌دهید. بررسی state ردکننده‌ی downstream در integrator شما بی‌فایده است، اما ممکن است در finisher مفید باشد.

```java
BiConsumer<SequencedSet<E>, Gatherer.Downstream<? super E>> finisher =
   (set, downstream) -> {
      if (!downstream.isRejecting()) {
         return set.stream()
                   .allMatch(downstream::push);
      }
   };
```

 

## Gatherer های موازی

### اجرا در استریم‌های موازی

یکی از ویژگی‌های شگفت‌انگیز Stream API این است که می‌توانید محاسبات خود را در تمام هسته‌های CPU خود توزیع کنید فقط با فراخوانی [`parallel()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#parallel\(\)) روی یک استریم موجود.

Gatherer ها از استریم‌های موازی به دو صورت پشتیبانی می‌کنند.

هنگامی که Gatherer ای با یکی از متدهای factory [`Gatherer.of()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Gatherer.html#of\(java.util.stream.Gatherer.Integrator\)) ایجاد می‌کنید، gatherer‌ای می‌سازید که می‌تواند به صورت موازی فراخوانی شود.

از طرف دیگر، هنگامی که از [`Gatherer.ofSequential()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Gatherer.html#ofSequential\(java.util.function.Supplier,java.util.stream.Gatherer.Integrator\)) استفاده می‌کنید، gatherer‌ای می‌سازید که از موازی‌سازی پشتیبانی نمی‌کند.

به چه معناست که به صورت موازی فراخوانی شود، یا از موازی‌سازی پشتیبانی نکند؟ در Stream API، اگر تصمیم بگیرید استریم خود را موازی کنید، تمام عملیات‌های استریم شما به صورت موازی در thread‌های مختلف اجرا می‌شوند. به زبان ساده: یک استریم موازی منبع داده‌های شما را به چند بخش تقسیم می‌کند و هر بخش در thread خودش، روی هسته‌های مختلف CPU شما پردازش می‌شود. پس از پردازش همه‌چیز، نتایج جزئی دارید که باید با هم ادغام شوند. پس هر عملیات میانی به صورت موازی اجرا می‌شود، بدون نیاز به هماهنگ‌سازی با آنچه در thread‌های دیگر اتفاق می‌افتد. استثناهایی وجود دارد، چون برخی عملیات‌های میانی نیاز به هماهنگ‌سازی دارند. این مورد درباره‌ی [`limit()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#limit\(long\))، [`takeWhile()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#takeWhile\(java.util.function.Predicate\))، [`distinct()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#distinct\(\))، [`sorted()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#sorted\(\)) و برخی دیگر صدق می‌کند.

این موضوع در مورد Gatherer API صدق نمی‌کند. اگر از gatherer در یک استریم موازی استفاده کنید، دو اتفاق می‌افتد.

1.  Gatherer شما از موازی‌سازی پشتیبانی می‌کند. در آن صورت، همه چیز به صورت موازی اجرا می‌شود، همان‌طور که انتظار دارید.
2.  Gatherer شما از موازی‌سازی پشتیبانی نمی‌کند، به آن *sequential gatherer* می‌گویند. شما آن را با یکی از متدهای [`Gatherer.ofSequential()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Gatherer.html#ofSequential\(java.util.function.Supplier,java.util.stream.Gatherer.Integrator\)) ایجاد کرده‌اید و چنین gatherer هایی فقط به صورت ترتیبی قابل استفاده هستند. در آن صورت، تمام عملیات‌ها قبل از فراخوانی [`gather()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#gather\(java.util.stream.Gatherer\)) شما به صورت موازی اجرا می‌شوند، درست مانند یک استریم موازی عادی، سپس gatherer شما در یک thread اجرا می‌شود و عناصر را به یک downstream ارسال می‌کند و بقیه‌ی استریم دوباره به صورت موازی اجرا می‌شود.

پس حتی اگر Gatherer ای دارید که به هر دلیلی از موازی‌سازی پشتیبانی نمی‌کند، همچنان می‌توانید از عملکرد ارائه‌شده توسط استریم‌های موازی بهره‌مند شوید. این ویژگی منحصربه‌فرد Gatherer API است.

### ایجاد Gatherer های موازی

سه الگو برای انتخاب جهت ایجاد Gatherer موازی دارید.

دو الگوی اول معادل الگوهای Gatherer های ترتیبی هستند.

1.  [`Gatherer.of(integrator)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Gatherer.html#of\(java.util.stream.Gatherer.Integrator\)). این الگو را قبلاً در این بخش دیده‌اید. Gatherer شما به هیچ state داخلی قابل تغییری اتکا نمی‌کند و به هیچ finisher‌ای نیاز ندارد. نسخه‌ی ترتیبی این متد وجود دارد: [`Gatherer.ofSequential(integrator)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Gatherer.html#ofSequential\(java.util.stream.Gatherer.Integrator\)).
2.  [`Gatherer.of(integrator, finisher)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Gatherer.html#of\(java.util.stream.Gatherer.Integrator,java.util.function.BiConsumer\)). این gatherer به state قابل تغییری نیاز ندارد و یک finisher دارد. این هم الگویی است که قبلاً در این بخش دیده‌اید. نسخه‌ی ترتیبی این متد نیز وجود دارد: [`Gatherer.ofSequential(integrator, finisher)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Gatherer.html#ofSequential\(java.util.stream.Gatherer.Integrator,java.util.function.BiConsumer\)).
3.  [`Gatherer.of(initializer,integrator,combiner,finisher)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Gatherer.html#of\(java.util.function.Supplier,java.util.stream.Gatherer.Integrator,java.util.function.BinaryOperator,java.util.function.BiConsumer\)). این الگویی است که اکنون پوشش خواهیم داد.

الگوی سوم state قابل تغییری را اعلام می‌کند. در Gatherer API این state قابل تغییر بین thread‌های مختلف استریم موازی شما اشتراک‌گذاری نمی‌شود. پس هر بار که Stream API gatherer را در یک thread اجرا می‌کند، نمونه‌ی جدیدی از این state قابل تغییر برای کار با این gatherer ایجاد می‌کند. از یک طرف کار شما را آسان‌تر می‌کند، چون نیازی به نگرانی درباره‌ی state قابل تغییر thread-safe ندارید، چون هرگز اشتراک‌گذاری نمی‌شود.

اما از طرف دیگر، به راهی برای ادغام این نمونه‌های مختلف با هم نیاز دارید، به یک نمونه‌ی واحد، پس از اتمام محاسبات. این موضوع متد factory مربوطه را کمی پیچیده‌تر می‌کند، چون باید پارامتر چهارمی به نام *combiner* ارائه دهید که بتواند دو نمونه از state قابل تغییر شما را ترکیب کند.

پس اکنون چهار پارامتر برای این متد factory وجود دارد.

1.  *Initializer* که یک [`Supplier`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/Supplier.html) است.
2.  *Integrator* که state قابل تغییر فعلی، عنصری که باید ادغام شود و downstream را می‌گیرد. این متد boolean برمی‌گرداند تا بگوید آیا پذیرش عناصر تمام شده یا نه.
3.  *Combiner* که دو نمونه از state قابل تغییر را می‌گیرد و یکی برمی‌گرداند. توسط [`BinaryOperator`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/BinaryOperator.html) مدل‌سازی شده. می‌تواند یکی از دو نمونه را برگرداند یا نمونه‌ی جدیدی ایجاد کند. این combiner بسته به تعداد دفعاتی که منبع داده‌های شما تقسیم شده، هر تعداد بار می‌تواند فراخوانی شود.
4.  *Finisher* که همان [`BiConsumer`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/BiConsumer.html)‌ای است که قبلاً درباره‌اش صحبت کردیم. این finisher فقط یک بار، در انتهای محاسبات شما فراخوانی می‌شود.

اگر به دلیلی به state داخلی قابل تغییر نیاز دارید اما نمی‌توانید combiner ایجاد کنید، Stream API نمی‌تواند gatherer شما را به صورت موازی اجرا کند، چون نمی‌تواند نمونه‌های این state قابل تغییر را با هم ترکیب کند. در آن صورت باید از یک sequential gatherer استفاده کنید.

بیایید Gatherer مرتب‌ساز خود را به Gatherer موازی تبدیل کنیم.

```java
<E> Gatherer<E, ?, E> sort(Comparator<E> comparator) {
    Supplier<SequencedSet<E>> initializer = () -> new TreeSet<>(comparator);
    Gatherer.Integrator<SequencedSet<E>, E, E> integrator =
            (set, element, downstream) -> {
                set.add(element);
                return true;
            };
    BinaryOperator<SequencedSet<E>> combiner = (set1, set2) -> {
        set1.addAll(set2);
        return set1;
    };
    BiConsumer<SequencedSet<E>, Gatherer.Downstream<? super E>> finisher =
            (set, downstream) -> {
                   if (!downstream.isRejecting()) {
                       set.stream()
                          .allMatch(downstream::push);
                   }
            };
    Gatherer<E, SequencedSet<E>, E> gatherer = Gatherer.of(
            initializer, integrator, combiner, finisher);
    return gatherer;
}

Gatherer<String, ?, String> sort =
    sort(Comparator.comparing(String::length).thenComparing(Comparator.naturalOrder()));
var result = Stream.of("one", "two", "three", "four", "five", "six", "seven")
    .parallel()
    .gather(sort)
    .toList();
IO.println("result = " + result);
```

اجرای کد قبلی خروجی زیر را چاپ می‌کند.

```
result = [one, six, two, five, four, seven, three]
```

 

## زنجیره‌ای کردن Gatherer ها

Gatherer API متد [`andThen()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Gatherer.html#andThen\(java.util.stream.Gatherer\)) را ارائه می‌دهد. می‌توانید gatherer های موجود را با این متد زنجیره‌ای کنید تا gatherer های بیشتری ایجاد کنید.

می‌توانید زنجیره‌ای کردن را در برخی Gatherer هایی که قبلاً در این بخش نوشتید ببینید.

```java
<E> Gatherer<E, ?, E> filtering(Predicate<E> filter) {
    Gatherer.Integrator<Void, E, E> integrator =
            (_, element, downstream) -> {
                if (filter.test(element)) {
                    return downstream.push(element);
                } else {
                    return true;
                }
            };
    Gatherer<E, ?, E> gatherer = Gatherer.of(integrator);
    return gatherer;
}

<E, R> Gatherer<E, ?, R> mapping(Function<E, R> mapper) {
    Gatherer.Integrator<Void, E, R> integrator =
            (_, element, downstream) -> downstream.push(mapper.apply(element));
    Gatherer<E, ?, R> gatherer = Gatherer.of(integrator);
    return gatherer;
}

Gatherer<String, ?, String> filter = filtering(s -> s.length() > 3);
Gatherer<String, ?, String> mapper = mapping(String::toUpperCase);
Gatherer<String, ?, String> filterThenMap = filter.andThen(mapper);
var result = Stream.of("one", "two", "three", "four", "five", "six", "seven")
    .gather(filterThenMap)
    .toList();
IO.println("result = " + result);
```

اجرای مثال قبلی خروجی زیر را چاپ می‌کند.

```
result = [THREE, FOUR, FIVE, SEVEN]
```

همان‌طور که تصور می‌کنید، محدودیت‌هایی روی Gatherer هایی که می‌خواهید زنجیره‌ای کنید وجود دارد. نوع عناصر تولیدشده توسط اولی باید با نوع عناصر پذیرفته‌شده توسط دومی مطابقت داشته باشد.

 

## ایجاد Gatherer ها با کلاس factory Gatherers

آخرین عنصر Stream API که باید بشناسید کلاس [`Gatherers`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Gatherers.html) است. پنج متود factory دارد که gatherer های آماده‌ی استفاده‌ای ایجاد می‌کنند که می‌توانید در برنامه‌ی خود استفاده کنید.

### Folding

متد [`fold()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Gatherers.html#fold\(java.util.function.Supplier,java.util.function.BiFunction\)) یک عملیات reduce را از چپ به راست پیاده‌سازی می‌کند، مفید برای مواردی که نمی‌توانید combiner بنویسید.

Folding شبیه کاهش یک استریم به نظر می‌رسد. اما عملیات کاهش نیاز دارد عملگر شما چندین ویژگی داشته باشد، از جمله associativity و در برخی موارد، عنصر همانی. وقتی عملیات کاهش شما عنصر همانی ندارد، متد معادل [`reduce()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#reduce\(java.util.function.BinaryOperator\)) optional برمی‌گرداند که در صورت کاهش یک استریم خالی خالی است.

Folding این محدودیت‌ها را ندارد. Folding فقط یک عملگر (در این مورد [`BiFunction`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/BiFunction.html)) روی عناصر شما اعمال می‌کند تا نتیجه تولید کند. همچنین یک [`Supplier`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/Supplier.html) برای شروع فرآیند می‌گیرد.

توجه کنید این gatherer folding شما را به عنوان یک عملیات میانی پیاده‌سازی می‌کند. پس استریمی دارید که فقط می‌تواند یک عنصر تولید کند. اگر نیاز دارید این عنصر را بگیرید، باید `findFirst().orElseThrow()` را روی آن فراخوانی کنید. اگر نیاز دارید داده‌ها را بیشتر پردازش کنید، شاید استفاده از collector راه‌حل خوبی باشد.

می‌توانید کد زیر را اجرا کنید تا این Gatherer را در عمل ببینید.

```java
var fold = Gatherers.<String, String>fold(
        () -> "{",
        (string, element) -> string + element);
var finish = Gatherer.<String, String>ofSequential(
        (_, element, downstream) -> {
            element += "}";
            return downstream.push(element);
        });
var result = Stream.of(1, 2, 3, 4)
        .map(Object::toString)
        .gather(fold.andThen(finish))
        .findFirst().orElseThrow();
IO.println("result = " + result);
```

اجرای کد قبلی خروجی زیر را چاپ می‌کند.

```
result = {1234}
```

### Scanning

متد factory [`scan()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Gatherers.html#scan\(java.util.function.Supplier,java.util.function.BiFunction\)) gatherer‌ای ایجاد می‌کند که با دو عنصر کار می‌کند.

1.  Supplier ای که یک مقدار اولیه ایجاد می‌کند.
2.  و یک [`BiFunction`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/BiFunction.html).

هر بار که upstream عنصر جدیدی به این gatherer ارسال می‌کند، [`BiFunction`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/BiFunction.html) را روی عنصر قبلی و این عنصر بعدی از upstream اعمال می‌کند و سپس نتیجه را به downstream ارسال می‌کند.

می‌توانید مثالی مشابه مثال *fold* بسازید. حتی اگر دو gatherer *fold* و *scan* مشابه به نظر برسند، یک تفاوت اصلی وجود دارد: gatherer *fold* فقط آخرین عنصر را به downstream ارسال می‌کند. پس به عنوان reducer در یک عملیات میانی عمل می‌کند. Gatherer *scan* تمام عناصر را هنگام پردازش ارسال می‌کند.

```java
var scan = Gatherers.<String, String>scan(
        () -> "{",
        (string, element) -> string + element);
var finish = Gatherer.<String, String>ofSequential(
        (_, element, downstream) -> {
            element += "}";
            return downstream.push(element);
        });
var result = Stream.of(1, 2, 3, 4)
        .map(Object::toString)
        .gather(scan.andThen(finish))
        .toList();
IO.println("result = " + result);
```

اجرای کد قبلی خروجی زیر را چاپ می‌کند.

```
result = [{1}, {12}, {123}, {1234}]
```

### نگاشت همزمان

متد factory [`mapConcurrent()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Gatherers.html#mapConcurrent\(int,java.util.function.Function\)) gatherer‌ای ایجاد می‌کند که می‌تواند داده‌های شما را به صورت همزمان نگاشت کند. gatherer تولیدشده موازی نیست، چون به صورت داخلی با متد factory [`Gatherer.ofSequential()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Gatherer.html#ofSequential\(java.util.function.Supplier,java.util.stream.Gatherer.Integrator,java.util.function.BiConsumer\)) ایجاد شده.

این gatherer تمام عناصری که می‌تواند را مصرف می‌کند و سپس آن‌ها را با [`Function`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/Function.html)‌ای که به عنوان آرگومان می‌دهید نگاشت می‌کند. هر نگاشت در یک virtual thread اجرا می‌شود که به طور خاص برای نگاشت این عنصر راه‌اندازی شده. تعداد virtual thread‌های فعال در هر لحظه توسط آرگومان `maxConcurrency` کنترل می‌شود.

### Gatherer های پنجره‌ای

دو متد factory آخر Gatherer هایی ایجاد می‌کنند که با پنجره‌ها کار می‌کنند. پنجره یک بازه از اندیس‌ها روی استریم شماست. فراخوانی یک windowing gatherer روی استریمی که مرتب نیست (در مفهوم [`ORDERED`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Spliterator.html#ORDERED)) بی‌معنی است، چون چندین اجرا روی داده‌های یکسان می‌تواند نتایج متفاوت و ناسازگار ایجاد کند.

راه‌های زیادی برای ایجاد چنین پنجره‌هایی وجود دارد. API دو مورد به شما می‌دهد.

1.  اولین مورد، *پنجره ثابت* نام دارد و استریمی از اندیس‌های غیرهمپوشان به شما می‌دهد: `[0,1,2], [3,4,5], [6,7,8], ...`. پس هیچ عنصری از یک پنجره به پنجره‌ی بعدی تکرار نمی‌شود. آخرین پنجره می‌تواند ناقص باشد، چون تعداد عناصری که upstream می‌تواند تولید کند ممکن است دقیقاً بر اندازه‌ی پنجره‌ی مورد نیاز شما بخش‌پذیر نباشد.
2.  دومین مورد، *پنجره لغزنده* نام دارد و استریمی به شما می‌دهد که اندیس اول هر پنجره با ۱ افزایش می‌یابد: `[0,1,2], [1,2,3], [2,3,4], ...`. تمام پنجره‌های این استریم طول یکسانی دارند.

#### پنجره ثابت

متد factory [`windowFixed(windowSize)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Gatherers.html#windowFixed\(int\)) gatherer‌ای ایجاد می‌کند که عناصر ارسال‌شده توسط upstream را در لیست‌های غیرقابل تغییر با اندازه‌ی `windowSize` ذخیره می‌کند. اندیس اولین عنصر هر لیست با `windowSize` افزایش می‌یابد. پس یک عنصر مشخص از upstream فقط یک بار در یک لیست غیرقابل تغییر ذخیره می‌شود. هر لیست وقتی آماده شد به downstream این gatherer ارسال می‌شود. لیست آخر تمام عناصر باقی‌مانده‌ی ارسال‌شده توسط upstream را شامل می‌شود. اگر خوش‌شانس باشید تعداد درست (`windowSize`) خواهد بود، اما کد شما نباید به آن اتکا کند.

بیایید مثال زیر را بنویسیم تا این Gatherer را در عمل ببینیم.

```java
var strings = List.of("one", "two", "three", "four", "five");

Gatherer<String, ?, List<String>> fixedWindow =
    Gatherers.windowFixed(2);

var result = strings.stream()
    .gather(fixedWindow)
    .toList();

IO.println("result = " + result);
```

اجرای کد قبلی خروجی زیر را چاپ می‌کند.همان‌طور که می‌بینید آخرین پنجره کوتاهتر از بقیه است، چون این استریم فقط پنج عنصر تولید می‌کند.

```
result = [[one, two], [three, four], [five]]
```

#### پنجره لغزنده

متد factory [`windowSliding(windowSize)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Gatherers.html#windowSliding\(int\)) gatherer‌ای ایجاد می‌کند که عناصر ارسال‌شده توسط upstream را در لیست‌های غیرقابل تغییر با اندازه‌ی `windowSize` ذخیره می‌کند. اندیس اولین عنصر هر لیست با ۱ افزایش می‌یابد. پس یک عنصر مشخص از upstream در `windowSize` لیست غیرقابل تغییر ذخیره می‌شود. این قانون برای آخرین عناصر upstream صدق نمی‌کند. هر لیست وقتی آماده شد به downstream این gatherer ارسال می‌شود. لیست آخر تعداد عناصر یکسانی با سایر لیست‌ها دارد. پس آخرین عنصر ارسال‌شده توسط upstream فقط در آخرین لیست غیرقابل تغییر ارسال‌شده به downstream وجود دارد.

می‌توانید اولین مثال ساده را برای دیدن این Gatherer در عمل بنویسید.

```java
var strings = List.of(1, 2, 3, 4, 5, 6, 7, 8, 9);

Gatherer<Integer, ?, List<Integer>> createSlidingWindows =
    Gatherers.windowSliding(3);

var result = strings.stream()
    .gather(createSlidingWindows)
    .toList();

IO.println("result = " + result);
```

اجرای مثال قبلی خروجی زیر را چاپ می‌کند.

```
result = [[1, 2, 3], [2, 3, 4], [3, 4, 5], [4, 5, 6], [5, 6, 7], [6, 7, 8], [7, 8, 9]]
```

توجه کنید برای این Gatherer، تمام پنجره‌های تولیدشده اندازه‌ی یکسانی دارند، تا زمانی که upstream عناصر بیشتری از اندازه‌ی پنجره‌ی انتخابی شما تولید کند.

چون عناصر استریم gather شده خود لیست هستند، می‌توانید آن‌ها را بیشتر با Stream API پردازش کنید. بیایید این کار را با ایجاد gatherer‌ای که میانگین هر پنجره را محاسبه می‌کند، با ترکیب دو gatherer انجام دهیم.

```java
var strings = List.of(1, 2, 3, 4, 5, 6, 7, 8, 9);

Gatherer<Integer, ?, List<Integer>> createSlidingWindows =
    Gatherers.windowSliding(3);
Gatherer<List<Integer>, ?, Double> averagingDouble =
    Gatherer.of(
        (_, element, downstream) -> {
            var optAverage = element.stream()
                .mapToInt(i -> i)
                .average();
            if (optAverage.isPresent()) {
                return downstream.push(optAverage.getAsDouble());
            } else {
                return true;
            }
        }
    );

var result = strings.stream()
    .gather(createSlidingWindows.andThen(averagingDouble))
    .toList();

IO.println("result = " + result);
```

اجرای کد قبلی خروجی زیر را چاپ می‌کند.

```
result = [2.0, 3.0, 4.0, 5.0, 6.0, 7.0, 8.0]
```
