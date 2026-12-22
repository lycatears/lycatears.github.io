---
layout: post
title: 线性代数复习笔记
date: '2026-11-26 00:03:09'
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
$$v\cdot w=\sum_{i=0}^dv_iw_i\sim\chi^2_d$$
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
设向量 $x\in\R^d$ 的各元素均值为 $\mu$，方差为 $\sigma^2$，且 $\gamma,\beta\in\R^d$ 是可学习参数：
- LayerNorm
$$\text{LN}(x)=\gamma\odot\dfrac{x-\mu}{\sqrt{\sigma^2+\varepsilon}}+\beta$$
其中 $\odot$ 表示逐元素乘法。
- RMSNorm
$$\text{RMSNorm}(x)=\gamma\odot\dfrac{x}{\sqrt{\dfrac{1}{d}\sum\limits_{i=1}^dx_i^2+\varepsilon}}$$
- 相关结论
  - LayerNorm 和 RMSNorm 都具有缩放不变性
  - LayerNorm 具有平移不变性，RMSNorm 不具有该特性
  - 每个 LayerNorm 带来 $2d$ 个额外参数，RMSNorm 带来 $d$ 个额外参数
  - $\varepsilon$ 是数值下限（防止分母为0），不是超参数，通常在 FP32 精度下取 $10^{-5}\sim 10^{-6}$
### 数值与落点
在 FP16 精度下，浮点数最大值为 65504，当计算 $L_2$ 范数时，只要有元素大于 256，就会溢出到 $\inf$，影响后续计算。因此：
- 归一化使用 FP32 精度
- 低精度下可除以最大值缩放：$||x||=|c|\cdot ||x/c||,$ 其中 $c=\max|x|$
- 嵌入向量以 INT8 存储时，先归一化再量化，不让范数的动态范围撑大量化缩放因子，短向量的分辨率才不会被压扁。若长度本身有信息，把 $r=||x||$ 单独用 FP32 存，量化只负责方向。FP16 不受此限，它的相对精度是固定的。

向量运算往往受制于存储带宽，而非算力。例如：
```py
n = 1 << 23
a = rng.normal(size=n).astype(np.float32)
b = rng.normal(size=n).astype(np.float32)
t_dot = bench(lambda: np.dot(a, b))
c = np.empty_like(a)
t_add = bench(lambda: np.add(a, b, out=c))
print(f"  n={n} float32（每个数组 {n * 4 / 1e6:.1f} MB）")
print(f"  点积  {t_dot * 1e3:7.3f} ms   {2 * n * 4 / t_dot / 1e9:6.1f} GB/s（读 2 个数组）")
print(f"  逐元素加 {t_add * 1e3:5.3f} ms   {3 * n * 4 / t_add / 1e9:6.1f} GB/s（读 2 写 1）")
```
结果为：
```
  n=8388608 float32（每个数组 33.6 MB）
  点积    3.295 ms     20.4 GB/s（读 2 个数组）
  逐元素加 4.976 ms     20.2 GB/s（读 2 写 1）
```
点积运算做了 8388608 次乘加，运算量约为 16777216 FLOP，速度约为 5.1 GFLOPS，远小于 CPU 的算力。装不进缓存的数据往往受限于字节数，也就是内存带宽，而不是运算量。

## 形状与内存布局
### 矩阵与线性映射
对于矩阵与向量的乘法，我们可以将矩阵 $A\in\R^{m\times n}$ 看作函数，输入 $\mathrm{x}\in\R^n$，输出 $\mathrm{y}=A\mathrm{x}\in\R^m$。我们可以用两种不同的视角观察这个线性映射：
- 行视角：$y_i=\mathrm{a}_{i\cdot}\mathrm{x}$，每个 $y_i$ 是矩阵中的一行与输入的内，常用于分析单条输出、稀疏性、MLP 的神经元
- 列视角：$\mathrm{y}=\sum_i x_i\mathrm{a}_{\cdot i}$，输出是"列的线性加权和"，输入向量 $\mathrm{x}$ 作为权重，常用于低秩、注意力输出、特征组合。

从列视角观察这个乘法，可以发现：
- 输出向量的全部可能就是矩阵 $A$ 的列空间，维数是 $r=\text{rank}(A)$。一个秩为 $r$ 的层，无论 $m,n$ 多大，输出向量也只有 $r$ 维。
- 如果输入是 one-hot 的（比如稀疏激活的 MoE），输出就是某一列的拷贝——矩阵乘退化成查表。这是稀疏模型能省算力的几何解释。

### 形状契约
深度学习框架里，形状就是接口。
- 矩阵乘的契约：左边最后一维 = 右边倒数第二维；
- 广播的契约：从右往左对齐，每一维要么相等、要么其中一个是 1。

LLM 中常见的形状如下：
| 模块       | 形状                                         | 备注                       |
| ---------- | -------------------------------------------- | -------------------------- |
| 线性层     | $(B,T,d)\times (d,d')\to (B,T,d')$           | 前两维不参与               |
| head 拆分  | $(B,T,hd_h)\to (B,T,h,d_h)$                  | view + transpose，可能拷贝 |
| 注意力打分 | $(B,h,T,d_h)\times (B,h,d_h,T)\to (B,h,T,T)$ | $T^2$ 占用显存较多         |
| 广播加bias | $(B,h,d)+(d,)\to (B,h,d)$                    | 右边对齐                   |
| 掩码       | $(B,h,T,T)+(1,1,T,T)\to (B,h,T,T)$           |                            |

下面的代码展示了一次典型的 head 拆分过程（假设张量维度 $(B,T,H,D)=(2,3,4,2)$）：
```py
x = np.arange(B * T * H * D).reshape(B, T, H * D)   # (2, 3, 8)
y = x.reshape(B, T, H, D).transpose(0, 2, 1, 3)     # (2, 4, 3, 2)
print(y.strides)                                     # 交换了两个轴

r = y.reshape(B, -1)              # 能成功，但返回的是拷贝
np.shares_memory(y, r)            # False：已经不是同一块内存
```
数据在内存中以一维存放，物理上并没有形状的区分，形状是方便程序员使用的注释。
```
你看到的 x                     底层存储按位置展开

       列0  列1  列2  列3       位置   0   1   2   3 │  4   5   6   7 │  8   9  10  11
行0     10   11   12   13       数值  10  11  12  13 │ 14  15 [16] 17 │ 18  19  20  21
行1     14   15  [16]  17                            ↑
行2     18   19   20   21                        每 4 格换一行
```
内存里的数排成一列，张量用三项信息找到你需要的元素。
- 形状 `shape = (3, 4)` 表示有 3 行 4 列。
- 起点 `offset = 0` 表示这个张量的 `x[0, 0]` 对应存储位置 0。
- 步幅 `stride = (4, 1)` 表示行号加 1，存储位置就加 4；列号加 1，存储位置就加 1。

查找 `x[1, 2]`，就是从起点走 1 个行步幅，再走 2 个列步幅，算出来的位置是 0 + 1×4 + 2×1 = 6，第 6 格里存着 16。下文的步幅都按元素计。PyTorch 的 `stride()` 直接使用这个单位，NumPy 的 `strides` 则按字节计。[NumPy 文档](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.strides.html)

下面的图表展示了几种张量视图下的寻址机制：

![原始张量 x](https://pic.lycatears.space/i/rnb3mqq9)

在原始张量 `x` 中，位置 11 保存着整数 16。物理上所有的数据在内存中都是一维的，“形状”是逻辑上的概念。使用 `y=x.T` 得到转置视图：

![转置视图 x.T](https://pic.lycatears.space/i/cbOBAXfm)

逻辑上，矩阵变成了 4 行 3 列的张量，但是底层的数据存储并没有发生改变，仍然是一维的长度为 12 的数组。按照数学规则，转置后的 16 坐标应该是 `y[2, 1]`，张量转置后步幅变为 `[1, 4]`，也就是每走一行就跨越 1 个数据，在行内每走一列就跨越 4 个数据，这样，转换为一维数组中的下标仍然是 **0 + 2 * 1 + 4 = 6**。在切片中也有类似的规则：

![后两行的切片](https://pic.lycatears.space/i/dH0qNgo4)

获得后两行的切片后，虽然每一行的长度没有变化（步长仍然是 `(4, 1)`），但是张量视图的起始地址变成了 4。这里的 16 坐标是 `[0, 2]`，物理上的下标还是 **4 + 0 * 4 + 2 * 1 = 6**。对于步长不为 1 的切片，张量视图的步幅会有变化：

![隔列切片](https://pic.lycatears.space/i/rl7oeibn)

切片的形状是 `(3, 2)`，步幅是 `(4, 2)`，起始位置为 0。因此，元素 16 的物理上的下标仍然是 **0 + 1 * 4 + 1 * 2 = 6**。

![广播张量](https://pic.lycatears.space/i/VtpZ6dNo)

对于广播张量比较特殊，这里每一行都指向同一块内存空间，每行的步幅为 0. `broadcast_to` 返回的是 stride 里带 0 的视图，读同一个元素无数次，但不占用额外内存。但一旦参与运算（加法、乘法、写入），就会按逻辑大小物化。这也是为什么注意力掩码要写成 $(1,1,T,T)$ 的形状，而不是扩展为 $(B,H,T,T)$——提前扩展看起来不占用额外内存，但是到运算的时候会被复制成 $BH$ 份。

同一个矩阵如果访问的方式不同，速度也会有差异。按行访问通常比按列访问更快，因为相邻的元素可以保存在缓存中，减少访存次数。
