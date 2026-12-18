---
title: "Records"
section: "Records"
document: "Java"
order: 1
---

# Records

زبان جاوا چندین راه برای ایجاد کلاس غیرقابل تغییر (Immutable) ارائه می‌دهد. ساده‌ترین راه ایجاد کلاس `final` با فیلدهای `final` و Constructor برای مقداردهی اولیه آن‌هاست. در اینجا نمونه‌ای از چنین کلاسی آمده:

```java
public final class Point {
    private final int x;
    private final int y;

    public Point(int x, int y) {
        this.x = x;
        this.y = y;
    }

    public int x() { return x; }
    public int y() { return y; }

    public String toString() {
        return String.format("Point[x=%d, y=%d]", x, y);
    }

    public boolean equals(Object o) {
        if (!(o instanceof Point other))
            return false;
        return this.x == other.x && this.y == other.y;
    }

    public int hashCode() {
        return Objects.hash(x, y);
    }
}
```

حالا که این عناصر را نوشته‌اید، باید Accessorها را برای فیلدها اضافه کنید. همچنین متد [`toString()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html#toString\(\)) و احتمالاً [`equals()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html#equals\(java.lang.Object\)) و [`hashCode()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html#hashCode\(\)) اضافه می‌کنید. نوشتن دستی تمام این‌ها بسیار خسته‌کننده و مستعد خطا است. خوشبختانه IDE شما این متدها را برای شما تولید می‌کند.

اگر نیاز دارید نمونه‌های این کلاس را از یک برنامه به برنامه دیگر منتقل کنید، ممکن است سریال‌سازی (Serializable) کردن این کلاس را هم در نظر بگیرید. JDK چندین راه برای کنترل سریال‌سازی ارائه می‌دهد.

در نهایت، کلاس `Point` شما ممکن است صدها خط طول داشته باشد، عمدتاً پر از کد تولیدشده توسط IDE، فقط برای مدل‌سازی یک تجمع غیرقابل تغییر از دو عدد صحیح که باید در فایل بنویسید.

**Records** برای تغییر این وضعیت به JDK اضافه شده‌اند. Records تمام این کارها را با **یک خط کد** انجام می‌دهند. فقط کافی است وضعیت Record را اعلام کنید؛ بقیه توسط کامپایلر برای شما تولید می‌شود.

---

## Records به کمک می‌آیند

Records اینجا هستند تا این کد را بسیار ساده‌تر کنند. از Java SE 14 به بعد، می‌توانید کد زیر را بنویسید:

```java
public record Point(int x, int y) {}
```

این یک خط کد عناصر زیر را برای شما ایجاد می‌کند:

1.  کلاسی **غیرقابل تغییر** با دو فیلد `x` و `y` از نوع `int`
2.  **Canonical Constructor** برای مقداردهی اولیه این دو فیلد
3.  متدهای [`toString()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html#toString\(\))، [`equals()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html#equals\(java.lang.Object\)) و [`hashCode()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html#hashCode\(\)) با رفتار پیش‌فرض که معادل آن چیزی است که IDE تولید می‌کند
4.  قابلیت پیاده‌سازی [`Serializable`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/io/Serializable.html) برای ارسال نمونه‌های `Point` از طریق شبکه یا فایل‌سیستم

Records ایجاد تجمع‌های غیرقابل تغییر داده را بسیار ساده‌تر می‌کنند، بدون نیاز به IDE. خطر باگ را کاهش می‌دهند چون هر بار که اجزای Record را تغییر می‌دهید، کامپایلر خودکار متدهای [`equals()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html#equals\(java.lang.Object\)) و [`hashCode()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html#hashCode\(\)) را به‌روز می‌کند.

---

## کلاس یک Record

Record نوع خاصی از کلاس است که با کلمه کلیدی `record` به جای `class` اعلام می‌شود:

```java
public record Point(int x, int y) {}
```

کلاسی که کامپایلر هنگام ایجاد Record برای شما می‌سازد **final** است.

این کلاس از [`java.lang.Record`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Record.html) ارث می‌برد. بنابراین Record شما نمی‌تواند از هیچ کلاس دیگری ارث ببرد. Record می‌تواند هر تعداد Interface پیاده‌سازی کند.

---

## تعریف اجزای Record

بلوکی که بلافاصله بعد از نام Record می‌آید `(int x, int y)` **اجزای (Components)** Record به نام `Point` را اعلام می‌کند. برای هر جزء، کامپایلر فیلدی `private final` با همان نام جزء ایجاد می‌کند. می‌توانید هر تعداد جزء در Record داشته باشید.

در این مثال، کامپایلر دو فیلد `private final` از نوع `int` به نام‌های `x` و `y` ایجاد می‌کند.

علاوه بر این فیلدها، کامپایلر برای هر جزء یک **Accessor** تولید می‌کند. Accessor متدی است با همان نام جزء که مقدار آن را برمی‌گرداند. برای Record `Point`، دو متد تولیدشده:

```java
public int x() { return this.x; }
public int y() { return this.y; }
```

اگر این پیاده‌سازی برای برنامه شما کار می‌کند، نیازی به اضافه کردن چیزی نیست. البته می‌توانید متدهای Accessor خود را تعریف کنید. مثلاً برای برگرداندن کپی دفاعی یک فیلد خاص مفید است.

آخرین عناصر تولیدشده توسط کامپایلر، بازنویسی متدهای [`toString()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html#toString\(\))، [`equals()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html#equals\(java.lang.Object\)) و [`hashCode()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html#hashCode\(\)) از کلاس [`Object`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html) هستند.

---

## چیزهایی که نمی‌توان به Record اضافه کرد

سه چیز وجود دارد که نمی‌توان به Record اضافه کرد:

1.  نمی‌توانید هیچ فیلد instance در Record اعلام کنید — نمی‌توانید فیلدی اضافه کنید که با جزئی مطابقت نداشته باشد.
2.  نمی‌توانید initializer فیلد تعریف کنید.
3.  نمی‌توانید initializer instance اضافه کنید.

می‌توانید فیلدهای static با initializer و static initializer ایجاد کنید.

---

## ساخت Record با Canonical Constructor

کامپایلر همچنین Constructor‌ای به نام **Canonical Constructor** برای شما ایجاد می‌کند. این Constructor اجزای Record را به‌عنوان آرگومان‌ها می‌پذیرد و مقادیرشان را به فیلدهای کلاس Record کپی می‌کند.

مواقعی وجود دارد که نیاز به بازنویسی این رفتار پیش‌فرض دارید. دو مورد را بررسی کنیم:

1.  نیاز به **اعتبارسنجی وضعیت** Record دارید
2.  نیاز به **کپی دفاعی** یک جزء قابل تغییر دارید

---

## استفاده از Compact Constructor

می‌توانید از دو نحو متفاوت برای بازتعریف Canonical Constructor استفاده کنید: **Compact Constructor** یا خود Canonical Constructor.

فرض کنید Record زیر را دارید:

```java
public record Range(int start, int end) {
    public Range {
        if (end < start)
            throw new IllegalArgumentException("end < start");
    }
}
```

برای Record به نام `Range`، منطقی است `end` بزرگ‌تر از `start` باشد. می‌توانید قانون اعتبارسنجی با نوشتن Compact Constructor اضافه کنید.

Compact Canonical Constructor نیازی به اعلام بلوک پارامترها ندارد.

> **نکته:** اگر این نحو را انتخاب کنید، نمی‌توانید مستقیماً به فیلدهای Record مقدار بدهید (مثلاً با `this.start = start`) — این کار توسط کد اضافه‌شده توسط کامپایلر انجام می‌شود. اما می‌توانید مقادیر جدیدی به پارامترها اختصاص دهید، که به نتیجه یکسانی منجر می‌شود.

---

## استفاده از Canonical Constructor

اگر شکل غیرcompacted را ترجیح می‌دهید، می‌توانید Canonical Constructor را خودتان تعریف کنید:

```java
public record Range(int start, int end) {
    public Range(int start, int end) {
        if (end < start)
            throw new IllegalArgumentException("end < start");
        this.start = start;
        this.end = end;
    }
}
```

در این حالت Constructor‌ای که می‌نویسید باید مقادیر را به فیلدها اختصاص دهد.

اگر اجزای Record شما غیرقابل تغییر نیستند، باید کپی دفاعی از آن‌ها در Canonical Constructor و Accessorها در نظر بگیرید.

---

## تعریف هر Constructor

می‌توانید هر Constructor‌ای به Record اضافه کنید، به شرطی که آن Constructor، Canonical Constructor را فراخوانی کند.

Record `State` زیر را بررسی کنیم. سه جزء دارد:

1.  نام این ایالت
2.  نام پایتخت این ایالت
3.  لیستی از نام شهرها که ممکن است خالی باشد

باید کپی دفاعی از لیست شهرها ذخیره شود تا مطمئن شوید از بیرون Record تغییر نمی‌کند. این با بازتعریف Canonical Constructor با فرم compact امکان‌پذیر است:

```java
public record State(String name, String capital, List<String> cities) {
    public State {
        cities = List.copyOf(cities);
    }
}
```

Constructor‌ای که این لیست شهرها را نمی‌گیرد ممکن است مفید باشد. Constructor دیگری فقط نام ایالت و پایتخت را بگیرد. این Constructor دوم باید Canonical Constructor را فراخوانی کند:

```java
public State(String name, String capital) {
    this(name, capital, List.of());
}
```

سپس به جای ارسال لیست شهرها، می‌توانید شهرها را به‌عنوان vararg ارسال کنید. Constructor سومی ایجاد کنید:

```java
public State(String name, String capital, String... cityNames) {
    this(name, capital, Arrays.asList(cityNames));
}
```

> **نکته:** متد [`List.copyOf()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/List.html#copyOf\(java.util.Collection\)) مقادیر `null` در Collection را نمی‌پذیرد.

---

## دریافت وضعیت Record

نیازی به اضافه کردن Accessor به Record نیست، چون کامپایلر این کار را برای شما انجام می‌دهد. Record یک متد Accessor به ازای هر جزء دارد که همان نام جزء را دارد.

Record `Point` از بخش اول دو متد Accessor دارد: `x()` و `y()` که مقدار اجزای مربوطه را برمی‌گردانند.

مواقعی وجود دارد که باید Accessor خود را تعریف کنید. مثلاً اگر Record `State` کپی دفاعی Unmodifiable از لیست `cities` را در هنگام ساخت ایجاد نکرده باشد، باید در Accessor این کار را انجام دهید:

```java
public record State(String name, String capital, List<String> cities) {
    public List<String> cities() {
        return List.copyOf(cities);
    }
}
```

---

## سریال‌سازی Records

Records می‌توانند سریال‌سازی و دیسریال‌سازی شوند اگر کلاس Record [`Serializable`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/io/Serializable.html) را پیاده‌سازی کند. اما محدودیت‌هایی وجود دارد:

1.  هیچ‌یک از سیستم‌های جایگزین سریال‌سازی پیش‌فرض برای Records در دسترس نیستند. ایجاد [`writeObject()`](https://docs.oracle.com/en/java/javase/26/docs/specs/serialization/output.html#the-writeobject-method) و [`readObject()`](https://docs.oracle.com/en/java/javase/26/docs/specs/serialization/input.html#the-readobject-method) تأثیری ندارد، پیاده‌سازی [`Externalizable`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/io/Externalizable.html) هم همین‌طور.
2.  Records می‌توانند به‌عنوان شی پروکسی برای سریال‌سازی اشیای دیگر استفاده شوند. متد [`readResolve()`](https://docs.oracle.com/en/java/javase/26/docs/specs/serialization/input.html#the-readresolve-method) می‌تواند Record برگرداند. اضافه کردن [`writeReplace()`](https://docs.oracle.com/en/java/javase/26/docs/specs/serialization/output.html#the-writereplace-method) در Record هم امکان‌پذیر است.
3.  **دیسریال‌سازی Record همیشه Canonical Constructor را فراخوانی می‌کند.** پس تمام قوانین اعتبارسنجی که در این Constructor اضافه می‌کنید هنگام دیسریال‌سازی اعمال می‌شوند.

این باعث می‌شود Records انتخاب بسیار خوبی برای ایجاد Data Transport Object در برنامه شما باشند.

---

## استفاده از Records در مورد واقعی

Records مفهومی همه‌کاره هستند که می‌توانید در بسیاری از زمینه‌ها از آن‌ها استفاده کنید.

اولین کاربرد: حمل داده در مدل شی برنامه. می‌توانید از Records برای آنچه برایش طراحی شده‌اند استفاده کنید: **به‌عنوان حامل داده غیرقابل تغییر**.

چون می‌توانید Records محلی اعلام کنید، می‌توانید از آن‌ها برای بهبود خوانایی کد هم استفاده کنید.

فرض کنید دو موجودیت به‌صورت Record مدل‌شده دارید: `City` و `State`:

```java
record City(String name, String state) {}
record State(String name) {}
```

فرض کنید لیستی از شهرها دارید و باید ایالتی با بیشترین تعداد شهر را محاسبه کنید. می‌توانید از Stream API استفاده کنید تا ابتدا هیستوگرام ایالت‌ها با تعداد شهر هر کدام بسازید. این هیستوگرام با [`Map`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html) مدل می‌شود:

```java
var histogram = cities.stream()
    .collect(groupingBy(City::state, counting()));
```

گرفتن بیشترین مقدار این هیستوگرام کد عمومی زیر است:

```java
var max = histogram.entrySet().stream()
    .max(comparing(Map.Entry::getValue))
    .orElseThrow();
```

این آخرین قطعه کد فنی است و هیچ معنای تجاری حمل نمی‌کند چون از نمونه [`Map.Entry`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.Entry.html) برای مدل‌سازی هر عنصر هیستوگرام استفاده می‌کند.

استفاده از Record محلی این وضعیت را به‌شدت بهبود می‌بخشد. کد زیر Record کلاس جدیدی ایجاد می‌کند که ایالت و تعداد شهر آن ایالت را ترکیب می‌کند. Constructor‌ای دارد که نمونه [`Map.Entry`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.Entry.html) را به‌عنوان پارامتر می‌پذیرد:

```java
record NumberOfCitiesPerState(State state, long count) {
    NumberOfCitiesPerState(Map.Entry<State, Long> entry) {
        this(entry.getKey(), entry.getValue());
    }
}
```

چون باید این تجمع‌ها را بر اساس تعداد شهر مقایسه کنید، متد Factory اضافه کنید:

```java
record NumberOfCitiesPerState(State state, long count) {
    NumberOfCitiesPerState(Map.Entry<State, Long> entry) {
        this(entry.getKey(), entry.getValue());
    }

    static Comparator<NumberOfCitiesPerState> byCount() {
        return Comparator.comparingLong(NumberOfCitiesPerState::count);
    }
}
```

حالا کد شما به‌صورت معناداری بیشترین مقدار را استخراج می‌کند:

```java
var max = histogram.entrySet().stream()
    .map(NumberOfCitiesPerState::new)
    .max(NumberOfCitiesPerState.byCount())
    .orElseThrow();
```

کد شما اکنون خواناتر، قابل‌فهم‌تر، کمتر مستعد خطا و در درازمدت آسان‌تر برای نگهداری است.
