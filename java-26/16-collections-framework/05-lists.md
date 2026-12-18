---
title: "لیست‌ها"
section: "فریم‌ورک Collections"
document: "Java"
order: 5
---

# لیست‌ها

## آشنایی با رابطه‌ی List

اگر می‌خواهید عملیات رایج لیست‌ها را روی کد واقعی تمرین کنید، می‌توانید مستقیماً به بخش پایانی این صفحه بروید: [تمرین عملیات لیست](index.html#practicing)

[`List`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/List.html) دو قابلیت جدید نسبت به کلکشن‌های ساده اضافه می‌کند:

-   ترتیب پیمایش عناصر در یک لیست همیشه ثابت است و بر اساس ترتیب اضافه‌شدن عناصر به لیست رعایت می‌شود.
-   عناصر یک لیست دارای **ایندکس (index)** هستند.

## انتخاب پیاده‌سازی مناسب رابطه‌ی List

در حالی که رابطه‌ی [`Collection`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Collection.html) پیاده‌سازی خاصی در Collections Framework ندارد و به پیاده‌سازی‌های زیرمجموعه‌هایش وابسته است، رابطه‌ی [`List`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/List.html) دو پیاده‌سازی دارد: [`ArrayList`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/ArrayList.html) و [`LinkedList`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/LinkedList.html). همان‌طور که از نامشان پیداست، اولی بر پایه‌ی یک آرایه‌ی داخلی و دومی بر پایه‌ی یک لیست پیوندی دوطرفه (Doubly-Linked List) ساخته شده است.

آیا یکی از این دو پیاده‌سازی از دیگری بهتر است؟ اگر مطمئن نیستید کدام را انتخاب کنید، احتمالاً بهترین گزینه‌ی شما [`ArrayList`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/ArrayList.html) است.

آنچه در دهه‌ی ۱۹۶۰ درباره‌ی برتری لیست‌های پیوندی در عملیات درج و حذف صادق بود، دیگر امروزه صادق نیست. سخت‌افزارهای مدرن، کش‌های CPU و اثر Pointer Chasing، برتری لیست‌های پیوندی در درج و حذف را به شدت کاهش داده‌اند. پیمایش عناصر یک [`ArrayList`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/ArrayList.html) بسیار سریع‌تر از یک [`LinkedList`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/LinkedList.html) است. دلیل اصلی این تفاوت هم دقیقاً Pointer Chasing و Cache Miss‌های CPU است.

با این حال، همچنان مواردی وجود دارد که لیست پیوندی سریع‌تر عمل می‌کند. یک لیست پیوندی دوطرفه می‌تواند به اولین و آخرین عنصرش سریع‌تر از [`ArrayList`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/ArrayList.html) دسترسی داشته باشد. این دقیقاً همان حالتی است که [`LinkedList`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/LinkedList.html) را بهتر از [`ArrayList`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/ArrayList.html) می‌کند.

> اگر برنامه‌ی شما به یک پشته‌ی LIFO (Last In, First Out) یا یک صف انتظار FIFO (First In, First Out) نیاز دارد و از هیچ متد دیگر [`List`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/List.html) استفاده نمی‌کند، [`LinkedList`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/LinkedList.html) انتخاب بهتری است. البته [`ArrayDeque`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/ArrayDeque.html) هم گزینه‌ی جالبی است که البته مقدار null را نمی‌پذیرد.

از طرف دیگر، اگر قصد دارید عناصر لیست را پیمایش کنید یا به‌صورت تصادفی با ایندکس به آن‌ها دسترسی داشته باشید، [`ArrayList`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/ArrayList.html) بهترین انتخاب شماست.

برای بحث تفصیلی‌تر درباره‌ی تفاوت‌های [`ArrayList`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/ArrayList.html) و [`LinkedList`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/LinkedList.html) به انتهای این فصل مراجعه کنید: [انتخاب پیاده‌سازی مناسب بین ArrayList و LinkedList](../arraylist-vs-linkedlist/index.html).

## دسترسی به عناصر با استفاده از ایندکس

رابطه‌ی [`List`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/List.html) چندین متد مرتبط با ایندکس را به رابطه‌ی [`Collection`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Collection.html) اضافه می‌کند.

### دسترسی به یک عنصر واحد

-   [`add(index, element)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/List.html#add\(int,E\)): شیء مورد نظر را در ایندکس مشخص‌شده درج می‌کند و ایندکس سایر عناصر را به‌روز می‌کند
-   [`get(index)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/List.html#get\(int\)): شیء موجود در ایندکس مورد نظر را برمی‌گرداند
-   [`set(index, element)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/List.html#set\(int,E\)): عنصر موجود در ایندکس مشخص‌شده را با عنصر جدید جایگزین می‌کند
-   [`remove(index)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/List.html#remove\(int\)): عنصر موجود در ایندکس مشخص‌شده را حذف می‌کند و ایندکس سایر عناصر را به‌روز می‌کند

فراخوانی این متدها فقط با ایندکس‌های معتبر امکان‌پذیر است. اگر ایندکس نامعتبر باشد، خطای [`IndexOutOfBoundsException`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/IndexOutOfBoundsException.html) پرتاب می‌شود.

### پیدا کردن ایندکس یک شیء

متدهای [`indexOf(element)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/List.html#indexOf\(java.lang.Object\)) و [`lastIndexOf(element)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/List.html#lastIndexOf\(java.lang.Object\)) ایندکس عنصر مورد نظر در لیست را برمی‌گردانند. اگر عنصر پیدا نشود، مقدار -1 برگردانده می‌شود.

### دریافت یک زیرلیست

[`subList(start, end)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/List.html#subList\(int,int\)) یک لیست شامل عناصر بین ایندکس‌های `start` و `end - 1` را برمی‌گرداند. اگر ایندکس‌ها نامعتبر باشند، خطای [`IndexOutOfBoundsException`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/IndexOutOfBoundsException.html) پرتاب می‌شود.

> لیست برگشتی یک **ویو (view)** روی لیست اصلی است. بنابراین هرگونه تغییر روی زیرلیست، روی لیست اصلی اثر می‌گذارد و بالعکس.

مثلاً می‌توانید بخشی از محتوای یک لیست را با الگوی زیر پاک کنید:

```java
List<String> strings = new ArrayList<>(List.of("0", "1", "2", "3", "4", "5"));
IO.println(strings);
strings.subList(2, 5).clear();
IO.println(strings);
```

خروجی این کد به شکل زیر است:

```
[0, 1, 2, 3, 4, 5]
[0, 1, 5]
```

### درج یک کلکشن

آخرین الگوی مربوط به لیست‌ها، درج یک کلکشن در یک ایندکس مشخص است: [`addAll(int index, Collection collection)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/List.html#addAll\(int,java.util.Collection\)).

```java
List<String> strings = new ArrayList<>(List.of("0", "1", "5"));
List<String> toBeInserted = List.of("2", "3", "4");
IO.println("Strings: " + strings);
IO.println("To be inserted: " + toBeInserted);
IO.println("Inserting at index 2");
strings.addAll(2, toBeInserted);
IO.println("Strings: " + strings);
```

خروجی این کد به شکل زیر است:

```
Strings: [0, 1, 5]
To be inserted: [2, 3, 4]
Inserting at index 2
Strings: [0, 1, 2, 3, 4, 5]
```

## مرتب‌سازی عناصر یک لیست

یک لیست عناصرش را در ترتیب مشخصی نگه می‌دارد. این تفاوت اصلی لیست با یک کلکشن ساده است. بنابراین مرتب‌سازی عناصر یک لیست موضوعی معنادار است. به همین دلیل متد [`sort()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/List.html#sort\(java.util.Comparator\)) در JDK 8 به رابطه‌ی [`List`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/List.html) اضافه شد.

در Java SE 7 و نسخه‌های قبلی، برای مرتب‌سازی عناصر [`List`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/List.html) خود باید [`Collections.sort()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Collections.html#sort\(java.util.List\)) را فراخوانی می‌کردید و لیست را به‌عنوان آرگومان و در صورت نیاز یک Comparator هم ارسال می‌کردید.

از Java SE 8 به بعد می‌توانید مستقیماً [`sort()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/List.html#sort\(java.util.Comparator\)) را روی لیست فراخوانی کنید و Comparator را به‌عنوان آرگومان ارسال کنید. هیچ نسخه‌ای از این متد بدون آرگومان وجود ندارد. فراخوانی آن با comparator برابر null فرض می‌کند که عناصر [`List`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/List.html) شما رابطه‌ی [`Comparable`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Comparable.html) را پیاده‌سازی کرده‌اند. اگر این‌طور نباشد، خطای [`ClassCastException`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/ClassCastException.html) دریافت خواهید کرد.

اگر از فراخوانی متدها با آرگومان null خوشتان نمی‌آید (و حق با شماست!)، می‌توانید به‌جای آن از [`Comparator.naturalOrder()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Comparator.html#naturalOrder\(\)) استفاده کنید تا به همان نتیجه برسید.

## پیمایش عناصر یک لیست

رابطه‌ی [`List`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/List.html) یک روش اضافه برای پیمایش عناصر ارائه می‌دهد: [`ListIterator`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/ListIterator.html). می‌توانید این iterator را با فراخوانی [`listIterator()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/List.html#listIterator\(\)) دریافت کنید. این متد را می‌توان بدون آرگومان یا با یک ایندکس عددی فراخوانی کرد. در حالت دوم، پیمایش از همان ایندکس شروع می‌شود.

رابطه‌ی [`ListIterator`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/ListIterator.html) رابطه‌ی [`Iterator`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Iterator.html) معمولی را extends می‌کند و چند متد به آن اضافه می‌نماید:

-   [`hasPrevious()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/ListIterator.html#hasPrevious\(\)) و [`previous()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/ListIterator.html#previous\(\)): برای پیمایش به ترتیب نزولی به‌جای صعودی
-   [`nextIndex()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/ListIterator.html#nextIndex\(\)) و [`previousIndex()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/ListIterator.html#previousIndex\(\)): برای دریافت ایندکس عنصری که توسط فراخوانی بعدی [`next()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/ListIterator.html#next\(\)) یا [`previous()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/ListIterator.html#previous\(\)) برگردانده می‌شود
-   [`add(element)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/ListIterator.html#add\(E\)): درج عنصر در لیست. عنصر دقیقاً قبل از عنصری که فراخوانی بعدی [`next()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/ListIterator.html#next\(\)) برمی‌گرداند، درج می‌شود. اگر لیست خالی باشد، عنصر به‌سادگی اضافه می‌شود. فراخوانی بعدی [`previous()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/ListIterator.html#previous\(\)) عنصر درج‌شده را برمی‌گرداند. فراخوانی بعدی [`next()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/ListIterator.html#next\(\)) تحت تأثیر قرار نمی‌گیرد.
-   [`set(element)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/ListIterator.html#set\(E\)): به‌روزرسانی آخرین عنصر برگشتی توسط [`next()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/ListIterator.html#next\(\)) یا [`previous()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/ListIterator.html#previous\(\)). اگر هیچ‌کدام از این متدها فراخوانی نشده باشند، خطای [`IllegalStateException`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/IllegalStateException.html) پرتاب می‌شود.

بیایید عملکرد متد [`set()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/ListIterator.html#set\(E\)) را در عمل ببینیم:

```java
List<String> numbers = Arrays.asList("one", "two", "three");
for (ListIterator<String> iterator = numbers.listIterator(); iterator.hasNext();) {
    String nextElement = iterator.next();
    if (Objects.equals(nextElement, "two")) {
        iterator.set("2");
    }
}
IO.println("numbers = " + numbers);
```

خروجی این کد:

```
numbers = [one, 2, three]
```

## تمرین عملیات لیست

### ایجاد و پر کردن یک لیست

می‌توانید با الگوی زیر لیست‌ها ایجاد کنید و عناصر را به آن‌ها اضافه کنید. در مثال‌های بعدی الگوهای بیشتری خواهید دید.

```java
List<String> fruits = new ArrayList<>();
fruits.add("apple");
fruits.add("banana");
fruits.add("cherry");
fruits.add("date");
IO.println("Fruits: " + fruits);
```

خروجی کد بالا:

```
Fruits: [apple, banana, cherry, date]
```

### دسترسی به اولین و آخرین عنصر یک لیست

لیست‌ها دسترسی مستقیم به اولین و آخرین عنصرشان را فراهم می‌کنند.

```java
var fruits = List.of("apple", "banana", "cherry", "date");
// make the list modifiable
fruits = new ArrayList<>(fruits);

// Accessing the first and last element
IO.println("First element: " + fruits.getFirst());
IO.println("Last element:  " + fruits.getLast());

// Modifying the first and last element
IO.println("Adding apricot at the beginning of the list");
fruits.addFirst("apricot");
IO.println("Adding mango at the end of the list");
fruits.addLast("mango");
IO.println("First element: " + fruits.getFirst());
IO.println("Last element:  " + fruits.getLast());
```

خروجی کد بالا:

```
First element: apple
Last element:  date
Adding apricot at the beginning of the list
Adding mango at the end of the list
First element: apricot
Last element:  mango
```

### دسترسی به یک عنصر با ایندکس

لیست‌ها با استفاده از ایندکس به عناصرشان دسترسی می‌دهند. مثال زیر را ببینید.

```java
var fruits = List.of("apple", "banana", "cherry", "date");
// make the list modifiable
fruits = new ArrayList<>(fruits);

// Accessing elements by index
IO.println("Element at index 0: " + fruits.get(0));
IO.println("Element at index 1: " + fruits.get(1));
IO.println("Last element: " + fruits.get(fruits.size() - 1));

// Insert at specific position
fruits.add(1, "blueberry");
IO.println("After inserting blueberry at index 1: " + fruits);

// Replace element
fruits.set(2, "blackberry");
IO.println("After replacing index 2 with blackberry: " + fruits);
```

خروجی کد بالا:

```
Element at index 0: apple
Element at index 1: banana
Last element: date
After inserting blueberry at index 1: [apple, blueberry, banana, cherry, date]
After replacing index 2 with blackberry: [apple, blueberry, blackberry, cherry, date]
```

اگر عنصر مورد نظر چندین بار در لیست وجود داشته باشد، می‌توانید با الگوی زیر همه‌ی آن‌ها را پیدا کنید.

```java
var fruits = List.of("apple", "banana", "cherry", "banana", "banana", "apricot");

// It gives you the first index
var index = fruits.indexOf("banana");
var nextIndex = 0;
IO.println("First banana is at index " + index);
while (nextIndex != -1) {
   // search again, starting at index + 1
   nextIndex = fruits.subList(index + 1, fruits.size()).indexOf("banana");
   if (nextIndex != -1) {
      index = index + 1 + nextIndex;
      IO.println("Next banana is at index " + index);
   } else {
      IO.println("No more banana");
   }
}
```

خروجی کد بالا:

```
First banana is at index 1
Next banana is at index 3
Next banana is at index 4
No more banana
```

### کار با ایندکس عناصر

می‌توانید ایندکس یک عنصر مشخص در لیست را پیدا کنید، همان‌طور که در مثال زیر نشان داده شده است.

```java
var fruits = List.of("apple", "banana", "cherry", "date");
// make the list modifiable
fruits = new ArrayList<>(fruits);

// Finding indexes
IO.println("Index of 'cherry': " + fruits.indexOf("cherry"));
IO.println("Index of 'grape' (not found): " + fruits.indexOf("grape"));

// Remove elements by index
fruits.remove(0);  // Remove by index
IO.println("After removals: " + fruits);
```

خروجی کد بالا:

```
Index of 'cherry': 2
Index of 'grape' (not found): -1
After removals: [banana, cherry, date]
```

### کار با زیرلیست‌ها

می‌توانید یک زیرلیست از یک لیست دریافت کنید. توجه کنید که این زیرلیست یک ویوی قابل تغییر روی لیست اصلی است.

```java
var fruits = List.of("apple", "banana", "cherry", "date");
// make the list modifiable
fruits = new ArrayList<>(fruits);

// Getting a sublist
var middleFruits = fruits.subList(1, 4);
IO.println("Sublist (indices 1-3): " + middleFruits);

// Adding an element in a sublist
middleFruits.add("apricot");
IO.println("Middle fruits: " + middleFruits);
IO.println("A sublist is a modifiable view on the orginal list");
IO.println("Fruits: " + fruits);

middleFruits.clear();
IO.println("Fruits after clearing the sublist: " + fruits);
```

خروجی کد بالا:

```
Sublist (indices 1-3): [banana, cherry, date]
Middle fruits: [banana, cherry, date, apricot]
A sublist is a modifiable view on the orginal list
Fruits: [apple, banana, cherry, date, apricot]
Fruits after clearing the sublist: [apple]
```

### مرتب‌سازی یک لیست

می‌توانید با ارسال یک [`Comparator`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Comparator.html) لیست را مرتب کنید.

```java
var fruits = List.of("peach", "plum", "cherry", "apple", "date");
// make the list modifiable
fruits = new ArrayList<>(fruits);

fruits.sort(Comparator.naturalOrder());
IO.println("Fruits, sorted ascending order: " + fruits);

fruits.sort(Comparator.<String>naturalOrder().reversed());
IO.println("Fruits, sorted descending order: " + fruits);
```

خروجی کد بالا:

```
Fruits, sorted ascending order: [apple, cherry, date, peach, plum]
Fruits, sorted descending order: [plum, peach, date, cherry, apple]
```

### معکوس‌سازی یک لیست

می‌توانید ترتیب عناصر لیست را معکوس کنید.

```java
var fruits = List.of("peach", "plum", "cherry", "apple", "date");
// make the list modifiable
fruits = new ArrayList<>(fruits);

IO.println("Original order: " + fruits);
var reversed = fruits.reversed();
IO.println("Reverse order: " + reversed);
IO.println("Adding an apricot at index 2");
fruits.add(2, "apricot");
IO.println("Original order: " + fruits);
IO.println("Reverse order: " + reversed);
```

خروجی کد بالا. توجه کنید آنچه [`List.reversed()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/SequencedCollection.html#reversed\(\)) برمی‌گرداند یک ویو روی لیست اصلی است.

```
Original order: [peach, plum, cherry, apple, date]
Reverse order: [date, apple, cherry, plum, peach]
Adding an apricot at index 2
Original order: [peach, plum, apricot, cherry, apple, date]
Reverse order: [date, apple, cherry, apricot, plum, peach]
```
