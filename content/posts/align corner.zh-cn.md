+++
authors = "Johnny"
title = "上采样时如何对齐角点"
date = "2026-09-14"
tags = [
    "python",
    "computer vision",
]
+++

![上采样时两种对齐方式的示意图](/images/align-corner.png)

图中展示了两种上采样时的像素对齐方式。在 PyTorch 的 `interpolate` 函数中，可以用布尔参数 `align_corners` 选择是否对齐角点。
