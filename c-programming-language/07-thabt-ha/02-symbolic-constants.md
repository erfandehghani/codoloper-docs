---
title: "ثابت های نمادین"
section: "ثابت ها"
document: "C Programming Language"
order: 2
---

# ثابت های نمادین

# مفهوم Symbolic Constants یا ثابت‌های نمادین

در بسیاری از برنامه‌ها نیاز داریم از مقادیر ثابتی استفاده کنیم که در بخش‌های مختلف کد تکرار می‌شوند. اگر این مقادیر را به‌صورت Literal Constant مستقیماً در کد بنویسیم، تغییر آن‌ها در آینده دشوار خواهد شد و احتمال خطا افزایش می‌یابد.

برای حل این مشکل، زبان C امکان تعریف **Symbolic Constant** را با استفاده از دستور پیش‌پردازنده (**Preprocessor Directive**) `#define` فراهم می‌کند.

به‌جای استفاده مستقیم از یک مقدار، یک نام معنادار تعریف می‌کنیم و سپس در سراسر برنامه از آن نام استفاده می‌کنیم.

مثال:

```c
#define MAX_USERS 100

int users[MAX_USERS];
```

در این مثال، `MAX_USERS` یک Symbolic Constant است که مقدار `100` را نمایش می‌دهد.

---

## `#define` چگونه کار می‌کند؟

دستور `#define` توسط **C Preprocessor** پردازش می‌شود؛ یعنی قبل از مرحله کامپایل، تمام نمونه‌های نام تعریف‌شده با مقدار متناظر آن جایگزین می‌شوند.

مثال:

```c
#define PI 3.14159

double area = PI * radius * radius;
```

پیش از کامپایل، کد تقریباً به شکل زیر تبدیل می‌شود:

```c
double area = 3.14159 * radius * radius;
```

> `#define` یک متغیر ایجاد نمی‌کند و فضایی در حافظه رزرو نمی‌کند. این دستور صرفاً یک جایگزینی متنی (Text Replacement) انجام می‌دهد.

---

## Syntax

فرم کلی:

```c
#define NAME value
```

مثال‌ها:

```c
#define MAX_SIZE 100
#define PI 3.141592653589793
#define COMPANY_NAME "OpenAI"
#define NEWLINE '\n'
```

| بخش | توضیح |
| --- | --- |
| `#define` | دستور Preprocessor |
| `NAME` | نام Symbolic Constant |
| `value` | مقداری که جایگزین خواهد شد |

---

## قوانین نام‌گذاری

طبق قرارداد رایج در زبان C، نام Symbolic Constants معمولاً با حروف بزرگ نوشته می‌شوند.

مثال:

```c
#define BUFFER_SIZE 1024
#define MAX_CONNECTIONS 500
#define PI 3.14159
```

اگرچه این کار اجباری نیست، اما تقریباً در تمام پروژه‌های حرفه‌ای رعایت می‌شود.

مثال معتبر اما نامناسب:

```c
#define maxUsers 100
```

مثال رایج و استاندارد:

```c
#define MAX_USERS 100
```

---

## Numeric Constants

یکی از رایج‌ترین کاربردهای `#define` تعریف اعداد ثابت است.

```c
#define MIN_AGE 18
#define MAX_AGE 65
#define TAX_RATE 0.09
```

مثال:

```c
#include <stdio.h>

#define MIN_AGE 18

int main() {
    int age = 20;

    if (age >= MIN_AGE) {
        printf("Allowed\n");
    }

    return 0;
}
```

---

## Character Constants

می‌توان کاراکترهای ثابت را نیز تعریف کرد.

```c
#define GRADE_A 'A'
#define YES 'Y'
#define NO 'N'
```

مثال:

```c
char answer = YES;
```

پس از جایگزینی:

```c
char answer = 'Y';
```

---

## String Constants

رشته‌ها نیز به‌طور گسترده با `#define` تعریف می‌شوند.

```c
#define APP_NAME "Inventory System"
#define VERSION "1.0.0"
```

مثال:

```c
#include <stdio.h>

#define APP_NAME "Inventory System"

int main() {
    printf("%s\n", APP_NAME);

    return 0;
}
```

خروجی:

```
Inventory System
```

---

## استفاده در محاسبات

Symbolic Constants در فرمول‌ها خوانایی کد را افزایش می‌دهند.

```c
#define PI 3.141592653589793

double area = PI * radius * radius;
```

مثال کامل:

```c
#include <stdio.h>

#define PI 3.141592653589793

int main() {
    double radius = 5.0;

    double area = PI * radius * radius;

    printf("%.2f\n", area);

    return 0;
}
```

خروجی:

```
78.54
```

---

## تعریف اندازه آرایه‌ها

یکی از کاربردهای بسیار رایج `#define` تعیین اندازه آرایه‌ها و Bufferها است.

بدون Symbolic Constant:

```c
char buffer[1024];
```

با Symbolic Constant:

```c
#define BUFFER_SIZE 1024

char buffer[BUFFER_SIZE];
```

اگر بعداً اندازه Buffer تغییر کند، تنها کافی است مقدار تعریف‌شده را تغییر دهیم.

```c
#define BUFFER_SIZE 2048
```

---

## استفاده در چندین بخش برنامه

```c
#define MAX_USERS 100

int users[MAX_USERS];

void createUsers() {
    for (int i = 0; i < MAX_USERS; i++) {
        users[i] = 0;
    }
}
```

در این حالت مقدار `100` فقط یک بار تعریف شده است.

---

## Parentheses در تعریف مقادیر

هنگام تعریف عبارات ریاضی، بهتر است از پرانتز استفاده شود.

مثال نامناسب:

```c
#define RATE 10 + 5
```

استفاده:

```c
int result = RATE * 2;
```

پس از جایگزینی:

```c
int result = 10 + 5 * 2;
```

نتیجه:

```
20
```

در حالی که احتمالاً انتظار داشتیم:

```
30
```

روش صحیح:

```c
#define RATE (10 + 5)
```

اکنون:

```c
int result = RATE * 2;
```

به شکل زیر تبدیل می‌شود:

```c
int result = (10 + 5) * 2;
```

نتیجه:

```
30
```

> هنگام تعریف عبارات ریاضی با `#define` تقریباً همیشه استفاده از پرانتز توصیه می‌شود.

---

## تفاوت `#define` و `const`

هر دو برای نمایش مقادیر ثابت استفاده می‌شوند اما عملکرد یکسانی ندارند.

| ویژگی | `#define` | `const` |
| --- | --- | --- |
| زمان پردازش | Preprocessing | Compilation |
| رزرو حافظه | ندارد | دارد |
| دارای نوع داده | خیر | بله |
| قابل مشاهده توسط Debugger | خیر | بله |
| Type Safety | ندارد | دارد |

مثال:

```c
#define PI 3.14159

const double pi = 3.14159;
```

در بسیاری از پروژه‌های مدرن، برای مقادیر ثابت معمولاً استفاده از `const` ترجیح داده می‌شود زیرا Type Safety بهتری ارائه می‌دهد.

---

## خطاهای رایج

### قرار دادن `;` در انتهای تعریف

اشتباه:

```c
#define MAX_USERS 100;
```

استفاده:

```c
int count = MAX_USERS;
```

پس از جایگزینی:

```c
int count = 100;;
```

تعریف صحیح:

```c
#define MAX_USERS 100
```

---

### استفاده از نام‌های مبهم

نام‌های زیر اطلاعات کمی منتقل می‌کنند:

```c
#define X 100
#define Y 256
```

نام‌های بهتر:

```c
#define MAX_USERS 100
#define BUFFER_SIZE 256
```

---

### استفاده بیش از حد از Magic Numbers

اشتباه:

```c
if (age >= 18)
```

بهتر:

```c
#define MIN_AGE 18

if (age >= MIN_AGE)
```

این کار باعث می‌شود هدف کد واضح‌تر باشد.

---

## سناریوهای واقعی استفاده از `#define`

### تعیین تنظیمات برنامه

```c
#define APP_VERSION "1.0.0"
#define APP_PORT 8080
```

### تعیین محدودیت‌ها

```c
#define MAX_USERS 1000
#define MAX_PRODUCTS 5000
```

### تعریف اندازه Bufferها

```c
#define BUFFER_SIZE 4096
#define MAX_FILENAME_LENGTH 255
```

### تعریف مقادیر ثابت محاسباتی

```c
#define PI 3.141592653589793
#define GRAVITY 9.81
```

---

## چه زمانی از `#define` برای Constant استفاده کنیم؟

استفاده از `#define` زمانی مناسب است که:

-   یک مقدار ثابت در بخش‌های مختلف برنامه تکرار می‌شود.
    
-   قصد دارید از نام‌های معنادار به‌جای Magic Numberها استفاده کنید.
    
-   مقدار نیازی به Type Safety ندارد.
    
-   می‌خواهید مقدار قبل از مرحله کامپایل جایگزین شود.
    

نمونه‌ای از کد خوانا و حرفه‌ای:

```c
#define MAX_USERS 100
#define BUFFER_SIZE 4096
#define APP_NAME "Inventory System"
```

در چنین حالتی، حتی بدون دانستن جزئیات برنامه، هدف هر مقدار از روی نام آن به‌وضوح مشخص است و نگهداری کد در آینده بسیار ساده‌تر خواهد بود.
