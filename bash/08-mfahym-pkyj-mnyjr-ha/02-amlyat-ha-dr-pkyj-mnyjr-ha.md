---
title: "عملیات ها در پکیج منیجر ها"
section: "مفاهیم پکیج منیجر ها"
document: "Bash"
order: 2
---

# عملیات ها در پکیج منیجر ها

در بخش قبل با مفاهیم پایه‌ای بسته‌ها، مدیران بسته، مخازن و وابستگی‌ها آشنا شدید. اکنون نوبت به عملیات عملی و روزمره‌ای می‌رسد که هر کاربر و مدیر سیستم لینوکس باید با آن‌ها مسلط باشد.

در این بخش، هفت عملیات اصلی مدیریت بسته را با مثال‌های عینی برای سه خانوادهٔ بزرگ مدیران بسته بررسی می‌کنیم:

| خانواده | توزیع‌ها | مدیر بسته |
| --- | --- | --- |
| **دبیان** | اوبونتو، دبیان، مینت | `apt` |
| **رد هت** | فدورا، سنت‌او‌اس، RHEL | `dnf` (جایگزین `yum`) |
| **آرچ** | آرچ لینوکس، مانجارو | `pacman` |

---

## ۱. نصب بسته (Installing Packages)

نصب، رایج‌ترین عملیات مدیریت بسته است. مدیر بسته با اتصال به مخازن، بستهٔ مورد نظر را به‌همراه تمام وابستگی‌هایش دانلود و نصب می‌کند.

> **نکته**: تقریباً تمام دستورات نصب و به‌روزرسانی نیاز به دسترسی ریشه دارند، بنابراین با `sudo` اجرا می‌شوند.

### با `apt` (دبیان/اوبونتو)

```bash
# نصب یک بسته
sudo apt install nginx

# نصب چند بسته به‌طور همزمان
sudo apt install git curl vim

# نصب یک بسته با نسخهٔ مشخص
sudo apt install package=1.2.3-4
```

### با `dnf` (فدورا/RHEL)

```bash
# نصب یک بسته
sudo dnf install nginx

# نصب چند بسته به‌طور همزمان
sudo dnf install git curl vim

# نصب یک بسته از یک مخزن خاص
sudo dnf install --enablerepo=epel nginx
```

### با `pacman` (آرچ لینوکس)

```bash
# نصب یک بسته
sudo pacman -S nginx

# نصب چند بسته به‌طور همزمان
sudo pacman -S git curl vim

# نصب یک بسته بدون تأیید (force)
sudo pacman -S --noconfirm nginx
```

> **نکته**: در `pacman`، گزینهٔ `-S` مخفف **Sync** است و به معنی همگام‌سازی با مخزن و نصب بسته می‌باشد.

---

## ۲. به‌روزرسانی بسته‌ها (Updating Packages)

به‌روزرسانی شامل دو مرحله است: **بروزرسانی فهرست مخازن** و سپس **ارتقای خود بسته‌ها**.

### به‌روزرسانی فهرست مخازن

قبل از هر نصب یا ارتقایی، باید اطلاعات مخازن را به‌روز کنید تا مدیر بسته از آخرین نسخه‌های موجود مطلع شود.

```bash
# در دبیان/اوبونتو
sudo apt update

# در فدورا/RHEL
sudo dnf check-update

# در آرچ لینوکس
sudo pacman -Sy
```

### ارتقای بسته‌ها

پس از به‌روزرسانی فهرست، می‌توانید بسته‌ها را ارتقا دهید.

```bash
# ارتقای همهٔ بسته‌ها (دبیان/اوبونتو)
sudo apt upgrade

# ارتقای همهٔ بسته‌ها با حل هوشمندانه‌تر وابستگی‌ها
sudo apt full-upgrade

# ارتقای یک بستهٔ خاص
sudo apt install --only-upgrade nginx

# ارتقای همهٔ بسته‌ها (فدورا/RHEL)
sudo dnf upgrade

# ارتقای یک بستهٔ خاص
sudo dnf upgrade nginx

# ارتقای همهٔ بسته‌ها (آرچ لینوکس)
sudo pacman -Syu
```

| مدیر بسته | به‌روزرسانی فهرست | ارتقای همه | ارتقای یک بسته |
| --- | --- | --- | --- |
| `apt` | `sudo apt update` | `sudo apt upgrade` | `sudo apt install --only-upgrade pkg` |
| `dnf` | `sudo dnf check-update` | `sudo dnf upgrade` | `sudo dnf upgrade pkg` |
| `pacman` | `sudo pacman -Sy` | `sudo pacman -Syu` | `sudo pacman -S pkg` |

> **نکته**: در `pacman`، گزینهٔ `-Syu` مخفف **Sync, Update, Upgrade** است و همزمان فهرست مخزن را به‌روز کرده و همهٔ بسته‌ها را ارتقا می‌دهد.

---

## ۳. حذف بسته (Removing Packages)

حذف بسته نیز به چند شکل انجام می‌شود: حذف خود بسته، حذف بسته به‌همراه فایل‌های پیکربندی، و حذف وابستگی‌های بی‌استفاده.

### حذف سادهٔ بسته

```bash
# دبیان/اوبونتو - فقط خود بسته حذف می‌شود
sudo apt remove nginx

# فدورا/RHEL
sudo dnf remove nginx

# آرچ لینوکس
sudo pacman -R nginx
```

### حذف کامل بسته (به‌همراه فایل‌های پیکربندی)

```bash
# دبیان/اوبونتو - فایل‌های پیکربندی نیز حذف می‌شوند
sudo apt purge nginx

# آرچ لینوکس - حذف بسته به‌همراه وابستگی‌های غیرضروری
sudo pacman -Rsu nginx
```

### حذف وابستگی‌های بی‌استفاده

پس از حذف یک بسته، ممکن است وابستگی‌هایی که فقط برای آن بسته نصب شده بودند، همچنان روی سیستم باقی بمانند.

```bash
# دبیان/اوبونتو - حذف وابستگی‌های بی‌استفاده
sudo apt autoremove

# فدورا/RHEL - حذف وابستگی‌های بی‌استفاده
sudo dnf autoremove

# آرچ لینوکس - این کار با گزینهٔ -Rsu انجام می‌شود
sudo pacman -Rsu nginx   # حذف بسته به‌همراه وابستگی‌های غیرضروری
```

| مدیر بسته | حذف ساده | حذف کامل | حذف وابستگی‌های بی‌استفاده |
| --- | --- | --- | --- |
| `apt` | `sudo apt remove` | `sudo apt purge` | `sudo apt autoremove` |
| `dnf` | `sudo dnf remove` | `sudo dnf erase` | `sudo dnf autoremove` |
| `pacman` | `sudo pacman -R` | `sudo pacman -Rsu` | `sudo pacman -Rsu` |

---

## ۴. جستجوی بسته (Searching Packages)

برای پیدا کردن بسته‌ای که نام دقیق آن را نمی‌دانید، از قابلیت جستجو استفاده می‌کنید.

```bash
# دبیان/اوبونتو - جستجو در نام و توضیحات بسته‌ها
apt search nginx

# دبیان/اوبونتو - جستجوی دقیق‌تر با الگو
apt search '^nginx'

# فدورا/RHEL
dnf search nginx

# آرچ لینوکس
pacman -Ss nginx
```

### جستجوی بسته‌ای که یک فایل خاص را ارائه می‌دهد

گاهی می‌دانید به یک فایل خاص نیاز دارید (مثلاً `/usr/bin/nginx`) اما نمی‌دانید متعلق به کدام بسته است.

```bash
# دبیان/اوبونتو
apt-file search /usr/bin/nginx

# فدورا/RHEL
dnf provides /usr/bin/nginx

# آرچ لینوکس
pacman -F /usr/bin/nginx
```

---

## ۵. مشاهدهٔ اطلاعات بسته (Inspecting Package Information)

پیش از نصب یک بسته، می‌توانید اطلاعات کاملی دربارهٔ آن شامل نسخه، توضیحات، سایز، وابستگی‌ها و مخزن مبدأ مشاهده کنید.

```bash
# دبیان/اوبونتو - نمایش اطلاعات کامل بسته
apt show nginx

# دبیان/اوبونتو - نمایش اطلاعات مختصر
apt-cache policy nginx

# فدورا/RHEL
dnf info nginx

# آرچ لینوکس
pacman -Qi nginx
```

خروجی `apt show nginx` شامل موارد زیر است:

```bash
Package: nginx
Version: 1.18.0-6ubuntu14
Priority: optional
Section: web
Origin: Ubuntu
Maintainer: Ubuntu Developers <ubuntu-devel-discuss@lists.ubuntu.com>
Installed-Size: 2,048 kB
Depends: libc6 (>= 2.34), libpcre3, zlib1g, ...
Suggests: nginx-doc
Description: small, powerful, scalable web/proxy server
```

---

## ۶. لیست بسته‌های نصب‌شده (Listing Installed Packages)

برای مشاهدهٔ همهٔ بسته‌هایی که روی سیستم نصب شده‌اند، از دستورات زیر استفاده کنید.

```bash
# دبیان/اوبونتو - لیست همهٔ بسته‌های نصب‌شده
apt list --installed

# دبیان/اوبونتو - لیست با قابلیت فیلتر (فقط بسته‌های حاوی nginx)
apt list --installed | grep nginx

# فدورا/RHEL
dnf list installed

# فدورا/RHEL - فیلتر با grep
dnf list installed | grep nginx

# آرچ لینوکس - لیست همهٔ بسته‌های نصب‌شده
pacman -Q

# آرچ لینوکس - لیست با جزئیات (نسخه، توضیحات)
pacman -Qi

# آرچ لینوکس - جستجو در بسته‌های نصب‌شده
pacman -Qs nginx
```

> **نکته**: در `pacman`، گزینهٔ `-Q` مخفف **Query** است و برای پرس‌وجو از پایگاه دادهٔ بسته‌های محلی (نصب‌شده) استفاده می‌شود.

### شمارش تعداد بسته‌های نصب‌شده

```bash
# دبیان/اوبونتو
apt list --installed | wc -l

# فدورا/RHEL
dnf list installed | wc -l

# آرچ لینوکس
pacman -Q | wc -l
```

---

## ۷. مدیریت وابستگی‌ها (Handling Dependencies)

وابستگی‌ها قلب سیستم مدیریت بسته هستند. درک و مدیریت آن‌ها برای جلوگیری از مشکلات حیاتی است.

### مشاهدهٔ وابستگی‌های یک بسته

پیش از نصب، می‌توانید ببینید یک بسته به چه کتابخانه‌ها و بسته‌های دیگری نیاز دارد.

```bash
# دبیان/اوبونتو - نمایش وابستگی‌ها
apt show nginx | grep Depends

# دبیان/اوبونتو - مشاهدهٔ درخت وابستگی
apt-cache depends nginx

# فدورا/RHEL
dnf deplist nginx

# آرچ لینوکس
pacman -Qi nginx | grep Depends
```

### حل خودکار وابستگی‌ها

مدیران بستهٔ مدرن، وابستگی‌ها را به‌طور خودکار حل می‌کنند. برای مثال، وقتی `nginx` را نصب می‌کنید، اگر به کتابخانهٔ `libpcre3` نیاز داشته باشد، به‌طور خودکار نصب می‌شود.

### مشکلات رایج وابستگی

-   **تعارض (Conflict)**: دو بسته نمی‌توانند همزمان نصب شوند.
    
-   **وابستگی شکسته (Broken Dependency)**: یک بسته به نسخه‌ای از کتابخانه نیاز دارد که در سیستم موجود نیست.
    

#### رفع وابستگی‌های شکسته در دبیان/اوبونتو

```bash
# تلاش برای رفع خودکار وابستگی‌های شکسته
sudo apt --fix-broken install

# به‌روزرسانی با حل کامل وابستگی‌ها
sudo apt full-upgrade
```

#### رفع وابستگی‌های شکسته در فدورا/RHEL

```bash
# بررسی وابستگی‌های شکسته
sudo dnf check

# رفع خودکار
sudo dnf distro-sync
```

---

## جدول جمع‌بندی سریع دستورات

| عملیات | `apt` (دبیان) | `dnf` (رد هت) | `pacman` (آرچ) |
| --- | --- | --- | --- |
| **نصب بسته** | `sudo apt install pkg` | `sudo dnf install pkg` | `sudo pacman -S pkg` |
| **به‌روزرسانی فهرست** | `sudo apt update` | `sudo dnf check-update` | `sudo pacman -Sy` |
| **ارتقای همه** | `sudo apt upgrade` | `sudo dnf upgrade` | `sudo pacman -Syu` |
| **حذف بسته** | `sudo apt remove pkg` | `sudo dnf remove pkg` | `sudo pacman -R pkg` |
| **حذف کامل** | `sudo apt purge pkg` | `sudo dnf erase pkg` | `sudo pacman -Rsu pkg` |
| **جستجو** | `apt search keyword` | `dnf search keyword` | `pacman -Ss keyword` |
| **اطلاعات بسته** | `apt show pkg` | `dnf info pkg` | `pacman -Qi pkg` |
| **لیست نصب‌شده‌ها** | `apt list --installed` | `dnf list installed` | `pacman -Q` |
| **حذف وابستگی‌های بی‌استفاده** | `sudo apt autoremove` | `sudo dnf autoremove` | `sudo pacman -Rsu` |

---

## سناریوی عملی: نصب یک وب‌سرور کامل

فرض کنید می‌خواهید یک وب‌سرور با Nginx و PHP روی اوبونتو راه‌اندازی کنید:

```bash
# ۱. به‌روزرسانی فهرست مخازن
sudo apt update

# ۲. نصب Nginx و PHP به‌همراه وابستگی‌ها
sudo apt install nginx php-fpm php-mysql

# ۳. بررسی نصب شدن صحیح
nginx -v
php -v

# ۴. مشاهدهٔ اطلاعات بستهٔ نصب‌شده
apt show nginx

# ۵. در صورت نیاز، حذف یک بسته
sudo apt remove php-mysql

# ۶. پاک‌سازی وابستگی‌های بی‌استفاده
sudo apt autoremove
```

---

## جمع‌بندی

مدیریت بسته در لینوکس اگرچه در نگاه اول پیچیده به نظر می‌رسد، اما با درک درست از دستورات پایه و نحوهٔ کار با وابستگی‌ها، به یکی از ساده‌ترین و قدرتمندترین بخش‌های کار با این سیستم‌عامل تبدیل می‌شود. هفت عملیات اصلی که در این بخش آموختید — نصب، به‌روزرسانی، حذف، جستجو، مشاهدهٔ اطلاعات، لیست بسته‌های نصب‌شده و مدیریت وابستگی‌ها — ابزارهای ضروری هر کاربر لینوکس هستند.

با تسلط بر این دستورات در هر سه خانوادهٔ بزرگ (`apt`، `dnf` و `pacman`)، می‌توانید در هر توزیع لینوکسی به‌راحتی نرم‌افزارهای مورد نیاز خود را مدیریت کنید.
