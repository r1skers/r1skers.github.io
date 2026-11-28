---
date: '2026-09-24T17:50:45+09:00'
draft: true
title: '泊松方程附录一：从弱形式到离散能量，哪些条件不能省略？'
summary: '回到前两阶段略过的严谨性问题：区分唯一性与存在性，说明 H¹、稠密测试函数和界面条件的作用，并限定能量误差以及有限元与中心差分的关系。'
description: '泊松方程学习主线的第一篇附录：整理连续变分与离散能量背后的函数空间、存在性、界面条件、测试函数稠密性、能量范数和有限差分/有限元等价条件。'
tags: ["PDE", "Sobolev Spaces", "Calculus of Variations", "Numerical Methods"]
categories: ["Notes"]
series: ["Poisson Equation"]
note_kind: "research"
weight: 4
---

> 这是插在 M2 与 M3 之间的**附录初稿**。前两篇文章为了保持主线清晰，先在一维光滑例子中建立了连续能量、弱形式、中心差分和离散能量之间的联系；这篇附录回头检查当时暂时略过的条件。文中会明确区分已经推导的结论、依赖额外假设的延伸，以及尚未完成的证明。一般连续泊松问题的存在性、数值解的全局收敛率和可计算的后验误差估计仍不在当前完成范围内。

# 引言

[第一阶段](/notes/systems/poisson-equation/variation-unique-minimum/)使用两个工具理解连续问题：对能量泛函作一阶变分，用任意测试函数得到弱形式；再展开精确的能量差，证明弱解一旦存在，就是唯一全局最小点。

[第二阶段](/notes/systems/poisson-equation/centered-difference-discrete-energy/)把一维区间放到均匀网格上，得到三对角矩阵，并用

$$
\mathbf z^TA\mathbf z
=\sum_i(z_{i+1}-z_i)^2
$$

证明离散能量同样只有一个最小点。

这条主线没有问题，但一些短句背后其实藏着条件：函数为什么允许有折角却不能跳跃？为什么只测试光滑函数就够了？界面上的电势和通量条件从哪里来？能量更低究竟表示哪一种误差更小？分段线性函数与中心差分又在什么条件下真的给出同一组方程？

这些问题不改变前两阶段的主要结论，却决定了结论可以推广到哪里。

# 先固定对象与假设

考虑有界、连通的 Lipschitz 区域 $\Omega$，以及带 Dirichlet 边界条件的变系数泊松问题

$$
-\nabla\cdot(\varepsilon\nabla u)=f
\quad\text{in }\Omega,
\qquad
u=g
\quad\text{on }\partial\Omega.
$$

假设介电系数满足

$$
\varepsilon\in L^\infty(\Omega),
\qquad
0\lt\varepsilon_0\le \varepsilon(x)
\quad\text{a.e. in }\Omega,
$$

并先取 $f\in L^2(\Omega)$。还需要假设边界数据 $g$ 可以由某个 $H^1(\Omega)$ 函数实现。于是候选电势组成仿射空间

$$
\mathcal V_g
=\{v\in H^1(\Omega):\operatorname{Tr}v=g\},
$$

而保持边界不变的扰动属于

$$
\mathcal V_0=H_0^1(\Omega).
$$

对应的变分泛函是

$$
J[v]
=\frac12\int_\Omega\varepsilon|\nabla v|^2dx
-\int_\Omega fv\,dx.
$$

这里仍沿用“能量泛函”的简称，但要保留[第一篇文章](/notes/systems/poisson-equation/variation-unique-minimum/)中的提醒：在给定外源和边界电势的问题里，$J$ 是产生泊松方程的变分泛函，不能不加说明地把它等同于系统中储存的静电场能量。

# 工具一：测试函数把方程变成弱形式

取任意 $\eta\in\mathcal V_0$，考察 $v+t\eta$。一阶变化为

$$
\left.\frac{d}{dt}J[v+t\eta]\right|_{t=0}
=\int_\Omega\varepsilon\nabla v\cdot\nabla\eta\,dx
-\int_\Omega f\eta\,dx.
$$

因此驻点满足

$$
\int_\Omega\varepsilon\nabla u\cdot\nabla\eta\,dx
=\int_\Omega f\eta\,dx
\qquad
\text{for every }\eta\in H_0^1(\Omega).
$$

这就是弱形式。它只使用一阶弱导数，因此即使 $u$ 没有经典二阶导数，等式仍然有意义。

如果 $u$ 和 $\varepsilon$ 在各个相关区域内足够光滑，就可以分部积分，把弱形式重新读成

$$
-\nabla\cdot(\varepsilon\nabla u)=f.
$$

所以这里应当区分三层陈述：

1. 对 $H^1$ 候选函数作一阶变分，可以直接得到弱形式；
2. 经典解乘测试函数并分部积分，可以得到弱形式；
3. 从弱形式恢复逐点成立的经典方程，需要额外正则性，不能只靠符号移项。

# 工具二：能量恒等式给出最小性与唯一性

假设 $u\in\mathcal V_g$ 已经满足弱形式。对任意另一个候选 $v\in\mathcal V_g$，令

$$
w=v-u\in H_0^1(\Omega).
$$

直接展开泛函差：

$$
\begin{aligned}
J[u+w]-J[u]
&=\int_\Omega
\left(\varepsilon\nabla u\cdot\nabla w-fw\right)dx
+\frac12\int_\Omega\varepsilon|\nabla w|^2dx\\
&=\frac12\int_\Omega\varepsilon|\nabla w|^2dx.
\end{aligned}
$$

第一项由弱形式消失。因为 $\varepsilon\ge\varepsilon_0>0$，右侧非负，所以 $u$ 是全局最小点。

若等号成立，则 $\nabla w=0$ 几乎处处。在连通区域内，$w$ 几乎处处为常数；又因为 $w\in H_0^1(\Omega)$ 具有零边界迹，这个常数只能为零。因此 $v=u$，最小点唯一。

同样的唯一性也可以直接从两个弱解出发。若 $u_1,u_2$ 都满足弱形式，令 $w=u_1-u_2$。两式相减后取测试函数 $\eta=w$，得到

$$
\int_\Omega\varepsilon|\nabla w|^2dx=0,
$$

再由相同的边界论证得到 $u_1=u_2$。

这里真正起作用的是严格正性，而不只是“泛函看起来是二次的”。正介电系数控制梯度，Dirichlet 边界又排除了任意常数偏移。如果改成纯 Neumann 边界，常数偏移不会被排除，唯一性通常只能理解为“相差一个常数”。

# 唯一性不等于存在性

上面的逻辑以“弱解 $u$ 已经存在”为起点，证明它必然是唯一最小点。它没有自动构造出这样一个 $u$。

在当前条件下，连续存在性可以通过 Lax–Milgram 定理或变分法的直接法建立，但还需要系统验证：

- 双线性型的连续性；
- Poincaré 不等式带来的强制性；
- 右端线性泛函的连续性；
- 非齐次边界数据的提升；
- 极小化序列的弱紧性与弱下半连续性，或者等价的抽象定理。

这些步骤在前两阶段没有完整推导，因此目前准确的结论是：

> **连续层面：** 已证明“弱解若存在，则它是唯一全局最小点”；尚未在一般函数空间中证明存在性。

离散层面则不同。对有限维方阵 $A$，正定性给出

$$
A\mathbf z=0
\Longrightarrow
\mathbf z^TA\mathbf z=0
\Longrightarrow
\mathbf z=0.
$$

所以 $A$ 的核为零，方阵 $A$ 可逆。对每个右端向量 $\mathbf b$，$A\mathbf U=\mathbf b$ 都有唯一解。这里的存在性已经由有限维线性代数补齐，但它不能代替连续问题的存在性理论。

# 为什么自然空间是 H¹？

泛函 $J$ 只要求候选函数及其一阶弱导数平方可积，所以自然空间是 $H^1$。这个选择同时允许某些不光滑现象，也排除另一些不光滑现象。

## 折角可以有有限能量

在 $(-1,1)$ 上取

$$
v(x)=|x|.
$$

它在原点没有经典导数，但弱导数为

$$
v'(x)=\operatorname{sign}(x)
\quad\text{a.e.},
$$

并且 $v,v'\in L^2(-1,1)$。因此 $|x|\in H^1(-1,1)$。有限能量空间允许电势曲线出现折角，也允许梯度在界面两侧发生跳跃。

## 函数值跳跃不属于标准 H¹

一维阶跃函数的分布导数是 Dirac 质量 $\delta_0$，它不是 $L^2$ 函数。因此阶跃函数不属于 $H^1(-1,1)$，对应的一阶能量也不能作为有限的 $L^2$ 积分理解。

所以“$H^1$ 容忍不光滑”需要说完整：它能容忍导数的跳跃和函数的折角，但不能容忍穿过一个内部点或通常界面的真实函数值跳跃。

## 一维点值与二维点值并不一样

一维 $H^1(0,1)$ 元素具有唯一的绝对连续代表元。若 $v(0)=0$，则

$$
|v(c)|
=\left|\int_0^cv'(x)dx\right|
\le\sqrt c\,\|v'\|_{L^2(0,1)}.
$$

因此一维中的点值受到 $H^1$ 能量控制。

二维中，$H^1$ 不嵌入 $L^\infty$，点取值也不是 $H^1$ 上的连续泛函。一个具体例子是在

$$
\Omega=B_{1/2}(0)\subset\mathbb R^2
$$

上取

$$
v(x)=\log\log\frac1{|x|}.
$$

它在原点附近无界，但

$$
|\nabla v|
=\frac1{r\log(1/r)},
\qquad
\int_\Omega|\nabla v|^2dx
=\frac{2\pi}{\log2}\lt\infty,
$$

并且 $v\in L^2(\Omega)$，所以 $v\in H^1(\Omega)$。这里必须把区域限制在半径 $1/2$ 的圆盘内；若直接使用整个单位圆盘，同一公式还会在 $r\to1$ 时产生另一处奇性。

# 为什么验证稠密测试函数就够了？

固定 $u\in H^1(\Omega)$，定义弱残差

$$
R(\eta)
=\int_\Omega\varepsilon\nabla u\cdot\nabla\eta\,dx
-\int_\Omega f\eta\,dx.
$$

由 Cauchy–Schwarz 不等式，存在与测试函数无关的常数 $C$，使

$$
|R(\eta)-R(\xi)|
\le C\|\eta-\xi\|_{H^1(\Omega)}.
$$

因此 $R$ 是 $H_0^1(\Omega)$ 上的连续线性泛函。若 $D\subset H_0^1(\Omega)$ 稠密，且

$$
R(\zeta)=0
\qquad\text{for every }\zeta\in D,
$$

那么对任意 $\eta\in H_0^1(\Omega)$，可以选取 $\eta_n\in D$ 使 $\eta_n\to\eta$ 于 $H^1$。连续性给出

$$
R(\eta)=\lim_{n\to\infty}R(\eta_n)=0.
$$

取 $D=C_c^\infty(\Omega)$，就解释了为什么先对光滑紧支撑测试函数验证弱方程已经足够。关键不在于“光滑测试函数很多”，而在于两件事同时成立：测试类稠密，残差连续。

有限元中的“只测试基函数”是另一个有限维结论。若

$$
V_h=\operatorname{span}\{\varphi_1,\ldots,\varphi_m\},
$$

并且线性残差对每个基函数都为零，那么它对 $V_h$ 中每个测试函数都为零。这只得到离散弱方程在 $V_h$ 上成立，并不表示有限个基函数已经在整个 $H_0^1(\Omega)$ 上验证了连续弱方程。

# 界面条件藏在哪里？

设区域被规则界面 $\Gamma$ 分成 $\Omega_-$ 和 $\Omega_+$，介电系数在两侧可以不同。假设

$$
u\in H^1(\Omega)
$$

是全局弱解，并且界面上没有额外的自由面电荷。

首先，全局 $H^1$ 成员在界面两侧的迹相容。因此严格说来，电势连续不是仅由弱方程单独推出，而是已经编码在所选的全局有限能量空间中：

$$
[u]_\Gamma=0.
$$

其次，若解在两个子域内足够光滑，可以分别分部积分。使用同一个由 $\Omega_-$ 指向 $\Omega_+$ 的法向 $n$，界面项必须对所有测试函数消失，从而得到

$$
\varepsilon_-\partial_nu_-
=\varepsilon_+\partial_nu_+,
$$

也就是法向电位移连续。在只有 $H^1$ 正则性时，不能直接把普通梯度逐点限制到界面上；这条条件需要用弱法向迹解释，或者额外假设两侧具有足够正则性。

如果界面存在自由面电荷，法向电位移的跳跃由该面电荷决定，右侧就不再是零。因而准确的结论是：

> 全局 $H^1$ 空间编码了电势迹的相容性；弱方程在“无界面源”的条件下编码了通量连续性。

# 能量可以怎样比较近似解？

定义能量范数

$$
\|w\|_a^2
=\int_\Omega\varepsilon|\nabla w|^2dx.
$$

能量恒等式可以写成

$$
J[v]-J[u]
=\frac12\|v-u\|_a^2.
$$

于是对满足相同边界条件的两个候选 $v_1,v_2$，有

$$
J[v_1]\lt J[v_2]
\quad\Longleftrightarrow\quad
\|v_1-u\|_a\lt\|v_2-u\|_a.
$$

即使不知道精确解 $u$，只要问题的系数、源项和边界条件已知，仍然可以计算两个候选的泛函值并作相对排序。但这个结论只比较能量范数误差：它不自动说明点值误差、$L^2$ 误差或 $L^\infty$ 误差也按相同顺序排列。

这个结构是 Galerkin 最佳逼近和有限元误差分析的重要起点，却还不是一套可以直接驱动自适应网格的后验误差估计器。实际自适应方法还需要把不可知的真误差转化成可计算的残差、通量跳跃或其他估计量。

# 连续结构怎样到达离散矩阵？

第二阶段从中心差分出发，在均匀一维网格上得到

$$
A\mathbf U=\mathbf b,
$$

以及离散能量

$$
E_h(\mathbf V)
=\frac12\mathbf V^TA\mathbf V
-\mathbf b^T\mathbf V.
$$

若 $\mathbf U$ 满足 $A\mathbf U=\mathbf b$，则

$$
E_h(\mathbf U+\mathbf z)-E_h(\mathbf U)
=\frac12\mathbf z^TA\mathbf z.
$$

对一维固定边界矩阵，

$$
\mathbf z^TA\mathbf z
=\sum_i(z_{i+1}-z_i)^2>0
\qquad(\mathbf z\ne0).
$$

所以离散解是唯一全局最小点。它与连续能量恒等式具有相同骨架：线性项由方程消失，剩下严格为正的二次项。

## 分段线性有限元何时给出同一个矩阵？

现在额外选择均匀一维网格和分段线性帽函数 $\varphi_i$。有限元刚度矩阵为

$$
K_{ij}
=\int_0^1\varphi_i'\varphi_j'\,dx,
$$

其内部条目满足

$$
K_{ii}=\frac2h,
\qquad
K_{i,i\pm1}=-\frac1h.
$$

因此乘以 $h$ 后，刚度矩阵具有与中心差分相同的 $(-1,2,-1)$ 三对角结构。

但右端仍要单独检查。有限元的精确载荷是

$$
F_i=\int_0^1f\varphi_i\,dx,
$$

而中心差分使用节点值 $h^2f_i$。只有当

$$
F_i=h f_i
$$

时，乘以 $h$ 后的有限元方程才与中心差分方程完全一致。本例 $f\equiv2$ 时，这个等式恰好精确成立；对一般变源，也可以通过相应的节点求积得到同样形式，但那会额外引入求积近似。

所以更准确的总结是：

> 在一维均匀网格、常系数、分段线性基函数，并采用本例精确或相应节点求积的源项条件下，有限元与中心差分到达同一个代数系统。离开这些条件，两种方法仍可能密切相关，但不能直接写成无条件等号。

# 目前可以画出的完整逻辑图

把已经完成的结论和仍需条件的箭头放在一起，可以写成

$$
\boxed{
\begin{aligned}
&\text{固定外源、边界条件与可容许函数空间}\\
&\quad\Longrightarrow\text{变分泛函}\\
&\quad\Longrightarrow\text{一阶变分为零}\\
&\quad\Longrightarrow\text{弱形式}\\
&\quad\text{在额外正则性下}\Longrightarrow\text{经典泊松方程与界面通量条件},\\[2mm]
&\text{弱形式}+\text{能量恒等式}
\Longrightarrow\text{唯一全局最小点与能量范数误差},\\[2mm]
&\text{中心差分或特定条件下的有限维变分}
\Longrightarrow A\mathbf U=\mathbf b\\
&\quad\Longrightarrow\text{对称正定}
\Longrightarrow\text{唯一离散解与唯一离散能量最小点}.
\end{aligned}}
$$

这张图里还没有一条已经完成的“连续存在性”箭头。它需要 Lax–Milgram 定理或直接法；全局离散误差需要稳定性与一致性分析；实际自适应网格还需要后验误差估计。把这些空缺保留下来，比用一句“能量原理解释了一切”更能反映当前真实的学习位置。

# 这篇附录补上了什么？

| 状态 | 当前结论 |
|---|---|
| 已经推导 | 弱形式与能量驻点的关系；弱解若存在则为唯一全局最小点；中心差分矩阵正定；有限维离散解存在且唯一 |
| 补充核对 | $H^1$ 对折角、跳跃和点值的限制；稠密测试类与连续残差；无界面源时的迹与通量条件 |
| 需要限定 | 能量只直接排序能量范数误差；有限元与中心差分只在特定网格、系数和载荷处理下产生同一系统 |
| 尚未完成 | 一般连续存在性；数值解的全局收敛阶；离散误差与迭代误差的实验分离；可计算的后验误差估计 |

因此，当前最稳妥的一句话总结是：

$$
\boxed{
\text{弱形式与能量恒等式统一了当前泊松问题的连续最小性、唯一性和界面结构，}
}
$$

$$
\boxed{
\text{并把同样的正定结构传递到了离散矩阵与离散能量。}
}
$$

这已经是一条完整而有用的结构链，但它仍保留了清楚的适用条件和下一步问题。

---

弱形式与最小化问题的对应参考 Sergey E. Mikhailov, [*Variational and Computational Methods for PDEs*, §1.1–1.2](https://www.ltcc.ac.uk/media/london-taught-course-centre/documents/Variational-and-Computational-Methods-for-PDEs-%28APPLIED%29.pdf)。$H^1$ 的一维连续代表元及二维点值限制参考 Petru Mironescu, [*Sobolev Spaces. Elliptic Equations*](https://math.univ-lyon1.fr/~mironescu/resources/sobolev_spaces_elliptic_equations_2010.pdf)。迹与分片 $H^1$ 函数的界面拼接参考 J. Schöberl, [*Interactive Finite Elements, §15: Traces*](https://jschoeberl.github.io/iFEM/sobolevspaces/Traces.html)。法向电位移与自由面电荷的跳跃关系参考 MIT 6.013, [*Electromagnetic Fields and Energy, §6.2*](https://web.mit.edu/6.013_book/www/chapter6/6.2.html)。稠密测试空间与弱形式参考 J.-L. Guermond, [*Weak Formulations and Well-Posedness*, Chapter 24](https://people.tamu.edu/~guermond/M661_FALL_2023/chap24.pdf)。
