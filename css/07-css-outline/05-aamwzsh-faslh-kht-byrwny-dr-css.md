---
title: "آموزش فاصله خط بیرونی در CSS"
section: "Outline"
document: "CSS"
order: 5
---

# آموزش فاصله خط بیرونی در CSS

### تعریف outline-offset

ویژگی **`outline-offset`** در CSS برای ایجاد فاصله بین **خط بیرونی (Outline)** و **لبه یا مرز (Border) عنصر** استفاده می‌شود.  
این فاصله شفاف است و هیچ رنگ یا پس‌زمینه‌ای ندارد.

### مثال: Outline با فاصله ۱۵px بیرون از مرز

در این مثال، خط بیرونی قرمز با فاصله ۱۵px خارج از مرز سیاه عنصر قرار گرفته است:

```css
p {
  margin: 30px;
  padding: 5px;
  border: 1px solid black;
  outline: 3px solid red;
  outline-offset: 15px;
}
```

مثال: Outline با فاصله شفاف

در این مثال، فاصله بین مرز عنصر و خط بیرونی شفاف است و پس‌زمینه زرد دیده می‌شود:

```css
p {
  margin: 30px;
  padding: 5px;
  background: yellow;
  border: 1px solid black;
  outline: 3px solid red;
  outline-offset: 15px;
}
```

Outline Offset با مقدار منفی

اگر مقدار **`outline-offset`** منفی باشد، خط بیرونی داخل مرز عنصر قرار می‌گیرد.  
در مثال زیر، خط بیرونی قرمز با فاصله -۵px داخل مرز سیاه رسم شده است:

```css
p {
  margin: 30px;
  padding: 5px;
  background: yellow;
  border: 1px solid black;
  outline: 3px solid red;
  outline-offset: -5px;
}
```

### همه ویژگی‌های Outline در CSS

| ویژگی | توضیح |
| --- | --- |
| **outline** | ویژگی کوتاه‌نویسی برای تنظیم outline-width، outline-style و outline-color |
| **outline-color** | تعیین رنگ خط بیرونی |
| **outline-offset** | تعیین فاصله بین خط بیرونی و مرز عنصر |
| **outline-style** | تعیین سبک خط بیرونی |
| **outline-width** | تعیین ضخامت خط بیرونی |
