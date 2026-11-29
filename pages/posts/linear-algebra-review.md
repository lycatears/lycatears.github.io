---
layout: post
title: 线性代数复习笔记
date: 2026-11-26 00:03:09
categories: 学习
cover: https://pic.lycatears.space/i/GJIkL1YL
tags:
  - 数学
  - Python
  - AI
---
## 向量与点积
向量的点积有两种表示形式：
- 加权和：$\mathbf{a}\cdot\mathbf{b}=\sum\limits_i a_ib_i$，它是将两个同维向量在每个维度上乘积再求和。它侧重于“哪些维度在贡献分数”。
- 投影：$\mathbf{a}\cdot\mathbf{b}=|\mathbf{a}||\mathbf{b}|\cos\theta$，它代表 $\mathbf{b}$ 在 $\mathbf{a}$ 上的投影长度再乘以 $\mathbf{a}$ 的模长（反之亦然）。

如果将长度除掉，剩下的就是两个向量之间夹角的余弦值：
$$
\cos(\mathbf{a},\mathbf{b})=\dfrac{\mathbf{a}\cdot\mathbf{b}}{|\mathbf{a}|\cdot |\mathbf{b}|}\in[-1,1]
$$
它象征着两个向量之间的方向上的一致性。在向量数据库等检索场景下，常常需要用到向量点积判断两段文档的相关性，但如果没有归一化：
```py
docs = np.array([
        [1.0, 2.0, -1.0, 0.5],
        [2.0, 4.0, -2.0, 1.0],      # 与 doc1 同方向，只是长了一倍
        [0.9, 2.1, -0.8, 0.4],      # 与 doc1 很接近
    ])
names = ["doc1", "doc2(同方向×2)", "doc3(≈doc1)"]
for i, n in enumerate(names):
    print(f"  {n:16s} ‖v‖={np.linalg.norm(docs[i]):.3f}")
for i, j in [(0, 1), (0, 2), (1, 2)]:
    dot = docs[i] @ docs[j]
    cos = dot / (np.linalg.norm(docs[i]) * np.linalg.norm(docs[j]))
    print(f"  {names[i]:16s} vs {names[j]:16s}  点积={dot:8.3f}  余弦={cos:6.3f}")

print("  归一化之后再点积 = 余弦：",
      f"{docs[0] / np.linalg.norm(docs[0]) @ (docs[2] / np.linalg.norm(docs[2])):.3f}")
```
`np.linalg.norm` 是 numpy 中计算范数的函数。以上代码的输出为：
```text
doc1             ‖v‖=2.500
doc2(同方向×2)    ‖v‖=5.000
doc3(≈doc1)      ‖v‖=2.454
doc1 vs doc2      点积=  12.500  余弦= 1.000
doc1 vs doc3      点积=   6.100  余弦= 0.994
doc2 vs doc3      点积=  12.200  余弦= 0.994
```
可以看到，`doc1` 和 `doc2` 的余弦相似度相同，但点积却相差一倍。归一化之后，余弦值=点积=相似度，可以直接作为排序分数。但是归一化同时消除了长度信息，虽然不影响检索，但可能会导致置信度无法计算。

在工程上，计算余弦相似度不要写成两个大数相乘相除，最好是在 FP32 精度下先归一化再做点积。因为 FP16 等低精度下数字的动态范围有限，较大的数据可能导致溢出。另外先归一化后，后续的矩阵乘直接就是各个向量之间的余弦，可以省一次除法的开销。例如：
```py
def normalize(x, eps=1e-12):
    n = np.linalg.norm(x, axis=-1, keepdims=True)   # fp32 或 fp64 里算
    return x / np.maximum(n, eps)

def cosine(a, b):
    a, b = normalize(a), normalize(b)
    return float(a @ b)
```
### 范数
范数是“长度”的推广，用来度量向量或矩阵的“长度/大小”，必须满足非负性、齐次性和三角不等式等条件：
- 非负性：$||x||\ge 0, ||x||=0\iff x=0$
- 齐次性：$||kx||=|k|\cdot||x||$
- 三角不等式：$||x||+||y||>||x+y||$

工程上常用的范数包括：
| 范数          | 公式                                         | 几何表示 | 意义                               |
| ------------- | -------------------------------------------- | -------- | ---------------------------------- |
| 1-范数        | $L_1=\sum\limits_i \|x_i\|$                  | 菱形     | 稀疏正则、剪枝幅度、异常检测       |
| 2-范数        | $L_2=\sqrt{\sum\limits_i x_i^2}$             | 圆形     | LayerNorm、梯度裁剪、weight decay  |
| $\infty$-范数 | $L_\infty = \max\limits_i\|x_i\|$            | 正方形   | 量化误差界、对抗扰动、数值范围检查 |
| p-范数        | $L_p=(\sum\limits_i\|x_i\|^p)^{\frac{1}{p}}$ | -        | 一般形式                           |

![范数的几何直观](https://pic.lycatears.space/i/cLFTkqEY)

在模型量化中，$L_\infty$ 是量化误差上界的“天然”尺度。假设我们将原始浮点数权重进行线性量化，量化到 INT8 精度，量化后的值为 $q=\text{round}(x/s)$，其中 $s=\dfrac{\max|x|}{127}$，则所有元素的误差满足
$$|qs-x|\le\dfrac{s}{2}=\dfrac{\max|x|}{254}$$
因此，量化误差的上界仅由元素中绝对值的最大值决定。所以一个通道里出现离群值时，整层的量化因子和误差都被它拖大，其它通道的精度一起被影响。这正是 per-tensor 量化在 LLM 上表现差的原因，也是 per-channel（甚至 per-group）量化的动机。
### 高维空间中的距离
对于高维空间向量 $v,w\sim \mathcal{N}(0,I_d)$，则有
$$v\cdot w=\sum_{i=0}^dv_iw_i\sim\chi^2(d)$$
即点积结果的方差为 $d$，标准差为 $\sqrt{d}$。维度越高，两个随机向量之间的点积绝对值越大，但相关系数逐渐趋于 0，他们是“几乎正交”的。当 attention blocks 中的内部表示维度为 $d=64$ 时，点积的标准差为 8；$d=4096$ 时，点积的标准差为 $64$。因此，注意力计算时需要除以 $\sqrt{d}$。

对于 $d$ 维空间中的随机点 $x,q\in\R^d$，且 $x,q\sim N(0,I_d)$，它们之间的距离 $D$ 满足 $D^2=\sum\limits_i^n(x_i-q_i)^2=||x||^2+||q||^2-2x\cdot q$，对应下标的坐标差满足 $x_i-q_i\sim N(0,2)$，故有 $D^2=2\chi^2_d,\mathbb{E}(D^2)=2d,\text{Var}(D^2)=2^2\cdot 2d=8d$.

> **Delta 方法（误差传播公式）**
>
> 设 $X$ 均值 $\mu=\mathbb E(X)$、方差 $\sigma^2$，$f$ 二阶可导。在 $\mu$ 处泰勒展开：
> $$f(X)=f(\mu)+f'(\mu)(X-\mu)+\dfrac{1}{2}f''(\mu)(X-\mu)^2+\cdots$$
> 两边取期望，一次项 $X-\mu=0$，故有
> $$\mathbb{E}(f(X))\approx f(\mu)+\dfrac{1}{2}f''(\mu)\sigma^2$$

根据 Delta 方法，取 $f(x)=\sqrt{2x}$，可得
$$\mathbb{E}(D)\approx \sqrt{2d}-\dfrac{2d}{2\cdot(2d)^\frac{3}{2}}=\sqrt{2d}(1-\dfrac{1}{4d})$$
设内部表示维度 $d=512$，则 $\sqrt{2d}=32,\dfrac{1}{4d}\approx 0.0002$ 可以忽略不计，因此 512 维随机点的距离均值约为 32. 容易看出，当 $d$ 较大时，$\mathbb{E}(D)$ 是单调增加的。下面推导 $D$ 的方差：
$$\text{Var}(D)=\mathbb{E}(D^2)-[\mathbb{E}(D)]^2=2d-2d(1-\dfrac{1}{2d}+\dfrac{1}{16d^2})=1-\dfrac{1}{8d}$$
易得 $\text{sd}(D)=\sqrt{1-\dfrac{1}{8d}}$. $D$ 的变异系数为
$$C_v(D)=\dfrac{\sqrt{1-\dfrac{1}{8d}}}{\sqrt{2d}(1-\dfrac{1}{4d})}$$
显然当 $d$ 充分大时，$C_v(D)$ 趋近于 0. 这表明，在高维空间中，两个随机点之间的距离总体上呈现上升趋势，且波动程度越来越小——距离差异太小，暴力检索既慢，又不一定"更对"。距离集中时，向量长度的一点差异就能盖过方向差异，更加需要归一化把比较拉回角度。
### 归一化
- LayerNorm
