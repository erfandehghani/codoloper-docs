---
title: "نخ های مجازی"
section: "نخ‌های مجازی"
document: "Java"
order: 1
---

# نخ های مجازی

## چرا ترد‌های مجازی (Virtual Threads)؟

وقتی جاوا ۱.۰ در سال ۱۹۹۵ منتشر شد، API آن حدود صد کلاس داشت که یکی از آن‌ها `java.lang.Thread` بود. جاوا اولین زبان برنامه‌نویسی همه‌منظوره‌ای (Mainstream) بود که به طور مستقیم از برنامه‌نویسی هم‌روند (Concurrent Programming) پشتیبانی می‌کرد.

از جاوا ۱.۲ به بعد، هر تردِ جاوا روی یک **ترد سیستم‌عامل یا پلتفرم (Platform Thread)** اجرا می‌شود که توسط سیستم‌عامل زیرین تامین می‌گردد. (تا قبل از جاوا ۱.۱، در برخی پلتفرم‌ها تمام تردهای جاوا توسط یک ترد سیستم‌عامل واحد اجرا می‌شدند).

تردهای سیستم‌عامل هزینه‌های غیرقابل چشم‌پوشی و سنگینی دارند. آن‌ها برای شروع به چند هزار دستورالعمل CPU نیاز دارند و چند مگابایت از حافظه RAM را اشغال می‌کنند. برنامه‌های سمت سرور می‌توانند به قدری درخواست‌های هم‌زمان دریافت کنند که اجرای هر درخواست روی یک ترد سیستم‌عامل مجزا، عملاً غیرممکن و توجیه‌ناپذیر می‌شود. در یک برنامه سروری معمولی، این درخواست‌ها بیشتر زمان خود را در حالت **بلاک‌شده (Blocking)** می‌گذرانند و منتظر دریافت پاسخ از دیتابیس یا یک سرویس دیگر می‌مانند.

راهکار سنتی برای افزایش توان پردازشی (Throughput)، استفاده از APIهای غیربلاک‌کننده (Non-blocking) بود. در این روش، برنامه‌نویس به جای منتظر ماندن برای نتیجه، مشخص می‌کند که پس از آماده شدن نتیجه، چه متدی (Callback) باید فراخوانی شود و در صورت بروز خطا چه متدی اجرا گردد. اما این روش به دلیل تو در تو شدن بیش از حدِ Callbackها (که اصطلاحاً به آن Callback Hell می‌گویند)، خیلی سریع پیچیده و ناخوشایند می‌شود.

قابلیت **تردهای مجازی (Virtual Threads)** در قالب JEP 425 در جاوا ۱۹ معرفی شد. در این مدل، تعداد زیادی ترد مجازی روی یک ترد سیستم‌عامل (Platform Thread) اجرا می‌شوند. هر زمان که یک ترد مجازی بلاک شود، از روی ترد سیستم‌عامل کنار گذاشته می‌شود (**Unmounted** می‌شود) و ترد سیستم‌عامل، ترد مجازی دیگری را اجرا می‌کند. (نام «ترد مجازی» یادآور «حافظه مجازی» است که روی RAM واقعی نگاشت می‌شود). تردهای مجازی در جاوا ۲۰ به ویژگی پیش‌نمایش (Preview) تبدیل شدند و در **جاوا ۲۱** به صورت نهایی و رسمی عرضه گردیدند.

با تردهای مجازی، بلاک شدن بسیار ارزان و کم‌هزینه است. وقتی نتیجه‌ای بلافاصله آماده نیست، به راحتی در یک ترد مجازی بلاک می‌شوید. شما می‌توانید به جای خطوط لوله‌ای (Pipelines) پیچیده از Callbackها، از همان ساختارهای آشنای برنامه‌نویسی — مانند شرط‌ها، حلقه‌ها و بلوک‌های `try` — استفاده کنید.

تردهای مجازی زمانی مفید هستند که تعداد وظایف هم‌زمان (Concurrent Tasks) زیاد باشد و این وظایف بیشتر وقت خود را منتظر ورودی/خروجی شبکه (Network I/O) بگذارنند. آن‌ها هیچ مزیتی برای پردازش‌های سنگین محاسباتی (CPU-intensive) ندارند. برای چنین پردازش‌هایی، استفاده از Parallel Streams یا Recursive Fork-Join توصیه می‌شود.

## ساخت تردهای مجازی (Creating Virtual Threads)

متد کارخانه‌ای (Factory Method) `Executors.newVirtualThreadPerTaskExecutor()` یک `ExecutorService` برمی‌گرداند که هر وظیفه (Task) را در یک ترد مجازی مجزا اجرا می‌کند. برای مثال:

```
import java.util.concurrent.*;

public class VirtualThreadDemo {
   public static void main(String[] args) {
      final int NTASKS = 100; 
      ExecutorService service = Executors.newVirtualThreadPerTaskExecutor();
      for (int i = 0; i < NTASKS; i++) {
         service.submit(() -> {
            long id = Thread.currentThread().threadId(); 
            LockSupport.parkNanos(1_000_000_000);
            IO.println(id);
         });
      }
      service.close();
   }
}
```

*راستی، این کد به جای `Thread.sleep()` از `LockSupport.parkNanos()` استفاده کرده تا نیازی به مدیریت و catch کردن استثنای رویازار `InterruptedException` نداشته باشیم.*

اگر از APIهای سطح پایین‌تری استفاده می‌کنید که نیازمند یک Thread Factory هستند، می‌توانید از اینترفیس جدید `Thread.Builder` استفاده کنید:

```
Thread.Builder builder = Thread.ofVirtual().name("request-", 1);
ThreadFactory factory = builder.factory();
```

اکنون فراخوانی `factory.newThread(myRunnable)` یک ترد مجازی جدید (که هنوز شروع نشده) ایجاد می‌کند. متد `name()` بیلدر را طوری تنظیم می‌کند که نام تردها را به صورت `request-1` ، `request-2` و به همین ترتیب نام‌گذاری کند.

همچنین می‌توانید از یک Builder برای ساخت یک ترد مجازی واحد استفاده کنید:

```
Thread t = builder.unstarted(myRunnable);
```

یا اگر می‌خواهید ترد بلافاصله اجرا شود:

```
Thread t = builder.started(myRunnable);
```

در نهایت، برای دموهای سریع، یک متد میان‌بر وجود دارد:

```
Thread t = Thread.startVirtualThread(myRunnable);
```

توجه داشته باشید که فقط روش اول (استفاده از Executor Service) با وظایفی که خروجی برمی‌گردانند (Callables) کار می‌کند.

## تغییرات در API تردها (Thread API Changes)

پس از مجموعه‌ای از آزمایش‌ها روی APIهای مختلف، طراحان تردهای مجازی جاوا تصمیم گرفتند که از همان API آشنای `Thread` بازاستفاده کنند. یک ترد مجازی، یک نمونه (Instance) از کلاس `Thread` است. لغو یا متوقف کردن (Cancellation) آن‌ها دقیقاً مانند تردهای سیستم‌عامل و از طریق فراخوانی `Thread.interrupt()` انجام می‌شود. طبق معمول، کدِ داخل ترد باید پرچم قطع‌شدگی (Interrupted Flag) را بررسی کند یا متدی را فراخوانی کند که این کار را انجام می‌دهد (اکثر متدهای بلاک‌کننده این کار را می‌کنند).

تفاوت‌های اندکی وجود دارد. به طور خاص، تمامی تردهای مجازی:

-   در یک **گروه ترد (Thread Group)** واحد قرار دارند.
    
-   دارای اولویت **`NORM_PRIORITY`** هستند.
    
-   از نوع **Daemon Thread** هستند.
    

هیچ API برای ساخت یک ترد مجازی در یک گروه ترد دیگر وجود ندارد. همچنین فراخوانی `setPriority` یا `setDaemon` روی یک ترد مجازی هیچ تاثیری ندارد.

متد استاتیک `Thread.getAllStackTraces()` نقشه‌ای (Map) از Stack Trace تمام تردهای سیستم‌عامل را برمی‌گرداند و تردهای مجازی شامل آن **نمی‌شوند**.

یک متد نمونه‌ی جدید به نام `Thread.isVirtual()` مشخص می‌کند که آیا یک ترد از نوع مجازی است یا خیر.

توجه داشته باشید که هیچ راهی برای پیدا کردن ترد سیستم‌عاملی که یک ترد مجازی روی آن در حال اجراست وجود ندارد.

جاوا ۱۹ چند تغییر دیگر نیز در API تردها داشت که ارتباطی با تردهای مجازی ندارند:

-   یک Overload جدید به متد `Thread.join()` اضافه شده که یک `Duration` به عنوان پارامتر می‌گیرد: `Thread.join(Duration)`.
    
-   همین تغییر برای متد `Thread.sleep()` نیز رخ داده و متد `Thread.sleep(Duration)` اضافه شده است.
    
-   متد non-final `Thread.getId()` منسوخ (Deprecated) شده است، زیرا ممکن بود کسی آن را اورراید کند و چیزی غیر از ID ترد را برگرداند. به جای آن باید متد final `Thread.threadId()` را فراخوانی کنید.
    
-   توجه داشته باشید که متدهای `Thread.suspend()` و `Thread.resume()` در **JDK 23** و متد `Thread.stop()` در **JDK 26** به طور کامل از JDK حذف شده‌اند. این متدها از جاوا ۱.۲ منسوخ شده بودند و از جاوا ۱۸ در صف حذف قرار گرفته بودند.
    

## دریافت نتایج وظایف (Capturing Task Results)

اغلب می‌خواهید نتایج چند وظیفه‌ی هم‌زمان را با هم ترکیب کنید:

```
Future<T1> f1 = service.submit(callable1);
Future<T2> f2 = service.submit(callable2);
result = combine(f1.get(), f2.get());
```

قبل از تردهای مجازی، احتمالاً حس خوبی به فراخوانی‌های بلاک‌کننده‌ی `get()` نداشتید. اما حالا بلاک شدن بسیار کم‌هزینه است. در ادامه یک برنامه نمونه ملموس‌تر آورده شده است:

```
import java.util.concurrent.*;
import java.net.*;
import java.net.http.*;

public class VirtualThreadDemo {
   public static void main(String[] args) throws InterruptedException, ExecutionException {
      ExecutorService service = Executors.newVirtualThreadPerTaskExecutor();
      Future<String> f1 = service.submit(() -> get("https://horstmann.com/random/adjective"));
      Future<String> f2 = service.submit(() -> get("https://horstmann.com/random/noun"));
      String result = f1.get() + " " + f2.get();
      IO.println(result);
      service.close();
   }

   private static HttpClient client = HttpClient.newHttpClient();

   public static String get(String url) {
      try {
         var request = HttpRequest.newBuilder().uri(new URI(url)).GET().build();
         return client.send(request, HttpResponse.BodyHandlers.ofString()).body();
      } catch (Exception ex) {
         var rex = new RuntimeException();
         rex.initCause(ex);
         throw rex;
      }
   }   
}
```

اگر لیستی از وظایف با نوع خروجی یکسان دارید، می‌توانید از متد `ExecutorService.invokeAll()` استفاده کرده و سپس `Future.get()` را روی هر `Future` فراخوانی کنید:

```
List<Callable<T>> callables = ...;
List<T> results = new ArrayList<>();
for (Future<T> f : service.invokeAll(callables))
   results.add(f.get());
```

باز هم یک برنامه نمونه‌ی کامل‌تر:

```
import java.util.*;
import java.util.concurrent.*;
import java.net.*;
import java.net.http.*;

public class VirtualThreadDemo {
   public static void main(String[] args) throws InterruptedException, ExecutionException {
      ExecutorService service = Executors.newVirtualThreadPerTaskExecutor();
      List<Callable<String>> callables = new ArrayList<>();
      final int ADJECTIVES = 4;
      for (int i = 1; i <= ADJECTIVES; i++)
         callables.add(() -> get("https://horstmann.com/random/adjective"));
      callables.add(() -> get("https://horstmann.com/random/noun"));
      List<String> results = new ArrayList<>();
      for (Future<String> f : service.invokeAll(callables))
         results.add(f.get());
      IO.println(String.join(" ", results));
      service.close();
   }

   private static HttpClient client = HttpClient.newHttpClient();

   public static String get(String url) {
      try {
         var request = HttpRequest.newBuilder().uri(new URI(url)).GET().build();
         return client.send(request, HttpResponse.BodyHandlers.ofString()).body();
      } catch (Exception ex) {
         var rex = new RuntimeException();
         rex.initCause(ex);
         throw rex;
      }
   }   
}
```

## کنترل نرخ دسترسی (Rate Limiting)

تردهای مجازی توان پردازشی (Throughput) برنامه را افزایش می‌دهند، زیرا می‌توانید وظایف هم‌زمان (Concurrent Tasks) بسیار بیشتری نسبت به تردهای سیستم‌عامل (Platform Threads) داشته باشید. اما این اتفاق می‌تواند روی سرویس‌هایی که توسط این وظایف فراخوانی می‌شوند فشار بیاورد. برای مثال، یک وب‌سرویس ممکن است تحمل حجم عظیمی از درخواست‌های هم‌زمان را نداشته باشد.

در تردهای سیستم‌عامل، یک اهرم تنظیم ساده (اگرچه غیردقیق) اندازه «استخر تردها» (Thread Pool) برای آن وظایف است. اما **نباید تردهای مجازی را Pool کنید**. زمان‌بندی (Scheduling) وظایف روی تردهای مجازی که خودشان روی تردهای سیستم‌عامل زمان‌بندی می‌شوند، کاملاً غیرکارآمد است. به علاوه، چنین کاری چه مزیتی دارد؟ اینکه تعداد تردهای مجازی را به تعداد محدود و کمی از درخواست‌های هم‌زمان که سرویس شما تحمل می‌کند تقلیل دهید؟ در این صورت کلاً چرا از تردهای مجازی استفاده می‌کنید؟

در تردهای مجازی، باید از مکانیسم‌های جایگزین برای کنترل دسترسی به منابع محدود استفاده کنید. به جای اعمال محدودیت کلی روی کل وظایف هم‌زمان، هر منبع را به روش مناسب خودش محافظت کنید. برای اتصالات دیتابیس، استخر اتصالات (Connection Pool) احتمالاً خودش کار درست را انجام می‌دهد. هنگام دسترسی به یک وب‌سرویس نیز، شما سرویس خود را می‌شناسید و می‌توانید نرخ دسترسی (Rate Limiting) مناسب را برای آن فراهم کنید.

به عنوان مثال، من در وب‌سایت شخصی‌ام سرویس‌های دمویی برای تولید آیتم‌های تصادفی ارائه می‌دهم. اگر تعداد زیادی درخواست در یک لحظه از یک آدرس IP یکسان بیاید، شرکت هاستینگ آن آدرس IP را در لیست سیاه (Blacklist) قرار می‌دهد.

برنامه نمونه زیر کنترل نرخ دسترسی را با استفاده از یک **Semaphore** ساده نشان می‌دهد که به تعداد محدودی از درخواست‌های هم‌زمان اجازه عبور می‌دهد. وقتی تعداد از حداکثر مجاز فراتر رود، متد `Semaphore.acquire()` بلاک می‌شود، اما این هیچ مشکلی ندارد؛ چرا که در تردهای مجازی، بلاک شدن بسیار کم‌هزینه است.

```
import java.util.*;
import java.util.concurrent.*;
import java.net.*;
import java.net.http.*;

public class RateLimitDemo {
   public static void main(String[] args) throws InterruptedException, ExecutionException {
      ExecutorService service = Executors.newVirtualThreadPerTaskExecutor();
      List<Future<String>> futures = new ArrayList<>();
      final int TASKS = 250;
      for (int i = 1; i <= TASKS; i++)
         futures.add(service.submit(() -> get("https://horstmann.com/random/word")));
      for (Future<String> f : futures)
         IO.print(f.get() + " ");
      IO.println();
      service.close();
   }

   private static HttpClient client = HttpClient.newHttpClient();

   private static final Semaphore SEMAPHORE = new Semaphore(20);
   
   public static String get(String url) {
      try {
         var request = HttpRequest.newBuilder().uri(new URI(url)).GET().build();
         SEMAPHORE.acquire();
         try {
            Thread.sleep(100);
            return client.send(request, HttpResponse.BodyHandlers.ofString()).body();
         } finally {
            SEMAPHORE.release();
         }
      } catch (Exception ex) {
         ex.printStackTrace();
         var rex = new RuntimeException();
         rex.initCause(ex);
         throw rex;
      }
   }   
}
```

## قفل شدن ترد / پینینگ (Pinning)

زمان‌بندِ (Scheduler) تردهای مجازی، تردهای مجازی را سوارِ تردهای حامل (**Carrier Threads**) می‌کند. به طور پیش‌فرض، به تعداد هسته‌های CPU ترد حامل وجود دارد. شما می‌توانید این تعداد را با آپشنِ `jdk.virtualThreadScheduler.parallelism` در ماشین مجازی تنظیم کنید.

وقتی یک ترد مجازی عملیات بلاک‌کننده‌ای را اجرا می‌کند، قرار است از ترد حامل خود پیاده (**Unmounted**) شود تا آن ترد حامل بتواند ترد مجازی دیگری را اجرا کند. با این حال، موقعیت‌هایی وجود دارد که این Unmount شدن امکان‌پذیر نیست. در برخی از این شرایط، زمان‌بند تردهای مجازی با شروع یک ترد حامل دیگر این مسئله را جبران می‌کند. به عنوان مثال، در JDK 21 این اتفاق برای بسیاری از عملیات‌های I/O فایل و هنگام فراخوانی `Object.wait()` رخ می‌دهد. شما می‌توانید حداکثر تعداد تردهای حامل را با آپشن `jdk.virtualThreadScheduler.maxPoolSize` کنترل کنید.

یک ترد در یکی از دو حالت زیر **Pin (سنجاق‌شده یا قفل‌شده به Carrier)** نامیده می‌شود:

1.  هنگام اجرای یک متد یا بلوک **`synchronized`** (این مسئله در JDK 21، 22 و 23 صادق است).
    
2.  هنگام فراخوانی یک متد بومی (Native Method) یا توابع خارجی (Foreign Functions).
    

پین شدن به خودی خود چیز بدی نیست. اما وقتی یک تردِ پین‌شده بلاک شود، دیگر **نمی‌تواند Unmount شود**. در نتیجه ترد حامل (Carrier Thread) بلاک می‌شود و در جاوا ۲۱، هیچ ترد حامل اضافی دیگری ساخته نمی‌شود. این کار باعث می‌شود تردهای حامل کمتری برای اجرای تردهای مجازی باقی بمانند.

اگر از `synchronized` صرفاً برای جلوگیری از Race Condition در یک عملیات درون حافظه (In-memory) استفاده شده باشد، پین شدن بی‌خطر است. اما اگر فراخوانی‌های بلاک‌کننده درون آن وجود داشته باشد، بهترین کار این است که `synchronized` را با یک **`ReentrantLock`** جایگزین کنید (البته این کار تنها زمانی ممکن است که به سورس‌کد دسترسی داشته باشید). مجدداً یادآوری می‌شود که **این مشکل در جاوا ۲۴ و نسخه‌های بعد از آن برطرف شده است.**

برای اینکه بفهمید آیا تردهای پین‌شده بلاک شده‌اند یا خیر، JVM را با یکی از آپشن‌های زیر اجرا کنید:

```
-Djdk.tracePinnedThreads=short
-Djdk.tracePinnedThreads=full
```

در این صورت یک Stack Trace دریافت می‌کنید که نشان می‌دهد ترد پین‌شده چه زمانی بلاک شده است:

```
...
org.apache.tomcat.util.net.SocketProcessorBase.run(SocketProcessorBase.java:49) <== monitors:1
...
```

*توجه داشته باشید که به ازای هر مکان پین شدن، فقط یک هشدار دریافت می‌کنید!*

به عنوان راهکار جایگزین، می‌توانید با Java Flight Recorder ضبط کنید، آن را با ابزار Mission Control مشاهده کرده و به دنبال رویدادهای `VirtualThreadPinned` و `VirtualThreadSubmitFailed` بگردید.

برنامه نمونه زیر، پین شدن را در عمل (تا قبل از JDK 24) نشان می‌دهد. ما تعدادی ترد مجازی اجرا می‌کنیم که در یک متد `synchronized` می‌خوابند (Sleep می‌کنند) و تردهای حامل خود را بلاک می‌کنند. سپس تعدادی ترد مجازی دیگر اضافه می‌شوند که هیچ کاری انجام نمی‌دهند، اما نمی‌توانند زمان‌بندی و اجرا شوند چون استخر تردهای حامل کاملاً تخلیه و اشغال شده است.

توجه داشته باشید که این مشکل در حالات زیر برطرف می‌شود:

-   استفاده از `ReentrantLock`
    
-   عدم استفاده از تردهای مجازی
    
-   اجرای کد با JDK 24 و نسخه‌های جدیدتر
    

```
import java.util.concurrent.*;
import java.util.concurrent.locks.*;

public class PinningDemo {
   public static void main(String[] args) throws InterruptedException, ExecutionException {
      ExecutorService service =
         Executors.newVirtualThreadPerTaskExecutor(); 
         // Executors.newCachedThreadPool();
      
      final int TASKS = 20;
      long start = System.nanoTime();
      for (int i = 1; i <= TASKS; i++) {
         service.submit(() -> block());
         // service.submit(() -> rblock());
      }
      for (int i = 1; i <= TASKS; i++) {    
         service.submit(() -> noblock());
      }
      service.close();
      long end = System.nanoTime();
      System.out.printf("%.2f%n", (end - start) * 1E-9);
   }

   public static synchronized void block() {
      IO.println("Entering block " + Thread.currentThread());      
      LockSupport.parkNanos(1_000_000_000);
      IO.println("Exiting block " + Thread.currentThread());
   }
   private static Lock lock = new ReentrantLock(); 
   public static void rblock() {
      lock.lock();
      try {
         IO.println("Entering rblock " + Thread.currentThread());      
         LockSupport.parkNanos(1_000_000_000);
         IO.println("Exiting rblock " + Thread.currentThread());
      } finally {
         lock.unlock();
      }
   }   
   public static void noblock() {
      IO.println("Entering noblock " + Thread.currentThread());      
      LockSupport.parkNanos(1_000_000_000);
      IO.println("Exiting noblock " + Thread.currentThread());
   }   
}
```

## متغیرهای محلی ترد (Thread Locals)

یک متغیر Thread-Local نمونه‌ای از کلاس `ThreadLocal` است که متدهای `get()` و `set()` آن به مقداری دسترسی دارند که به تردِ فعلی وابسته است. چرا به جای استفاده از متغیرهای Global یا Local به چنین چیزی نیاز داریم؟ کاربرد سنتی آن برای سرویس‌هایی است که ایمن از ترد (Thread-safe) نیستند (مانند `SimpleDateFormat`)، یا سرویس‌هایی که ممکن است دچار نبرد روی منابع (Contention) شوند (مانند تولیدکننده اعداد تصادفی). نمونه‌های اختصاصی به ازای هر ترد می‌توانند عملکرد بهتری نسبت به یک نمونه سراسری (Global) داشته باشند که با قفل (Lock) محافظت می‌شود.

یکی دیگر از کاربردهای رایج Thread Localها، ارائه یک کانتکست «ضمنی» (مثل اتصال به دیتابیس) است که برای هر وظیفه به طور دقیق تنظیم شده است. به جای پاس دادن کانتکست از یک متد به متد دیگر، کدِ وظیفه هر زمان که نیاز به دسترسی به دیتابیس داشته باشد، صرفاً متغیر Thread-Local را می‌خواند.

متغیرهای Thread Local هنگام مهاجرت به تردهای مجازی می‌توانند به یک مشکل تبدیل شوند. احتمالاً تعداد تردهای مجازی بسیار بیشتر از تردهای موجود در یک Thread Pool خواهد بود و این یعنی شما نمونه‌های Thread-Local بسیار بیشتری در حافظه خواهید داشت. در چنین شرایطی باید در استراتژی اشتراک‌گذاری خود تجدیدنظر کنید.

برای پیدا کردن موارد استفاده از Thread Local در برنامه خود، آن را با پرچم `jdk.traceVirtualThreadLocals` در JVM اجرا کنید. وقتی یک ترد مجازی یک متغیر Thread-Local را تغییر دهد، یک Stack Trace دریافت خواهید کرد.

## نتیجه‌گیری (Conclusion)

-   هنگامی که وظایف زیادی دارید که بیشتر وقت خود را منتظر Network I/O می‌گذرانند، برای افزایش توان پردازشی از تردهای مجازی استفاده کنید.
    
-   مزیت اصلی، همان سبک برنامه‌نویسی آشنا و «هم‌گام» (Synchronous) بدون نیاز به Callbackها است.
    
-   تردهای مجازی را Pool نکنید؛ برای کنترل نرخ دسترسی (Rate Limiting) از مکانیسم‌های دیگر (مثل Semaphore) استفاده کنید.
    
-   وجود پینینگ (Pinning) را بررسی کرده و در صورت لزوم آن را برطرف کنید.
    
-   استفاده از متغیرهای Thread-Local را در تردهای مجازی به حداقل برسانید.
