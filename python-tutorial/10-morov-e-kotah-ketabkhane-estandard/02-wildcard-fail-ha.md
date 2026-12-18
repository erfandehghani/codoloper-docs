---
title: "wildcard فایل‌ها"
section: "مرور کوتاه کتابخانه استاندارد"
document: "Python"
order: 2
---

# wildcard فایل‌ها

ماژول `glob` تابعی برای ایجاد لیست فایل‌ها از جستجوی wildcard پوشه فراهم می‌کند:

```pycon
>>> import glob
>>> glob.glob('*.py')
['primes.py', 'random.py', 'quote.py']
```
