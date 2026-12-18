---
title: "اشاره گرهای توابع"
section: "انواع داده"
document: "C Programming Language"
order: 9
---

# اشاره گرهای توابع

## شاره‌گرهای توابع (Function Pointers)

در زبان C، توابع مانند متغیرها **آدرس حافظه** دارند. یک **اشاره‌گر به تابع**، متغیری است که آدرس یک تابع را نگه می‌دارد و به شما امکان می‌دهد توابع را به‌عنوان آرگومان به توابع دیگر بدهید، توابع را به‌صورت پویا انتخاب کنید و کدهای ماژولار و انعطاف‌پذیر بنویسید.

---

## تعریف و سینتکس

سینتکس کلی برای تعریف یک اشاره‌گر به تابع:

```c
returnType (*pointerName)(parameterTypes);
```

### مثال‌های ساده:

```c
int (*funcPtr)(int, int);        // اشاره‌گر به تابعی که دو int گرفته و int برمی‌گرداند
void (*voidPtr)(char*);          // اشاره‌گر به تابعی که char* گرفته و void برمی‌گرداند
double (*mathPtr)(double, int);  // اشاره‌گر به تابعی که double و int گرفته و double برمی‌گرداند
```

---

## نحوه استفاده از اشاره‌گر تابع

### مثال پایه:

```c
#include <stdio.h>

// دو تابع نمونه
int add(int a, int b) {
    return a + b;
}

int multiply(int a, int b) {
    return a * b;
}

int main() {
    // تعریف اشاره‌گر به تابع
    int (*operation)(int, int);
    
    // انتساب آدرس تابع add به اشاره‌گر
    operation = &add;  // یا فقط add (نام تابع خودش آدرس است)
    printf("add(5, 3) = %d\n", operation(5, 3));  // ۸
    
    // تغییر اشاره‌گر به تابع multiply
    operation = multiply;  // نام تابع بدون & هم کار می‌کند
    printf("multiply(5, 3) = %d\n", operation(5, 3));  // ۱۵
    
    return 0;
}
```

> **نکته**: نام یک تابع بدون پرانتز، به‌عنوان آدرس آن تابع عمل می‌کند. استفاده از `&` اختیاری است.

---

## کاربردهای عملی اشاره‌گرهای تابع

### ۱. ارسال تابع به‌عنوان آرگومان (Callback)

یکی از رایج‌ترین کاربردها، ارسال یک تابع به تابع دیگر است:

```c
#include <stdio.h>
#include <stdlib.h>  // برای qsort

// تابع مقایسه برای مرتب‌سازی صعودی
int compareAsc(const void* a, const void* b) {
    return (*(int*)a - *(int*)b);
}

// تابع مقایسه برای مرتب‌سازی نزولی
int compareDesc(const void* a, const void* b) {
    return (*(int*)b - *(int*)a);
}

int main() {
    int numbers[] = {5, 2, 8, 1, 9, 3};
    int size = sizeof(numbers) / sizeof(numbers[0]);
    
    printf("آرایه اصلی: ");
    for (int i = 0; i < size; i++) printf("%d ", numbers[i]);
    printf("\n");
    
    // مرتب‌سازی صعودی با qsort
    qsort(numbers, size, sizeof(int), compareAsc);
    printf("مرتب‌سازی صعودی: ");
    for (int i = 0; i < size; i++) printf("%d ", numbers[i]);
    printf("\n");
    
    // مرتب‌سازی نزولی با qsort
    qsort(numbers, size, sizeof(int), compareDesc);
    printf("مرتب‌سازی نزولی: ");
    for (int i = 0; i < size; i++) printf("%d ", numbers[i]);
    printf("\n");
    
    return 0;
}
```

### ۲. پیاده‌سازی استراتژی (Strategy Pattern)

```c
#include <stdio.h>

// توابع مختلف برای عملیات روی آرایه
int sumArray(int arr[], int size) {
    int sum = 0;
    for (int i = 0; i < size; i++) sum += arr[i];
    return sum;
}

int maxArray(int arr[], int size) {
    int max = arr[0];
    for (int i = 1; i < size; i++) {
        if (arr[i] > max) max = arr[i];
    }
    return max;
}

int minArray(int arr[], int size) {
    int min = arr[0];
    for (int i = 1; i < size; i++) {
        if (arr[i] < min) min = arr[i];
    }
    return min;
}

// تابعی که یک اشاره‌گر به تابع دریافت می‌کند
int processArray(int arr[], int size, int (*operation)(int[], int)) {
    return operation(arr, size);
}

int main() {
    int numbers[] = {10, 25, 3, 8, 17, 42};
    int size = 6;
    
    printf("مجموع: %d\n", processArray(numbers, size, sumArray));
    printf("بزرگ‌ترین: %d\n", processArray(numbers, size, maxArray));
    printf("کوچک‌ترین: %d\n", processArray(numbers, size, minArray));
    
    return 0;
}
```

### ۳. پیاده‌سازی منوی پویا

```c
#include <stdio.h>
#include <string.h>

// توابع عملیاتی
void addUser() {
    printf("کاربر جدید اضافه شد\n");
}

void deleteUser() {
    printf("کاربر حذف شد\n");
}

void listUsers() {
    printf("لیست کاربران نمایش داده شد\n");
}

void exitProgram() {
    printf("خروج از برنامه\n");
}

// ساختار منو
typedef struct {
    char name[20];
    void (*function)();
} MenuItem;

int main() {
    MenuItem menu[] = {
        {"1. افزودن کاربر", addUser},
        {"2. حذف کاربر", deleteUser},
        {"3. لیست کاربران", listUsers},
        {"4. خروج", exitProgram}
    };
    
    int choice;
    do {
        printf("\n=== منوی اصلی ===\n");
        for (int i = 0; i < 4; i++) {
            printf("%s\n", menu[i].name);
        }
        printf("انتخاب کنید: ");
        scanf("%d", &choice);
        
        if (choice >= 1 && choice <= 4) {
            menu[choice-1].function();
        } else {
            printf("انتخاب نامعتبر!\n");
        }
    } while (choice != 4);
    
    return 0;
}
```

---

## اشاره‌گرهای تابع با پارامترهای مختلف

### با پارامترهای متعدد:

```c
#include <stdio.h>

double calculate(double x, double y, int operation) {
    double (*op)(double, double);
    
    // انتخاب تابع بر اساس operation
    switch (operation) {
        case 1: op = addDouble; break;
        case 2: op = subtractDouble; break;
        case 3: op = multiplyDouble; break;
        default: return 0;
    }
    return op(x, y);
}

double addDouble(double a, double b) { return a + b; }
double subtractDouble(double a, double b) { return a - b; }
double multiplyDouble(double a, double b) { return a * b; }
```

### با پارامترهای متغیر (Variadic):

```c
#include <stdio.h>
#include <stdarg.h>

int sum(int count, ...) {
    va_list args;
    va_start(args, count);
    int total = 0;
    for (int i = 0; i < count; i++) {
        total += va_arg(args, int);
    }
    va_end(args);
    return total;
}

int main() {
    int (*funcPtr)(int, ...) = sum;
    printf("مجموع: %d\n", funcPtr(3, 10, 20, 30));  // ۶۰
    return 0;
}
```

---

## اشاره‌گرهای تابع و typedef

استفاده از `typedef` باعث می‌شود کد خواناتر و قابل‌نگهداری‌تر شود:

```c
#include <stdio.h>

// تعریف نوع برای اشاره‌گر به تابع
typedef int (*Operation)(int, int);

// تعریف نوع برای اشاره‌گر به تابع با void
typedef void (*Action)(int*);

// توابع نمونه
int add(int a, int b) { return a + b; }
int multiply(int a, int b) { return a * b; }

void increment(int* x) { (*x)++; }
void doubleValue(int* x) { (*x) *= 2; }

int main() {
    Operation op;        // به‌جای int (*op)(int, int)
    Action action;      // به‌جای void (*action)(int*)
    
    op = add;
    printf("add: %d\n", op(5, 3));
    
    op = multiply;
    printf("multiply: %d\n", op(5, 3));
    
    int value = 10;
    action = increment;
    action(&value);
    printf("پس از increment: %d\n", value);
    
    action = doubleValue;
    action(&value);
    printf("پس از double: %d\n", value);
    
    return 0;
}
```

---

## آرایه‌ای از اشاره‌گرهای تابع

می‌توانید آرایه‌ای از اشاره‌گرهای تابع تعریف کنید:

```c
#include <stdio.h>

int add(int a, int b) { return a + b; }
int subtract(int a, int b) { return a - b; }
int multiply(int a, int b) { return a * b; }
int divide(int a, int b) { return a / b; }

int main() {
    // آرایه‌ای از ۴ اشاره‌گر به تابع
    int (*operations[4])(int, int) = {add, subtract, multiply, divide};
    int a = 20, b = 5;
    
    printf("%d + %d = %d\n", a, b, operations[0](a, b));
    printf("%d - %d = %d\n", a, b, operations[1](a, b));
    printf("%d * %d = %d\n", a, b, operations[2](a, b));
    printf("%d / %d = %d\n", a, b, operations[3](a, b));
    
    return 0;
}
```

---

## اشاره‌گرهای تابع به‌عنوان عضو ساختار

```c
#include <stdio.h>
#include <string.h>

typedef struct {
    char name[50];
    int (*compare)(const char*, const char*);
    void (*print)(char*);
} StringOperation;

int caseSensitiveCompare(const char* a, const char* b) {
    return strcmp(a, b);
}

int caseInsensitiveCompare(const char* a, const char* b) {
    return strcasecmp(a, b);
}

void printUpperCase(char* str) {
    for (int i = 0; str[i]; i++) {
        putchar(toupper(str[i]));
    }
    printf("\n");
}

void printLowerCase(char* str) {
    for (int i = 0; str[i]; i++) {
        putchar(tolower(str[i]));
    }
    printf("\n");
}

int main() {
    StringOperation ops[] = {
        {"مقایسه حساس به بزرگ‌کوچکی", caseSensitiveCompare, printUpperCase},
        {"مقایسه غیرحساس به بزرگ‌کوچکی", caseInsensitiveCompare, printLowerCase}
    };
    
    char str1[] = "Hello";
    char str2[] = "hello";
    
    for (int i = 0; i < 2; i++) {
        printf("\n%s:\n", ops[i].name);
        int result = ops[i].compare(str1, str2);
        printf("نتیجه مقایسه: %d\n", result);
        printf("چاپ: ");
        ops[i].print(str1);
    }
    
    return 0;
}
```

---

## نکات پیشرفته

### اشاره‌گر به تابعی که اشاره‌گر برمی‌گرداند:

```c
int* (*funcPtr)(int);  // تابعی که int گرفته و int* برمی‌گرداند
```

### اشاره‌گر به تابعی که اشاره‌گر به تابع برمی‌گرداند:

```c
int (* (*funcPtr)() )(int, int);  // تابعی که اشاره‌گر به تابع برمی‌گرداند
```

### تابعی که اشاره‌گر به تابع را برمی‌گرداند:

```c
int (*getOperation(char op))(int, int) {
    switch (op) {
        case '+': return add;
        case '-': return subtract;
        case '*': return multiply;
        default: return NULL;
    }
}
```

---

## کاربرد در کتابخانه‌های استاندارد

### استفاده از qsort:

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

typedef struct {
    char name[50];
    int age;
} Person;

int compareByAge(const void* a, const void* b) {
    Person* p1 = (Person*)a;
    Person* p2 = (Person*)b;
    return p1->age - p2->age;
}

int compareByName(const void* a, const void* b) {
    Person* p1 = (Person*)a;
    Person* p2 = (Person*)b;
    return strcmp(p1->name, p2->name);
}

int main() {
    Person people[] = {
        {"Ali", 25},
        {"Sara", 22},
        {"Reza", 30},
        {"Maryam", 20}
    };
    int size = sizeof(people) / sizeof(people[0]);
    
    printf("مرتب‌سازی بر اساس سن:\n");
    qsort(people, size, sizeof(Person), compareByAge);
    for (int i = 0; i < size; i++) {
        printf("%s: %d سال\n", people[i].name, people[i].age);
    }
    
    printf("\nمرتب‌سازی بر اساس نام:\n");
    qsort(people, size, sizeof(Person), compareByName);
    for (int i = 0; i < size; i++) {
        printf("%s: %d سال\n", people[i].name, people[i].age);
    }
    
    return 0;
}
```

---

## خطاهای رایج با اشاره‌گرهای تابع

**۱. فراموشی پرانتز در تعریف:**

```c
int *funcPtr(int, int);  // اشتباه - این یک تابع است، نه اشاره‌گر!
int (*funcPtr)(int, int);  // صحیح - اشاره‌گر به تابع
```

**۲. استفاده از اشاره‌گر بدون مقداردهی:**

```c
int (*funcPtr)(int, int);
int result = funcPtr(5, 3);  // خطا - اشاره‌گر مقداردهی نشده
```

**۳. عدم تطابق نوع تابع:**

```c
int add(int a, int b) { return a + b; }
void (*funcPtr)(int, int) = add;  // خطا - نوع بازگشتی متفاوت
```

**۴. فراموشی استفاده از اشاره‌گر در آرایه‌ها:**

```c
int operations[3](int, int);  // خطا
int (*operations[3])(int, int);  // صحیح
```

---

## خلاصه نکات کلیدی

| مفهوم | توضیح |
| --- | --- |
| **تعریف** | `int (*funcPtr)(int, int);` |
| **انتساب** | `funcPtr = &add;` یا `funcPtr = add;` |
| **فراخوانی** | `funcPtr(5, 3)` یا `(*funcPtr)(5, 3)` |
| **با typedef** | `typedef int (*Operation)(int, int);` |
| **آرایه** | `int (*ops[3])(int, int);` |
| **به‌عنوان آرگومان** | `void process(int (*callback)(int))` |
| **عضو struct** | `int (*function)(int, int);` |
| **کاربرد اصلی** | Callbackها، منوهای پویا، الگوهای طراحی، انعطاف‌پذیری کد |
