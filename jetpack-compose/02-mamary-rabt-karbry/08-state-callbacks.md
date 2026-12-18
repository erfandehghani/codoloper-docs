---
title: "State callbacks"
section: "معماری رابط کاربری"
document: "Jetpack Compose"
order: 8
---

# State callbacks

# Callbackهای State در Compose با RememberObserver و RetainObserver

در Jetpack Compose، یک object می‌تواند `RememberObserver` را پیاده‌سازی کند تا وقتی با `remember` استفاده می‌شود، callback دریافت کند و بداند چه زمانی در سلسله‌مراتب Composition شروع به remember شدن می‌کند و چه زمانی دیگر remember نمی‌شود. به همین شکل، می‌توانید از `RetainObserver` استفاده کنید تا درباره وضعیت objectای که با `retain` استفاده شده اطلاعات دریافت کنید.

برای objectهایی که از این اطلاعات چرخه عمر مربوط به سلسله‌مراتب Composition استفاده می‌کنند، چند بهترین روش پیشنهاد می‌شود تا مطمئن شوید objectهای شما در پلتفرم رفتار درستی دارند و در برابر استفاده نادرست محافظت می‌شوند.

به‌طور خاص، از callbackهای `onRemembered` یا `onRetained` برای شروع کار استفاده کنید، نه از constructor. همچنین وقتی objectها دیگر remember یا retain نیستند، همه کارها را cancel کنید و از نشت دادن پیاده‌سازی‌های `RememberObserver` و `RetainObserver` خودداری کنید تا callbackها به‌صورت تصادفی فراخوانی نشوند. بخش بعدی این توصیه‌ها را با جزئیات بیشتری توضیح می‌دهد.

## مقداردهی اولیه و پاک‌سازی با RememberObserver و RetainObserver

راهنمای **Thinking in Compose** مدل ذهنی پشت Composition را توضیح می‌دهد. هنگام کار با `RememberObserver` و `RetainObserver`، مهم است دو رفتار Composition را در نظر داشته باشید:

-   Recomposition خوش‌بینانه است و ممکن است cancel شود.
-   همه توابع Composable باید بدون Side-effect باشند.

## Side-effectهای مقداردهی اولیه را در onRemembered یا onRetained اجرا کنید، نه در constructor

وقتی objectها remember یا retain می‌شوند، lambda مربوط به calculation به‌عنوان بخشی از Composition اجرا می‌شود. به همان دلایلی که نباید در زمان Composition یک Side-effect انجام دهید یا coroutine اجرا کنید، نباید داخل calculation lambdaای که به `remember`، `retain` و نسخه‌های مشابه آن‌ها داده می‌شود نیز Side-effect انجام دهید. این موضوع شامل constructor مربوط به objectهای remembered یا retained هم می‌شود.

به‌جای آن، هنگام پیاده‌سازی `RememberObserver` یا `RetainObserver` مطمئن شوید همه effectها و jobهای اجراشده در callback مربوط به `onRemembered` ارسال می‌شوند. این کار همان زمان‌بندی APIهای `SideEffect` را فراهم می‌کند. همچنین تضمین می‌کند این effectها فقط وقتی اجرا شوند که Composition اعمال شده باشد. این موضوع اگر یک Recomposition رها یا به تعویق انداخته شود، از ایجاد jobهای بی‌صاحب و memory leak جلوگیری می‌کند.

```kotlin
class MyComposeObject : RememberObserver {
    private val job = Job()
    private val coroutineScope = CoroutineScope(Dispatchers.Main + job)

    init {
        // پیشنهاد نمی‌شود: این کار باعث می‌شود کار در زمان Composition شروع شود،
        // نه همراه با effectهای دیگر. این را به onRemembered() منتقل کنید.
        coroutineScope.launch { loadData() }
    }

    override fun onRemembered() {
        // پیشنهاد می‌شود: هر کاری که قابل cancel شدن است یا بر اساس effect اجرا می‌شود
        // را به callback مربوط به onRemembered منتقل کنید.
        // اگر RetainObserver را پیاده‌سازی می‌کنید، این بخش باید داخل onRetained باشد.
        coroutineScope.launch { loadData() }
    }

    private suspend fun loadData() { /* ... */ }

    // ...
}
```

## پاک‌سازی هنگام Forgotten، Retired یا Abandoned شدن

برای جلوگیری از leak شدن منابع یا باقی ماندن jobهای پس‌زمینه به‌صورت بی‌صاحب، objectهای remembered باید dispose شوند. برای objectهایی که `RememberObserver` را پیاده‌سازی می‌کنند، این یعنی هر چیزی که در `onRemembered` مقداردهی اولیه شده باید یک فراخوانی متناظر برای آزادسازی در `onForgotten` داشته باشد.

چون Composition می‌تواند cancel شود، objectهایی که `RememberObserver` را پیاده‌سازی می‌کنند باید اگر در Composition رها شدند نیز خودشان را پاک‌سازی کنند. یک object زمانی abandoned می‌شود که توسط `remember` در Compositionای برگردانده شود که cancel شده یا شکست خورده است. این اتفاق معمولاً هنگام استفاده از `PausableComposition` رخ می‌دهد و همچنین می‌تواند هنگام استفاده از hot reload در ابزار Preview مربوط به Composable در Android Studio اتفاق بیفتد.

وقتی یک object remembered رها یا abandoned می‌شود، فقط فراخوانی `onAbandoned` را دریافت می‌کند و هیچ فراخوانی‌ای به `onRemembered` ندارد. برای پیاده‌سازی متد abandon، هر چیزی را که از زمان مقداردهی اولیه object تا زمانی که قرار بود callback مربوط به `onRemembered` را دریافت کند ساخته شده، dispose کنید.

```kotlin
class MyComposeObject : RememberObserver {
    private val job = Job()
    private val coroutineScope = CoroutineScope(Dispatchers.Main + job)

    // ...

    override fun onForgotten() {
        // کاری را که از onRemembered اجرا شده cancel کنید.
        // اگر RetainObserver را پیاده‌سازی می‌کنید، onRetired باید کاری را
        // که از onRetained اجرا شده cancel کند.
        job.cancel()
    }

    override fun onAbandoned() {
        // اگر هر کاری توسط constructor به‌عنوان بخشی از remember شدن object اجرا شده باشد،
        // باید آن کار را در این callback cancel کنید.
        // برای کاری که هنگام retain و در زمان construction انجام شده،
        // این کد باید داخل onUnused قرار بگیرد.
        job.cancel()
    }
}
```

## پیاده‌سازی‌های RememberObserver و RetainObserver را private نگه دارید

هنگام نوشتن APIهای عمومی، وقتی کلاس‌هایی می‌سازید که به‌صورت عمومی برگردانده می‌شوند و `RememberObserver` یا `RetainObserver` را پیاده‌سازی می‌کنند، با احتیاط عمل کنید. ممکن است کاربر object شما را زمانی که انتظار دارید remember نکند، یا آن را به روشی متفاوت از چیزی که شما در نظر داشتید remember کند.

به همین دلیل، توصیه می‌شود constructorها یا factory functionهای مربوط به objectهایی را که `RememberObserver` یا `RetainObserver` را پیاده‌سازی می‌کنند، در معرض استفاده عمومی قرار ندهید. توجه داشته باشید این موضوع به نوع runtime کلاس بستگی دارد، نه نوع اعلام‌شده آن. یعنی remember کردن objectای که `RememberObserver` یا `RetainObserver` را پیاده‌سازی کرده اما به `Any` cast شده، همچنان باعث می‌شود آن object callback دریافت کند.

## پیشنهاد نمی‌شود

```kotlin
abstract class MyManager

// پیشنهاد نمی‌شود: در معرض قرار دادن constructor عمومی، حتی به‌صورت ضمنی،
// برای objectای که RememberObserver را پیاده‌سازی می‌کند، می‌تواند باعث
// فراخوانی‌های غیرمنتظره شود، مخصوصاً اگر چند بار remember شود.
class MyComposeManager : MyManager(), RememberObserver { ... }

// پیشنهاد نمی‌شود: نوع برگشتی ممکن است پیاده‌سازی RememberObserver باشد
// و باید به‌صورت صریح remember شود.
fun createFoo(): MyManager = MyComposeManager()
```

**پیشنهاد می‌شود**

```kotlin
abstract class MyManager

class MyComposeManager : MyManager() {
    // فراخواننده‌هایی که این object را می‌سازند باید به‌صورت دستی
    // initialize و teardown را فراخوانی کنند.
    fun initialize() { /*...*/ }
    fun teardown() { /*...*/ }
}

@Composable
fun rememberMyManager(): MyManager {
    // با خارج نکردن پیاده‌سازی RememberObserver از کتابخانه،
    // از آن محافظت کنید.
    return remember {
        object : RememberObserver {
            val manager = MyComposeManager()
            override fun onRemembered() = manager.initialize()
            override fun onForgotten() = manager.teardown()
            override fun onAbandoned() { /* اگر manager مقداردهی اولیه نشده، کاری لازم نیست */ }
        }
    }.manager
}
```

## نکاتی هنگام remember کردن objectها

علاوه بر توصیه‌های قبلی درباره `RememberObserver` و `RetainObserver`، پیشنهاد می‌شود مراقب باشید و از remember کردن تصادفی دوباره objectها جلوگیری کنید؛ هم برای عملکرد بهتر و هم برای درستی برنامه. بخش‌های بعدی سناریوهای مشخص re-remembering را با جزئیات بیشتر توضیح می‌دهند و می‌گویند چرا باید از آن‌ها دوری کرد.

## objectها را فقط یک بار remember کنید

دوباره remember کردن یک object می‌تواند خطرناک باشد. در بهترین حالت، ممکن است در حال هدر دادن منابع باشید چون مقداری را remember می‌کنید که قبلاً remember شده است. اما اگر یک object، `RememberObserver` را پیاده‌سازی کرده باشد و به‌صورت غیرمنتظره دو بار remember شود، callbackهای بیشتری از چیزی که انتظار دارد دریافت می‌کند.

این موضوع می‌تواند مشکل ایجاد کند، چون منطق `onRemembered` و `onForgotten` دو بار اجرا می‌شود و بیشتر پیاده‌سازی‌های `RememberObserver` از این حالت پشتیبانی نمی‌کنند. اگر فراخوانی دوم `remember` در scope متفاوتی اتفاق بیفتد که طول عمر متفاوتی نسبت به remember اولیه دارد، بسیاری از پیاده‌سازی‌های `RememberObserver.onForgotten` ممکن است object را قبل از پایان استفاده از آن dispose کنند.

```kotlin
val first: RememberObserver = rememberFoo()

// پیشنهاد نمی‌شود: Foo دوباره remember شده و اکنون callbackهای دوگانه دریافت می‌کند.
val second = remember { first }
```

این توصیه درباره objectهایی که به‌صورت غیرمستقیم دوباره remember می‌شوند صدق نمی‌کند؛ یعنی objectهای remembered که یک object remembered دیگر را مصرف می‌کنند. نوشتن کدی مثل نمونه زیر رایج و مجاز است، چون object متفاوتی remember می‌شود و بنابراین باعث دو برابر شدن callbackها به شکل غیرمنتظره نمی‌شود.

```kotlin
val foo: Foo = rememberFoo()

// قابل قبول:
val bar: Bar = remember { Bar(foo) }

// استفاده پیشنهادی از key:
val barWithKey: Bar = remember(foo) { Bar(foo) }
```

## فرض کنید آرگومان‌های تابع از قبل remember شده‌اند

یک تابع نباید هیچ‌کدام از پارامترهای خودش را remember کند؛ هم به این دلیل که ممکن است باعث فراخوانی دوگانه callbackها برای `RememberObserver` شود و هم به این دلیل که لازم نیست. اگر یک پارامتر ورودی باید remember شود، یا مطمئن شوید که `RememberObserver` را پیاده‌سازی نمی‌کند، یا از فراخواننده‌ها بخواهید آرگومان خود را remember کنند.

```kotlin
@Composable
fun MyComposable(
    parameter: Foo
) {
    // پیشنهاد نمی‌شود: ورودی باید توسط caller remember شده باشد.
    val rememberedParameter = remember { parameter }
}
```

این موضوع درباره objectهایی که به‌صورت غیرمستقیم remember می‌شوند صدق نمی‌کند. وقتی objectای را که از آرگومان‌های تابع مشتق شده remember می‌کنید، بهتر است آن آرگومان را به‌عنوان یکی از keyهای `remember` مشخص کنید:

```kotlin
@Composable
fun MyComposable(
    parameter: Foo
) {
    // قابل قبول:
    val derivedValue = remember { Bar(parameter) }

    // همچنین قابل قبول:
    val derivedValueWithKey = remember(parameter) { Bar(parameter) }
}
```

## objectای را که قبلاً remember شده retain نکنید

مشابه re-remember کردن یک object، باید از retain کردن objectای که قبلاً remember شده خودداری کنید، اگر هدف شما فقط افزایش طول عمر آن است. این موضوع نتیجه توصیه‌ای است که در بخش **State lifespans** آمده است: `retain` نباید با objectهایی استفاده شود که طول عمرشان با طول عمری که `retain` ارائه می‌دهد هماهنگ نیست.

از آنجا که objectهای remembered طول عمر کوتاه‌تری نسبت به objectهای retained دارند، نباید یک object remembered را retain کنید. به‌جای آن، بهتر است object را از همان محل ایجاد، retain کنید نه اینکه ابتدا آن را remember کرده و بعد retain کنید.
