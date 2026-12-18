---
title: "Map با Lambda"
section: "فریم‌ورک Collections"
document: "Java"
order: 11
---

# Map با Lambda

## مصرف محتوای یک Map

رابطه‌ی [`Map`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html) متد [`forEach()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html#forEach\(java.util.function.BiConsumer\)) دارد که مشابه متد [`forEach()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Iterable.html#forEach\(java.util.function.Consumer\)) رابطه‌ی [`Iterable`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Iterable.html) عمل می‌کند. تفاوت این است که به‌جای [`Consumer`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/Consumer.html) ساده، یک [`BiConsumer`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/BiConsumer.html) دریافت می‌کند.

اگر می‌خواهید عملیات نقشه را تمرین کنید، مستقیماً به انتهای این صفحه بروید: [تمرین عملیات Map](index.html#practicing)

بیایید یک نقشه‌ی ساده ایجاد کنیم و محتوایش را چاپ کنیم:

```java
Map<Integer, String> map = new HashMap<>();
map.put(1, "one");
map.put(2, "two");
map.put(3, "three");

map.forEach((key, value) -> IO.println(key + " :: " + value));
```

خروجی:

```
1 :: one
2 :: two
3 :: three
```

## جایگزینی مقادیر

رابطه‌ی [`Map`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html) سه متد برای جایگزینی مقدار متصل به یک کلید ارائه می‌دهد.

اولی [`replace(key, value)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html#replace\(K,V\)) است که مقدار موجود را کورکورانه جایگزین می‌کند. معادل یک عملیات put-if-present است. این متد مقداری که از نقشه حذف شده را برمی‌گرداند.

اگر کنترل دقیق‌تری نیاز دارید، از نسخه‌ی overloaded آن استفاده کنید که مقدار قدیمی را به‌عنوان آرگومان دریافت می‌کند: [`replace(key, oldValue, newValue)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html#replace\(K,V,V\)). در این حالت، مقدار فعلی فقط در صورتی با `newValue` جایگزین می‌شود که با `oldValue` مطابقت داشته باشد. این متد اگر جایگزینی انجام شده باشد `true` برمی‌گرداند.

رابطه‌ی [`Map`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html) متدی هم برای جایگزینی تمام مقادیر با استفاده از یک [`BiFunction`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/BiFunction.html) دارد. این BiFunction یک تابع remapping است که کلید و مقدار را دریافت و مقدار جدیدی برمی‌گرداند.

```java
Map<Integer, String> map = new HashMap<>();

map.put(1, "one");
map.put(2, "two");
map.put(3, "three");

map.replaceAll((key, value) -> value.toUpperCase());
map.forEach((key, value) -> IO.println(key + " :: " + value));
```

خروجی:

```
1 :: ONE
2 :: TWO
3 :: THREE
```

## محاسبه‌ی مقادیر

رابطه‌ی [`Map`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html) یک الگوی سوم برای اضافه کردن جفت‌های کلید-مقدار یا تغییر مقادیر موجود ارائه می‌دهد: متدهای [`compute()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html#compute\(K,java.util.function.BiFunction\))، [`computeIfPresent()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html#computeIfPresent\(K,java.util.function.BiFunction\)) و [`computeIfAbsent()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html#computeIfAbsent\(K,java.util.function.Function\)).

این سه متد آرگومان‌های زیر را دریافت می‌کنند:

-   کلیدی که محاسبه روی آن انجام می‌شود
-   یک [`BiFunction`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/BiFunction.html) که به‌عنوان تابع remapping عمل می‌کند (یا mapping function در مورد [`computeIfAbsent()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html#computeIfAbsent\(K,java.util.function.Function\)))

در مورد [`compute()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html#compute\(K,java.util.function.BiFunction\)) و [`computeIfPresent()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html#computeIfPresent\(K,java.util.function.BiFunction\)) این bifunction کلید و مقدار فعلی متصل به آن را دریافت می‌کند.

برای [`compute()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html#compute\(K,java.util.function.BiFunction\))، تابع remapping با دو آرگومان فراخوانی می‌شود: کلید و مقدار موجود (یا null اگر وجود نداشته باشد).

برای [`computeIfPresent()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html#computeIfPresent\(K,java.util.function.BiFunction\))، تابع remapping فقط وقتی فراخوانی می‌شود که مقدار غیر-null به کلید متصل باشد.

برای [`computeIfAbsent()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html#computeIfAbsent\(K,java.util.function.Function\))، چون مقداری متصل به کلید نیست، تابع remapping در واقع یک [`Function`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/Function.html) ساده است که فقط کلید را دریافت می‌کند. این تابع وقتی فراخوانی می‌شود که کلید در نقشه وجود نداشته باشد یا به مقدار null متصل باشد.

> در همه‌ی موارد، اگر bifunction (یا function) مقدار null برگرداند، کلید از نقشه حذف می‌شود. هیچ جفت کلید-مقدار با مقدار null از طریق این سه متد اضافه نمی‌شود.

مهم است بدانید که مقدار برگشتی از این متدها **مقدار جدید** متصل به کلید است (یا null اگر تابع remapping null برگرداند). این با متدهای [`put()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html#put\(K,V\)) متفاوت است که مقدار قبلی را برمی‌گردانند.

یکی از کاربردهای جالب [`computeIfAbsent()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html#computeIfAbsent\(K,java.util.function.Function\)) ایجاد نقشه‌هایی با مقادیر لیستی است. فرض کنید لیست رشته‌های `[one two three four five six seven]` را دارید. نیاز به نقشه‌ای دارید که کلیدها طول کلمات و مقادیر لیست کلمات همان طول باشند:

```
3 :: [one, two, six]
4 :: [four, five]
5 :: [three, seven]
```

بدون متدهای [`compute()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html#compute\(K,java.util.function.BiFunction\)) احتمالاً این کد را می‌نوشتید:

```java
List<String> strings = List.of("one", "two", "three", "four", "five", "six", "seven");
Map<Integer, List<String>> map = new HashMap<>();
for (String word: strings) {
    int length = word.length();
    if (!map.containsKey(length)) {
        map.put(length, new ArrayList<>());
    }
    map.get(length).add(word);
}

map.forEach((key, value) -> IO.println(key + " :: " + value));
```

خروجی مورد انتظار:

```
3 :: [one, two, six]
4 :: [four, five]
5 :: [three, seven]
```

می‌توانید با [`putIfAbsent()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html#putIfAbsent\(K,V\)) این حلقه را ساده‌تر کنید:

```java
List<String> strings = List.of("one", "two", "three", "four", "five", "six", "seven");
Map<Integer, List<String>> map = new HashMap<>();
for (String word: strings) {
    int length = word.length();
    map.putIfAbsent(length, new ArrayList<>());
    map.get(length).add(word);
}

map.forEach((key, value) -> IO.println(key + " :: " + value));
```

خروجی این کد هم همان‌طور است:

```
3 :: [one, two, six]
4 :: [four, five]
5 :: [three, seven]
```

اما [`computeIfAbsent()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html#computeIfAbsent\(K,java.util.function.Function\)) کد را بهتر هم می‌کند:

```java
List<String> strings = List.of("one", "two", "three", "four", "five", "six", "seven");
Map<Integer, List<String>> map = new HashMap<>();
for (String word: strings) {
    int length = word.length();
    map.computeIfAbsent(length, key -> new ArrayList<>())
       .add(word);
}

map.forEach((key, value) -> IO.println(key + " :: " + value));
```

خروجی:

```
3 :: [one, two, six]
4 :: [four, five]
5 :: [three, seven]
```

این کد چگونه کار می‌کند؟

-   اگر کلید در نقشه نباشد، تابع mapping فراخوانی می‌شود و یک لیست خالی ایجاد می‌کند. این لیست توسط [`computeIfAbsent()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html#computeIfAbsent\(K,java.util.function.Function\)) برگردانده می‌شود و کد `word` را به آن اضافه می‌کند.
-   اگر کلید در نقشه باشد، تابع mapping فراخوانی نمی‌شود و مقدار فعلی برگردانده می‌شود. این همان لیست نیمه‌پر است که باید `word` را به آن اضافه کنید.

> این کد بسیار کارآمدتر از نسخه‌ی [`putIfAbsent()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html#putIfAbsent\(K,V\)) است. لیست خالی فقط در صورت نیاز ساخته می‌شود. اگر شیء‌ای که به نقشه اضافه می‌کنید باید on-demand ساخته شود، [`computeIfAbsent()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html#computeIfAbsent\(K,java.util.function.Function\)) بر [`putIfAbsent()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html#putIfAbsent\(K,V\)) ارجحیت دارد.

## ادغام مقادیر

الگوی [`computeIfAbsent()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html#computeIfAbsent\(K,java.util.function.Function\)) زمانی خوب عمل می‌کند که مقادیر نقشه ادغام‌هایی از مقادیر دیگر باشند. اما یک محدودیت وجود دارد: ساختار پشتیبان باید mutable باشد (مثل [`ArrayList`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/ArrayList.html)).

فرض کنید به‌جای لیست کلمات، به ادغام رشته‌ای کلمات نیاز دارید. [`String`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/String.html) اینجا به‌عنوان ادغام رشته‌های دیگر دیده می‌شود اما یک container mutable نیست.

دقیقاً همین‌جاست که متد [`merge()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html#merge\(K,V,java.util.function.BiFunction\)) به کمک می‌آید. این متد سه آرگومان دریافت می‌کند:

-   یک کلید
-   مقداری که می‌خواهید به آن کلید متصل کنید
-   یک [`BiFunction`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/BiFunction.html) remapping

اگر کلید در نقشه نباشد یا به null متصل باشد، مقدار مستقیماً به کلید متصل می‌شود.

اگر کلید به مقدار غیرnull متصل باشد، تابع remapping با مقدار موجود و مقدار جدید فراخوانی می‌شود. اگر تابع remapping null برگرداند، کلید حذف می‌شود. در غیر این صورت مقدار تولیدشده به کلید متصل می‌شود.

```java
List<String> strings = List.of("one", "two", "three", "four", "five", "six", "seven");
Map<Integer, String> map = new HashMap<>();
for (String word: strings) {
    int length = word.length();
    map.merge(length, word, 
              (existingValue, newWord) -> existingValue + ", " + newWord);
}

map.forEach((key, value) -> IO.println(key + " :: " + value));
```

خروجی:

```
3 :: one, two, six
4 :: four, five
5 :: three, seven
```

> در هر دو الگو ([`computeIfAbsent()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html#computeIfAbsent\(K,java.util.function.Function\)) و [`merge()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html#merge\(K,V,java.util.function.BiFunction\)))، ممکن است سوال پیش بیاید چرا lambda آرگومانی می‌گیرد که در context آن موجود است و می‌توانست capture شود. پاسخ: برای دلایل عملکردی، prefer کردن non-capturing lambdas نسبت به capturingها بهتر است.

## تمرین عملیات Map

### چاپ محتوای نقشه با BiConsumer

```java
Map<String, Integer> scores = Map.of(
   "Alice", 95,
   "Bob", 87,
   "Carol", 92,
   "David", 78
);

IO.println("Original Scores:");
scores.forEach((name, score) -> IO.println(name + ": " + score));
```

خروجی:

```
Original Scores:
Carol: 92
Alice: 95
Bob: 87
David: 78
```

### جایگزینی مقادیر

```java
Map<String, Integer> scores = Map.of(
   "Alice", 95,
   "Bob", 87,
   "Carol", 92,
   "David", 78
);
// make scores modifiable
scores = new HashMap<>(scores);

// Replace operations
scores.replace("Alice", 97);
scores.replace("Eve", 85);
scores.replace("Bob", 87, 90);

IO.println("");
IO.println("After specific replacements:");
scores.forEach((name, score) -> IO.println("   " + name + ": " + score));

scores.replaceAll((name, score) -> score + 5);

IO.println("");
IO.println("After adding 5 bonus points to everyone:");
scores.forEach((name, score) -> IO.println("   " + name + ": " + score));
```

خروجی:

```
After specific replacements:
   David: 78
   Carol: 92
   Bob: 90
   Alice: 97
After adding 5 bonus points to everyone:
   David: 83
   Carol: 97
   Bob: 95
   Alice: 102
```

### تمرین عملیات compute

```java
Map<String, Integer> inventory = Map.of(
   "apples", 50,
   "bananas", 30,
   "oranges", 25);
inventory = new HashMap<>(inventory);

IO.println("Initial inventory:");
inventory.forEach((item, count) -> IO.println("   " + item + ": " + count));

inventory.compute("apples", (item, count) -> count != null ? count + 20 : 20);
inventory.computeIfPresent("bananas", (item, count) -> count - 5);
inventory.computeIfAbsent("grapes", item -> 15);

IO.println("");
IO.println("After compute operations:");
inventory.forEach((item, count) -> IO.println("   " + item + ": " + count));

inventory.computeIfPresent("nonexistent", (item, count) -> 999);
inventory.computeIfAbsent("pears", item -> 12);

IO.println("");
IO.println("Final inventory:");
inventory.forEach((item, count) -> IO.println("   " + item + ": " + count));
```

خروجی:

```
Initial inventory:
   apples: 50
   bananas: 30
   oranges: 25
After compute operations:
   apples: 70
   bananas: 25
   grapes: 15
   oranges: 25
Final inventory:
   bananas: 25
   oranges: 25
   pears: 12
   apples: 70
   grapes: 15
```

### گروه‌بندی لیست با ComputeIfAbsent

```java
List<String> words = List.of(
   "java", "python", "go", "rust", 
   "c++", "swift", "kotlin", "html", 
   "css");
Map<Integer, List<String>> wordsByLength = new HashMap<>();

for (String word : words) {
   wordsByLength
      .computeIfAbsent(word.length(), _ -> new ArrayList<>()).add(word);
}

IO.println("Words grouped by length:");
wordsByLength.forEach((length, wordList) ->
IO.println("   " + length + " letters: " + wordList));
```

خروجی:

```
Words grouped by length:
   2 letters: [go]
   3 letters: [c++, css]
   4 letters: [java, rust, html]
   5 letters: [swift]
   6 letters: [python, kotlin]
```

در مثال دیگر، می‌توانید دانشجویان را بر اساس نمره گروه‌بندی کنید:

```java
String[] students = 
   {"Alice-A", "Bob-B", "Carol-A", "David-C", "Eve-B", "Frank-A"};
Map<String, List<String>> studentsByGrade = new HashMap<>();

for (String student : students) {
   String[] parts = student.split("-");
   String name = parts[0];
   String grade = parts[1];

   studentsByGrade
      .computeIfAbsent(grade, _ -> new ArrayList<>()).add(name);
}

IO.println("");
IO.println("Students grouped by grade:");
studentsByGrade.forEach(
   (grade, studentList) ->
      IO.println("Grade " + grade + ": " + studentList));
```

خروجی:

```
Students grouped by grade:
Grade A: [Alice, Carol, Frank]
Grade B: [Bob, Eve]
Grade C: [David]
```

### استفاده از Merge

```java
String text = "Duke loves Java!";
Map<Character, Integer> charCount = new HashMap<>();

for (char c : text.toCharArray()) {
   if (Character.isLetter(c)) {
      c = Character.toLowerCase(c);
      charCount.merge(c, 1, (oldCount, newCount) -> oldCount + newCount);
   }
}

IO.println("Character frequencies:");
charCount.forEach((character, count) ->
IO.println("'" + character + "': " + count));
```

خروجی:

```
Character frequencies:
'a': 2
's': 1
'd': 1
'e': 2
'u': 1
'v': 2
'j': 1
'k': 1
'l': 1
'o': 1
```

می‌توانید فراوانی کلمات متن را هم بشمارید:

```java
String[] sentence = {
   "the", "quick", "brown", "fox", 
   "jumps", "over", "the", "lazy", "dog"};
Map<String, Integer> wordCount = new HashMap<>();

for (String word : sentence) {
   wordCount.merge(word, 1, Integer::sum);
}

IO.println("Word frequencies:");
wordCount.forEach(
   (word, count) ->
      IO.println("'" + word + "': " + count));
```

خروجی:

```
Word frequencies:
'over': 1
'the': 2
'quick': 1
'lazy': 1
'jumps': 1
'brown': 1
'dog': 1
'fox': 1
```

همچنین می‌توانید از [`Map.merge()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html#merge\(K,V,java.util.function.BiFunction\)) برای ادغام نقشه‌های کامل استفاده کنید.

```java
Map<String, Integer> sales1 = 
   Map.of("Product A", 100, "Product B", 150);
Map<String, Integer> sales2 = 
   Map.of("Product B", 75, "Product C", 200);
Map<String, Integer> totalSales = new HashMap<>(sales1);

sales2.forEach(
   (product, amount) ->
      totalSales.merge(product, amount, Integer::sum));

IO.println("Combined sales:");
totalSales.forEach(
   (product, total) ->
      IO.println(product + ": " + total));
```

خروجی:

```
Combined sales:
Product A: 100
Product B: 225
Product C: 200
```
