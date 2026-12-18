# Jetpack Compose

Jetpack Compose ابزار مدرن اندروید برای ساخت سریع و ساده رابط کاربری واکنش‌گرا با Kotlin است.

Jetpack Compose یک ابزار مدرن برای ساخت رابط کاربری اندروید است که به توسعه‌دهندگان کمک می‌کند UI برنامه‌ها را ساده‌تر، سریع‌تر و انعطاف‌پذیرتر طراحی کنند. در Compose به‌جای استفاده از سیستم قدیمی View، رابط کاربری به‌صورت اعلانی نوشته می‌شود؛ یعنی برنامه‌نویس توضیح می‌دهد صفحه در هر وضعیت چگونه باید دیده شود. این ابزار از Kotlin استفاده می‌کند و امکاناتی مانند مدیریت وضعیت، طراحی واکنش‌گرا، انیمیشن، لیست‌ها، گرافیک، ناوبری، تست و دسترس‌پذیری را فراهم می‌سازد. Compose برای ساخت اپلیکیشن‌هایی مناسب است که روی موبایل، تبلت، دستگاه‌های تاشو و اندازه‌های مختلف صفحه‌نمایش به‌خوبی اجرا می‌شوند و نگهداری کد را نیز آسان می‌کند.

**منبع / Source:** https://developer.android.com/develop/ui/compose/documentation

## فهرست مطالب

### 1. مقدمه

# شروع کار با Jetpack Compose

Jetpack Compose ابزار مدرن برای ساخت رابط کاربری اندروید است که توسعه اپلیکیشن‌هایی را که با هر اندازه صفحه‌نمایشی سازگار می‌شوند ساده‌تر می‌کند.

- [مستندات](./01-mqdmh/01-mstndat.md)
- [نوشتن اولین توسعه](./01-mqdmh/02-nwshtn-awlyn-twsah.md)
- [شروع سریع](./01-mqdmh/03-shrwa-srya.md)
- [راه اندازی افزونه Gradle کامپایلر Compose](./01-mqdmh/04-rah-andazy-afzwnh-gradle-kampaylr-compose.md)
- [فکر کردن در Compose](./01-mqdmh/05-fkr-krdn-dr-compose.md)
- [ساخت اپلیکیشن های تطبیقی](./01-mqdmh/06-sakht-aplykyshn-hay-ttbyqy.md)

### 2. معماری رابط کاربری

**UI architecture** یا **معماری رابط کاربری** به ساختار و روشی گفته می‌شود که اجزای رابط کاربری یک برنامه بر اساس آن طراحی و سازمان‌دهی می‌شوند. این معماری مشخص می‌کند داده‌ها، وضعیت‌ها، رویدادهای کاربر، صفحات و کامپوننت‌های UI چگونه با یکدیگر ارتباط داشته باشند. هدف آن ایجاد رابطی منظم، قابل نگهداری، قابل توسعه و هماهنگ با منطق برنامه است.

- [چرخه عمر Composableها](./02-mamary-rabt-karbry/01-chrkhh-amr-composableha.md)
- [Side-effect ها در Compose](./02-mamary-rabt-karbry/02-side-effect-ha-dr-compose.md)
- [فازهای Jetpack Compose](./02-mamary-rabt-karbry/03-fazhay-jetpack-compose.md)
- [State](./02-mamary-rabt-karbry/04-state.md)
- [State را کجا Hoist کنیم](./02-mamary-rabt-karbry/05-state-ra-kja-hoist-knym.md)
- [ذخیره UI State در Compose](./02-mamary-rabt-karbry/06-thkhyrh-ui-state-dr-compose.md)
- [طول عمر State در Compose](./02-mamary-rabt-karbry/07-twl-amr-state-dr-compose.md)
- [State callbacks](./02-mamary-rabt-karbry/08-state-callbacks.md)
- [معماری UI در Compose](./02-mamary-rabt-karbry/09-mamary-ui-dr-compose.md)
- [لایه بندی معماری Jetpack Compose](./02-mamary-rabt-karbry/10-layh-bndy-mamary-jetpack-compose.md)
- [داده های محلی با CompositionLocal](./02-mamary-rabt-karbry/11-dadh-hay-mhly-ba-compositionlocal.md)

### 3. چیدمان اپلیکیشن

**app layout** یعنی **طرح‌بندی اپلیکیشن** و به نحوه سازمان‌دهی و چیدمان اجزای مختلف برنامه در صفحه گفته می‌شود. هر اپلیکیشن از بخش‌های مختلفی مثل متن‌ها، دکمه‌ها، تصاویر، کارت‌ها، منوها، نوار بالایی، نوار پایینی، لیست‌ها و فرم‌ها تشکیل شده است. Layout مشخص می‌کند این اجزا کجا قرار بگیرند، چه اندازه‌ای داشته باشند، فاصله آن‌ها از هم چقدر باشد و هنگام تغییر اندازه صفحه یا چرخش دستگاه چگونه نمایش داده شوند.

در Jetpack Compose، طرح‌بندی اپلیکیشن با استفاده از Composableهای مخصوص Layout ساخته می‌شود. برای مثال، `Column` عناصر را به‌صورت عمودی زیر هم قرار می‌دهد، `Row` عناصر را به‌صورت افقی کنار هم می‌چیند، `Box` امکان قرار دادن عناصر روی هم یا در موقعیت‌های خاص را فراهم می‌کند، و `LazyColumn` برای نمایش لیست‌های بلند و قابل اسکرول استفاده می‌شود. این ابزارها به توسعه‌دهنده کمک می‌کنند ظاهر صفحه را به‌صورت ساختاریافته و قابل کنترل طراحی کند.

یک app layout خوب فقط به زیبایی ظاهری محدود نمی‌شود، بلکه روی تجربه کاربری هم تأثیر زیادی دارد. اگر چیدمان صفحه واضح و منظم باشد، کاربر راحت‌تر متوجه می‌شود هر بخش چه کاربردی دارد و سریع‌تر می‌تواند با برنامه کار کند. همچنین layout مناسب باید واکنش‌گرا باشد؛ یعنی روی اندازه‌های مختلف صفحه، مثل گوشی، تبلت یا دستگاه‌های تاشو، همچنان درست و خوانا نمایش داده شود. در نتیجه، app layout یکی از بخش‌های مهم طراحی رابط کاربری است، چون پایه اصلی شکل ظاهری و نحوه تعامل کاربر با اپلیکیشن را مشخص می‌کند.

- [Layoutها در Compose](./03-chydman-aplykyshn/01-layoutha-dr-compose.md)
- [مبانی Layout در Compose](./03-chydman-aplykyshn/02-mbany-layout-dr-compose.md)
- [Modifierها در Compose](./03-chydman-aplykyshn/03-modifierha-dr-compose.md)

