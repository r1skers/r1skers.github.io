---
date: '2026-11-23T00:00:00+09:00'
draft: false
title: 'From Jacobi to Conjugate Gradients'
summary: 'On a closed box with 32 intervals per side, CG ran for 200,000 steps without reaching tolerance. A pair of coefficients at the wall explains why using the nodal weights from the first study brings the count down to 42.'
description: 'Why does CG miss the pressure residual tolerance after 200,000 steps with the ordinary inner product, yet reach it in 42 with a weighted one?'
tags: ["PDE", "Numerical Methods", "Iterative Methods"]
categories: ["Notes"]
series: ["Poisson to Navier-Stokes"]
note_kind: "research"
weight: 3
---

## 1. Objective {#objective}

The previous study put the pressure solve back into the velocity projection. Every time step will require another such solve. Even after correcting the source in Case B, Jacobi needed 120,920 iterations on the $N=128$ grid to reach the residual tolerance. How many steps could I save by giving the same problem to the conjugate gradient method (CG)? [The Projection Step](/en/notes/systems/poisson-to-ns/projection-step/) · [Case B in the closed box](/en/notes/systems/poisson-to-ns/closed-box-pressure/)

The first surprise came at $N=32$. Jacobi finished in 7,555 iterations. CG with the ordinary inner product still had not reached tolerance after 200,000. At $N=64$, changing only the order in which I added the four neighbors gave two CG runs of 25,141 and 42,573 steps. How could CG be slower than Jacobi on one grid and so sensitive to addition order on another?

## 2. Methods {#methods}

### 2.1 The equation and the stopping rule {#problem-setup}

I divided each side of the unit square $[0,1]^2$ into $N=16,32,64,128$ intervals, giving a spacing of $h=1/N$. Each node $(ih,jh)$ carries an unknown pressure correction. I collect these values into the vector $x$, called $P$ in the first study. Here $x$ denotes the unknown in a linear system. The five-point operator $A_h$ approximates the negative Laplacian. Even reflection across each wall implements the zero normal derivative. With the corrected source from Case B, the system is

$$
A_h x=f,\qquad f_{ij}=(ih)^2+(jh)^2-\frac23-\frac{h^2}{3}.
$$

Both solvers start from zero and use double precision throughout. A run stops when the maximum absolute residual over all nodes falls below $10^{-8}$, with a limit of 200,000 iterations. Jacobi recomputes the residual from the current solution at each iteration. CG updates it by recurrence. At the end of each weighted CG run, I also checked the solution against the original equation.

### 2.2 How do the two inner products and four implementations differ? {#cg-update}

With a zero initial guess, CG sets both the initial residual $r$ and the search direction $p$ to $f$. At each step it applies the five-point operator to obtain $q=A_hp$, then uses inner products to compute the step length and update the solution and residual. The new residual and the old direction together determine the next search direction.

I first used the ordinary inner product, summing the pointwise products over all nodes. For the second set of runs I used the weights from the first study, with $1$ at an interior node, $\tfrac12$ at a noncorner wall node and $\tfrac14$ at a corner. Within each set I compared four mathematically equivalent implementations.

| Variant | Order of the four neighbors | Inner product |
|---|---|---|
| a | Right, left, up, down | Sum pointwise products with `np.sum` |
| b | Same as a | Flatten the arrays and take their dot product with `@` |
| c | Left, right, down, up | Same as a |
| d | Same as c | Same as b |

Variants a and c differ only in neighbor addition order, so I could compare them one step at a time. With weights, a and c compute `np.sum(u * v * w)`, while b and d compute `(u * w).ravel() @ v.ravel()`. These two expressions also group the three factors differently.

<details>
<summary>Where does the weighted inner product enter the CG update?</summary>

Here is the core loop from `conjugate_gradient.py`. The array `w` holds the nodal weights. The choice of variant determines `apply_A` and `weighted_dot`. Initially `x` is zero, `r` and `p` are copies of the source, and `rs_old` is the weighted inner product of the residual with itself.

```python
q = apply_A(p, h)
alpha = rs_old / weighted_dot(p, q, w)

x = x + alpha * p
r = r - alpha * q
rs_new = weighted_dot(r, r, w)

beta = rs_new / rs_old
p = r + beta * p
rs_old = rs_new
```

At the start of each step, `np.max(np.abs(r))` tests for convergence. The quantity `weighted_dot(r, r, w)` enters the step-length calculation.

</details>

## 3. Results {#results}

### 3.1 How many steps does the ordinary inner product take? {#ordinary-results}

I reproduced the reference stopping counts for variants a and c on all four grids with my own CG update. The b and d columns come from the reference data. The Jacobi counts come from the first study.

| $N$ | CG a | CG b | CG c | CG d | Jacobi |
|---:|---:|---:|---:|---:|---:|
| 16 | 312 | 315 | 316 | 317 | 1,887 |
| 32 | At limit | At limit | At limit | At limit | 7,555 |
| 64 | 25,141 | 116,067 | 42,573 | 175,108 | 30,228 |
| 128 | 1,517 | 1,571 | 1,513 | 1,532 | 120,920 |

[![CG residuals with the ordinary inner product on four grids. The curves for a and c overlap at first and then separate. On the grid with 32 intervals neither reaches tolerance.](unweighted-cg-residuals.en.png)](unweighted-cg-residuals.en.png)

The horizontal line marks the residual tolerance. The vertical line marks the Jacobi stopping count for the same problem. In the lower-left panel ($N=64$), both a and c have a maximum absolute residual of about 7.5523070 at step 10. Their curves appear to coincide. Farther to the right, a finishes before Jacobi and c finishes after it. Section 4.3 traces the first difference down to a single node. The upper-right panel ($N=32$) raised a more basic question. All four variants ran to the limit. Did $A_h$ with mirrored boundaries have the symmetry that ordinary CG needs?

### 3.2 What changes with nodal weights? {#weighted-results}

I kept the grid, reflection rule and tolerance fixed and changed the inner product used for the CG step length and direction. At initialization the weighted solver also subtracts the weighted mean from $f$. On all four grids that mean evaluates to exactly zero for corrected Case B, so both sets of runs used the same source.

| $N$ | Weighted a | Weighted b | Weighted c | Weighted d | Jacobi |
|---:|---:|---:|---:|---:|---:|
| 16 | 17 | 17 | 17 | 17 | 1,887 |
| 32 | 42 | 42 | 42 | 42 | 7,555 |
| 64 | 89 | 89 | 89 | 89 | 30,228 |
| 128 | 182 | 182 | 182 | 181 | 120,920 |

I substituted each final $x$ back into $f-A_hx$. The maximum absolute value of this recomputed residual was also below $10^{-8}$ for every variant on every grid. The $N=32$ case that had run for 200,000 steps now needed just 42. For variant c, doubling $N$ from 32 to 64 and again to 128 roughly doubled the count each time, from 42 to 89 to 182.

In one timing on the $N=128$ grid, weighted CG (variant c) took about 78 milliseconds and Jacobi took 55.5 seconds. Claude's repeat gave 36 milliseconds and 46.2 seconds, with the same iteration counts. Both timings put one CG solve in the tens of milliseconds and one Jacobi solve in the tens of seconds.

## 4. Discussion {#discussion}

### 4.1 How does CG choose how far to go and in which direction? {#cg-intuition}

#### 4.1.1 How long should the step be in one dimension?

Start with an equation we can solve in our heads, $2x=3$. Look for a function whose derivative is $2x-3$. The parabola $E(x)=x^2-3x$ opens upward, and its minimum lies exactly at the solution.

Suppose $x_0=1$. The residual is $r_0=3-2x_0=1$. The slope there is $E'(1)=-1$, so moving to the right, along the residual, initially lowers the energy. How far should we go? Write the new position as $x_0+\alpha r_0=1+\alpha$ and evaluate the energy as a function of the step length.

$$
E(1+\alpha)=(1+\alpha)^2-3(1+\alpha)=\alpha^2-\alpha-2.
$$

Differentiating with respect to $\alpha$ and setting $2\alpha-1=0$ gives $\alpha=\tfrac12$. We land at $x_1=1+\tfrac12=1.5$, which satisfies $2x_1=3$. This is where the distinction between residual and error clicked for me. The left side of the equation was short by $1$, yet $x$ only had to move $0.5$, because increasing $x$ by one unit increases the left side by two.

#### 4.1.2 Why does the exact solution still minimize the energy for a matrix? {#energy-gap}

On paper I first wrote the scalar equation as $ax-b=0$. Integrating the left side with respect to $x$ and dropping the additive constant gives $\tfrac12 ax^2-bx$. In several dimensions the unknown becomes a vector $x$ and the coefficient becomes a matrix $A$. The expressions $x^\top A x$ and $b^\top x$ still give scalar values. Suppose $A$ is symmetric positive definite and define

$$
E(x)=\tfrac12 x^\top A x-b^\top x.
$$

Symmetry gives the gradient $Ax-b$, so the exact solution $x_*$ satisfying $Ax_*=b$ is a stationary point. Is it a minimum? I wrote an arbitrary approximation as $x=x_*+e$, where $e$ is its error. Substitution collects all the terms involving $x_*$ alone into $E(x_*)$ and leaves the following terms.

$$
\begin{aligned}
E(x_*+e)
&=\tfrac12(x_*+e)^\top A(x_*+e)-b^\top(x_*+e)\\
&=E(x_*)+\tfrac12 x_*^\top A e+\tfrac12 e^\top A x_*\\
&\quad-b^\top e+\tfrac12 e^\top A e.
\end{aligned}
$$

Look at the two cross terms. The scalar $x_*^\top A e$ equals its transpose $e^\top A^\top x_*$. Since $A^\top=A$, each cross term contributes half of $e^\top A x_*$. Together they give $e^\top A x_*=e^\top b=b^\top e$, using the equation for the exact solution. This cancels the term $-b^\top e$ and leaves just the quadratic term in the error.

$$
E(x_*+e)-E(x_*)=\tfrac12 e^\top A e.
$$

Here is where positive definiteness enters. For every $e\ne0$, the right side is strictly positive. Moving away from the exact solution in any direction raises the energy, and only $e=0$ attains the minimum. In the scalar example, $x=1$ gives $e=1-1.5=-0.5$. The predicted energy gap is $\tfrac12\times 2\times(-0.5)^2=0.25$, exactly $E(1)-E(1.5)=(-2)-(-2.25)$.

#### 4.1.3 How do we take a step when the exact solution is unknown?

The exact solution helped explain why minimizing the energy works. During the iteration we can compute the residual $r=b-Ax$. In the notation above it equals $-Ae$, which is also the negative gradient of the energy. We can therefore take $p=r$ for the first direction. In several dimensions this step generally takes us to the minimum **along the current line**. We still have to choose the next direction.

First compute the length of the step. Let $q=Ap$. At $x+\alpha p$ the residual becomes $r-\alpha q$. The new gradient is $-(r-\alpha q)$, and its inner product with $p$ gives the slope along the line. That slope vanishes at the line minimum. Substituting $p=r$ for the first step gives the expression in the code.

$$
\langle p,r-\alpha q\rangle=0
\quad\Longrightarrow\quad
\alpha=\frac{\langle r,r\rangle}{\langle p,q\rangle}.
$$

In the scalar example $p=r=1$ and $q=2p=2$, so we recover $\alpha=\tfrac12$.

Now suppose we have minimized the energy along the first direction. How can we move again while keeping the slope along that direction at zero? CG adds a multiple of the old direction to the new residual, giving $p_{\mathrm{new}}=r_{\mathrm{new}}+\beta p$. The code in Section 2.2 shows how it computes $\beta$. For a symmetric positive definite operator in exact arithmetic, the directions satisfy $\langle p^{(k)},Ap^{(l)}\rangle=0$ for $k\ne l$. A step along $p^{(l)}$ therefore leaves the slope along the earlier $p^{(k)}$ unchanged. That's how I picture conjugate directions.

### 4.2 What does CG require, and does the five-point operator satisfy it? {#wall-inner-product}

In the calculation above, symmetry let us combine the cross terms. Positive definiteness made the energy increase when we moved away from the solution. Now take the five-point operator $A_h$ in the closed box. Under the ordinary inner product, is the matrix symmetric near a wall?

Choose a noncorner wall node $E$ and its neighbor $I$ one spacing inside the box. In the equation at $E$, the missing exterior neighbor reflects onto $I$, so $I$ is counted twice. In the equation at $I$, the node $E$ is counted once. Removing the common factor $1/h^2$ gives the two coefficients for this edge.

$$
h^2(A_h)_{EI}=-2,\qquad h^2(A_h)_{IE}=-1.
$$

Symmetry under the ordinary inner product requires these entries to agree. This pair already breaks the symmetry used in the CG derivation. I met the same edge when counting flux in the first study. Giving the wall node half weight and the interior node full weight balanced their contributions. Here, multiplying the wall row by $\tfrac12$ and the interior row by $1$ gives $-1$ on both sides. At a corner, the corner node counts its neighboring wall node twice, while that wall node counts the corner once. The wall node already has half weight, so the corner needs another factor of one half, giving $\tfrac14$.

Let $W_{ij}$ denote the weight of grid node $(i,j)$ and place the nodal weights on the diagonal of $W$. Once each edge is balanced, $WA_h$ is symmetric. Equivalently, for any two grid functions $u,v$,

$$
\langle u,A_hv\rangle_W=\langle A_hu,v\rangle_W,\qquad
\langle u,v\rangle_W=\sum_{i,j}W_{ij}\,u_{ij}v_{ij}.
$$

Positive definiteness still needs a check. Adding a constant to the pressure everywhere preserves all pressure differences, so $A_h\mathbf{1}=0$. On the full grid space the weighted energy is flat in that direction. The corrected source has zero weighted mean. Starting from zero, the iterates remain in the zero-weighted-mean subspace in exact arithmetic. This excludes the nonzero constant fields, and $A_h$ is symmetric positive definite in the weighted inner product on that subspace.

We can now return to the hand calculation in Section 4.1. The energy for this box is $E_W(x)=\tfrac12\langle x,A_hx\rangle_W-\langle f,x\rangle_W$. Its slope along $p$ is $-\langle p,r\rangle_W$, so checking whether the residual is orthogonal to the search direction at the minimum requires those same weights. The weights that canceled the fluxes in the first study have found their way into the CG step length.

<details>
<summary>Why does every nonconstant field have positive quadratic energy?</summary>

Group the two ends of each grid edge in $\langle v,A_hv\rangle_W$. For an edge joining nodes $s,t$, let $\gamma_{st}=-W_s(A_h)_{st}=-W_t(A_h)_{ts}>0$ be the magnitude of its balanced coefficient. The two contributions give
$\gamma_{st}[v_s(v_s-v_t)+v_t(v_t-v_s)]=\gamma_{st}(v_s-v_t)^2$.
The energy is a sum of squared differences with positive weights. It vanishes only if all neighboring nodes have the same value. The grid is connected, so such a field is constant. Imposing zero weighted mean leaves only the zero vector.

</details>

### 4.3 What happens to the residuals and stopping counts when we reorder the neighbors? {#roundoff}

I worked backward from the stopping rule. The count depends on the residual, whose first update is $r^{(1)}=r^{(0)}-\alpha_0 q^{(0)}$. In the scalar example, computing $q$ just meant multiplying $p$ by 2. On the grid, computing $q^{(0)}=A_hp^{(0)}$ involves adding four neighbors. Unweighted variants a and c start with the same $p^{(0)}=r^{(0)}=f$ and both use `np.sum` for the inner product. My guess was that the first difference would turn up in the sum of those four values.

Take the interior node $(i,j)=(53,63)$ on the $N=64$ grid. Both variants start by adding the left and right neighbors and obtain the same result. Variant a then adds the upper neighbor followed by the lower one. Variant c adds the lower neighbor first. Rounding of the intermediate sums in double precision gives the following values.

| Variant | Sum $S$ of the four neighbors | $q^{(0)}=(4p^{(0)}-S)/h^2$ at this node |
|---|---:|---:|
| a | `3.9531250000000004` | `-4.000000000001819` |
| c | `3.953125` | `-4` |

The sums are adjacent double-precision numbers. Computing $q^{(0)}$ divides their difference in magnitude by $h^2$, equivalent here to multiplying by $64^2$, which gives about $1.819\times10^{-12}$. Across the grid, 418 of the 4,225 entries of $q^{(0)}$ differ. This vector enters the denominator of the step-length formula, and the two values of $\alpha_0$ differ by about $2.082\times10^{-17}$. After one update the residuals differ at 4,170 nodes, yet the maximum absolute residuals still agree to all 13 printed significant digits. That explains why the curves initially appear to overlap.

My next guess was that weighting would slow the separation. This time I measured the **difference between the full residual arrays**. At each step I took the maximum absolute entry of $r_a-r_c$ and divided it by the maximum absolute entry of $r_c$ at that same step. The figure compares this relative difference with the maximum absolute residual used in the stopping rule.

[![On the N=64 grid the relative difference between the residual arrays of a and c grows quickly under both inner products. The right panel shows the maximum absolute residual of c. Weighted CG reaches tolerance at step 89.](cg-roundoff-and-residual.en.png)](cg-roundoff-and-residual.en.png)

At step 20 the relative differences were 0.1397 without weights and 0.1391 with them. That overturned my prediction about their early growth. By step 89 the weighted runs differed by 0.8322 on this relative scale, yet the maximum absolute residual of c was only $5.750\times10^{-9}$ and a had also reached tolerance. The denominator in the relative difference was tiny. Two arrays that close to zero can differ by 80 percent on this scale and both pass the same absolute tolerance.

I can trace where roundoff first enters the recurrence and use the wall coefficients to explain why the inner product matters. One question remains open on this $N=64$ grid. Why did the unweighted runs finish 17,432 steps apart, while the weighted runs both crossed the threshold at step 89? The first rounding difference alone does not give me those stopping counts.

*These experiments come from my notes for Study 03, October 31 to November 3, 2026. I wrote the core updates for ordinary and weighted CG. Claude generated the original reference data and figures, checked the boundary coefficients and wrote the script that compares the residual arrays step by step. The second figure uses data recomputed with the study's solvers. Codex organized the run scripts, the single-step comparison and the four-variant weighted comparison. GPT and I wrote the explanations of step length, conjugate directions and weighted positive definiteness in Sections 4.1 and 4.2.*
