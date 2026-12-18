---
title: "ثابت های مقدار مستقیم"
section: "ثابت ها"
document: "C Programming Language"
order: 1
---

# ثابت های مقدار مستقیم

# مفهوم Literal Constants یا ثابت‌های مقدار مستقیم

در زبان C، **Literal Constant** (یا به اختصار **Literal**) مقداری ثابت است که مستقیماً در کد نوشته می‌شود و در طول اجرای برنامه قابل تغییر نیست. هر زمان که یک عدد، کاراکتر یا رشته را مستقیماً داخل سورس‌کد بنویسید، در واقع از یک Literal Constant استفاده کرده‌اید.

به مثال زیر توجه کنید:

```c
int age = 25;
```

عدد `25` یک Literal Constant است زیرا مقدار آن مستقیماً در کد نوشته شده است.

در مثال زیر نیز چند Literal مختلف مشاهده می‌کنید:

```c
int number = 100;
float pi = 3.14;
char grade = 'A';
char name[] = "Haleh";
```

| Literal | Type |
| --- | --- |
| `100` | Integer Constant |
| `3.14` | Floating-Point Constant |
| `'A'` | Character Constant |
| `"Haleh"` | String Literal |

## Integer Constants

Integer Constants مقادیر عددی بدون بخش اعشاری هستند.

نمونه‌ها:

```c
10
-50
0
1250
```

استفاده در برنامه:

```c
#include <stdio.h>

int main() {
    int count = 10;

    printf("%d\n", count);

    return 0;
}
```

خروجی:

```
10
```

### Decimal Integers

اعداد ده‌دهی (Base 10) رایج‌ترین نوع Integer Constants هستند.

```c
10
25
1000
50000
```

### Octal Integers

اعداد Octal با پیشوند `0` نوشته می‌شوند.

```c
012
075
0100
```

مقادیر واقعی:

| Octal | Decimal |
| --- | --- |
| `012` | 10 |
| `075` | 61 |
| `0100` | 64 |

مثال:

```c
#include <stdio.h>

int main() {
    printf("%d\n", 012);

    return 0;
}
```

خروجی:

```
10
```

> در پروژه‌های جدید استفاده از Octal چندان رایج نیست و ممکن است باعث اشتباه شود. بسیاری از برنامه‌نویسان ترجیح می‌دهند از Decimal یا Hexadecimal استفاده کنند.

### Hexadecimal Integers

اعداد Hexadecimal با پیشوند `0x` یا `0X` نوشته می‌شوند.

```c
0xA
0x1F
0xFF
0X100
```

مقادیر واقعی:

| Hexadecimal | Decimal |
| --- | --- |
| `0xA` | 10 |
| `0x1F` | 31 |
| `0xFF` | 255 |
| `0x100` | 256 |

مثال:

```c
#include <stdio.h>

int main() {
    printf("%d\n", 0xFF);

    return 0;
}
```

خروجی:

```
255
```

## Integer Suffixes

برای مشخص‌کردن نوع دقیق Integer Constant می‌توان از Suffix استفاده کرد.

```c
10U
10L
10UL
```

| Suffix | Meaning |
| --- | --- |
| `U` | unsigned int |
| `L` | long |
| `UL` | unsigned long |
| `LL` | long long |
| `ULL` | unsigned long long |

مثال:

```c
unsigned int a = 100U;
long b = 100L;
unsigned long c = 100UL;
```

## Floating-Point Constants

Floating-Point Constants اعدادی هستند که دارای بخش اعشاری یا نمایش علمی (Scientific Notation) هستند.

نمونه‌ها:

```c
3.14
0.5
100.0
-2.75
```

مثال:

```c
float price = 19.99;
double pi = 3.141592653589793;
```

### Scientific Notation

برای نمایش اعداد بسیار بزرگ یا بسیار کوچک از نماد علمی استفاده می‌شود.

```c
1e3
2.5e2
5.0e-3
```

مقادیر واقعی:

| Constant | Value |
| --- | --- |
| `1e3` | 1000 |
| `2.5e2` | 250 |
| `5.0e-3` | 0.005 |

مثال:

```c
double distance = 1.5e6;
```

مقدار:

```
1500000
```

### Floating-Point Suffixes

به‌صورت پیش‌فرض، اعداد اعشاری از نوع `double` هستند.

```c
3.14
```

برای تعیین نوع می‌توان از Suffix استفاده کرد.

```c
3.14F
3.14L
```

| Suffix | Type |
| --- | --- |
| `F` | float |
| `L` | long double |

مثال:

```c
float x = 3.14F;
long double y = 3.14L;
```

## Character Constants

Character Constant یک کاراکتر واحد است که داخل Single Quote قرار می‌گیرد.

```c
'A'
'B'
'7'
'#'
```

مثال:

```c
char grade = 'A';
```

### Character Constants and ASCII Values

هر Character Constant در واقع یک مقدار عددی متناظر در جدول ASCII دارد.

```c
#include <stdio.h>

int main() {
    printf("%d\n", 'A');

    return 0;
}
```

خروجی:

```
65
```

نمونه‌های رایج:

| Character | ASCII Value |
| --- | --- |
| `'A'` | 65 |
| `'B'` | 66 |
| `'a'` | 97 |
| `'0'` | 48 |

## Escape Sequences

برخی کاراکترها را نمی‌توان مستقیماً نوشت و باید با Escape Sequence نمایش داد.

| Escape Sequence | Description |
| --- | --- |
| `\n` | New Line |
| `\t` | Horizontal Tab |
| `\\` | Backslash |
| `\"` | Double Quote |
| `\'` | Single Quote |
| `\0` | Null Character |

مثال:

```c
printf("Hello\nWorld");
```

خروجی:

```
Hello
World
```

## String Literals

String Literal مجموعه‌ای از کاراکترها است که داخل Double Quote قرار می‌گیرد.

```c
"Hello"
"C Programming"
"OpenAI"
```

مثال:

```c
char message[] = "Hello World";
```

### String Literals and Null Terminator

کامپایلر C به‌صورت خودکار یک کاراکتر `\0` در انتهای هر رشته قرار می‌دهد.

برای رشته زیر:

```c
"Hello"
```

در حافظه:

```
H e l l o \0
```

به همین دلیل طول واقعی فضای اشغال‌شده توسط رشته برابر با تعداد کاراکترها به‌علاوه یک بایت برای `\0` است.

مثال:

```c
#include <stdio.h>

int main() {
    char text[] = "Hello";

    printf("%zu\n", sizeof(text));

    return 0;
}
```

خروجی:

```
6
```

زیرا پنج کاراکتر `"Hello"` به‌علاوه یک کاراکتر Null Terminator در حافظه ذخیره شده است.

## استفاده عملی از Literal Constants

در برنامه‌های واقعی، Literal Constants تقریباً در همه جا استفاده می‌شوند.

```c
int maxUsers = 100;

float taxRate = 0.09F;

char status = 'Y';

char appName[] = "Inventory System";
```

هر یک از مقادیر `100`، `0.09F`، `'Y'` و `"Inventory System"` نمونه‌ای از Literal Constants هستند که مستقیماً در سورس‌کد نوشته شده‌اند.

> Literal Constants ساده‌ترین نوع Constant در زبان C هستند. در فصل‌های بعدی با Symbolic Constants که توسط `#define` ایجاد می‌شوند و همچنین Constant Variables که با کلیدواژه `const` تعریف می‌شوند آشنا خواهید شد.
