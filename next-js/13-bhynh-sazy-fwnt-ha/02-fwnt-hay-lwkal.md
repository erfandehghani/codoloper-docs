---
title: "فونت های لوکال"
section: "بهینه سازی فونت ها"
document: "Next JS"
order: 2
---

# فونت های لوکال

برای استفاده از فونت local، `localFont` را از `next/font/local` import کرده و مسیر فایل فونت را در `src` مشخص کنید:

```tsx
import localFont from 'next/font/local'

const myFont = localFont({
  src: './my-font.woff2',
})

export default function RootLayout({
  children,
}: {
  children: React.ReactNode
}) {
  return (
    <html lang="en" className={myFont.className}>
      <body>{children}</body>
    </html>
  )
}
```

اگر می‌خواهید چند فایل برای یک font family استفاده کنید، `src` می‌تواند یک array باشد:

```js
const roboto = localFont({
  src: [
    {
      path: './Roboto-Regular.woff2',
      weight: '400',
      style: 'normal',
    },
    {
      path: './Roboto-Italic.woff2',
      weight: '400',
      style: 'italic',
    },
    {
      path: './Roboto-Bold.woff2',
      weight: '700',
      style: 'normal',
    },
    {
      path: './Roboto-BoldItalic.woff2',
      weight: '700',
      style: 'italic',
    },
  ],
})
```
