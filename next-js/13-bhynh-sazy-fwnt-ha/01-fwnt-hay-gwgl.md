---
title: "فونت های گوگل"
section: "بهینه سازی فونت ها"
document: "Next JS"
order: 1
---

# فونت های گوگل

می‌توانید هر Google Font را به‌صورت خودکار self-host کنید. فونت‌ها به‌عنوان assetهای static قرار داده می‌شوند و از همان دامنه‌ی deploy شما serve می‌شوند:

```tsx
import { Geist } from 'next/font/google'

const geist = Geist({
  subsets: ['latin'],
})

export default function RootLayout({
  children,
}: {
  children: React.ReactNode
}) {
  return (
    <html lang="en" className={geist.className}>
      <body>{children}</body>
    </html>
  )
}
```

استفاده از **variable fonts** برای بهترین پرفورمنس و انعطاف‌پذیری توصیه می‌شود. اگر نمی‌توانید از variable font استفاده کنید، باید weight را مشخص کنید:

```tsx
import { Roboto } from 'next/font/google'

const roboto = Roboto({
  weight: '400',
  subsets: ['latin'],
})

export default function RootLayout({
  children,
}: {
  children: React.ReactNode
}) {
  return (
    <html lang="en" className={roboto.className}>
      <body>{children}</body>
    </html>
  )
}
```
