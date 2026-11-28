---
date: '2026-11-22T00:00:00+09:00'
draft: false
title: 'The Projection Step: Odd–Even Decoupling and the Divergence Plateau with Centered Differences'
summary: 'The pressure solve in a closed box reaches its residual tolerance, yet the divergence of the corrected velocity levels off. Tracing two centered differences along one grid line explains why the curves separate.'
description: 'Once the pressure solve reaches its tolerance, how much divergence remains in the corrected velocity field?'
tags: ["PDE", "Numerical Methods", "Iterative Methods"]
categories: ["Notes"]
series: ["Poisson to Navier-Stokes"]
note_kind: "research"
weight: 2
---

## 1. Objective {#objective}

In [The Pressure Equation in a Closed Box](/en/notes/systems/poisson-to-ns/closed-box-pressure/), I tested the pressure solver on its own and checked whether Jacobi iteration brought the residual below a prescribed tolerance. This time I use the computed gradient to correct the velocity field. Once the pressure equation is solved, how much of the original divergence is left?

In the continuous problem, one equation connects the two measurements. Starting from a provisional velocity $\mathbf u^*$, we use a scalar potential $\varphi$ to obtain the corrected velocity $\mathbf u=\mathbf u^*-\nabla\varphi$. Taking the divergence gives

$$
\nabla\cdot\mathbf u
=\nabla\cdot\mathbf u^*-\Delta\varphi.
$$

If $\Delta\varphi=\nabla\cdot\mathbf u^*$, the two terms on the right cancel exactly. This is the pressure equation from the previous experiment, with the time-step scaling of the pressure correction absorbed into $\varphi$. To test this projection on the grid, I recorded two numbers at each iteration: the residual of the pressure equation and the divergence remaining in the corrected velocity.

## 2. Methods {#methods}

### 2.1 A velocity field with a known projection {#problem-setup}

I used the same unit square $[0,1]^2$. I started with a divergence-free velocity field $\mathbf u_s$ that has zero normal velocity at the walls, then added a known gradient. For the potential I used the cosine from Case A in the previous experiment.

$$
\mathbf u^*=\mathbf u_s+\nabla\psi,\qquad
\psi(x,y)=\cos(\pi x)\cos(\pi y).
$$

This gives an exact continuous solution to check against. Taking $\varphi=\psi$, up to an arbitrary additive constant, should leave exactly $\mathbf u_s$ after correction. Since the normal derivative of $\psi$ vanishes at the walls, adding its gradient also preserves zero normal velocity.

<details>
<summary>How are the two components of the provisional velocity generated?</summary>

Set $\chi=\sin(2\pi x)\sin(2\pi y)$ and $\mathbf u_s=(\partial_y\chi,-\partial_x\chi)$. The two mixed derivatives cancel when we take the divergence. Adding $\nabla\psi$ gives the two functions sampled at the grid nodes.

$$
\begin{aligned}
u^*&=2\pi\sin(2\pi x)\cos(2\pi y)-\pi\sin(\pi x)\cos(\pi y),\\
v^*&=-2\pi\cos(2\pi x)\sin(2\pi y)-\pi\cos(\pi x)\sin(\pi y).
\end{aligned}
$$

The code explicitly sets $u^*$ to zero on the left and right walls and $v^*$ to zero on the top and bottom walls. This avoids roundoff from evaluating the trigonometric functions at the boundary.

</details>

### 2.2 Two measurements at each iteration {#iteration-and-measurements}

I divided each side into $N=16,32,64,128$ intervals, with grid spacing $h=1/N$. The potential and both velocity components are stored at the same nodes. As in the previous study, uppercase letters distinguish grid quantities from continuous functions: $\Phi$ is the potential on the grid, $\mathbf U=(U,V)$ is the grid velocity, and $\mathbf U^*$ holds the provisional velocity at the nodes. The gradient $G_h$ and the divergence $D_h$ both use centered differences. When a stencil reaches outside the box, I use even reflection for the potential and odd reflection for the normal velocity. [Section 4.2](#wall-treatment) follows both reflections through the code.

When I wrote the solver, the first thing I had to sort out was how to store the two directional contributions to divergence. At each node I compute the rate of change of $U$ along $x$ and that of $V$ along $y$. **Their sum gives one divergence value at that node.** Going the other way, the gradient of a scalar potential gives two arrays, one to correct $U$ and one to correct $V$.

1. **Build the source.** Compute the divergence of the provisional velocity. The five-point operator $A_h$ from the previous study represents the negative Laplacian, so the right-hand side is $f_h=-D_h\mathbf U^*$. The normal velocity vanishes at the walls. The source is evaluated at every node, including the boundary.
2. **Measure the pressure residual.** Start with $\Phi^{(0)}=0$. At iteration $k$, compute $r^{(k)}=f_h-A_h\Phi^{(k)}$ and record its maximum absolute value.
3. **Measure the velocity divergence.** Using the potential from that same iteration, form $\mathbf U^{(k)}=\mathbf U^*-G_h\Phi^{(k)}$ and record the maximum absolute value of $D_h\mathbf U^{(k)}$. Each correction starts from the original provisional velocity.

Both maxima include interior nodes, wall nodes, and corners. I used double precision throughout. After recording both measurements, I stopped if the maximum absolute residual was below $10^{-8}$. Otherwise I took one Jacobi step. Each run was capped at 200,000 iterations.

<details>
<summary>NumPy code for both measurements in one iteration</summary>

This excerpt uses the current potential for both measurements. The provisional velocity, source, and initial potential have already been set up. The `gradient` and `divergence` functions handle the reflected values at the boundaries.

```python
r = f - A_h(phi, h)
res = float(np.max(np.abs(r)))

phix, phiy = gradient(phi, h)
u_corr = u_star - phix
v_corr = v_star - phiy
div_u = divergence(u_corr, v_corr, h)
divmax = float(np.max(np.abs(div_u)))
```

</details>

## 3. Results {#results}

### 3.1 When do the two curves separate? {#curves}

Take $N=16$. At iteration zero the potential and its gradient are zero, so the velocity is still the provisional field. The pressure residual is then the negative of the velocity divergence. Their maximum absolute values should agree, and the reference data give 19.61262 for both.

[![Iteration histories on four grids. The Poisson residual on the left keeps falling. The divergence of the corrected velocity on the right falls at first, then levels off at a different height for each grid.](projection-residual-and-divergence.en.png)](projection-residual-and-divergence.en.png)

The panels share a logarithmic vertical scale. The horizontal coordinate is the iteration count $k$ divided by $N^2$. On the $N=16$ grid, by iteration 500 the residual was down to $0.00120$, while the maximum absolute divergence was still $0.1896$. Over the next 603 iterations the residual dropped below $10^{-8}$, but the divergence moved only from $0.1896$ to $0.1884$.

### 3.2 How does the plateau change with grid refinement? {#grid-refinement}

The table gives the results I recorded on October 31 with my projection code. The figure above uses the reference data supplied with the study. In the table, both maxima were measured at the iteration where my solver actually stopped.

| Intervals per side $N$ | Stopping iteration $K$ in my code | Maximum absolute residual | Maximum absolute divergence after correction |
|---:|---:|---:|---:|
| 16 | 1,103 | 9.967671e−9 | 0.188425491 |
| 32 | 4,434 | 9.992508e−9 | 0.047448547 |
| 64 | 17,758 | 9.996818e−9 | 0.011883607 |
| 128 | 71,068 | 9.999891e−9 | 0.002972252 |

All four runs met the same pressure residual tolerance. Each time I halved the grid spacing, the final divergence decreased by a factor of 3.97, 3.99, or 4.00, respectively. A few hundred more iterations on the same grid barely moved the plateau. Halving the grid spacing lowered it to about a quarter of its previous height. To see why, follow the nodes used to compute the gradient and divergence.

<details>
<summary>Stopping iterations in my code and the reference implementation</summary>

Both implementations stopped at the same iteration for $N=16,32$. My code stopped one iteration earlier at $N=64$ and ten later at $N=128$. For example, when the reference implementation stopped at iteration 71,058 on the $N=128$ grid, my residual was still $1.00363\times10^{-8}$, just above tolerance. Both measured quantities agreed at all shared sample iterations within a relative tolerance of $10^{-6}$ and an absolute tolerance of $10^{-10}$. This check locates the difference in stopping counts near the threshold. The specific source of the last-digit differences remains unresolved.

</details>

## 4. Discussion {#discussion}

### 4.1 Where does odd–even decoupling come from, and where does it show up in the code? {#odd-even-decoupling}

Hold $y$ fixed and pick an even index well away from the left and right walls, say $i=4$. Read the projection code backwards. To compute `divergence` here, we need the velocities at indices 3 and 5. Which potential values supplied the gradients used to correct those velocities? At index 3, `gradient` takes $\Phi_4-\Phi_2$. At index 5, it takes $\Phi_6-\Phi_4$. Both differences are divided by $2h$. After the two operations, the only potential values used along this row are at indices 2, 4, and 6.

Move the center to $i=5$, and the three indices become 3, 5, and 7. **Taking two centered differences in succession connects even indices only to even indices, and odd indices only to odd indices.** This is the odd–even decoupling in this experiment. The `A_h` operator used by Jacobi reads the immediate neighbors 3 and 5 directly at index 4. The figure puts the two stencils on the same grid line.

[![Along the x direction, the five-point Laplacian uses the center and one neighbor a single grid spacing away on each side. Two successive centered differences use the center and neighbors two spacings away.](projection-stencils.en.svg)](projection-stencils.en.svg)

<details>
<summary>Trace the neighbors in the gradient and divergence functions</summary>

These are the two functions from `jacobi.py` in Study 02. Start with the `phix` line in `gradient`. After padding the array with one layer of reflected values, `p[2:, 1:-1]` selects the right neighbor of each node and `p[:-2, 1:-1]` selects the left neighbor.

```python
import numpy as np


def gradient(phi, h):
    p = np.pad(phi, 1, mode="reflect")
    phix = (p[2:, 1:-1] - p[:-2, 1:-1]) / (2.0 * h)
    phiy = (p[1:-1, 2:] - p[1:-1, :-2]) / (2.0 * h)
    return phix, phiy
```

Now follow those values into `divergence`. To isolate the contribution from the potential, compute `phix, phiy = gradient(phi, h)` and then call `divergence(phix, phiy, h)`. At the interior index $i=4$, `u_ip1` and `u_im1` below read `phix[5, j]` and `phix[3, j]`. Tracing those two entries back through `gradient` gives the potential indices 2, 4, and 6.

```python
def divergence(u, v, h):
    N = u.shape[0] - 1
    div = np.empty_like(u, dtype=np.float64)

    for i in range(N + 1):
        for j in range(N + 1):
            u_ip1 = u[i + 1, j] if i < N else -u[N - 1, j]
            u_im1 = u[i - 1, j] if i > 0 else -u[1, j]

            v_jp1 = v[i, j + 1] if j < N else -v[i, N - 1]
            v_jm1 = v[i, j - 1] if j > 0 else -v[i, 1]

            div[i, j] = (u_ip1 - u_im1 + v_jp1 - v_jm1) / (2 * h)
    return div
```

</details>

A checkerboard field makes a simple test. Set $\Phi_{ij}=(-1)^{i+j}$ so that the potential alternates between $+1$ and $-1$ at neighboring nodes. At an interior node with value $+1$, the left and right values are both $-1$ and their difference is zero. The same holds above and below, so both components returned by `gradient` are zero. The five-point operator `A_h` compares the center directly with all four neighbors. At this node it gives $(4\times 1-4\times(-1))/h^2=8/h^2$.

<details>
<summary>Test a checkerboard with the three functions from the solver</summary>

Put `gradient` and `divergence` from above in one file with the snippet below and run it. At $N=16$ the three maxima are 0, 0, and 2048, in that order. All three include the four walls and corners.

```python
def neighbor_sum(phi):
    phi_pad = np.pad(phi, 1, mode="reflect")
    return (phi_pad[:-2, 1:-1] + phi_pad[2:, 1:-1]
            + phi_pad[1:-1, :-2] + phi_pad[1:-1, 2:])


def A_h(phi, h):
    return (4 * phi - neighbor_sum(phi)) / (h * h)


N = 16
h = 1.0 / N
i, j = np.indices((N + 1, N + 1))
phi = np.where((i + j) % 2 == 0, 1.0, -1.0)
gx, gy = gradient(phi, h)
print(np.max(np.hypot(gx, gy)))
print(np.max(np.abs(divergence(gx, gy, h))))
print(np.max(np.abs(A_h(phi, h))))
```

</details>

The checkerboard makes the difference between the operators easy to see. The smooth cosine used in Section 3 also gives different values under the two operations. Write $L_5=-A_h$ for the five-point approximation to $\Delta$. Substituting $r^{(k)}=-D_h\mathbf U^*+L_5\Phi^{(k)}$ into the divergence of the corrected velocity gives

$$
D_h\mathbf U^{(k)}=-r^{(k)}+(L_5-D_hG_h)\Phi^{(k)}.
$$

The first term on the right shrinks with the pressure residual. The second measures the difference between the two stencils applied to the current potential. In this experiment the potential settles down late in the iteration, leaving a stable contribution from that second term. For the cosine at $N=16$, the predicted plateau is $0.188425481$, close to the measured $0.188425491$.

<details id="plateau-height">
<summary>Calculate the plateau height for the cosine</summary>

Let $\theta=\pi h$, and let $\psi_h$ be the nodal samples of $\psi$, so $\psi_{h,ij}=\cos(\pi ih)\cos(\pi jh)$. With the centered differences and reflections used here, the two contributions to the discrete divergence of $\mathbf u_s$ cancel. Taking the discrete divergence of the remaining gradient component gives $D_h\mathbf U^*=-(2\pi\sin\theta/h)\psi_h$. Applying both stencils to the same $\psi_h$ gives

$$
L_5\psi_h=-\frac{4(1-\cos\theta)}{h^2}\,\psi_h,\qquad
D_hG_h\psi_h=-\frac{2\sin^2\theta}{h^2}\,\psi_h.
$$

The ratio of the second coefficient to the first is $\sin^2\theta/[2(1-\cos\theta)]=\cos^2(\theta/2)$. At zero pressure residual, $L_5\Phi_\infty=D_h\mathbf U^*$, so the potential contains only this cosine mode and an arbitrary constant. Since $\max|\psi_h|=1$ on the grid, the limiting plateau height is

$$
\max|D_h\mathbf U_\infty|
=\frac{2\pi\sin(\pi h)}{h}\sin^2\!\left(\frac{\pi h}{2}\right)
\sim \frac{\pi^4}{2}h^2 .
$$

The predictions for the four grids are 0.188425481, 0.047448537, 0.011883597, and 0.002972242. They differ by about $10^{-8}$ from the divergences recorded when the reference solver stopped. The formula takes the zero-residual limit, while the experiment stops as soon as the residual falls below tolerance.

</details>

### 4.2 What vanishes at a wall, and how do we fill the missing neighbor? {#wall-treatment}

Consider the left wall at $i=0$. The no-penetration condition prescribes the normal velocity, so the code sets $U^*_{0,j}$ to zero. To keep it zero after projection, the $x$ component of the gradient subtracted there must also vanish. Both the gradient and the divergence need a value one grid spacing outside the wall. Here *even* and *odd* describe whether reflection preserves or reverses the sign of an interior value.

**For the gradient, reflect the potential.** The `gradient` function uses `np.pad(phi, 1, mode="reflect")` to copy the potential from one spacing inside the wall to one spacing outside, giving $\Phi_{-1,j}=\Phi_{1,j}$. The centered difference at the wall is then $(\Phi_{1,j}-\Phi_{-1,j})/(2h)=0$. The normal velocity starts at zero and the correction subtracts zero, so the wall remains impermeable. The five-point operator uses the same even reflection for the potential.

**For the divergence, reflect the normal velocity.** At the left wall, `divergence` sets $U_{-1,j}=-U_{1,j}$, reversing the sign of the first interior value. The centered rate of change of $U$ along $x$ at the wall is therefore

$$
\frac{U_{1,j}-U_{-1,j}}{2h}
=\frac{U_{1,j}-(-U_{1,j})}{2h}
=\frac{U_{1,j}}{h}.
$$

The velocity can vanish at the wall and still change as we step into the box, so this derivative can be nonzero. At the top and bottom walls the same rule applies to $V$. At the lower-left corner, both $U^*_{0,0}$ and $V^*_{0,0}$ are zero, but the divergence still reads the velocity to the right and above. At $N=16$ my code gives a corner source of $(f_h)_{0,0}=-(D_h\mathbf U^*)_{0,0}\approx19.6126183$. If the entire boundary of the source array were set to zero, this one corner would expose the error before the first Jacobi update.

The two checks can be run independently. The checkerboard reveals which nodes the gradient and five-point operator use. The normal velocities at the walls and the source at the corner check the signs in the reflections. For the projection itself, I still need to take the divergence of the corrected velocity to find out how much remains when the pressure solve reaches tolerance.

*These experiments are from my notes for Study 02, October 28–31, 2026. I wrote the core projection code. Claude generated the reference data and figures. Codex wrote the driver for checking my results, organized the explanation of the plateau around the stencil indices I had traced, and derived the cosine plateau formula in a later discussion. GPT and I wrote the current Section 4, which traces odd–even decoupling and the wall reflections through the code. Claude checked the formula and the results at the boundary nodes.*
