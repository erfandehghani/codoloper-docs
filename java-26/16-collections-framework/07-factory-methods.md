---
title: "روش‌های Factory"
section: "فریم‌ورک Collections"
document: "Java"
order: 7
---

# روش‌های Factory

## ایجاد کلکشن‌های غیرقابل تغییر

Java SE 9 مجموعه‌ای از متدهای کارخانه‌ای (Factory Methods) را به رابطه‌های [`List`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/List.html) و [`Set`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Set.html) برای ایجاد لیست‌ها و مجموعه‌ها اضافه کرد. الگو بسیار ساده است: کافی است متد استاتیک [`List.of()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/List.html#of\(E...\)) یا [`Set.of()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Set.html#of\(E...\)) را فراخوانی کنید و عناصر را ارسال کنید.

```java
List<String> stringList = List.of("one", "two", "three");
IO.println("String list: " + stringList);
Set<String> stringSet = Set.of("one", "two", "three");
IO.println("String set : " + stringSet);
```

خروجی این کد:

```
String list: [one, two, three]
String set : [one, three, two]
```

نکات قابل توجهی وجود دارد:

-   پیاده‌سازی‌ای که برمی‌گردانید بسته به تعداد عناصر متفاوت خواهد بود. هیچ‌کدام [`ArrayList`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/ArrayList.html) یا [`HashSet`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/HashSet.html) نیستند. کد شما نباید فراتر از رابطه‌های پایه‌ای [`List`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/List.html) و [`Set`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Set.html) وابسته باشد.
    
-   لیست و مجموعه‌ای که دریافت می‌کنید **ساختارهای غیرقابل تغییر (unmodifiable)** هستند. نمی‌توانید عنصری به آن‌ها اضافه یا حذف کنید و نمی‌توانید عناصرشان را تغییر دهید. البته اگر اشیاء داخل این ساختارها mutable باشند، می‌توانید خود آن اشیاء را تغییر دهید.
    
-   این ساختارها مقدار `null` نمی‌پذیرند. اگر سعی کنید مقدار `null` اضافه کنید، exception دریافت خواهید کرد.
    
-   رابطه‌ی [`Set`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Set.html) تکرار را ممنوع می‌کند. چون ساختن Set با مقادیر تکراری معنایی ندارد، تلاش برای این کار به‌عنوان bug در نظر گرفته می‌شود و exception دریافت خواهید کرد.
    
-   پیاده‌سازی‌هایی که دریافت می‌کنید [`Serializable`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/io/Serializable.html) هستند.
    

این متدهای `of()` معمولاً با نام *convenience factory methods for collections* شناخته می‌شوند.

## دریافت یک کپی غیرقابل تغییر از یک کلکشن

پس از موفقیت متدهای کارخانه‌ای کلکشن‌ها، مجموعه‌ی دیگری از متدهای راحت در Java SE 10 اضافه شدند تا کپی‌های غیرقابل تغییر از کلکشن‌ها ایجاد کنند.

دو متد وجود دارد: [`List.copyOf()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/List.html#copyOf\(java.util.Collection\)) و [`Set.copyOf()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Set.html#copyOf\(java.util.Collection\)). هر دو الگوی یکسانی دارند:

```java
Collection<String> strings = Arrays.asList("one", "two", "three");

List<String> list = List.copyOf(strings);
IO.println("List: "  + list);
Set<String> set   = Set.copyOf(strings);
IO.println("Set:  "  + set);
```

خروجی این کد:

```
List: [one, two, three]
Set:  [two, one, three]
```

در همه‌ی موارد، کلکشنی که قرار است کپی شود نباید null باشد و نباید شامل عناصر null باشد. اگر این کلکشن تکرار داشته باشد، در مورد [`Set.copyOf()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Set.html#copyOf\(java.util.Collection\)) فقط یکی از آن‌ها نگه داشته می‌شود.

آنچه برمی‌گردانید، یک کپی غیرقابل تغییر از کلکشن ارسالی است. بنابراین تغییر کلکشن اصلی در لیست یا مجموعه‌ی کپی‌شده منعکس نمی‌شود.

هیچ‌کدام از پیاده‌سازی‌های برگشتی مقدار `null` را نمی‌پذیرند. اگر سعی کنید کلکشنی با مقادیر null کپی کنید، خطای [`NullPointerException`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/NullPointerException.html) دریافت خواهید کرد.

## قرار دادن یک آرایه در یک لیست

Collections Framework کلاسی به نام [`Arrays`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Arrays.html) با حدود ۲۰۰ متد برای مدیریت آرایه‌ها دارد. بیشتر آن‌ها الگوریتم‌های مختلف روی آرایه‌ها مانند مرتب‌سازی، ادغام و جستجو را پیاده‌سازی می‌کنند و در این بخش پوشش داده نمی‌شوند.

اما یک متد ارزشمند وجود دارد: [`Arrays.asList()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Arrays.html#asList\(T...\)). این متد یک vararg دریافت می‌کند و یک [`List`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/List.html) از عناصر ارسالی با حفظ ترتیب برمی‌گرداند. این متد جزو convenience factory methods نیست اما بسیار مفید است.

[`List`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/List.html) برگشتی به‌عنوان wrapper روی یک آرایه عمل می‌کند و رفتاری مشابه آن دارد. ممکن است در نگاه اول کمی گیج‌کننده باشد. وقتی سایز یک آرایه مشخص شد، دیگر قابل تغییر نیست. یعنی نمی‌توانید عنصری اضافه یا حذف کنید. تنها کاری که می‌توانید انجام دهید جایگزینی یک عنصر موجود با عنصر دیگر است.

[`List`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/List.html) برگشتی از [`Arrays.asList()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Arrays.html#asList\(T...\)) دقیقاً همین کار را انجام می‌دهد:

-   اگر سعی کنید عنصری اضافه یا حذف کنید، خطای [`UnsupportedOperationException`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/UnsupportedOperationException.html) دریافت خواهید کرد، چه مستقیماً و چه از طریق iterator.
-   جایگزینی عناصر موجود مشکلی ندارد.

بنابراین این لیست غیرقابل تغییر نیست، اما محدودیت‌هایی در نحوه‌ی تغییر آن وجود دارد.

## استفاده از کلاس کارخانه‌ای Collections برای پردازش کلکشن‌ها

Collections Framework یک کلاس کارخانه‌ای دیگر هم دارد: [`Collections`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Collections.html)، با مجموعه‌ای از متدها برای مدیریت کلکشن‌ها و محتوایشان. حدود ۷۰ متد در این کلاس وجود دارد که بررسی تک‌تک آن‌ها خسته‌کننده خواهد بود. بنابراین بخشی از آن‌ها را معرفی می‌کنیم.

### استخراج کمینه یا بیشینه از یک کلکشن

کلاس [`Collections`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Collections.html) دو متد برای این کار ارائه می‌دهد: [`min()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Collections.html#min\(java.util.Collection\)) و [`max()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Collections.html#max\(java.util.Collection\)). هر دو کلکشن را به‌عنوان آرگومان دریافت می‌کنند و هر دو نسخه‌ی overloaded دیگری هم دارند که یک comparator اضافی دریافت می‌کند.

اگر comparator ارسال نشود، عناصر کلکشن باید رابطه‌ی [`Comparable`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Comparable.html) را پیاده‌سازی کرده باشند. در غیر این صورت خطای [`ClassCastException`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/ClassCastException.html) پرتاب می‌شود. اگر comparator ارسال شود، از آن برای تعیین min یا max استفاده می‌شود.

> فراخوانی این متدها روی کلکشن خالی خطای [`NoSuchElementException`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/NoSuchElementException.html) پرتاب می‌کند.

### پیدا کردن یک زیرلیست در یک لیست

دو متد برای مکان‌یابی یک زیرلیست در یک لیست بزرگ‌تر وجود دارد:

-   [`indexOfSubList(List<?> source, List<?> target)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Collections.html#indexOfSubList\(java.util.List,java.util.List\)): اولین ایندکس اولین عنصر لیست `target` در لیست `source` را برمی‌گرداند، یا اگر وجود نداشته باشد -1 برمی‌گرداند
-   [`lastIndexOfSublist(List<?> source, List<?> target)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Collections.html#lastIndexOfSubList\(java.util.List,java.util.List\)): آخرین ایندکس از این ایندکس‌ها را برمی‌گرداند

### تغییر ترتیب عناصر یک لیست

چندین متد برای تغییر ترتیب عناصر یک لیست وجود دارد:

-   [`sort()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Collections.html#sort\(java.util.List\)) لیست را به‌صورت درجا مرتب می‌کند. این متد می‌تواند یک comparator به‌عنوان آرگومان دریافت کند. اگر comparator ارسال نشود، عناصر لیست باید comparable باشند. از Java SE 8 به بعد توصیه می‌شود از متد [`sort()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/List.html#sort\(java.util.Comparator\)) رابطه‌ی [`List`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/List.html) استفاده کنید.
-   [`shuffle()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Collections.html#shuffle\(java.util.List\)) عناصر لیست را به‌صورت تصادفی درهم‌ریزی می‌کند. می‌توانید نمونه‌ی [`Random`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Random.html) خود را ارسال کنید اگر به شلوغ‌سازی تکرارپذیر نیاز دارید.
-   [`rotate()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Collections.html#rotate\(java.util.List,int\)) عناصر لیست را می‌چرخاند. پس از چرخش، عنصری که در ایندکس ۰ بود در ایندکس ۱ قرار می‌گیرد و به همین ترتیب. عناصر آخر به ابتدای لیست منتقل می‌شوند. می‌توانید [`subList()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/List.html#subList\(int,int\)) و [`rotate()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Collections.html#rotate\(java.util.List,int\)) را ترکیب کنید تا عنصری را از یک ایندکس حذف و در جای دیگری درج کنید:

```java
List<String> strings = Arrays.asList("0", "1", "2", "3", "4");
IO.println(strings);
int fromIndex = 1;
int toIndex = 4;
Collections.rotate(strings.subList(fromIndex, toIndex), -1);
IO.println(strings);
```

خروجی:

```
[0, 1, 2, 3, 4]
[0, 2, 3, 1, 4]
```

عنصر موجود در ایندکس `fromIndex` از جای خود حذف شده، لیست متناسب با آن بازآرایی شده و عنصر در ایندکس `toIndex - 1` درج شده است.

-   [`reverse()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Collections.html#reverse\(java.util.List\)): ترتیب عناصر لیست را معکوس می‌کند.
-   [`swap()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Collections.html#swap\(java.util.List,int,int\)): دو عنصر لیست را جابه‌جا می‌کند.

### قرار دادن یک کلکشن در یک wrapper غیرقابل تغییر

کلاس کارخانه‌ای [`Collections`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Collections.html) چندین متد برای ایجاد wrapperهای غیرقابل تغییر برای کلکشن‌ها یا نقشه‌ها (Maps) ارائه می‌دهد. محتوای ساختار کپی نمی‌شود؛ آنچه دریافت می‌کنید یک wrapper دور ساختار شماست. تمام تلاش‌ها برای تغییر آن exception پرتاب می‌کنند.

همه‌ی این متدها با `unmodifiable` شروع می‌شوند و به نام نوع ساختار ختم می‌شوند. مثلاً برای ایجاد یک wrapper غیرقابل تغییر از یک لیست:

```java
List<String> strings = Arrays.asList("0", "1", "2", "3", "4");
IO.println("Strings: " + strings);
List<String> unmodifiableStrings = Collections.unmodifiableList(strings);
IO.println("Unmodifiable strings: " + strings);
```

خروجی این کد:

```
Strings: [0, 1, 2, 3, 4]
Unmodifiable strings: [0, 1, 2, 3, 4]
```

> یک نکته‌ی مهم: تغییر کلکشن برگشتی از این متدها غیرممکن است. اما این wrapper بر اساس کلکشن ارسالی به متدهای کارخانه‌ای ساخته شده است. پس اگر کلکشن اصلی قابل تغییر باشد و شما آن را تغییر دهید، این تغییر در wrapper هم منعکس می‌شود.

بیایید این موضوع را در کد زیر ببینیم:

```java
List<String> strings = new ArrayList<>(Arrays.asList("0", "1", "2", "3", "4"));
List<String> unmodifiableStrings = Collections.unmodifiableList(strings);
IO.println(unmodifiableStrings);
strings.add("5");
IO.println(unmodifiableStrings);
```

خروجی این مثال:

```
[0, 1, 2, 3, 4]
[0, 1, 2, 3, 4, 5]
```

اگر قصد دارید از این الگو برای ایجاد کلکشن غیرقابل تغییر استفاده کنید، انجام یک Defensive Copy در ابتدا اقدام احتیاطی مناسبی است.

### قرار دادن یک کلکشن در یک wrapper همگام‌سازی‌شده

دقیقاً مثل wrapperهای غیرقابل تغییر، کلاس کارخانه‌ای [`Collections`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Collections.html) می‌تواند wrapperهای همگام‌سازی‌شده (Synchronized) هم ایجاد کند. نام‌گذاری متدها مشابه wrapperهای غیرقابل تغییر است: با `synchronized` شروع می‌شوند و به [`Collection`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Collection.html)، [`List`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/List.html)، [`Set`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Set.html) و غیره ختم می‌شوند.

دو اقدام احتیاطی لازم است:

-   تمام دسترسی‌ها به کلکشن باید از طریق wrapper دریافتی انجام شود
-   پیمایش کلکشن با iterator یا stream باید توسط کد فراخوانی‌کننده روی خود لیست همگام‌سازی شود

> رعایت نکردن این قوانین کد شما را در معرض Race Condition قرار می‌دهد.

همگام‌سازی کلکشن‌ها با متدهای کارخانه‌ای [`Collections`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Collections.html) ممکن است بهترین انتخاب شما نباشد. فریم‌ورک Java Util Concurrent (در پکیج [`java.util.concurrent`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/concurrent/package-summary.html)) راه‌حل‌های بهتری ارائه می‌دهد.
