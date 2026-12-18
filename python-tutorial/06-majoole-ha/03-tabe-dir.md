---
title: "تابع dir()"
section: "ماژول‌ها"
document: "Python"
order: 3
---

# تابع dir()

تابع داخلی `dir()` برای فهمیدن اینکه یک ماژول چه نام‌هایی را تعریف می‌کند استفاده می‌شود. این یک لیست مرتب از رشته‌ها برمی‌گرداند:

```pycon
>>> import fibo, sys
>>> dir(fibo)
['__name__', 'fib', 'fib2']
>>> dir(sys)
['__breakpointhook__', '__displayhook__', '__doc__', '__excepthook__',
 '__interactivehook__', '__loader__', '__name__', '__package__', '__spec__',
 '__stderr__', '__stdin__', '__stdout__', '__unraisablehook__', ...]
```

بدون آرگومان‌ها، `dir()` نام‌هایی را که در حال حاضر تعریف کرده‌اید لیست می‌کند:

```pycon
>>> a = [1, 2, 3, 4, 5]
>>> import fibo
>>> fib = fibo.fib
>>> dir()
['__builtins__', '__name__', 'a', 'fib', 'fibo', 'sys']
```

توجه کنید که تمام انواع نام‌ها را لیست می‌کند: متغیرها، ماژول‌ها، توابع و غیره.

`dir()` نام توابع و متغیرهای داخلی را لیست نمی‌کند. اگر لیستی از آن‌ها می‌خواهید، در ماژول استاندارد `builtins` تعریف شده‌اند:

```pycon
>>> import builtins
>>> dir(builtins)
['ArithmeticError', 'AssertionError', 'AttributeError', 'BaseException',
 'BlockingIOError', 'BrokenPipeError', 'BufferError', 'BytesWarning',
 'ChildProcessError', 'ConnectionAbortedError', 'ConnectionError',
 'ConnectionRefusedError', 'ConnectionResetError', 'DeprecationWarning',
 'EOFError', 'Ellipsis', 'EnvironmentError', 'Exception', 'False',
 'FileExistsError', 'FileNotFoundError', 'FloatingPointError', ...]
```
