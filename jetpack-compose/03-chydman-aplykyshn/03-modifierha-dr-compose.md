---
title: "Modifierها در Compose"
section: "چیدمان اپلیکیشن"
document: "Jetpack Compose"
order: 3
---

# Modifierها در Compose

Modifierها به شما اجازه می‌دهند یک Composable را تزئین کنید یا قابلیت‌های آن را گسترش دهید. با Modifierها می‌توانید کارهایی مثل موارد زیر انجام دهید:

-   اندازه، Layout، رفتار و ظاهر یک Composable را تغییر دهید.
-   اطلاعاتی مثل برچسب‌های Accessibility اضافه کنید.
-   ورودی کاربر را پردازش کنید.
-   تعاملات سطح بالاتر اضافه کنید، مثل قابل کلیک، قابل اسکرول، قابل Drag یا قابل Zoom کردن یک عنصر.

Modifierها objectهای استاندارد Kotlin هستند. برای ساخت یک Modifier، یکی از توابع کلاس `Modifier` را فراخوانی کنید:

```kotlin
@Composable
private fun Greeting(name: String) {
    Column(modifier = Modifier.padding(24.dp)) {
        Text(text = "Hello,")
        Text(text = name)
    }
}
```

می‌توانید این توابع را به‌صورت زنجیره‌ای کنار هم قرار دهید:

```kotlin
@Composable
private fun Greeting(name: String) {
    Column(
        modifier = Modifier
            .padding(24.dp)
            .fillMaxWidth()
    ) {
        Text(text = "Hello,")
        Text(text = name)
    }
}
```

ر کد بالا چند تابع Modifier با هم استفاده شده‌اند:

-   `padding` در اطراف یک عنصر فاصله ایجاد می‌کند.
-   `fillMaxWidth` باعث می‌شود Composable حداکثر عرضی را که Parent در اختیار آن قرار داده پر کند.

بهترین روش این است که تمام Composableهای شما یک پارامتر `modifier` دریافت کنند و آن Modifier را به اولین Childای که UI تولید می‌کند پاس دهند. این کار باعث می‌شود کد شما قابل استفاده مجددتر شود و رفتار آن قابل پیش‌بینی‌تر و طبیعی‌تر باشد.

## ترتیب Modifierها مهم است

ترتیب توابع Modifier اهمیت زیادی دارد. چون هر تابع روی `Modifier`ای که توسط تابع قبلی برگردانده شده تغییر ایجاد می‌کند، ترتیب آن‌ها روی نتیجه نهایی اثر می‌گذارد.

مثال زیر را ببینید:

```kotlin
@Composable
fun ArtistCard(/*...*/) {
    val padding = 16.dp
    Column(
        Modifier
            .clickable(onClick = onClick)
            .padding(padding)
            .fillMaxWidth()
    ) {
        // بقیه پیاده‌سازی
    }
}
```

در کد بالا کل ناحیه، شامل فضای Padding اطراف، قابل کلیک است؛ چون Modifier مربوط به `padding` بعد از `clickable` اعمال شده است.

اگر ترتیب Modifierها برعکس شود، فضایی که توسط `padding` اضافه شده به ورودی کاربر واکنش نشان نمی‌دهد:

```kotlin
@Composable
fun ArtistCard(/*...*/) {
    val padding = 16.dp
    Column(
        Modifier
            .padding(padding)
            .clickable(onClick = onClick)
            .fillMaxWidth()
    ) {
        // بقیه پیاده‌سازی
    }
}
```

**نکته:** ترتیب صریح Modifierها کمک می‌کند راحت‌تر متوجه شوید Modifierهای مختلف چگونه با هم تعامل می‌کنند. این موضوع را با سیستم مبتنی بر View مقایسه کنید؛ جایی که باید Box model را یاد می‌گرفتید و می‌دانستید Margin در بیرون عنصر و Padding در داخل آن اعمال می‌شود و Background نیز بر اساس آن اندازه می‌گرفت.

طراحی Modifier این نوع رفتار را واضح و قابل پیش‌بینی می‌کند و کنترل بیشتری در اختیار شما قرار می‌دهد تا دقیقاً به رفتار مورد نظر برسید. همین موضوع توضیح می‌دهد چرا Modifierای به نام Margin وجود ندارد و فقط `padding` وجود دارد.

## Modifierهای داخلی

Jetpack Compose مجموعه‌ای از Modifierهای آماده در اختیار شما قرار می‌دهد تا بتوانید Composableها را تزئین کنید یا قابلیت‌های آن‌ها را گسترش دهید.

در ادامه چند Modifier رایج برای تنظیم Layout معرفی می‌شوند.

**نکته:** بسیاری از این Modifierها برای کمک به چیدمان دقیق UI طراحی شده‌اند.

## padding و size

به‌صورت پیش‌فرض، Layoutهای Compose خود را بر اساس اندازه Childهایشان تنظیم می‌کنند. با استفاده از Modifier به نام `size` می‌توانید اندازه مشخصی تعیین کنید:

```kotlin
@Composable
fun ArtistCard(/*...*/) {
    Row(
        modifier = Modifier.size(width = 400.dp, height = 100.dp)
    ) {
        Image(/*...*/)
        Column { /*...*/ }
    }
}
```

توجه کنید ممکن است اندازه‌ای که تعیین کرده‌اید رعایت نشود، اگر با Constraintهایی که از Parent دریافت می‌شود سازگار نباشد.

اگر لازم دارید اندازه Composable بدون توجه به Constraintهای ورودی ثابت بماند، از `requiredSize` استفاده کنید:

```kotlin
@Composable
fun ArtistCard(/*...*/) {
    Row(
        modifier = Modifier.size(width = 400.dp, height = 100.dp)
    ) {
        Image(
            /*...*/
            modifier = Modifier.requiredSize(150.dp)
        )
        Column { /*...*/ }
    }
}
```

در این مثال، حتی با اینکه ارتفاع Parent برابر `100.dp` تنظیم شده، ارتفاع `Image` برابر `150.dp` خواهد بود، چون `requiredSize` اولویت دارد.

**نکته:** Layoutها بر اساس Constraint کار می‌کنند و معمولاً Parent این Constraintها را به Childها پاس می‌دهد. Child باید این محدودیت‌ها را رعایت کند، اما گاهی این چیزی نیست که UI نیاز دارد.

برای نادیده گرفتن این رفتار می‌توانید مثلاً `requiredSize` را مستقیماً به Child بدهید تا Constraintهای Parent را Override کند، یا از یک Custom Layout با رفتار متفاوت استفاده کنید.

وقتی Child Constraintهایش را رعایت نکند، سیستم Layout این موضوع را از Parent پنهان می‌کند. Parent مقدار `width` و `height` مربوط به Child را طوری می‌بیند که انگار در محدوده Constraintها قرار گرفته‌اند.

سیستم Layout سپس Child را داخل فضایی که Parent تخصیص داده Center می‌کند، با این فرض که Child Constraintها را رعایت کرده است. توسعه‌دهنده می‌تواند این رفتار Center شدن را با استفاده از `wrapContentSize` تغییر دهد.

اگر می‌خواهید یک Child تمام ارتفاع مجاز Parent را پر کند، از `fillMaxHeight` استفاده کنید. Compose همچنین `fillMaxSize` و `fillMaxWidth` را فراهم می‌کند:

```kotlin
@Composable
fun ArtistCard(/*...*/) {
    Row(
        modifier = Modifier.size(width = 400.dp, height = 100.dp)
    ) {
        Image(
            /*...*/
            modifier = Modifier.fillMaxHeight()
        )
        Column { /*...*/ }
    }
}
```

برای اضافه کردن Padding در اطراف یک عنصر، از `padding` استفاده کنید.

اگر می‌خواهید فاصله مشخصی از بالای Layout تا Baseline متن ایجاد کنید، از `paddingFromBaseline` استفاده کنید:

```kotlin
@Composable
fun ArtistCard(artist: Artist) {
    Row(/*...*/) {
        Column {
            Text(
                text = artist.name,
                modifier = Modifier.paddingFromBaseline(top = 50.dp)
            )
            Text(artist.lastSeenOnline)
        }
    }
}
```

## Offset

برای جابه‌جا کردن یک Layout نسبت به موقعیت اصلی خودش، Modifier به نام `offset` را اضافه کنید و Offset را در محورهای `x` و `y` تعیین کنید.

Offset می‌تواند مثبت یا منفی باشد. تفاوت `padding` و `offset` این است که اضافه کردن `offset` به یک Composable اندازه‌گیری آن را تغییر نمی‌دهد:

```kotlin
@Composable
fun ArtistCard(artist: Artist) {
    Row(/*...*/) {
        Column {
            Text(artist.name)
            Text(
                text = artist.lastSeenOnline,
                modifier = Modifier.offset(x = 4.dp)
            )
        }
    }
}
```

Modifier مربوط به `offset` به‌صورت افقی بر اساس جهت Layout اعمال می‌شود.

در Context چپ به راست، Offset مثبت عنصر را به سمت راست می‌برد، اما در Context راست به چپ، آن را به سمت چپ می‌برد.

اگر می‌خواهید Offset بدون توجه به جهت Layout اعمال شود، از `absoluteOffset` استفاده کنید. در این حالت مقدار Offset مثبت همیشه عنصر را به سمت راست حرکت می‌دهد.

Modifier مربوط به `offset` دو Overload دارد:

-   `offset` که Offsetها را به‌عنوان پارامتر دریافت می‌کند.
-   `offset` که یک lambda دریافت می‌کند.

## Scope Safety در Compose

در Compose بعضی Modifierها فقط زمانی قابل استفاده هستند که روی Childهای Composableهای خاص اعمال شوند. Compose این موضوع را با Custom Scopeها کنترل می‌کند.

برای مثال، اگر بخواهید یک Child به اندازه Parent از نوع `Box` باشد بدون اینکه اندازه خود `Box` را تغییر دهد، از `matchParentSize` استفاده کنید.

`matchParentSize` فقط در `BoxScope` در دسترس است. بنابراین فقط می‌تواند روی Childای استفاده شود که داخل یک `Box` قرار دارد.

Scope Safety از اضافه کردن Modifierهایی که در Composable یا Scope مورد نظر کار نمی‌کنند جلوگیری می‌کند و زمان شما را از آزمون و خطا حفظ می‌کند.

**نکته:** در سیستم Android View، Scope Safety وجود ندارد. توسعه‌دهندگان معمولاً مجبور بودند Layout paramهای مختلف را امتحان کنند تا بفهمند کدام‌یک توسط یک Parent خاص در نظر گرفته می‌شود.

Modifierهای Scoped اطلاعاتی درباره Child به Parent می‌دهند که Parent باید از آن‌ها آگاه باشد. به این‌ها معمولاً **Parent Data Modifier** هم گفته می‌شود.

پیاده‌سازی داخلی آن‌ها با Modifierهای عمومی متفاوت است، اما از نظر نحوه استفاده، این تفاوت اهمیتی ندارد.

## matchParentSize در Box

همان‌طور که گفته شد، اگر بخواهید Child هم‌اندازه Parent از نوع `Box` شود بدون اینکه روی اندازه `Box` اثر بگذارد، از `matchParentSize` استفاده کنید.

توجه داشته باشید `matchParentSize` فقط داخل Scope مربوط به `Box` قابل استفاده است و فقط روی Childهای مستقیم `Box` اعمال می‌شود.

در مثال زیر، `Spacer` اندازه خود را از Parent یعنی `Box` می‌گیرد و `Box` نیز اندازه خود را از بزرگ‌ترین Child، یعنی `ArtistCard`، می‌گیرد:

```kotlin
@Composable
fun MatchParentSizeComposable() {
    Box {
        Spacer(
            Modifier
                .matchParentSize()
                .background(Color.LightGray)
        )
        ArtistCard()
    }
}
```

اگر به‌جای `matchParentSize` از `fillMaxSize` استفاده شود، `Spacer` تمام فضای در دسترس Parent را می‌گیرد و در نتیجه Parent نیز گسترش پیدا می‌کند و تمام فضای در دسترس را پر می‌کند.

## weight در Row و Column

همان‌طور که در بخش Padding و Size دیدید، به‌صورت پیش‌فرض اندازه Composable بر اساس محتوایی که در بر گرفته تعیین می‌شود.

با استفاده از Modifier به نام `weight` می‌توانید اندازه Composable را درون Parent انعطاف‌پذیر کنید.

`weight` فقط در `RowScope` و `ColumnScope` در دسترس است.

فرض کنید یک `Row` شامل دو `Box` باشد. اگر Box اول دو برابر Box دوم Weight داشته باشد، دو برابر عرض Box دوم دریافت می‌کند.

اگر عرض `Row` برابر `210.dp` باشد:

-   Box اول برابر `140.dp`
-   Box دوم برابر `70.dp`

خواهد بود.

```kotlin
@Composable
fun ArtistCard(/*...*/) {
    Row(
        modifier = Modifier.fillMaxWidth()
    ) {
        Image(
            /*...*/
            modifier = Modifier.weight(2f)
        )
        Column(
            modifier = Modifier.weight(1f)
        ) {
            /*...*/
        }
    }
}
```

## استخراج و استفاده مجدد از Modifierها

چند Modifier را می‌توان به‌صورت زنجیره‌ای کنار هم قرار داد تا یک Composable را تزئین یا تقویت کنند.

این زنجیره از طریق Interface به نام `Modifier` ساخته می‌شود که یک لیست مرتب و immutable از `Modifier.Element`های منفرد را نمایش می‌دهد.

هر `Modifier.Element` یک رفتار مشخص را نمایش می‌دهد، مثل:

-   رفتارهای Layout
-   Drawing و Graphics
-   Gestureها
-   Focus
-   Semantics
-   رویدادهای ورودی دستگاه

ترتیب آن‌ها مهم است؛ Modifier elementهایی که زودتر اضافه می‌شوند، زودتر اعمال می‌شوند.

گاهی استفاده مجدد از یک Modifier chain در چند Composable مفید است. می‌توانید آن را داخل یک Variable استخراج کرده و به Scope بالاتری Hoist کنید.

این کار می‌تواند خوانایی و Performance را بهتر کند، چون:

-   هنگام Recomposition، Modifierها دوباره Allocate نمی‌شوند.
-   Modifier chainها ممکن است طولانی و پیچیده باشند، بنابراین استفاده از همان Instance می‌تواند حجم کاری Compose runtime هنگام مقایسه آن‌ها را کاهش دهد.
-   باعث تمیزی، هماهنگی و Maintainability بهتر کد می‌شود.

## بهترین روش‌ها برای استفاده مجدد از Modifierها

Modifier chainهای خودتان را بسازید و آن‌ها را برای استفاده در چند Composable استخراج کنید.

ذخیره یک Modifier کاملاً قابل قبول است، چون Modifierها objectهایی شبیه داده هستند:

```kotlin
val reusableModifier = Modifier
    .fillMaxWidth()
    .background(Color.Red)
    .padding(12.dp)
```

### استخراج Modifier هنگام مشاهده Stateهایی که زیاد تغییر می‌کنند

هنگام مشاهده Stateهایی که مرتب تغییر می‌کنند، مثل Animation state یا `scrollState`، ممکن است Recompositionهای زیادی رخ دهد.

در این حالت Modifierها در هر Recomposition و حتی در هر Frame دوباره Allocate می‌شوند:

```kotlin
@Composable
fun LoadingWheelAnimation() {
    val animatedState = animateFloatAsState(/*...*/)

    LoadingWheel(
        // این Modifier در هر Frame دوباره ساخته و Allocate می‌شود
        modifier = Modifier
            .padding(12.dp)
            .background(Color.Gray),
        animatedState = animatedState
    )
}
```

به‌جای آن، می‌توانید همان Instance مربوط به Modifier را یک بار ایجاد کنید، استخراج کنید و دوباره استفاده کنید:

```kotlin
// Allocation مربوط به Modifier فقط اینجا انجام می‌شود
val reusableModifier = Modifier
    .padding(12.dp)
    .background(Color.Gray)

@Composable
fun LoadingWheelAnimation() {
    val animatedState = animateFloatAsState(/*...*/)

    LoadingWheel(
        // Allocation جدیدی انجام نمی‌شود چون همان Instance استفاده می‌شود
        modifier = reusableModifier,
        animatedState = animatedState
    )
}
```

### استخراج و استفاده مجدد از Modifierهای بدون Scope

Modifierها می‌توانند Unscoped باشند یا به Composable خاصی Scope شده باشند.

در Modifierهای Unscoped می‌توانید آن‌ها را به‌راحتی خارج از هر Composable و به شکل Variable استخراج کنید:

```kotlin
val reusableModifier = Modifier
    .fillMaxWidth()
    .background(Color.Red)
    .padding(12.dp)

@Composable
fun AuthorField() {
    HeaderText(
        // ...
        modifier = reusableModifier
    )
    SubtitleText(
        // ...
        modifier = reusableModifier
    )
}
```

 

این موضوع هنگام استفاده با Lazy Layoutها به‌خصوص مفید است. معمولاً می‌خواهید تعداد زیادی Item از Modifierهای دقیقاً یکسان استفاده کنند:

```kotlin
val reusableItemModifier = Modifier
    .padding(bottom = 12.dp)
    .size(216.dp)
    .clip(CircleShape)

@Composable
private fun AuthorList(authors: List<Author>) {
    LazyColumn {
        items(authors) {
            AsyncImage(
                // ...
                modifier = reusableItemModifier,
            )
        }
    }
}
```

### استخراج و استفاده مجدد از Modifierهای Scoped

هنگام کار با Modifierهایی که به Composableهای خاص Scope شده‌اند، می‌توانید آن‌ها را تا بالاترین سطح ممکن استخراج کرده و در همان Scope دوباره استفاده کنید:

```kotlin
Column(/*...*/) {
    val reusableItemModifier = Modifier
        .padding(bottom = 12.dp)
        // Modifier مربوط به align به ColumnScope نیاز دارد
        .align(Alignment.CenterHorizontally)
        .weight(1f)

    Text1(
        modifier = reusableItemModifier,
        // ...
    )

    Text2(
        modifier = reusableItemModifier
        // ...
    )

    // ...
}
```

 

Modifierهای Scoped استخراج‌شده را فقط باید به Childهای مستقیم همان Scope پاس دهید:

```kotlin
Column(modifier = Modifier.fillMaxWidth()) {
    // Modifier مربوط به Weight به Column Scope محدود است
    val reusableItemModifier = Modifier.weight(1f)

    // اینجا Weight به‌درستی اعمال می‌شود چون Text فرزند مستقیم Column است
    Text1(
        modifier = reusableItemModifier
        // ...
    )

    Box {
        Text2(
            // اینجا Weight هیچ اثری ندارد چون Text فرزند مستقیم Column نیست
            modifier = reusableItemModifier
            // ...
        )
    }
}
```

 

### ادامه زنجیره Modifierهای استخراج‌شده

می‌توانید Modifier chainهای استخراج‌شده را با استفاده از تابع `.then()` ادامه دهید یا Modifier جدیدی به آن‌ها اضافه کنید:

```kotlin
val reusableModifier = Modifier
    .fillMaxWidth()
    .background(Color.Red)
    .padding(12.dp)

// اضافه کردن Modifier جدید به reusableModifier
reusableModifier.clickable { /*...*/ }

// اضافه کردن reusableModifier به Modifier دیگر
otherModifier.then(reusableModifier)
```
