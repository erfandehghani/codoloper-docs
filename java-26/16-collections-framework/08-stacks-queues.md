---
title: "Stack و Queue"
section: "فریم‌ورک Collections"
document: "Java"
order: 8
---

# Stack و Queue

## آشنایی با سلسله‌مراتب Queue

Java SE 5 یک رابطه‌ی جدید در Collections Framework معرفی کرد: رابطه‌ی [`Queue`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Queue.html) که در Java SE 6 با رابطه‌ی [`Deque`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Deque.html) گسترش یافت. رابطه‌ی [`Queue`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Queue.html) یک extension از رابطه‌ی [`Collection`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Collection.html) است.

\[دیاگرام: سلسله‌مراتب رابطه‌ی Queue\]

## Push، Pop و Peek

ساختارهای Stack و Queue از داده‌ساختارهای کلاسیک در علوم کامپیوتر هستند. Stackها همچنین با نام LIFO Stack شناخته می‌شوند که LIFO مخفف Last In, First Out است. Queueها با نام FIFO شناخته می‌شوند: First In, First Out.

این ساختارها بسیار ساده هستند و سه عملیات اصلی ارائه می‌دهند:

-   *push(element)*: یک عنصر به صف یا پشته اضافه می‌کند
-   *pop()*: یک عنصر را از پشته حذف می‌کند (یعنی جدیدترین عنصر اضافه‌شده)
-   *poll()*: یک عنصر را از صف حذف می‌کند (یعنی قدیمی‌ترین عنصر اضافه‌شده)
-   *peek()*: به شما اجازه می‌دهد عنصری که با *pop()* یا *poll()* دریافت خواهد شد را ببینید، بدون اینکه از صف یا پشته حذف شود

دو دلیل اصلی برای موفقیت این ساختارها در علوم کامپیوتر وجود دارد. اول سادگی آن‌هاست. حتی در روزهای اولیه‌ی کامپیوتر، پیاده‌سازی این ساختارها ساده بود. دوم کاربردشان است. الگوریتم‌های زیادی از Stackها در پیاده‌سازی‌شان استفاده می‌کنند.

## مدل‌سازی صف‌ها و پشته‌ها

Collections Framework دو رابطه برای مدل‌سازی صف‌ها و پشته‌ها ارائه می‌دهد:

-   رابطه‌ی [`Queue`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Queue.html) یک صف را مدل‌سازی می‌کند
-   رابطه‌ی [`Deque`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Deque.html) یک صف دوطرفه (Double Ended Queue) را مدل‌سازی می‌کند. می‌توانید عملیات push، pop، poll و peek را هم در انتهای عقب و هم در انتهای جلوی یک [`Deque`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Deque.html) انجام دهید و آن را هم صف و هم پشته می‌سازد.

Stackها و Queueها در برنامه‌نویسی همزمان (Concurrent Programming) هم بسیار پرکاربرد هستند. رابطه‌های [`BlockingQueue`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/concurrent/BlockingQueue.html)، [`BlockingDeque`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/concurrent/BlockingDeque.html) و [`TransferQueue`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/concurrent/TransferQueue.html) در تقاطع Collections Framework و برنامه‌نویسی همزمان قرار دارند که خارج از محدوده‌ی این آموزش است.

هر دو رابطه‌ی [`Queue`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Queue.html) و [`Deque`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Deque.html) رفتارهایی برای مقابله با دو حالت خاص به این سه عملیات اضافه می‌کنند:

-   یک صف ممکن است پر باشد و نتواند عنصر بیشتری بپذیرد
-   یک صف ممکن است خالی باشد و نتواند با عملیات *pop*، *poll* یا *peek* عنصری برگرداند

سوال اینجاست: یک پیاده‌سازی در این دو حالت چگونه باید رفتار کند؟

## مدل‌سازی صف‌های FIFO با Queue

رابطه‌ی [`Queue`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Queue.html) دو روش برای مقابله با این حالت‌های خاص ارائه می‌دهد: پرتاب exception یا برگرداندن یک مقدار خاص.

جدول متدهایی که [`Queue`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Queue.html) ارائه می‌دهد:

| عملیات | متد | رفتار وقتی صف پر یا خالی است |
| --- | --- | --- |
| push | [`add(element)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Queue.html#add\(E\)) | خطای [`IllegalStateException`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/IllegalStateException.html) پرتاب می‌کند |
|  | [`offer(element)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Queue.html#offer\(E\)) | `false` برمی‌گرداند |
| poll | [`remove()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Queue.html#remove\(\)) | خطای [`NoSuchElementException`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/NoSuchElementException.html) پرتاب می‌کند |
|  | [`poll()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Queue.html#poll\(\)) | `null` برمی‌گرداند |
| peek | [`element()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Queue.html#element\(\)) | خطای [`NoSuchElementException`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/NoSuchElementException.html) پرتاب می‌کند |
|  | [`peek()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Queue.html#peek\(\)) | `null` برمی‌گرداند |

## مدل‌سازی پشته‌های LIFO و صف‌های FIFO با Deque

Java SE 6 رابطه‌ی [`Deque`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Deque.html) را به‌عنوان extension رابطه‌ی [`Queue`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Queue.html) اضافه کرد. متدهای تعریف‌شده در [`Queue`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Queue.html) همچنان در [`Deque`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Deque.html) موجود هستند، اما [`Deque`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Deque.html) یک قرارداد نام‌گذاری جدید معرفی کرد و متدها طبق این قرارداد جدید duplicated شدند.

جدول متدهای FIFO تعریف‌شده در [`Deque`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Deque.html):

| عملیات FIFO | متد | رفتار وقتی صف پر یا خالی است |
| --- | --- | --- |
| push | [`addLast(element)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Deque.html#addLast\(E\)) | خطای [`IllegalStateException`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/IllegalStateException.html) پرتاب می‌کند |
|  | [`offerLast(element)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Deque.html#offerLast\(E\)) | `false` برمی‌گرداند |
| poll | [`removeFirst()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Deque.html#removeFirst\(\)) | خطای [`NoSuchElementException`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/NoSuchElementException.html) پرتاب می‌کند |
|  | [`pollFirst()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Deque.html#pollFirst\(\)) | `null` برمی‌گرداند |
| peek | [`getFirst()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Deque.html#getFirst\(\)) | خطای [`NoSuchElementException`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/NoSuchElementException.html) پرتاب می‌کند |
|  | [`peekFirst()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Deque.html#peekFirst\(\)) | `null` برمی‌گرداند |

و جدول متدهای LIFO تعریف‌شده در [`Deque`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Deque.html):

| عملیات LIFO | متد | رفتار وقتی صف پر یا خالی است |
| --- | --- | --- |
| push | [`addFirst(element)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Deque.html#addFirst\(E\)) | خطای [`IllegalStateException`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/IllegalStateException.html) پرتاب می‌کند |
|  | [`offerFirst(element)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Deque.html#offerFirst\(E\)) | `false` برمی‌گرداند |
| pop | [`removeFirst()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Deque.html#removeFirst\(\)) | خطای [`NoSuchElementException`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/NoSuchElementException.html) پرتاب می‌کند |
|  | [`pollFirst()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Deque.html#pollFirst\(\)) | `null` برمی‌گرداند |
| peek | [`getFirst()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Deque.html#getFirst\(\)) | خطای [`NoSuchElementException`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/NoSuchElementException.html) پرتاب می‌کند |
|  | [`peekFirst()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Deque.html#peekFirst\(\)) | `null` برمی‌گرداند |

قرارداد نام‌گذاری [`Deque`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Deque.html) ساده و مشابه رابطه‌ی [`Queue`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Queue.html) است. یک تفاوت وجود دارد: عملیات peek در [`Deque`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Deque.html) [`getFirst()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Deque.html#getFirst\(\)) و [`getLast()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Deque.html#getLast\(\)) نام دارند، در حالی که در [`Queue`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Queue.html) [`element()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Queue.html#element\(\)) نام دارد.

علاوه بر این، [`Deque`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Deque.html) متدهایی را تعریف می‌کند که از آن‌ها انتظار دارید:

-   [`push(element)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Deque.html#push\(E\)): عنصر را به انتهای جلوی صف دوطرفه اضافه می‌کند. اگر صف نتواند عنصر را بپذیرد، خطای [`IllegalStateException`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/IllegalStateException.html) پرتاب می‌کند.
-   [`pop()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Deque.html#pop\(\)): عنصر انتهای جلو را حذف و برمی‌گرداند. اگر عنصری برای حذف وجود نداشته باشد، خطای [`NoSuchElementException`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/NoSuchElementException.html) پرتاب می‌کند.
-   [`poll()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Deque.html#poll\(\)): همان کار را در انتهای جلوی صف انجام می‌دهد. اگر عنصری وجود نداشته باشد، `null` برمی‌گرداند.
-   [`peek()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Deque.html#peek\(\)): عنصر انتهای جلوی صف را نمایش می‌دهد. اگر عنصری وجود نداشته باشد، `null` برمی‌گرداند.

## پیاده‌سازی Queue و Deque

Collections Framework سه پیاده‌سازی از [`Queue`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Queue.html) و [`Deque`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Deque.html) (خارج از حوزه‌ی برنامه‌نویسی همزمان) ارائه می‌دهد:

-   [`ArrayDeque`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/ArrayDeque.html): هر دو رابطه را پیاده‌سازی می‌کند. این پیاده‌سازی بر پایه‌ی یک آرایه است. ظرفیت این کلاس به‌صورت خودکار با اضافه شدن عناصر رشد می‌کند. بنابراین همیشه عناصر جدید را می‌پذیرد.
-   [`LinkedList`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/LinkedList.html): هر دو رابطه را پیاده‌سازی می‌کند. این پیاده‌سازی بر پایه‌ی یک لیست پیوندی است و دسترسی به اولین و آخرین عنصر بسیار کارآمد است. [`LinkedList`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/LinkedList.html) همیشه عناصر جدید را می‌پذیرد.
-   [`PriorityQueue`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/PriorityQueue.html): فقط [`Queue`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Queue.html) را پیاده‌سازی می‌کند. این صف بر اساس یک Priority Heap استوار است و عناصرش را بر اساس ترتیب طبیعی یا ترتیب مشخص‌شده توسط [`Comparator`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Comparator.html) مرتب نگه می‌دارد. سر صف همیشه کمینه‌ی صف نسبت به ترتیب مشخص‌شده است. ظرفیت این کلاس به‌صورت خودکار رشد می‌کند. اضافه کردن اشیایی که رابطه‌ی [`Comparable`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Comparable.html) را پیاده‌سازی نکرده‌اند خطای [`ClassCastException`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/ClassCastException.html) پرتاب می‌کند.

## دوری از کلاس Stack

شاید استفاده از کلاس [`Stack`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Stack.html) ارائه‌شده توسط JDK وسوسه‌انگیز باشد. این کلاس ساده و قابل فهم است و متدهای مورد انتظار [`push(element)`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Stack.html#push\(E\))، [`pop()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Stack.html#pop\(\)) و [`peek()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Stack.html#peek\(\)) را دارد.

اما این کلاس در واقع extends کلاس [`Vector`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Vector.html) است. در دوران قبل از معرفی Collections Framework، [`Vector`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Vector.html) بهترین انتخاب برای کار با لیست بود. اگرچه [`Vector`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Vector.html) deprecated نشده، استفاده از آن توصیه نمی‌شود. همین‌طور استفاده از کلاس [`Stack`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Stack.html).

کلاس [`Vector`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Vector.html) Thread Safe است و [`Stack`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Stack.html) هم همین‌طور. اگر به Thread Safety نیاز ندارید، می‌توانید به‌راحتی آن را با [`Deque`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Deque.html) و [`ArrayDeque`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/ArrayDeque.html) جایگزین کنید. اگر به یک پشته‌ی Thread-Safe نیاز دارید، پیاده‌سازی‌های رابطه‌ی [`BlockingQueue`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/concurrent/BlockingQueue.html) را بررسی کنید.
