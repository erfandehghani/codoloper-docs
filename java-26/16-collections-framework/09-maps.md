---
title: "Maps"
section: "فریم‌ورک Collections"
document: "Java"
order: 9
---

# Maps

## معرفی سلسله‌مراتب Map

اگر می‌خواهید عملیات رایج نقشه‌ها (Maps) را روی کد واقعی تمرین کنید، مستقیماً به بخش پایانی این صفحه بروید: [تمرین عملیات Map](index.html#practicing)

دومین ساختار اصلی ارائه‌شده توسط Collections Framework پیاده‌سازی یک داده‌ساختار کلاسیک است: ساختار Hashmap. این مفهوم جدید نیست و در ساختاردهی داده‌ها — چه در حافظه و چه خارج از آن — بنیادین است.

یک hashmap ساختاری است که قادر به ذخیره‌ی **جفت‌های کلید-مقدار (Key-Value Pairs)** است. مقدار هر شیء‌ای است که برنامه‌ی شما نیاز به مدیریتش دارد و کلید چیزی است که می‌تواند آن شیء را نمایندگی کند.

فرض کنید نیاز به برنامه‌ای دارید که با فاکتورها (Invoices) کار می‌کند، که هرکدام نمونه‌ای از کلاس `Invoice` هستند. مقدارهای شما این نمونه‌های `Invoice` هستند و کلیدهای شما می‌توانند شماره‌ی فاکتورها باشند. هر فاکتور شماره‌ای منحصربه‌فرد دارد.

به‌طور کلی، هر مقدار به یک کلید متصل است، همان‌طور که یک فاکتور به شماره‌ی فاکتورش متصل است. با داشتن یک کلید مشخص می‌توانید مقدار مربوطه را بازیابی کنید. معمولاً کلید یک شیء ساده است (مثلاً یک رشته یا عدد) اما مقدار می‌تواند هر پیچیدگی‌ای داشته باشد.

پیش از آنکه جزئیات رابطه‌ی [`Map`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html) را ببینید، این نکات را در ذهن داشته باشید:

-   یک hashmap می‌تواند جفت‌های کلید-مقدار ذخیره کند
-   کلید نقش نمادین برای یک مقدار مشخص ایفا می‌کند
-   کلید یک شیء ساده است؛ مقدار می‌تواند هر پیچیدگی‌ای داشته باشد
-   کلید در یک hashmap منحصربه‌فرد است؛ مقدار لزوماً منحصربه‌فرد نیست
-   هر مقدار ذخیره‌شده در hashmap باید به یک کلید متصل باشد. یک جفت کلید-مقدار یک *entry* از نقشه را تشکیل می‌دهد
-   می‌توان از کلید برای بازیابی مقدار متصل به آن استفاده کرد

Collections Framework رابطه‌ی [`Map`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html) را برای پیاده‌سازی این مفهوم ارائه می‌دهد، همراه با دو extension: [`SortedMap`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/SortedMap.html) و [`NavigableMap`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/NavigableMap.html).

\[دیاگرام: سلسله‌مراتب رابطه‌ی Map\]

این سلسله‌مراتب بسیار ساده است و مشابه سلسله‌مراتب [`Set`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Set.html) با [`SortedSet`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/SortedSet.html) و [`NavigableSet`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/NavigableSet.html) است. [`SortedMap`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/SortedMap.html) هم نوع معنایی مشابه [`SortedSet`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/SortedSet.html) دارد: نقشه‌ای که جفت‌های کلید-مقدارش را بر اساس کلیدها مرتب نگه می‌دارد. [`NavigableMap`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/NavigableMap.html) هم همین‌طور است.

JDK چندین پیاده‌سازی از رابطه‌ی [`Map`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html) ارائه می‌دهد که رایج‌ترین آن‌ها کلاس [`HashMap`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/HashMap.html) است.

دو پیاده‌سازی دیگر:

-   [`LinkedHashMap`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/LinkedHashMap.html) یک [`HashMap`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/HashMap.html) با ساختار داخلی برای حفظ ترتیب جفت‌های کلید-مقدار است. پیمایش کلیدها یا جفت‌های کلید-مقدار بر اساس ترتیب اضافه‌شدنشان خواهد بود.
-   [`IdentityHashMap`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/IdentityHashMap.html) یک [`Map`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html) تخصصی است که فقط باید در موارد بسیار خاصی استفاده شود. این پیاده‌سازی به‌جای [`equals()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html#equals\(java.lang.Object\)) و [`hashCode()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html#hashCode\(\)) از اپراتور تطابق (`==`) برای مقایسه‌ی مراجع کلیدها استفاده می‌کند. با احتیاط از آن استفاده کنید.

شاید شنیده باشید Multimap چیست. Multimap مفهومی است که در آن یک کلید می‌تواند به بیش از یک مقدار متصل باشد. این مفهوم به‌صورت مستقیم در Collections Framework پشتیبانی نمی‌شود. اما بعداً خواهید دید چگونه می‌توانید نقشه‌هایی با مقادیری که در واقع لیستی از مقادیر هستند ایجاد کنید. این الگو ساختارهای مشابه multimap ایجاد می‌کند.

## استفاده از متدهای کارخانه‌ای برای ایجاد نقشه‌ها

همان‌طور که دیدید، Java SE 9 متدهایی به رابطه‌های [`List`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/List.html) و [`Set`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Set.html) برای ایجاد لیست‌ها و مجموعه‌های غیرقابل تغییر اضافه کرد.

متدهای مشابهی هم روی رابطه‌ی [`Map`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html) وجود دارد که نقشه‌ها و entryهای غیرقابل تغییر ایجاد می‌کنند.

می‌توانید به‌سادگی با الگوی زیر یک Map ایجاد کنید:

```java
Map<Integer, String> map = 
    Map.of(
        1, "one", 
        2, "two",
        3, "three"
    );
IO.println("Map: " + map);
```

خروجی این کد:

```
Map: {3=three, 1=one, 2=two}
```

> یک نکته: فقط زمانی می‌توانید از این الگو استفاده کنید که حداکثر ۱۰ جفت کلید-مقدار داشته باشید.

اگر تعداد بیشتری دارید، از الگوی دیگری استفاده کنید:

```java
Map.Entry<Integer, String> e1 = Map.entry(1, "one");
Map.Entry<Integer, String> e2 = Map.entry(2, "two");
Map.Entry<Integer, String> e3 = Map.entry(3, "three");

Map<Integer, String> map = Map.ofEntries(e1, e2, e3);

IO.println("Map: " + map);
```

خروجی این کد:

```
Map: {1=one, 2=two, 3=three}
```

همچنین می‌توانید این الگو را به شکل زیر بنویسید و از static imports برای بهبود خوانایی استفاده کنید:

```java
Map<Integer, String> map = 
    Map.ofEntries(
        Map.entry(1, "one"),
        Map.entry(2, "two"),
        Map.entry(3, "three")
    );
IO.println("Map: " + map);
```

خروجی این کد:

```
Map: {1=one, 2=two, 3=three}
```

محدودیت‌هایی روی این نقشه‌ها و entryهای ایجادشده توسط متدهای کارخانه‌ای وجود دارد، مشابه مجموعه‌ها:

-   نقشه و entryهای دریافتی اشیاء غیرقابل تغییر هستند
-   entryهای null، کلیدهای null و مقادیر null مجاز نیستند
-   تلاش برای ایجاد نقشه با کلیدهای تکراری معنایی ندارد، بنابراین هنگام ایجاد نقشه خطای [`IllegalArgumentException`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/IllegalArgumentException.html) دریافت خواهید کرد

## ذخیره‌ی جفت‌های کلید-مقدار در یک Map

رابطه‌ی بین یک کلید و مقدار متصل به آن دو قانون ساده دارد:

-   یک کلید فقط می‌تواند به یک مقدار متصل باشد
-   یک مقدار می‌تواند به چندین کلید متصل باشد

این موضوع چندین نتیجه برای محتوای نقشه دارد:

-   مجموعه‌ی تمام کلیدها نمی‌تواند تکرار داشته باشد، بنابراین ساختاری مشابه [`Set`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Set.html) دارد
-   مجموعه‌ی تمام جفت‌های کلید-مقدار هم نمی‌تواند تکرار داشته باشد، بنابراین آن هم ساختاری مشابه [`Set`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Set.html) دارد
-   مجموعه‌ی تمام مقادیر می‌تواند تکرار داشته باشد، بنابراین ساختاری مشابه [`Collection`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Collection.html) معمولی دارد

عملیات‌هایی که می‌توان روی یک نقشه تعریف کرد:

-   قرار دادن یک جفت کلید-مقدار در نقشه (ممکن است اگر کلید قبلاً تعریف شده باشد، ناموفق باشد)
-   بازیابی مقدار از یک کلید
-   حذف یک کلید از نقشه همراه با مقدارش

عملیات‌های کلاسیک مشابه مجموعه‌ها هم وجود دارد:

-   بررسی خالی بودن یا نبودن نقشه
-   دریافت تعداد جفت‌های کلید-مقدار
-   قرار دادن محتوای یک نقشه دیگر در این نقشه
-   پاک کردن محتوای نقشه

همه‌ی این عملیات و مفاهیم در رابطه‌ی [`Map`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html) پیاده‌سازی شده‌اند.

## آشنایی با رابطه‌ی Map

رابطه‌ی [`Map`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html) نوع پایه‌ای است که مفهوم نقشه را در JDK مدل‌سازی می‌کند.

> هنگام انتخاب نوع کلیدها برای نقشه‌هایتان بسیار محتاط باشید. استفاده از کلیدهای mutable نه ممنوع است اما خطرناک و توصیه‌نشده است. وقتی کلیدی به نقشه اضافه شد، تغییر آن ممکن است مقدار hash code و هویتش را تغییر دهد. این می‌تواند باعث غیرقابل بازیابی شدن جفت کلید-مقدار شود یا هنگام query کردن نقشه مقدار متفاوتی دریافت کنید.

رابطه‌ی [`Map`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html) یک رابطه‌ی عضو به نام [`Map.Entry`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.Entry.html) برای مدل‌سازی یک جفت کلید-مقدار تعریف می‌کند. این رابطه سه متد برای دسترسی به کلید و مقادیر دارد:

-   [`getKey()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.Entry.html#getKey\(\)): خواندن کلید
-   [`getValue()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.Entry.html#getValue\(\)) و [`setValue(value)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.Entry.html#setValue\(V\)): خواندن و به‌روزرسانی مقدار متصل به کلید

اشیاء [`Map.Entry`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.Entry.html) که از یک نقشه دریافت می‌کنید، ویوهایی روی محتوای نقشه هستند. تغییر مقدار یک entry در نقشه منعکس می‌شود و بالعکس. به همین دلیل نمی‌توانید کلید را در این شیء تغییر دهید: ممکن است نقشه خراب شود.

## تمرین عملیات Map

### ایجاد و پر کردن یک Map

می‌توانید با الگوی زیر نقشه‌ها ایجاد کنید و جفت‌های کلید-مقدار اضافه کنید. در مثال‌های بعدی الگوهای بیشتری خواهید دید.

```java
Map<String, Integer> ages = new HashMap<>();
ages.put("Alice", 25);
ages.put("Bob", 30);
ages.put("Carol", 28);
ages.put("David", 35);
IO.println("Size of the map: " + ages.size());
IO.println("Ages: " + ages);
```

خروجی مثال بالا:

```
Size of the map: 4
Ages: {Bob=30, Alice=25, David=35, Carol=28}
```

### دریافت مقدار از کلید

می‌توانید مقدار را از کلیدش دریافت کنید:

```java
var ages = Map.of("Alice", 25, "Bob", 30, "Carol", 28, "David", 35);
IO.println("Ages: " + ages);

IO.println("Alice's age: " + ages.get("Alice"));
IO.println("Eve's age: " + ages.get("Eve")); // Returns null
IO.println("Eve's age (with default): " + ages.getOrDefault("Eve", 0));
```

خروجی کد بالا:

```
Ages: {Bob=30, David=35, Carol=28, Alice=25}
Alice's age: 25
Eve's age: null
Eve's age (with default): 0
```

### بررسی وجود یک کلید یا مقدار

همچنین می‌توانید وجود یک کلید یا مقدار مشخص را بررسی کنید:

```java
var ages = Map.of("Alice", 25, "Bob", 30, "Carol", 28, "David", 35);
IO.println("Ages: " + ages);

IO.println("Contains Bob as a key? " + ages.containsKey("Bob"));
IO.println("Contains Bob as a value? " + ages.containsValue("Bob"));
IO.println("Contains age 28 as a value? " + ages.containsValue(28));
IO.println("Contains age 28 as a key? " + ages.containsKey(28));
```

خروجی کد بالا:

```
Ages: {Carol=28, David=35, Bob=30, Alice=25}
Contains Bob as a key? true
Contains Bob as a value? false
Contains age 28 as a value? true
Contains age 28 as a key? false
```

### به‌روزرسانی و حذف جفت‌های کلید-مقدار

می‌توانید مقدار متصل به یک کلید موجود را به‌روز کنید یا فقط در صورتی که کلید در نقشه وجود نداشته باشد، آن را اضافه کنید.

```java
var ages = Map.of("Alice", 25, "Bob", 30, "Carol", 28, "David", 35);
// make ages modifiable
ages = new HashMap<>(ages);
IO.println("Ages: " + ages);

var previousValue = ages.put("Alice", 26); // Updates existing key
IO.println("Previous Alice age: " + previousValue);

previousValue = ages.putIfAbsent("Alice", 27); // Only adds if key doesn't exist
IO.println("Previous Alice age: " + previousValue);

previousValue = ages.putIfAbsent("Eve", 22); // Only adds if key doesn't exist
IO.println("Previous Eve age: " + previousValue);
IO.println("Updated map: " + ages);

ages.remove("David");
IO.println("After removing David: " + ages);
```

خروجی کد بالا:

```
Ages: {David=35, Carol=28, Bob=30, Alice=25}
Previous Alice age: 25
Previous Alice age: 26
Current ALice age: 26
Previous Eve age: null
Updated map: {David=35, Carol=28, Bob=30, Eve=22, Alice=26}
After removing David: {Carol=28, Bob=30, Eve=22, Alice=26}
```

### پیمایش کلیدها، مقادیر و entryها

سه کلکشن می‌توانید از یک نقشه دریافت کنید:

1.  مجموعه‌ی کلیدها
2.  مجموعه‌ی مقادیر
3.  مجموعه‌ی جفت‌های کلید-مقدار، به شکل entry مدل‌سازی شده

```java
var ages = Map.of("Alice", 25, "Bob", 30, "Carol", 28, "David", 35);

var keySet = ages.keySet();
IO.println("Key set: " + keySet);

var values = ages.values();
IO.println("Value collection: " + values);

var entries = ages.entrySet();
IO.println("Entry set: " + entries);
```

خروجی کد بالا:

```
Key set: [Bob, David, Carol, Alice]
Value collection: [30, 35, 28, 25]
Entry set: [Bob=30, David=35, Carol=28, Alice=25]
```
