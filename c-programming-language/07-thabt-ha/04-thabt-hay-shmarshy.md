---
title: "ثابت های شمارشی"
section: "ثابت ها"
document: "C Programming Language"
order: 4
---

# ثابت های شمارشی

# مفهوم Enumeration Constants یا ثابت‌های شمارشی

در زبان C، **Enumeration** یا به اختصار **`enum`** روشی برای تعریف مجموعه‌ای از مقادیر ثابت و مرتبط با یکدیگر است. هر مقدار تعریف‌شده داخل یک `enum` یک **Enumeration Constant** محسوب می‌شود.

استفاده از `enum` باعث می‌شود به‌جای استفاده از اعداد بدون معنا (Magic Numbers)، از نام‌های خوانا و قابل فهم استفاده کنیم.

به مثال زیر توجه کنید:

```c
enum Day {
    SUNDAY,
    MONDAY,
    TUESDAY,
    WEDNESDAY,
    THURSDAY,
    FRIDAY,
    SATURDAY
};
```

در این مثال، مقادیر `SUNDAY`، `MONDAY`، `TUESDAY` و سایر موارد، Enumeration Constant هستند.

---

## چرا از `enum` استفاده کنیم؟

فرض کنید وضعیت یک سفارش را با اعداد ذخیره می‌کنیم:

```c
int status = 2;
```

با دیدن عدد `2` مشخص نیست چه مفهومی دارد.

اما با استفاده از `enum`:

```c
enum OrderStatus {
    PENDING,
    PROCESSING,
    SHIPPED,
    DELIVERED
};

enum OrderStatus status = SHIPPED;
```

اکنون هدف کد کاملاً واضح است.

---

## Syntax

فرم کلی تعریف Enumeration:

```c
enum EnumName {
    CONSTANT_1,
    CONSTANT_2,
    CONSTANT_3
};
```

مثال:

```c
enum Color {
    RED,
    GREEN,
    BLUE
};
```

هر مقدار داخل آکولاد یک Enumeration Constant است.

---

## مقادیر عددی پیش‌فرض

اگر برای Enumeration Constants مقداری مشخص نشود، کامپایلر به‌صورت خودکار از صفر شروع می‌کند و برای هر عضو بعدی یک واحد اضافه می‌کند.

مثال:

```c
enum Color {
    RED,
    GREEN,
    BLUE
};
```

مقادیر واقعی:

| Constant | Value |
| --- | --- |
| `RED` | 0 |
| `GREEN` | 1 |
| `BLUE` | 2 |

مثال:

```c
#include <stdio.h>

int main() {
    printf("%d\n", RED);
    printf("%d\n", GREEN);
    printf("%d\n", BLUE);

    return 0;
}
```

خروجی:

```
0
1
2
```

---

## تعیین مقدار دلخواه

می‌توان برای اعضای `enum` مقادیر دلخواه تعیین کرد.

```c
enum HttpStatus {
    OK = 200,
    NOT_FOUND = 404,
    SERVER_ERROR = 500
};
```

اکنون:

| Constant | Value |
| --- | --- |
| `OK` | 200 |
| `NOT_FOUND` | 404 |
| `SERVER_ERROR` | 500 |

مثال:

```c
printf("%d\n", NOT_FOUND);
```

خروجی:

```
404
```

---

## ادامه شماره‌گذاری خودکار

اگر فقط یکی از اعضا مقدار مشخصی داشته باشد، اعضای بعدی به‌صورت خودکار شماره‌گذاری می‌شوند.

مثال:

```c
enum Numbers {
    ONE = 1,
    TWO,
    THREE,
    FOUR
};
```

مقادیر:

| Constant | Value |
| --- | --- |
| `ONE` | 1 |
| `TWO` | 2 |
| `THREE` | 3 |
| `FOUR` | 4 |

---

## تعریف متغیر از نوع `enum`

پس از تعریف Enumeration می‌توان متغیری از همان نوع ایجاد کرد.

```c
enum Color {
    RED,
    GREEN,
    BLUE
};

enum Color favoriteColor;
```

مقداردهی:

```c
favoriteColor = GREEN;
```

یا:

```c
enum Color favoriteColor = GREEN;
```

---

## استفاده در شرط‌ها

یکی از رایج‌ترین کاربردهای `enum` استفاده در ساختارهای تصمیم‌گیری است.

```c
enum OrderStatus {
    PENDING,
    PROCESSING,
    SHIPPED,
    DELIVERED
};

enum OrderStatus status = SHIPPED;

if (status == SHIPPED) {
    printf("Order shipped\n");
}
```

در این مثال کد بسیار خواناتر از استفاده از اعداد خام است.

---

## استفاده در `switch`

`enum` معمولاً همراه با `switch` استفاده می‌شود.

```c
#include <stdio.h>

enum TrafficLight {
    RED,
    YELLOW,
    GREEN
};

int main() {
    enum TrafficLight light = GREEN;

    switch (light) {
        case RED:
            printf("Stop\n");
            break;

        case YELLOW:
            printf("Wait\n");
            break;

        case GREEN:
            printf("Go\n");
            break;
    }

    return 0;
}
```

خروجی:

```
Go
```

---

## Enumeration Constants در حافظه

Enumeration Constants در واقع مقادیر عددی صحیح هستند.

مثال:

```c
enum Color {
    RED,
    GREEN,
    BLUE
};

printf("%d\n", GREEN);
```

خروجی:

```
1
```

اگرچه از نام‌های نمادین استفاده می‌کنیم، اما کامپایلر آن‌ها را به مقادیر عددی تبدیل می‌کند.

---

## استفاده برای وضعیت‌ها (States)

یکی از بهترین کاربردهای `enum` نمایش وضعیت‌های مختلف سیستم است.

مثال:

```c
enum ConnectionState {
    DISCONNECTED,
    CONNECTING,
    CONNECTED,
    FAILED
};
```

استفاده:

```c
enum ConnectionState state = CONNECTING;
```

این روش بسیار خواناتر از استفاده از اعداد است:

```c
int state = 1;
```

---

## استفاده برای نقش کاربران

```c
enum UserRole {
    GUEST,
    USER,
    MODERATOR,
    ADMIN
};
```

مثال:

```c
enum UserRole role = ADMIN;
```

---

## استفاده برای منوها

```c
enum MenuOption {
    CREATE,
    UPDATE,
    DELETE,
    EXIT
};
```

استفاده:

```c
enum MenuOption option = DELETE;
```

---

## مقادیر تکراری در `enum`

در زبان C امکان اختصاص یک مقدار به چند عضو وجود دارد.

```c
enum Status {
    SUCCESS = 0,
    OK = 0,
    ERROR = 1
};
```

مثال:

```c
printf("%d\n", SUCCESS);
printf("%d\n", OK);
```

خروجی:

```
0
0
```

اگرچه از نظر فنی معتبر است، اما معمولاً باعث کاهش خوانایی کد می‌شود.

---

## نام‌گذاری Enumeration Constants

طبق قرارداد رایج در پروژه‌های C، اعضای `enum` معمولاً با حروف بزرگ نوشته می‌شوند.

مثال:

```c
enum LogLevel {
    LOG_DEBUG,
    LOG_INFO,
    LOG_WARNING,
    LOG_ERROR
};
```

این کار باعث می‌شود Enumeration Constants از متغیرهای عادی قابل تشخیص باشند.

---

## تفاوت `enum` و `#define`

بسیاری از برنامه‌نویسان قدیمی برای تعریف مقادیر ثابت از `#define` استفاده می‌کردند.

مثال:

```c
#define RED 0
#define GREEN 1
#define BLUE 2
```

معادل با `enum`:

```c
enum Color {
    RED,
    GREEN,
    BLUE
};
```

مقایسه:

| ویژگی | `#define` | `enum` |
| --- | --- | --- |
| Type Safety | ندارد | بهتر |
| خوانایی | کمتر | بیشتر |
| مناسب برای گروهی از مقادیر مرتبط | خیر | بله |
| قابل مشاهده در Debugger | معمولاً خیر | بله |
| نگهداری کد | دشوارتر | آسان‌تر |

---

## تفاوت `enum` و `const`

`const` برای تعریف یک مقدار ثابت استفاده می‌شود:

```c
const int MAX_USERS = 100;
```

اما `enum` برای تعریف مجموعه‌ای از مقادیر ثابت و مرتبط طراحی شده است:

```c
enum Direction {
    NORTH,
    SOUTH,
    EAST,
    WEST
};
```

به همین دلیل این دو ابزار معمولاً جایگزین یکدیگر نیستند و کاربردهای متفاوتی دارند.

---

## سناریوهای واقعی استفاده از `enum`

### وضعیت سفارش

```c
enum OrderStatus {
    PENDING,
    PROCESSING,
    SHIPPED,
    DELIVERED,
    CANCELLED
};
```

### وضعیت اتصال

```c
enum ConnectionState {
    DISCONNECTED,
    CONNECTING,
    CONNECTED
};
```

### سطح لاگ

```c
enum LogLevel {
    DEBUG,
    INFO,
    WARNING,
    ERROR,
    FATAL
};
```

### نقش کاربران

```c
enum UserRole {
    GUEST,
    USER,
    MODERATOR,
    ADMIN
};
```

---

## چه زمانی از `enum` استفاده کنیم؟

استفاده از `enum` زمانی مناسب است که:

-   چند مقدار ثابت به یک مفهوم مشترک تعلق دارند.
    
-   می‌خواهید از Magic Numberها جلوگیری کنید.
    
-   خوانایی و نگهداری کد اهمیت دارد.
    
-   مقادیر مشخصی برای وضعیت‌ها، نقش‌ها، منوها یا گزینه‌های محدود دارید.
    
-   می‌خواهید کد به‌جای اعداد خام، از نام‌های معنادار استفاده کند.
    

در پروژه‌های حرفه‌ای C، هر زمان که مجموعه‌ای از مقادیر ثابت و مرتبط وجود داشته باشد، `enum` معمولاً بهترین انتخاب است؛ زیرا کد را خواناتر، قابل نگهداری‌تر و کمتر مستعد خطا می‌کند.
