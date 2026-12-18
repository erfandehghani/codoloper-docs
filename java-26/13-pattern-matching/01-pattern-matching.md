---
title: "Pattern Matching"
section: "Pattern Matching"
document: "Java"
order: 1
---

# Pattern Matching

پترن مچینگ یا **الگویابی (Pattern Matching)** ویژگی کاملاً جدید و رو‌به‌رشدی در زبان جاواست. برخی از بخش‌های این ویژگی به صورت ویژگی‌های نهایی (Final) ارائه شده‌اند، برخی در قالب ویژگی‌های پیش‌نمایش (Preview) منتشر شده‌اند و برخی دیگر هنوز در حال بحث و بررسی هستند.

اگر می‌خواهید درباره الگویابی بیشتر بدانید و نظرات خود را ارسال کنید، می‌توانید به صفحه **پروژه Amber** مراجعه کنید. این صفحه مرجع اصلی برای تمامی مباحث مربوط به Pattern Matching در زبان جاوا است.

اگر با مفهوم الگویابی آشنا نیستید، ممکن است اولین چیزی که به ذهنتان می‌رسد «پترن مچینگ در عبارت‌های باقاعده (Regular Expressions یا Regex)» باشد. اگر این‌طور است، شاید بپرسید عبارت‌های باقاعده چه ارتباطی با **"Pattern Matching for instanceof"** دارند؟

عبارت‌های باقاعده شکلی از الگویابی هستند که برای تحلیل و بررسی رشته‌های متنی (String) ایجاد شده‌اند و نقطه شروع خوب و ساده‌ای برای درک این مفهوم محسوب می‌شوند.

کد زیر را در نظر بگیرید:

```
String sonnet = "From fairest creatures we desire increase,\n" +
        "That thereby beauty's rose might never die,\n" +
        "But as the riper should by time decease\n" +
        "His tender heir might bear his memory:\n" +
        "But thou, contracted to thine own bright eyes,\n" +
        "Feed'st thy light's flame with self-substantial fuel,\n" +
        "Making a famine where abundance lies,\n" +
        "Thyself thy foe, to thy sweet self too cruel.\n" +
        "Thou that art now the world's fresh ornament,\n" +
        "And only herald to the gaudy spring,\n" +
        "Within thine own bud buriest thy content,\n" +
        "And, tender churl, mak'st waste in niggardly.\n" +
        "Pity the world, or else this glutton be,\n" +
        "To eat the world's due, by the grave and thee.";

Pattern pattern = Pattern.compile("\\bflame\\b");
Matcher matcher = pattern.matcher(sonnet);
while (matcher.find()) {
    String group = matcher.group();
    int start = matcher.start();
    int end = matcher.end();
    IO.println(group + " " + start + " " + end);
}
```

این کد اولین غزل شکسپیر را به عنوان یک متن دریافت کرده و آن را با عبارت باقاعده `bflame\b\` تحلیل می‌کند. این عبارت با `b\` شروع و تمام می‌شود. این کاراکتر ویژه در Regex معنای خاصی دارد: نشان‌دهنده مرز (ابتدا یا انتهای) یک کلمه است. در این مثال، یعنی این الگو دقیقاً با کلمه **flame** مطابقت پیدا می‌کند.

اگر این کد را اجرا کنید، خروجی زیر چاپ می‌شود:

```
flame 233 238
```

این نتیجه نشان می‌دهد که یک بار وقوع کلمه flame بین اندیس‌های ۲۳۳ تا ۲۳۸ در متن پیدا شده است.

الگویابی با عبارت‌های باقاعده به این شکل کار می‌کند:

1.  یک الگوی داده‌شده (در این مثال کلمه flame) را با یک متن تطبیق می‌دهد.
    
2.  سپس اطلاعاتی درباره محل مطابقتِ الگو به شما ارائه می‌دهد.
    

سه‌مفهوم اصلی وجود دارد که باید برای ادامه این آموزش در نظر داشته باشید:

-   **هدف تطبیق (Matched Target):** چیزی که می‌خواهید الگو را روی آن اعمال کنید (در اینجا متن غزل).
    
-   **الگو (Pattern):** چیزی که متن را با آن می‌سنجید (در اینجا عبارت باقاعده flame).
    
-   **نتیجه تطبیق (Matching Result):** خروجی حاصلی از تطبیق (در اینجا اندیس شروع و پایان).
    

این سه عنصر، ارکان اصلی مفهوم **الگویابی (Pattern Matching)** هستند.

## الگویابی برای دستور instanceof (Pattern Matching for Instanceof)

### تطبیق هر شیء با یک نوع داده با استفاده از instanceof

روش‌های مختلفی برای توسعه الگویابی وجود دارد. اولین روشی که بررسی می‌کنیم **Pattern Matching for instanceof** نام دارد که از نسخه **Java SE 16** به عنوان یک ویژگی رسمی و نهایی (Final) منتشر شد.

بیایید مثال بخش قبل را برای استفاده در `instanceof` توسعه دهیم:

```
public void print(Object o) {
    if (o instanceof String s){
        IO.println("This is a String of length " + s.length());
    } else {
        IO.println("This is not a String");
    }
}
```

بیایید ۳ عنصر اصلی الگویابی را در این مثال بررسی کنیم:

1.  **هدف تطبیق (Matched Target):** هر شیء با هر نوع داده‌ای. در این مثال، عملوند سمت چپِ عملگر `instanceof` یعنی `o` است.
    
2.  **الگو (Pattern):** یک نوع داده (Type) که به دنبال آن یک متغیر تعریف شده است؛ یعنی سمت راستِ عملگر `instanceof`. این نوع می‌تواند یک کلاس، کلاس انتزاعی یا اینترفیس باشد. در این مثال `String s` است.
    
3.  **نتیجه تطبیق (Matching Result):** یک ارجاع (Reference) جدید به هدفِ تطبیق‌یافته که درون متغیری که به همراه الگو تعریف شده (`s`) قرار می‌گیرد. این متغیر تنها در صورتی ساخته می‌شود که هدف با الگو مطابقت داشته باشد. متغیر `s` اصطلاحاً **Pattern Variable (متغیر الگو)** نامیده می‌شود.
    

این سینتکس ویژه که در آن می‌توانید یک متغیر را هم‌زمان با تعیین نوع در `instanceof` تعریف کنید، ساختار جدیدی است که در Java SE 16 به جاوا اضافه شده است.

الگوی `String s` یک **الگوی نوع (Type Pattern)** نامیده می‌شود زیرا نوعِ داده‌ی هدف را بررسی می‌کند. با توجه به اینکه `String` از `CharSequence` ارث‌بری دارد، الگوی زیر نیز مطابقت خواهد داشت:

```
public void print(Object o) {
    if (o instanceof CharSequence cs) {
        IO.println("This is a CharSequence of length " + cs.length());
    }
}
```

### استفاده از متغیر الگو (Pattern Variable)

کامپایلر به شما اجازه می‌دهد از متغیر `s` در هر جایی که منطقی باشد استفاده کنید. اولین محدوده (Scope) که به ذهن می‌رسد بدنه دستور `if` است، اما می‌توانید از این متغیر در بخش‌هایی از خود شرط `if` نیز استفاده کنید.

کد زیر بررسی می‌کند که آیا شیء ورودی نمونه‌ای از کلاس `String` است و آیا رشته‌ای غیرخالی است یا خیر. همان‌طور که می‌بینید، در عبارت بولین بعد از `&&` از متغیر `s` استفاده شده است. این کار کاملاً منطقی است زیرا بخش دوم عبارت شرطی تنها زمانی ارزیابی می‌شود که بخش اول `true` باشد؛ و فقط در همان حالت است که متغیر `s` ایجاد می‌شود:

```
public void print(Object object) {
    if (object instanceof String s && !s.isEmpty()) {
        int length = s.length();
        IO.println("This object is a non-empty string of length " + length);
    } else {
        IO.println("This object is not a string.");
    }
}
```

در برخی موارد، کد شما نوع واقعی یک متغیر را بررسی می‌کند و اگر آن نوعِ مورد نظر نباشد، ادامه اجرای متد را متوقف می‌کند (Guard Clause). کد زیر شکل سنتی این کار است:

```
public void print(Object o) {
    if (!(o instanceof String)) {
        return;
    }
    String s = (String)o; // Casting دستی و اجباری
    // کاری با s انجام بده
}
```

با استفاده از Pattern Matching for instanceof در Java SE 16، می‌توانید این کد را بسیار تمیزتر بنویسید:

```
public void print(Object o) {
    if (!(o instanceof String s)) {
        return; // اگر رشته نباشد، متد در همین جا متوقف می‌شود...
    }

    // ... بنابراین متغیر s در ادامه این خط قابل دسترسی است!
    IO.println("This is a String of length " + s.length());
}
```

متغیر الگوی `s` خارج از دستور `if` نیز قابل دسترسی است، **به شرطی که** اجرای برنامه در صورت برقرار نبودن شرط، با `return` یا پرتاب یک استثنا (Exception) از متد خارج شود. اگر کد بتواند شرط `if` را اجرا کرده و سپس به بقیه متد ادامه دهد، متغیر الگو ساخته نخواهد شد؛ همان‌طور که در مثال زیر می‌بینید:

```
public void print(Object o) {
    if (!(o instanceof String s)) {
        IO.println("No string: " + o); // کد در اینجا از متد خارج نمی‌شود...
    }

    // ... بنابراین متغیر s در این خط در دسترس نیست و خطای کامپایلر دریافت می‌کنید!
    IO.println("This is a String of length " + s.length());
}
```

در برخی موارد، کامپایلر می‌تواند غیرممکن بودن تطبیق را تشخیص دهد:

```
Double pi = Math.PI;
if (pi instanceof String s) {
    // این شرط هرگز درست نخواهد بود!
}
```

کامپایلر می‌داند که کلاس `String` نهایی (`final`) است، بنابراین هیچ راهی وجود ندارد که متغیر `pi` از نوع `Double` بتواند `String` باشد. در نتیجه کامپایلر روی این کد خطای کامپایل می‌دهد.

### نوشتن کدهای تمیزتر با Pattern Matching for instanceof

استفاده از این ویژگی در موارد زیادی باعث خوانایی بسیار بیشتر کد می‌شود.

کلاس `Point` زیر را همراه با متد `()equals` در نظر بگیرید (متد `()hashCode` حذف شده است):

```
public class Point {
    private int x;
    private int y;

    // روش سنتی و قدیمی
    public boolean equals(Object o) {
        if (!(o instanceof Point)) {
            return false;
        }
        Point point = (Point) o; // نیاز به Casting دستی
        return x == point.x && y == point.y;
    }
}
```

این روش کلاسیکِ نوشتن متد `()equals` است که معمولاً محیط‌های توسعه (IDE) هم به همین شکل آن را تولید می‌کردند.

شما می‌توانید متد `()equals` را با استفاده از ویژگی Pattern Matching به شکلی بسیار خلاصه‌تر و خواناتر بازنویسی کنید:

```
// روش مدرن و تمیز
public boolean equals(Object o) {
    return o instanceof Point point &&
            x == point.x &&
            y == point.y;
}
```

## الگویابی برای دستور switch (Pattern Matching for Switch)

### توسعه عبارات Switch برای استفاده از الگوی نوع (Type Pattern) در لیبل‌های Case

ویژگی **Pattern Matching for Switch** یکی از قابلیت‌های رسمی و نهایی (Final) در **JDK 21** است (که پیش‌تر به صورت ویژگی پیش‌نمایش در نسخه SE 17 تا 20 ارائه شده بود).

الگویابی برای switch از دستورات یا عبارات switch استفاده کرده و به شما امکان می‌دهد یک **هدف (Matched Target)** را هم‌زمان با چندین الگو تطبیق دهید. تا این جا، الگوها همان **الگوهای نوع (Type Patterns)** هستند؛ مانند آنچه در `instanceof` دیدیم.

در این حالت، **هدف** همان عبارت انتخابی (Selector Expression) در switch است. هر `case` از عبارت switch، خود یک الگوی نوع است که از سینتکس قبلی پیروی می‌کند.

کد زیر را در نظر بگیرید:

```
Object o = ...; // هر شیء اختیاری
String formatted = null;
if (o instanceof Integer i) {
    formatted = String.format("int %d", i);
} else if (o instanceof Long l) {
    formatted = String.format("long %d", l);
} else if (o instanceof Double d) {
    formatted = String.format("double %f", d);
} else {
    formatted = String.format("Object %s", o.toString());
}
```

می‌بینید که کد بالا شامل سه الگوی نوع است (یکی برای هر `if`). الگویابی برای switch اجازه می‌دهد این کد را به شکل زیر بنویسید:

```
Object o = ...; // هر شیء اختیاری
String formatter = switch(o) {
    case Integer i -> String.format("int %d", i);
    case Long l    -> String.format("long %d", l);
    case Double d  -> String.format("double %f", d);
    default        -> String.format("Object %s", o.toString());
};
```

الگویابی در switch نه‌تنها کد شما را خواناتر می‌کند، بلکه **کارایی و سرعت (Performance)** آن را هم افزایش می‌دهد. ارزیابی یک زنجیره `if-else-if` متناسب با تعداد شاخه‌هاست (ارزیابی به صورت خطی یا $O(n)$)؛ یعنی دو برابر شدن تعداد شاخه‌ها زمان اجرا را دو برابر می‌کند. اما ارزیابی `switch` به تعداد `case`ها بستگی ندارد و پیچیدگی زمانی آن از مرتبه $O(1)$ است.

به‌طور کلی تا به این‌جا، این یک توسعه در خودِ الگویابی نیست، بلکه ویژگی جدیدی در `switch` است که **الگوی نوع** را به عنوان لیبلِ `case` می‌پذیرد.

در نسخه‌های قبلی، عبارت switch موارد زیر را به عنوان لیبل پذیرش می‌کرد:

-   انواع عددی: `byte` ،`short` ،`char` و `int` (نوع `long` پشتیبانی نمی‌شد)
    
-   کلاس‌های wrapper معادل آن‌ها: `Byte` ،`Short` ،`Character` و `Integer`
    
-   نوع `String`
    
-   انواع Enum
    

ویژگی Pattern matching for switch امکان استفاده از **الگوهای نوع (Type Patterns)** را در لیبل‌های case اضافه کرده است.

### استفاده از الگوهای شرطی (Guarded Patterns)

در موضوع Pattern Matching for instanceof دیدید که متغیر الگوی ساخته‌شده را می‌توان در ادامه عبارت‌های بولین (Boolean) استفاده کرد؛ مانند کد زیر:

```
Object object = ...; // هر شیء اختیاری
if (object instanceof String s && !s.isEmpty()) {
    int length = s.length();
    IO.println("This object is a non-empty string of length " + length);
}
```

این ساختار در دستور `if` به‌خوبی کار می‌کند، زیرا آرگومان ورودی `if` از نوع بولین است. اما در عبارات `switch` لیبل‌های case نمی‌توانند بولین باشند؛ بنابراین کد زیر **کامپایل نخواهد شد**:

```
Object o = ...; // هر شیء اختیاری
String formatter = switch(o) {
    // !!! این کد کامپایل نمی‌شود !!!
    case String s && !s.isEmpty() -> String.format("Non-empty string %s", s);
    case Object o                 -> String.format("Object %s", o.toString());
};
```

برای حل این مشکل، Pattern matching for switch توسعه داده شد تا بتوان یک عبارت بولین را بعد از الگوی نوع اضافه کرد. به این عبارت بولین **Guard (نگهبان/شرط)** و به لیبل حاصل، **Guarded Case Label** می‌گویند. این شرط بولین با عبارت **`when`** به کد اضافه می‌شود:

```
Object o = ...; // هر شیء اختیاری
String formatter = switch(o) {
    case String s when !s.isEmpty() -> String.format("Non-empty string %s", s);
    default                         -> String.format("Object %s", o.toString());
};
```

عبارت `()String s when !s.isEmpty` یک **Guarded Case Label** است که از ترکیب یک الگوی نوع و یک عبارت بولین تشکیل شده است.

## الگوی ریکورد (Record Pattern)

ریکورد (Record) نوع خاصی از کلاس‌های غیرقابل‌تغییر (Immutable) است که در **Java SE 16** معرفی شد.

**Record Pattern** نوع خاصی از الگوست که در **Java SE 21** به عنوان ویژگی نهایی و رسمی منتشر شد (در نسخه‌های ۱۹ و ۲۰ به صورت پیش‌نمایش وجود داشت). یک ریکورد بر اساس **مؤلفه‌هایش (Components)** که در زمان اعلان آن مشخص می‌شوند، ساخته می‌شود. در مثال زیر، ریکورد `Point` دارای دو مؤلفه `x` و `y` است:

```
public record Point(int x, int y) {}
```

این ساختار، مفهومی به نام **Deconstruction (تخریب/تجزیه ساختار)** را امکان‌پذیر می‌کند که در الگویابیِ ریکورد استفاده می‌شود. مثال زیر اولین نمونه از استفاده Record Pattern است:

```
Object o = ...; // هر شیء اختیاری
if (o instanceof Point(int x, int y)) {
    // کاری با x و y انجام بده
}
```

در این کد، هدف همچنان ارجاع `o` است که با الگوی ریکوردِ `(Point(int x, int y` تطبیق داده می‌شود. این الگو دو متغیر `x` و `y` را اعلان می‌کند. اگر `o` واقعاً از نوع `Point` باشد، این متغیرها با فراخوانی خودکار متدهای متناظر (Getterها) در ریکورد `Point` ساخته و مقداردهی اولیه می‌شوند.

یک Record Pattern بر اساس **نام ریکورد** (در این مثال `Point`) و **یک الگوی نوع به ازای هر مؤلفه** ساخته می‌شود. بنابراین وقتی می‌نویسید `(Point(int x, int y`، عبارات `int x` و `int y` الگوی نوع هستند که برای تطبیق با مؤلفه اول و دوم ریکورد استفاده می‌شوند. توجه داشته باشید که در این حالت الگوی نوع را با انواع داده اولیه (Primitive Types) تعریف کرده‌اید.

یک الگوی ریکورد بر اساس **سازنده استاندارد (Canonical Constructor)** همان ریکورد ساخته می‌شود. حتی اگر سازنده‌های دیگری برای آن ریکورد تعریف کنید، الگوی ریکورد همواره از سینتکس سازنده استاندارد پیروی می‌کند. بنابراین کد زیر **کامپایل نخواهد شد**:

```
record Point(int x, int y) {
    Point(int x) { // سازنده فرعی
        this(x, 0);
    }
}

Object o = ...; // هر شیء اختیاری
// !!! این کد کامپایل نمی‌شود !!!
if (o instanceof Point(int x)) {

}
```

### استنتاج نوع (Type Inference) و نکات مهم در Record Patterns

الگوی ریکورد از **استنتاج نوع (Type Inference)** پشتیبانی می‌کند. نوعِ مؤلفه‌هایی که برای نوشتن الگو استفاده می‌کنید را می‌توان با کلمه کلیدی `var` مشخص کرد، یا اینکه نوعی باشد که زیرمجموعه/توسعه‌دهنده نوعِ اصلیِ مؤلفه باشد.

در مثال اول، از کامپایلر می‌خواهیم نوع واقعی متغیرها را خودش استنتاج کند:

```
record Point(double x, double y) {}

Object o = ...; // هر شیء اختیاری
if (o instanceof Point(var x, var y)) {
    // متغیرهای x و y از نوع double خواهند بود
}
```

در مثال زیر، می‌توان بر اساس نوعِ مؤلفه‌ی درون ریکوردِ `Box` دستور `switch` زد:

```
record Box(Object o) {}

Object o = ...; // هر شیء اختیاری
switch (o) {
    case Box(String s)  -> IO.println("Box contains the string: " + s);
    case Box(Integer i) -> IO.println("Box contains the integer: " + i);
    default             -> IO.println("Box contains something else");
}
```

مانند `instanceof` معمولی، نمی‌توانید نوعی را بررسی کنید که وقوع آن غیرممکن است. در کد زیر، از آنجا که `Integer` نمی‌تواند زیرمجموعه `CharSequence` باشد، کامپایلر خطا می‌دهد:

```
record Box(CharSequence o) {}

Object o = ...; // هر شیء اختیاری
switch (o) {
    case Box(String s)  -> IO.println("Box contains the string: " + s);
    // !!! خط زیر کامپایل نمی‌شود !!!
    case Box(Integer i) -> IO.println("Box contains the integer: " + i);
    default             -> IO.println("Box contains something else");
}
```

> **نکته مهم:** الگوهای ریکورد از **Boxing** و **Unboxing** خودکار پشتیبانی نمی‌کنند. بنابراین کد زیر معتبر نیست:

```
record Point(Integer x, Integer y) {}

Object o = ...; // هر شیء اختیاری
// !!! کامپایل نمی‌شود! (زیرا Integer به int تبدیل نمی‌شود) !!!
if (o instanceof Point(int x, int y)) {
}
```

### الگوهای تو در تو (Nesting Record Patterns)

الگوهای ریکورد از ساختار **تو در تو (Nesting)** پشتیبانی می‌کنند؛ بنابراین می‌توانید کدی به شکل زیر بنویسید:

```
record Point(double x, double y) {}
record Circle(Point center, double radius) {}

Object o = ...; // هر شیء اختیاری
if (o instanceof Circle(Point(var x, var y), var radius)) {
    // دسترسی مستقیم و هم‌زمان به x و y و radius!
}
```

## الگوهای بیشتر (More Patterns)

الگویابی (Pattern Matching) اکنون در سه بخش از زبان جاوا به عنوان ویژگی نهایی یا پیش‌نمایش پشتیبانی می‌شود:

1.  کلمه کلیدی **`instanceof`**
    
2.  دستورات و عبارات **`switch`**
    
3.  حلقه **`for-each`** (توسعه‌یافته)
    

همه این بخش‌ها از دو نوع الگو پشتیبانی می‌کنند: **الگوهای نوع (Type Patterns)** و **الگوهای ریکورد (Record Patterns)**.

در آینده ویژگی‌های بیشتری اضافه خواهد شد؛ بخش‌های دیگری از زبان جاوا تغییر کرده و الگوهای جدیدی به آن اضافه خواهند شد.
