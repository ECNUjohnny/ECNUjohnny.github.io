+++
date = "2026-09-17"
author = "Johnny"
title = "用 sscanf 连续读取多组数字"
tags = ["c++"]
+++

给定字符串 `"1/2/3 1/2/3 1/2/3"`，可以用 `sscanf` 每次读取三个整数，再把起始位置移到下一组。

```cpp
const char *str = "1/2/3 1/2/3 1/2/3";
int a, b, c;
int offset = 0, chars = 0;

while (sscanf(str + offset, "%d/%d/%d%n", &a, &b, &c, &chars) == 3)
{
    offset += chars;
}
```

`%n` 把本次扫描已消耗的字符数写入 `chars`，其中包括被跳过的空白字符。它本身不计入成功赋值的个数。

`%d` 会跳过空格、制表符等前导空白。遇到斜杠一类的分隔符，需要在格式字符串中明确写出。
