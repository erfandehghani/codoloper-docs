---
title: "استایل شیت های خارجی"
section: "استایل دهی با CSS"
document: "Next JS"
order: 4
---

# استایل شیت های خارجی

استایل‌شیت‌های منتشر شده توسط پکیج‌های خارجی را می‌توان در هر جای پوشه `app`، از جمله کامپوننت‌های هم‌مکان (Colocated components)، ایمپورت کرد:

```javascript
// app/layout.tsx
import 'bootstrap/dist/css/bootstrap.css'
 
export default function RootLayout({
  children,
}: {
  children: React.ReactNode
}) {
  return (
    <html lang="en">
      <body className="container">{children}</body>
    </html>
  )
}
```

**نکته:** در **React 19**، می‌توانید مستقیماً از تگ `<link rel="stylesheet" href="..." />` نیز استفاده کنید. برای اطلاعات بیشتر، مستندات `link` در React را مطالعه کنید.
