---
title: "معرفی I/O"
section: "ورودی/خروجی جاوا"
document: "Java"
order: 1
---

# معرفی I/O

## معرفی رابط برنامه‌نویسی Java I/O

عبارت I/O در «Java I/O» مخفف Input/Output یا ورودی/خروجی است. رابط برنامه‌نویسی Java I/O تمام ابزارهایی را که برنامه‌ی شما برای دسترسی به اطلاعات خارجی نیاز دارد، فراهم می‌کند. در اینجا «خارج» به دو بخش اشاره دارد: دیسک‌ها — یا به‌طور کلی‌تر، سیستم‌فایل‌ها (سیستم‌فایل‌ها همیشه دیسک را مدل نمی‌کنند؛ مثلاً ممکن است در حافظه قرار داشته باشند) — و شبکه. نکته‌ی جالب این است که با Java I/O و افزونه‌های آن می‌توانید به بخش سومی هم دسترسی پیدا کنید: حافظه‌ی *خارج از پشته* (off-heap).

با استفاده از رابط Java I/O می‌توانید فایل‌ها را بخوانید و بنویسید و همچنین از طریق پروتکل‌های مختلف داده را در شبکه ارسال و دریافت کنید. رابط‌هایی که دسترسی به پایگاه‌داده را فراهم می‌کنند (مانند Java Database Connectivity یا JDBC) نیز از Java I/O برای اتصال از طریق TCP/IP استفاده می‌کنند. بسیاری از رابط‌های شناخته‌شده بر پایه‌ی Java I/O ساخته شده‌اند.

## تفاوت Java I/O، Java NIO و Java NIO2

رابط برنامه‌نویسی Java I/O در اواسط دهه‌ی ۱۹۹۰ همراه با نخستین نسخه‌های JDK معرفی شد.

در سال ۲۰۰۲ و با انتشار Java SE 1.4، Java NIO با کلاس‌ها، مفاهیم و امکانات جدیدی ارائه شد. در ابتدا NIO مخفف New Input/Output یا ورودی/خروجی جدید بود. اما چیزی که در زمانی «جدید» است، با گذشت زمان دیگر جدید به نظر نمی‌رسد. به همین دلیل امروزه NIO را به‌عنوان Non-blocking Input/Output یا ورودی/خروجی غیرbloک‌کننده می‌شناسند؛ اصطلاحی که ویژگی اصلی این افزونه را به‌خوبی خلاصه می‌کند. انتشار Java NIO تغییر اساسی در نحوه‌ی استفاده‌ی برنامه‌ها از Java I/O ایجاد نکرد. ممکن است بخواهید بخشی از کدهای I/O خود را با استفاده از بهبودهای Java NIO بازنویسی کنید، اما الگوهای Java I/O همچنان یکسان باقی می‌مانند.

در سال ۲۰۱۱ و با انتشار Java SE 7، Java NIO2 با کلاس‌ها و مفاهیم بیشتری منتشر شد. Java NIO2 الگوهای جدیدی برای Java I/O به ارمغان آورد. برخی از کلاس‌های Java NIO2 در Java SE 8 به‌روزرسانی شدند و الگوهای بیشتری به Java I/O اضافه کردند.

این آموزش Java I/O سه بخش API را پوشش می‌دهد: Java I/O، Java NIO و Java NIO2.

## دسترسی به یک فایل

دو مفهوم اصلی در Java I/O وجود دارد: مکان‌یابی منبعی که می‌خواهید به آن دسترسی داشته باشید (چه یک فایل باشد و چه یک منبع شبکه‌ای)، و باز کردن یک Stream برای آن منبع. در بخش‌های بعدی خواهید دید که چگونه از طریق سیستم‌فایل به فایل‌ها دسترسی پیدا کنید و ساختار رابط Java I/O در ارتباط با Stream‌ها چگونه است.

دو روش برای دسترسی به فایل‌ها در Java I/O وجود دارد: روش اول از کلاس [`File`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/io/File.html) و روش دوم از رابط [`Path`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/nio/file/Path.html) استفاده می‌کند.

کلاس [`File`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/io/File.html) در Java SE 1.0 معرفی شد و روش قدیمی دسترسی به فایل‌ها را نمایش می‌دهد. این کلاس را می‌توان یک بسته‌بندی روی یک رشته‌ی کاراکتری دانست که مسیری در سیستم‌فایل پیش‌فرض را نشان می‌دهد. مسیر می‌تواند مطلق یا نسبی باشد و می‌تواند یک فایل عادی یا یک دایرکتوری را نمایش دهد. می‌توانید بررسی کنید که آیا فایل وجود دارد، آیا قابل خواندن یا تغییر است. همچنین می‌توانید روی فایل عملیات انجام دهید: ایجاد، کپی یا بررسی محتوا.

از Java SE 7 به بعد، رابط [`Path`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/nio/file/Path.html) به‌عنوان بخشی از API مربوط به Java NIO2 معرفی شد. هدف این رابط رفع نقایص متعدد کلاس [`File`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/io/File.html) است:

-   بسیاری از متدهای کلاس [`File`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/io/File.html) هنگام خطا Exception تولید نمی‌کنند و دریافت پیام خطای مفید را غیرممکن می‌سازند. به‌عنوان مثال، اگر [`file.delete()`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/io/File.html#delete\(\)) را فراخوانی کنید و حذف انجام نشود، برنامه فقط مقدار `false` برمی‌گرداند. اما نمی‌توانید بدانید آیا فایل وجود ندارد، کاربر دسترسی ندارد، یا مشکل دیگری پیش آمده است.
-   متد rename در پلتفرم‌های مختلف به‌صورت یکسان عمل نمی‌کند.
-   پشتیبانی واقعی از لینک‌های نمادین (Symbolic Links) وجود ندارد.
-   نیاز به پشتیبانی بیشتر از متادیتا (Metadata) احساس می‌شود، مانند دسترسی‌های فایل، مالک فایل و سایر ویژگی‌های امنیتی.
-   دسترسی به متادیتای فایل کارآمد نیست.
-   بسیاری از متدهای کلاس [`File`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/io/File.html) مقیاس‌پذیر نیستند. درخواست فهرست بزرگی از یک دایرکتوری از طریق سرور می‌تواند باعث هنگ شود. دایرکتوری‌های بزرگ همچنین می‌توانند مشکلات منابع حافظه ایجاد کنند و به‌طور بالقوه باعث Denial of Service شوند.
-   نوشتن کد قابل‌اعتماد برای پیمایش بازگشتی درخت فایل‌ها و پاسخ مناسب به لینک‌های نمادین دایره‌ای امکان‌پذیر نیست.

تمام این مشکلات توسط رابط [`Path`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/nio/file/Path.html) حل شده‌اند. به همین دلیل استفاده از کلاس [`File`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/io/File.html) دیگر توصیه نمی‌شود.

این آموزش [بخشی](../file-system/file-path/index.html#file-to-path) درباره‌ی نحوه‌ی Refactor کردن کدهای قدیمی [`File`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/io/File.html) به استفاده از رابط [`Path`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/nio/file/Path.html) دارد.

## آشنایی با Stream‌های I/O

یک *I/O Stream* یک منبع ورودی یا مقصد خروجی را نمایش می‌دهد. Stream می‌تواند انواع مختلفی از منابع و مقاصد را نمایش دهد، از جمله فایل‌های دیسک، دستگاه‌ها، برنامه‌های دیگر و آرایه‌های حافظه.

Stream‌ها از انواع مختلفی از داده پشتیبانی می‌کنند، از جمله بایت‌های ساده، انواع داده‌ی اولیه (Primitive)، کاراکترهای بومی‌سازی‌شده و اشیاء. برخی Stream‌ها صرفاً داده را منتقل می‌کنند؛ برخی دیگر داده را به شکل‌های مفید پردازش و تبدیل می‌کنند.

صرف‌نظر از نحوه‌ی عملکرد داخلی، تمام Stream‌ها مدل ساده‌ی واحدی را به برنامه‌ها ارائه می‌دهند: یک Stream یک توالی از داده است. برنامه از یک InputStream برای خواندن داده از یک منبع (یک آیتم در هر لحظه) و از یک OutputStream برای نوشتن داده در یک مقصد (یک آیتم در هر لحظه) استفاده می‌کند.

منبع و مقصد داده می‌تواند هر چیزی باشد که داده را ذخیره، تولید یا مصرف کند. واضح است که این شامل فایل‌های دیسک می‌شود، اما منبع یا مقصد می‌تواند یک برنامه‌ی دیگر، یک دستگاه جانبی، یک سوکت شبکه یا یک آرایه باشد.

> **نکته:** Stream‌های I/O مفهومی متفاوت از Stream‌های مربوط به [Stream API](../../api/streams/index.html) هستند که در Java SE 8 معرفی شد. حتی اگر نام یکسانی دارند — که ممکن است باعث ابهام شود — مفاهیم متفاوتی دارند.

رابط Java I/O دو نوع محتوا را برای یک منبع تعریف می‌کند:

-   محتوای متنی (Character) — مانند فایل متنی، سند XML یا JSON
-   محتوای باینری (Byte) — مانند تصویر یا ویدیو

همچنین دو عملیات روی این محتوا تعریف می‌کند: خواندن و نوشتن.

بر اساس این تقسیم‌بندی، رابط Java I/O چهار کلاس پایه‌ی انتزاعی تعریف می‌کند که هر کدام نوع خاصی از Stream و عملیات مرتبط را مدل‌سازی می‌کنند.

|  | Reading (خواندن) | Writing (نوشتن) |
| --- | --- | --- |
| Streams of Character (جریان کاراکتری) | [`Reader`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/io/Reader.html) | [`Writer`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/io/Writer.html) |
| Streams of Byte (جریان باینری) | [`InputStream`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/io/InputStream.html) | [`OutputStream`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/io/OutputStream.html) |

تمام Stream‌های باینری از [`InputStream`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/io/InputStream.html) و [`OutputStream`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/io/OutputStream.html) مشتق شده‌اند و تعداد زیادی از آن‌ها وجود دارد. برخی از آن‌ها در این آموزش پوشش داده شده‌اند.

تمام کلاس‌های Stream کاراکتری از [`Reader`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/io/Reader.html) و [`Writer`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/io/Writer.html) مشتق شده‌اند.
