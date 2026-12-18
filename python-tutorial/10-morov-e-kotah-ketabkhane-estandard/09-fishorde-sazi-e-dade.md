---
title: "فشرده‌سازی داده"
section: "مرور کوتاه کتابخانه استاندارد"
document: "Python"
order: 9
---

# فشرده‌سازی داده

فرمت‌های رایج بایگانی و فشرده‌سازی داده مستقیماً توسط ماژول‌هایی شامل: `zlib`، `gzip`، `bz2`، `lzma`، `zipfile` و `tarfile` پشتیبانی می‌شوند.

```pycon
>>> import zlib
>>> s = b'witch which has which witches wrist watch'
>>> len(s)
41
>>> t = zlib.compress(s)
>>> len(t)
37
>>> zlib.decompress(t)
b'witch which has which witches wrist watch'
>>> zlib.crc32(s)
226805979
```
