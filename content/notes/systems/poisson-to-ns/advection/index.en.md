---
date: '2026-11-26T00:00:00+09:00'
draft: false
title: 'Advection on a Ring: Why Does the Pulse Come Back Shorter?'
summary: 'A Gaussian pulse returns almost unchanged when it travels one cell per step. At half a cell per step, its peak falls from 1 to 0.624468 on a 128-node ring. The weights from just two upwind steps predict what happens on a finer grid.'
description: 'Follow a pulse around a ring, estimate its peak from the variance of a random walk, and measure what happens when an upwind step travels more than one cell.'
tags: ["PDE", "Numerical Methods", "Advection"]
categories: ["Notes"]
series: ["Poisson to Navier-Stokes"]
note_kind: "research"
weight: 5
---

## 1. Objective {#objective}

In the [heat-equation experiment](/en/notes/systems/poisson-to-ns/time-stepping/), viscosity gradually smoothed the temperature field in a box. Here I turn to the advection term $(\mathbf u\cdot\nabla)\mathbf u$ in the provisional velocity update. I fix the transport speed and let a scalar pulse travel to the right around a ring. Think of a lossless transmission line joined end to end, carrying a single right-traveling wave. After one lap the exact solution returns to its initial value at every point. Any loss of peak height is then easy to measure.

1. **Reproduce the pulse shapes.** Run first-order upwind advection on four grids at five time steps and record the peak after one lap. In a separate run at 1.05 cells per step, record the first step at which the growing oscillations cross the threshold.
2. **Predict the peak.** On a fixed grid, why does a full-cell step preserve the peak while a half-cell step lowers it? Follow the weights through two steps, then predict the peak on a 1,024-node grid at half a cell per step.
3. **Try a different scheme.** With 128 nodes and the same half-cell step, reduce the error in the final peak height by at least a factor of ten.

## 2. Methods {#methods}

### 2.1 The ring, the initial pulse, and one full lap {#ring-and-pulse}

The ring has length 1 and the transport speed is $c=1$. Let $u(x,t)$ be the pulse value at position $x$ and time $t$. It satisfies the advection equation with periodic boundary conditions,

$$
\frac{\partial u}{\partial t}+c\frac{\partial u}{\partial x}=0,
\qquad u(x+1,t)=u(x,t).
$$

Divide the ring into $N$ intervals of length $h=1/N$ and place nodes at $x_j=jh$ for $j=0,\ldots,N-1$. The point $x=1$ coincides with node 0, so it appears only once in the array. The initial condition is a Gaussian centered at 0.5 with width parameter $\sigma=0.05$,

$$
u_0(x)=\exp\!\left[-\frac{(x-0.5)^2}{2\sigma^2}\right],\qquad 0\le x\lt 1.
$$

The exact solution translates the entire curve to the right by $ct$, giving $u(x,t)=u_0((x-ct)\bmod 1)$. At $t=1$ it has completed one lap. Each grid in this experiment has an even number of nodes, so the initial peak at $x=0.5$ lands on a node and its height is exactly 1.

### 2.2 Which node is upstream, and how far does the pulse travel in one step? {#upwind-update}

At node $j$, the signal arrives from the left. Write $U_j^{(n)}$ for the numerical value at that node after step $n$, reserving lowercase $u$ for the continuous solution. Approximate the spatial slope by the difference between the old values at this node and its left neighbor, $(U_j^{(n)}-U_{j-1}^{(n)})/h$. A forward Euler step then has two equivalent forms,

$$
\begin{aligned}
U_j^{(n+1)}&=U_j^{(n)}-\nu\big(U_j^{(n)}-U_{j-1}^{(n)}\big)\\
         &=(1-\nu)U_j^{(n)}+\nu U_{j-1}^{(n)},
\qquad \nu=\frac{c\Delta t}{h}.
\end{aligned}
$$

The **Courant number** $\nu$ is the distance traveled in a step, measured in grid cells. Read the second line from the sending node first. Imagine each node as a room. For $0\le\nu\le1$, each room sends a fraction $\nu$ of its contents to the right and keeps the fraction $1-\nu$. From the receiving room, the new value is a weighted average of its own old value and its left neighbor's. For $\nu=0.5$, the exact pulse travels half a cell. The code approximates that shift by taking half of each old value.

The positive speed $c$ is what makes the left neighbor *upwind*. Using the right neighbor to estimate the slope would give that neighbor a coefficient of $-\nu$ in the Euler update. In the code, `np.roll(u, 1)[j]` supplies the left neighbor $U_{j-1}^{(n)}$. At $j=0$ it wraps to the last entry of the array.

On each grid I resample the initial function and run $\nu=1,0.8,0.5,0.2,0.1$ in double precision. After $M=N/\nu$ steps, at $t=1$, I record the peak $A=\max_j U_j^{(M)}$. For the instability test I check $\max_j|U_j^{(n)}|$ after each update and record the first step $n$ at which it exceeds 10, continuing past one lap if necessary.

<details>
<summary>One lap of upwind advection in NumPy</summary>

`np.roll` reads the upstream values from the entire old array before the result is assigned to `u`. I keep the two subtractions in the same order as the reference run for Study 05.

```python
import numpy as np


def upwind_one_lap(N, nu, sigma=0.05):
    h = 1.0 / N
    x = np.arange(N) * h
    u = np.exp(-(x - 0.5) ** 2 / (2 * sigma ** 2))
    for _ in range(round(N / nu)):
        u = u - nu * (u - np.roll(u, 1))
    return u
```

For all the parameters in the peak-height table, a lap takes an integer number of steps. For example, `upwind_one_lap(128, 0.5).max()` returns the peak at step 256.

</details>

### 2.3 A different update on the same grid {#alternative-scheme}

For this comparison I keep $N=128$ and $\nu=0.5$. With guidance, I kept one more term in the time expansion behind the forward Euler step from Study 04. The equation gives $u_t=-cu_x$ and, on differentiating in time again, $u_{tt}=c^2u_{xx}$. The extra term is therefore $\tfrac12c^2\Delta t^2u_{xx}$. Centered differences for both spatial derivatives give the Lax–Wendroff update,

$$
U_j^{(n+1)}=U_j^{(n)}-\frac{\nu}{2}\big(U_{j+1}^{(n)}-U_{j-1}^{(n)}\big)+\frac{\nu^2}{2}\big(U_{j+1}^{(n)}-2U_j^{(n)}+U_{j-1}^{(n)}\big).
$$

The left, center, and right coefficients are $\tfrac{\nu(1+\nu)}{2}$, $1-\nu^2$, and $-\tfrac{\nu(1-\nu)}{2}$. At $\nu=0.5$ the update reads

$$
U_j^{(n+1)}=0.375\,U_{j-1}^{(n)}+0.75\,U_j^{(n)}-0.125\,U_{j+1}^{(n)}.
$$

Before running it, I looked at the node that initially held the peak. Its old value is 1 and its two neighbors share a value $q\lt1$. After one upwind step that node holds $0.5+0.5q$. Lax–Wendroff gives $0.75+0.25q$, so the loss at this particular node is half as large. My prediction was that Lax–Wendroff would also retain a higher peak over the full 256 steps.

## 3. Results {#results}

### 3.1 How tall is the peak after one lap? {#peak-after-one-lap}

All 20 peak heights from the original upwind implementation agree with the reference table to six decimal places.

| $\nu$ | $N=64$ | $N=128$ | $N=256$ | $N=512$ |
|---:|---:|---:|---:|---:|
| 1 | 1.000000 | 1.000000 | 1.000000 | 1.000000 |
| 0.8 | 0.666073 | 0.784356 | 0.872859 | 0.929980 |
| 0.5 | 0.491813 | 0.624468 | 0.749198 | 0.847982 |
| 0.2 | 0.407929 | 0.534393 | 0.666630 | 0.784458 |
| 0.1 | 0.388243 | 0.512049 | 0.644639 | 0.766262 |

[![Left panel shows the pulse after one lap at several Courant numbers on a 128-node ring. Right panel shows peak height as the grid is refined at fixed Courant number.](upwind-one-revolution.en.png)](upwind-one-revolution.en.png)

The left panel keeps $N=128$. At one cell per step the curve lies on top of the initial pulse. Halving the time step increases the step count from 128 to 256 and leaves a broader pulse with a peak of $0.624468$. At 0.1 cells per step the peak falls to $0.512049$. In the right panel, follow the $\nu=0.5$ curve across finer grids and the peak *rises* from $0.491813$ to $0.847982$. Both changes shorten $\Delta t$. Why do they move the peak in opposite directions? [Section 4.2.2](#spreading-over-a-lap) works out both cases.

### 3.2 How close were the two predictions? {#predictions-and-measurements}

**A finer grid.** I kept the upwind scheme and $\nu=0.5$, then increased $N$ to 1024. Using the estimate derived in Section 4.2, I wrote down **0.9147** before running the code. After 2,048 steps the measured peak was **0.914656139469**, which rounds to the predicted four decimal places.

**A different scheme.** Back at $N=128$ and $\nu=0.5$, I changed only the update. The exact peak is 1.

| Scheme | Peak after one lap | Peak-height error |
|---|---:|---:|
| First-order upwind | 0.624468 | 0.375532 |
| Lax–Wendroff | 0.982277 | 0.017723 |

Lax–Wendroff reduced the peak-height error by a factor of about 21.2, exceeding the tenfold target. The other end of the range tells a different part of the story. The exact pulse is positive everywhere, but the Lax–Wendroff minimum reached $-0.0077$.

### 3.3 What happens at 1.05 cells per step? {#sawtooth-runs}

At $\nu=1.05$ a sawtooth appeared in parts of the pulse, with neighboring nodes taking opposite signs. In the reference runs for $N=128,256,512$, the first steps with $\max_j|U_j^{(n)}|>10$ were **427, 428, and 414**, respectively. My original loop ran only `round(N/nu)` steps. The first two runs ended at steps 122 and 244. On the third grid I recorded loop index 413, which corresponds to the 414th completed update.

Extending the loop during review gave **425, 420, and 414** with the original expression from Section 2.2. A November 27 rerun of the same line on Windows (Python 3.13.12, NumPy 2.4.6) reproduced the reference counts of **427, 428, and 414**. The archived program uses this expression too. The two records do not locate the first floating-point operation at which the runs on the smaller grids diverged.

<details>
<summary>What changes if the same upwind formula is evaluated in a different order?</summary>

Here `r = np.roll(u, 1)` holds the old values one node upstream. Each triple gives the counts for $N=128,256,512$, in that order. Step 1 means one completed update.

| Update | Steps recorded during review | Steps on Windows, Nov 27 |
|---|---|---|
| `u - nu*(u - r)` | 425, 420, 414 | 427, 428, 414 |
| `u + nu*(r - u)` | 425, 420, 414 | 427, 428, 414 |
| `(1 - nu)*u + nu*r` | 429, 419, 410 | 420, 420, 409 |
| `u - nu*u + nu*r` | 426, 424, 408 | 427, 422, 408 |

Within each run, the first two expressions give identical step counts. Regrouping the products and sums in the last two changes when the threshold is crossed. [Section 4.4.2](#time-to-threshold) keeps the first expression fixed and varies the precision to find out what the threshold measures.

</details>

## 4. Discussion {#discussion}

### 4.1 Why don't two half-cell steps give one whole-cell shift? {#two-step-weights}

Start with $\nu=1$. The update reduces to $U_j^{(n+1)}=U_{j-1}^{(n)}$. Each room hands everything to the one on its right, and after $N$ steps every value is back where it started. The actual code takes a difference and then subtracts it. Across all four double-precision runs, the largest pointwise change after one lap was at most $1.4\times10^{-20}$.

At $\nu=0.5$, take two copies of the old pulse, leave one in place, shift the other one cell to the right, and add them with equal weights. The second step splits each copy again. Staying twice gives weight $1/4$, as does shifting twice. Two paths arrive one cell to the right, shift-then-stay and stay-then-shift, so their combined weight is $1/2$. The result is

$$
U_j^{(n+2)}=\tfrac14U_j^{(n)}+\tfrac12U_{j-1}^{(n)}+\tfrac14U_{j-2}^{(n)}.
$$

[![Top panel shows three Gaussian copies shifted by zero, one, and two cells. Below, two upwind averages give a peak of 0.8033 where the exact one-cell shift gives 1.](upwind-two-step-mixture.en.png)](upwind-two-step-mixture.en.png)

For this illustration alone I use $N=20$, so $h=\sigma=0.05$ and the nodes are easy to see. After two steps the exact peak moves from $x=0.50$ to $0.55$. At $0.55$ only the middle copy reaches 1. The other two contribute their value one cell from their own peaks, $e^{-1/2}\approx0.6065$. The weighted sum is $0.25\times0.6065+0.5\times1+0.25\times0.6065\approx0.8033$. The numerical peak lands at the expected node and has already lost almost a fifth of its height.

### 4.2 Can two steps tell us the peak after a full lap? {#peak-prediction}

The peak in Section 4.1 fell because three copies of the pulse ended up in different places. **How far do those copies spread over the same physical time?** Follow one copy and interpret the upwind weights as the probabilities in a random walk.

#### 4.2.1 How much displacement variance does one step add? {#one-step-variance}

For $0\lt\nu\le1$ each weight can be read as a probability. The displacement $X$ in one step is $h$ with probability $\nu$ and zero with probability $1-\nu$, giving $\mathbb E[X]=\nu h=c\Delta t$. Unwrap the ring so displacements keep accumulating after each crossing of the starting point. The centroid of the copies moves to the right by exactly $c\Delta t$ per step. Where the highest node falls also depends on the shape of their sum.

To measure how far the copies spread about that centroid, use the same two displacements to compute $\mathbb E[X^2]=\nu h^2$. The variance in units of length squared is

$$
\operatorname{Var}(X)=\mathbb E[X^2]-(\mathbb E[X])^2
=\nu h^2-(\nu h)^2=\nu(1-\nu)h^2.
$$

Each step independently uses the same two weights. After $M$ steps, $\binom{M}{k}$ paths have moved exactly $k$ cells to the right. Their combined weight is $\binom{M}{k}\nu^k(1-\nu)^{M-k}$, the binomial distribution. The weights $\tfrac14,\tfrac12,\tfrac14$ in Section 4.1 are the case $M=2$, $\nu=\tfrac12$. Independence lets us add the displacement variances over an entire lap.

#### 4.2.2 How far do the copies spread in one lap? {#spreading-over-a-lap}

With a unit ring and $c=1$, the mean displacement per step is $\nu h$. One lap takes $M=1/(\nu h)$ steps. Adding their variances gives

$$
s^2=M\cdot\nu(1-\nu)h^2=\frac{1}{\nu h}\cdot\nu(1-\nu)h^2=h(1-\nu).
$$

Once a factor of $\nu$ cancels, we can read both trends in the figure in Section 3.1.

- **Keep the grid and reduce $\nu$.** The single-step variance peaks at $\nu=0.5$, but the number of steps per lap also changes. At $N=128$, $\nu=0.8$ and $0.2$ give the same variance of $0.16h^2$ per step. The first takes 160 steps and the second takes 640, accumulating four times as much variance.
- **Keep $\nu$ and refine the grid.** In physical units, $s^2=h(1-\nu)$ falls with $h$, so the pulse spreads less. At $\nu=1$ all copies travel the same distance, recovering the whole-cell shift of Section 4.1.

Here $s$ is the **standard deviation of the copy displacements**. Compare it with the initial pulse width $\sigma=0.05$. For $\nu=0.5$ and $N=128$, $s=0.0625$, already larger than the pulse's own standard deviation. At $N=1024$ it falls to about $0.022$, less than half of $\sigma$.

#### 4.2.3 What diffusion coefficient gives this rate of spreading? {#numerical-diffusion}

Every $\Delta t$, the displacement variance grows by $\nu(1-\nu)h^2$. Imagine following the centroid and watching a pulse spread by diffusion. What value of $D$ would give the same rate of growth?

Let $y$ be distance from the centroid. On the unwrapped line take a distribution $\rho(y,t)$ with unit mass and zero mean satisfying $\rho_t=D\rho_{yy}$. Its variance is its second moment $m_2(t)=\int_{\mathbb R}y^2\rho\,dy$. Differentiate with respect to time, substitute the diffusion equation, and integrate by parts twice,

$$
\begin{aligned}
\frac{dm_2}{dt}
&=D\int_{\mathbb R}y^2\rho_{yy}\,dy\\
&=-2D\int_{\mathbb R}y\rho_y\,dy\\
&=2D\int_{\mathbb R}\rho\,dy=2D.
\end{aligned}
$$

Assume the tails decay fast enough that $y^2\rho_y$ and $y\rho$ vanish at both ends. The final integral is the unit mass. The diffusion process therefore gains $2D\Delta t$ of variance in one step.

Match that gain to the variance of one upwind displacement and substitute $\Delta t=\nu h/c$. The **numerical diffusion coefficient** is

$$
2D_{\mathrm{num}}\Delta t=\nu(1-\nu)h^2,
\qquad
D_{\mathrm{num}}=\frac{\nu(1-\nu)h^2}{2\nu h/c}
=\boxed{\frac{ch}{2}(1-\nu)}.
$$

With $c,h$ fixed, reducing $\nu$ increases the spreading per unit time. In this experiment $c=1$ and $t=1$, so $s^2=2D_{\mathrm{num}}t=h(1-\nu)$. The variance growth on the unwrapped line matches exactly. Estimating the peak also requires an approximation to the shape of the displacement distribution.

<details>
<summary>How does a Taylor expansion recover the same diffusion coefficient?</summary>

For a smooth pulse, refine $h$ at fixed $c,\nu$, so $\Delta t$ is proportional to $h$. Expand the forward time difference and backward space difference through first order in $h$. In the correction term substitute $u_{tt}=c^2u_{xx}$ from the leading-order advection equation. This gives

$$
u_t+cu_x
=\left(\frac{ch}{2}-\frac{c^2\Delta t}{2}\right)u_{xx}+O(h^2)
=\frac{ch}{2}(1-\nu)u_{xx}+O(h^2).
$$

| Coefficient of $u_{xx}$ | Difference that contributes it | Corresponding term from one step |
|---|---|---|
| $+ch/2$ | Backward difference in space | $\mathbb E[X^2]/(2\Delta t)$ |
| $-c^2\Delta t/2$ | Forward Euler in time | $-(\mathbb E[X])^2/(2\Delta t)$ |

Their sum is $\operatorname{Var}(X)/(2\Delta t)$. Higher moments still affect the shape. The third central moment of one displacement, for instance, is $\nu(1-\nu)(1-2\nu)h^3$, so the distribution is skewed when $0\lt\nu\lt1$ and $\nu\ne1/2$.

</details>

#### 4.2.4 From width to peak height {#width-to-height}

Sum over all nodes on the ring. Each old value contributes weight $1-\nu$ at its own node and weight $\nu$ one node to the right. These add up to the full old value, so the discrete area $h\sum_j U_j^{(n)}$ is conserved. After many steps, approximate the binomial displacement distribution by a Gaussian. Combining it with the initial Gaussian gives a pulse of standard deviation $\sqrt{\sigma^2+s^2}$.

The area of a Gaussian is its peak height times its standard deviation times $\sqrt{2\pi}$. Its initial height is 1. Equating the areas before and after spreading gives an estimate for its new height,

$$
A\sqrt{\sigma^2+s^2}\,\sqrt{2\pi}\approx\sigma\sqrt{2\pi},
\qquad
A\approx\frac{\sigma}{\sqrt{\sigma^2+h(1-\nu)}}.
$$

At $N=128$ and $\nu=0.5$, the broadened pulse has an estimated width of $0.080$. The peak estimate is $0.6247$ and the measured peak is $0.624468$. At $N=1024$ the formula gives $0.91465912$, the basis for my prediction of **0.9147**. Across all 20 runs in Section 3.1 the largest absolute discrepancy is about $5.94\times10^{-4}$, at $N=64$, $\nu=0.8$.

### 4.3 Why does Lax–Wendroff retain a higher peak? {#lax-wendroff-peak}

On the same 128-node grid at $\nu=0.5$, upwind advection leaves a peak of $0.624468$ and Lax–Wendroff leaves $0.982277$. In Section 2.3, centering the first derivative removes the $O(h)$ diffusion contributed by the backward space difference. The extra time term cancels the $-c^2\Delta t\,u_{xx}/2$ contribution from forward Euler. Together these changes remove the leading source of broadening for the smooth upwind pulse.

We can also trace the displacements of the three copies. They move by $h,0,-h$ and carry weights $w$ of $0.375,0.75,-0.125$, respectively. These are **signed weights**. Writing $d$ for displacement gives

$$
\sum w d=(0.375+0.125)h=0.5h,\qquad
\sum w d^2=(0.375-0.125)h^2=0.25h^2.
$$

The first sum gives the correct shift $c\Delta t$. Subtract its square from the second sum and the result is zero. This vanishing **signed second central moment** explains the cancellation of the $u_{xx}$ term. The negative weight on the right neighbor rules out the probability interpretation from Section 4.2.

The same weight explains the undershoot in Section 3.2. A new value can fall outside the range of the three old ones. Although the initial pulse is positive everywhere, the minimum after one lap is $-0.0077$. For smooth profiles the leading error now involves $u_{xxx}$ and causes dispersion. Components with different wavelengths travel at slightly different speeds.

Short waves can still decay. Substitute alternating values $+a,-a$ at neighboring nodes into the Lax–Wendroff update from Section 2.3. The centered first difference vanishes and the one-step factor is $1-2\nu^2$. At $\nu=0.5$ the sawtooth amplitude halves at every step.

<details>
<summary>How can a scheme with a negative weight still be stable here?</summary>

For constant-speed linear advection, Godunov's theorem limits the accuracy of linear monotone schemes. At half a cell per step, a linear update that preserves monotonicity for arbitrary initial data can be at most first-order accurate. Lax–Wendroff achieves second order and can introduce local oscillations.

To see whether they grow over time, substitute a Fourier mode $e^{\mathrm{i}j\theta}$ into the update. Its amplification factor satisfies $|G(\theta)|^2=1-4\nu^2(1-\nu^2)\sin^4(\theta/2)$. For $|\nu|\le1$ each mode preserves its amplitude or decays. A small negative value at one node is consistent with that bound.

</details>

### 4.4 Why does the sawtooth grow beyond one cell per step? {#sawtooth-growth}

#### 4.4.1 By what factor does it grow in one step? {#sawtooth-factor}

At $\nu=1.05$ the local weight in the upwind update is $-0.05$. If the local value is 0.8 and the upstream value is 1, the result is $-0.05\times0.8+1.05\times1=1.01$. The exact signal arriving at $x_j$ started the step at $x_j-1.05h$, beyond the left neighbor. The stencil reaches only one cell to the left per step, giving the CFL condition $\nu\le1$ for this positive speed.

Can repeated steps amplify an excursion outside the old range? Following the checkerboard argument from Study 04, put the alternating pattern $U_j^{(n)}=a(-1)^j$ on a ring with an even number of nodes. Each node and its left neighbor have opposite signs. One step gives

$$
U_j^{(n+1)}=a(-1)^j-\nu\big(a(-1)^j-a(-1)^{j-1}\big)
=(1-2\nu)\,a(-1)^j.
$$

The sawtooth keeps its shape and picks up a factor $g=1-2\nu$ at every step.

| $\nu$ | $g$ | Effect of one step |
|---:|---:|---|
| 0.2 | 0.6 | Each node keeps its sign and the amplitude decreases |
| 0.5 | 0 | Averaging the opposite values removes the sawtooth |
| 0.8 | −0.6 | Signs flip and the amplitude decreases |
| 1 | −1 | Signs flip at constant amplitude, as in a one-cell shift |
| 1.05 | −1.1 | Signs flip and the amplitude increases by 10% |

For $0\le\nu\le1$ the upwind update is a convex combination and every new value stays within the old range. Here $g^2=1-4\nu(1-\nu)$, where the product $\nu(1-\nu)$ is the single-step variance from Section 4.2 measured in cells squared. Beyond 1 we can still substitute the weights into the update. At $\nu=1.05$, $g=-1.1$ gives a growing, sign-flipping sawtooth, just as the checkerboard grew beyond the stability limit in Study 04.

#### 4.4.2 Why does it take hundreds of steps to exceed 10? {#time-to-threshold}

To estimate a step count from this factor, we first need the amount of sawtooth in the initial data. On the $N$ nodes of the experiment, form the alternating sum

$$
a_n=\frac{1}{N}\sum_{j=0}^{N-1}(-1)^j U_j^{(n)} .
$$

Sum the even and odd nodes separately, subtract the odd sum from the even sum, and divide by $N$. This extracts the signed amplitude of the pure sawtooth across the grid. The initial pulse periodically repeats the Gaussian segment on $[0,1)$. The endpoint values agree at the seam but the slopes have opposite signs. Since this affects the high frequencies, I use the discrete samples themselves to determine $a_0$. For $N=128$, generating and summing the samples in high precision gives $a_0\approx-9.88\times10^{-25}$. Converting the locally generated FP64 samples exactly to high precision before summing gives $-1.25\times10^{-18}$. The difference is already measurable before the first update.

Next, fix $N=128$, $\nu=1.05$, and the upwind expression. Vary the precision of the initial samples and of the subsequent updates. All three runs stop when the **maximum absolute value anywhere on the grid** first exceeds 10.

| Initial samples | Time stepping | First step above threshold |
|---|---|---:|
| High precision | High precision | 580 |
| FP64 | High precision | 437 |
| FP64 | FP64 | 427 |

The high-precision runs use Python's `decimal` module. The first row generates the samples with decimal $\sigma=0.05$. The second converts each FP64 sample from the third row exactly. Both high-precision updates use an exact conversion of the FP64 value of $\nu$, keeping the coefficient identical across all three cases. Repeating the high-precision runs at 90 and 150 significant digits gave the same stopping counts.

Even the all-high-precision run crosses the threshold. The upwind update amplifies short waves at this step size. Switching only the initial samples to FP64 advances the first crossing from step 580 to step 437. Keeping those samples and switching the updates to FP64 advances it by another ten steps. In this comparison, rounding during initialization and during time stepping both affect the crossing.

Growth of 10% per step explains how a tiny sawtooth can remain inconspicuous for hundreds of steps. The stopping condition also sees other wavelengths. At step 427 of the local FP64 run, $\max_j|U_j^{(427)}|\approx10.44$, while the pure sawtooth has amplitude only $|a_{427}|\approx0.65$. The exact crossing depends on how the components add at individual nodes. Finding the first divergence between the two runs in Section 3.3 would require comparing their arrays step by step.

*These experiments are recorded in Study 05, November 6–19, 2026. I wrote the upwind update, predicted the peak height, and, with guidance, derived the sawtooth factor and implemented Lax–Wendroff. Claude generated the reference data and figures, compared four update expressions during review, and calculated the peak-prediction errors and the Lax–Wendroff minimum. Codex worked up the binomial weights and Gaussian approximation from our discussion and checked the stable runs and the alternative scheme. On November 27, Codex reran the threshold tests on Windows and added the precision comparison in Section 4.4.2. GPT and I developed the explanation in Section 4 that leads from two-step weights to peak height, numerical diffusion, and sawtooth growth.*
