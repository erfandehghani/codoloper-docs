---
title: "دستورات break و continue"
section: "ابزارهای بیشتر کنترل جریان"
document: "Python"
order: 4
---

# دستورات break و continue

دستور `break` از داخلی‌ترین حلقه `for` یا `while` خارج می‌شود:

```pycon
>>> for n in range(2, 10):
...     for x in range(2, n):
...         if n % x == 0:
...             print(f"{n} equals {x} * {n//x}")
...             break
...
4 equals 2 * 2
6 equals 2 * 3
8 equals 2 * 4
9 equals 3 * 3
```

دستور `continue` با تکرار بعدی حلقه ادامه می‌دهد:

```pycon
>>> for num in range(2, 10):
...     if num % 2 == 0:
...         print(f"Found an even number {num}")
...         continue
...     print(f"Found an odd number {num}")
...
Found an even number 2
Found an odd number 3
Found an even number 4
Found an odd number 5
Found an even number 6
Found an odd number 7
Found an even number 8
Found an odd number 9
```
