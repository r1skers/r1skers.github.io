---
date: '2026-11-19T00:00:00+09:00'
draft: false
title: 'The Pressure Equation in a Closed Box'
summary: 'Two Poisson problems have known exact solutions. The same Jacobi iteration reaches the residual tolerance for one, while the other is still on a plateau after 200,000 iterations. Counting fluxes along the grid edges predicts the height of that plateau.'
description: 'With zero normal flux at all four walls, why does the Jacobi residual reach the tolerance in Case A but level off in Case B?'
tags: ["PDE", "Numerical Methods", "Iterative Methods"]
categories: ["Notes"]
series: ["Poisson to Navier-Stokes"]
note_kind: "research"
weight: 1
---

## 1. Objective {#objective}

In my [earlier work on the Poisson equation](/en/notes/systems/poisson-equation/self-directed-rewrite/), I fixed the solution at zero along all four sides of a square. I now want to use that solver for the pressure projection in incompressible flow, which changes the boundary conditions. The projection adjusts a provisional velocity using the gradient of a pressure correction. The provisional velocity already has zero normal component at the walls. To keep the corrected velocity from crossing a wall, the normal derivative of the pressure correction must also vanish there.

Before coupling the solver to the velocity field, I tested it on its own. I chose two problems with exact solutions that satisfy the wall condition, applied the same Jacobi iteration to both, and refined the grid to see how the residual and the solution error changed. I expected both problems to reach the prescribed residual tolerance.

## 2. Methods {#methods}

### 2.1 Problem setup {#problem-setup}

Let $p$ be the pressure correction, $\Omega=[0,1]^2$ the box, and $n$ the outward unit normal. Inside the box, $p$ satisfies the Poisson equation with homogeneous Neumann boundary conditions on all four walls.

$$
-\Delta p(x,y)=f(x,y),\quad (x,y)\in\Omega,
\qquad \left.\frac{\partial p}{\partial n}\right|_{\partial\Omega}=0.
$$

For each case I chose the continuous solution first, then computed the source from $f=-\Delta p$.

| Case | Exact continuous solution $p(x,y)$ | Source $f(x,y)$ |
|---|---|---|
| A | $\cos(\pi x)\cos(\pi y)$ | $2\pi^2\cos(\pi x)\cos(\pi y)$ |
| B | $(x^2+y^2)/6-(x^4+y^4)/12$ | $x^2+y^2-2/3$ |

Dividing each side into $N$ intervals gives a grid spacing of $h=1/N$. At node $(ih,jh)$, let $f_{h,ij}=f(ih,jh)$ be the sampled source and $P_{ij}$ the unknown pressure correction. Both indices run from $0$ to $N$, so there are $(N+1)^2$ unknowns, including the wall and corner values. At an interior node, the five-point stencil uses the node itself and its four neighbors, each one grid spacing away.

[![The five-point stencil connects the center to its left, right, upper, and lower neighbors. The formula on the right gives the neighbor sum and the discrete negative Laplacian.](five-point-stencil.en.svg)](five-point-stencil.en.svg)

At a wall, a reflected node supplies the missing neighbor. For example, at the left wall we set $P_{-1,j}=P_{1,j}$. Let $S_{ij}(P)$ denote the sum of the four neighbor values after reflection. The discrete operator and the residual at iteration $k$ are then

$$
(A_hP)_{ij}=\frac{4P_{ij}-S_{ij}(P)}{h^2},\qquad
r^{(k)}=f_h-A_hP^{(k)}.
$$

### 2.2 Jacobi iteration and measurements {#jacobi-iteration}

I used $N=16,32,64,128$ for both cases, with double-precision arithmetic (FP64) and an initial guess of zero at every node. At the start of each iteration I checked $\max_{ij}|r^{(k)}_{ij}|$. If it was below $10^{-8}$, I recorded the stopping iteration $K=k$. Otherwise, I updated every node using neighbor values from the previous iterate.

$$
P_{ij}^{(k+1)}=\frac{S_{ij}(P^{(k)})+h^2 f_{h,ij}}{4}.
$$

I capped each run at 200,000 iterations and recorded the maximum absolute residual and the arithmetic mean of the pressure correction over all nodes. A single maximum leaves open whether a few nodes have large residuals or the entire grid has nearly the same residual. To check this for Case B, I ran exactly 10,000 iterations at $N=16$ and took the minimum and maximum of the signed residual over the grid.

<details>
<summary>NumPy code for the node-by-node residual check</summary>

```python
import numpy as np

def neighbors_sum(P):
    q = np.pad(P, 1, mode="reflect")
    return (q[:-2, 1:-1] + q[2:, 1:-1]
            + q[1:-1, :-2] + q[1:-1, 2:])

N = 16
h = 1.0 / N
x = np.arange(N + 1) * h
X, Y = np.meshgrid(x, x, indexing="ij")
F = X**2 + Y**2 - 2/3
P = np.zeros_like(F)
for _ in range(10_000):
    P = 0.25 * (neighbors_sum(P) + h**2 * F)

r = F - (4 * P - neighbors_sum(P)) / h**2
print(r.min(), r.max())
```

</details>

### 2.3 Source correction and solution error {#source-correction}

For a comparison run I changed the source in Case B to $f'=f_h-h^2/3$ and kept the other parameters fixed. The derivation is in [Section 4.2](#residual-plateau). In code, the corrected source array is

```python
F = X**2 + Y**2 - 2/3 - h**2 / 3
```

I used the corrected residual $r'=f'-A_hP$ to decide when to stop. To measure the solution error, I still compared against the exact continuous solution of the original Case B. With only the normal derivative prescribed at the walls, adding a constant to a solution preserves both the equation and the boundary conditions. To remove this ambiguity, I subtracted the arithmetic mean from the numerical solution $P$ and, separately, from the sampled exact solution $p_h$. I then took the largest absolute difference between corresponding nodes.

$$
E_\infty=\max_{i,j}\left|(P_{ij}-\overline P)-(p_{h,ij}-\overline{p_h})\right|.
$$

## 3. Results {#results}

### 3.1 The original cases A and B {#original-cases}

The table gives the reference data from the original experiment. In Case A the maximum absolute residual fell below $10^{-8}$ on all four grids. Case B used all 200,000 iterations on every grid and was still above tolerance.

| $N$ | Iterations to tolerance in A ($K$) | Maximum absolute residual in B at iteration 200,000 |
|---:|---:|---:|
| 16 | 1,104 | 1.302083e−3 |
| 32 | 4,435 | 3.255208e−4 |
| 64 | 17,759 | 8.138021e−5 |
| 128 | 71,062 | 2.034505e−5 |

[![The top panels show the maximum absolute residual for A and B. The bottom panels show the arithmetic mean of the solution in B over the final 100,000 iterations on each grid.](phenomenon.en.png)](phenomenon.en.png)

In the upper-right panel, the residual for Case B falls at first and then levels off. Each doubling of $N$ lowers the plateau to about a quarter of its previous height. The four lower panels show the arithmetic mean of the pressure correction, each on its own vertical scale. Over the final 100,000 iterations the mean continues to grow almost linearly, even though the residual has leveled off.

At $N=16$, the smallest signed residual after 10,000 iterations was $+0.00130208333329$ and the largest was $+0.00130208333338$. The residuals at all nodes had the same sign and almost the same value.

### 3.2 Case B with the corrected source {#corrected-case-b}

With $f'$ in place of $f_h$, all four grids reached the stopping tolerance within the iteration limit. The last column gives the maximum nodal error $E_\infty$ after subtracting the respective means from the numerical and exact solutions.

| $N$ | Stopping iteration $K$ | Maximum absolute residual at $K$ | Maximum nodal error $E_\infty$ against the continuous solution |
|---:|---:|---:|---:|
| 16 | 1,887 | 9.971473e−9 | 8.544912e−4 |
| 32 | 7,555 | 9.998530e−9 | 2.153175e−4 |
| 64 | 30,228 | 9.999667e−9 | 5.404053e−5 |
| 128 | 120,920 | 9.999894e−9 | 1.353586e−5 |

As the grid spacing halved, the ratios of coarse-grid error to fine-grid error were 3.97, 3.98, and 3.99, close to the factor of four expected for second-order convergence. Why did subtracting one constant from the source allow the residual in Case B to drop below its original plateau? To answer that, it helps to follow the flux along the grid edges near a wall.

## 4. Discussion {#discussion}

### 4.1 Why does flux balance give each corner a weight of 1/4? {#corner-weights}

Start with the grid connectivity. In a five-point stencil, flux travels along horizontal and vertical edges. An interior node has four neighbors, a wall node away from a corner has three, and a corner has two.

Along an edge from node $s$ to node $t$, the flux density in that direction is $q_{s\to t}=(P_s-P_t)/h$. Looking along the same edge from the other end reverses the sign. Whatever leaves one node enters the other. When we add up the net outflows at all nodes, these internal contributions should cancel edge by edge. No flux passes through the walls, so the net outflow from the whole box should be zero.

For the reflected stencil in Section 2.1 to preserve this balance, we need to count **how many times the same edge appears in the equations at its two ends**. Let $W_s$ be the weight given to the equation at node $s$. Near the lower-left corner, follow two edges in turn.

1. **From the interior to the lower wall.** Take $I=(h,h)$ and the wall node $E=(h,0)$ directly below it. In the equation at $I$, its lower neighbor $E$ appears once. At $E$, the upper neighbor is $I$, and the missing lower neighbor reflects onto $I$ as well. The same edge therefore appears twice at $E$, with the opposite flux direction. For the weighted contributions to cancel, $W_I=2W_E$. Giving the interior node weight $1$ fixes the wall weight at $1/2$.
2. **Along the wall to the corner.** One step left of $E$ is the corner $C=(0,0)$. In the equation at $E$, its left neighbor $C$ appears once. At $C$, the right neighbor is $E$ and the missing left neighbor reflects onto $E$. Again the count is one at one end and two at the other. Thus $W_E=2W_C$, which fixes the corner weight at $W_C=W_E/2=1/4$. The same reasoning applies at the other three corners.

Adjacent interior nodes each count their shared edge once and must have the same weight. Since the grid is connected, assigning weight $1$ to one interior node fixes all the remaining weights. The dashed outlines in the figure give a geometric check. The area belonging to an interior node is $h\times h$, to a wall node $h\times(h/2)$, and to a corner $(h/2)\times(h/2)$.

[![The upper panel shows cancellation on a one-dimensional grid with mirrored endpoints. The lower panel shows the areas and weights of interior, wall, and corner nodes in two dimensions.](node-area-weights.en.svg)](node-area-weights.en.svg)

<details>
<summary>Check the flux cancellation with left and right differences in one dimension</summary>

The three nodes in the upper panel are $P_0,P_1,P_2$, from left to right. Reflection gives $P_{-1}=P_1$ and $P_3=P_1$. Multiplying the discrete operator by $h^2$ leaves just the differences along the two edges.

1. Give the left endpoint, interior node, and right endpoint equations the weights $a,b,c$, respectively.
2. Define the two **edge differences**, $d_L=P_0-P_1$ on the left and $d_R=P_1-P_2$ on the right.
3. Rewrite the three rows in terms of these differences.
   - Left endpoint: $2P_0-2P_1=2d_L$.
   - Interior node: $2P_1-P_0-P_2=(P_1-P_0)+(P_1-P_2)=-d_L+d_R=d_R-d_L$.
   - Right endpoint: $2P_2-2P_1=-2d_R$.
4. Multiply each row by its weight and add the rows. Cancellation requires $a(2d_L)+b(d_R-d_L)+c(-2d_R)=0$.
5. Collect the coefficients of the two differences to get $(2a-b)d_L+(b-2c)d_R=0$.

With $P_1$ fixed, changing $P_0$ varies only $d_L$, and changing $P_2$ varies only $d_R$. For the sum to vanish for arbitrary node values, both coefficients must vanish, so $2a-b=0$ and $b-2c=0$. Setting $b=1$ gives $(a,b,c)=(\tfrac12,1,\tfrac12)$.

</details>

Back in the square, $(A_hP)_{ij}$ is the discrete flux divergence at a node. Multiplying by the area $h^2W_{ij}$ assigned to that node gives its net outflow. Cancellation along the edges then gives the following identity for any nodal field $P$.

$$
\sum_{i,j}h^2W_{ij}(A_hP)_{ij}=0.
$$

For $A_hP=f_h$ to have a solution, the source on the right must also sum to zero with these weights.

Case A meets this condition. Its source is antisymmetric about $x=1/2$. Corresponding nodes in columns $i$ and $N-i$ have equal weights and opposite source values, so their contributions cancel in pairs.

### 4.2 Why does Case B have a residual plateau when it has an exact continuous solution? {#residual-plateau}

If we sum the source in Case B with the same weights, do we still get zero as we did in A?

**In the continuous box**, the source is $f=x^2+y^2-2/3$. The integrals of $x^2$ and $y^2$ over the unit square are each $1/3$, so together they cancel the constant term. The source integrates to zero, consistent with zero net flux through the walls.

**On the grid**, consider $x^2$ alone. Along the $x$ direction the endpoints carry half weight and the interior nodes full weight. This is the trapezoidal rule for area under a curve. Join two adjacent samples on the parabola with a straight line, and the segment lies above the curve. Each trapezoid therefore counts a little extra area. Over the entire interval the excess is $h^2/6$. The same calculation for $y^2$ gives another $h^2/6$. The weighted mean of the sampled source is therefore $h^2/3$.

**For the residual**, each iterate gives the difference between the source and the discrete operator applied to the current solution. Taking the weighted sum of each term and dividing by the sum of the weights gives its weighted mean. An overbar with subscript $w$ denotes that mean below.

$$
\overline{r^{(k)}}_w
=\overline{f_h}_w-\overline{A_hP^{(k)}}_w
=\frac{h^2}{3}-0=\frac{h^2}{3}.
$$

Since the weighted mean stays at $h^2/3$, the maximum absolute residual must be at least that large. For $N=16$, the lower bound is $1/768\approx0.001302083$. In Section 3.1, the minimum and maximum signed residuals at iteration 10,000 were both close to $+1/768$. By the time the curve leveled off, the measured residual had reached the theoretical bound to the precision shown. Halving the grid spacing reduces the bound by a factor of four, just as the measured plateau heights do across the four grids.

**The same calculation gives the source correction.** Subtracting $h^2/3$ at every node gives a new source $f'=f_h-h^2/3$ with zero weighted mean. In Section 3.2 the residual fell below $10^{-8}$, so the iteration met the tolerance for the corrected equation. The last column in that table answers a separate question about the distance to the original continuous solution. After removing the arbitrary constants, halving the grid spacing reduced the maximum nodal error by about a factor of four.

<details>
<summary>Calculate the extra area in the trapezoidal rule</summary>

Set $x_i=i/N$ and $h=1/N$. The endpoint values are $0$ and $1$, each with half weight. Using the sum of squares $\sum_{i=1}^{N-1}i^2=(N-1)N(2N-1)/6$ gives

$$
\overline{x^2}_w
=\frac{1}{N}\left(\sum_{i=1}^{N-1}\frac{i^2}{N^2}+\frac12\right)
=\frac{(N-1)(2N-1)}{6N^2}+\frac{1}{2N}
=\frac13+\frac{h^2}{6}.
$$

The exact area under the parabola is $1/3$. The remaining $h^2/6$ is the extra area counted by the trapezoids.

</details>

<details>
<summary>Check the difference at the wall and the drift in the mean</summary>

**Substituting the exact solution into the stencil.** Write $p(x,y)=g(x)+g(y)$ with $g(x)=x^2/6-x^4/12$. At an interior node, expanding $g(x+h)$ and $g(x-h)$ and using $g^{(4)}=-2$ gives $-g''(x)+h^2/6$ for the negative second difference in one direction. Adding both directions gives $(A_hp_h-f_h)_{ij}=h^2/3$. At a noncorner node on the wall $x=1$, both horizontal neighbors take the value at $x=1-h$ by reflection. Since $g'''(1)=-2$, the difference there becomes $h^2/3-2h/3$. This difference is evaluated point by point on the sampled exact solution. The bound on the iterative residual comes from a weighted mean over the whole grid.

**Why does the mean keep growing?** Subtracting the old value from the Jacobi update in Section 2.2 gives a nodal increment of $h^2r^{(k)}_{ij}/4$. Taking the weighted mean and inserting the mean residual derived above gives an increase of $(h^2/4)(h^2/3)=h^4/12$ per iteration. This slope describes the weighted mean. The lower panels of the experimental figure show the arithmetic mean over all nodes, which also grew linearly late in the run.

</details>

The next step is to put the solver back into the velocity projection and measure how much divergence remains in the corrected velocity field when the pressure solve reaches tolerance.

*These experiments are from my notes for Study 01, October 27–28, 2026. I implemented the iteration, reflected boundary treatment, residual, and error calculation. Claude generated the original reference data and plot. GPT organized the derivation of the residual plateau from my answers during our discussion and later helped me rewrite Section 4 in terms of grid connectivity and flux balance. Claude supplied the explanation of the difference at the wall.*
