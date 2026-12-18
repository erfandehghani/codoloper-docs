---
title: "Method References"
section: "عبارات Lambda"
document: "Java"
order: 3
---

# Method References

دیدید که Lambda Expression در واقع پیاده‌سازی یک متد است: تنها متد abstract یک Functional Interface. گاهی اوقات مردم این Lambda Expressionها را «متدهای بدون نام (Anonymous Methods)» می‌نامند، چون دقیقاً همین هستند: متدی بدون نام که می‌توانید آن را در برنامه‌تان جابه‌جا کنید، در فیلد یا متغیر ذخیره کنید، به عنوان آرگومان به متد یا Constructor ارسال کنید و از متد برگردانید.

گاهی اوقات Lambda Expressionهایی می‌نویسید که فقط فراخوانی متدهای خاص تعریف‌شده در جای دیگر هستند. و در واقع، قبلاً این کار را با نوشتن کد زیر انجام داده‌اید:

```java
Consumer<String> printer = s -> IO.println(s);
```

به این شکل نوشته شده، این Lambda Expression فقط ارجاعی به متد [`println()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/io/PrintStream.html#println\(\)) تعریف‌شده روی شی [`System.out`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/System.html#out) است.

اینجاست که سینتکس *Method Reference* وارد می‌شود.

\---

## اولین Method Reference شما

گاهی اوقات Lambda Expression فقط ارجاعی به متد موجود است. در آن صورت می‌توانید آن را به صورت *Method Reference* بنویسید. کد قبلی به این صورت در می‌آید:

```java
Consumer<String> printer = IO::println;
```

چهار دسته Method Reference وجود دارد:

-   Static Method Referenceها
-   Bound Method Referenceها
-   Unbound Method Referenceها
-   Constructor Method Referenceها

Consumer `printer` به دسته‌ی *Bound Method Reference*ها تعلق دارد.

> بیشتر اوقات IDE شما می‌تواند بگوید آیا Lambda Expression خاصی می‌تواند به Method Reference نوشته شود. تردید نکنید!

\---

## نوشتن Static Method Referenceها

فرض کنید کد زیر را دارید:

```java
DoubleUnaryOperator sqrt = a -> Math.sqrt(a);
```

این Lambda Expression در واقع ارجاعی به متد static [`Math.sqrt()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Math.html#sqrt\(double\)) است. می‌تواند به این شکل نوشته شود:

```java
DoubleUnaryOperator sqrt = Math::sqrt;
```

این Method Reference خاص به متد static ارجاع می‌دهد و بنابراین *Static Method Reference* نامیده می‌شود. سینتکس کلی Static Method Reference برابر `RefType::staticMethod` است.

Static Method Reference می‌تواند بیش از یک آرگومان بگیرد. کد زیر را در نظر بگیرید:

```java
IntBinaryOperator max = (a, b) -> Integer.max(a, b);
```

می‌توانید آن را با Method Reference بازنویسی کنید:

```java
IntBinaryOperator max = Integer::max;
```

\---

## نوشتن Unbound Method Referenceها

### متدهایی که هیچ آرگومانی نمی‌گیرند

فرض کنید کد زیر را دارید:

```java
Function<String, Integer> toLength = s -> s.length();
```

این Function را می‌توان به صورت [`ToIntFunction<T>`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/ToIntFunction.html) نوشت. فقط ارجاعی به متد [`length()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/String.html#length\(\)) کلاس [`String`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/String.html) است. پس می‌توانید آن را به صورت Method Reference بنویسید:

```java
Function<String, Integer> toLength = String::length;
```

این سینتکس در نگاه اول ممکن است گیج‌کننده باشد چون واقعاً شبیه فراخوانی static به نظر می‌رسد. اما در واقع نیست: متد [`length()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/String.html#length\(\)) متد instance کلاس [`String`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/String.html) است.

می‌توانید هر getter را از یک Java Bean ساده با چنین Method Reference‌ای فراخوانی کنید. فرض کنید کلاس `User` با متد `getName()` دارید. Function زیر را می‌توانید بنویسید:

```java
Function<User, String> getName = user -> user.getName();
```

به صورت Method Reference زیر:

```java
Function<User, String> getName = User::getName;
```

### متدهایی که یک یا چند آرگومان می‌گیرند

مثال دیگری که قبلاً دیده‌اید:

```java
BiFunction<String, String, Integer> indexOf = (sentence, word) -> sentence.indexOf(word);
```

این Lambda در واقع ارجاعی به متد [`indexOf()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/String.html#indexOf\(int\)) کلاس [`String`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/String.html) است:

```java
BiFunction<String, String, Integer> indexOf = String::indexOf;
```

سینتکس کلی Unbound Method Reference: `RefType::instanceMethod` که `RefType` نام نوع و `instanceMethod` نام متد instance است.

\---

## نوشتن Bound Method Referenceها

اولین مثال Method Reference که دیدید:

```java
Consumer<String> printer = IO::println;
```

این Method Reference *Bound* نامیده می‌شود چون شی‌ای که متد روی آن فراخوانی می‌شود در خود Method Reference تعریف شده. پس این فراخوانی به شی داده‌شده در Method Reference *محدود (Bound)* است.

اگر سینتکس *Unbound* را در نظر بگیرید: `Person::getName`، می‌بینید شی‌ای که متد روی آن فراخوانی می‌شود بخشی از این سینتکس نیست: به عنوان آرگومان Lambda Expression ارائه می‌شود.

```java
Function<User, String> getName = User::getName;
User anna = new User("Anna");
String name = getName.apply(anna);
```

می‌بینید Function به نمونه‌ی خاصی از `User` اعمال می‌شود که به Function ارسال شده.

سینتکس کلی Bound Method Reference: `expr::instanceMethod` که `expr` عبارتی است که شی برمی‌گرداند و `instanceMethod` نام متد instance است.

\---

## نوشتن Constructor Method Referenceها

آخرین نوع Method Reference که باید بدانید *Constructor Method Reference* است. فرض کنید [`Supplier<List<String>>`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/Supplier.html) زیر را دارید:

```java
Supplier<List<String>> newListOfStrings = () -> new ArrayList<>();
```

می‌بینید این در واقع ارجاعی به Constructor بدون پارامتر [`ArrayList`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/ArrayList.html) است. Method Reference می‌تواند این کار را انجام دهد. اما چون Constructor متد نیست، این دسته‌ی دیگری از Method Referenceهاست:

```java
Supplier<List<String>> newListOfStrings = ArrayList::new;
```

توجه کنید عملگر Diamond اینجا لازم نیست. اگر بخواهید آن را بگذارید، باید نوع را هم ارائه دهید:

```java
Supplier<List<String>> newListOfStrings = ArrayList<String>::new;
```

باید بدانید اگر نوع Method Reference را ندانید، نمی‌توانید دقیقاً بگویید چه کاری انجام می‌دهد. مثال:

```java
Supplier<List<String>> newListOfStrings = () -> new ArrayList<>();
Function<Integer, List<String>> newListOfNStrings = size -> new ArrayList<>(size);
```

هر دو متغیر `newListOfStrings` و `newListOfNStrings` با سینتکس یکسان `ArrayList::new` نوشته می‌شوند اما به یک Constructor ارجاع نمی‌دهند. فقط باید مراقب باشید.

\---

## خلاصه‌ی Method Referenceها

چهار نوع Method Reference:

| نام | سینتکس | معادل Lambda |
| --- | --- | --- |
| Static | `RefType::staticMethod` | `(args) -> RefType.staticMethod(args)` |
| Bound | `expr::instanceMethod` | `(args) -> expr.instanceMethod(args)` |
| Unbound | `RefType::instanceMethod` | `(arg0, rest) -> arg0.instanceMethod(rest)` |
| Constructor | `ClassName::new` | `(args) -> new ClassName(args)` |
