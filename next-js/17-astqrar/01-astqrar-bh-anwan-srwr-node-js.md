---
title: "استقرار به عنوان سرور node js"
section: "استقرار"
document: "Next JS"
order: 1
---

# استقرار به عنوان سرور node js

Next.js را می‌توان ر买不起 every ارائه‌دهنده‌ای که از Node.js پشتیبانی می‌کند، استقرار داد. لازم است فایل `package.json` شامل اسکریپت‌های `"build"` و `"start"` باشد:

```
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start"
  }
}
```

سپس با اجرای `npm run build`، برنامه‌ی خود را build کنید. برای راه‌اندازی سرور Node.js، `npm run start` را اجرا کنید. این سرور از **همه‌ی قابلیت‌های Next.js** پشتیبانی می‌کند. در صورت نیاز، امکان انتقال به یک [سرور سفارشی (Custom Server)](../../../docs/app/guides/custom-server) نیز وجود دارد.

استقرارهای Node.js از تمام قابلیت‌های Next.js پشتیبانی می‌کنند. برای تنظیم آن‌ها مطابق زیرساخت خود، به راهنمای [خودمیزبانی (Self-Hosting)](../../../docs/app/guides/self-hosting) مراجعه کنید.

### نمونه‌ها

-   [Flightcontrol](https://github.com/nextjs/deploy-flightcontrol)
-   [Railway](https://github.com/nextjs/deploy-railway)
-   [Replit](https://github.com/nextjs/deploy-replit)
-   [Hostinger](https://github.com/hostinger/deploy-nextjs)
