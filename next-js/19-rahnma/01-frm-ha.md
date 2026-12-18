---
title: " فرم ها"
section: "راهنما"
document: "Next JS"
order: 1
---

#  فرم ها

## نحوه ساخت فرم‌ها با Server Actions

**آخرین به‌روزرسانی: ۲۳ ژوئن ۲۰۲۶**

توابع **React Server Actions** در واقع Server Functionهایی هستند که روی سرور اجرا می‌شوند. برای مدیریت ارسال فرم‌ها، می‌توان آن‌ها را درون Server Componentها و Client Componentها فراخوانی کرد. این راهنما نحوه ساخت فرم در Next.js با استفاده از Server Actions را به شما آموزش می‌دهد.

> **نکته امنیتی:** همیشه احراز هویت (Authentication) و سطح دسترسی (Authorization) را درون خودِ Server Action بررسی کنید؛ حتی اگر آن فرم فقط در یک صفحه احراز هویت‌شده رندر شود.

### نحوه کار (How it works)

ری‌اکت تگ `<form>` در HTML را توسعه داده است تا امکان فراخوانی Server Actions از طریق ویژگی (attribute) `action` فراهم شود.

هنگامی که Server Action در یک فرم استفاده می‌شود، تابع به‌صورت خودکار شیء `FormData` را دریافت می‌کند. شما می‌توانید با استفاده از متدهای بومی `FormData` مقادیر را استخراج کنید:

**فایل: `app/invoices/page.tsx`**

```
import { auth } from '@/lib/auth'
 
export default function Page() {
  async function createInvoice(formData: FormData) {
    'use server'
 
    const session = await auth()
    if (!session?.user) {
      throw new Error('Unauthorized')
    }
 
    const rawFormData = {
      customerId: formData.get('customerId'),
      amount: formData.get('amount'),
      status: formData.get('status'),
    }
 
    // تغییر/ذخیره داده‌ها (mutate data)
    // به‌روزرسانی کش (revalidate the cache)
  }
 
  return <form action={createInvoice}>...</form>
}
```

> **خوب است بدانید:** هنگام کار با فرم‌هایی که فیلدهای متعددی دارند، می‌توانید از `Object.fromEntries(formData)` استفاده کنید. توجه داشته باشید که شیء حاصل ممکن است حاوی ویژگی‌های اضافی با پیشوند `$ACTION_` باشد.

### ارسال آرگومان‌های اضافی (Passing additional arguments)

برای ارسال آرگومان‌های اضافی (خارج از فیلدهای فرم) به یک Server Function، می‌توانید از متد `bind` در جاوااسکریپت استفاده کنید. به عنوان مثال، برای ارسال `userId` به تابع `updateUser`:

**فایل: `app/client-component.tsx`**

```
'use client'
 
import { updateUser } from './actions'
 
export function UserProfile({ userId }: { userId: string }) {
  const updateUserWithId = updateUser.bind(null, userId)
 
  return (
    <form action={updateUserWithId}>
      <input type="text" name="name" />
      <button type="submit">Update User Name</button>
    </form>
  )
}
```

تابع سرور، `userId` را به عنوان یک آرگومان اضافی دریافت خواهد کرد:

**فایل: `app/actions.ts`**

```
'use server'
 
export async function updateUser(userId: string, formData: FormData) {}
```

> **خوب است بدانید:**
> 
> -   راه جایگزین، ارسال آرگومان‌ها از طریق فیلدهای مخفی فرم است (مانند `<input type="hidden" name="userId" value={userId} />`). اما این مقدار بخشی از HTML رندرشده خواهد بود و کدگذاری (Encode) نمی‌شود.
>     
> -   متد `bind` هم در Server Componentها و هم Client Componentها کار می‌کند و از **Progressive Enhancement** پشتیبانی می‌نماید.
>     

### اعتبارسنجی فرم (Form validation)

فرم‌ها را می‌توان هم در سمت کلاینت و هم در سمت سرور اعتبارسنجی کرد:

-   **سمت کلاینت:** برای اعتبارسنجی‌های پایه می‌توانید از ویژگی‌های استاندارد HTML مانند `required` یا `type="email"` استفاده کنید.
    
-   **سمت سرور:** می‌توانید از کتابخانه‌هایی مانند **Zod** برای اعتبارسنجی فیلدها استفاده کنید.
    

**فایل: `app/actions.ts`**

```
'use server'
 
import { z } from 'zod'
 
const schema = z.object({
  email: z.string({
    invalid_type_error: 'Invalid Email',
  }),
})
 
export default async function createUser(formData: FormData) {
  const validatedFields = schema.safeParse({
    email: formData.get('email'),
  })
 
  // اگر داده‌ها نامعتبر بودند، بازگشت زودهنگام
  if (!validatedFields.success) {
    return {
      errors: validatedFields.error.flatten().fieldErrors,
    }
  }
 
  // تغییر/ذخیره داده‌ها
}
```

### خطاهای اعتبارسنجی (Validation errors)

برای نمایش پیام‌ها یا خطاهای اعتبارسنجی، کامپوننتی که فرم را تعریف می‌کند به یک Client Component تبدیل کرده و از هوک `useActionState` استفاده کنید.

هنگام استفاده از `useActionState`، ساختار ورودی‌های تابع سرور تغییر کرده و اولین آرگومان آن `prevState` یا `initialState` خواهد بود:

**فایل: `app/actions.ts`**

```
'use server'
 
import { z } from 'zod'
 
export async function createUser(initialState: any, formData: FormData) {
  const validatedFields = schema.safeParse({
    email: formData.get('email'),
  })
  // ...
}
```

سپس می‌توانید پیام خطا را بر اساس وضعیت (state) به‌صورت شرطی رندر کنید:

**فایل: `app/ui/signup.tsx`**

```
'use client'
 
import { useActionState } from 'react'
import { createUser } from '@/app/actions'
 
const initialState = {
  message: '',
}
 
export function Signup() {
  const [state, formAction, pending] = useActionState(createUser, initialState)
 
  return (
    <form action={formAction}>
      <label htmlFor="email">Email</label>
      <input type="text" id="email" name="email" required />
      {/* ... */}
      <p aria-live="polite">{state?.message}</p>
      <button disabled={pending}>Sign up</button>
    </form>
  )
}
```

### وضعیت در حال انتظار / لودینگ (Pending states)

هوک `useActionState` یک مقدار بولین به نام `pending` برمی‌گرداند که می‌توان از آن برای نمایش نشانگر بارگذاری (Loading) یا غیرفعال کردن دکمه ثبت فرم در زمان اجرای اکشن استفاده کرد:

**فایل: `app/ui/signup.tsx`**

```
'use client'
 
import { useActionState } from 'react'
import { createUser } from '@/app/actions'
 
export function Signup() {
  const [state, formAction, pending] = useActionState(createUser, initialState)
 
  return (
    <form action={formAction}>
      {/* سایر المان‌های فرم */}
      <button disabled={pending}>Sign up</button>
    </form>
  )
}
```

روش جایگزین، استفاده از هوک `useFormStatus` است. هنگام استفاده از این هوک، باید یک کامپوننت مجزا برای رندر نشانگر بارگذاری بسازید:

**فایل: `app/ui/button.tsx`**

```
'use client'
 
import { useFormStatus } from 'react-dom'
 
export function SubmitButton() {
  const { pending } = useFormStatus()
 
  return (
    <button disabled={pending} type="submit">
      Sign Up
    </button>
  )
}
```

سپس کامپوننت `SubmitButton` را درون فرم قرار دهید:

**فایل: `app/ui/signup.tsx`**

```
import { SubmitButton } from './button'
import { createUser } from '@/app/actions'
 
export function Signup() {
  return (
    <form action={createUser}>
      {/* سایر المان‌های فرم */}
      <SubmitButton />
    </form>
  )
}
```

> **خوب است بدانید:** در React 19، هوک `useFormStatus` کلیدهای بیشتری مانند `data` ،`method` و `action` را در شیء خروجی ارائه می‌دهد. در نسخه‌های قبلی، تنها کلید `pending` در دسترس است.

### به‌روزرسانی‌های خوش‌بینانه (Optimistic updates)

می‌توانید از هوک `useOptimistic` در ری‌اکت استفاده کنید تا قبل از اتمام اجرای تابع سرور، رابط کاربری (UI) را به‌صورت خوش‌بینانه به‌روزرسانی کنید:

**فایل: `app/page.tsx`**

```
'use client'
 
import { useOptimistic } from 'react'
import { send } from './actions'
 
type Message = {
  message: string
}
 
export function Thread({ messages }: { messages: Message[] }) {
  const [optimisticMessages, addOptimisticMessage] = useOptimistic<
    Message[],
    string
  >(messages, (state, newMessage) => [...state, { message: newMessage }])
 
  const formAction = async (formData: FormData) => {
    const message = formData.get('message') as string
    addOptimisticMessage(message)
    await send(message)
  }
 
  return (
    <div>
      {optimisticMessages.map((m, i) => (
        <div key={i}>{m.message}</div>
      ))}
      <form action={formAction}>
        <input type="text" name="message" />
        <button type="submit">Send</button>
      </form>
    </div>
  )
}
```

### المان‌های تو در توی فرم (Nested form elements)

می‌توانید Server Actions را در المان‌های داخلی `<form>` مانند `<button>` ،`<input type="submit">` و `<input type="image">` فراخوانی کنید. این المان‌ها پروپ `formAction` یا handle‌کننده‌های رویداد را می‌پذیرند.

این ویژگی زمانی مفید است که بخواهید چند Server Action مختلف را درون یک فرم داشته باشید (مثلاً دکمه‌ای برای «ذخیره پیش‌نویس» در کنار دکمه «انتشار»).

### ارسال برنامه‌نویسی‌شده فرم (Programmatic form submission)

می‌توانید ارسال فرم را با استفاده از متد `requestSubmit()` به‌صورت برنامه‌نویسی‌شده (کدنویسی) تحریک کنید. به عنوان مثال، اگر کاربر کلیدهای میانبر `⌘ + Enter` را فشار دهد، می‌توانید رویداد `onKeyDown` را شنود کنید:

**فایل: `app/entry.tsx`**

```
'use client'
 
export function Entry() {
  const handleKeyDown = (e: React.KeyboardEvent<HTMLTextAreaElement>) => {
    if (
      (e.ctrlKey || e.metaKey) &&
      (e.key === 'Enter' || e.key === 'NumpadEnter')
    ) {
      e.preventDefault()
      e.currentTarget.form?.requestSubmit()
    }
  }
 
  return (
    <div>
      <textarea name="entry" rows={20} required onKeyDown={handleKeyDown} />
    </div>
  )
}
```

این کار باعث ارسال نزدیک‌ترین فرم والد (`<form>`) شده و Server Function مربوطه را اجرا می‌کند.
