---
title: "عملیات میانی"
section: "Stream"
document: "Java"
order: 3
---

# عملیات میانی

## استفاده از Flatmap و MapMulti برای اعتبارسنجی تبدیل عناصر

عملیات [`flatMap`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#flatMap\(java.util.function.Function\)) می‌تواند برای اعتبارسنجی تبدیل عناصر استریم استفاده شود.

فرض کنید استریمی از رشته‌های کاراکتر دارید که اعداد صحیح را نشان می‌دهند و باید آن‌ها را با [`Integer.parseInt()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Integer.html#parseInt\(java.lang.String\)) به عدد صحیح تبدیل کنید. متأسفانه برخی از این رشته‌ها خراب هستند: شاید خالی، null یا دارای کاراکترهای اضافی در انتهایشان باشند. همه‌ی این‌ها باعث خطا در تحلیل با [`NumberFormatException`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/NumberFormatException.html) می‌شوند. البته می‌توانید سعی کنید این استریم را با predicates فیلتر کنید تا رشته‌های خراب حذف شوند، اما امن‌ترین راه استفاده از الگوی try-catch است.

سعی در استفاده از filter راه درستی نیست. predicate‌ای که می‌نویسید به صورت زیر خواهد بود.

```java
Predicate<String> isANumber = s -> {
    try {
        int i = Integer.parseInt(s);
        return true;
    } catch (NumberFormatException e) {
        return false;
    }
};
```

عیب اول این است که برای دیدن اینکه کار می‌کند یا نه باید واقعاً تبدیل را انجام دهید. سپس باید دوباره در تابع نگاشت خود که بعداً اجرا می‌شود این کار را انجام دهید: این کار را نکنید!

عیب دوم این است که بازگشت از بلوک catch **هرگز ایده‌ی خوبی نیست**.

آنچه واقعاً نیاز دارید این است: وقتی عدد صحیح درستی در این رشته وجود دارد یک عدد صحیح برگردانید و اگر رشته خراب است هیچ چیزی برگردانید. این کار با یک flatmapper انجام می‌شود. در صورتی که رشته‌ی کاراکتر شما نمایانگر یک عدد صحیح باشد، استریمی با نتیجه برمی‌گردانید. در غیر این صورت، می‌توانید یک استریم خالی برگردانید.

پس می‌توانید تابع زیر را بنویسید.

```java
List<String> strings = List.of("one", "two", "three", "four");

Function<String, Integer> toLength = String::length;

Stream<Integer> ints = strings.stream()
                              .map(toLength);

IO.println("Done processing");
```

اجرای این کد نتیجه زیر را تولید می‌کند. تمام رشته‌های معیوب به آرامی حذف شده‌اند.

```
ints = [1, 2, 3]
```

این استفاده از flatmap خوب کار می‌کند، اما overhead دارد: برای هر عنصر از استریمی که باید پردازش کنید یک استریم ایجاد می‌شود. از Java SE 16 به بعد، متدی به Stream API اضافه شده دقیقاً برای مدیریت این مورد. این متد [`mapMulti()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#mapMulti\(java.util.function.BiConsumer\)) نامیده می‌شود و یک [`BiConsumer`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/BiConsumer.html) به عنوان آرگومان می‌گیرد.

این [`BiConsumer`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/BiConsumer.html) دو آرگومان مصرف می‌کند:

-   عنصر استریم که باید نگاشت شود
-   یک [`Consumer`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/Consumer.html) که این [`BiConsumer`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/BiConsumer.html) باید نتیجه‌ی نگاشت را با آن فراخوانی کند

فراخوانی consumer با یک عنصر، آن عنصر را به استریم نتیجه اضافه می‌کند. در صورت عدم امکان نگاشت، biconsumer این consumer را فراخوانی نمی‌کند و عنصری اضافه نمی‌شود.

بیایید الگوی خود را با این متد [`mapMulti()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#mapMulti\(java.util.function.BiConsumer\)) بازنویسی کنیم.

```java
List<String> strings = List.of("one", "two", "three", "four");

List<Integer> lengths = strings.stream()
                               .map(String::length)
                               .toList();

IO.println("lengths = " + lengths);
```

اجرای این کد نتیجه مشابه قبلی را تولید می‌کند. تمام رشته‌های معیوب به آرامی حذف شده‌اند، اما این بار هیچ استریم دیگری ایجاد نشده.

```
ints = [1, 2, 3]
```

برای استفاده از این متد، باید نوع [`Consumer`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/Consumer.html) مورد استفاده برای اضافه کردن عناصر به استریم نتیجه را به کامپایلر بگویید.

این کار به دو روش قابل انجام است.

1.  می‌توانید نوع صریحی به آرگومان‌های [`BiConsumer`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/BiConsumer.html) که به [`mapMulti()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#mapMulti\(java.util.function.BiConsumer\)) می‌دهید ارائه دهید. این احتمالاً ساده‌ترین راه استفاده از این متد است.
2.  اما می‌توانید از این نحو خاص استفاده کنید که نوع را قبل از فراخوانی [`mapMulti()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#mapMulti\(java.util.function.BiConsumer\)) قرار می‌دهید. نحوی نیست که زیاد در کد جاوا ببینید. هم در بافت static و هم غیرstatic قابل استفاده است.

اگر از مشخص کردن این نوع صرف‌نظر کنید، چون کامپایلر نمی‌تواند نوع استریم بازگشتی از فراخوانی `mapMulti()` را استنباط کند، آن را `Stream<Object>` فرض می‌کند.

## حذف تکرارها و مرتب‌سازی یک Stream

Stream API دو متد دارد، [`distinct()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#distinct\(\)) و [`sorted()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#sorted\(\))، که به سادگی تکرارها را تشخیص و حذف و عناصر استریم شما را مرتب می‌کنند. متد [`distinct()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#distinct\(\)) از متدهای [`hashCode()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html#hashCode\(\)) و [`equals()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html#equals\(java.lang.Object\)) برای تشخیص تکرارها استفاده می‌کند. متد [`sorted()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#sorted\(\)) یک overload دارد که یک comparator می‌گیرد. اگر comparator ارائه ندهید، Stream API فرض می‌کند عناصر استریم شما comparable هستند. اگر نباشند، [`ClassCastException`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/ClassCastException.html) ایجاد می‌شود.

شاید از بخش قبلی این آموزش به یاد داشته باشید که یک استریم قرار است شیئی خالی باشد که هیچ داده‌ای ذخیره نمی‌کند. چندین استثنا برای این قانون وجود دارد و این دو متد از آن‌ها هستند.

در واقع، برای تشخیص تکرارها، متد [`distinct()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#distinct\(\)) باید عناصر استریم شما را ذخیره کند. این کار را در یک [`Set`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Set.html) داخلی انجام می‌دهد. همان مورد برای متد [`sorted()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#sorted\(\)) صادق است. این متد باید تمام عناصر شما را ذخیره و سپس آن‌ها را در یک بافر داخلی مرتب کند قبل از ارسال به مرحله‌ی بعدی پایپلاین پردازش شما.

`distinct()` می‌تواند روی استریم‌های نامتناهی (بی‌نهایت) کار کند، `sorted()` **نمی‌تواند**.

## محدود کردن و رد شدن از عناصر یک Stream

Stream API دو راه برای انتخاب عناصر یک استریم به شما می‌دهد: بر اساس ایندکس، یا با یک predicate.

راه اول استفاده از متدهای [`skip()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#skip\(long\)) و [`limit()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#limit\(long\)) است. نکته‌ی مهم این است که هر بار که یک متد میانی روی استریم فراخوانی می‌شود، **استریم جدیدی ایجاد می‌شود**. بنابراین اگر `limit()` را بعد از `skip()` فراخوانی کنید، عناصر را روی استریم جدید بشمارید.

فرض کنید استریمی از تمام اعداد صحیح از 1 دارید. باید اعداد صحیح بین 3 و 8 را از یک استریم اعداد صحیح انتخاب کنید. شاید وسوسه شوید `skip(2).limit(8)` فراخوانی کنید. متأسفانه این نحوه‌ی کار استریم‌ها نیست. فراخوانی دوم `limit(8)` روی استریمی عمل می‌کند که از 3 شروع می‌شود، پس اعداد صحیح تا 11 را انتخاب می‌کند، که آنچه نیاز دارید نیست. کد صحیح به صورت زیر است.

```java
List<String> strings = List.of("one", "two", "three", "four");

IntSummaryStatistics stats = strings.stream()
                                    .mapToInt(String::length)
                                    .summaryStatistics();

IO.println("stats = " + stats);
```

این کد خروجی زیر را چاپ می‌کند.

```
result = [3, 4, 5, 6, 7]
```

درک این موضوع مهم است که `skip(2)` روی استریمی فراخوانی شده که عناصر `1, 2, 3, ...` را پردازش می‌کند و استریم دیگری تولید می‌کند که عناصر `3, 4, 5, 6, ...` را پردازش می‌کند.

پس `limit(5)` 5 عنصر اول آن استریم را انتخاب می‌کند، یعنی `3, 4, 5, 6, 7`.

Java SE 9 دو متد دیگر در این حوزه معرفی کرد. به جای رد شدن و محدود کردن عناصر بر اساس ایندکس آن‌ها در استریم، این کار را بر اساس مقدار یک predicate انجام می‌دهد.

-   [`dropWhile(predicate)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#dropWhile\(java.util.function.Predicate\)) عناصر پردازش‌شده توسط استریم را تا زمانی که اعمال predicate روی آن‌ها false شود حذف می‌کند. در آن نقطه، تمام عناصر پردازش‌شده توسط آن استریم به استریم بعدی منتقل می‌شوند.
-   [`takeWhile(predicate)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#takeWhile\(java.util.function.Predicate\)) برعکس عمل می‌کند: عناصر را تا زمانی که اعمال predicate روی آن‌ها false شود به استریم بعدی منتقل می‌کند.

توجه کنید این متدها مانند در عمل می‌کنند. وقتی [`dropWhile()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#dropWhile\(java.util.function.Predicate\)) در را برای عبور عناصر باز کرد، آن را نمی‌بندد. وقتی [`takeWhile()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#takeWhile\(java.util.function.Predicate\)) در را بست نمی‌تواند دوباره باز کند.

توجه کنید این متدها فقط روی استریم‌های [`ORDERED`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Spliterator.html#ORDERED) معنادار هستند. اگر آن‌ها را روی استریمی استفاده کنید که [`ORDERED`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Spliterator.html#ORDERED) نیست، استریم بعدی ممکن است هر زیرمجموعه‌ای از عناصر upstream را دریافت کند.

## اتصال Stream ها

Stream API الگوهای متعددی برای اتصال چند استریم به یک استریم واحد ارائه می‌دهد. بدیهی‌ترین روش استفاده از متد factory [`concat()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#concat\(java.util.stream.Stream,java.util.stream.Stream\)) است.

این متد دو استریم می‌گیرد و استریمی با عناصر تولیدشده توسط استریم اول و به دنبال آن عناصر استریم دوم تولید می‌کند.

شاید بپرسید چرا این متد vararg نمی‌گیرد تا اتصال تعداد دلخواهی از استریم‌ها ممکن شود.

دلیل این است که استفاده از این متد تا زمانی که دو استریم برای اتصال دارید OK است. اگر بیش از دو دارید، JavaDoc API توصیه می‌کند از الگوی دیگری بر اساس استفاده از flatmap استفاده کنید.

بیایید در یک مثال ببینیم چگونه کار می‌کند.

```java
List<String> strings = List.of("one", "two", "three", "four");

long count = strings.stream()
                    .map(String::length)
                    .filter(length -> length == 3)
                    .count();

IO.println("count = " + count);
```

اجرای این کد نتیجه زیر را تولید می‌کند:

```
concat  = [1, 2, 3, 4, 5, 6]
flatMap = [1, 2, 3, 4, 5, 6, 7, 8, 9]
```

دلیل اینکه بهتر است از روش [`flatMap()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#flatMap\(java.util.function.Function\)) استفاده کنید این است که [`concat()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#concat\(java.util.stream.Stream,java.util.stream.Stream\)) در حین اتصال استریم‌های واسطه‌ای ایجاد می‌کند. با استفاده از [`Stream.concat()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#concat\(java.util.stream.Stream,java.util.stream.Stream\))، استریم جدیدی برای اتصال دو استریم شما ایجاد می‌شود. اگر نیاز به اتصال سه استریم دارید، در نهایت یک استریم اول برای اتصال اول و دومی برای اتصال دوم ایجاد می‌کنید. بنابراین هر اتصال به استریمی نیاز دارد که در انتهای عملیات دور انداخته می‌شود.

با الگوی flatmap، فقط یک استریم واحد برای نگهداری تمام استریم‌هایتان ایجاد می‌کنید و flatmap را انجام می‌دهید. overhead بسیار کمتر است.

تفاوت ظریفی بین استریم تولیدشده توسط الگوی concat و flatmap وجود دارد. اگر اندازه‌ی منبع دو استریمی که متصل می‌کنید مشخص باشد، اندازه‌ی استریم نتیجه نیز مشخص است. در واقع، به سادگی مجموع دو استریم متصل‌شده است.

استفاده از flatmap روی یک استریم ممکن است تعداد نامعلومی عنصر برای پردازش در استریم نتیجه ایجاد کند. Stream API از تعداد عناصری که در استریم نتیجه پردازش خواهند شد ردیابی خود را از دست می‌دهد.

به عبارت دیگر: concat یک استریم [`SIZED`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Spliterator.html#SIZED) تولید می‌کند، در حالی که flatmap این‌طور نیست.

## اشکال‌زدایی Stream ها

گاهی مفید است عناصر پردازش‌شده توسط یک استریم را در زمان اجرا بررسی کنید. Stream API برای این کار متدی دارد: [`peek()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#peek\(java.util.function.Consumer\)). این متد برای اشکال‌زدایی پایپلاین پردازش داده شما در نظر گرفته شده. نباید این متد را در کد production خود استفاده کنید.

> باید به شدت از استفاده از متد peek() برای انجام برخی effect های جانبی در برنامه خود خودداری کنید.

این متد یک consumer به عنوان آرگومان می‌گیرد که توسط API روی هر عنصر استریم فراخوانی می‌شود. بیایید این متد را عملی ببینیم.

```java
record City(String name, int population) {}
record Country(String name, List<City> cities) {}

City newYork= new City("New York", 8_258); 
City losAngeles = new City("Los Angeles", 3_821);
Country usa = new Country("USA", List.of(newYork, losAngeles));

City london = new City("London", 8_866); 
City manchester = new City("Manchester", 568);
Country uk = new Country("United Kingdom", List.of(london, manchester));

City paris = new City("Paris", 2_103); 
City marseille = new City("Marseille", 877);
Country france = new Country("France", List.of(paris, marseille));

List<Country> countries = List.of(usa, uk, france);

int totalPopulation = 0;
for (Country country: countries) {
    for (City city: country.cities()) {
        totalPopulation += city.population();
    }
}

IO.println("Total population = " + totalPopulation);
```

اگر این کد را اجرا کنید، خروجی زیر را در کنسول خود خواهید دید.

```
Starting with = one
Starting with = two
Filtered = two
Mapped = TWO
Starting with = three
Filtered = three
Mapped = THREE
Starting with = four
result = [TWO, THREE]
```

بیایید این خروجی را تحلیل کنیم.

1.  اولین عنصری که پردازش می‌شود *one* است. می‌بینید که فیلتر شده.
2.  دومی *two* است. این عنصر از فیلتر عبور کرده و سپس به حروف بزرگ نگاشت شده. سپس به لیست نتیجه اضافه شده.
3.  سومی *three* است که آن هم از فیلتر عبور کرده و به حروف بزرگ نگاشت شده قبل از اضافه شدن به لیست نتیجه.
4.  چهارمی و آخری *four* است که توسط مرحله‌ی فیلتر رد شده.

نکته‌ای که قبلاً در این آموزش دیدید و اکنون واضح است: استریم تمام عناصرش را یکی‌یکی از ابتدا تا انتهای استریم پردازش می‌کند. این قبلاً ذکر شده بود و اکنون می‌توانید آن را عملی ببینید.

می‌توانید ببینید این الگوی `peek(IO::println)` برای پیگیری عناصر پردازش‌شده توسط استریم بدون نیاز به اشکال‌زدایی کد بسیار مفید است. اشکال‌زدایی یک استریم سخت است چون باید مراقب باشید breakpoint های خود را کجا قرار دهید. اکثر اوقات، قرار دادن breakpoint ها روی پردازش استریم شما را به پیاده‌سازی رابط [`Stream`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html) هدایت می‌کند. این آن چیزی نیست که نیاز دارید. بیشتر اوقات باید این breakpoint ها را در کد عبارات lambda خود قرار دهید.

```java
record City(String name, int population) {}
record Country(String name, List<City> cities) {}

City newYork= new City("New York", 8_258);
City losAngeles = new City("Los Angeles", 3_821);
Country usa = new Country("USA", List.of(newYork, losAngeles));

City london = new City("London", 8_866); 
City manchester = new City("Manchester", 568);
Country uk = new Country("United Kingdom", List.of(london, manchester));

City paris = new City("Paris", 2_103); 
City marseille = new City("Marseille", 877);
Country france = new Country("France", List.of(paris, marseille));

List<Country> countries = List.of(usa, uk, france);

int totalPopulation =
  countries.stream()
           .flatMap(country -> country.cities().stream())
           .mapToInt(City::population)
           .sum();
IO.println("Total population = " + totalPopulation);
```

نتیجه مشابه قبل و به صورت زیر است.

```
Total population = 24493
```
