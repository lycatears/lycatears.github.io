---
layout: post
title: 微积分复习笔记
date: 2026-11-30 21:01:56
hide: true
categories: 学习
cover: https://pic.lycatears.space/i/oV4Nesnn
tags:
  - 数学
  - Python
  - AI
  - 机器学习
---
## 导数与局部线性化
在高中我们知道，一元函数 $f(x)$ 的导数为
$$f'(x)=\lim_{h\to 0}\dfrac{f(x+h)-f(x)}{h}$$
在 $x$ 附近，曲线 $y=f(x)$ 可以用一条直线近似估计：
$$f(x+h)=f(x)+hf'(x)+o(h)$$
其中 $o(h)$ 表示 $h$ 的高阶无穷小。这条直线就是曲线 $y=f(x)$ 在 $x$ 处的切线，斜率为 $f'(x)$。当 $h$ 充分小时，$o(h)$ 可以忽略不计，但当 $h$ 较大时，二次项和更高次数的项就不能忽略了。
