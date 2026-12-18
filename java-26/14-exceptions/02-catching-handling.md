---
title: "گرفتن و مدیریت استثناها"
section: "استثناها"
document: "Java"
order: 2
---

# گرفتن و مدیریت استثناها

بلاک‌های `try-catch-finally` برای مدیریت استثناها استفاده می‌شوند.

### بلوک try-catch

```java
try {
    int result = 10 / 0;
} catch (ArithmeticException e) {
    System.out.println("خطا: " + e.getMessage());
}
```

### چند catch

```java
try {
    // کد خطرناک
} catch (FileNotFoundException e) {
    System.out.println("فایل یافت نشد");
} catch (IOException e) {
    System.out.println("خطای ورودی/خروجی");
} catch (Exception e) {
    System.out.println("خطای عمومی");
}
```

### چند Exception در یک catch (Java 7+)

```java
try {
    // ...
} catch (FileNotFoundException | IOException e) {
    System.out.println("خطای فایل یا ورودی/خروجی");
}
```

### بلوک finally

```java
try {
    FileInputStream fis = new FileInputStream("file.txt");
    // استفاده از fis
} catch (FileNotFoundException e) {
    e.printStackTrace();
} finally {
    // همیشه اجرا می‌شود (حتی اگر استثنا رخ دهد)
    System.out.println("تمام شد");
}
```

### فایل با try-with-resources (Java 7+)

```java
try (FileInputStream fis = new FileInputStream("file.txt")) {
    // استفاده از fis
} // fis خودکار بسته می‌شود حتی اگر استثنا رخ دهد
```

### بازنویسی استثنا

```java
try {
    throw new IOException("مشکل");
} catch (IOException e) {
    throw new RuntimeException("خطا در پردازش", e); // بسته‌بندی
}
```
