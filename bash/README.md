# Bash

راهنمای جامع و کاربردی Bash و ترمینال لینوکس، همراه با آموزش دستورات، مدیریت سیستم، اسکریپت‌نویسی و مستندات توزیع‌های محبوب لینوکس.

در این مستندات با Bash و خط فرمان لینوکس به‌صورت ساختاریافته و کاربردی آشنا می‌شوید. مباحثی مانند دستورات پایه ترمینال، پردازش متن، جست‌وجو و مدیریت فایل‌ها، پایش سیستم، شبکه، فشرده‌سازی، مجوزها و مالکیت فایل‌ها، مدیریت پکیج‌ها و اسکریپت‌نویسی Bash پوشش داده می‌شوند. همچنین برای توزیع‌های محبوب لینوکس، مستندات اختصاصی ارائه شده است تا بتوانید ابزارها، مدیران پکیج، سرویس‌های سیستمی، تنظیمات شبکه و روش‌های مدیریت هر توزیع را به‌صورت جداگانه یاد بگیرید.

**منبع / Source:** https://codoloper.ir

## فهرست مطالب

### 1. مقدمه ای بر ترمینال لینوکس و Bash

در این بخش با اصول کار با ترمینال لینوکس و Bash و مهم‌ترین دستورات خط فرمان آشنا می‌شوید. مباحثی مانند پیمایش در سیستم فایل، مدیریت فایل‌ها و دایرکتوری‌ها، مشاهده محتوای فایل‌ها، پیدا کردن و شناسایی دستورات، استفاده از Pipe و Redirection، کار با Wildcardها و Expansionها و مدیریت تاریخچه دستورات و Aliasها در این بخش پوشش داده می‌شوند.

- [ترمینال چیست ](./01-payh-w-aswl-trmynal-lynwks-w-bsh/01-trmynal-chyst.md)
- [شل چیست](./01-payh-w-aswl-trmynal-lynwks-w-bsh/02-shl-chyst.md)
- [بش - Bash چیست](./01-payh-w-aswl-trmynal-lynwks-w-bsh/03-bsh-bash-chyst.md)
- [تفاوت bash - shell و ترمینال](./01-payh-w-aswl-trmynal-lynwks-w-bsh/04-tfawt-bash-shell-w-trmynal.md)
- [دستورات یا Commands](./01-payh-w-aswl-trmynal-lynwks-w-bsh/05-dstwrat-ya-commands.md)
- [مدیریت فایل ها و دایرکتوری ها](./01-payh-w-aswl-trmynal-lynwks-w-bsh/06-mdyryt-fayl-ha-w-dayrktwry-ha.md)
- [نمایش و خروجی فایل ها](./01-payh-w-aswl-trmynal-lynwks-w-bsh/07-nmaysh-w-khrwjy-fayl-ha.md)
- [راهنمای دستورات در لینوکس](./01-payh-w-aswl-trmynal-lynwks-w-bsh/08-rahnmay-dstwrat-dr-lynwks.md)
- [پایپ و تغییر مسیر](./01-payh-w-aswl-trmynal-lynwks-w-bsh/09-payp-w-tghyyr-msyr.md)
- [Wildcards و Expansion](./01-payh-w-aswl-trmynal-lynwks-w-bsh/10-wildcards-w-expansion.md)
- [تاریخچه و اسم مستعار دستورات](./01-payh-w-aswl-trmynal-lynwks-w-bsh/11-tarykhchh-w-asm-mstaar-dstwrat.md)

### 2. پردازش متن

در این بخش با ابزارها و تکنیک‌های پرکاربرد لینوکس برای پردازش و مدیریت داده‌های متنی در خط فرمان آشنا می‌شوید. از جستجو و فیلتر کردن متن با `grep` و Regular Expressions گرفته تا تبدیل و استخراج داده‌ها با `sed`، `tr`، `cut` و `awk`.

همچنین نحوه مرتب‌سازی و شمارش داده‌ها با ابزارهایی مانند `sort`، `uniq` و `wc`، ترکیب دستورات با Pipeها و استفاده از `xargs` و `tee` را یاد می‌گیرید. در ادامه نیز با ابزارهای مقایسه فایل‌ها مانند `diff` و `comm` و پردازش داده‌های ساختاریافته مانند JSON با `jq` آشنا خواهید شد.

- [جستجو و فیلتر در متن](./02-prdazsh-mtn/01-jstjw-w-fyltr-dr-mtn.md)
- [تبدیل و تغییر متن](./02-prdazsh-mtn/02-tbdyl-w-tghyyr-mtn.md)
- [استخراج و پردازش متن](./02-prdazsh-mtn/03-astkhraj-w-prdazsh-mtn.md)
- [مرتب سازی و شمارش](./02-prdazsh-mtn/04-mrtb-sazy-w-shmarsh.md)
- [ترکیب کردن دستورات](./02-prdazsh-mtn/05-trkyb-krdn-dstwrat.md)
- [مقایسه فایل ها](./02-prdazsh-mtn/06-mqaysh-fayl-ha.md)
- [داده های ساختار یافته - json](./02-prdazsh-mtn/07-dadh-hay-sakhtar-yafth-json.md)

### 3. جستجو و مدیریت فایل ها

در این بخش با ابزارهای پرکاربرد لینوکس برای یافتن، بررسی و مدیریت فایل‌ها و دایرکتوری‌ها آشنا می‌شوید. یاد می‌گیرید چگونه با ابزارهایی مانند `find`، `locate`، `which` و `whereis` فایل‌ها و برنامه‌ها را به‌سرعت پیدا کنید و از ابزارهای مدرن مانند `fd` و `ripgrep (rg)` برای جستجوی سریع‌تر و کارآمدتر بهره ببرید.

همچنین نحوه نمایش ساختار دایرکتوری‌ها با `tree` و بررسی نوع، ویژگی‌ها و فراداده (Metadata) فایل‌ها با `file` و `stat` را خواهید آموخت تا بتوانید فایل‌های سیستم را با دقت بیشتری مدیریت و تحلیل کنید.

- [پیدا کردن فایل ها](./03-jstjw-w-mdyryt-fayl-ha/01-pyda-krdn-fayl-ha.md)
- [ابزار جستجوی مدرن](./03-jstjw-w-mdyryt-fayl-ha/02-abzar-jstjwy-mdrn-fd-ripgrep.md)
- [نمایش بصری ساختار دایرکتوری ها](./03-jstjw-w-mdyryt-fayl-ha/03-nmaysh-bsry-sakhtar-dayrktwry-ha.md)
- [اطلاعات متای فایل](./03-jstjw-w-mdyryt-fayl-ha/04-atlaaat-mtay-fayl.md)

### 4. مانیتورینگ سیستم

در این بخش با ابزارهای ضروری لینوکس برای نظارت بر وضعیت سیستم و مدیریت منابع آشنا می‌شوید. یاد می‌گیرید چگونه اطلاعات سیستم، پردازه‌ها، میزان مصرف CPU و حافظه، فضای ذخیره‌سازی، فایل‌سیستم‌ها و سرویس‌های در حال اجرا را بررسی و مدیریت کنید.

همچنین با کنترل پردازه‌ها و Jobها، مدیریت دیسک‌ها و پارتیشن‌ها، اتصال و جداسازی فایل‌سیستم‌ها و تحلیل لاگ‌های سیستم آشنا خواهید شد. این مهارت‌ها برای عیب‌یابی، نگهداری و مدیریت سرورهای لینوکسی و سیستم‌های تولیدی (Production) ضروری هستند.

- [اطلاعات سیستم](./04-manytwryng-systm/01-atlaaat-systm.md)
- [مدیریت فرایند ها](./04-manytwryng-systm/02-mdyryt-fraynd-ha.md)
- [کنترل کارها](./04-manytwryng-systm/03-kntrl-karha.md)
- [مدیریت حافظه و cpu ](./04-manytwryng-systm/04-mdyryt-hafzh-w-cpu.md)
- [مدیریت فضای دیسک](./04-manytwryng-systm/05-mdyryt-fdhay-dysk.md)
- [Mounting Filesystems](./04-manytwryng-systm/06-mounting-filesystems.md)
- [سرویس ها و لاگ](./04-manytwryng-systm/07-srwys-ha-w-lag.md)

### 5. شبکه

در این بخش با ابزارها و مفاهیم پایه شبکه در لینوکس آشنا می‌شوید. یاد می‌گیرید چگونه اطلاعات شبکه، رابط‌های شبکه (Network Interfaces)، آدرس‌های IP و جدول‌های مسیریابی را بررسی کنید و با استفاده از ابزارهایی مانند `ping`، `traceroute` و `tracepath` اتصال شبکه را آزمایش و مشکلات ارتباطی را شناسایی نمایید.

همچنین با مدیریت DNS، ارسال درخواست‌های HTTP از طریق `curl` و `wget`، برقراری ارتباط امن با `SSH`، انتقال فایل با `scp` و `sftp` و همگام‌سازی فایل‌ها با `rsync` آشنا خواهید شد. در پایان نیز روش‌های عیب‌یابی مشکلات رایج شبکه، بررسی پورت‌ها، Socketها و مسیرهای شبکه را فرا خواهید گرفت.

- [اطلاعات شبکه](./05-shbkh/01-atlaaat-shbkh.md)
- [بررسی اتصال شبکه](./05-shbkh/02-brrsy-atsal-shbkh.md)
- [دی ان اس](./05-shbkh/03-dy-an-as.md)
- [HTTP و دانلود](./05-shbkh/04-http-w-danlwd.md)
- [دسترسی از راه دور](./05-shbkh/05-dstrsy-az-rah-dwr.md)
- [همگام سازی فایل](./05-shbkh/06-hmgam-sazy-fayl.md)
- [عیب یابی شبکه](./05-shbkh/07-ayb-yaby-shbkh.md)

### 6. فشرده سازی و آرشیو فایل

در این بخش با ابزارها و روش‌های رایج لینوکس برای فشرده‌سازی، آرشیو و مدیریت فایل‌ها آشنا می‌شوید. یاد می‌گیرید چگونه با استفاده از ابزار قدرتمند `tar` آرشیو ایجاد کنید، فایل‌ها را استخراج کنید، محتوای آرشیوها را مشاهده کنید و فایل‌های جدید به آن‌ها اضافه نمایید.

همچنین با فرمت‌های مختلف فشرده‌سازی مانند `gzip`، `bzip2`، `xz`، `zip` و `7z` آشنا خواهید شد و تفاوت کاربرد هرکدام را در سناریوهای مختلف یاد می‌گیرید.

در ادامه، کار با فرمت‌های متداول آرشیو مانند `.tar`، `.tar.gz`، `.tar.bz2`، `.tar.xz`، `.zip` و `.7z` و همچنین روش‌های عملی فشرده‌سازی فایل‌ها و دایرکتوری‌ها، استخراج آرشیوها و انتخاب سطح مناسب فشرده‌سازی را بررسی خواهید کرد.

- [tar](./06-fshrdh-sazy-w-aarshyw-fayl/01-tar.md)
- [فرمت های فشرده سازی](./06-fshrdh-sazy-w-aarshyw-fayl/02-frmt-hay-fshrdh-sazy.md)
- [فرمت های معمول آرشیو](./06-fshrdh-sazy-w-aarshyw-fayl/03-frmt-hay-mamwl-aarshyw.md)
- [گردش کارهای عملی فشرده سازی](./06-fshrdh-sazy-w-aarshyw-fayl/04-grdsh-karhay-amly-fshrdh-sazy.md)

### 7. مجوزها و مالکیت فایل ها

در این بخش با سیستم **Permissions و Ownership** در لینوکس آشنا می‌شوید و یاد می‌گیرید چگونه دسترسی کاربران و گروه‌ها به فایل‌ها و دایرکتوری‌ها را مدیریت کنید.

مفاهیمی مانند مجوزهای **Read، Write و Execute**، استفاده از `chmod`، تغییر مالکیت با `chown` و `chgrp` و مدیریت دسترسی‌های پیشرفته با **ACL** بررسی می‌شوند. همچنین با مجوزهای ویژه مانند **SUID، SGID و Sticky Bit**، مدیریت دسترسی با `sudo` و `su` و نقش کاربر `root` آشنا خواهید شد.

در ادامه، نحوه استفاده از `umask` برای تعیین مجوزهای پیش‌فرض و ابزارهای `getfacl` و `setfacl` برای مدیریت دقیق‌تر دسترسی‌ها را یاد می‌گیرید.

- [مدل دسترسی در لینوکس](./07-mjwzha-w-malkyt-fayl-ha/01-mdl-dstrsy-dr-lynwks.md)
- [مجوزهای پایه در لینوکس](./07-mjwzha-w-malkyt-fayl-ha/02-mjwzhay-payh-dr-lynwks.md)
- [درباره دستور chmod](./07-mjwzha-w-malkyt-fayl-ha/03-drbarh-dstwr-chmod.md)
- [مالکیت](./07-mjwzha-w-malkyt-fayl-ha/04-malkyt.md)
- [مجوزهای ویژه](./07-mjwzha-w-malkyt-fayl-ha/05-mjwzhay-wyzhh.md)
- [دسترسی های پیش فرض](./07-mjwzha-w-malkyt-fayl-ha/06-dstrsy-hay-pysh-frdh.md)
- [مدیریت دسترسی های مدیریتی](./07-mjwzha-w-malkyt-fayl-ha/07-mdyryt-dstrsy-hay-mdyryty.md)
- [دسترسی های پیشرفته](./07-mjwzha-w-malkyt-fayl-ha/08-dstrsy-hay-pyshrfth.md)

### 8. مفاهیم پکیج منیجر ها

در این بخش با مفاهیم پایه **Package Management** در لینوکس آشنا می‌شوید. یاد می‌گیرید Package چیست، Package Managerها چگونه کار می‌کنند و مخازن (Repositories)، وابستگی‌ها (Dependencies) و Metadata چه نقشی در مدیریت نرم‌افزارها دارند.

همچنین عملیات اصلی مدیریت بسته‌ها مانند **نصب، به‌روزرسانی، حذف و جستجو**، مشاهده اطلاعات بسته‌ها، فهرست بسته‌های نصب‌شده و مدیریت وابستگی‌ها را بررسی خواهید کرد.

- [آشنایی با پکیج منیجرها](./08-mfahym-pkyj-mnyjr-ha/01-aashnayy-ba-pkyj-mnyjrha.md)
- [عملیات ها در پکیج منیجر ها](./08-mfahym-pkyj-mnyjr-ha/02-amlyat-ha-dr-pkyj-mnyjr-ha.md)

### 9. اسکریپت نویسی

در این بخش با اصول اسکریپت‌نویسی در **Bash** آشنا می‌شوید و یاد می‌گیرید چگونه اسکریپت‌های کاربردی و قابل اعتماد برای لینوکس بنویسید.

مباحثی مانند ایجاد و اجرای اسکریپت، متغیرها، آرایه‌ها، دریافت ورودی و آرگومان‌ها، شرط‌ها، حلقه‌ها و توابع را بررسی خواهید کرد. همچنین با **Redirection، Pipes، Command Substitution، Arithmetic و Exit Codes** آشنا می‌شوید.

در ادامه، مدیریت خطا، دیباگ با ابزارهایی مانند `set -x` و `ShellCheck` و در نهایت خودکارسازی وظایفی مانند **Backup، پردازش فایل‌ها، نگهداری سیستم و Cron Jobs** را یاد می‌گیرید.

- [مقدمه ای بر اسکریپت نویسی bash](./09-askrypt-nwysy/01-mqdmh-ay-br-askrypt-nwysy-bash.md)
- [متغیر ها و داده ها](./09-askrypt-nwysy/02-mtghyr-ha-w-dadh-ha.md)
- [ورودی و آرگومان ها](./09-askrypt-nwysy/03-wrwdy-w-aargwman-ha.md)
- [جانشینی دستورات و گسترش حسابی](./09-askrypt-nwysy/04-janshyny-dstwrat-w-gstrsh-hsaby.md)
- [شرط ها](./09-askrypt-nwysy/05-shrt-ha.md)
- [حلقه ها](./09-askrypt-nwysy/06-hlqh-ha.md)
- [توابع](./09-askrypt-nwysy/07-twaba.md)
- [ورودی و خروجی](./09-askrypt-nwysy/08-wrwdy-w-khrwjy.md)
- [کدهای خروج و مدیریت خطا](./09-askrypt-nwysy/09-kdhay-khrwj-w-mdyryt-khta.md)
- [اشکال زدایی - Debugging](./09-askrypt-nwysy/10-ashkal-zdayy-debugging.md)
- [اتوماسیون](./09-askrypt-nwysy/11-atwmasywn.md)

### 10. محیط شل و شخصی سازی

در این بخش با **محیط Bash** و روش‌های تنظیم و شخصی‌سازی Shell آشنا می‌شوید. یاد می‌گیرید فایل‌های پیکربندی مانند `.bashrc`، `.bash_profile` و `.profile` چگونه کار می‌کنند و در زمان راه‌اندازی Shell چه نقشی دارند.

همچنین با **Environment Variables** مانند `PATH`، `HOME` و `SHELL`، ساخت Alias و Functionهای سفارشی، مدیریت تاریخچه دستورات با `history` و متغیرهای مرتبط، شخصی‌سازی Prompt با `PS1` و فعال‌سازی **Bash Completion** آشنا خواهید شد.

- [کانفیگ Bash](./10-mhyt-shl-w-shkhsy-sazy/01-kanfyg-bash.md)
- [متغیرهای محیطی](./10-mhyt-shl-w-shkhsy-sazy/02-mtghyrhay-mhyty.md)
- [Alias و توابع شخصی سازی شده](./10-mhyt-shl-w-shkhsy-sazy/03-alias-w-twaba-shkhsy-sazy-shdh.md)
- [تاریخچه دستورات](./10-mhyt-shl-w-shkhsy-sazy/04-tarykhchh-dstwrat.md)
- [شخصی سازی پرامپت](./10-mhyt-shl-w-shkhsy-sazy/05-shkhsy-sazy-prampt.md)

