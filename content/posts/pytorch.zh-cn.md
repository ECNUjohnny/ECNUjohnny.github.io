+++
authors = "Johnny"
title = "PyTorch 使用笔记"
date = "2026-10-21"
tags = [
   "pytorch", "python"
]
+++

1. PyTorch 中方法名末尾的 `_` 通常表示原地操作，直接修改张量。
2. `view()` 和基本切片 `[start:stop]` 返回与原张量共享存储的视图。需要一份独立的数据时，可以用 `clone()`。
3. 要把张量中的元素都填成同一个值，可以用 `torch.fill(tensor, number)`。
4. 对多个维度求平均时，可以给 `torch.mean` 传入维度列表。例如，`torch.mean(tensor, dim=[2, 3])` 会将形状从 `[B, C, H, W]` 变为 `[B, C]`。
5. 在早期的 PyTorch 里，张量只包含数据。要进行反向传播，需要用 `Variable` 封装张量。

后面有新的发现再补充。
