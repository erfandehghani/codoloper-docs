---
title: "کاهش"
section: "Stream"
document: "Java"
order: 10
---

# کاهش

## فراخوانی عملیات پایانی روی Stream

تا الان در این آموزش خوانده‌اید که کاهش یک استریم شامل تجمع عناصر آن است، به روشی که شبیه زبان SQL به نظر می‌رسد. در مثال‌هایی که اجرا کردید، عناصر استریم‌های ساخته‌شده را با الگوی `collect(Collectors.toList())` جمع‌آوری کردید. تمام این عملیات‌ها *عملیات‌های پایانی* در Stream API نامیده می‌شوند و شامل کاهش استریم شما هستند.

دو نکته هنگام فراخوانی عملیات پایانی روی یک استریم باید به یاد داشته باشید.

1.  استریم بدون عملیات پایانی هیچ داده‌ای پردازش نمی‌کند. اگر چنین استریمی در برنامه‌ی خود پیدا کردید، احتمالاً باگ است.
2.  یک نمونه‌ی استریم مشخص فقط می‌تواند یک بار عملیات میانی یا پایانی فراخوانی کند. نمی‌توانید استریم را مجدداً استفاده کنید؛ اگر سعی کنید، [`IllegalStateException`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/IllegalStateException.html) دریافت خواهید کرد.

## استفاده از BinaryOperator برای کاهش Stream

سه overload متد [`reduce()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html#reduce\(java.util.function.BinaryOperator\)) در رابط [`Stream`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html) تعریف شده. همه یک شیء [`BinaryOperator`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/BiConsumer.html) به عنوان آرگومان می‌گیرند. بیایید بررسی کنیم این binary operator چگونه استفاده می‌شود.

فرض کنید لیستی از اعداد صحیح دارید و باید مجموع آن‌ها را محاسبه کنید. می‌توانید کد زیر را برای محاسبه‌ی این مجموع با استفاده از الگوی حلقه‌ی for کلاسیک بنویسید.

```java
List<Integer> ints = List.of(3, 6, 2, 1);

int sum = ints.get(0);
for (int index = 1; index < ints.size(); index++) {
    sum += ints.get(index);
}
IO.println("sum = " + sum);
```

```
sum = 12
```

آنچه این کد انجام می‌دهد به صورت زیر است:

1.  دو عنصر اول لیست را می‌گیرید و با هم جمع می‌کنید.
2.  سپس عنصر بعدی را می‌گیرید و به مجموع جزئی محاسبه‌شده اضافه می‌کنید.
3.  این فرآیند را تا رسیدن به انتهای لیست تکرار می‌کنید.

\[دیاگرام: Summing the Elements of a Stream\]

اگر این کد را دقیق بررسی کنید، می‌بینید می‌توانید عملگر *SUM* را با یک binary operator مدل‌سازی کنید تا نتیجه‌ی مشابهی بگیرید.

```java
List<Integer> ints = List.of(3, 6, 2, 1);

BinaryOperator<Integer> sum = (a, b) -> a + b;

int result = ints.get(0);
for (int index = 1; index < ints.size(); index++) {
    result = sum.apply(result, ints.get(index));
}
IO.println("sum = " + result);
```

```
sum = 12
```

اکنون می‌بینید این کد فقط به binary operator بستگی دارد. اگر *MAX* نیاز دارید، کافی است binary operator صحیح ارائه دهید.

```java
List<Integer> ints = List.of(3, 6, 2, 1);

BinaryOperator<Integer> max = (a, b) -> a > b ? a: b;

int result = ints.get(0);
for (int index = 1; index < ints.size(); index++) {
    result = max.apply(result, ints.get(index));
}
IO.println("max = " + result);
```

```
max = 6
```

نتیجه‌گیری این است که واقعاً می‌توانید یک کاهش را فقط با ارائه‌ی یک binary operator که روی دو عنصر عمل می‌کند محاسبه کنید. **این دقیقاً نحوه‌ی کار `reduce()` در Stream API است.**

## انتخاب BinaryOperator قابل استفاده در حالت موازی

دو نکته‌ی مهم وجود دارد.

**نکته اول: خاصیت Associativity**

استریم می‌تواند به صورت موازی محاسبه شود. منبع داده به دو بخش تقسیم می‌شود، هر بخش جداگانه با همان binary operator پردازش و سپس نتایج جزئی با همان binary operator ادغام می‌شوند.

\[دیاگرام: Summing Elements of a Stream in Parallel\]

نحوه‌ی تقسیم عناصر نباید بر نتیجه‌ی محاسبه تأثیر بگذارد. تمام تقسیم‌بندی‌های زیر باید نتیجه‌ی یکسانی بدهند:

-   `3 + (6 + 2 + 1)`
-   `(3 + 6) + (2 + 1)`
-   `(3 + 6 + 2) + 1`

این نشان می‌دهد binary operator باید خاصیت **Associativity** داشته باشد.

```java
int reduce(List<Integer> ints, BinaryOperator<Integer> operator) {
    int result = ints.get(0);
    for (int index = 1; index < ints.size(); index++) {
        result = operator.apply(result, ints.get(index));
    }
    return result;
}

List<Integer> ints = List.of(3, 6, 2, 1);
BinaryOperator<Integer> sum = (a, b) -> a + b;

int reduce1 = reduce(ints.subList(0, 2), sum);
int reduce2 = reduce(ints.subList(2, 4), sum);
int reduce = sum.apply(reduce1, reduce2);
IO.println("sum = " + reduce);
```

## مدیریت BinaryOperator های بدون عنصر همانی

**نکته دوم:** خاصیت Associativity به نتیجه‌ی دیگری نیز منجر می‌شود. اگر مجموعه A را به دو زیرمجموعه B و C تقسیم کنید، کاهش A باید نتیجه‌ی ادغام کاهش B و کاهش C باشد.

*A = B ⋃ C ⇒ Red(A) = Red(Red(B), Red(C))*

اگر B خالی باشد: *Red(A) = Red(Red(∅), Red(A))*. این درست است اگر و فقط اگر کاهش مجموعه‌ی خالی (∅) عنصر همانی عملیات کاهش باشد.

مشکل واقعی: برخی binary operator های کاهش کلاسیک مانند *MIN* و *MAX* عنصر همانی ندارند.

انتخاب Stream API: کاهشی که عنصر همانی آن نامعلوم است یک نمونه از [`Optional`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Optional.html) برمی‌گرداند.

## بررسی متدهای کاهش Stream API

### کاهش با عنصر همانی

اولین overload عنصر همانی و نمونه‌ای از [`BinaryOperator`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/function/BiConsumer.html) می‌گیرد.
