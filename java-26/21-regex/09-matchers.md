---
title: "Matcher"
section: "عبارات باقاعده"
document: "Java"
order: 9
---

# Matcher

## متدهای Index

متدهای Index مقادیر ایندکس مفیدی ارائه می‌دهند که دقیقاً نشان می‌دهند تطبیق در کجای رشته‌ی ورودی پیدا شده است:

-   [`public int start()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/regex/Matcher.html#start\(\)): ایندکس شروع تطبیق قبلی را برمی‌گرداند.
-   [`public int start(int group)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/regex/Matcher.html#start\(int\)): ایندکس شروع زیردنباله‌ی Capturing‌شده توسط گروه مشخص‌شده در تطبیق قبلی را برمی‌گرداند.
-   [`public int end()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/regex/Matcher.html#end\(\)): Offset بعد از آخرین کاراکتر تطبیق‌یافته را برمی‌گرداند.
-   [`public int end(int group)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/regex/Matcher.html#end\(int\)): Offset بعد از آخرین کاراکتر زیردنباله‌ی Capturing‌شده توسط گروه مشخص‌شده در تطبیق قبلی را برمی‌گرداند.

## متدهای Study

متدهای Study رشته‌ی ورودی را بررسی کرده و مقدار Boolean برمی‌گردانند که نشان می‌دهد الگو پیدا شده یا خیر.

-   [`public boolean lookingAt()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/regex/Matcher.html#lookingAt\(\)): تلاش می‌کند دنباله‌ی ورودی، شروع شده از ابتدای Region، را با الگو تطبیق دهد.
-   [`public boolean find()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/regex/Matcher.html#find\(\)): تلاش می‌کند زیردنباله‌ی بعدی دنباله‌ی ورودی که با الگو تطبیق دارد را پیدا کند.
-   [`public boolean find(int start)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/regex/Matcher.html#find\(int\)): این Matcher را ریست کرده و سپس تلاش می‌کند زیردنباله‌ی بعدی دنباله‌ی ورودی که با الگو تطبیق دارد را از ایندکس مشخص‌شده پیدا کند.
-   [`public boolean matches()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/regex/Matcher.html#matches\(\)): تلاش می‌کند کل Region را با الگو تطبیق دهد.

## متدهای جایگزینی

متدهای Replacement برای جایگزینی متن در رشته‌ی ورودی مفید هستند.

-   [`public Matcher appendReplacement(StringBuffer sb, String replacement)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/regex/Matcher.html#appendReplacement\(java.lang.StringBuilder,java.lang.String\)) مرحله‌ی Non-Terminal Append-and-Replace را پیاده‌سازی می‌کند.
-   [`public StringBuilder appendTail(StringBuilder sb)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/regex/Matcher.html#appendTail\(java.lang.StringBuilder\)) مرحله‌ی Terminal Append-and-Replace را پیاده‌سازی می‌کند.
-   [`public String replaceAll(String replacement)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/regex/Matcher.html#replaceAll\(java.lang.String\)) هر زیردنباله‌ی دنباله‌ی ورودی که با الگو تطبیق دارد را با رشته‌ی جایگزین مشخص‌شده عوض می‌کند.
-   [`public String replaceFirst(String replacement)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/regex/Matcher.html#replaceFirst\(java.lang.String\)) اولین زیردنباله‌ی دنباله‌ی ورودی که با الگو تطبیق دارد را با رشته‌ی جایگزین مشخص‌شده عوض می‌کند.
-   [`public static String quoteReplacement(String s)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/regex/Matcher.html#quoteReplacement\(java.lang.String\)) رشته‌ی جایگزین تحت‌اللفظی برای رشته‌ی مشخص‌شده برمی‌گرداند. کاراکترهای Slash و Dollar معنای خاصی نخواهند داشت.

## استفاده از متدهای Start و End

مثالی که تعداد دفعات ظاهر شدن کلمه «dog» در رشته‌ی ورودی را می‌شمارد:

```java
import java.util.regex.Pattern;
import java.util.regex.Matcher;

public class MatcherDemo {

    private static final String REGEX =
        "\\bdog\\b";
    private static final String INPUT =
        "dog dog dog doggie dogg";

    public static void main(String[] args) {
       Pattern p = Pattern.compile(REGEX);
       //  دریافت شیء Matcher
       Matcher m = p.matcher(INPUT);
       int count = 0;
       while(m.find()) {
           count++;
           IO.println("Match number "
                              + count);
           IO.println("start(): "
                              + m.start());
           IO.println("end(): "
                              + m.end());
      }
   }
}
```

خروجی اجرای این کد:

```
Match number 1
start(): 0
end(): 3
Match number 2
start(): 4
end(): 7
Match number 3
start(): 8
end(): 11
```

می‌بینید که این مثال از Boundary Matcher ها استفاده می‌کند تا مطمئن شود حروف «d» «o» «g» فقط زیررشته‌ای در یک کلمه‌ی طولانی‌تر نیستند. همچنین اطلاعات مفیدی درباره‌ی محل تطبیق در رشته‌ی ورودی ارائه می‌دهد. متد [`start()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/regex/Matcher.html#start\(\)) ایندکس شروع و [`end()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/regex/Matcher.html#end\(\)) ایندکس آخرین کاراکتر تطبیق‌یافته به اضافه‌ی یک را برمی‌گرداند.

## استفاده از متدهای Matches و LookingAt

متدهای [`matches()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/regex/Matcher.html#matches\(\)) و [`lookingAt()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/regex/Matcher.html#lookingAt\(\)) هر دو تلاش می‌کنند دنباله‌ی ورودی را با الگو تطبیق دهند. تفاوت این است که [`matches()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/regex/Matcher.html#matches\(\)) نیاز به تطبیق کل دنباله‌ی ورودی دارد، در حالی که [`lookingAt()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/regex/Matcher.html#lookingAt\(\)) چنین نیست. هر دو متد همیشه از ابتدای رشته‌ی ورودی شروع می‌کنند.

```java
import java.util.regex.Pattern;
import java.util.regex.Matcher;

public class MatchesLooking {

    private static final String REGEX = "foo";
    private static final String INPUT =
        "fooooooooooooooooo";
    private static Pattern pattern;
    private static Matcher matcher;

    public static void main(String[] args) {

        // مقداردهی اولیه
        pattern = Pattern.compile(REGEX);
        matcher = pattern.matcher(INPUT);

        IO.println("Current REGEX is: "
                           + REGEX);
        IO.println("Current INPUT is: "
                           + INPUT);

        IO.println("lookingAt(): "
            + matcher.lookingAt());
        IO.println("matches(): "
            + matcher.matches());
    }
}
```

خروجی اجرای این کد:

```
Current REGEX is: foo
Current INPUT is: fooooooooooooooooo
lookingAt(): true
matches(): false
```

## استفاده از ReplaceFirst و ReplaceAll

متدهای [`replaceFirst()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/regex/Matcher.html#replaceFirst\(java.lang.String\)) و [`replaceAll()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/regex/Matcher.html#replaceAll\(java.lang.String\)) متنی را که با عبارت باقاعده‌ی مشخص‌شده تطبیق دارد جایگزین می‌کنند. همان‌طور که از نامشان پیداست، [`replaceFirst()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/regex/Matcher.html#replaceFirst\(java.lang.String\)) اولین وقوع و [`replaceAll()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/regex/Matcher.html#replaceAll\(java.lang.String\)) تمام وقوع‌ها را جایگزین می‌کند.

```java
import java.util.regex.Pattern;
import java.util.regex.Matcher;

public class ReplaceDemo {

    private static String REGEX = "dog";
    private static String INPUT =
        "The dog says meow. All dogs say meow.";
    private static String REPLACE = "cat";

    public static void main(String[] args) {
        Pattern p = Pattern.compile(REGEX);
        // دریافت شیء Matcher
        Matcher m = p.matcher(INPUT);
        INPUT = m.replaceAll(REPLACE);
        IO.println(INPUT);
    }
}
```

خروجی اجرای این کد:

```
The cat says meow. All cats say meow.
```

در این نسخه، تمام وقوع‌های dog با cat جایگزین شده‌اند. اما چرا متوقف شویم؟ به‌جای جایگزینی یک رشته‌ی تحت‌اللفظی ساده مانند dog، می‌توانید متنی را که با هر عبارت باقاعده‌ای تطبیق دارد جایگزین کنید.

```java
import java.util.regex.Pattern;
import java.util.regex.Matcher;

public class ReplaceDemo2 {

    private static String REGEX = "a*b";
    private static String INPUT =
        "aabfooaabfooabfoob";
    private static String REPLACE = "-";

    public static void main(String[] args) {
        Pattern p = Pattern.compile(REGEX);
        // دریافت شیء Matcher
        Matcher m = p.matcher(INPUT);
        INPUT = m.replaceAll(REPLACE);
        IO.println(INPUT);
    }
}
```

خروجی اجرای این کد:

```
-foo-foo-foo-
```

برای جایگزینی فقط اولین وقوع الگو، به‌جای [`replaceAll()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/regex/Matcher.html#replaceAll\(java.lang.String\)) از [`replaceFirst()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/regex/Matcher.html#replaceFirst\(java.lang.String\)) استفاده کنید. همان پارامتر را می‌پذیرد.

## استفاده از AppendReplacement و AppendTail

کلاس [`Matcher`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/regex/Matcher.html) همچنین متدهای [`appendReplacement()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/regex/Matcher.html#appendReplacement\(java.lang.StringBuilder,java.lang.String\)) و [`appendTail()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/regex/Matcher.html#appendTail\(java.lang.StringBuilder\)) را برای جایگزینی متن ارائه می‌دهد. مثال زیر از این دو متد برای ایجاد همان نتیجه‌ی [`replaceAll()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/regex/Matcher.html#replaceAll\(java.lang.String\)) استفاده می‌کند.

```java
import java.util.regex.Pattern;
import java.util.regex.Matcher;

public class RegexDemo {

    private static String REGEX = "a*b";
    private static String INPUT = "aabfooaabfooabfoob";
    private static String REPLACE = "-";

    public static void main(String[] args) {
        Pattern p = Pattern.compile(REGEX);
        Matcher m = p.matcher(INPUT); // دریافت شیء Matcher
        StringBuffer sb = new StringBuffer();
        while(m.find()){
            m.appendReplacement(sb,REPLACE);
        }
        m.appendTail(sb);
        IO.println(sb.toString());
    }
}
```

خروجی این کد مشابه مثال قبلی است.

```
-foo-foo-foo-
```

## معادل‌های متدهای Matcher در String

برای راحتی، کلاس [`String`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/String.html) نیز چند متد [`Matcher`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/regex/Matcher.html) را تقلید می‌کند:

-   [`public String replaceFirst(String regex, String replacement)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/String.html#replaceFirst\(java.lang.String,java.lang.String\)) اولین زیررشته‌ای از این رشته که با عبارت باقاعده‌ی مشخص‌شده تطبیق دارد را با جایگزین مشخص‌شده عوض می‌کند. فراخوانی `string.replaceFirst(regex, repl)` دقیقاً نتیجه‌ی `Pattern.compile(regex).matcher(str).replaceFirst(repl)` را تولید می‌کند.
-   [`public String replaceAll(String regex, String replacement)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/String.html#replaceAll\(java.lang.String,java.lang.String\)) هر زیررشته‌ای از این رشته که با عبارت باقاعده‌ی مشخص‌شده تطبیق دارد را با جایگزین مشخص‌شده عوض می‌کند. فراخوانی `string.replaceAll(regex, repl)` دقیقاً نتیجه‌ی `Pattern.compile(regex).matcher(str).replaceAll(repl)` را تولید می‌کند.
