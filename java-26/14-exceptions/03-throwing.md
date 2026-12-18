---
title: "پرتاب کردن استثناها"
section: "استثناها"
document: "Java"
order: 3
---

# پرتاب کردن استثناها

از دستور `throw` برای پرتاب کردن استثنا استفاده کنید. با `throws` در اعلان متد، Checked Exception را اعلام کنید.

### پرتاب استثنا

```java
public void withdraw(double amount) {
    if (amount > balance) {
        throw new IllegalArgumentException("موجودی کافی نیست");
    }
    balance -= amount;
}
```

### اعلام throws

```java
public void readFile(String path) throws FileNotFoundException, IOException {
    FileInputStream fis = new FileInputStream(path);
    // ...
}
```

### پرتاب مجدد

```java
try {
    riskyOperation();
} catch (Exception e) {
    log(e);
    throw e; // مجدد پرتاب
}
```

### استثنای سفارشی

```java
// Checked Exception
public class InsufficientFundsException extends Exception {
    public InsufficientFundsException(String message) {
        super(message);
    }
}

// Unchecked Exception
public class InsufficientFundsException extends RuntimeException {
    public InsufficientFundsException(String message) {
        super(message);
    }
}
```
