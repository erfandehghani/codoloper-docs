---
title: "مدیریت کلیدها و مقادیر"
section: "فریم‌ورک Collections"
document: "Java"
order: 10
---

# مدیریت کلیدها و مقادیر

## اضافه کردن یک جفت کلید-مقدار به یک Map

می‌توانید به‌سادگی با [`put(key, value)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html#put\(K,V\)) یک جفت کلید-مقدار به نقشه اضافه کنید. اگر کلید قبلاً در نقشه وجود نداشته باشد، جفت کلید-مقدار اضافه می‌شود. اگر وجود داشته باشد، مقدار موجود با مقدار جدید جایگزین می‌شود.

در هر دو حالت، متد [`put()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html#put\(K,V\)) مقداری که قبلاً به کلید متصل بود را برمی‌گرداند. یعنی اگر کلید جدید باشد، فراخوانی [`put()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html#put\(K,V\)) مقدار null برمی‌گرداند.

Java SE 8 متد [`putIfAbsent()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html#putIfAbsent\(K,V\)) را معرفی کرد. این متد هم جفت کلید-مقدار را فقط در صورتی اضافه می‌کند که کلید قبلاً وجود نداشته باشد *و* به مقدار null متصل نباشد. ممکن است در نگاه اول گیج‌کننده به نظر برسد، اما [`putIfAbsent()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html#putIfAbsent\(K,V\)) مقدار null را با مقدار جدید ارسالی جایگزین می‌کند.

این متد هنگام نیاز به حذف مقادیر null معیوب از نقشه بسیار مفید است. مثلاً کد زیر با خطای [`NullPointerException`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/NullPointerException.html) شکست می‌خورد چون نمی‌توان یک [`Integer`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Integer.html) null را به‌صورت خودکار به `int` تبدیل کرد.

```java
Map<String, Integer> map = new HashMap<>();
map.put("one", 1);
map.put("two", null);
map.put("three", 3);
map.put("four", null);
map.put("five", 5);

for (int value : map.values()) {
    IO.println("value = " + value);
}
```

اگر دقیق به این کد نگاه کنید، [`map.values()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html#values\(\)) یک [`Collection<Integer>`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Collection.html) است. پیمایش روی این کلکشن نمونه‌هایی از [`Integer`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Integer.html) تولید می‌کند. چون `value` را به‌عنوان `int` اعلام کرده‌اید، کامپایلر این [`Integer`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Integer.html) را به‌صورت خودکار به `int` تبدیل می‌کند. این مکانیزم اگر نمونه‌ی [`Integer`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Integer.html) null باشد با [`NullPointerException`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/NullPointerException.html) شکست می‌خورد.

می‌توانید نقشه را با کد زیر اصلاح کنید که مقادیر null معیوب را با مقدار پیش‌فرض `-1` جایگزین می‌کند:

```java
Map<String, Integer> map = new HashMap<>();
map.put("one", 1);
map.put("two", null);
map.put("three", 3);
map.put("four", null);
map.put("five", 5);

for (String key : map.keySet()) {
    map.putIfAbsent(key, -1);
}

for (int value : map.values()) {
    IO.println("value = " + value);
}
```

خروجی کد بالا. همان‌طور که می‌بینید دیگر مقدار null وجود ندارد:

```
value = -1
value = 1
value = -1
value = 3
value = 5
```

## دریافت مقدار از کلید

می‌توانید مقدار متصل به یک کلید مشخص را با فراخوانی متد [`get(key)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html#get\(java.lang.Object\)) دریافت کنید.

Java SE 8 متد [`getOrDefault()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html#getOrDefault\(java.lang.Object,V\)) را معرفی کرد که یک کلید و یک مقدار پیش‌فرض دریافت می‌کند. اگر کلید در نقشه وجود نداشته باشد، مقدار پیش‌فرض برمی‌گردد.

این متد را در مثال زیر ببینید:

```java
Map<Integer, String> map = new HashMap<>();
map.put(1, "one");
map.put(2, "two");
map.put(3, "three");

List<String> values = new ArrayList<>();
for (int key = 0; key < 5; key++) {
    values.add(map.getOrDefault(key,"UNDEFINED"));
}

IO.println("values = " + values);
```

خروجی این کد:

```
[UNDEFINED, one, two, three, UNDEFINED]
```

یا اگر با Streamها آشنا هستید (که در بخش [Stream API](../../streams/index.html) پوشش داده شده):

```java
Map<Integer, String> map = new HashMap<>();
map.put(1, "one");
map.put(2, "two");
map.put(3, "three");

List<String> values =
    IntStream.range(0, 5)
        .mapToObj(key -> map.getOrDefault(key, "UNDEFINED"))
        .collect(Collectors.toList());

IO.println("values = " + values);
```

خروجی این کد:

```
values = [UNDEFINED, one, two, three, UNDEFINED]
```

## حذف یک کلید از نقشه

حذف یک جفت کلید-مقدار با فراخوانی متد [`remove(key)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html#remove\(java.lang.Object\)) انجام می‌شود. این متد مقداری که به آن کلید متصل بود را برمی‌گرداند، بنابراین ممکن است `null` برگرداند.

حذف کورکورانه‌ی یک جفت کلید-مقدار وقتی مقدار متصل به کلید را نمی‌دانید ممکن است خطرناک باشد. به همین دلیل Java SE 8 نسخه‌ی overloaded دیگری اضافه کرد که مقدار را به‌عنوان آرگومان دوم دریافت می‌کند. این بار جفت کلید-مقدار فقط در صورتی حذف می‌شود که با جفت کلید-مقدار موجود در نقشه کاملاً مطابقت داشته باشد.

متد [`remove(key, value)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html#remove\(java.lang.Object,java.lang.Object\)) یک مقدار boolean برمی‌گرداند: `true` اگر جفت کلید-مقدار حذف شده باشد.

این دو الگو را در مثال زیر ببینید:

```java
Map<Integer, String> map = new HashMap<>();
map.put(1, "one");
map.put(2, "two");
map.put(3, "three");

IO.println("Map: " + map);
IO.println("Removing 3: " + map.remove(3));
IO.println("Removing 4: " + map.remove(4));
IO.println("Removing 2 if bound to 'one': " + map.remove(2, "one"));
IO.println("Map: " + map);
```

خروجی این کد:

```
Map: {1=one, 2=two, 3=three}
Removing 3: three
Removing 4: null
Removing 2 if bound to 'one': false
Map: {1=one, 2=two}
```

## بررسی وجود یک کلید یا مقدار

دو متد برای بررسی وجود یک کلید یا مقدار مشخص دارید: [`containsKey(key)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html#containsKey\(java.lang.Object\)) و [`containsValue(value)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html#containsValue\(java.lang.Object\)). هر دو اگر نقشه شامل کلید یا مقدار مورد نظر باشد `true` برمی‌گردانند.

```java
Map<Integer, String> map = new HashMap<>();
map.put(1, "one");
map.put(2, "two");
map.put(3, "three");

IO.println("Map: " + map);
IO.println("Contains key 3? " + map.containsKey(3));
IO.println("Contains key 4? " + map.containsKey(4));
IO.println("Contains value 'one'? " + map.containsValue("one"));
IO.println("Contains value 'zero'? " + map.containsValue("zero"));
```

خروجی این کد:

```
Map: {1=one, 2=two, 3=three}
Contains key 3? true
Contains key 4? false
Contains value 'one'? true
Contains value 'zero'? false
```

## بررسی محتوای یک Map

رابطه‌ی [`Map`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html) متدهایی شبیه به رابطه‌ی [`Collection`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Collection.html) دارد: [`isEmpty()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html#isEmpty\(\)) برای نقشه‌های خالی `true` برمی‌گرداند، [`size()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html#size\(\)) تعداد جفت‌های کلید-مقدار را برمی‌گرداند و [`clear()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html#clear\(\)) تمام محتوا را حذف می‌کند.

```java
Map<Integer, String> map = new HashMap<>();
map.put(1, "one");
map.put(2, "two");
map.put(3, "three");

IO.println("Is empty? " + map.isEmpty());
IO.println("Size:     " + map.size());

map.clear();

IO.println("Is empty? " + map.isEmpty());
IO.println("Size:     " + map.size());
```

خروجی این کد:

```
Is empty? false
Size:     3
Is empty? true
Size:     0
```

متد دیگری هم برای اضافه کردن محتوای یک نقشه به نقشه فعلی وجود دارد: [`putAll(otherMap)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html#putAll\(java.util.Map\)). اگر کلیدهایی در هر دو نقشه وجود داشته باشند، مقادیر `otherMap` مقادیر نقشه فعلی را پاک می‌کنند.

```java
Map<Integer, String> map = new HashMap<>();
map.put(1, "one");
map.put(2, "two");
map.put(3, "three");

Map<Integer, String> otherMap = new HashMap<>();
otherMap.put(2, "TWO");
otherMap.put(3, "THREE");
otherMap.put(4, "FOUR");

IO.println("Map:       " + map);
IO.println("Other map: " + otherMap);

map.putAll(otherMap);

IO.println("Map:       " + map);
IO.println("Other map: " + otherMap);
```

خروجی این کد:

```
Map:       {1=one, 2=two, 3=three}
Other map: {2=TWO, 3=THREE, 4=FOUR}
Map:       {1=one, 2=TWO, 3=THREE, 4=FOUR}
Other map: {2=TWO, 3=THREE, 4=FOUR}
```

## دریافت ویو از کلیدها، مقادیر یا entryهای یک Map

می‌توانید کلکشن‌های مختلفی از یک نقشه دریافت کنید:

-   [`keySet()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html#keySet\(\)): یک نمونه از [`Set`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Set.html) حاوی کلیدهای تعریف‌شده در نقشه
-   [`entrySet()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html#entrySet\(\)): یک نمونه از [`Set<Map.Entry>`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Set.html) حاوی جفت‌های کلید-مقدار
-   [`values()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html#values\(\)): یک نمونه از [`Collection`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Collection.html) حاوی مقادیر موجود در نقشه

```java
Map<Integer, String> map = new HashMap<>();
map.put(1, "one");
map.put(2, "two");
map.put(3, "three");

Set<Integer> keys = map.keySet();
IO.println("keys = " + keys);
IO.println("Adding 4");
map.put(4, "four");
Set<Integer> keys = map.keySet();

Collection<String> values = map.values();
IO.println("values = " + values);
IO.println("Adding 5");
map.put(5, "five");
IO.println("values = " + values);

Set<Map.Entry<Integer, String>> entries = map.entrySet();
IO.println("entries = " + entries);
IO.println("Adding 6");
map.put(6, "six");
IO.println("entries = " + entries);
```

خروجی این کد:

```
keys = [1, 2, 3]
Adding 4
values = [one, two, three, four]
Adding 5
values = [one, two, three, four, five]
entries = [1=one, 2=two, 3=three, 4=four, 5=five]
Adding 6
entries = [1=one, 2=two, 3=three, 4=four, 5=five, 6=six]
```

این مجموعه‌ها *ویوهایی* بر پایه‌ی نقشه فعلی هستند. هر تغییری در نقشه در این ویوها منعکس می‌شود.

### حذف کلید از مجموعه‌ی کلیدها

تغییر یکی از این مجموعه‌ها در نقشه هم منعکس می‌شود: مثلاً حذف کلیدی از مجموعه برگشتی [`keySet()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html#keySet\(\))، جفت کلید-مقدار مربوطه را از نقشه حذف می‌کند.

```java
Map<Integer, String> map = new HashMap<>();
map.put(1, "one");
map.put(2, "two");
map.put(3, "three");
map.put(4, "four");
map.put(5, "five");
map.put(6, "six");

IO.println("Map: " + map);
Set<Integer> keys = map.keySet();
IO.println("keys = " + keys);
IO.println("Removing 3");
keys.remove(3);
IO.println("Map: " + map);

Set<Map.Entry<Integer, String>> entries = map.entrySet();
IO.println("entries = " + entries);
IO.println("Removing 4");
entries.remove(Map.entry(4, "four"));
IO.println("Map: " + map);
```

خروجی این کد:

```
Map: {1=one, 2=two, 3=three, 4=four, 5=five, 6=six}
keys = [1, 2, 3, 4, 5, 6]
Removing 3
Map: {1=one, 2=two, 4=four, 5=five, 6=six}
entries = [1=one, 2=two, 4=four, 5=five, 6=six]
Removing 4
Map: {1=one, 2=two, 5=five, 6=six}
```

### حذف مقدار از مجموعه‌ی مقادیر

حذف مقدار به همین سادگی نیست چون یک مقدار ممکن است بیش از یک بار در نقشه وجود داشته باشد. در این حالت، حذف از مجموعه‌ی مقادیر فقط اولین جفت کلید-مقدار مطابق را حذف می‌کند.

```java
Map<Integer, String> map =
    Map.ofEntries(
        Map.entry(1, "one"),
        Map.entry(2, "two"),
        Map.entry(3, "three"),
        Map.entry(4, "three")
    );
IO.println("map before = " + map);
map = new HashMap<>(map);
map.values().remove("three");
IO.println("map after  = " + map);
```

خروجی این کد:

```
map before = {3=three, 2=two, 1=one, 4=three}
map after  = {1=one, 2=two, 4=three}
```

> دقت کنید فقط اولین جفت کلید-مقدار حذف شده است. اگر پیاده‌سازی شما [`HashMap`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/HashMap.html) باشد، نمی‌توانید از قبل مشخص کنید کدام جفت کلید-مقدار پیدا خواهد شد.

به تمام عملیات روی این مجموعه‌ها دسترسی ندارید. مثلاً نمی‌توانید به مجموعه‌ی کلیدها یا مجموعه‌ی مقادیر عنصری اضافه کنید. در غیر این صورت خطای [`UnsupportedOperationException`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/UnsupportedOperationException.html) دریافت خواهید کرد.

اگر نیاز به پیمایش جفت‌های کلید-مقدار یک نقشه دارید، بهترین انتخاب پیمایش مستقیم روی مجموعه‌ی entryهاست. بسیار کارآمدتر از پیمایش روی مجموعه‌ی کلیدها و دریافت مقدار مربوطه است.

```java
Map<Integer, String> map =
    Map.ofEntries(
        Map.entry(1, "one"),
        Map.entry(2, "two"),
        Map.entry(3, "three"),
        Map.entry(4, "three")
    );

for (Map.Entry<Integer, String> entry : map.entrySet()) {
    IO.println("entry = " + entry);
}
```

خروجی این کد:

```
entry = 4=three
entry = 3=three
entry = 2=two
entry = 1=one
```
