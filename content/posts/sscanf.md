+++

date = "2026-09-17"
author = "Johnny"
title = "sscanf"
tags = ["c++"]

+++

```cpp
const char *str = "1/2/3 1/2/3 1/2/3";
int a, b, c;
int offset = 0, chars = 0;

while (sscanf(str + offset, "%d/%d/%d%n", &a, &b, &c, &chars) == 3)
{
    offset += chars;
}
```

-------

The loop reads three integers at a time and advances the starting position to the next group.

`%n` records the number of characters consumed by the current call to `sscanf`, including skipped whitespace. It does not count toward the number of successful assignments.

`%d` skips leading whitespace such as spaces and tabs. Include separators such as slashes explicitly in the format string.
