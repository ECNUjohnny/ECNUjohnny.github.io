---
title: "机器学习和深度学习常用 NumPy 函数"
date: 2026-10-09
tags: ["NumPy", "Deep Learning", "Python", "Machine Learning"]
description: "用 NumPy 实现向量化运算、K 近邻、交叉验证和矩阵分解的函数速查表。"
---

用向量化操作替换 Python 循环，往往能加快机器学习代码的运行速度。下面以 K 近邻（KNN）、交叉验证和矩阵分解为例，整理一些常用的 NumPy 函数。

## 1. 创建和初始化数组

### `np.zeros()` 和 `np.zeros_like()`

前者创建指定形状的全零数组，后者沿用已有数组的形状和数据类型。

```python
import numpy as np

# Create a 2x3 matrix of zeros
dists = np.zeros((2, 3))

# Create a zero matrix matching the shape of an existing matrix
matrix_input = np.array([[1, 2], [3, 4]])
e = np.zeros_like(matrix_input)
```

### `np.full()`

创建指定形状的数组，并用同一个值填充。例如，用 `np.nan` 表示暂时缺失的评分。

```python

# Create a 3x3 matrix filled with NaN
R = np.full((3, 3), np.nan)

```

## 2. 数学运算和归约

### `np.sum()` 与 `keepdims`

沿指定轴求和。设置 `keepdims=True` 后，求和的轴会保留为长度为 1 的维度，方便后续广播。

```python
X = np.array([[1, 2], [3, 4]])

# Sum along columns (axis=1), keeping the 2D shape: (2, 1)
sum_X = np.sum(np.square(X), axis=1, keepdims=True)
```

### `np.square()` 和 `np.sqrt()`

分别对每个元素求平方和平方根。把各分量的平方加起来再开方，就得到了向量的 L2 范数。

```python
diff = np.array([-3, 4])
l2_dist = np.sqrt(np.sum(np.square(diff))) # Computes L2 norm: 5.0
```

### `np.mean()`

计算算术平均数。对预测值与真实标签是否相等得到的布尔数组求平均，就能得到分类准确率。

```Python
y_pred = np.array([1, 0, 1, 1])
y_true = np.array([1, 0, 0, 1])

# Calculate classification accuracy directly
accuracy = np.mean(y_pred == y_true) # Output: 0.75 (75%)
```

## 3. 矩阵和线性代数

### `np.dot()` 和 `np.matmul()`

`np.dot` 常用于一维向量的点积，矩阵乘法则可以直接用 `np.matmul`。下面先计算欧氏距离平方展开式中的交叉项，再通过两个因子矩阵得到预测评分。

```Python
X = np.random.rand(5, 10)      # 5 test samples, 10 features
X_train = np.random.rand(20, 10) # 20 train samples, 10 features

# Matrix multiplication for L2 distance expansion: -2 * X * Y^T
dot_matrix = -2 * np.dot(X, X_train.T)

# Alternatively, using matmul
P = np.random.rand(10, 5)
Q = np.random.rand(20, 5)
R_pred = np.matmul(P, Q.T) # Shape: (10, 20)
```

## 4. 数组操作与广播

### `np.array_split()`

将数组分成多个子数组，适合用来划分交叉验证中的各折。

```Python
X_train = np.arange(10)
# Split into 5 folds
X_train_folds = np.array_split(X_train, 5)
```

### `np.concatenate()`

沿已有的轴拼接数组。例如，留出第 `i` 折做验证，把其余各折合成训练集。

```Python
# Merge all folds except the i-th one for cross-validation
i = 1
X_train_cv = np.concatenate(X_train_folds[:i] + X_train_folds[i+1:])
```

### `np.newaxis`

插入一个新维度，把一维偏置数组变为列向量，便于广播。

```Python
user_bias = np.array([1.0, 2.0, 3.0]) # Shape: (3,)

# Convert to column vector (3, 1) for broadcasting
user_bias_col = user_bias[:, np.newaxis]
```

## 5. 查找、排序与计数

### `np.argsort()`

返回排序后的元素索引。按距离升序排列，取前 K 个索引，就能找到最近的 K 个邻居。

```Python
distances = np.array([0.5, 0.1, 0.9, 0.2])

# Get indices of the 2 smallest distances
nearest_idx = np.argsort(distances)[:2] # Output: [1, 3]
```

### `np.bincount()` 和 `np.argmax()`

`bincount` 统计每个非负整数出现的次数，`argmax` 返回最大值的位置。结合两者就能找出邻居中得票最多的类别。

```Python
# K nearest labels
closest_y = np.array([2, 0, 2, 1, 2])

# Find the majority vote (the most frequent label)
y_pred = np.bincount(closest_y).argmax() # Output: 2
```

### `np.where()`

可以按条件选择值。只传入条件时，它返回满足条件的元素索引。

```Python
movies = np.array([101, 102, 103])
# Find the exact index of movie ID 102
idx = np.where(movies == 102)[0][0] # Output: 1
```

## 6. 处理缺失值

### `np.isnan()` 和 `~`

`np.isnan` 找出缺失值的位置。对布尔掩码取反后，就可以提取有效数据。

```Python
arr = np.array([[1.0, np.nan], [3.0, 4.0]])
mask = ~np.isnan(arr)

# Extract only valid values into a 1D array
valid_data = arr[mask] # Output: [1.0, 3.0, 4.0]
```

### `np.count_nonzero()`

对布尔数组使用这个函数，可以统计值为 `True` 的元素个数。例如，下面统计了有效评分的数量。

```Python
num_valid_ratings = np.count_nonzero(~np.isnan(arr)) # Output: 3
```
