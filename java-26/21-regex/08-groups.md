---
title: "گروه‌ها"
section: "عبارات باقاعده"
document: "Java"
order: 8
---

# گروه‌ها

## گروه‌های Capturing

در بخش قبلی دیدید که Quantifier ها چگونه به یک کاراکتر، کلاس کاراکتری یا گروه Capturing متصل می‌شوند. اما تا الان مفهوم گروه‌های Capturing را به‌تفصیل بررسی نکرده‌ایم.

گروه‌های Capturing روشی برای رفتار با چندین کاراکتر به‌عنوان یک واحد واحد هستند. این گروه‌ها با قرار دادن کاراکترهای مورد گروه‌بندی داخل پرانتزها ساخته می‌شوند. به‌عنوان مثال عبارت باقاعده `(dog)` یک گروه واحد شامل حروف «d» «o» و «g» ایجاد می‌کند. بخش رشته‌ی ورودی که با گروه Capturing تطبیق می‌یابد، در حافظه ذخیره شده و بعداً از طریق Backreference قابل بازیابی است.

## شماره‌گذاری

همان‌طور که در [Pattern](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/regex/Pattern.html) API ذکر شده، گروه‌های Capturing با شمارش پرانتزهای باز از چپ به راست شماره‌گذاری می‌شوند. در عبارت `((A)(B(C)))` چهار گروه وجود دارد:

1.  `((A)(B(C)))`
2.  `(A)`
3.  `(B(C))`
4.  `(C)`

برای فهمیدن تعداد گروه‌های موجود در عبارت، متد [`groupCount()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/regex/Matcher.html#groupCount\(\)) را روی شیء [`Matcher`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/regex/Matcher.html) فراخوانی کنید. این متد یک `int` نشان‌دهنده‌ی تعداد گروه‌های Capturing در الگوی Matcher برمی‌گرداند. در این مثال، [`groupCount()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/regex/Matcher.html#groupCount\(\)) عدد ۴ را برمی‌گرداند که نشان می‌دهد الگو شامل ۴ گروه Capturing است.

یک گروه خاص دیگر نیز وجود دارد، گروه ۰، که همیشه نمایانگر کل عبارت است. این گروه در مجموع گزارش‌شده توسط [`groupCount()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/regex/Matcher.html#groupCount\(\)) شامل نمی‌شود. گروه‌هایی که با `(?` شروع می‌شوند، گروه‌های Non-Capturing خالص هستند که متن را Capturing نمی‌کنند و در مجموع گروه‌ها شمرده نمی‌شوند.

درک نحوه‌ی شماره‌گذاری گروه‌ها مهم است چون برخی متدهای [`Matcher`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/regex/Matcher.html) یک `int` مشخص‌کننده‌ی شماره‌ی گروه خاص را به‌عنوان پارامتر می‌پذیرند:

-   [`public int start(int group)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/regex/Matcher.html#start\(int\)): ایندکس شروع زیردنباله‌ی Capturing‌شده توسط گروه مشخص‌شده در تطبیق قبلی را برمی‌گرداند.
-   [`public int end(int group)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/regex/Matcher.html#end\(int\)): ایندکس آخرین کاراکتر به اضافه‌ی یک از زیردنباله‌ی Capturing‌شده توسط گروه مشخص‌شده در تطبیق قبلی را برمی‌گرداند.
-   [`public String group(int group)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/regex/Matcher.html#group\(int\)): زیردنباله‌ی ورودی Capturing‌شده توسط گروه مشخص‌شده در تطبیق قبلی را برمی‌گرداند.

## Backreference ها

بخش رشته‌ی ورودی که با گروه‌(های) Capturing تطبیق می‌یابد، برای بازیابی بعدی از طریق *Backreference* در حافظه ذخیره می‌شود. Backreference در عبارت باقاعده با Backslash (`\\`) به دنبال یک رقم که شماره‌ی گروه مورد بازیابی را نشان می‌دهد مشخص می‌شود. به‌عنوان مثال عبارت `(\\d\\d)` یک گروه Capturing تعریف می‌کند که دو رقم پشت سر هم را تطبیق می‌دهد که بعداً از طریق Backreference `\\1` قابل بازیابی است.

برای تطبیق دو رقم، به دنبال دقیقاً همان دو رقم، از (\\\\d\\\\d)\\\\1 به‌عنوان عبارت باقاعده استفاده کنید:

```
Enter your regex: (\d\d)\1
Enter input string to search: 1212
I found the text "1212" starting at index 0 and ending at index 4.
```

اگر دو رقم آخر را تغییر دهید، تطبیق ناموفق می‌شود:

```
Enter your regex: (\d\d)\1
Enter input string to search: 1234
No match found.
```

برای گروه‌های Capturing تو در تو، Backreferencing دقیقاً به همان شکل کار می‌کند: Backslash به دنبال شماره‌ی گروه مورد بازیابی مشخص کنید.
