+++
authors = "Johnny"
title = "PyTorch 张量操作详解"
date = "2026-10-29"
tags = [
    "python",
    "pytorch",
]
+++

下面用示例和运行结果介绍 `torch.gather`、`torch.triu` 和 `masked_fill`，并梳理容易出错的地方。

## 1. `torch.gather`

沿指定维度取值。索引张量中的每个位置决定输出中对应元素从哪里取。

```python
torch.gather(input, dim, index)
```

- `input` 是源张量。
- `dim` 指定沿哪个维度取值。
- `index` 是保存索引的 `torch.long` 张量。
- **输出形状与 `index` 相同。**

`input` 和 `index` 的维数必须相同，两者之间不会自动广播。除 `dim` 外，`index` 每个维度的长度都不能超过 `input` 对应维度的长度。

### 从每一行选取元素

```python
import torch

x = torch.tensor([
    [10, 11, 12],
    [20, 21, 22],
])

index = torch.tensor([
    [2, 1],
    [0, 2],
])

result = torch.gather(x, dim=1, index=index)
print(result)
```

输出为

```text
tensor([[12, 11],
        [20, 22]])
```

因为指定了 `dim=1`，所以在每行中按列号取值。第 0 行选第 2、1 列，得到 `[12, 11]`。第 1 行选第 0、2 列，得到 `[20, 22]`。结果和 `index` 的形状都是 `(2, 2)`。

### 取出每个样本对应目标类别的分数

```python
logits = torch.tensor([
    [0.1, 0.8, 0.1],
    [0.7, 0.2, 0.1],
])  # Shape: (batch_size=2, num_classes=3)

labels = torch.tensor([1, 0])  # One class index per sample

selected_scores = logits.gather(dim=1, index=labels.unsqueeze(1))
selected_scores = selected_scores.squeeze(1)

print(selected_scores)
```

输出为

```text
tensor([0.8000, 0.7000])
```

`labels.unsqueeze(1)` 把形状从 `(2,)` 变成 `(2, 1)`，使标签和 `logits` 维数相同。取出的分数形状为 `(2, 1)`，用 `squeeze(1)` 去掉长度为 1 的维度后，就得到 `(2,)`。

### 常见问题

- 索引是整数位置，通常使用 `torch.long`，不能用布尔条件代替。
- 如果希望每行只取一个值，索引也要相应地设成每行一个位置。
- 对形状为 `(batch_size, num_classes)` 的张量，`dim=1` 在样本内部选类别，`dim=0` 则沿批次维度取值。
- 与一般高级索引相比，`gather` 沿选定的一个维度取值，并保留索引张量的形状。

## 2. `torch.triu`

保留矩阵的上三角区域，其余元素置零。输入可以是二维矩阵，也可以是形如 `(batch_size, rows, columns)` 的一批矩阵。

```python
torch.triu(input, diagonal=0)
```

`diagonal` 指定边界对角线，默认值 `0` 表示主对角线。第 `i` 行、第 `j` 列的元素满足下式时保留，否则置零。

```text
j - i >= diagonal
```

### 保留主对角线及上方元素

```python
import torch

x = torch.tensor([
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9],
])

print(torch.triu(x))
```

输出为

```text
tensor([[1, 2, 3],
        [0, 5, 6],
        [0, 0, 9]])
```

### 调整对角线

先将边界向上移一条对角线。

```python
print(torch.triu(x, diagonal=1))
```

```text
tensor([[0, 2, 3],
        [0, 0, 6],
        [0, 0, 0]])
```

主对角线被置零，只留下它上方的元素。若将边界向下移一条对角线，则会多保留一条。

```python
print(torch.triu(x, diagonal=-1))
```

```text
tensor([[1, 2, 3],
        [4, 5, 6],
        [0, 8, 9]])
```

| `diagonal` | 保留区域 |
|---:|---|
| `1` | 主对角线严格上方 |
| `0` | 主对角线及其上方 |
| `-1` | 额外保留主对角线下方的第一条对角线 |

### 构造因果注意力掩码

自回归模型中的每个位置都不应该看到未来的位置。用布尔上三角矩阵可以标出这些位置。

```python
seq_len = 4
future_mask = torch.triu(
    torch.ones(seq_len, seq_len, dtype=torch.bool),
    diagonal=1,
)

print(future_mask)
```

```text
tensor([[False,  True,  True,  True],
        [False, False,  True,  True],
        [False, False, False,  True],
        [False, False, False, False]])
```

这里的 `True` 表示要遮挡的未来位置。用 `diagonal=1` 可以让每个位置仍然看到自己。

### 常见问题

- `triu` 将选区外的元素置零，张量的形状保持不变。
- 布尔输入被置零的位置为 `False`，正好可以用来构造掩码。
- 正的 `diagonal` 把边界向上移，负值则保留主对角线下方的更多元素。

## 3. `Tensor.masked_fill`

把布尔掩码中值为 `True` 的位置替换为指定的值。

```python
output = input.masked_fill(mask, value)
```

`input` 是输入张量，`mask` 是可以广播到输入形状的布尔张量，`value` 是填充值。返回值是一个新张量。需要原地修改时可用 `input.masked_fill_(mask, value)`。

### 替换选中的元素

```python
import torch

x = torch.tensor([
    [1.0, 2.0, 3.0],
    [4.0, 5.0, 6.0],
])

mask = torch.tensor([
    [False, True,  False],
    [True,  False, False],
])

result = x.masked_fill(mask, value=-1.0)

print(result)
```

```text
tensor([[ 1., -1.,  3.],
        [-1.,  5.,  6.]])
```

只有掩码为 `True` 的位置变成了 `-1`，其余位置保留原值。

### 用 `triu` 和 `masked_fill` 处理注意力分数

在 softmax 之前把禁止访问的位置设成负无穷，可以让这些位置的注意力权重变成零。

```python
scores = torch.tensor([
    [1.0, 2.0, 3.0, 4.0],
    [1.0, 2.0, 3.0, 4.0],
    [1.0, 2.0, 3.0, 4.0],
    [1.0, 2.0, 3.0, 4.0],
])

seq_len = scores.size(-1)
future_mask = torch.triu(
    torch.ones(seq_len, seq_len, dtype=torch.bool),
    diagonal=1,
)

masked_scores = scores.masked_fill(future_mask, float("-inf"))
print(masked_scores)
```

```text
tensor([[1., -inf, -inf, -inf],
        [1., 2., -inf, -inf],
        [1., 2., 3., -inf],
        [1., 2., 3., 4.]])
```

掩码形状为 `(seq_len, seq_len)`。对于形状为 `(batch_size, num_heads, seq_len, seq_len)` 的分数张量，它会沿批次维度和注意力头维度广播。

### 常见问题

- `True` 在这里表示替换。有些选择操作用 `True` 表示保留，容易混淆。
- 掩码必须是布尔类型，只要能广播到输入形状即可。
- `masked_fill` 返回新张量，`masked_fill_` 会修改原张量。
- `-inf` 适合在 softmax 前屏蔽分数。每行至少要留一个有效位置，避免出现 `NaN`。

## 快速对照

| 操作 | 用途 | 关键行为 |
|---|---|---|
| `torch.gather` | 沿一个维度按索引取值 | 结果形状与 `index` 相同 |
| `torch.triu` | 保留上三角区域 | 其余元素变为零或 `False` |
| `Tensor.masked_fill` | 按布尔掩码替换 | 把 `True` 处的元素改成 `value` |

## 官方文档

- [`torch.gather`](https://docs.pytorch.org/docs/stable/generated/torch.gather.html)
- [`torch.triu`](https://docs.pytorch.org/docs/stable/generated/torch.triu.html)
- [`Tensor.masked_fill`](https://docs.pytorch.org/docs/stable/generated/torch.Tensor.masked_fill.html)
