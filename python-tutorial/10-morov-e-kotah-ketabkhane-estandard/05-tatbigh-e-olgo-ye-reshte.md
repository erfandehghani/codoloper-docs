---
title: "تطبیق الگوی رشته"
section: "مرور کوتاه کتابخانه استاندارد"
document: "Python"
order: 5
---

# تطبیق الگوی رشته

ماژول `re` ابزارهای عبارت باقاعده برای پردازش پیشرفته رشته فراهم می‌کند. برای تطبیق و دستکاری پیچیده، عبارات باقاعده راه‌حل‌های مختصر و بهینه‌شده ارائه می‌دهند:

```pycon
>>> import re
>>> re.findall(r'\bf[a-z]*', 'which foot or hand fell fastest')
['foot', 'fell', 'fastest']
>>> re.sub(r'(\b[a-z]+) \1', r'\1', 'cat in the the hat')
'cat in the hat'
```

وقتی فقط قابلیت‌های ساده مورد نیاز است، متدهای رشته ترجیح داده می‌شوند زیرا خوانایی و اشکال‌زایی آن‌ها آسان‌تر است:

```pycon
>>> 'tea for too'.replace('too', 'two')
'tea for two'
```
