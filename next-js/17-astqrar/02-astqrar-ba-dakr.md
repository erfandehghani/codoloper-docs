---
title: "استقرار با داکر"
section: "استقرار"
document: "Next JS"
order: 2
---

# استقرار با داکر

Next.js را می‌توان روی هر ارائه‌دهنده‌ای که از [Docker](https://www.docker.com/) پشتیبانی می‌کند، استقرار داد. این موضوع شامل ابزارهای هماهنگی کانتینر (Container Orchestrators) مثل Kubernetes یا سرویس‌های ابری که Docker را اجرا می‌کنند نیز می‌شود. برای بهترین شیوه‌های کانتینری کردن (Containerizing) برنامه‌ی خود، به راهنمای رسمی Docker درباره‌ی [Next.js](https://docs.docker.com/guides/nextjs) و [React.js](https://docs.docker.com/guides/reactjs) مراجعه کنید.

استقرارهای Docker از تمام قابلیت‌های Next.js پشتیبانی می‌کنند. برای تنظیم آن‌ها مطابق زیرساخت خود، به راهنمای [خودمیزبانی (Self-Hosting)](../../../docs/app/guides/self-hosting) مراجعه کنید.

> **نکته‌ی توسعه:** Docker برای استقرار در محیط تولید عالی است. با این حال، در زمان توسعه‌ی محلی روی Mac و Windows، به جای Docker از `npm run dev` استفاده کنید تا عملکرد بهتری داشته باشید. برای اطلاعات بیشتر درباره‌ی بهینه‌سازی توسعه‌ی محلی، [این بخش](../../../docs/app/guides/local-development) را ببینید.

### نمونه‌ها

مثال‌های زیر بهترین شیوه‌ها برای کانتینری کردن برنامه‌های Next.js را نشان می‌دهند:

-   [Docker Standalone Output](https://github.com/vercel/next.js/tree/canary/examples/with-docker) - با استفاده از `output: "standalone"`، یک image Docker کم‌حجم و آماده‌ی تولید بسازید که فقط شامل فایل‌های مورد نیاز و وابستگی‌های runtime است.
-   [Docker Export Output](https://github.com/vercel/next.js/tree/canary/examples/with-docker-export-output) - با استفاده از `output: "export"`، یک برنامه‌ی کاملاً استاتیک Next.js تولید کنید که می‌تواند از یک کانتینر سبک یا هر محیط میزبانی استاتیک دیگری سرو شود.
-   [Docker Multi-Environment](https://github.com/vercel/next.js/tree/canary/examples/with-docker-multi-env) - پیکربندی‌های Docker جداگانه برای محیط‌های توسعه، staging و تولید را با متغیرهای متفاوت مدیریت کنید.

همچنین، ارائه‌دهندگان میزبانی راهنماهای مخصوص Next.js ارائه می‌دهند:

-   [DigitalOcean](https://github.com/nextjs/deploy-digitalocean)
-   [Fly.io](https://github.com/nextjs/deploy-fly)
-   [Google Cloud Run](https://github.com/nextjs/deploy-google-cloud-run)
-   [Render](https://github.com/nextjs/deploy-render)
-   [SST](https://github.com/nextjs/deploy-sst)
