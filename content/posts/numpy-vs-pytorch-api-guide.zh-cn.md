---
title: "NumPy 与 PyTorch 常用 API 对照指南"
date: 2026-10-10
slug: "numpy-vs-pytorch-api-guide"
description: "对比 NumPy 和 PyTorch 的广播、索引、变形、统计、内存共享和自动微分等常用操作。"
tags: ["Python", "NumPy", "PyTorch"]
draft: false
---

如果你熟悉 NumPy 数组的创建、索引、变形和计算，学起 PyTorch 张量会很快。两者处理多维数据的接口十分相似。

移植代码时，直接把 `np` 换成 `torch` 容易踩坑。即使函数同名，默认数据类型、返回值、内存共享方式和统计量的定义也可能有差别。使用 PyTorch 时，还要考虑设备和自动微分。

本文对照普通 NumPy 数组和稠密 PyTorch 张量的常用操作，范围限于两个库共有的数组运算。示例假定 PyTorch 支持用 `correction` 参数计算方差和标准差，并沿用默认浮点类型。

```python
import numpy as np
import torch
```

表格中的 `a` 和 `b` 表示 NumPy 数组，`t` 和 `u` 表示 PyTorch 张量。各个例子可以独立阅读。

## 1. 核心对象与基本属性

NumPy 的核心对象是 `ndarray`，PyTorch 的核心对象是 `Tensor`。

```python
a = np.array([[1, 2, 3], [4, 5, 6]])
t = torch.tensor([[1, 2, 3], [4, 5, 6]])
```

| 用途 | NumPy | PyTorch |
|---|---|---|
| 核心类型 | `np.ndarray` | `torch.Tensor` |
| 形状 | `a.shape` | `t.shape` 或 `t.size()` |
| 维数 | `a.ndim` | `t.ndim` 或 `t.dim()` |
| 元素总数 | `a.size` | `t.numel()` |
| 指定维度的长度 | `a.shape[0]` | `t.shape[0]` 或 `t.size(0)` |
| 数据类型 | `a.dtype` | `t.dtype` |
| 从单元素对象中取出 Python 标量 | `a.item()` | `t.item()` |
| 转换成 Python 列表 | `a.tolist()` | `t.tolist()` |
| 设备 | 普通数组位于 CPU 上 | `t.device` |
| 梯度跟踪 | 没有内置的对应功能 | `t.requires_grad` |

特别留意 `size` 的含义。

```python
a.size       # 6: total element count

t.size()     # torch.Size([2, 3]): shape
t.numel()    # 6: total element count
```

PyTorch 张量能在 CUDA GPU 等受支持的加速器上运算，也能加入计算图以便自动微分。普通 NumPy 数组没有直接提供这两项功能。

## 2. 创建数组和张量

| 用途 | NumPy | PyTorch |
|---|---|---|
| 从列表创建 | `np.array([1, 2, 3])` | `torch.tensor([1, 2, 3])` |
| 尽量复用已有数据 | `np.asarray(data)` | `torch.as_tensor(data)` |
| 全零 | `np.zeros((2, 3))` | `torch.zeros((2, 3))` |
| 全一 | `np.ones((2, 3))` | `torch.ones((2, 3))` |
| 填充指定值 | `np.full((2, 3), 7)` | `torch.full((2, 3), 7)` |
| 分配未初始化的存储空间 | `np.empty((2, 3))` | `torch.empty((2, 3))` |
| 单位矩阵 | `np.eye(3)` | `torch.eye(3)` |
| 按固定步长生成 | `np.arange(0, 10, 2)` | `torch.arange(0, 10, 2)` |
| 生成指定数量的等距点 | `np.linspace(0, 1, 5)` | `torch.linspace(0, 1, 5)` |
| 沿用形状和类型填零 | `np.zeros_like(a)` | `torch.zeros_like(t)` |
| 沿用形状和类型填一 | `np.ones_like(a)` | `torch.ones_like(t)` |
| 沿用形状和类型填指定值 | `np.full_like(a, 7)` | `torch.full_like(t, 7)` |

`empty` 不保证每个元素初始为零。读取数据前应先写入有效值。

`arange` 的终点不包含在区间内。需要精确控制浮点采样点个数时，建议用 `linspace`。两个库的 `linspace` 默认都包含两端，NumPy 还可设置 `endpoint=False` 排除终点，PyTorch 没有对应参数。

在 PyTorch 中创建张量时，还可以指定设备和梯度设置。

```python
t = torch.zeros(
    (2, 3),
    dtype=torch.float32,
    device="cpu",
    requires_grad=True,
)
```

## 3. 数据类型和转换

| 用途 | NumPy | PyTorch |
|---|---|---|
| 32 位浮点数 | `np.float32` | `torch.float32` |
| 64 位浮点数 | `np.float64` | `torch.float64` |
| 32 位整数 | `np.int32` | `torch.int32` |
| 64 位整数 | `np.int64` | `torch.int64` |
| 布尔值 | `np.bool_` | `torch.bool` |
| 转换为 float32 | `a.astype(np.float32)` | `t.to(torch.float32)` 或 `t.float()` |
| 转换为 int64 | `a.astype(np.int64)` | `t.to(torch.int64)` 或 `t.long()` |

### 默认浮点类型

```python
np.array([1.0, 2.0]).dtype
# dtype('float64')

torch.tensor([1.0, 2.0]).dtype
# torch.float32
```

同样，`np.zeros(...)` 默认使用 `float64`，`torch.zeros(...)` 使用 PyTorch 的默认浮点类型，通常是 `float32`。

对比结果或移植代码时，最好明确指定数据类型。

```python
a = np.array([1, 2, 3], dtype=np.float32)
t = torch.tensor([1, 2, 3], dtype=torch.float32)
```

两个库的类型提升规则有差异，特别是整数、浮点数和 Python 标量混合参与运算时，统一输入类型很有用。

### 整数的平均值

NumPy 会自动为整数数组计算浮点均值。

```python
np.array([1, 2, 3]).mean()
# 2.0
```

PyTorch 的 `mean` 需要浮点或复数输入，也可以显式指定合适的输出类型。

```python
t = torch.tensor([1, 2, 3])

# t.mean()  # Raises an error for this integer tensor.
t.float().mean()
# tensor(2.)
```

类型转换也会影响内存。`a.astype(...)` 默认复制数据，而在类型和设备已经匹配时，`t.to(...)` 可以直接返回原张量。

## 4. 索引、切片和布尔掩码

两者的基本索引语法几乎相同。

| 用途 | NumPy | PyTorch |
|---|---|---|
| 第一行 | `a[0]` | `t[0]` |
| 第二列 | `a[:, 1]` | `t[:, 1]` |
| 前两行 | `a[:2]` | `t[:2]` |
| 最后一行 | `a[-1]` | `t[-1]` |
| 沿第一维隔一个取一个 | `a[::2]` | `t[::2]` |
| 选取指定行 | `a[[0, 2]]` | `t[[0, 2]]` |
| 按布尔条件选择 | `a[a > 0]` | `t[t > 0]` |
| 按条件赋值 | `a[a < 0] = 0` | `t[t < 0] = 0` |
| 在开头插入一个维度 | `a[None, ...]` | `t[None, ...]` |

组合逐元素条件时使用 `&`、`|`、`~`，每个比较表达式分别加括号。

```python
a[(a > 0) & (a < 10)]
t[(t > 0) & (t < 10)]
```

Python 的 `and` 和 `or` 不会逐元素执行布尔运算。

### 负步长切片

NumPy 可以用负步长反转数组。

```python
a[::-1]
```

PyTorch 不支持 `t[::-1]`，可以用下面的方式反转。

```python
torch.flip(t, dims=[0])
```

内存行为也有区别。NumPy 的 `flip` 返回视图，`torch.flip` 则复制数据。

在两个库中，基本切片通常返回视图，用整数数组或布尔掩码做高级索引读取时通常得到副本。通过索引赋值（例如 `t[t < 0] = 0`）仍会改变原张量，也可能受到自动微分的限制。

## 5. `where` 和广播

两个库的三参数形式作用相同。

```python
np.where(condition, x, y)
torch.where(condition, x, y)
```

在每个位置，条件为真就选择 `x` 中的元素，否则选择 `y` 中的元素。PyTorch 要求 `condition` 为布尔张量。

**条件、`x` 和 `y` 的形状可以不同，但三者必须能广播到同一个形状。**

### 用一维条件选择二维输入

```python
condition = np.array([True, False, True])
x = np.array([[1, 2, 3], [4, 5, 6]])
y = np.array([10, 20, 30])

np.where(condition, x, y)
# array([[ 1, 20,  3],
#        [ 4, 20,  6]])
```

PyTorch 遵循相同的广播规则。

```python
condition = torch.tensor([True, False, True])
x = torch.tensor([[1, 2, 3], [4, 5, 6]])
y = torch.tensor([10, 20, 30])

torch.where(condition, x, y)
# tensor([[ 1, 20,  3],
#         [ 4, 20,  6]])
```

可以这样对齐三个形状。

```text
condition: (3,)
x:         (2, 3)
y:         (3,)
result:    (2, 3)
```

任意一个分支都可以是标量。

```python
np.where(np.array([True, False, True]), np.array([1, 2, 3]), 0)
torch.where(torch.tensor([True, False, True]), torch.tensor([1, 2, 3]), 0)
```

### 广播规则

从最右侧的维度开始向左比较。对应维度的长度必须相同，或者其中一个为 `1`。一方缺少的前导维度按长度 `1` 处理。

| 形状 A | 形状 B | 能否广播 | 结果形状 |
|---|---|---|---|
| `(2, 3)` | `(3,)` | 可以 | `(2, 3)` |
| `(2, 3)` | `(2, 1)` | 可以 | `(2, 3)` |
| `(3, 1)` | `(1, 4)` | 可以 | `(3, 4)` |
| `(2, 3)` | `(2,)` | 不可以 | 报错 |

例如，形状为 `(3,)` 的条件不能和形状为 `(2,)` 的分支一起广播。

```python
# Both calls raise an error because the shapes are incompatible.
# np.where(np.array([True, False, True]), [1, 2], [10, 20])
# torch.where(
#     torch.tensor([True, False, True]),
#     torch.tensor([1, 2]),
#     torch.tensor([10, 20]),
# )
```

即使所有条件都选择同一分支，两个分支的形状也必须兼容。传入 `where` 的 `x`、`y` 表达式都会在选择元素之前求值。

### 只向 `where` 传入条件

两个库都会返回一个元组，每个维度对应一个索引数组或张量。

```python
np.where(np.array([True, False, True]))
# (array([0, 2]),)

torch.where(torch.tensor([True, False, True]))
# (tensor([0, 2]),)
```

相关函数的默认返回格式略有不同。

| 用途 | NumPy | PyTorch |
|---|---|---|
| 按条件选择 | `np.where(c, x, y)` | `torch.where(c, x, y)` |
| 按维度分组的非零元素索引 | `np.nonzero(a)` | `torch.nonzero(t, as_tuple=True)` |
| 按元素分组的非零元素坐标 | `np.argwhere(a)` | `torch.nonzero(t)` |

最后一行讨论的是至少有一个维度的普通输入。零维输入的返回形状另有约定。

## 6. 改变形状、增减维度和转置

| 用途 | NumPy | PyTorch |
|---|---|---|
| 调整形状 | `a.reshape(2, 3)` | `t.reshape(2, 3)` |
| 自动推断一个维度 | `a.reshape(2, -1)` | `t.reshape(2, -1)` |
| 展平 | `a.flatten()` | `t.flatten()` |
| 尽可能不复制地展平 | `a.ravel()` | `t.reshape(-1)` |
| 插入一个维度 | `np.expand_dims(a, axis=0)` | `t.unsqueeze(0)` |
| 移除所有长度为 1 的维度 | `a.squeeze()` | `t.squeeze()` |
| 移除指定的长度为 1 的维度 | `a.squeeze(axis=1)` | `t.squeeze(dim=1)` |
| 交换两个维度 | `a.swapaxes(0, 1)` | `t.transpose(0, 1)` |
| 重新排列所有维度 | `a.transpose(2, 0, 1)` | `t.permute(2, 0, 1)` |
| 转置二维矩阵 | `a.T` | `t.T` |
| 移动一个维度 | `np.moveaxis(a, 0, -1)` | `torch.movedim(t, 0, -1)` |

### `transpose` 的不同含义

NumPy 的 `transpose` 可以指定所有轴的新顺序。PyTorch 的 `transpose` 每次交换两个维度，完整重排要用 `permute`。

```python
a = np.zeros((2, 3, 4))
t = torch.zeros((2, 3, 4))

a.transpose(2, 0, 1).shape   # (4, 2, 3)
t.permute(2, 0, 1).shape     # torch.Size([4, 2, 3])

t.transpose(0, 2).shape      # torch.Size([4, 3, 2])
```

为了方便迁移，建议只对二维矩阵使用 `.T`。对于更高维的张量，明确写出所需的维度顺序。

### PyTorch 的 `view` 和 `reshape`

`t.view(...)` 要求原有步幅允许创建新形状的视图。布局不兼容时它无法通过复制数据完成操作。

`t.reshape(...)` 会尽量返回视图，必要时可以复制数据。没有共享存储的硬性要求时，通常用它更方便。

```python
t = torch.arange(6).reshape(2, 3).transpose(0, 1)

t.reshape(-1)               # Works; may copy.
# t.view(-1)                # Fails for this layout.
t.contiguous().view(-1)     # Works after obtaining a contiguous layout.
```

NumPy 的 `a.view()` 用于创建视图，也可以重新解释数据类型或数组子类，功能与 PyTorch 改变形状的 `t.view(...)` 不同。

### 展平和压缩维度的边界情况

- NumPy 的 `flatten()` 总是复制。PyTorch 可能返回原张量、视图或副本。
- NumPy 的 `ravel()` 产生连续的一维数组。步幅允许时，PyTorch 的 `reshape(-1)` 可以返回不连续的一维视图。
- 指定给 `squeeze` 的维度长度不为 `1` 时，NumPy 会报错，PyTorch 则保留该维度。

## 7. 逐元素运算

这类接口在两个库之间最容易迁移。

| 用途 | NumPy | PyTorch |
|---|---|---|
| 四则运算 | `a + b`, `a - b`, `a * b`, `a / b` | 运算符相同 |
| 幂 | `a ** 2`, `np.power(a, 2)` | `t ** 2`, `torch.pow(t, 2)` |
| 绝对值 | `np.abs(a)` | `torch.abs(t)` |
| 平方根 | `np.sqrt(a)` | `torch.sqrt(t)` |
| 指数 | `np.exp(a)` | `torch.exp(t)` |
| 自然对数 | `np.log(a)` | `torch.log(t)` |
| 正弦和余弦 | `np.sin(a)`, `np.cos(a)` | `torch.sin(t)`, `torch.cos(t)` |
| 向下和向上取整 | `np.floor(a)`, `np.ceil(a)` | `torch.floor(t)`, `torch.ceil(t)` |
| 取最近的整数 | `np.round(a)` | `torch.round(t)` |
| 将数值限制在区间内 | `np.clip(a, 0, 1)` | `torch.clamp(t, 0, 1)` |
| 逐元素取最大值 | `np.maximum(a, b)` | `torch.maximum(t, u)` |
| 逐元素取最小值 | `np.minimum(a, b)` | `torch.minimum(t, u)` |
| 判断是否为 NaN | `np.isnan(a)` | `torch.isnan(t)` |
| 判断是否为有限值 | `np.isfinite(a)` | `torch.isfinite(t)` |
| 逐元素判断是否近似相等 | `np.isclose(a, b)` | `torch.isclose(t, u)` |
| 整体判断是否近似相等 | `np.allclose(a, b)` | `torch.allclose(t, u)` |

普通数组和张量的 `*` 表示逐元素相乘。矩阵乘法使用 `@`。

```python
a * b   # Elementwise multiplication.
a @ b   # Matrix multiplication.

t * u   # Elementwise multiplication.
t @ u   # Matrix multiplication.
```

## 8. 归约和统计量

NumPy 一般用 `axis` 指定归约维度，用 `keepdims` 控制是否保留该维度。PyTorch 通常用 `dim` 和 `keepdim`。

| 用途 | NumPy | PyTorch |
|---|---|---|
| 求和 | `a.sum(axis=0)` | `t.sum(dim=0)` |
| 平均值 | `a.mean(axis=0)` | `t.mean(dim=0)` |
| 乘积 | `a.prod(axis=0)` | `t.prod(dim=0)` |
| 只取最大值 | `a.max(axis=0)` | `torch.amax(t, dim=0)` |
| 只取最小值 | `a.min(axis=0)` | `torch.amin(t, dim=0)` |
| 最大值的索引 | `a.argmax(axis=0)` | `t.argmax(dim=0)` |
| 最小值的索引 | `a.argmin(axis=0)` | `t.argmin(dim=0)` |
| 分母为 N 的标准差 | `a.std(axis=0, ddof=0)` | `t.std(dim=0, correction=0)` |
| 分母为 N 的方差 | `a.var(axis=0, ddof=0)` | `t.var(dim=0, correction=0)` |
| 累积和 | `a.cumsum(axis=0)` | `t.cumsum(dim=0)` |
| 是否全为真 | `a.all(axis=0)` | `t.all(dim=0)` |
| 是否至少有一个为真 | `a.any(axis=0)` | `t.any(dim=0)` |

### 怎样理解 `axis=0` 和 `dim=0`？

它们指定要归约的维度。除非显式要求保留，该维度会从结果中消失。

```python
a = np.array([[1., 2., 3.], [4., 5., 6.]])
t = torch.tensor([[1., 2., 3.], [4., 5., 6.]])

a.sum(axis=0)   # array([5., 7., 9.])
t.sum(dim=0)    # tensor([5., 7., 9.])

a.sum(axis=1)   # array([6., 15.])
t.sum(dim=1)    # tensor([6., 15.])
```

对于这个二维输入，沿维度 0 归约会合并各行，每列得到一个值。沿维度 1 归约会合并各列，每行得到一个值。

如果后续还想沿同一轴广播，可以保留归约维度。

```python
a.sum(axis=1, keepdims=True).shape   # (2, 1)
t.sum(dim=1, keepdim=True).shape     # torch.Size([2, 1])
```

### `max` 和 `min` 的返回值

NumPy 的 `a.max(axis=1)` 只返回值。PyTorch 的 `t.max(dim=1)` 返回值和索引。

```python
values, indices = t.max(dim=1)
# values:  tensor([3., 6.])
# indices: tensor([2, 2])
```

只需要值时，可以这样写。

```python
t.max(dim=1).values
torch.amax(t, dim=1)
```

`torch.amax` 也能同时归约多个维度。当多个元素并列最大时，自动微分分配梯度的方式可能与 `max(dim=...)` 不同。

不传维度时，`t.max()` 只返回一个全局最大值。`min` 和 `amin` 也有类似区别。

### 标准差和方差的默认分母

NumPy 默认用 `ddof=0`，计算方差时分母为 N。PyTorch 默认用 `correction=1`，分母为 N 减 1。

```python
a = np.array([1., 2., 3.])
t = torch.tensor([1., 2., 3.])

a.std()                  # Approximately 0.8165.
t.std()                  # tensor(1.)
t.std(correction=0)       # Approximately 0.8165.
```

`var` 也有这一差异。需要匹配两边的结果时，应显式指定修正量。

### 偶数个元素的中位数

NumPy 取中间两个数的平均值，`torch.median` 返回其中较小的一个。

```python
np.median([1., 2., 3., 4.])
# 2.5

t = torch.tensor([1., 2., 3., 4.])
torch.median(t)
# tensor(2.)

torch.quantile(t, 0.5)
# tensor(2.5000)
```

对于受支持的浮点类型，`torch.quantile(t, 0.5)` 默认使用线性插值，偶数个元素时就能得到通常意义上的中位数。

## 9. 拼接、堆叠、拆分和重复

| 用途 | NumPy | PyTorch |
|---|---|---|
| 沿已有维度拼接 | `np.concatenate([a, b], axis=0)` | `torch.cat([t, u], dim=0)` |
| 沿新维度堆叠 | `np.stack([a, b], axis=0)` | `torch.stack([t, u], dim=0)` |
| 水平堆叠 | `np.hstack([a, b])` | `torch.hstack([t, u])` |
| 垂直堆叠 | `np.vstack([a, b])` | `torch.vstack([t, u])` |
| 切成指定份数（允许不等长） | `np.array_split(a, 3, axis=0)` | `torch.tensor_split(t, 3, dim=0)` |
| 重复单个元素或切片 | `np.repeat(a, 2, axis=0)` | `torch.repeat_interleave(t, 2, dim=0)` |
| 平铺整个输入 | `np.tile(a, (2, 3))` | `t.repeat(2, 3)` |
| 广播到目标形状 | `np.broadcast_to(a, shape)` | `t.expand(shape)` |

### 拼接保持维数，堆叠新增维度

假设两个输入的形状都是 `(2, 3)`，结果如下。

```text
concatenate / cat along dimension 0 -> (4, 3)
stack along dimension 0             -> (2, 2, 3)
```

`stack` 要求输入形状相同。对普通非空输入，`cat` 要求除了拼接轴以外的每个维度都匹配。

### `split` 的参数含义

```python
a = np.arange(6)
t = torch.arange(6)

np.split(a, 2)
# 2 sections, each containing 3 elements.

torch.split(t, 2)
# Sections of size 2: 3 sections in total.

torch.tensor_split(t, 2)
# 2 sections, each containing 3 elements.
```

传入整数份数时，`np.split` 要求能均分。`torch.tensor_split` 允许每份长度不同，对应 NumPy 的 `np.array_split`。

传入列表时，NumPy 的 `split` 把列表解释为切分位置，`torch.split` 则把它解释为各段长度。按位置切分可以用 `torch.tensor_split`。

### `repeat` 的两种含义

```python
a = np.array([1, 2])
t = torch.tensor([1, 2])

np.repeat(a, 2)                 # array([1, 1, 2, 2])
torch.repeat_interleave(t, 2)   # tensor([1, 1, 2, 2])

np.tile(a, 2)                   # array([1, 2, 1, 2])
t.repeat(2)                    # tensor([1, 2, 1, 2])
```

广播可以避免实际复制数据。`np.broadcast_to` 返回只读视图。`t.expand` 返回的视图可能有多个逻辑元素对应同一个内存位置。要独立修改这些元素，请先克隆展开后的张量。

## 10. 排序、查找和线性代数

| 用途 | NumPy | PyTorch |
|---|---|---|
| 排序后的值 | `np.sort(a)` | `torch.sort(t).values` |
| 排序索引 | `np.argsort(a)` | `torch.argsort(t)` |
| 去重 | `np.unique(a)` | `torch.unique(t)` |
| 在有序输入中查找插入位置 | `np.searchsorted(a, v)` | `torch.searchsorted(t, v)` |
| 最大的 k 个元素 | 通常将 `argsort` 或 `argpartition` 与索引结合使用 | `torch.topk(t, k)` |
| 矩阵乘法 | `a @ b`, `np.matmul(a, b)` | `t @ u`, `torch.matmul(t, u)` |
| 两个一维向量的点积 | `np.dot(a, b)` | `torch.dot(t, u)` |
| 向量或矩阵范数 | `np.linalg.norm(a)` | `torch.linalg.norm(t)` |
| 解线性方程组 | `np.linalg.solve(a, b)` | `torch.linalg.solve(t, u)` |
| 逆矩阵 | `np.linalg.inv(a)` | `torch.linalg.inv(t)` |
| 行列式 | `np.linalg.det(a)` | `torch.linalg.det(t)` |
| 奇异值分解 | `np.linalg.svd(a)` | `torch.linalg.svd(t)` |
| 特征值和特征向量 | `np.linalg.eig(a)` | `torch.linalg.eig(t)` |
| 爱因斯坦求和 | `np.einsum(...)` | `torch.einsum(...)` |

### PyTorch 排序同时返回值和索引

```python
t = torch.tensor([30, 10, 20])

values, indices = torch.sort(t)
# values:  tensor([10, 20, 30])
# indices: tensor([1, 2, 0])
```

`torch.topk` 也返回值和索引。注意 NumPy 的 `np.sort(a)` 返回排好序的副本，数组方法 `a.sort()` 则原地排序并返回 `None`。

### 矩阵乘法优先用 `@` 或 `matmul`

`np.dot` 支持一维、二维和更高维的输入，具体行为随维数而变。`torch.dot` 只接受两个一维张量。

普通矩阵乘法和批量矩阵乘法都可以在两个库中统一使用 `@` 或 `matmul`。

```text
A.shape = (5, 2, 3)
B.shape = (5, 3, 4)

(A @ B).shape = (5, 2, 4)
```

最后两维描述每个矩阵，前面的批次维度遵循广播规则。

## 11. 随机数

新写的 NumPy 代码可以显式创建一个随机数生成器。

```python
rng = np.random.default_rng(42)
```

| 用途 | NumPy | PyTorch |
|---|---|---|
| 区间 `[0, 1)` 上的均匀分布 | `rng.random((2, 3))` | `torch.rand((2, 3))` |
| 标准正态分布 | `rng.standard_normal((2, 3))` | `torch.randn((2, 3))` |
| 不含上界的随机整数 | `rng.integers(0, 10, size=(2, 3))` | `torch.randint(0, 10, (2, 3))` |
| 从 `0` 到 `n - 1` 的随机排列 | `rng.permutation(n)` | `torch.randperm(n)` |

为 PyTorch 默认随机数生成器设定种子时使用

```python
torch.manual_seed(42)
```

也可以单独创建一个生成器。

```python
g = torch.Generator().manual_seed(42)
t = torch.rand((2, 3), generator=g)
```

设置同一个种子，NumPy 和 PyTorch 产生的序列仍可能不同。种子也不能保证 PyTorch 的所有操作在不同设备、版本间完全可复现。

## 12. 副本、视图和跨库转换

| 操作 | 常见行为 |
|---|---|
| `b = a` 或 `u = t` | 为同一个对象增加一个 Python 引用 |
| `a.copy()` | 复制 NumPy 数组数据 |
| `t.clone()` | 复制张量数据，在跟踪梯度时保留计算图连接 |
| `t.detach()` | 断开计算图连接，共享存储 |
| `t.detach().clone()` | 断开计算图连接并复制数据 |
| `torch.tensor(a)` | 复制数据 |
| `torch.from_numpy(a)` | 支持的 NumPy 数组与 CPU 张量共享存储 |
| `torch.as_tensor(a)` | 尽量共享数据，类型或设备转换时可能复制 |
| `t.numpy()` | 满足直接转换条件时共享存储 |

### 从 NumPy 转到 PyTorch

```python
a = np.array([1., 2., 3.], dtype=np.float32)

t1 = torch.from_numpy(a)  # Shares storage.
t2 = torch.tensor(a)      # Copies data.

a[0] = 99

print(t1)
# tensor([99.,  2.,  3.])

print(t2)
# tensor([1., 2., 3.])
```

共享存储要求数据类型和内存布局均受支持。例如，`a[::-1]` 反转后得到负步幅，`torch.from_numpy` 不支持这种布局，需要先复制一次。

```python
reversed_tensor = torch.from_numpy(a[::-1].copy())
```

### 从 PyTorch 转到 NumPy

若普通张量的类型和布局与 NumPy 兼容，常用下面的写法。

```python
a = t.detach().cpu().numpy()
```

1. `detach()` 得到一个与计算图断开连接的张量。
2. `cpu()` 得到位于 CPU 上的张量。
3. `numpy()` 将 CPU 张量转换成 NumPy 数组。

如果 `t` 已在 CPU 上，结果仍可能和它共享内存，因为 `detach()` 不复制数据。从 GPU 转到 CPU 时会另行分配 CPU 存储，随后得到的 NumPy 数组可以与之共享。

需要一份独立的 NumPy 副本时，可以这样写。

```python
a = t.detach().cpu().numpy().copy()
```

有些张量还需额外转换类型或布局。存在尚未解析的共轭或负值视图标记时，也要先处理这些标记，才能直接转换。

### 复制数据与保留梯度连接

对已有张量调用 `torch.tensor(t)` 会创建脱离计算图的副本。希望副本连接原计算图时用 `t.clone()`，希望存储独立且脱离计算图时用 `t.detach().clone()`。

## 13. 设备与自动微分

普通 NumPy 数组没有与 PyTorch 设备管理和自动微分直接对应的接口。

### 在设备之间移动数据

```python
t = torch.tensor([1., 2., 3.])

if torch.cuda.is_available():
    t = t.to("cuda")

t = t.cpu()
```

同一运算的张量通常要位于同一设备上。可以用 `to` 同时转换设备和数据类型。

```python
t = t.to(device="cpu", dtype=torch.float64)
```

### 计算梯度

```python
x = torch.tensor([1., 2., 3.], requires_grad=True)

loss = (x ** 2).sum()
loss.backward()

print(x.grad)
# tensor([2., 4., 6.])
```

标量损失是所有元素的平方和，对每个元素求导，结果就是该元素的两倍。

| 用途 | PyTorch |
|---|---|
| 创建时开启梯度跟踪 | `requires_grad=True` |
| 在符合条件的已有张量上开启梯度跟踪 | `t.requires_grad_()` |
| 反向传播 | `loss.backward()` |
| 查看累积梯度 | `t.grad` |
| 让张量脱离计算图 | `t.detach()` |
| 在代码块中关闭梯度记录 | `with torch.no_grad():` |
| 清空优化器管理的梯度 | `optimizer.zero_grad()` |

梯度默认累加。训练循环通常在求下一批梯度前清空已有梯度。默认情况下，需要梯度的叶子张量会在 `.grad` 中保存梯度。要在反向传播后查看中间张量的 `.grad`，需要提前调用 `retain_grad()`。

只有浮点和复数张量能够要求计算梯度。把数据转成 NumPy 数组再计算会断开 PyTorch 计算图。

### 自动微分中的原地操作

许多以 `_` 结尾的 PyTorch 方法会直接修改原张量。

```python
t = torch.tensor([1., 2., 3.])
t.add_(1)   # Modifies t itself.
t.zero_()   # Fills t itself with zeros.
```

原地操作可能改变反向传播依赖的数据，在需要梯度的叶子张量上也可能受到限制。因此一段有效的 NumPy 赋值代码，移到可微的 PyTorch 运算中时可能需要改写。

## 14. 完整示例：特征标准化

假设每一行是一个样本，每一列是一个特征。对每列减去该列的均值，再除以该列的标准差，就能完成特征标准化。

### NumPy

```python
a = np.array([
    [1, 2, 3],
    [4, 5, 6],
], dtype=np.float32)

mean = a.mean(axis=0, keepdims=True)
std = a.std(axis=0, keepdims=True, ddof=0)

z_numpy = (a - mean) / (std + 1e-8)
```

### PyTorch

```python
t = torch.tensor([
    [1, 2, 3],
    [4, 5, 6],
], dtype=torch.float32)

mean = t.mean(dim=0, keepdim=True)
std = t.std(dim=0, keepdim=True, correction=0)

z_torch = (t - mean) / (std + 1e-8)
```

两边的计算结果都接近

```text
[[-1., -1., -1.],
 [ 1.,  1.,  1.]]
```

对于这些 CPU 张量，可以这样比较结果。

```python
np.allclose(z_numpy, z_torch.numpy())
# True
```

`axis` 换成了 `dim`，`keepdims` 换成了 `keepdim`。要和 NumPy 默认的标准差定义一致，关键是显式指定 `correction=0`。

## 迁移速查表

| NumPy 概念或接口 | 常用的 PyTorch 对应写法 |
|---|---|
| `ndarray` | `Tensor` |
| `axis` | 通常为 `dim` |
| `keepdims` | `keepdim` |
| `a.size` | `t.numel()` |
| `concatenate` | `cat` |
| `expand_dims` | `unsqueeze` |
| `transpose` 指定全部轴顺序 | `permute` |
| `swapaxes` | `transpose` |
| `astype` | `to(dtype=...)` |
| `copy` | `clone`，另行决定是否保留梯度跟踪 |
| `tile` | `repeat` |
| `repeat` | `repeat_interleave` |
| `array_split` | `tensor_split` |
| `max(axis=...)`，只取值 | `amax(dim=...)` |
| 默认的 `std` 和 `var` | 用 `correction=0` 保持分母一致 |

移植函数时，检查返回结构、默认参数、接受的数据类型和内存行为。对 PyTorch 还要检查设备，并确认梯度是否需要通过该操作传播。

## 官方文档

- [NumPy API 参考](https://numpy.org/doc/stable/reference/index.html)
- [PyTorch API 参考](https://docs.pytorch.org/docs/stable/torch.html)
- [NumPy 广播指南](https://numpy.org/doc/stable/user/basics.broadcasting.html)
- [PyTorch 广播语义](https://docs.pytorch.org/docs/stable/notes/broadcasting.html)
- [PyTorch 自动微分机制](https://docs.pytorch.org/docs/stable/notes/autograd.html)
