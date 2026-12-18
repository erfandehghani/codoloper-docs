---
title: "طول عمر State در Compose"
section: "معماری رابط کاربری"
document: "Jetpack Compose"
order: 7
---

# طول عمر State در Compose

در Jetpack Compose، توابع Composable اغلب با استفاده از تابع `remember`، State را نگه می‌دارند. مقدارهایی که remember می‌شوند می‌توانند در Recompositionها دوباره استفاده شوند؛ همان‌طور که در بخش **State and Jetpack Compose** توضیح داده شد.

با اینکه `remember` ابزاری برای حفظ مقدارها در Recompositionها است، State اغلب باید بیشتر از طول عمر یک Composition زنده بماند. این صفحه تفاوت بین APIهای `remember`، `retain`، `rememberSaveable` و `rememberSerializable` را توضیح می‌دهد، اینکه چه زمانی باید هرکدام را انتخاب کنید، و بهترین روش‌ها برای مدیریت مقدارهای remembered و retained در Compose چیست.

## انتخاب طول عمر درست

در Compose چند تابع وجود دارد که می‌توانید برای حفظ State در Compositionها و فراتر از آن استفاده کنید: `remember`، `retain`، `rememberSaveable` و `rememberSerializable`.

این توابع از نظر طول عمر و معنا با هم تفاوت دارند و هرکدام برای ذخیره نوع خاصی از State مناسب هستند. تفاوت‌ها در جدول زیر خلاصه شده‌اند:

| ویژگی | remember | retain | rememberSaveable / rememberSerializable |
| --- | --- | --- | --- |
| مقدارها در Recompositionها باقی می‌مانند؟ | ✅ | ✅ | ✅ |
| مقدارها در بازسازی Activity باقی می‌مانند؟ | ❌ | ✅ | ✅ |
| همان instance دقیق با `===` همیشه برگردانده می‌شود؟ | ✅ | ✅ | ❌ |
| یک object معادل با `==` برگردانده می‌شود، احتمالاً به‌صورت یک کپی deserialize شده؟ | ❌ | ❌ | ✅ |
| مقدارها در Process death باقی می‌مانند؟ | ❌ | ❌ | ✅ |
| نوع داده‌های پشتیبانی‌شده | همه | نباید به objectهایی اشاره کند که اگر Activity نابود شود باعث memory leak می‌شوند | باید Serializable باشد؛ یا با Saver سفارشی یا با `kotlinx.serialization` |
| موارد استفاده | objectهایی که به Composition محدود هستند، objectهای پیکربندی برای Composableها، Stateهایی که بدون از دست رفتن کیفیت UI قابل بازسازی هستند | Cacheها، objectهای طولانی‌عمر یا manager objectها | ورودی کاربر، Stateهایی که اپلیکیشن نمی‌تواند دوباره بسازد، مانند ورودی TextField، وضعیت Scroll، Toggleها و غیره |

## remember

`remember` رایج‌ترین روش برای ذخیره State در Compose است. وقتی `remember` برای اولین بار فراخوانی می‌شود، محاسبه داده‌شده اجرا و remember می‌شود؛ یعنی توسط Compose ذخیره می‌شود تا در آینده توسط همان Composable دوباره استفاده شود.

وقتی یک Composable دوباره Recomposition می‌شود، کد آن دوباره اجرا می‌شود، اما هر فراخوانی `remember` به‌جای اجرای دوباره محاسبه، مقدار خود را از Composition قبلی برمی‌گرداند.

هر instance از یک تابع Composable مجموعه مخصوص خودش از مقدارهای remembered را دارد. به این موضوع **positional memoization** گفته می‌شود. وقتی مقدارهای remembered برای استفاده در Recompositionها memoize می‌شوند، به موقعیت خود در سلسله‌مراتب Composition وابسته هستند. اگر یک Composable در مکان‌های مختلف استفاده شود، هر instance در سلسله‌مراتب Composition مجموعه مخصوص خودش از مقدارهای remembered را دارد.

وقتی یک مقدار remembered دیگر استفاده نشود، فراموش می‌شود و رکورد آن حذف می‌شود. مقدارهای remembered زمانی فراموش می‌شوند که از سلسله‌مراتب Composition حذف شوند؛ از جمله وقتی یک مقدار حذف و دوباره اضافه شود تا بدون استفاده از Composable به نام `key` یا `MovableContent` به مکان دیگری منتقل شود، یا وقتی با پارامترهای key متفاوت فراخوانی شود.

در بین گزینه‌های موجود، `remember` کوتاه‌ترین طول عمر را دارد و زودتر از چهار تابع memoization معرفی‌شده در این صفحه، مقدارها را فراموش می‌کند. بنابراین برای موارد زیر مناسب‌تر است:

-   ساخت objectهای State داخلی، مانند موقعیت Scroll یا Animation state
-   جلوگیری از ساخت دوباره objectهای پرهزینه در هر Recomposition

با این حال، باید از موارد زیر خودداری کنید:

-   ذخیره هر نوع ورودی کاربر با `remember`، چون objectهای remembered در تغییرات Configuration مربوط به Activity و همچنین Process death توسط سیستم فراموش می‌شوند.

## rememberSaveable و rememberSerializable

`rememberSaveable` و `rememberSerializable` روی `remember` ساخته شده‌اند. این دو، طولانی‌ترین طول عمر را بین توابع memoization مطرح‌شده در این راهنما دارند. علاوه بر اینکه objectها را به‌صورت positional در Recompositionها memoize می‌کنند، می‌توانند مقدارها را ذخیره کنند تا در بازسازی Activity نیز بازیابی شوند؛ از جمله در تغییرات Configuration و Process death، یعنی زمانی که سیستم Process اپلیکیشن شما را هنگام قرار داشتن در پس‌زمینه می‌بندد، معمولاً برای آزاد کردن حافظه برای اپلیکیشن‌های foreground یا اگر کاربر هنگام اجرای اپلیکیشن مجوزهای آن را لغو کند.

`rememberSerializable` مانند `rememberSaveable` کار می‌کند، اما به‌صورت خودکار از حفظ نوع‌های پیچیده‌ای که با کتابخانه `kotlinx.serialization` قابل Serializable هستند پشتیبانی می‌کند. اگر نوع شما با `@Serializable` مشخص شده یا می‌تواند مشخص شود، از `rememberSerializable` استفاده کنید؛ در غیر این صورت از `rememberSaveable` استفاده کنید.

این موضوع باعث می‌شود هر دو API یعنی `rememberSaveable` و `rememberSerializable` گزینه‌های بسیار مناسبی برای ذخیره State مرتبط با ورودی کاربر باشند؛ از جمله ورودی TextField، موقعیت Scroll، وضعیت Toggleها و غیره. باید این Stateها را ذخیره کنید تا کاربر هرگز جای خود را از دست ندهد.

به‌طور کلی، باید از `rememberSaveable` یا `rememberSerializable` برای memoize کردن هر Stateای استفاده کنید که اپلیکیشن شما نمی‌تواند آن را از یک منبع داده پایدار دیگر، مانند پایگاه داده، بازیابی کند.

توجه داشته باشید که `rememberSaveable` و `rememberSerializable` مقدارهای memoize شده را با serialize کردن آن‌ها داخل یک `Bundle` ذخیره می‌کنند. این موضوع دو نتیجه دارد:

-   مقدارهایی که memoize می‌کنید باید با یک یا چند نوع داده زیر قابل نمایش باشند: نوع‌های primitive مانند `Int`، `Long`، `Float` و `Double`، نوع `String`، یا آرایه‌هایی از این نوع‌ها.
-   وقتی یک مقدار ذخیره‌شده بازیابی می‌شود، یک instance جدید خواهد بود که از نظر `==` برابر است، اما همان reference قبلی با `===` نیست.

برای ذخیره نوع‌های داده پیچیده‌تر بدون استفاده از `kotlinx.serialization`، می‌توانید یک `Saver` سفارشی پیاده‌سازی کنید تا object شما را به نوع‌های پشتیبانی‌شده serialize و deserialize کند.

توجه کنید که Compose نوع‌های رایج مانند `State`، `List`، `Map`، `Set` و غیره را به‌صورت پیش‌فرض می‌شناسد و به‌طور خودکار آن‌ها را از طرف شما به نوع‌های پشتیبانی‌شده تبدیل می‌کند.

مثال زیر یک `Saver` برای کلاس `Size` است. این Saver با استفاده از `listSaver` همه propertyهای کلاس `Size` را داخل یک لیست قرار می‌دهد.

```kotlin
data class Size(val x: Int, val y: Int) {
    object Saver : androidx.compose.runtime.saveable.Saver<Size, Any> by listSaver(
        save = { listOf(it.x, it.y) },
        restore = { Size(it[0], it[1]) }
    )
}

@Composable
fun rememberSize(x: Int, y: Int) {
    rememberSaveable(x, y, saver = Size.Saver) {
        Size(x, y)
    }
}
```

## retain

API به نام `retain` از نظر مدت زمانی که مقدارهای خود را memoize می‌کند، بین `remember` و `rememberSaveable` / `rememberSerializable` قرار می‌گیرد. نام آن متفاوت است چون مقدارهای retained چرخه عمر متفاوتی نسبت به مقدارهای remembered دارند.

وقتی یک مقدار retain می‌شود، هم به‌صورت positional memoize می‌شود و هم در یک ساختار داده ثانویه ذخیره می‌شود که طول عمر جداگانه‌ای دارد و به طول عمر اپلیکیشن متصل است. یک مقدار retained می‌تواند بدون serialize شدن، از تغییرات Configuration عبور کند، اما نمی‌تواند در Process death باقی بماند. اگر پس از بازسازی سلسله‌مراتب Composition، یک مقدار استفاده نشود، مقدار retained بازنشسته می‌شود؛ این معادل فراموش شدن در `retain` است.

در ازای این چرخه عمر کوتاه‌تر نسبت به `rememberSaveable`، تابع `retain` می‌تواند مقدارهایی را حفظ کند که قابل serialize نیستند؛ مانند lambda expressionها، Flowها و objectهای بزرگ مانند Bitmapها. برای مثال، می‌توانید از `retain` برای مدیریت یک media player مانند ExoPlayer استفاده کنید تا هنگام تغییر Configuration، پخش رسانه قطع نشود.

```kotlin
@Composable
fun MediaPlayer() {
    // برای جلوگیری از memory leak از application context استفاده کنید
    val applicationContext = LocalContext.current.applicationContext
    val exoPlayer = retain { ExoPlayer.Builder(applicationContext).apply { /* ... */ }.build() }
    // ...
}
```

**احتیاط:**  
`retain` نباید با objectهایی استفاده شود که طول عمرشان کوتاه‌تر از طول عمری است که `retain` فراهم می‌کند، چون این کار می‌تواند باعث memory leak شود. این موضوع درباره key inputهای `retain` نیز صدق می‌کند، چون تا زمانی که مقدار retained حفظ شده باشد، آن‌ها نیز reference می‌شوند.

از retain کردن objectهایی که خارج از کنترل شما ساخته و مدیریت می‌شوند خودداری کنید؛ از جمله `Activity`، `View`، `Fragment`، `ViewModel`، `Context`، `Lifecycle` و هر objectای که به یکی از این نوع‌ها اشاره کند. به‌طور کلی، اگر objectای را در ViewModel ذخیره نمی‌کنید، نباید آن را retain هم بکنید.

برای مشخص کردن اینکه یک کلاس در کد شما نباید retain شود، می‌توانید آن را با `@DoNotRetain` علامت‌گذاری کنید.

**نکته:**  
API به نام `retain` از artifact زیر در دسترس است:

`androidx.compose.runtime:runtime-retain`

این API از Compose نسخه `1.10` شروع می‌شود. پشتیبانی از retain کردن مقدارها در تغییرات Configuration در artifact زیر ارائه شده است:

`androidx.compose.ui:ui:1.10.0`

همچنین در حال اضافه کردن پشتیبانی `retain` به `androidx.navigation` و `androidx.navigation3` هستند که در نسخه‌های آینده این کتابخانه‌ها در دسترس خواهد بود.

## retain در برابر ViewModel

در هسته اصلی، `retain` و `ViewModel` هر دو در رایج‌ترین کاربردشان عملکرد مشابهی دارند: حفظ instanceهای object در تغییرات Configuration. انتخاب بین `retain` و `ViewModel` به نوع مقداری بستگی دارد که می‌خواهید حفظ کنید، اینکه باید در چه محدوده‌ای Scope شود، و اینکه آیا به قابلیت‌های اضافی نیاز دارید یا نه.

ViewModelها objectهایی هستند که معمولاً ارتباط بین UI اپلیکیشن و لایه‌های Data را کپسوله می‌کنند. آن‌ها به شما اجازه می‌دهند منطق را از توابع Composable خارج کنید، که این کار Testability را بهتر می‌کند.

ViewModelها به‌عنوان singleton داخل یک `ViewModelStore` مدیریت می‌شوند و طول عمر متفاوتی نسبت به مقدارهای retained دارند. در حالی که یک ViewModel تا زمانی که `ViewModelStore` آن نابود شود فعال می‌ماند، مقدارهای retained زمانی بازنشسته می‌شوند که محتوا به‌صورت دائمی از Composition حذف شود. برای مثال، در یک تغییر Configuration، یک مقدار retained زمانی بازنشسته می‌شود که سلسله‌مراتب UI دوباره ساخته شود و مقدار retained پس از بازسازی Composition مصرف نشده باشد.

ViewModel همچنین به‌صورت پیش‌فرض یکپارچه‌سازی‌هایی برای Dependency Injection با Dagger و Hilt، یکپارچه‌سازی با SavedState، و پشتیبانی داخلی از Coroutine برای اجرای کارهای پس‌زمینه دارد. این موضوع ViewModel را به مکانی مناسب برای اجرای کارهای پس‌زمینه و درخواست‌های شبکه، تعامل با منابع داده دیگر در پروژه، و در صورت نیاز ثبت و حفظ UI Stateهای بسیار مهم تبدیل می‌کند؛ Stateهایی که باید هم در تغییرات Configuration داخل ViewModel باقی بمانند و هم در Process death حفظ شوند.

`retain` برای objectهایی مناسب‌تر است که به instanceهای مشخص Composable محدود هستند و نیاز به استفاده مجدد یا اشتراک‌گذاری بین Composableهای هم‌سطح ندارند. در حالی که ViewModel مکان مناسبی برای ذخیره UI State و اجرای کارهای پس‌زمینه است، `retain` گزینه خوبی برای ذخیره objectهای مربوط به زیرساخت UI است؛ مانند Cacheها، Impression tracking و Analytics، وابستگی‌ها به `AndroidView`ها، و سایر objectهایی که با Android OS تعامل دارند یا کتابخانه‌های third-party مانند پرداخت یا تبلیغات را مدیریت می‌کنند.

برای کاربران پیشرفته‌ای که الگوهای معماری سفارشی خارج از توصیه‌های Modern Android app architecture طراحی می‌کنند، `retain` می‌تواند برای ساخت یک API داخلی شبیه ViewModel نیز استفاده شود. با اینکه پشتیبانی از coroutine و saved-state به‌صورت پیش‌فرض ارائه نمی‌شود، `retain` می‌تواند به‌عنوان بلوک سازنده چرخه عمر چنین componentهای شبیه ViewModel استفاده شود و این قابلیت‌ها روی آن ساخته شوند. جزئیات طراحی چنین componentای خارج از محدوده این راهنما است.

## مقایسه retain و ViewModel

| ویژگی | retain | ViewModel |
| --- | --- | --- |
| Scoping | مقدارهای مشترک وجود ندارند؛ هر مقدار در یک نقطه مشخص از سلسله‌مراتب Composition retain و به همان نقطه وابسته می‌شود. retain کردن همان نوع در مکان دیگر همیشه روی یک instance جدید عمل می‌کند. | ViewModelها داخل یک `ViewModelStore` به‌صورت singleton هستند. |
| Destruction | هنگام خروج دائمی از سلسله‌مراتب Composition | وقتی `ViewModelStore` پاک یا نابود شود |
| قابلیت‌های اضافی | می‌تواند callback دریافت کند که object داخل سلسله‌مراتب Composition هست یا نه | دارای `coroutineScope` داخلی، پشتیبانی از `SavedStateHandle`، و امکان inject شدن با Hilt |
| مالک | `RetainedValuesStore` | `ViewModelStore` |
| موارد استفاده | حفظ مقدارهای مخصوص UI که محلی و مربوط به instanceهای جداگانه Composable هستند؛ Impression tracking، احتمالاً از طریق `RetainedEffect`؛ بلوک سازنده برای تعریف component معماری سفارشی شبیه ViewModel | خارج کردن تعاملات بین UI و لایه‌های Data به یک کلاس جداگانه، هم برای سازمان‌دهی کد و هم برای تست؛ تبدیل Flowها به State object و فراخوانی suspend functionهایی که نباید با تغییر Configuration قطع شوند؛ اشتراک‌گذاری Stateها در بخش‌های بزرگ UI مانند کل صفحه‌ها؛ Interoperability با View |

## ترکیب retain با rememberSaveable یا rememberSerializable

گاهی یک object نیاز دارد طول عمر ترکیبی از retained و `rememberSaveable` یا `rememberSerializable` داشته باشد. این می‌تواند نشانه‌ای باشد که object شما بهتر است ViewModel باشد؛ چون ViewModel می‌تواند از saved state پشتیبانی کند، همان‌طور که در راهنمای Saved State module for ViewModel توضیح داده شده است.

استفاده هم‌زمان از `retain` و `rememberSaveable` یا `rememberSerializable` ممکن است. ترکیب درست این دو چرخه عمر پیچیدگی قابل توجهی اضافه می‌کند. توصیه می‌شود این الگو فقط به‌عنوان بخشی از الگوهای معماری پیشرفته و سفارشی استفاده شود و فقط زمانی که همه شرایط زیر درست هستند:

-   شما objectای تعریف می‌کنید که ترکیبی از مقدارهایی دارد که باید retain یا save شوند؛ برای مثال objectای که هم ورودی کاربر را دنبال می‌کند و هم یک in-memory cache دارد که نمی‌توان آن را روی disk نوشت.
-   State شما به یک Composable محدود است و برای scoping یا طول عمر singleton مربوط به ViewModel مناسب نیست.

وقتی همه این موارد درست باشند، توصیه می‌شود کلاس خود را به سه بخش تقسیم کنید: داده‌های saved، داده‌های retained، و یک object واسط یا mediator که خودش State ندارد و برای به‌روزرسانی State، کار را به objectهای retained و saved واگذار می‌کند.

این الگو شکل زیر را دارد:

```kotlin
@Composable
fun rememberAndRetain(): CombinedRememberRetained {
    val saveData = rememberSerializable(serializer = serializer<ExtractedSaveData>()) {
        ExtractedSaveData()
    }
    val retainData = retain { ExtractedRetainData() }
    return remember(saveData, retainData) {
        CombinedRememberRetained(saveData, retainData)
    }
}

@Serializable
data class ExtractedSaveData(
    // همه مقدارهایی که باید در Process death باقی بمانند باید توسط این کلاس مدیریت شوند.
    var savedData: AnotherSerializableType = defaultValue()
)

class ExtractedRetainData {
    // همه مقدارهایی که باید retain شوند باید در این کلاس قرار بگیرند.
    // امکان مدیریت CoroutineScope با استفاده از RetainObserver وجود دارد.
    // برای جزئیات، نمونه کامل را ببینید.
    var retainedData = Any()
}

class CombinedRememberRetained(
    private val saveData: ExtractedSaveData,
    private val retainData: ExtractedRetainData,
) {
    fun doAction() {
        // در صورت نیاز Stateهای retained و saved را تغییر دهید.
    }
}
```

با جدا کردن State بر اساس طول عمر، جداسازی مسئولیت‌ها و محل ذخیره‌سازی کاملاً صریح می‌شود. عمدی است که داده saved نمی‌تواند توسط داده retained تغییر داده شود، چون این کار از سناریویی جلوگیری می‌کند که در آن تلاش می‌شود داده saved زمانی به‌روزرسانی شود که Bundle مربوط به `savedInstanceState` قبلاً گرفته شده و دیگر قابل به‌روزرسانی نیست.

این روش همچنین اجازه می‌دهد سناریوهای بازسازی را با تست کردن constructorها آزمایش کنید، بدون اینکه لازم باشد وارد Compose شوید یا بازسازی Activity را شبیه‌سازی کنید.

برای مشاهده نمونه کامل پیاده‌سازی این الگو، فایل `RetainAndSaveSample.kt` را ببینید.

**نکته:**  
objectای را که با `remember`، `rememberSaveable` یا `rememberSerializable` ساخته شده، retain نکنید. Retain کردن و remember کردن همان object یک anti-pattern است و دو توصیه کلی‌تر را نقض می‌کند:

-   objectای را retain نکنید که طول عمر کوتاه‌تری از `retain` دارد.
-   یک object را دوبار remember نکنید.

Retain کردن objectای که قبلاً remember شده، آن object را به‌درستی retain و save نمی‌کند، می‌تواند باعث شود object callbackهای تکراری دریافت کند و به bugهای غیرمنتظره منجر شود.

## Positional memoization و Layoutهای Adaptive

اپلیکیشن‌های اندروید می‌توانند از form factorهای زیادی پشتیبانی کنند، از جمله گوشی‌ها، دستگاه‌های تاشو، تبلت‌ها و دسکتاپ‌ها. اپلیکیشن‌ها اغلب باید با استفاده از Layoutهای Adaptive بین این form factorها جابه‌جا شوند. برای مثال، اپلیکیشنی که روی تبلت اجرا می‌شود ممکن است بتواند نمای دو ستونه list-detail را نمایش دهد، اما روی صفحه کوچک‌تر گوشی بین صفحه list و detail جابه‌جا شود.

چون مقدارهای remembered و retained به‌صورت positional memoize می‌شوند، فقط زمانی دوباره استفاده می‌شوند که در همان نقطه از سلسله‌مراتب Composition ظاهر شوند. وقتی Layoutهای شما با form factorهای مختلف سازگار می‌شوند، ممکن است ساختار سلسله‌مراتب Composition را تغییر دهند و باعث شوند مقدارها فراموش شوند.

برای componentهای آماده مانند `ListDetailPaneScaffold` و `NavDisplay` از Jetpack Navigation 3، این موضوع مشکلی ایجاد نمی‌کند و State شما در طول تغییرات Layout حفظ می‌شود. برای componentهای سفارشی که با form factorها سازگار می‌شوند، مطمئن شوید State تحت تأثیر تغییر Layout قرار نمی‌گیرد؛ با انجام یکی از کارهای زیر:

-   اطمینان حاصل کنید Composableهای دارای State همیشه در همان مکان از سلسله‌مراتب Composition فراخوانی می‌شوند. Layoutهای Adaptive را با تغییر منطق Layout پیاده‌سازی کنید، نه با جابه‌جا کردن objectها در سلسله‌مراتب Composition.
-   از `MovableContent` استفاده کنید تا Composableهای دارای State را به‌درستی جابه‌جا کنید. Instanceهای `MovableContent` می‌توانند مقدارهای remembered و retained را از مکان قدیمی به مکان جدید منتقل کنند.

## Remember factory functionها

با اینکه UIهای Compose از توابع Composable ساخته می‌شوند، objectهای زیادی در ساخت و سازمان‌دهی یک Composition نقش دارند. رایج‌ترین مثال این موضوع objectهای پیچیده Composable هستند که State خودشان را تعریف می‌کنند؛ مانند `LazyList` که یک `LazyListState` می‌گیرد.

هنگام تعریف objectهایی که روی Compose تمرکز دارند، توصیه می‌شود یک تابع `remember` ایجاد کنید تا رفتار مورد نظر برای remembering را مشخص کند؛ از جمله طول عمر و key inputها. این کار به مصرف‌کنندگان State شما اجازه می‌دهد با اطمینان instanceهایی در سلسله‌مراتب Composition بسازند که همان‌طور که انتظار می‌رود باقی بمانند و در زمان مناسب invalid شوند.

هنگام تعریف یک composable factory function، این دستورالعمل‌ها را دنبال کنید:

-   نام تابع را با `remember` شروع کنید. در صورت تمایل، اگر پیاده‌سازی تابع به retained بودن object وابسته است و API هرگز قرار نیست به نوع دیگری از remember تکیه کند، از پیشوند `retain` استفاده کنید.
-   اگر State persistence انتخاب شده و امکان نوشتن یک `Saver` درست وجود دارد، از `rememberSaveable` یا `rememberSerializable` استفاده کنید.
-   از side-effectها یا مقداردهی اولیه بر اساس `CompositionLocal`هایی که ممکن است به محل استفاده مربوط نباشند خودداری کنید. به یاد داشته باشید جایی که State شما ساخته می‌شود، ممکن است همان جایی نباشد که مصرف می‌شود.
-   ```kotlin
    @Composable
    fun rememberImageState(
        imageUri: String,
        initialZoom: Float = 1f,
        initialPanX: Int = 0,
        initialPanY: Int = 0
    ): ImageState {
        return rememberSaveable(imageUri, saver = ImageState.Saver) {
            ImageState(
                imageUri, initialZoom, initialPanX, initialPanY
            )
        }
    }
    
    data class ImageState(
        val imageUri: String,
        val zoom: Float,
        val panX: Int,
        val panY: Int
    ) {
        object Saver : androidx.compose.runtime.saveable.Saver<ImageState, Any> by listSaver(
            save = { listOf(it.imageUri, it.zoom, it.panX, it.panY) },
            restore = { ImageState(it[0] as String, it[1] as Float, it[2] as Int, it[3] as Int) }
        )
    }
    ```
    
-   **نکته:**  
    توصیه می‌شود علاوه بر constructorهای استاندارد و factory functionهای غیر Composable، برای یک نوع داده، remember factory function نیز تعریف کنید.
    
    اجازه دادن به ایجاد instanceها خارج از Composition مزایای زیادی برای مصرف‌کنندگان کلاس شما دارد، از جمله تست آسان‌تر، انعطاف‌پذیری بیشتر در معماری اپلیکیشن، و امکان سفارشی‌سازی رفتار پیش‌فرض.
    
    بررسی کنید که مصرف‌کنندگان State شما، بدون توجه به اینکه object از کجا ساخته شده است، به‌درستی کار می‌کنند.
