---
title: "Functional Interfaceها"
section: "عبارات Lambda"
document: "Java"
order: 2
---

# Functional Interfaceها

معرفی Lambda Expressionها در جاوا SE 8 همراه با بازنویسی بزرگی از API جاوا بود. کلاس‌های بیشتری در JDK 8 پس از معرفی Lambda به‌روزرسانی شدند تا JDK 5 پس از معرفی Generics.

به لطف تعریف بسیار ساده‌ی *Functional Interface*ها، Interfaceهای موجود زیادی بدون نیاز به تغییر *Functional* شدند. همین موضوع درباره کد موجود شما هم صادق است: اگر Interfaceهایی در برنامه‌تان دارید که قبل از جاوا SE 8 نوشته شده‌اند، ممکن است بدون نیاز به دست زدن، Functional شوند و امکان پیاده‌سازی آن‌ها با Lambda فراهم شود.

\---

## آشنایی با پکیج `java.util.function`

JDK 8 همچنین پکیج جدیدی معرفی می‌کند: [`java.util.function`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/package-summary.html) با Functional Interfaceهایی برای استفاده در برنامه‌تان. این Functional Interfaceها به‌طور گسترده در API جاوا هم استفاده می‌شوند، به‌ویژه در Collections Framework و Stream API. این پکیج در ماژول [`java.base`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/module-summary.html) قرار دارد.

با کمی بیش از ۴۰ Interface، این پکیج در نگاه اول ممکن است کمی ترسناک به نظر برسد. معلوم می‌شود حول چهار Interface اصلی سازمان‌دهی شده. درک آن‌ها کلید درک بقیه است.

\---

## ایجاد یا فراهم کردن اشیا با `Supplier<T>`

### پیاده‌سازی Interface `Supplier<T>`

اولین Interface، Interface [`Supplier<T>`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/Supplier.html) است. به طور خلاصه، Supplier هیچ آرگومانی نمی‌گیرد و شی‌ای برمی‌گرداند.

باید واقعاً بگوییم: Lambda‌ای که Interface Supplier را پیاده‌سازی می‌کند هیچ آرگومانی نمی‌گیرد و شی‌ای برمی‌گرداند. میانبر زدن چیزها را به یاد ماندنی‌تر می‌کند، تا زمانی که گیج‌کننده نباشد.

این Interface واقعاً ساده است: متد default یا static ندارد، فقط یک متد ساده‌ی [`get()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/Supplier.html#get\(\)) دارد:

```java
@FunctionalInterface
public interface Supplier<T> {

    T get();
}
```

Lambda زیر پیاده‌سازی این Interface است:

```java
Supplier<String> supplier = () -> "Hello Duke!";`
```

این Lambda Expression فقط رشته‌ی کاراکتر `Hello Duke!` را برمی‌گرداند. همچنین می‌توانید Supplier‌ای بنویسید که هر بار فراخوانی شود شی جدیدی برگرداند:

```java
Random random = new Random(314L);
Supplier<Integer> newRandom = () -> random.nextInt(10);

for (int index = 0; index < 5; index++) {
    IO.println(newRandom.get() + " ");
}
```

فراخوانی متد [`get()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/Supplier.html#get\(\)) این Supplier، [`random.nextInt()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Random.html#nextInt\(\)) را فراخوانی می‌کند و عدد صحیح تصادفی تولید می‌کند. چون بذر این مولد تصادفی روی مقدار `314L` ثابت است، باید اعداد صحیح تصادفی زیر را ببینید:

```
1
3
5
3
0
2
```

توجه کنید این Lambda متغیری از حوزه‌ی محصورکننده را Capture می‌کند: `random` و این متغیر را *effectively final* می‌کند.

### استفاده از `Supplier<T>`

توجه کنید چگونه با Supplier `newRandom` در مثال قبلی عدد تصادفی تولید کردید:

```java
for (int index = 0; index < 5; index++) {
    IO.println(newRandom.get() + " ");
}
```

فراخوانی متد [`get()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/Supplier.html#get\(\)) Interface [`Supplier`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/Supplier.html) Lambda شما را فراخوانی می‌کند.

### استفاده از Supplierهای تخصصی

Lambda Expressionها برای پردازش داده در برنامه‌ها استفاده می‌شوند. سرعت اجرای Lambda Expression در JDK بسیار حیاتی است. هر چرخه‌ی CPU که قابل صرفه‌جویی باشد باید صرفه‌جویی شود، چون ممکن است بهینه‌سازی قابل‌توجهی در برنامه‌ی واقعی باشد.

طبق این اصل، API جاوا نسخه‌های تخصصی و بهینه‌شده‌ی Interface [`Supplier<T>`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/Supplier.html) را هم ارائه می‌دهد.

ممکن است متوجه شده باشید مثال دوم ما نوع [`Integer`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Integer.html) را تأمین می‌کند، در حالی که متد [`Random.nextInt()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Random.html#nextInt\(\)) یک `int` برمی‌گرداند. پس در کدی که نوشتید، دو اتفاق در زیر پرده می‌افتد:

-   `int` برگردانده‌شده توسط [`Random.nextInt()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Random.html#nextInt\(\)) ابتدا توسط مکانیزم Auto-Boxing به [`Integer`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Integer.html) Boxing می‌شود؛
-   سپس این [`Integer`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Integer.html) هنگام اختصاص به متغیر `nextRandom` توسط مکانیزم Auto-Unboxing Unbox می‌شود.

Auto-Boxing مکانیزمی است که طبق آن مقدار `int` مستقیماً به شی [`Integer`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Integer.html) اختصاص داده می‌شود:

```java
int i = 12;
Integer integer = i;
```

در زیر پرده، شی‌ای برای شما ایجاد می‌شود که آن مقدار را بسته‌بندی می‌کند.

Auto-Unboxing عکس آن را انجام می‌دهد. می‌توانید [`Integer`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Integer.html) را به مقدار `int` با Unbox کردن مقدار داخلی [`Integer`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Integer.html) اختصاص دهید:

```java
Integer integer = Integer.valueOf(12);
int i = integer;
```

این Boxing / Unboxing رایگان نیست. بیشتر اوقات، این هزینه در مقایسه با کارهای دیگر برنامه‌تان مثل دریافت داده از پایگاه داده یا سرویس راه‌دور کوچک است. اما در برخی موارد ممکن است این هزینه قابل قبول نباشد و نیاز به اجتناب از پرداخت آن داشته باشید.

خبر خوب: JDK با Interface [`IntSupplier`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/IntSupplier.html) راه‌حلی ارائه می‌دهد:

```java
@FunctionalInterface
public interface IntSupplier {

    int getAsInt();
}
```

توجه کنید می‌توانید از همان کد برای پیاده‌سازی این Interface استفاده کنید:

```java
Random random = new Random(314L);
IntSupplier newRandom = () -> random.nextInt();
```

تنها تغییر در کد برنامه‌تان این است که باید [`getAsInt()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/IntSupplier.html#getAsInt\(\)) را به جای [`get()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/Supplier.html#get\(\)) فراخوانی کنید:

```java
for (int i = 0; i < 5; i++) {
    int nextRandom = newRandom.getAsInt();
    IO.println("next random = " + nextRandom);
}
```

نتیجه‌ی اجرای این کد یکسان است، اما این بار هیچ Boxing / Unboxing‌ای رخ نداده: این کد عملکرد بهتری نسبت به کد قبلی دارد.

JDK چهار Supplier تخصصی ارائه می‌دهد تا Boxing / Unboxing غیرضروری در برنامه‌تان اجتناب شود: [`IntSupplier`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/IntSupplier.html)، [`BooleanSupplier`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/BooleanSupplier.html)، [`LongSupplier`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/LongSupplier.html) و [`DoubleSupplier`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/DoubleSupplier.html).

> نسخه‌های تخصصی بیشتری از Functional Interfaceها برای مدیریت انواع اولیه خواهید دید. قرارداد نام‌گذاری ساده‌ای برای متدهای abstract آن‌ها وجود دارد: نام متد abstract اصلی ([`get()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/Supplier.html#get\(\)) در مورد Supplier) را بگیرید و نوع بازگشتی را اضافه کنید. پس برای Interfaceهای Supplier داریم: [`getAsBoolean()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/BooleanSupplier.html#getAsBoolean\(\))، [`getAsInt()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/IntSupplier.html#getAsInt\(\))، [`getAsLong()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/LongSupplier.html#getAsLong\(\))، و [`getAsDouble()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/DoubleSupplier.html#getAsDouble\(\)).

\---

## مصرف اشیا با `Consumer<T>`

### پیاده‌سازی و استفاده از Consumerها

دومین Interface، Interface [`Consumer<T>`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/Consumer.html) است. Consumer عکس Supplier عمل می‌کند: آرگومانی می‌گیرد و چیزی برنمی‌گرداند.

Interface کمی پیچیده‌تر است: Default Methodهایی در آن وجود دارد که بعداً در این آموزش پوشش داده می‌شود. روی متد abstract آن تمرکز کنیم:

```java
@FunctionalInterface
public interface Consumer<T> {

    void accept(T t);

    // default methods removed
}
```

قبلاً Consumerها را پیاده‌سازی کرده‌اید:

```java
Consumer<String> printer = s -> IO.println(s);
```

می‌توانید مثال قبلی را با این Consumer به‌روزرسانی کنید:

```java
for (int i = 0; i < 5; i++) {
    int nextRandom = newRandom.getAsInt();
    printer.accept("next random = " + nextRandom);
}
```

### استفاده از Consumerهای تخصصی

فرض کنید نیاز به چاپ عدد صحیح دارید. می‌توانید Consumer زیر را بنویسید:

```java
Consumer<Integer> printer = i -> IO.println(i);`
```

سپس ممکن است با همان مشکل Auto-Boxing مواجه شوید. آیا این Boxing / Unboxing از نظر عملکرد در برنامه‌تان قابل قبول است؟

نگران نباشید اگر این‌طور نیست، JDK با سه Consumer تخصصی موجود شما را پوشش می‌دهد: [`IntConsumer`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/IntConsumer.html)، [`LongConsumer`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/LongConsumer.html) و [`DoubleConsumer`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/DoubleConsumer.html). متدهای abstract این سه Consumer از همان قرارداد Supplier پیروی می‌کنند، از آنجا که نوع بازگشتی همیشه `void` است، همگی [`accept`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/IntConsumer.html#accept\(int\)) نامیده می‌شوند.

### مصرف دو عنصر با BiConsumer

سپس JDK نسخه‌ی دیگری از Interface [`Consumer<T>`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/Consumer.html) اضافه می‌کند که به جای یک، دو آرگومان می‌گیرد، که به‌طور طبیعی Interface [`BiConsumer<T, U>`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/BiConsumer.html) نامیده می‌شود:

```java
@FunctionalInterface
public interface BiConsumer<T, U> {

    void accept(T t, U u);

    // default methods removed
}
```

مثالی از BiConsumer:

```java
BiConsumer<Random, Integer> randomNumberPrinter =
        (random, number) -> {
            for (int i = 0; i < number; i++) {
                IO.println("next random = " + random.nextInt());
            }
        };
```

می‌توانید از این BiConsumer برای نوشتن مثال قبلی به شکل دیگری استفاده کنید:

```java
randomNumberPrinter.accept(new Random(314L), 5);
```

سه نسخه‌ی تخصصی از Interface [`BiConsumer<T, U>`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/BiConsumer.html) برای مدیریت انواع اولیه وجود دارد: [`ObjIntConsumer<T>`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/ObjIntConsumer.html)، [`ObjLongConsumer<T>`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/ObjLongConsumer.html) و [`ObjDoubleConsumer<T>`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/ObjDoubleConsumer.html).

### ارسال Consumer به Iterable

متدهای مهم زیادی به Interfaceهای Collections Framework اضافه شده که در بخش دیگری از این آموزش پوشش داده می‌شود. یکی از آن‌ها [`Consumer<T>`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/Consumer.html) به عنوان آرگومان می‌گیرد و بسیار مفید است: متد [`Iterable.forEach()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Iterable.html#forEach\(java.util.function.Consumer\)). مثال ساده‌ای که همه جا خواهید دید:

```java
List<String> strings = ...; // really any list of any kind of objects
Consumer<String> printer = s -> IO.println(s);
strings.forEach(printer);
```

خط آخر کد فقط Consumer را روی تمام اشیای لیست اعمال می‌کند. اینجا فقط آن‌ها را یکی‌یکی روی کنسول چاپ می‌کند.

این متد [`forEach()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Iterable.html#forEach\(java.util.function.Consumer\)) راهی برای دسترسی به تکرار داخلی روی تمام عناصر هر [`Iterable`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Iterable.html) فراهم می‌کند و کد را خواناتر می‌سازد.

\---

## آزمایش اشیا با `Predicate<T>`

### پیاده‌سازی و استفاده از Predicateها

سومین Interface، Interface [`Predicate<T>`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/Predicate.html) است. Predicate برای آزمایش یک شی استفاده می‌شود. برای فیلتر کردن Streamها در Stream API استفاده می‌شود.

متد abstract آن شی‌ای می‌گیرد و مقدار boolean برمی‌گرداند:

```java
@FunctionalInterface
public interface Predicate<T> {

    boolean test(T t);

    // default and static methods removed
}
```

قبلاً مثالی از [`Predicate<String>`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/Predicate.html) دیده‌اید:

```java
Predicate<String> length3 = s -> s.length() == 3;
```

برای آزمایش رشته‌ی داده‌شده، فقط کافی است متد [`test()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/Predicate.html#test\(T\)) Interface [`Predicate`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/Predicate.html) را فراخوانی کنید:

```java
String word = ...; // any word
boolean isOfLength3 = length3.test(word);
IO.println("Is of length 3? " + isOfLength3);
```

### استفاده از Predicateهای تخصصی

فرض کنید نیاز به آزمایش مقادیر عدد صحیح دارید. می‌توانید Predicate زیر را بنویسید:

```java
Predicate<Integer> isGreaterThan10 = i -> i > 10;
```

همین موضوع درباره Consumerها، Supplier و این Predicate هم صادق است. آنچه این Predicate به عنوان آرگومان می‌گیرد، ارجاعی به نمونه‌ی کلاس [`Integer`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Integer.html) است. راه‌حل JDK همانند Supplier و Consumer است: Predicateهای تخصصی. همراه با [`Predicate<String>`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/Predicate.html) سه Interface تخصصی وجود دارد: [`IntPredicate`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/IntPredicate.html)، [`LongPredicate`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/LongPredicate.html) و [`DoublePredicate`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/DoublePredicate.html).

پس می‌توانید مثال قبلی را به این صورت بنویسید:

```java
IntPredicate isGreaterThan10 = i -> i > 10;
```

می‌بینید سینتکس خود Lambda یکسان است، تنها تفاوت این است که `i` اکنون نوع `int` است به جای [`Integer`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Integer.html).

### آزمایش دو عنصر با BiPredicate

طبق قراردادی که با [`Consumer<T>`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/Consumer.html) دیدید، JDK Interface [`BiPredicate<T, U>`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/BiPredicate.html) را اضافه می‌کند که به جای یک عنصر، دو عنصر را آزمایش می‌کند:

```java
@FunctionalInterface
public interface BiPredicate<T, U> {

    boolean test(T t, U u);

    // default methods removed
}
```

مثالی از BiPredicate:

```java
BiPredicate<String, Integer> isOfLength = (word, length) -> word.length() == length;
```

### ارسال Predicate به Collection

یکی از متدهای اضافه‌شده به Collections Framework Predicate می‌گیرد: متد [`removeIf()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Collection.html#removeIf\(java.util.function.Predicate\)). این متد از Predicate برای آزمایش هر عنصر Collection استفاده می‌کند. اگر نتیجه‌ی آزمایش `true` باشد، آن عنصر از Collection حذف می‌شود.

```java
List<String> immutableStrings =
        List.of("one", "two", "three", "four", "five");
List<String> strings = new ArrayList<>(immutableStrings);
Predicate<String> isEvenLength = s -> s.length() % 2 == 0;
strings.removeIf(isEvenLength);
IO.println("strings = " + strings);
```

اجرای این کد نتیجه‌ی زیر را تولید می‌کند:

```
strings = [one, two, three]
```

نکاتی درباره‌ی این مثال:

-   فراخوانی [`removeIf()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Collection.html#removeIf\(java.util.function.Predicate\)) این Collection را تغییر می‌دهد.
-   بنابراین نباید `removeIf()` را روی Collection غیرقابل تغییر فراخوانی کنید.
-   [`Arrays.asList()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Arrays.html#asList\(T...\)) Collection‌ای تولید می‌کند که مثل آرایه رفتار می‌کند.

\---

## نگاشت اشیا به اشیای دیگر با `Function<T, R>`

### پیاده‌سازی و استفاده از Functionها

چهارمین Interface، Interface [`Function<T, R>`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/Function.html) است. متد abstract یک Function شی‌ای از نوع `T` می‌گیرد و تبدیل آن شی به نوع دیگر `U` را برمی‌گرداند:

```java
@FunctionalInterface
public interface Function<T, R> {

    R apply(T t);

    // default and static methods removed
}
```

Functionها در Stream API برای نگاشت اشیا به اشیای دیگر استفاده می‌شوند. Predicate را می‌توان نوع تخصصی Function دید که `boolean` برمی‌گرداند.

### استفاده از Functionهای تخصصی

مثالی از Function که رشته می‌گیرد و طول آن را برمی‌گرداند:

```java
Function<String, Integer> toLength = s -> s.length();
String word = ...; // any kind of word will do
int length = toLength.apply(word);
```

عملیات Boxing و Unboxing را در حال اجرا می‌بینید. اول، متد [`length()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/String.html#length\(\)) یک `int` برمی‌گرداند. چون Function [`Integer`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Integer.html) برمی‌گرداند، این `int` Boxing می‌شود. سپس نتیجه به متغیر `length` از نوع `int` اختصاص داده می‌شود، پس [`Integer`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Integer.html) Unbox می‌شود.

JDK نسخه‌های تخصصی Interface [`Function<T, R>`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/Function.html) را ارائه می‌دهد. هم نوع ورودی و هم نوع خروجی می‌توانند چهار نوع مختلف داشته باشند: نوع پارامتری‌شده `T`، `int`، `long` و `double`.

یک Interface خاص وجود دارد: [`UnaryOperator<T>`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/UnaryOperator.html) که از [`Function<T, T>`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/Function.html) ارث می‌برد. برای نام‌گذاری Functionهایی استفاده می‌شود که آرگومانی از نوع مشخصی می‌گیرند و نتیجه‌ای از همان نوع برمی‌گردانند.

جدول ۱۶ نوع تخصصی Function که در پکیج [`java.util.function`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/package-summary.html) وجود دارد:

| نوع پارامتر | `T` | `int` | `long` | `double` |
| --- | --- | --- | --- | --- |
| `T` | [`UnaryOperator<T>`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/UnaryOperator.html) | [`IntFunction<T>`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/IntFunction.html) | [`LongFunction<T>`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/LongFunction.html) | [`DoubleFunction<T>`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/DoubleFunction.html) |
| `int` | [`ToIntFunction<T>`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/ToIntFunction.html) | [`IntUnaryOperator`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/IntUnaryOperator.html) | [`LongToIntFunction`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/LongToIntFunction.html) | [`DoubleToIntFunction`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/DoubleToIntFunction.html) |
| `long` | [`ToLongFunction<T>`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/ToLongFunction.html) | [`IntToLongFunction`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/IntToLongFunction.html) | [`LongUnaryOperator`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/LongUnaryOperator.html) | [`DoubleToLongFunction`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/DoubleToLongFunction.html) |
| `double` | [`ToDoubleFunction<T>`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/ToDoubleFunction.html) | [`IntToDoubleFunction`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/IntToDoubleFunction.html) | [`LongToDoubleFunction`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/LongToDoubleFunction.html) | [`DoubleUnaryOperator`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/DoubleUnaryOperator.html) |

### ارسال UnaryOperator به لیست

می‌توانید عناصر لیست را با [`UnaryOperator<T>`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/UnaryOperator.html) تغییر دهید. متدی که این UnaryOperator را می‌گیرد، آن را به متد [`replaceAll()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/List.html#replaceAll\(java.util.function.UnaryOperator\)) ارسال می‌کند:

```java
List<String> strings = Arrays.asList("one", "two", "three");
UnaryOperator<String> toUpperCase = word -> word.toUpperCase();
strings.replaceAll(toUpperCase);
IO.println(strings);
```

اجرای این کد خروجی زیر را نمایش می‌دهد:

```
[ONE, TWO, THREE]
```

### نگاشت دو عنصر با BiFunction

مثل Consumer و Predicate، Functionها هم نسخه‌ای دارند که دو آرگومان می‌گیرد: BiFunction. Interface [`BiFunction<T, U, R>`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/BiFunction.html) که `T` و `U` آرگومان‌ها و `R` نوع بازگشتی است:

```java
@FunctionalInterface
public interface BiFunction<T, U, R> {

    R apply(T t, U u);

    // default methods removed
}
```

مثالی از BiFunction با Lambda Expression:

```java
BiFunction<String, String, Integer> findWordInSentence =
    (word, sentence) -> sentence.indexOf(word);
```

[`UnaryOperator<T>`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/UnaryOperator.html) همچنین Interface خواهری با دو آرگومان دارد: [`BinaryOperator<T>`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/BinaryOperator.html) که از [`BiFunction<T, U, R>`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/BiFunction.html) ارث می‌برد.

\---

## خلاصه‌ی چهار دسته‌ی Functional Interface

پکیج [`java.util.function`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/package-summary.html) اکنون در جاوا مرکزی است، چون تمام Lambda Expressionهایی که در Collections Framework یا Stream API استفاده خواهید کرد یکی از Interfaceهای این پکیج را پیاده‌سازی می‌کنند.

همان‌طور که دیدید، این پکیج Interfaceهای زیادی دارد و پیدا کردن مسیر در آن ممکن است دشوار باشد.

اول، آنچه باید به یاد داشته باشید این است که چهار دسته Interface وجود دارد:

-   Supplierها: هیچ آرگومانی نمی‌گیرند، چیزی برمی‌گردانند
-   Consumerها: آرگومانی می‌گیرند، چیزی برنمی‌گردانند
-   Predicateها: آرگومانی می‌گیرند، boolean برمی‌گردانند
-   Functionها: آرگومانی می‌گیرند، چیزی برمی‌گردانند

دوم: برخی Interfaceها نسخه‌هایی دارند که به جای یک، دو آرگومان می‌گیرند: BiConsumerها، BiPredicateها و BiFunctionها.

سوم: برخی Interfaceها نسخه‌های تخصصی دارند تا Boxing و Unboxing اجتناب شود. به نام نوعی که می‌گیرند نام‌گذاری می‌شوند (مثلاً [`IntPredicate`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/IntPredicate.html)) یا نوعی که برمی‌گردانند (مثل [`ToLongFunction<T>`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/ToLongFunction.html)). یا هر دو: [`IntToDoubleFunction`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/IntToDoubleFunction.html).

آخر: امتدادهایی از [`Function<T, R>`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/Function.html) و [`BiFunction<T, U, R>`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/BiFunction.html) برای حالتی که تمام نوع‌ها یکسان هستند: [`UnaryOperator<T>`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/UnaryOperator.html) و [`BinaryOperator<T>`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/BinaryOperator.html)، با نسخه‌های تخصصی برای انواع اولیه.

## یادگیری بیشتر

[https://www.youtube.com/watch?v=6UX8ChrIMrM](https://www.youtube.com/watch?v=6UX8ChrIMrM)
