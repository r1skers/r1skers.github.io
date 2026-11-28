---
date: '2026-11-19T00:00:00+09:00'
draft: false
title: '从泊松方程走向不可压缩 Navier–Stokes'
summary: '从封闭方盒中的压力方程出发，研究投影怎样修正速度，以及对流和黏性怎样推进速度场。'
description: '压力方程解到给定容差以后，用它修正的速度场还剩多少散度？'
tags: ["PDE", "Numerical Methods"]
categories: ["Notes"]
series: ["Poisson to Navier-Stokes"]
note_kind: "research"
weight: 1
---

在[泊松主线的自主重写](/notes/systems/poisson-equation/self-directed-rewrite/)里，我们用已知解和残差检查了求解器。现在把它放进不可压缩流动的一个时间步里：先用对流和黏性算出临时速度，再解一个泊松方程，用解的梯度修正速度。这样一来，除了检查泊松残差，还可以直接量一量修正后速度场的散度。

## 课题路线

1. **[封闭方盒里的压力方程](/notes/systems/poisson-to-ns/closed-box-pressure/)**。把四面墙上的边界条件换成齐次 Neumann 条件，观察同一套 Jacobi 迭代在两个已知解上的残差。
2. **[投影这一步](/notes/systems/poisson-to-ns/projection-step/)**。用解的梯度修正临时速度，逐轮比较泊松残差和速度散度。
3. **[从 Jacobi 到共轭梯度](/notes/systems/poisson-to-ns/conjugate-gradient/)**。沿用方盒里的压力方程，比较两种求解器的收敛过程。
4. **[时间推进](/notes/systems/poisson-to-ns/time-stepping/)**。在热方程上改变步长，观察显式推进怎样影响扩散。
5. **[一维环上的对流](/notes/systems/poisson-to-ns/advection/)**。用迎风格式把一个波形沿环搬运一圈，看它回来时保留了多少原来的形状。
6. **[定常边界层](/notes/systems/poisson-to-ns/boundary-layer/)**。在对流和扩散相互平衡的薄层里，比较中心差分与迎风格式。
7. **[Burgers 激波](/notes/systems/poisson-to-ns/burgers-shock/)**。用两种离散写法推进同一个间断，追踪激波的位置。
8. **交错网格上的投影**（尚未发布）。回到课题 2，把压力放在格心、速度分量放在格面，再比较残差和散度。
