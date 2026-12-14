+++
authors = "Johnny"
title = "用 torch.scatter 按索引写入张量"
date = "2026-10-22"
tags = [
   "pytorch", "python"
]
+++

## 1. 函数和参数

`torch.scatter` 沿指定维度，把源张量 `src` 中的值写入 `index` 指定的位置。典型用途包括生成独热编码、构造稀疏矩阵，以及在序列模型和图神经网络中聚合特征。

```python

# In-place version (modifies the tensor itself)
tensor.scatter_(dim, index, src, reduce=None)

# Out-of-place version (returns a new tensor)
torch.scatter(input, dim, index, src, *, reduce=None)

```

- `dim` 指定按哪个维度索引。
- `index` 是存放目标位置的长整型张量。下面的例子里，它和 `src` 形状相同。
- `src` 提供要写入的值。填入固定值时也可以传标量。
- `reduce` 指定怎样合并写入同一位置的值，如相加或相乘。求和也可以直接使用 `scatter_add_`。

## 2. 两个例子

第一个例子沿 `dim=0` 写入，每一列中的索引指定要写到哪一行。第二个例子将类别标签转换成独热编码，沿 `dim=1` 在每行对应的类别列中填入 1。

```python

# Example 1: 2D Tensor Row/Column Filling

import torch

# 1. Create a target tensor filled with zeros
input_tensor = torch.zeros(3, 4)
print("Initial input_tensor:\n", input_tensor)

# 2. Prepare the index and src tensors
# The index tensor specifies the row indices for each column element when dim=0
index = torch.tensor([[0, 1, 2, 0],
                      [2, 0, 1, 2]])
src = torch.tensor([[1, 2, 3, 4],
                    [5, 6, 7, 8]])

# 3. Perform scatter along dim=0 (Row-wise alignment)
output = input_tensor.scatter_(dim=0, index=index, src=src)
print("Result after scatter_:\n", output)

# Example 2: Classic Application – Generating One-Hot Encodings

# Assume batch_size = 3 and the number of classes = 5
batch_size, num_classes = 3, 5
labels = torch.tensor([1, 4, 3])  # Target class indices

# Create an all-zero matrix
one_hot = torch.zeros(batch_size, num_classes)

# Use scatter_ to fill 1s
# dim=1 means we fill values along the column axis based on the positions in labels
one_hot.scatter_(dim=1, index=labels.unsqueeze(1), value=1)

print("One-hot Result:\n", one_hot)

```

## 3. 相关操作

- 多个值写入同一个位置时，`scatter_` 可能出现覆盖。用 `scatter_add_` 可以把这些值加起来。
- `scatter_reduce_` 可以指定 `sum`、`prod`、`mean`、`amax`、`amin` 等聚合方式。
- `gather` 按索引读取数据，`scatter` 按索引写入数据。两者在反向传播中也密切相关。
