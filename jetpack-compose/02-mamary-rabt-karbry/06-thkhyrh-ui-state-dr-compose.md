---
title: "ذخیره UI State در Compose"
section: "معماری رابط کاربری"
document: "Jetpack Compose"
order: 6
---

# ذخیره UI State در Compose

بسته به اینکه State شما به کجا Hoist شده و چه منطقی مورد نیاز است، می‌توانید از APIهای مختلفی برای ذخیره و بازیابی UI State استفاده کنید. هر اپلیکیشن معمولاً ترکیبی از APIها را به کار می‌گیرد تا به بهترین نتیجه برسد.

**نکته:** برای اطلاعات بیشتر درباره اینکه State را بر اساس منطق مورد استفاده کجا Hoist کنید، مستندات **Where to hoist state** را ببینید.

هر اپلیکیشن اندروید ممکن است به دلیل بازسازی Activity یا Process، UI State خود را از دست بدهد. این از دست رفتن State می‌تواند به دلیل رویدادهای زیر اتفاق بیفتد:

**Configuration changes:**  
Activity نابود و دوباره ساخته می‌شود، مگر اینکه تغییر Configuration به‌صورت دستی مدیریت شده باشد.

**System-initiated process death:**  
اپلیکیشن در پس‌زمینه است و دستگاه برای آزاد کردن منابع، مانند حافظه، Process آن را می‌بندد تا منابع برای Processهای دیگر استفاده شوند.

**نکته:**  
System-initiated process death با user-initiated process death متفاوت است. در user-initiated process death، کاربر به‌صورت مستقیم Activity را می‌بندد. در این حالت، از دست رفتن State موقت معمولاً قابل قبول است؛ برای مثال از دست رفتن State مربوط به Animation یا محتوای یک TextField هنگام پر کردن یک فرم.

حفظ State پس از این رویدادها برای ایجاد تجربه کاربری خوب ضروری است. انتخاب اینکه کدام State باید ذخیره شود، به جریان‌های کاربری خاص اپلیکیشن شما بستگی دارد. به‌عنوان بهترین روش، حداقل باید ورودی کاربر و Stateهای مربوط به Navigation را حفظ کنید. نمونه‌هایی از این موارد شامل موقعیت اسکرول یک لیست، شناسه آیتمی که کاربر می‌خواهد جزئیات بیشتری از آن ببیند، انتخاب در حال انجام تنظیمات کاربر، یا ورودی‌های داخل TextFieldها است.

این صفحه APIهای موجود برای ذخیره UI State را بر اساس محل Hoist شدن State و منطقی که به آن نیاز دارد خلاصه می‌کند.

## UI Logic

اگر State شما در UI Hoist شده باشد، یعنی داخل توابع Composable یا کلاس‌های State holder ساده‌ای که به Composition محدود هستند، می‌توانید از `rememberSaveable` استفاده کنید تا State در بازسازی Activity و Process حفظ شود.

در قطعه‌کد زیر، از `rememberSaveable` برای ذخیره یک UI element state ساده از نوع Boolean استفاده شده است:

```kotlin
@Composable
fun ChatBubble(
    message: Message
) {
    var showDetails by rememberSaveable { mutableStateOf(false) }

    ClickableText(
        text = AnnotatedString(message.content),
        onClick = { showDetails = !showDetails }
    )

    if (showDetails) {
        Text(message.timestamp)
    }
}
```

`showDetails` یک متغیر Boolean است که مشخص می‌کند حباب چت بسته است یا باز.

**مهم:**  
معمولاً داده‌ای که در saved instance state ذخیره می‌شود، State موقتی است که به ورودی کاربر یا Navigation وابسته است. نمونه‌هایی از این موارد شامل موقعیت اسکرول یک لیست، شناسه آیتمی که کاربر می‌خواهد جزئیات بیشتری از آن ببیند، انتخاب در حال انجام تنظیمات کاربر، یا ورودی‌های داخل TextFieldها است.

`rememberSaveable`، UI element state را از طریق مکانیزم saved instance state داخل یک `Bundle` ذخیره می‌کند.

این API می‌تواند نوع‌های primitive را به‌صورت خودکار در Bundle ذخیره کند. اگر State شما در نوعی نگهداری می‌شود که primitive نیست، مانند یک data class، می‌توانید از روش‌های مختلف ذخیره‌سازی استفاده کنید؛ مانند annotation به نام `Parcelize`، APIهای Compose مثل `listSaver` و `mapSaver`، یا پیاده‌سازی یک کلاس saver سفارشی که از کلاس `Saver` مربوط به Compose runtime گسترش پیدا می‌کند. برای یادگیری بیشتر درباره این روش‌ها، مستندات **Ways to store state** را ببینید.

در قطعه‌کد زیر، API مربوط به Compose به نام `rememberLazyListState`، مقدار `LazyListState` را ذخیره می‌کند. این State شامل وضعیت اسکرول یک `LazyColumn` یا `LazyRow` است و با استفاده از `rememberSaveable` ذخیره می‌شود. این API از `LazyListState.Saver` استفاده می‌کند؛ یک saver سفارشی که می‌تواند وضعیت اسکرول را ذخیره و بازیابی کند. پس از بازسازی Activity یا Process، برای مثال پس از تغییر Configuration مانند چرخاندن دستگاه، وضعیت اسکرول حفظ می‌شود.

```kotlin
@Composable
fun rememberLazyListState(
    initialFirstVisibleItemIndex: Int = 0,
    initialFirstVisibleItemScrollOffset: Int = 0
): LazyListState {
    return rememberSaveable(saver = LazyListState.Saver) {
        LazyListState(
            initialFirstVisibleItemIndex, initialFirstVisibleItemScrollOffset
        )
    }
}
```

## بهترین روش

`rememberSaveable` برای ذخیره UI State از یک `Bundle` استفاده می‌کند. این Bundle با APIهای دیگری که در آن می‌نویسند، مانند فراخوانی‌های `onSaveInstanceState()` در Activity، مشترک است. با این حال، اندازه این Bundle محدود است و ذخیره اشیای بزرگ می‌تواند در زمان اجرا باعث Exceptionهایی مانند `TransactionTooLarge` شود. این موضوع به‌خصوص در اپلیکیشن‌های Single Activity مشکل‌ساز است، چون همان Bundle در سراسر اپلیکیشن استفاده می‌شود.

برای جلوگیری از این نوع Crash، نباید اشیای پیچیده بزرگ یا لیست‌هایی از اشیا را در Bundle ذخیره کنید.

در عوض، حداقل State لازم را ذخیره کنید، مانند IDها یا Keyها، و از آن‌ها برای واگذاری بازیابی UI State پیچیده‌تر به مکانیزم‌های دیگر، مانند Persistent Storage، استفاده کنید.

**نکته:**  
در بعضی موارد، ممکن است ذخیره نکردن State همه عناصر UI قابل قبول باشد. این انتخاب‌های طراحی به مورد استفاده خاص اپلیکیشن شما و انتظاری که کاربران از رفتار آن دارند بستگی دارد.

## بررسی بازیابی State

می‌توانید بررسی کنید که State ذخیره‌شده با `rememberSaveable` در عناصر Compose شما هنگام بازسازی Activity یا Process به‌درستی بازیابی می‌شود یا نه. APIهای خاصی برای انجام این کار وجود دارد، مانند `StateRestorationTester`. برای یادگیری بیشتر، مستندات Testing را بررسی کنید.

## Business Logic

اگر UI element state شما به ViewModel منتقل شده باشد، چون Business logic به آن نیاز دارد، می‌توانید از APIهای ViewModel استفاده کنید.

یکی از مزیت‌های اصلی استفاده از ViewModel در اپلیکیشن اندروید این است که Configuration changeها را به‌صورت رایگان مدیریت می‌کند. وقتی Configuration change رخ می‌دهد و Activity نابود و دوباره ساخته می‌شود، UI Stateای که به ViewModel منتقل شده در حافظه باقی می‌ماند. پس از بازسازی، همان نمونه ViewModel قبلی به نمونه Activity جدید متصل می‌شود.

**نکته:**  
ViewModel، به‌عنوان پیاده‌سازی یک State holder در سطح صفحه، Business logic مورد استفاده برای تولید Screen UI State را مدیریت می‌کند. شما باید UI State را به ViewModel Hoist کنید، نه صرفاً به این دلیل که Configuration changeها را رایگان مدیریت می‌کند، بلکه چون این کار از نظر معماری منطقی است.

با این حال، یک نمونه ViewModel در برابر System-initiated process death باقی نمی‌ماند. برای اینکه UI State در این حالت نیز حفظ شود، از ماژول Saved State برای ViewModel استفاده کنید که شامل API به نام `SavedStateHandle` است.

## بهترین روش

`SavedStateHandle` نیز برای ذخیره UI State از مکانیزم Bundle استفاده می‌کند؛ بنابراین فقط باید از آن برای ذخیره UI element stateهای ساده استفاده کنید.

Screen UI State، که با اعمال Business ruleها و دسترسی به لایه‌های دیگر اپلیکیشن به‌جز UI تولید می‌شود، نباید در `SavedStateHandle` ذخیره شود؛ چون ممکن است پیچیده یا بزرگ باشد. برای ذخیره داده‌های پیچیده یا بزرگ می‌توانید از مکانیزم‌های دیگر، مانند Local Persistent Storage، استفاده کنید. پس از بازسازی Process، صفحه با State موقتی بازیابی‌شده از `SavedStateHandle`، اگر وجود داشته باشد، دوباره ساخته می‌شود و Screen UI State دوباره از لایه Data تولید می‌شود.

**نکته:**  
برای اطلاعات بیشتر درباره روش‌های مختلف ذخیره UI State، مستندات **Save UI states** را ببینید.

## APIهای SavedStateHandle

`SavedStateHandle` چند API مختلف برای ذخیره UI element state دارد که مهم‌ترین آن‌ها عبارت‌اند از:

-   Compose State: `saveable()`
-   StateFlow: `getStateFlow()`

## Compose State

از API به نام `saveable` مربوط به `SavedStateHandle` برای خواندن و نوشتن UI element state به‌صورت `MutableState` استفاده کنید تا با کمترین تنظیمات کدنویسی، در بازسازی Activity و Process حفظ شود.

API به نام `saveable` از نوع‌های primitive به‌صورت پیش‌فرض پشتیبانی می‌کند و درست مانند `rememberSaveable()` یک پارامتر `stateSaver` دریافت می‌کند تا بتوانید saverهای سفارشی استفاده کنید.

در قطعه‌کد زیر، `message` ورودی کاربر را که داخل یک `TextField` تایپ شده ذخیره می‌کند:

```kotlin
class ConversationViewModel(
    savedStateHandle: SavedStateHandle
) : ViewModel() {

    var message by savedStateHandle.saveable(stateSaver = TextFieldValue.Saver) {
        mutableStateOf(TextFieldValue(""))
    }
        private set

    fun update(newMessage: TextFieldValue) {
        message = newMessage
    }

    /*...*/
}

val viewModel = ConversationViewModel(SavedStateHandle())

@Composable
fun UserInput(/*...*/) {
    TextField(
        value = viewModel.message,
        onValueChange = { viewModel.update(it) }
    )
}
```

**احتیاط:**  
API به نام `saveable` آزمایشی است.

## StateFlow

از `getStateFlow()` برای ذخیره UI element state و مصرف آن به‌عنوان یک Flow از `SavedStateHandle` استفاده کنید. `StateFlow` فقط خواندنی است و این API از شما می‌خواهد یک Key مشخص کنید تا بتوانید Flow را جایگزین کنید و مقدار جدیدی emit شود. با Keyای که پیکربندی کرده‌اید، می‌توانید `StateFlow` را دریافت کنید و آخرین مقدار را collect کنید.

در قطعه‌کد زیر، `savedFilterType` یک متغیر `StateFlow` است که نوع فیلتر اعمال‌شده روی لیستی از کانال‌های چت را در یک اپلیکیشن چت ذخیره می‌کند:

```kotlin
private const val CHANNEL_FILTER_SAVED_STATE_KEY = "ChannelFilterKey"

class ChannelViewModel(
    channelsRepository: ChannelsRepository,
    private val savedStateHandle: SavedStateHandle
) : ViewModel() {

    private val savedFilterType: StateFlow<ChannelsFilterType> = savedStateHandle.getStateFlow(
        key = CHANNEL_FILTER_SAVED_STATE_KEY, initialValue = ChannelsFilterType.ALL_CHANNELS
    )

    private val filteredChannels: Flow<List<Channel>> =
        combine(channelsRepository.getAll(), savedFilterType) { channels, type ->
            filter(channels, type)
        }.onStart { emit(emptyList()) }

    fun setFiltering(requestType: ChannelsFilterType) {
        savedStateHandle[CHANNEL_FILTER_SAVED_STATE_KEY] = requestType
    }

    /*...*/
}

enum class ChannelsFilterType {
    ALL_CHANNELS, RECENT_CHANNELS, ARCHIVED_CHANNELS
}
```

هر بار که کاربر یک نوع فیلتر جدید انتخاب می‌کند، `setFiltering` فراخوانی می‌شود. این کار مقدار جدیدی را در `SavedStateHandle` با Key به نام `CHANNEL_FILTER_SAVED_STATE_KEY` ذخیره می‌کند. `savedFilterType` یک Flow است که آخرین مقدار ذخیره‌شده برای آن Key را emit می‌کند. `filteredChannels` به این Flow مشترک می‌شود تا فیلتر کردن کانال‌ها را انجام دهد.

برای اطلاعات بیشتر درباره API به نام `getStateFlow()`، مستندات `SavedStateHandle` را ببینید.

## خلاصه

جدول زیر APIهای معرفی‌شده در این بخش و زمان استفاده از هرکدام برای ذخیره UI State را خلاصه می‌کند:

| ویداد | UI logic | Business logic در ViewModel |
| --- | --- | --- |
| Configuration changes | `rememberSaveable` | خودکار |
| System-initiated process death | `rememberSaveable` | `SavedStateHandle` |

API مورد استفاده به این بستگی دارد که State کجا نگهداری می‌شود و چه منطقی به آن نیاز دارد. برای Stateای که در UI logic استفاده می‌شود، از `rememberSaveable` استفاده کنید. برای Stateای که در Business logic استفاده می‌شود، اگر آن را در ViewModel نگه می‌دارید، با `SavedStateHandle` ذخیره‌اش کنید.

باید از Bundle APIها، یعنی `rememberSaveable` و `SavedStateHandle`، فقط برای ذخیره مقدار کمی از UI State استفاده کنید. این داده باید حداقل مقدار لازم برای بازگرداندن UI به وضعیت قبلی باشد و همراه با مکانیزم‌های ذخیره‌سازی دیگر استفاده شود. برای مثال، اگر ID پروفایلی را که کاربر در حال مشاهده آن بوده در Bundle ذخیره کنید، می‌توانید داده‌های سنگین، مانند جزئیات پروفایل، را از لایه Data دریافت کنید.
