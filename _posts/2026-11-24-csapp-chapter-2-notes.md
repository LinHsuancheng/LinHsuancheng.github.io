---
layout: post
title: CSAPP Chapter 2, notes
date: 2026-11-24
tags: tech csapp
categories: notes
related_posts: false
---

我们读完了 CSAPP 的 Chapter 2，做一点 notes，记录我们觉得值得记录的东西。某种形式的工作量证明。

## 关于 Big endian，和 Little endian

注意到 C 语言的作者用的电脑是小端，因此，在 C 语言，乃至整个现代计算机领域，小端序的地位无可撼动。

## 关于 Bit Strings, Unsigned Integers 和 Signed Integers

总的来说，这个部分我们讨论三个对象：

- Bit Strings $$B := \{1, 0\}^n$$
- Unsigned integers $$U := \{0, 1, \dots, 2^n - 1\}$$
- Two's complement integers $$T := \{-2^{n-1}, \dots, -1, 0, 1, \dots, 2^{n-1} - 1\}$$

它们其实是同一个东西 $Z := \mathbb{Z}/2^n\mathbb{Z}$，我们只是选取了不同代表元，并为不同代表元的集合取不同的名字。

我们记 $U$ $B$ $T$ $Z$ 之间的映射函数为 $$\operatorname{X2Y}$$，其中 $$X, Y \in \{B, U, T\}$$。如果我们有一个运算 $$(\operatorname{op}_Z := + \, \text{or} \, \cdot) \in Z \times Z \to Z$$ 可以以某种方式“lowering”到 $B$ $U$ $T$ 上的运算 $$\operatorname{op}_B, \operatorname{op}_U, \operatorname{op}_T$$，保持交换性质（同态）：

$$
\operatorname{X2Y}(\operatorname{op}_X(x, y)) = \operatorname{op}_Y(\operatorname{X2Y}(x), \operatorname{X2Y}(y)), \quad \forall X, Y \in \{B, U, T\}
$$

我们就可以在任何一个方便的空间（通常是 $U$）上得到我们想要的关于 $\operatorname{op}$ 的性质，并通过 $Z$ 作为中介映射到所有我们想要的空间（例如 $T$）上。CSAPP Chapter 2 的推导大抵如此。

## 关于 Two's Complement 和取补码

我常常把“取反加一（取补码）”和“补码解释”混在一起，这他妈居然是两个事情，但是又共享补码这个名字，我们做一点解释。

“取补码”是取相反数在 $$B = \{0, 1\}^n$$ 上的实现，具体地，它是：

$$
\operatorname{neg}_B(x) := \operatorname{Z2B}(-\operatorname{B2Z}(x)), \quad \forall x \in B
$$

而“补码解释”是把 $B$ 上的 bit string 解释为 $T$ 上的整数，具体地，它是：

$$
\operatorname{B2T}(x) := \operatorname{Z2T}(\operatorname{B2Z}(x)), \quad \forall x \in B
$$

## 关于 C 语言的 signed 和 unsigned，以及 casting

C 语言有时会做 casting，这容易导致一些 buggy 的代码，我们举一个例子。

```c
int foo() {
    return INT_MIN < 1u;
}
```

上面的代码返回 0，然而在我们的直觉中，`INT_MIN` 是一个负数，小于 `1u`（正数），看起来和我们的直觉不太一样。

原因在于 C 语言的 casting 规则要求 signed 被转换为 unsigned（居然不是 unsigned 被转换为 signed），因此 `INT_MIN` 被转换为 unsigned 后变成了一个很大的正数，导致了上面的结果。

## 关于乘法

`(a * 9)` 可以被拆成 `(a << 3 + a)`，编译器用这个来加速程序运行，这已经是老生常谈。然而，如何发射最少的指令来加速运行似乎是一个有趣的话题。例如 `(a * 15)` 可以被拆成 `(a << 3 + a << 2 + a << 1 + a)`——那我们可以做得更好吗？当然可以，`(a * 15)` 可以被拆成 `(a << 4 - a)`，这样我们只需要发射一个移位指令和一个减法指令。那么，最小值是多少？

总的来说，这个最小值的上界似乎和 [NAF](https://en.wikipedia.org/wiki/Non-adjacent_form) 中非零值的个数相关。但是我们还没有来得及学，我们有时间会回到这个话题。

## 关于除法

无符号数的除法比较简单，要计算 $$\frac{x}{y}$$，我们只要找到符合条件的 $$q, r$$ 使得 $$x = qy + r$$，并且 $$0 \le r < y$$。

有趣的是有符号数的除法，总的来说，有符号数除法仍然满足 $$x = qy + r, \quad |r| < |y|$$。

然而，这不能保证除法的唯一性，我们还需要别的除法性质，它们可能包括：

- 对称性质：$$-q(a, b) = q(-a, b) = q(a, -b)$$
- 周期性质：$$r(a, b) = r(a + k|b|, b), \quad \forall k \in \mathbb{Z}$$
- 以及余数性质：$$0 \le r < |b|$$

这些性质并不能完全相容，不同语言根据不同需求选择了不同的除法，例如 C 语言选取对称性质，这可能和现代除法器的实现相关：现代除法器似乎总是一个无符号的 Core 加上符号逻辑实现的，对称性质看起来比较自然。

## 关于浮点数

浮点数的定义中有趣的地方是 Exponent 在 Denormalized Number 和 Normalized Number 中的偏移。

在浮点数规格 $(S, E, M)$ 下，$(s, e, f)$ 对应的浮点值：

$$
V = (-1)^S \cdot M \cdot 2^{E - Bias}
$$

其中：

$$
Bias = 2^{k-1} - 1, \quad E = \begin{cases}
    e, & \text{if } 1 \le e \le 2^k - 2 \\
    e + 1, & \text{if } e = 0
\end{cases}
$$

其中 $k$ 是 Exponent 的位数。

我们看到，$E$ 在 Denormalized Number 和 Normalized Number 中对 $e$ 有不同的偏移，总的来说，这是为了补偿 Denormalized Number 中没有 implied leading one 的影响，保证最大的 Denormalized Number 和最小的 Normalized Number 之间的间隔是连续的，这里的连续指的是最小的 Normalized Number 与最大的 Denormalized Number 之差和相邻的 Denormalized Number（注意它们在数轴上是均匀的）之间的差是相同的。

我们通过计算说明这一点：

在标准 IEEE 配置下，相邻 Denormalized Number 之间的差是 $$\Delta_{denorm} = 2^{1 - Bias} \cdot 0.0 \cdots 01 = 2^{1 - Bias - n}$$

其中 $n$ 是 Fraction 的位数。

最大的 Denormalized Number 是 $$V_{max-denorm} = 2^{1 - Bias} \cdot (1 - 2^{-n}) = 2^{1 - Bias} - 2^{1 - Bias - n}$$

最小的 Normalized Number 是 $$V_{min-norm} = 2^{1 - Bias}$$

二者相差 $$V_{min-norm} - V_{max-denorm} = 2^{1 - Bias - n}$$

因此有 $$\Delta_{denorm} = 2^{1 - Bias - n} = V_{min-norm} - V_{max-denorm}$$

这就实现了从 Denormalized Number 到 Normalized Number 的平滑过渡。