---
title: "انتخاب کلیدها"
section: "فریم‌ورک Collections"
document: "Java"
order: 13
---

# انتخاب کلیدها

## اجتناب از استفاده‌ی کلیدهای Mutable

استفاده از کلیدهای Mutable یک **antipattern** است و قطعاً باید از آن اجتناب کنید. عوارض احتمالی آن وحشتناک است: ممکن است محتوای نقشه‌تان غیرقابل بازیابی شود.

ایجاد یک مثال برای نمایش این موضوع بسیار ساده است. کلاس `Key` زیر فقط یک wrapper قابل تغییر روی یک [`String`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/String.html) است. توجه کنید متدهای [`equals()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html#equals\(java.lang.Object\)) و [`hashCode()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html#hashCode\(\)) بازنویسی شده‌اند.

```java
//
// !!!!! This an example of an antipattern !!!!
// !!! do not do this in your production code !!!
//
class Key {
    private String key;

    public Key(String key) {
        this.key = Objects.requireNonNull(key);
    }

    public String getKey() {
        return key;
    }

    public void setKey(String key) {
        this.key = Objects.requireNonNull(key);
    }

    @Override
    public String toString() {
        return key;
    }

    @Override
    public boolean equals(Object o) {
        return o instanceof Key otherKey && otherKey.key.equals(this.key);
    }

    @Override
    public int hashCode() {
        return key.hashCode();
    }
}

Key one = new Key("1");
Key two = new Key("2");

Map<Key, String> map = new HashMap<>();
map.put(one, "one");
map.put(two, "two");

IO.println("map.get(one) = " + map.get(one));
IO.println("map.get(two) = " + map.get(two));
```

تا اینجا کد درست عمل می‌کند:

```
map.get(one) = one
map.get(two) = two
```

حال اگر کسی کلید شما را تغییر دهد چه اتفاقی می‌افتد؟ بستگی به نوع تغییر دارد. مثال‌های زیر را ببینید.

در حالت زیر، یکی از کلیدهای موجود با مقداری جدید تغییر می‌کند که با هیچ کلید موجودی مطابقت ندارد:

```java
//
// !!!!! This an example of an antipattern !!!!
// !!! do not do this in your production code !!!
//
class Key {
    private String key;

    public Key(String key) {
        this.key = Objects.requireNonNull(key);
    }

    public String getKey() {
        return key;
    }

    public void setKey(String key) {
        this.key = Objects.requireNonNull(key);
    }

    @Override
    public String toString() {
        return key;
    }

    @Override
    public boolean equals(Object o) {
        return o instanceof Key otherKey && otherKey.key.equals(this.key);
    }

    @Override
    public int hashCode() {
        return key.hashCode();
    }
}

Key one = new Key("1");
Key two = new Key("2");
Map<Key, String> map = new HashMap<>();
map.put(one, "one");
map.put(two, "two");
IO.println("Map: " + map);

one.setKey("5");

IO.println("map.get(one) = " + map.get(one));
IO.println("map.get(two) = " + map.get(two));
IO.println("map.get(new Key(1)) = " + map.get(new Key("1")));
IO.println("map.get(new Key(2)) = " + map.get(new Key("2")));
IO.println("map.get(new Key(5)) = " + map.get(new Key("5")));
```

نتیجه: دیگر نمی‌توانید از کلید برای دریافت مقدار استفاده کنید، حتی با همان شیء. و دریافت مقدار از کلیدی که مقدار اصلی را دارد هم شکست می‌خورد. این جفت کلید-مقدار از دست رفته است.

```
map.get(one) = null
map.get(two) = two
map.get(new Key(1)) = null
map.get(new Key(2)) = two
map.get(new Key(5)) = null
```

اگر کلید را با مقداری تغییر دهید که برای کلید دیگر موجود استفاده می‌شود، نتیجه متفاوت است:

```java
//
// !!!!! This an example of an antipattern !!!!
// !!! do not do this in your production code !!!
//
class Key {
    private String key;

    public Key(String key) {
        this.key = Objects.requireNonNull(key);
    }

    public String getKey() {
        return key;
    }

    public void setKey(String key) {
        this.key = Objects.requireNonNull(key);
    }

    @Override
    public String toString() {
        return key;
    }

    @Override
    public boolean equals(Object o) {
        return o instanceof Key otherKey && otherKey.key.equals(this.key);
    }

    @Override
    public int hashCode() {
        return key.hashCode();
    }
}

Key one = new Key("1");
Key two = new Key("2");
Map<Key, String> map = new HashMap<>();
map.put(one, "one");
map.put(two, "two");
IO.println("Map: " + map);

one.setKey("2");

IO.println("map.get(one) = " + map.get(one));
IO.println("map.get(two) = " + map.get(two));
IO.println("map.get(new Key(1)) = " + map.get(new Key("1")));
IO.println("map.get(new Key(2)) = " + map.get(new Key("2")));
```

نتیجه: دریافت مقدار متصل به کلید تغییریافته، مقدار متصل به کلید دیگر را برمی‌گرداند. و مانند مثال قبلی، دیگر نمی‌توانید مقدار متصل به کلید تغییریافته را دریافت کنید.

```
Map: {1=one, 2=two}
map.get(one) = two
map.get(two) = two
map.get(new Key(1)) = null
map.get(new Key(2)) = two
```

> همان‌طور که می‌بینید، حتی در یک مثال بسیار ساده، اوضاع می‌تواند به شکل وحشتناکی خراب شود: کلید اول دیگر نمی‌تواند به مقدار درست دسترسی داشته باشد و ممکن است در این فرآیند مقادیر از دست بروند.

> به‌طور خلاصه: اگر واقعاً نمی‌توانید از کلیدهای Mutable اجتناب کنید، آن‌ها را تغییر ندهید. اما بهترین انتخاب استفاده از کلیدهای غیرقابل تغییر (Unmodifiable) است.

## بررسی ساختار HashSet

شاید سوال پیش بیاید چرا در این بخش درباره‌ی کلاس [`HashSet`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/HashSet.html) صحبت می‌کنیم؟ حقیقت این است که [`HashSet`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/HashSet.html) در واقع بر پایه‌ی یک [`HashMap`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/HashMap.html) داخلی ساخته شده است. بنابراین این دو کلاس ویژگی‌های مشترکی دارند.

کد متد [`add(element)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/HashSet.html#add\(E\)) کلاس [`HashSet`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/HashSet.html):

```java
private transient HashMap<E,Object> map;
private static final Object PRESENT = new Object();

public boolean add(E e) {
    return map.put(e, PRESENT)==null;
}
```

همان‌طور که می‌بینید، یک hashset اشیاء شما را در یک hashmap ذخیره می‌کند. اشیای شما کلیدهای این hashmap هستند و مقدار فقط یک placeholder است.

> نکته‌ی مهم: اگر اشیایتان را پس از اضافه کردن به یک Set تغییر دهید، ممکن است با باگ‌های عجیبی در برنامه مواجه شوید که رفعشان دشوار خواهد بود.

بیایید مثال قبلی را با کلاس `Key` mutable دوباره ببینیم، این بار با اضافه کردن نمونه‌ها به یک Set:

```java
//
// !!!!! This an example of an antipattern !!!!
// !!! do not do this in your production code !!!
//
class Key {
    private String key;

    public Key(String key) {
        this.key = Objects.requireNonNull(key);
    }

    public String getKey() {
        return key;
    }

    public void setKey(String key) {
        this.key = Objects.requireNonNull(key);
    }

    @Override
    public String toString() {
        return key;
    }

    @Override
    public boolean equals(Object o) {
        return o instanceof Key otherKey && otherKey.key.equals(this.key);
    }

    @Override
    public int hashCode() {
        return key.hashCode();
    }
}

Key one = new Key("1");
Key two = new Key("2");

Set<Key> set = new HashSet<>();
set.add(one);
set.add(two);

IO.println("set = " + set);

// You should never mutate an object once it has been added to a Set!
one.setKey("3");
IO.println("set.contains(one) = " + set.contains(one));
boolean addedOne = set.add(one);
IO.println("addedOne = " + addedOne);
IO.println("set = " + set);

List<Key> list = new ArrayList<>(set);
Key key0 = list.get(0);
Key key2 = list.get(2);

IO.println("key0 = " + key0);
IO.println("key2 = " + key2);
IO.println("key0 == key2 ? " + (key0 == key2));
```

خروجی:

```
set = [1, 2]
set.contains(one) = false
addedOne = true
set = [3, 2, 3]
key0 = 3
key2 = 3
key0 == key2 ? true
```

می‌بینید اولین و آخرین عنصر مجموعه یکسان هستند. تغییر یک شیء پس از اضافه کردنش به یک Set می‌تواند منجر به وجود همان شیء بیش از یک بار در مجموعه شود. به‌سادگی بگوییم: این کار را نکنید!
