---
title: "آداپتور ها"
section: "استقرار"
document: "Next JS"
order: 4
---

# آداپتور ها

Next.js را می‌توان برای اجرا روی بسترهای مختلف، با استفاده از **آداپتورها (Adapters)** سازگار کرد. [Deployment Adapter API](../../../docs/app/api-reference/config/next-config-js/adapterPath) به بسترها اجازه می‌دهد که فرآیند build و استقرار برنامه‌های Next.js را شخصی‌سازی کنند.

### آداپتورهای تأییدشده

آداپتورهای تأییدشده (Verified Adapters)، منبع‌باز (Open Source) هستند، مجموعه‌ی کامل **تست سازگاری (Compatibility Test Suite)** Next.js را پشت سر می‌گذارند، و تحت [سازمان GitHub Next.js](https://github.com/nextjs) میزبانی می‌شوند. تیم Next.js قبل از انتشارهای مهم، تست‌ها را با این بسترها هماهنگ می‌کند. به زودی، نتایج عمومی‌ی تست هر آداپتور نیز در دسترس قرار خواهد گرفت. برای اطلاعات بیشتر درباره‌ی آداپتورهای تأییدشده، [این بخش](../../../docs/app/guides/deploying-to-platforms#verified-adapters) را ببینید.

-   [Vercel](https://vercel.com/docs/frameworks/nextjs)
-   [Bun](https://bun.com/docs/guides/ecosystem/nextjs)

Cloudflare و Netlify در حال کار روی آداپتورهای تأییدشده‌ای مبتنی بر Adapter API هستند. در حال حاضر، آن‌ها راهکارهای خاص خود را برای Next.js ارائه می‌دهند (در ادامه بیشتر توضیح داده شده است).
