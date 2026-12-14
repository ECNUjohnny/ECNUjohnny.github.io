+++
date = "2026-10-08"
author = "Johnny"
title = "向量与矩阵求导公式"
tags = ["linear algebra"]
+++

设 $\mathbf{x}$ 是一个 $n$ 维向量，$\nabla$ 表示对 $\mathbf{x}$ 求导。

$$ A \in \mathbf{R}^{m\times{n}}, \nabla{\mathbf{A}\mathbf{x}} = \mathbf{A}^{T} $$
$$ A \in \mathbf{R}^{n\times{m}},  \nabla{\mathbf{x}^{T}\mathbf{A}} = \mathbf{A} $$
$$ A \in \mathbf{R}^{n\times{n}},  \nabla{\mathbf{x}^{T}\mathbf{A}\mathbf{x}} = (\mathbf{A} +  \mathbf{A}^{T})\mathbf{x} $$
$$ \nabla{||\mathbf{x}||^2} = \nabla{\mathbf{x}^{T}\mathbf{x}} = 2\mathbf{x} $$
