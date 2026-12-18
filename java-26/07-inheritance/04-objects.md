---
title: "کلاس Object به‌عنوان Superclass"
section: "ارث‌بری"
document: "Java"
order: 4
---

# کلاس Object به‌عنوان Superclass

## متدهای کلاس Object

کلاس `Object` در پکیج [`java.lang`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/package-summary.html) در بالای درخت سلسله‌مراتب کلاس‌ها قرار دارد. هر کلاسی — مستقیم یا غیرمستقیم — فرزند [`Object`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html) است. هر کلاسی که استفاده یا می‌نویسید، متدهای instance [`Object`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html) را به ارث می‌برد. لازم نیست از هیچ‌کدام از این متدها استفاده کنید، اما اگر بخواهید این کار را انجام دهید، ممکن است نیاز باشد آن‌ها را با کدی که مخصوص کلاس شماست بازنویسی کنید. متدهای به ارث‌رسیده از [`Object`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html) که در این بخش مورد بحث قرار می‌گیرند عبارتند از:

-   [`protected Object clone() throws CloneNotSupportedException`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html#clone\(\)): یک کپی از این شی ایجاد و برمی‌گرداند.
-   [`public boolean equals(Object obj)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html#equals\(java.lang.Object\)): نشان می‌دهد آیا شی دیگری «برابر» با این شی است یا خیر.
-   [`protected void finalize() throws Throwable`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html#finalize\(\)): هنگامی توسط Garbage Collector روی یک شی فراخوانی می‌شود که Garbage Collection تشخیص دهد ارجاع دیگری به شی وجود ندارد. از جاوا ۱۸ این متد برای حذف علامت‌گذاری شده (Deprecated for Removal) است.
-   [`public final Class getClass()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html#getClass\(\)): کلاس زمان اجرایی یک شی را برمی‌گرداند.
-   [`public int hashCode()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html#hashCode\(\)): مقدار Hash Code شی را برمی‌گرداند.
-   [`public String toString()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html#toString\(\)): نمایش رشته‌ای شی را برمی‌گرداند.

توجه کنید که از جاوا SE 9 متد [`finalize()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html#finalize\(\)) Deprecated شده و از جاوا SE 18 Deprecated for Removal شده است. بازنویسی این متد **اکیداً توصیه نمی‌شود**. در زمانی نامعلوم دیگر فراخوانی نخواهد شد. برای اطلاعات بیشتر [آخرین بخش این صفحه](index.html#finalize) را ببینید.

متدهای [`notify()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html#notify\(\))، [`notifyAll()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html#notifyAll\(\)) و [`wait()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html#wait\(\)) کلاس [`Object`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html) همگی در هماهنگ‌سازی فعالیت Threadهای مستقل در یک برنامه نقش دارند که در بخش بعدی مورد بحث قرار خواهد گرفت و اینجا پوشش داده نمی‌شوند. پنج متد اینچنینی وجود دارد:

-   [`public final void notify()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html#notify\(\))
-   [`public final void notifyAll()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html#notifyAll\(\))
-   [`public final void wait()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html#wait\(\))
-   [`public final void wait(long timeout)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html#wait\(long\))
-   [`public final void wait(long timeout, int nanos)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html#wait\(long,int\))

> **نکته:** جنبه‌های ظریفی در تعدادی از این متدها وجود دارد، به‌ویژه متد clone.

\---

## متد toString()

همیشه باید بازنویسی متد [`toString()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html#toString\(\)) در کلاس‌هایتان را در نظر بگیرید.

متد [`toString()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html#toString\(\)) کلاس [`Object`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html) نمایشی از نوع [`String`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/String.html) شی را برمی‌گرداند که برای دیباگ بسیار مفید است. نمایش رشته‌ای یک شی کاملاً به خود شی بستگی دارد و به همین دلیل است که باید [`toString()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html#toString\(\)) را در کلاس‌هایتان بازنویسی کنید.

می‌توانید [`toString()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html#toString\(\)) را همراه [`IO.println()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/IO.html#println\(java.lang.Object\)) استفاده کنید تا نمایش متنی یک شی را نشان دهید، مثل یک نمونه از `Book`:

```java
IO.println(firstBook.toString());
```

که در صورتی که متد [`toString()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html#toString\(\)) به‌درستی بازنویسی شده باشد، چیز مفیدی مثل این را چاپ می‌کند:

```java
ISBN: 0201914670; The Swing Tutorial; A Guide to Constructing GUIs, 2nd Edition
```

\---

## متد equals()

متد [`equals()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html#equals\(java.lang.Object\)) دو شی را از نظر برابری مقایسه می‌کند و اگر برابر باشند true برمی‌گرداند. متد [`equals()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html#equals\(java.lang.Object\)) ارائه‌شده در کلاس [`Object`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html) از عملگر همانندی (`==`) برای تعیین اینکه آیا دو شی برابر هستند استفاده می‌کند. برای انواع داده‌ای اولیه (Primitive) این نتیجه‌ی درستی می‌دهد. اما برای اشیا، این‌طور نیست. متد [`equals()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html#equals\(java.lang.Object\)) ارائه‌شده توسط [`Object`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html) بررسی می‌کند آیا ارجاعات شی برابرند — یعنی آیا اشیای مقایسه‌شده دقیقاً یک شی واحد هستند.

برای بررسی اینکه آیا دو شی در معنای هم‌ارزی (شامل اطلاعات یکسان) برابر هستند، باید متد [`equals()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html#equals\(java.lang.Object\)) را بازنویسی کنید. مثالی از کلاس `Book` که [`equals()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html#equals\(java.lang.Object\)) را بازنویسی می‌کند:

```java
public class Book {
    String ISBN;

    public String getISBN() {
        return ISBN;
    }

    public boolean equals(Object obj) {
        return obj instanceof Book book && ISBN.equals(book.getISBN());
    }
}
```

کدی که دو نمونه از کلاس `Book` را برای برابری بررسی می‌کند را در نظر بگیرید:

```java
// Swing Tutorial, 2nd edition
Book firstBook  = new Book("0201914670");
Book secondBook = new Book("0201914670");
if (firstBook.equals(secondBook)) {
    IO.println("objects are equal");
} else {
    IO.println("objects are not equal");
}
```

این برنامه «objects are equal» نمایش می‌دهد حتی اگر `firstBook` و `secondBook` به دو شی متفاوت ارجاع دهند. آن‌ها برابر در نظر گرفته می‌شوند چون اشیای مقایسه‌شده حاوی شماره ISBN یکسانی هستند.

اگر عملگر همانندی برای کلاس شما مناسب نیست، همیشه باید [`equals()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html#equals\(java.lang.Object\)) را بازنویسی کنید.

> **نکته:** اگر [`equals()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html#equals\(java.lang.Object\)) را بازنویسی می‌کنید، باید [`hashCode()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html#hashCode\(\)) را هم بازنویسی کنید.

\---

## متد hashCode()

مقداری که توسط [`hashCode()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html#hashCode\(\)) برگردانده می‌شود، Hash Code شی است — مقداری عددی که توسط الگوریتم Hashing تولید می‌شود.

طبق تعریف، اگر دو شی برابر باشند، Hash Code آن‌ها هم باید یکسان باشد. اگر متد [`equals()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html#equals\(java.lang.Object\)) را بازنویسی کنید، شیوه‌ی مقایسه‌ی برابری دو شی تغییر می‌کند و پیاده‌سازی [`Object`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html) برای [`hashCode()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html#hashCode\(\)) دیگر معتبر نخواهد بود. بنابراین اگر [`equals()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html#equals\(java.lang.Object\)) را بازنویسی می‌کنید، **باید** [`hashCode()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html#hashCode\(\)) را هم بازنویسی کنید.

\---

## متد getClass()

متد [`getClass()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html#getClass\(\)) قابل بازنویسی نیست.

متد [`getClass()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html#getClass\(\)) یک شی از نوع [`Class`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Class.html) برمی‌گرداند که متدهایی دارد که می‌توانید از آن‌ها برای دریافت اطلاعاتی درباره کلاس استفاده کنید، مثل نام کلاس ([`getSimpleName()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Class.html#getSimpleName\(\)))، فوق‌کلاس ([`getSuperclass()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Class.html#getSuperclass\(\)))، و Interfaceهای پیاده‌سازی‌شده ([`getInterfaces()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Class.html#getInterfaces\(\))). مثال زیر نام کلاس یک شی را دریافت و نمایش می‌دهد:

```java
void printClassName(Object obj) {
    IO.println("The object's class is " +
        obj.getClass().getSimpleName());
}
```

کلاس [`Class`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Class.html) در پکیج [`java.lang`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/package-summary.html) تعداد زیادی متد (بیش از ۵۰) دارد. مثلاً می‌توانید بررسی کنید کلاس یک Annotation است ([`isAnnotation()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Class.html#isAnnotation\(\)))، یک Interface است ([`isInterface()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Class.html#isInterface\(\)))، یا یک Enum است ([`isEnum()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Class.html#isEnum\(\))). می‌توانید ببینید فیلدهای شی چیست ([`getFields()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Class.html#getFields\(\))) یا متدهایش چیست ([`getMethods()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Class.html#getMethods\(\)))، و غیره.

\---

## متد clone()

اگر یک کلاس، یا یکی از فوق‌کلاس‌هایش، Interface [`Cloneable`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Cloneable.html) را پیاده‌سازی کرده باشد، می‌توانید از متد [`clone()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html#clone\(\)) برای ایجاد کپی از یک شی موجود استفاده کنید. برای ایجاد یک Clone بنویسید:

```java
aCloneableObject.clone();
```

پیاده‌سازی [`Object`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html) برای این متد بررسی می‌کند آیا شی‌ای که [`clone()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html#clone\(\)) روی آن فراخوانی شده Interface [`Cloneable`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Cloneable.html) را پیاده‌سازی کرده است یا نه. اگر شی این Interface را پیاده‌سازی نکرده باشد، متد [`CloneNotSupportedException`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/CloneNotSupportedException.html) پرتاب می‌کند. مدیریت Exception در بخش [Exception](../../exceptions/index.html) پوشش داده خواهد شد. فعلاً باید بدانید که [`clone()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html#clone\(\)) باید به صورت زیر اعلان شود

```java
protected Object clone() throws CloneNotSupportedException
```

یا

```java
public Object clone() throws CloneNotSupportedException
```

اگر قصد دارید متد [`clone()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html#clone\(\)) بنویسید تا متد موجود در [`Object`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html) را بازنویسی کند.

اگر شی‌ای که [`clone()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html#clone\(\)) روی آن فراخوانی شده Interface [`Cloneable`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Cloneable.html) را پیاده‌سازی کرده باشد، پیاده‌سازی [`Object`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html) برای متد [`clone()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html#clone\(\)) شی‌ای از همان نوع شی اصلی ایجاد می‌کند و متغیرهای عضو شی جدید را با مقادیر متغیرهای عضو متناظر شی اصلی مقداردهی اولیه می‌کند.

ساده‌ترین راه برای Cloneable کردن کلاس شما، اضافه کردن `implements` [`Cloneable`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Cloneable.html) به اعلان کلاس شماست. سپس اشیای شما می‌توانند متد [`clone()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html#clone\(\)) را فراخوانی کنند.

برای برخی کلاس‌ها، رفتار پیش‌فرض متد [`clone()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html#clone\(\)) کلاس [`Object`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html) کاملاً مناسب است. اما اگر شی شامل ارجاعی به شی خارجی باشد، مثلاً `ObjExternal`، ممکن است نیاز باشد [`clone()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html#clone\(\)) را بازنویسی کنید تا رفتار صحیحی داشته باشید. در غیر این صورت، تغییری که توسط یک شی در `ObjExternal` ایجاد شود، در Clone آن شی هم قابل مشاهده خواهد بود. این یعنی شی اصلی و Clone آن مستقل نیستند — برای جدا کردن آن‌ها باید [`clone()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html#clone\(\)) را بازنویسی کنید تا هم شی و هم `ObjExternal` را کپی کند. سپس شی اصلی به `ObjExternal` ارجاع می‌دهد و Clone به یک کپی از `ObjExternal` ارجاع می‌دهد و بدین ترتیب شی و Clone آن واقعاً مستقل خواهند بود.

\---

## متد finalize()

کلاس `Object` متد callback به نام [`finalize()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html#finalize\(\)) فراهم می‌کند که ممکن است وقتی شی به زباله (Garbage) تبدیل شود روی آن فراخوانی شود. پیاده‌سازی [`Object`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html) برای [`finalize()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html#finalize\(\)) هیچ کاری انجام نمی‌دهد. بازنویسی [`finalize()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html#finalize\(\)) برای انجام پاکسازی مثل آزادسازی منابع انجام می‌شد.

متد [`finalize()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html#finalize\(\)) ممکن است به‌طور خودکار توسط سیستم فراخوانی شود، اما اینکه کی فراخوانی شود، یا حتی اینکه اصلاً فراخوانی شود یا نه، نامعلوم است. بنابراین **نباید دیگر روی این متد برای پاکسازی خودکار منابع حساب کنید**. مثلاً اگر File Descriptorها را بعد از انجام I/O نبندید و انتظار داشته باشید [`finalize()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html#finalize\(\)) آن‌ها را برای شما ببندد، ممکن است File Descriptorها تمام شوند.

از جاوا SE 9 متد [`finalize()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html#finalize\(\)) Deprecated شده و از جاوا SE 18، Deprecated for Removal شده است. در زمانی نامعلوم، دیگر فراخوانی نخواهد شد. بازنویسی این متد اکنون **اکیداً توصیه نمی‌شود**. اگر نیاز دارید منابعی را پاکسازی کنید، می‌توانید با پیاده‌سازی Interface [`AutoCloseable`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/AutoCloseable.html) این کار را انجام دهید. این موضوع به‌طور مفصل در [بخش Java I/O](../../java-io/index.html) پوشش داده شده است.
