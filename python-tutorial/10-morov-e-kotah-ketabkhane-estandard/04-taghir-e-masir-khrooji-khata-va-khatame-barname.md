---
title: "تغییر مسیر خروجی خطا و خاتمه برنامه"
section: "مرور کوتاه کتابخانه استاندارد"
document: "Python"
order: 4
---

# تغییر مسیر خروجی خطا و خاتمه برنامه

ماژول `sys` همچنین ویژگی‌هایی برای *stdin*، *stdout* و *stderr* دارد. دومی برای ارسال هشدارها و پیام‌های خطا مفید است تا حتی وقتی *stdout* تغییر مسیر داده شده قابل مشاهده باشند:

```pycon
>>> sys.stderr.write('Warning, log file not found starting a new one\n')
Warning, log file not found starting a new one
```

مستقیم‌ترین روش خاتمه دادن به یک اسکریپت استفاده از `sys.exit()` است.
