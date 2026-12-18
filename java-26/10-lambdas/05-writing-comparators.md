---
title: "نوشتن Comparator"
section: "عبارات Lambda"
document: "Java"
order: 5
---

# نوشتن Comparator

## پیاده‌سازی Comparator با Lambda Expression

به لطف تعریف Functional Interfaceها، Interface خوب قدیمی [`Comparator<T>`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Comparator.html) که در JDK 2 معرفی شد، Functional شد. بنابراین پیاده‌سازی Comparator می‌تواند با Lambda Expression انجام شود.

تنها متد abstract Interface [`Comparator<T>`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Comparator.html):

```java
@FunctionalInterface
public interface Comparator<T> {

    int compare(T o1, T o2);
}
```

قرارداد Comparator به این صورت است:

-   اگر `o1 < o2` باشد، [`compare(o1, o2)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Comparator.html#compare\(T,T\)) باید عدد منفی برگرداند
-   اگر `o1 > o2` باشد، [`compare(o1, o2)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Comparator.html#compare\(T,T\)) باید عدد مثبت برگرداند
-   در تمام موارد، [`compare(o1, o2)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Comparator.html#compare\(T,T\)) و [`compare(o2, o1)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Comparator.html#compare\(T,T\)) باید علامت‌های مخالف داشته باشند.

لازم نیست *به‌طور سخت‌گیرانه* وقتی `o1.equals(o2)` برابر `true` است، مقایسه‌ی `o1` و `o2` عدد ۰ برگرداند.

چگونه Comparator‌ای از اعداد صحیح بسازید که ترتیب طبیعی را پیاده‌سازی کند؟ متدی که در ابتدای این آموزش دیدید را استفاده کنید:

```java
Comparator<Integer> comparator = (i1, i2) -> Integer.compare(i1, i2);
```

ممکن است متوجه شده باشید این Lambda Expression را می‌توان با Static Method Reference زیبا نوشت:

```java
Comparator<Integer> comparator = Integer::compare;
```

> از پیاده‌سازی این Comparator با `(i1 - i2)` اجتناب کنید. حتی اگر این الگو کار به نظر برسد، موارد خاصی وجود دارد که نتیجه‌ی صحیح تولید نمی‌کند. برای اطلاعات بیشتر کد منبع متد `Integer.compare(i1, i2)` را ببینید.

API [`Comparator`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Comparator.html) یک قدم جلوتر رفته و API مفیدی برای ایجاد Comparatorها به شکل خواناتر ارائه داده.

\---

## استفاده از Factory Method برای ایجاد Comparator

فرض کنید نیاز به Comparator‌ای برای مقایسه‌ی رشته‌ها به شکل غیرطبیعی دارید: رشته‌های کوتاه‌تر کوچک‌تر از رشته‌های بلندتر هستند:

```java
Comparator<String> comparator =
        (s1, s2) -> Integer.compare(s1.length(), s2.length());
```

این کد را می‌توانید به شکل دیگری بازنویسی کنید:

```java
Function<String, Integer> toLength = String::length;
Comparator<String> comparator =
        (s1, s2) -> Integer.compare(
                toLength.apply(s1),
                toLength.apply(s2));
```

اکنون می‌بینید کد این [`Comparator`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Comparator.html) فقط به Function به نام `toLength` وابسته است. پس ایجاد Factory Method‌ای که این Function را به عنوان آرگومان بگیرد و [`Comparator<String>`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Comparator.html) متناظر برگرداند، ممکن می‌شود.

Factory Method مورد نظر در JDK وجود دارد و به Interface [`Comparator`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Comparator.html) اضافه شده:

```java
Comparator<String> comparator = Comparator.comparing(String::length);
```

متد [`comparing()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Comparator.html#comparing\(java.util.function.Function\)) Static Method Interface [`Comparator`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Comparator.html) است. [`Function`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/Function.html)‌ای می‌گیرد که نوع بازگشتی‌اش امتدادی از [`Comparable`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Comparable.html) باشد.

فرض کنید کلاس `User` با getter `getName()` دارید و نیاز به مرتب‌سازی لیستی از کاربران بر اساس نام دارید:

```java
List<User> users = ...;
Comparator<User> byName = Comparator.comparing(User::getName);
users.sort(byName);
```

\---

## زنجیره‌ای کردن Comparatorها

شرکت شما از [`Comparable<User>`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Comparable.html) تحویل‌داده‌شده بسیار راضی است. اما الزام جدیدی در نسخه‌ی ۲ وجود دارد: کلاس `User` اکنون `firstName` و `lastName` دارد.

```java
Comparator<User> byLastName = Comparator.comparing(User::getLastName);
Comparator<User> byFirstName = Comparator.comparing(User::getFirstName);
```

اکنون نیاز به راهی برای زنجیره‌ای کردن آن‌ها دارید:

```java
Comparator<User> byLastNameThenFirstName =
      byLastName.thenComparing(byFirstName);
```

متد [`thenComparing()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Comparator.html#thenComparing\(java.util.Comparator\)) Default Method Interface [`Comparator`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Comparator.html) است.

الگوی ساده‌تر:

```java
Comparator<User> byLastNameThenFirstName =
        Comparator.comparing(User::getLastName)
                  .thenComparing(User::getFirstName);
```

با Lambda Expression، Method Reference، زنجیره‌ای کردن و ترکیب، ایجاد Comparatorها هرگز به این آسانی نبوده!

\---

## Comparatorهای تخصصی

Boxing و Unboxing انواع اولیه می‌تواند در Comparatorها هم رخ دهد. برای مدیریت این مشکل، نسخه‌های تخصصی متدهای [`comparing()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Comparator.html#comparing\(java.util.function.Function\)) و [`thenComparing()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Comparator.html#thenComparing\(java.util.Comparator\)) اضافه شده:

-   [`comparingInt(ToIntFunction<T> keyExtractor)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Comparator.html#comparingInt\(java.util.function.ToIntFunction\))
-   [`comparingLong(ToLongFunction<T> keyExtractor)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Comparator.html#comparingLong\(java.util.function.ToLongFunction\))
-   [`comparingDouble(ToDoubleFunction<T> keyExtractor)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Comparator.html#comparingDouble\(java.util.function.ToDoubleFunction\))

متدهای معادل زنجیره‌ای هم وجود دارد: [`thenComparingInt()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Comparator.html#thenComparingInt\(java.util.function.ToIntFunction\))، [`thenComparingLong()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Comparator.html#thenComparingLong\(java.util.function.ToLongFunction\)) و [`thenComparingDouble()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Comparator.html#thenComparingDouble\(java.util.function.ToDoubleFunction\)).

\---

## مقایسه‌ی اشیای Comparable با ترتیب طبیعی

چند Factory Method ارزشمند در این آموزش وجود دارد. کلاس‌های زیادی در JDK Interface خاصی را پیاده‌سازی می‌کنند: Interface [`Comparable<T>`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Comparable.html). این Interface متدی دارد: [`compareTo(T other)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Comparable.html#compareTo\(T\)) که `int` برمی‌گرداند.

می‌توانید نمونه‌های این کلاس‌ها را با ترتیب طبیعی‌شان مقایسه کنید. Factory Method [`Comparator.naturalOrder()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Comparator.html#naturalOrder\(\)) دقیقاً همین کار را انجام می‌دهد.

مثالی که رشته‌ها را ابتدا بر اساس طول و سپس ترتیب طبیعی مقایسه می‌کند (این مثال از Static Import برای [`naturalOrder()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Comparator.html#naturalOrder\(\)) استفاده می‌کند):

```java
Comparator<String> byLengthThenAlphabetically =
        Comparator.comparing(String::length)
                  .thenComparing(naturalOrder());
List<String> strings = Arrays.asList("one", "two", "three", "four", "five");
strings.sort(byLengthThenAlphabetically);
IO.println(strings);
```

خروجی:

```java
[one, two, five, four, three]
```

\---

## معکوس کردن Comparator

یکی از استفاده‌های اصلی Comparatorها مرتب‌سازی لیست‌هایی از اشیا است. JDK 8 متد [`List.sort()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/List.html#sort\(java.util.Comparator\)) را به Interface [`List`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/List.html) اضافه کرد.

اگر نیاز به مرتب‌سازی لیست قبلی به ترتیب معکوس دارید، از متد [`reversed()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Comparator.html#reversed\(\)) استفاده کنید:

```java
List<String> strings =
        Arrays.asList("one", "two", "three", "four", "five");
strings.sort(byLengthThenAlphabetically.reversed());
IO.println(strings);
```

خروجی:

```java
[three, four, five, two, one]
```

\---

## مقابله با مقادیر Null

مقایسه‌ی اشیای null می‌تواند به [`NullPointerException`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/NullPointerException.html) منجر شود.

فرض کنید نیاز به Comparator null-safe اعداد صحیح دارید. قرارداد: مقادیر null در انتهای لیست قرار بگیرند و مقادیر non-null به ترتیب طبیعی مرتب شوند:

```java
Comparator<Integer> comparator =
        (i1, i2) -> {
            if (i1 == null && i2 != null) {
                return 1;
            } else if (i1 != null && i2 == null) {
                return -1;
            } else {
                return Integer.compare(i1, i2);
            }
        };
```

راه بسیار آسان‌تری با Factory Method دیگری از Interface [`Comparator`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Comparator.html) وجود دارد:

```java
Comparator<Integer> naturalOrder = Comparator.naturalOrder();

Comparator<Integer> naturalOrderNullsLast =
        Comparator.nullsLast(naturalOrder());
```

متد [`nullsLast()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Comparator.html#nullsLast\(java.util.Comparator\)) و خواهرش [`nullsFirst()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Comparator.html#nullsFirst\(java.util.Comparator\)) Factory Methodهای Interface [`Comparator`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Comparator.html) هستند. هر دو Comparator می‌گیرند و مقادیر null را مدیریت می‌کنند.

مثال:

```java
List<String> strings =
        Arrays.asList("one", null, "two", "three", null, null, "four", "five");
Comparator<String> naturalNullsLast =
        Comparator.nullsLast(naturalOrder());
strings.sort(naturalNullsLast);
IO.println(strings);
```

خروجی:

```java
[five, four, one, three, two, null, null, null]
```

## یادگیری بیشتر

[https://www.youtube.com/watch?v=lFbBI85oTnY](https://www.youtube.com/watch?v=lFbBI85oTnY)
