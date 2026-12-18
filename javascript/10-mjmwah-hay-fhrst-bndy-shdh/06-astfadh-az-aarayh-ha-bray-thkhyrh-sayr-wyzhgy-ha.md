---
title: "استفاده از آرایه ها برای ذخیره سایر ویژگی ها"
section: "مجموعه های فهرست بندی شده"
document: "Javascript"
order: 6
---

# استفاده از آرایه ها برای ذخیره سایر ویژگی ها

## استفاده از آرایه‌ها برای ذخیره سایر ویژگی‌ها (Properties)

یک Array در جاوااسکریپت می‌تواند دقیقاً مانند یک Object معمولی برای ذخیره اطلاعات مرتبط به هم استفاده شود:

```js
const arr = [1, 2, 3];
arr.property = "value";

console.log(arr.property); // "value"
```

به عنوان مثال، زمانی که یک Array خروجیِ حاصل از یک Match بین یک **Regular Expression** و یک String است، این آرایه یک‌سری Properties و Elements را برمی‌گرداند که اطلاعاتی درباره‌ی آن Match ارائه می‌دهند.

آرایه، مقدار بازگشتی (Return value) در متدهای `RegExp.prototype.exec()` ،`String.prototype.match()` و `String.prototype.split()` است.
