---
layout: post
title: 常见的低精度浮点数格式
date: '2026-11-22 00:27:09'
cover: https://pic.lycatears.space/i/AfZQrMVJ
categories: 科研
excerpt: 量子化的世界
tags:
  - 科研
  - AI
  - 量化
  - 数学
---

## 经典回顾
### 位域与编码
本文所讨论的 **浮点数元素格式** 都是一位符号位+移码指数位+原码尾数位的格式，形如 `S|EE...E|MM...M`。其中 `S` 代表 Sign，符号；`E` 代表 Exponent，指数；`M` 表示 Mantissa，尾数。
- **正规数**：在 IEEE 754 标准中，“正规数”是一个数值分类，与“次正规数/非规格化数 (Subnormal/Denormal Number)”、零、无穷大和 NaN 并列。对于 FP32 FP16 浮点数，正规数是指数不全为 0 或 1 的浮点数；其他格式如果不包含某些特殊值，正规数的定义可能有所扩大。正规数默认带一个隐藏的1（即尾数可写作`1.xxxxxx...`）。十进制值表示为：$(-1)^S\times 2^{E-b}\times (1+\dfrac{M}{2^m})$，其中，$S$ 表示符号位，$E$ 表示指数位的十进制值，$b$ 表示移码的偏置项，$M$ 表示尾数的十进制值，$m$ 表示尾数的位数（不含隐藏1）。
- **非正规数**：指数位模式全为 0 的浮点数。（全为1的可能被保留给特殊值，具体看格式规范）尾数不加隐藏1，十进制值为 $(-1)^S\times 2^{1-b}\times \dfrac{M}{2^m}$

### 精度
记 $p=m+1$（尾数位数+隐藏最高位1），则浮点数表示格式的**有效位数** 为 $p$ bit。对正规范围内的数，采用舍入到最近且不发生溢出时，一次舍入的相对误差至多为**单位舍入（相对误差上界）**$u=2^{-p}$，**十进制有效位数**约合 $p\log_{10} 2$。例如 FP16 具有 10 位尾数，则 $p=11,u=2^{-11}\approx 4.88\times 10^{-4}$，十进制有效位数为 $11\log_{10}2\approx3.3$ 位。

### 动态范围
动态范围包括两种口径：
- 正规数动态范围：`最大有限值 / 最小正规数`
- 含次正规动态范围：`最大有限值 / 最小次正规数`

如果用 dB（分贝）表示，计算公式为：
$$
\text{dB}=20\log_{10}\dfrac{x_{\max }}{x_{\min }}
$$
动态范围每翻一倍，增加 6.02 dB。

### 缩放粒度
对于 FP4，FP6 这样极低精度的浮点数格式，它们很少单独使用，通常会搭配缩放因子 $s$ 使用，即 $\hat{x}=s\cdot q$。
| 粒度                    | 说明                          | 典型格式             |
| ----------------------- | ----------------------------- | -------------------- |
| per-tensor              | 整个张量一个 scale            | FP8 per-tensor、INT8 |
| per-channel             | 每个输出通道一个 scale        | INT8/INT4 权重       |
| per-group               | 每 32/64/128 个元素一个 scale | INT4 GPTQ/AWQ        |
| per-block / micro-block | 每 16/32 个元素一个 scale     | MXFP4、NVFP4         |

粒度越细，离群值污染面越小，但缩放因子的存储与解码开销越大。

### 相关精度概念
- 存储格式：权重/激活/梯度在内存里怎么存（如 FP8、INT4、NF4）；
- 计算格式：Tensor Core 实际用什么做乘加（如 FP8×FP8、FP4×FP4）；
- 累加格式：点积结果用什么累加（通常是 FP32；INT8 用 INT32）；
- 主权重/优化器状态：通常仍是 FP32 或 BF16，不参与低精度 GEMM。

例如“FP4 训练”通常指 GEMM 的操作数是 FP4，但通常来说累加仍是 FP32，主权重仍是 FP32/BF16，不代表优化器状态也只有 4 bit。

## 常见数值格式（16位与32位格式）
### FP32
即 IEEE 754 标准定义的 32 位浮点数格式。又称单精度浮点数。
```text
S EEEEEEEE MMMMMMMMMMMMMMMMMMMMMMM
1    8               23
```
- $b=127,p=24,u=2^{-24}\approx 5.96\times 10^{-8}$
- 最大有限值 `0x7f7fffff` = $(2-2^{-23})\times 2^{254-127}\approx 3.4028\times 10^{38}$
- 最小正规数 `0x00800000` = $1\times 2^{1-127}\approx 1.1755\times 10^{-38}$
- 最小次正规数 `0x00000001` = $(2^{-23})\times 2^{1-127}\approx 1.4013\times 10^{-45}$
- $\pm \inf$ 对应于 `0x7f800000` 和 `0xff800000`
- `0x7f800001`-`0x7fffffff` 和 `0xff800001`-`0xffffffff` 对应 `NaN`

**用途**：主权重、优化器状态、累加器、数值基准。它不是“低精度”，但所有低精度格式的比较都应以它为参照。

### FP16
即 IEEE 754 标准定义的 16 位浮点数格式。又称半精度浮点数。
```text
S EEEEE MMMMMMMMMM
1   5        10
```
- $b=15,p=11,u=2^{-11}\approx 4.88\times 10^{-4}$
- 最大有限值 `0x7bff` = $(2-2^{-10})\times 2^{30-15}\approx 65504$
- 最小正规数 `0x0400` = $1\times 2^{1-15}\approx 6.1035\times 10^{-5}$
- 最小次正规数 `0x0001` = $(2^{-10})\times 2^{1-15}\approx 5.9605\times 10^{-8}$
- $\pm \inf$ 对应于 `0x7c00` 和 `0xfc00`
- `0x7c01`-`0x7fff` 和 `0xfc01`-`0xffff` 对应 `NaN`

**用途**：混合精度训练（AMP）、推理。精度比 BF16 高 3 bit，但范围窄：为防止梯度、激活发生下溢出，通常要配 loss scaling；主权重和优化器状态一般保持 FP32。

**常见误区**：FP16 的 max 是 65504，不是 65536；`0x7c00` 是 +Inf，不是有限值。

### TF32
不是 IEEE 754 标准中定义的 32 位浮点数，又称 Tensor-Float 32。它在**逻辑上**是 19 位，但要求以 `.b32` 寄存器存储，内部布局由实现定义。
```text
S EEEEEEEE MMMMMMMMMM
1    8          10        <- 逻辑 19 bit
```
- $b=127,p=11,u=2^{-11}\approx 4.88\times 10^{-4}$。指数范围与 FP32 相同。
- 最大有限值 = $(2-2^{-10})\times 2^{254-127}\approx 3.4012\times 10^{38}$，略小于 FP32。
- 最小正规数 = $1\times 2^{1-127}\approx 1.1755\times 10^{-38}$，与 FP32 相同。
- 最小次正规数 = $(2^{-10})\times 2^{1-127}\approx 1.1479\times 10^{-41}$，通常不在硬件上暴露。

**用途**：A100/H100 上加速 FP32 矩阵乘（`torch.backends.cuda.matmul.allow_tf32`）。对大多数训练任务，精度与 FP16 相当（11-bit 有效位），但范围与 FP32 相同，且不需要改代码，但它不是 IEEE 标准格式，也不适合作为权重存储格式。

**常见误区**：TF32 不是 16-bit。它是 19-bit 逻辑格式（1+8+10），有效位数 11 bit，和 FP16 相同，但指数范围与 FP32 相同。

### BF16
不是 IEEE 754 定义的浮点格式。又称 bfloat16。
```text
S EEEEEEEE MMMMMMM
1    8         7
```
- $b=127,p=8,u=2^{-8}\approx 3.91\times 10^{-3}$
- 最大有限值 `0x7f7f` = $(2-2^{-7})\times 2^{254-127}\approx 3.3895\times 10^{38}$
- 最小正规数 `0x0080` = $1\times 2^{1-127}\approx 1.1755\times 10^{-38}$
- 最小次正规数 `0x0001` = $(2^{-7})\times 2^{1-127}\approx 9.1836\times 10^{-41}$
- $\pm \inf$ 对应于 `0x7f80` 和 `0xff80`
- `0x7f81`-`0x7fff` 和 `0xff81`-`0xffff` 对应 `NaN`

**用途**：当前 LLM 预训练的默认格式。指数域与 FP32 相同，所以基本不需要 loss scaling；代价是尾数只有 7 bit，精度明显低于 FP16。

**常见误区**：
- BF16 **不是** IEEE 754 标准格式。它是把 FP32 的尾数缩短到 7 bit 得到的“截断 binary32”（转换通常按 RNE 舍入），编码规则沿用 binary32 的指数/特殊值约定，但格式本身不在 IEEE 754-2019 中。
- BF16 不是“比 FP16 更精确”，而是“范围更大、精度更低”。二者同为 16 bit，取舍相反。

## 常见数值格式（8位及以下格式）
### FP8 E4M3（E4M3FN）
FN 是 finite 和 NaN 的意思，也就是没有 $\pm \inf$，但有 `NaN`。
```text
S EEEE MMM
1   4    3
```
- $b=7,p=4,u=2^{-4}= 0.0625$
- 最大有限值 `0x7e` = $(2-2\times 2^{-3})\times 2^{15-7}=448$（注意这里没有 inf，所以指数位可以全1）
- 最小正规数 `0x08` = $1\times 2^{1-7}=0.015625$
- 最小次正规数 `0x01` = $(2^{-3})\times 2^{1-7}\approx 1.9531\times 10^{-3}$
- 没有 $\pm \inf$
- `0x7f` 和 `0xff` 对应 `NaN`


**用途**：FP8 训练/推理中的权重和激活（前向）。OCP FP8 规范的事实标准；Hopper、Ada、Blackwell 的 FP8 Tensor Core 都支持。

E4M3 把指数域全 1 的最后一个尾数码 `S.1111.111` 留给了 `NaN`，其余 `S.1111.110` 仍可表示 $2^{8}\times 1.75 = 448$。若按 IEEE 风格把整个指数域全 1 留给 Inf（bias 仍为 7），最大值只有 $2^7\times 1.875 = 240$。E4M3 选择“不要 Inf、只要一个 NaN”，换来了 448 的上限。**E4M3FNUZ 的最大值恰好是 240，但机制不同**：它的 bias 是 8，指数域全 1 仍是有限值，只是把 `0x80` 留作 NaN、取消了 −0。

**溢出行为**：没有 Inf，所以超出 448 的值通常饱和到 ±448，或按转换规则变成 NaN；具体取决于转换实现。

### FP8 E5M2
与 E4M3 的 FP8 同为 8 位浮点数格式，但是为指数和尾数分配的比特数不同，且包含 $\pm \inf$。它遵循 IEEE 754 中的相关特殊值规范，但其本身不是 IEEE 754 标准所定义的格式。
```text
S EEEEE MM
1   5    2
```
- $b=15,p=3,u=2^{-3}= 0.125$
- 最大有限值 `0x7b` = $(2-2^{-2})\times 2^{30-15}=57344$
- 最小正规数 `0x04` = $1\times 2^{1-15}=6.1035\times 10^{-5}$
- 最小次正规数 `0x01` = $(2^{-2})\times 2^{1-15}\approx 1.5259\times 10^{-5}$
- $\pm \inf$ 对应于 `0x7c` 和 `0xfc`
- `0x7d-0x7f` 和 `0xfd-0xff` 对应 `NaN`

**用途**：FP8 训练中的梯度/反向（范围优先），或者需要 Inf/NaN 语义的场合。它的最大有限值比 E4M3FN 大 128 倍，但精度只有 3 bit，适合“值跨度大、精度要求低”的梯度。

**注意**：E5M2 的特殊值约定与 IEEE 754 相同，但 E5M2 本身不是 IEEE 754 格式。不要因为“有 Inf/NaN”就认为它符合 IEEE 754。

### FP8 FNUZ 变体
FNUZ 是 Finite NaN Unsigned Zero 的缩写，具体来说就是没有 $\pm \inf$，只有一个 `NaN`，只有一个 0（无-0）。下表仅展示不同之处：

| 项目         |         E4M3 |      E4M3FNUZ |                 E5M2 |      E5M2FNUZ |
| ------------ | -----------: | ------------: | -------------------: | ------------: |
| $b$          |            7 |         **8** |                   15 |        **16** |
| 最大有限值   |          448 |       **240** |                57344 |         57344 |
| 最小正规数   |          2⁻⁶ |       **2⁻⁷** |                 2⁻¹⁴ |      **2⁻¹⁵** |
| 最小次正规数 |          2⁻⁹ |      **2⁻¹⁰** |                 2⁻¹⁶ |      **2⁻¹⁷** |
| Inf          |           无 |            无 |                   有 |            无 |
| NaN          | `S.1111.111` | **仅 `0x80`** | `S.11111.{01,10,11}` | **仅 `0x80`** |
| −0           |           有 |        **无** |                   有 |        **无** |
- 用途：AMD MI300（CDNA3）、Graphcore 等硬件；PyTorch 中的 `torch.float8_e4m3fnuz` / `torch.float8_e5m2fnuz`。
- 注意：FNUZ 与对应的非 FNUZ 格式 **不是比特兼容的**。同样的尾数位模式，因 bias 差 1，表示的数值不同，互相转换不能只做位拷贝。

### FP6：E3M2 与 E2M3
```text
E3M2: S EEE MM
      1  3  2
E2M3: S EE MMM
      1  2  3
```
| 项目         |               E3M2 |                 E2M3 |
| ------------ | -----------------: | -------------------: |
| bias         |                  3 |                    1 |
| 最大有限值   | 2⁴ × 1.75 = **28** | 2² × 1.875 = **7.5** |
| 最小正规数   |     2⁻² = **0.25** |         2⁰ = **1.0** |
| 最小次正规数 |   2⁻⁴ = **0.0625** |      2⁻³ = **0.125** |
| 特殊值       |         无 Inf/NaN |           无 Inf/NaN |
| 精度 p       |                  3 |                    4 |

**用途**：Blackwell 的 FP6 Tensor Core；OCP MXFP6 的元素格式。E3M2 偏重范围（适合梯度），E2M3 偏重精度（适合权重/激活）。

**常见误区**：E2M3 的最小正规数是 $1\times 2^{1-1}=1$，不是 0.5（虽然 FP6 没有特殊值了，但是正规数的定义仍然要求指数不全为0；但可以为全 1）；最小次正规数是 **0.125**，不是 0.0625。原因是指数域只有 2 bit（0…3），bias 1，正规数从 $2^0=1$ 开始；0.125–0.875 全部是次正规数。

E3M2 和 E2M3 都没有 Inf/NaN，64 个码字全部是有限值（含 ±0）。这与 E4M3 保留 NaN 码、E5M2 保留 Inf/NaN 码不同。

### FP4
~~这也能叫浮点数？还真是~~

不管怎么设计，4 个比特总是远远不够表示数值的，可用性主要靠缩放保证。
```text
S EE M
1  2 1
```
- $b=1,p=2,u=2^{-2}=0.25.$
- 最大有限值：$2^{3-1} × 1.5$ = **6**；
- 最小正规数：$2^{1-1}$ = **1.0**；
- 最小次正规数：$2^{-1}$ = **0.5**；
- 无 Inf/NaN；有 $\pm 0$；有次正规。

忽略符号位，所有可被 FP4 表示的数值为：
```text
000 -> 0      001 -> 0.5    010 -> 1.0    011 -> 1.5
100 -> 2.0    101 -> 3.0    110 -> 4.0    111 -> 6.0
```
**用途**：MXFP4、NVFP4 的元素格式。裸 E2M1 的绝对范围只有 ±6，动态范围 15.6 dB（正规数），单独使用几乎不可行，必须配块缩放。

**注意**：E2M1 的最小正规数是 1.0，最小次正规数是 0.5；不是“最小正规数 0.5”。0.5 是次正规数。
## 缩放格式
### MX Family
MX (Microscaling) 缩放格式家族包括 MXFP8 MXFP6 MXFP4 MXINT8 等格式，是 OCP 的开放规范，每 32 个元素共享一个 E8M0 的缩放因子，元素本身仍使用低精度格式。

对于每个分块 `b_j`：
```text
block j:  x_i = s_j · v_i ,   i = 0..31
          s_j = 2^(e_j − 127) ,  e_j ∈ [0, 254]
          v_i ∈ {E4M3, E5M2, E3M2, E2M3, E2M1, INT8}
```
> 这里的 `v_i ∈ {...}` 表示**元素类型从这些格式中选一种**（整张量/整个算子统一），不是每个元素可以独立换格式；`s_j` 由该 block 的 32 个元素共享。`x_i` 是反量化后的实数，实际存储的是 `v_i` 的码字和 8-bit 的 `e_j`。

**E8M0 缩放格式**：
- 8 bit，纯指数，无符号、无尾数；
- bias 127；可表示 $2^{-127}\sim 2^{127}$；
- `0xFF` = NaN；没有零；
- 所有值都是 2 的整数次幂。

**四种 MX 格式**：
| 格式    | 元素        | 块大小 | 块缩放 | 有效 bpw | 说明                    |
| ------- | ----------- | -----: | ------ | -------: | ----------------------- |
| MXFP8   | E4M3 / E5M2 |     32 | E8M0   |     8.25 | FP8 训练/推理的块缩放版 |
| MXFP6   | E3M2 / E2M3 |     32 | E8M0   |     6.25 | FP6 中间档              |
| MXFP4   | E2M1        |     32 | E8M0   |     4.25 | FP4 推理/训练           |
| MXINT8* | INT8        |     32 | E8M0   |     8.25 | 块浮点整数              |

- *对于 MXINT8 而言，元素本身是一个含 6 位小数的补码定点数，需要再乘以 $2^{-6}$。

> 表中的 `bpw` = **bits per weight**，指含 scale/metadata 的平均每权重存储位数；例如 MXFP4 = 4 + 8/32 = 4.25 bpw。

**优点**：scale 是纯 2 的幂，硬件只需做指数加法；每 32 元素只多 8 bit 元数据（0.25 bpw）。

**缺点**：E8M0 只能取 2 的幂，和理想 scale 最多差约 2 倍（按最近取整则最多 $\sqrt 2$ 倍，按向上取整保证不溢出则接近 2 倍），块内动态范围仍由元素格式决定（例如 E2M1 只有 12 倍）。块内动态范围 = `元素最大有限值 / 元素最小次正规数`：E2M1 为 6/0.5 = 12，E2M3 为 7.5/0.125 = 60，E3M2 为 28/0.0625 = 448，E4M3 为 448/2⁻⁹ ≈ 2.29×10⁵。缩放只能平移这个窗口，不能把它变宽。

对于一个缩放块 $B$ 而言，最理想的缩放因子为
$$
s^*=\dfrac{\max_B}{\text{element\_max}}
$$
也就是将块内绝对值最大的原始值映射到数值表示范围的最大有限值。例如对于 E2M1 的 FP4 格式，块内的最大值 $\max_B=100$，数值表示格式的最大有限值为 $\text{element\_max}=6$，则理想缩放因子为 $s^*=16.67$. 但是我们的缩放因子只支持 $2^{-127}\sim 2^{127}$ 之间的 2 的整数次幂，实际应用时只能取一个近似值 $s$。
- 取最近值：设选取的缩放因子为 $s=2^k$，取 $x=\log_2 s^*$，则有 $\log_2(s/s^*)=\log_2s-\log_2 s^*=k-x$. 由于 $k$ 是四舍五入选取的，有 $|k-x|\le \dfrac12$，即得 $\log_2\dfrac{s}{s^*}\in[-0.5,0.5]$，$s/s^*$ 的最大值为 $2^{0.5}=\sqrt{2}$.
- 向上取整：$\log_2(s/s^*)$ 在 $[0,1)$ 内，所以 $s/s^*$ 最大接近 2。需确保块内最大值不会溢出。
- 向下取整：$s/s^*$ 在 $(0.5,1]$ 内，误差最大也接近 2。
- 以上推导只考虑缩放因子，实际量化误差还需要考虑元素分布、舍入方式及是否发生饱和。

**“取值范围”怎么算**：元素范围 × scale 范围是理论包络。例如 MXFP4 的理论最大值为 6×2¹²⁷ ≈ 1.02e39，理论最小非零值为 0.5×2⁻¹²⁷ ≈ 2.94e−39；但实际每个块的有效范围是“块内最大值的 12 倍以内”，不是整个包络。

### NVFP4
NVFP4 是 NVIDIA Blackwell 的 4-bit 格式，元素仍是 E2M1，但缩放结构不同：
```text
x_i = x_e2m1,i · s_block,b · s_global
      x_e2m1 ∈ E2M1
      s_block: 每 16 个元素一个 E4M3 缩放（无符号，小数，取正值）
      s_global: 每张量一个 FP32 缩放
```
- 块大小 **16**（MX 是 32）；
- 块缩放用 **E4M3**（无符号，可表示非 2 的幂，范围 2⁻⁶…448 的正规数）；
- 再加一层 **FP32 per-tensor** 缩放，把整个张量压进 E4M3 的窗口；
- 有效位宽：4 + 8/16 = **4.5 bpw**，再加 32/N 的全局 scale（N 为张量元素数）。为什么需要两层？E4M3 scale 只有 8 bit，单靠它无法覆盖张量的完整指数范围；FP32 全局 scale 先把张量整体平移，块级 E4M3 再做局部微调。这样比 MXFP4 的 E8M0 更精确，代价是每 16 元素多 8 bit 元数据（0.5 bpw），以及一次全局乘。

![NVIDIA官方博客](https://pic.lycatears.space/i/NwpFro9R)

**训练配方**（Transformer Engine）：
- 权重默认用 **2D scaling**（16×16 块），激活/梯度用 1D（16 元素块）；
- 梯度转换用 **stochastic rounding**（Blackwell 硬件支持）；
- wgrad 对量化误差敏感，额外做 **random Hadamard transform（RHT）** 平滑离群值；
- 累加仍是 FP32，主权重仍是 BF16/FP32。

## 其他格式
### NF4（4-bit NormalFloat）
NF4 是 QLoRA 提出的 **4-bit 码本**，不是 IEEE 浮点，也不是 E2M1：
- 16 个码字对应标准正态分布的 16 个分位点（按分位点构造）；
- 码本范围约 [−1, 1]，非均匀：0 附近密、±1 附近疏；
- 每个 block（通常 64 个元素）共享一个 absmax scale；
- 存储约 4.5 bpw（4 bit + 每 64 元素一个 FP32 absmax）。
典型码本（正半轴）：
```text
0, 0.0796, 0.1609, 0.2461, 0.3379,
0.4407, 0.5626, 0.7230, 1.0
```
**用途**：QLoRA 微调中的权重存储；计算时反量化到 BF16/FP16。NF4 的优势是“为近似正态的权重分布设计”，在极低比特下比均匀 INT4 更贴合分布；劣势是需要查表/解码，且不是硬件原生格式。

### 三值（1.58-bit）与二值
- 三值：$w\in\{-1,0,+1\}$，每个权重信息量 $\log_2 3\approx1.585$ bit；用 per-matrix 的 absmean scale $\gamma$ 反量化：$\hat{W}=\gamma\tilde{W}$。
- 二值：$w\in\{-1,+1\}$，1 bit；通常配 per-tensor/per-channel scale。
- 代表工作：BitNet b1.58、BitNet 2B4T；矩阵乘可退化为加减法，不需要乘法器。
- 注意：三值/二值通常需要 **从头训练或 QAT**，不是把已有 FP16 模型直接量化就能用；它们也不属于 IEEE 浮点格式。三值称为 1.58 bit是基于信息熵的计算结果，物理上仍然需要 2 bit 存储。

## 硬件支持矩阵
以下信息截至 2026-11。

| 平台                                     | 原生低精度能力                                               | 关键限制                                                                  |
| ---------------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------------------- |
| **NVIDIA A100（Ampere）**                | FP16、BF16、TF32、INT8/INT4                                  | 无原生 FP8、FP6、FP4                                                      |
| **NVIDIA H100/H200（Hopper）**           | FP16、BF16、TF32、FP8 E4M3/E5M2、INT8                        | 无原生 FP6、FP4                                                           |
| **NVIDIA L40S / RTX 40（Ada）**          | FP16、BF16、TF32、FP8 E4M3/E5M2、INT8/INT4                   | 无原生 FP6、FP4；TensorRT-LLM 未列出 FP8 block scaling（per-tensor 可用） |
| **NVIDIA B200/GB200（Blackwell）**       | FP16、BF16、TF32、FP8、FP6、FP4；MXFP8/6/4、NVFP4            | 无（格式层面）                                                            |
| **NVIDIA B300/GB300（Blackwell Ultra）** | 同上，FP4 吞吐更高                                           | —                                                                         |
| **NVIDIA Rubin（SM107）**                | FP8、FP6、FP4；NVFP4、MXFP4；UE5M3 scale                     | —                                                                         |
| **AMD MI300X/MI325X（CDNA3）**           | FP16、BF16、FP8 FNUZ（E4M3/E5M2）、INT8                      | 无原生 FP6、FP4；FP8 是 FNUZ，不是 OCP 格式                               |
| **AMD MI350/MI355X（CDNA4）**            | FP16、BF16、FP8 OCP、FP6 E2M3/E3M2、FP4 E2M1；块缩放 MFMA    | —                                                                         |
| **AMD MI250X（CDNA2）**                  | FP16、BF16、INT8                                             | 无 FP8、FP6、FP4                                                          |
| **Intel Gaudi 2**                        | BF16、FP16、FP8 E4M3（最大值 S.1110.111 = 240，含inf）、INT8 | 无 FP6、FP4                                                               |
| **Intel Gaudi 3**                        | BF16、FP16、FP8 E4M3（最大值 S.1111.110 = 448，无inf）、INT8 | 无 FP6、FP4                                                               |
| **Google TPU v5e/v5p/v6e**               | BF16、INT8                                                   | Ironwood 首次在 MXU 原生支持 FP8；以官方文档为准                          |
| **Google TPU v7 Ironwood**               | BF16、FP8、INT8（以官方规格为准）                            | 无 FP6、FP4                                                               |
| **AWS Trainium2**                        | BF16、FP8、INT8                                              | 无 FP6、FP4                                                               |
| **华为 Ascend 910B**                     | FP16、BF16、INT8                                             | 无 FP8；更新型号以 CANN 文档为准                                          |

## 参考文献
- Micikevicius et al., *FP8 Formats for Deep Learning*（OCP FP8 的基础；E4M3/E5M2）：<https://arxiv.org/abs/2209.05433>
- OCP, *Microscaling Formats (MX) Specification v1.0*：<https://www.opencompute.org/documents/ocp-microscaling-formats-mx-v1-0-spec-final-pdf>
- NVIDIA, *Introducing NVFP4 for Efficient and Accurate Low-Precision Inference*：<https://developer.nvidia.com/blog/introducing-nvfp4-for-efficient-and-accurate-low-precision-inference/>
- NVIDIA, *CUTLASS — Blackwell SM100 GEMMs*：<https://docs.nvidia.com/cutlass/latest/media/docs/cpp/blackwell_functionality.html>
- ONNX, *Float stored in 4 / 6 / 8 bits*：<https://onnx.ai/onnx/technical/float4.html>、<https://onnx.ai/onnx/technical/float6.html>、<https://onnx.ai/onnx/technical/float8.html>
- NVIDIA, *TensorRT-LLM — Quantization*：<https://raw.githubusercontent.com/NVIDIA/TensorRT-LLM/main/docs/source/features/quantization.md>
- NVIDIA, *CUTLASS — Rubin Feature Support*：<https://docs.nvidia.com/cutlass/latest/media/docs/pythonDSL/rubin_support.html>
- NVIDIA, *Transformer Engine — NVFP4*：<https://docs.nvidia.com/deeplearning/transformer-engine-releases/release-2.19/features/low_precision_training/nvfp4/nvfp4.html>
- NVIDIA, *TensorRT Unlocks FP4 on GeForce RTX 50*：<https://developer.nvidia.com/blog/nvidia-tensorrt-unlocks-fp4-image-generation-for-nvidia-blackwell-geforce-rtx-50-series-gpus/>
- AMD, *CDNA4 dense MFMA builtins*（FP4/FP6/FP8/block scaling）：<https://rocm-handbook.amd.com/projects/amd-rocm-optimization-guide/en/latest/_sources/compiler-builtins/cdna/cdna4-dense-mfma-builtins.rst>
- AMD, *FP8 GEMM Optimization on CDNA4*：<https://rocm.blogs.amd.com/software-tools-optimization/cdna4-gemm-kernels/README.html>
- AMD ROCm, *Precision support*：<https://rocm.docs.amd.com/en/latest/reference/precision-support.html>
- Intel, *Gaudi 3 AI Accelerators*：<https://www.intel.com/content/www/us/en/products/details/processors/ai-accelerators/gaudi.html>
- Google Cloud, *TPU7x (Ironwood)*：<https://docs.cloud.google.com/tpu/docs/tpu7x>
- AWS, *Trainium2 Architecture*：<https://awsdocs-neuron.readthedocs-hosted.com/en/latest/about-neuron/arch/neuron-hardware/trainium2.html>
- Intel, *Troubleshooting PyTorch Model*：<https://docs.habana.ai/en/latest/PyTorch/Reference/Debugging_Guide/Model_Troubleshooting.html>
