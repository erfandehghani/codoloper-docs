---
title: "ماژول های CSS"
section: "استایل دهی با CSS"
document: "Next JS"
order: 2
---

# ماژول های CSS

ماژول‌های CSS با تولید نام کلاس‌های منحصربه‌فرد، استایل‌ها را به صورت محلی (Locally scoped) محدود می‌کنند. این ویژگی به شما اجازه می‌دهد تا از یک نام کلاس در فایل‌های مختلف استفاده کنید، بدون اینکه نگران تداخل نام‌ها (Naming collisions) باشید.

برای استفاده از CSS Modules، یک فایل جدید با پسوند `.module.css` ایجاد کرده و آن را در هر کامپوننتی داخل پوشه `app` ایمپورت کنید:

```css
/* app/blog/blog.module.css */
.blog {
  padding: 24px;
}
```

```javascript
// app/blog/page.tsx
import styles from './blog.module.css'
 
export default function Page() {
  return <main className={styles.blog}></main>
}
```
