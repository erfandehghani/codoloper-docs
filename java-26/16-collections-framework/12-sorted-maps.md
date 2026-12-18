---
title: "SortedMap و NavigableMap"
section: "فریم‌ورک Collections"
document: "Java"
order: 12
---

# SortedMap و NavigableMap

## متدهای اضافه‌شده توسط SortedMap

JDK دو extension از رابطه‌ی [`Map`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html) ارائه می‌دهد: [`SortedMap`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/SortedMap.html) و [`NavigableMap`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/NavigableMap.html). [`NavigableMap`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/NavigableMap.html) خود extension از [`SortedMap`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/SortedMap.html) است. [`TreeMap`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/TreeMap.html) هر دو را پیاده‌سازی می‌کند و یک Red-Black Tree است — داده‌ساختاری شناخته‌شده. JDK همچنین [`ConcurrentSkipListMap`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/concurrent/ConcurrentSkipListMap.html) را هم ارائه می‌دهد که پیاده‌سازی Thread-Safe است.

[`SortedMap`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/SortedMap.html) و [`NavigableMap`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/NavigableMap.html) جفت‌های کلید-مقدارشان را بر اساس کلید مرتب نگه می‌دارند. مشابه [`SortedSet`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/SortedSet.html) و [`NavigableSet`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/NavigableSet.html)، باید روش مقایسه‌ی کلیدها را مشخص کنید. دو راه‌حل دارید: یا کلاس کلیدها [`Comparable`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Comparable.html) را پیاده‌سازی کند، یا هنگام ساخت [`TreeMap`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/TreeMap.html) یک [`Comparator`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Comparator.html) ارسال کنید.

اگر پیاده‌سازی انتخابی شما [`TreeMap`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/TreeMap.html) باشد، می‌توانید مجموعه برگشتی از [`keySet()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html#keySet\(\)) یا [`entrySet()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html#entrySet\(\)) را به [`SortedSet`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/SortedSet.html) یا [`NavigableSet`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/NavigableSet.html) cast کنید. [`NavigableMap`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/NavigableMap.html) متدی به نام [`navigableKeySet()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/NavigableMap.html#navigableKeySet\(\)) دارد که مستقیماً [`NavigableSet`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/NavigableSet.html) برمی‌گرداند و نیازی به cast نیست.

رابطه‌ی [`SortedMap`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/SortedMap.html) متدهای زیر را به [`Map`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html) اضافه می‌کند:

-   [`firstKey()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/SortedMap.html#firstKey\(\)) و [`lastKey()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/SortedMap.html#lastKey\(\)): به ترتیب کوچک‌ترین و بزرگ‌ترین کلید نقشه را برمی‌گردانند
-   [`headMap(toKey)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/SortedMap.html#headMap\(K\)) و [`tailMap(fromKey)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/SortedMap.html#tailMap\(K\)): به ترتیب [`SortedMap`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/SortedMap.html)‌ای با کلیدهای کوچک‌تر از `toKey` یا بزرگ‌تر یا مساوی `fromKey` برمی‌گردانند
-   [`subMap(fromKey, toKey)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/SortedMap.html#subMap\(K,K\)): [`SortedMap`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/SortedMap.html)‌ای با کلیدهای بزرگ‌تر یا مساوی `fromKey` و کوچک‌تر از `toKey` برمی‌گرداند

این نقشه‌ها نمونه‌هایی از [`SortedMap`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/SortedMap.html) و ویوهایی بر پایه‌ی این نقشه هستند. هر تغییری در نقشه اصلی در این ویوها منعکس می‌شود. این ویوها قابل به‌روزرسانی هستند، اما با یک محدودیت: نمی‌توانید کلیدی خارج از مرزهای نقشه اضافه کنید.

```java
SortedMap<Integer, String> map = new TreeMap<>();
map.put(1, "one");
map.put(2, "two");
map.put(3, "three");
map.put(5, "five");
map.put(6, "six");

SortedMap<Integer, String> headMap = map.headMap(3);
headMap.put(0, "zero");
headMap.put(4, "four");
```

## متدهای اضافه‌شده توسط NavigableMap

### دسترسی به کلیدها یا entryهای خاص

[`NavigableMap`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/NavigableMap.html) متدهای بیشتری به [`SortedMap`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/SortedMap.html) اضافه می‌کند. اولین مجموعه به دسترسی به کلیدها و entryهای خاص کمک می‌کند:

-   [`firstEntry()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/NavigableMap.html#firstEntry\(\)) و [`lastEntry()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/NavigableMap.html#lastEntry\(\)): به ترتیب کوچک‌ترین یا بزرگ‌ترین entry را برمی‌گردانند
-   [`ceilingKey(key)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/NavigableMap.html#ceilingKey\(K\))، [`ceilingEntry(key)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/NavigableMap.html#ceilingEntry\(K\))، [`higherKey(key)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/NavigableMap.html#higherKey\(K\))، [`higherEntry(key)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/NavigableMap.html#higherEntry\(K\)): کوچک‌ترین کلید یا entry بزرگ‌تر از کلید مورد نظر. متدهای `ceiling` ممکن است کلیدی برابر کلید مورد نظر برگردانند، در حالی که متدهای `higher` کلیدی دقیقاً بزرگ‌تر برمی‌گردانند.
-   [`floorKey(key)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/NavigableMap.html#floorKey\(K\))، [`floorEntry(key)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/NavigableMap.html#floorEntry\(K\))، [`lowerKey(key)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/NavigableMap.html#lowerKey\(K\))، [`lowerEntry(key)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/NavigableMap.html#lowerEntry\(K\)): بزرگ‌ترین کلید یا entry کوچک‌تر از کلید مورد نظر. متدهای `floor` ممکن است کلیدی برابر کلید مورد نظر برگردانند، در حالی که متدهای `lower` کلیدی دقیقاً کوچک‌تر برمی‌گردانند.

### دسترسی به نقشه با امکانات صف‌مانند

مجموعه‌ی دوم امکانات صف‌مانند ارائه می‌دهد:

-   [`pollFirstEntry()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/NavigableMap.html#pollFirstEntry\(\)): کوچک‌ترین entry را برمی‌گرداند و حذف می‌کند
-   [`pollLastEntry()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/NavigableMap.html#pollLastEntry\(\)): بزرگ‌ترین entry را برمی‌گرداند و حذف می‌کند

### پیمایش نقشه به ترتیب معکوس

مجموعه‌ی سوم نقشه را معکوس می‌کند، گویی با منطق مقایسه‌ای معکوس ساخته شده است.

-   [`navigableKeySet()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/NavigableMap.html#navigableKeySet\(\)) یک متد راحت است که مستقیماً [`NavigableSet`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/NavigableSet.html) برمی‌گرداند و نیازی به cast کردن نتیجه‌ی [`keySet()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html#keySet\(\)) نیست
-   [`descendingKeySet()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/NavigableMap.html#descendingKeySet\(\)): یک [`NavigableSet`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/NavigableSet.html) بر پایه‌ی نقشه برمی‌گرداند که قابل پیمایش به ترتیب نزولی است
-   [`descendingMap()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/NavigableMap.html#descendingMap\(\)): یک [`NavigableMap`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/NavigableMap.html) با همان معنا برمی‌گرداند

هر دو ویو حذف عنصر را پشتیبانی می‌کنند اما نمی‌توانید از طریق آن‌ها عنصری اضافه کنید.

```java
NavigableMap<Integer, String> map = new TreeMap<>();
map.put(1, "one");
map.put(2, "two");
map.put(3, "three");
map.put(4, "four");
map.put(5, "five");

map.keySet().forEach(key -> IO.print(key + " "));
IO.println();

NavigableSet<Integer> descendingKeys = map.descendingKeySet();
descendingKeys.forEach(key -> IO.print(key + " "));
```

خروجی:

```
1 2 3 4 5 
5 4 3 2 1
```

### دریافت ویوهای زیرنقشه

مجموعه‌ی آخر متدها دسترسی به ویوهایی از بخش‌هایی از نقشه را فراهم می‌کنند:

-   [`subMap(fromKey, fromInclusive, toKey, toInclusive)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/NavigableMap.html#subMap\(K,boolean,K,boolean\)): زیرنقشه‌ای که می‌توانید لحاظ شدن یا نشدن مرزها را مشخص کنید
-   [`headMap(toKey, inclusive)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/NavigableMap.html#headMap\(K\)): همین‌طور برای head map
-   [`tailMap(fromKey, inclusive)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/NavigableMap.html#tailMap\(K,boolean\)): همین‌طور برای tail map

این نقشه‌ها ویوهایی روی نقشه فعلی هستند که قابل به‌روزرسانی هستند. اما محدودیتی وجود دارد: نمی‌توانید کلیدی خارج از مرزهای ویو اضافه کنید.

```java
NavigableMap<Integer, String> map = new TreeMap<>();
map.put(2, "two");
map.put(4, "four");
map.put(6, "six");

IO.println("Map: " + map);

NavigableMap<Integer, String> subMap = map.subMap(2, true, 4, true);
IO.println("Submap from 2 to 4: " + subMap);
IO.println("Adding 3");
map.put(3, "three");
IO.println("Submap from 2 to 4: " + subMap);

NavigableMap<Integer, String> headMap = map.headMap(4, true);
IO.println("Headmap starting at 4: " + headMap);
IO.println("Adding 5");
map.put(5, "five");
IO.println("Headmap starting at 4: " + headMap);

NavigableMap<Integer, String> tailMap = map.tailMap(2, true);
IO.println("Tailmap up to 2: " + tailMap);
IO.println("Adding 1");
map.put(1, "one");
IO.println("Tailmap up to 2: " + tailMap);
```

خروجی:

```
Map: {2=two, 4=four, 6=six}
Submap from 2 to 4: {2=two, 4=four}
Adding 3
Submap from 2 to 4: {2=two, 3=three, 4=four}
Tailmap starting at 4: {4=four, 6=six}
Adding 5
Tailmap starting at 4: {4=four, 5=five, 6=six}
Headmap up to 2: {2=two}
Adding 1
Headmap up to 2: {1=one, 2=two}
```
