---
date: '2026-11-28T00:00:00+09:00'
draft: false
title: 'A Burgers Shock: Why Does the Same Step Travel at Two Speeds?'
summary: 'The velocity is 2 on the left and 1 on the right. Two upwind updates take the same step to 0.8497 and 0.8142 at t = 0.4 on a 1,600-cell grid. The area gained as the step moves tells us where it should be.'
description: 'Compare two upwind updates for the one-dimensional Burgers equation. Use the flux balance to predict the shock speed, measure the area lost by the nonconservative update to explain its speed of 1.41, and see how viscosity brings the fronts closer together.'
tags: ["PDE", "Numerical Methods", "Burgers Equation"]
categories: ["Notes"]
series: ["Poisson to Navier-Stokes"]
note_kind: "research"
weight: 7
---

## 1. Objective {#objective}

In [Study 05](/en/notes/systems/poisson-to-ns/advection/), we fixed the advection speed at $c=1$. Every point on the Gaussian pulse traveled at the same speed. This time the velocity $u$ transports itself. The one-dimensional inviscid Burgers equation reads $u_t+u\,u_x=0$. Wherever the profile is smooth, a value of 2 travels faster than a value of 1. If the faster part is behind, the front steepens as it catches up. A nonlinear transmission line made with varactor diodes behaves similarly. The propagation speed depends on voltage, so the leading edge of a pulse can steepen as it travels.

Here we start with a jump already in place. The velocity is 2 on the left and 1 on the right, and the step moves to the right. Both algorithms use the left neighbor. Both produce a front that slopes smoothly from 2 to 1. Yet on 1,600 cells, at the same time, one front reaches $0.8497$ and the other only $0.8142$. Which position agrees with the equation?

1. **Measure the shock position.** Run two upwind updates on six grids to $t=0.4$ and locate both fronts with the same interpolation rule.
2. **Predict the speed from the fluxes.** Work out how much area the profile gains when the step moves to the right. Use the fluxes at the two ends to find its speed. Then change the states to 1.2 and 0.4 and predict the position before running the code.
3. **Add viscosity.** Give both updates the same diffusion term and measure how the distance between their fronts changes under grid refinement.

## 2. Methods {#methods}

### 2.1 Where is the step, and how do we measure its position? {#setup}

Divide $[0,1]$ into $N$ cells of width $h=1/N$, with nodes at $x_j=jh$ including both endpoints. Set $u_L=2$ wherever $x_j\lt0.25$ and $u_R=1$ from $x_j\ge0.25$ onward. Hold the left endpoint at 2. The velocity is positive everywhere, so the inviscid update only needs the current node and its left neighbor. The same formula works at the rightmost node.

The numerical front spreads over several nodes. To track the same feature each time, I use the height halfway between the two states, $m=(u_L+u_R)/2$, and interpolate linearly between the two nodes that straddle it. Write $U_j^{(n)}$ for the value at node $j$ after $n$ updates. Dropping the time index, if $U_j\ge m>U_{j+1}$, the crossing is at

$$
x_s=x_j+h\,\frac{m-U_j}{U_{j+1}-U_j}.
$$

On the $N=100$ grid, for example, the initial value is 2 at $x=0.24$ and already 1 at $x=0.25$. The line between them crosses $m=1.5$ at $0.245$. The continuous step starts at $0.25$, so sampling and interpolation introduce a half-cell offset before the first update. Both algorithms start from the same array.

### 2.2 Which line changes between the two upwind updates? {#upwind-updates}

In a smooth part of the profile, follow a characteristic with $x'(t)=u(x(t),t)$. Along it the velocity changes at the rate $du/dt=u_t+x'u_x=u_t+u\,u_x=0$. A parcel therefore keeps its velocity until the characteristic reaches the shock. At a fixed point, passing parcels can have different velocities, so $u_t=-u\,u_x$ can be nonzero. On either flat side of the step, $u_x=0$ and the local $u_t$ is also zero.

For smooth $u$, the chain rule gives $(u^2/2)_x=u\,u_x$, so the equation takes the conservative form $u_t+(u^2/2)_x=0$. At a jump, $u$ has no ordinary derivative. How we update across the step now matters. Write $F(u)=u^2/2$ and $\lambda=\Delta t/h$.

- **Form A (flux difference)** evaluates $F$ at the current node and its left neighbor, then subtracts the two fluxes, following the conservation law.
- **Form B (velocity times a difference)** takes the difference between the two velocities, then multiplies by the velocity at the current node, following $u\,u_x$.

Here is the core of one time step in `burgers.py`. The two forms run separately. In each, every value on the right-hand side comes from the old array.

```python
um, uj = u[:-1], u[1:]
new = uj - lam * (uj * uj - um * um) / 2   # Form A
# new = uj - lam * uj * (uj - um)          # Form B
u = np.concatenate([[2.0], new])
```

For the inviscid baseline I used $\Delta t=0.5h/u_L=h/4$ and advanced in double precision to $t=0.4$ on grids with $N=50,100,200,400,800,1600$. On the $N=400$ grid I also recorded the crossing after every step to measure the front speed. For the prediction test I changed both the inflow and the initial left state to 1.2, set the right state to 0.4, and adjusted the time step to $0.5h/1.2$ and the crossing height to $m=0.8$.

### 2.3 How do we advance the solution with viscosity? {#viscous-setup}

For the viscous experiment, return to 2 on the left and 1 on the right. Add $\varepsilon u_{xx}$ to the right-hand side of the equation with $\varepsilon=0.01$. Both updates receive the same centered difference

$$
\frac{\varepsilon\Delta t}{h^2}
\big(U_{j+1}^{(n)}-2U_j^{(n)}+U_{j-1}^{(n)}\big).
$$

The rightmost node now needs a neighbor to its right. The prescribed boundary rule is $U_{N+1}=U_N$. Start with $\Delta t_0=0.45/(2/h+2\varepsilon/h^2)$, round the step count up to $\lceil0.4/\Delta t_0\rceil$, then divide 0.4 by that count to get the actual $\Delta t$. All four grids stop at exactly the same time.

## 3. Results {#results}

### 3.1 Where do the fronts go as the grid is refined? {#inviscid-results}

[![Left: profiles on 200 cells at the same time, with front B to the left of front A. Right: crossing positions on 400 cells, with a smaller slope for B.](burgers-shock-position.en.png)](burgers-shock-position.en.png)

The left panel shows $t=0.4$. Both curves descend smoothly from 2 to 1, and all nodal values stay within $[1,2]$. Read across at $u=1.5$. B crosses first, while A crosses closer to the exact shock position. The right panel tracks that crossing at every step. The two lines start together and gradually separate. Fitting a straight line to the full record on 400 cells gives slopes of about $1.5001$ for A and $1.4116$ for B.

| Cells $N$ | Position, A | Position, B |
|---:|---:|---:|
| 50 | 0.8504 | 0.8042 |
| 100 | 0.8452 | 0.8044 |
| 200 | 0.8476 | 0.8095 |
| 400 | 0.8488 | 0.8122 |
| 800 | 0.8494 | 0.8135 |
| 1600 | 0.8497 | 0.8142 |

All 12 positions match the reference table for the exercise to four decimal places. From 100 cells onward, doubling the resolution roughly halves the distance from A to the exact position, $0.85$. B also moves closer, but even on 1,600 cells it falls short by about $0.0358$, or 57 cell widths on that grid.

### 3.2 Does the prediction hold for a different pair of states? {#prediction}

With 1.2 on the left and 0.4 on the right, I first found a flux difference of $0.64$. This is the area gained per unit time. Dividing by the step height of $0.8$ gives a speed of $0.8$. My prediction before running the code was therefore $x_s(0.4)=0.25+0.8\times0.4=\mathbf{0.57}$. Here is what form A gave.

| Cells $N$ | Steps | Measured position | Absolute error from 0.57 |
|---:|---:|---:|---:|
| 100 | 96 | 0.565245 | 0.004755 |
| 1600 | 1536 | 0.569703 | 0.000297 |

### 3.3 How far apart are the fronts with the same viscosity? {#viscous-results}

I reran the two viscous updates from the original program and again measured the $u=1.5$ crossing. The last column uses the positions before rounding.

| Cells $N$ | Position, A | Position, B | Gap A − B |
|---:|---:|---:|---:|
| 100 | 0.846874 | 0.830811 | 0.016063 |
| 200 | 0.848640 | 0.839451 | 0.009190 |
| 400 | 0.849390 | 0.844374 | 0.005016 |
| 800 | 0.849716 | 0.847071 | 0.002645 |

Between 100 and 800 cells, the inviscid gap changes from about $0.0408$ to $0.0359$. With $\varepsilon$ fixed at $0.01$, the gap drops from about $0.0161$ to $0.0026$, roughly halving with each doubling of resolution. These are numerical fronts on a finite interval at a fixed time. Section 4.4 investigates the rate at which they approach each other.

## 4. Discussion {#discussion}

### 4.1 If the left state travels at 2 and the right at 1, why does the front travel at 1.5? {#flux-and-area}

Choose a fixed interval $[a,b]$ containing the shock, with one endpoint on each plateau. Integrating the conservation law $u_t+F(u)_x=0$ over this interval gives the area balance

$$
\frac{d}{dt}\int_a^b u(x,t)\,dx=F(u_L)-F(u_R).
$$

This balance only needs well-defined fluxes at the endpoints. It still applies when there is a jump inside the interval. Where the solution is smooth, the differential equation follows from the same balance on arbitrarily small intervals.

Start with the left-hand side. When the step moves right by $\Delta x_s$, a strip that used to have height $u_R$ rises to $u_L$. The grid stays fixed. The extra area under the curve is a rectangle of width $\Delta x_s$ and height $u_L-u_R$. The right-hand side counts how much more flows in than out over the same time. Both give the same area gain,

$$
(u_L-u_R)\Delta x_s
=\big(F(u_L)-F(u_R)\big)\Delta t.
$$

[![The step at two times. The shaded rectangle has width equal to the front displacement and height equal to the jump. Its area also equals the difference between the endpoint fluxes times the elapsed time.](shock-area-balance.en.svg)](shock-area-balance.en.svg)

Dividing by the elapsed time and the step height gives the shock speed

$$
s=\frac{F(u_L)-F(u_R)}{u_L-u_R}
=\frac{u_L^2-u_R^2}{2(u_L-u_R)}
=\frac{u_L+u_R}{2}.
$$

This is the Rankine–Hugoniot condition. In our experiment the incoming flux is $2^2/2=2$, the outgoing flux is $1^2/2=0.5$, and the area increases by $1.5$ per unit time. The step is exactly one unit high, so it moves right at $1.5$ and reaches $0.85$ at $t=0.4$. In Section 3.2 the step is only $0.8$ high, which makes it easier to distinguish the flux difference of $0.64$ from the speed of $0.8$.

The speed $s=1.5$ lies between the left velocity of 2 and the right velocity of 1. Fluid on the left catches up with the step from behind, and the step overtakes fluid on the right. Characteristics enter from both sides, keeping the front sharp. This is the Lax entropy condition $u_L>s>u_R$. Reversing the states, with 1 on the left and 2 on the right, would produce a spreading rarefaction fan.

The shock speed also depends on which quantity is conserved. For a smooth solution, multiplying $u_t+u\,u_x=0$ by $u$ gives $(u^2/2)_t+(u^3/3)_x=0$. If we required $u^2/2$ to be conserved across the jump, the same area argument would give

$$
s=\frac{(2^3-1^3)/3}{(2^2-1^2)/2}=\frac{14}{9}\approx1.56.
$$

The smooth equation $u_t+u\,u_x=0$ alone leaves the speed of a jump undetermined. For the Burgers conservation law in this experiment, the conserved quantity is $u$. We can check its balance directly in the first step of each update.

### 4.2 Starting from the same step, where do A and B first diverge? {#first-update}

Take $N=100$ and look at node $j=25$, at $x=0.25$. Its old value is 1, its left neighbor is 2, and $\lambda=1/4$. The superscripts A and B below label the new values after one step from that same pair of old values. A computes the two fluxes first. B multiplies the velocity difference by the current node's velocity. This gives

$$
U_{25}^{\mathrm A}=1-\tfrac14(1^2/2-2^2/2)=1.375,\qquad
U_{25}^{\mathrm B}=1-\tfrac14\cdot1\cdot(1-2)=1.25.
$$

The left neighbor stays at 2, so the $u=1.5$ crossing moves to $0.2480$ with A and only about $0.2467$ with B. The velocity difference on either plateau is zero. At this first step, the jump is the only place where the updates differ.

Now check the area. Section 4.1 predicts a gain of $1.5\times\Delta t=0.00375$ in this step. Only one node changes. A adds $0.375h=0.00375$, exactly as predicted. B adds $0.25h=0.0025$, leaving a shortfall of $0.00125$.

Why does A give the predicted area? Write $F_j=F(U_j)$, multiply the update by $h$, and sum over the nodes being updated,

$$
h\sum_{j=1}^{N}\big(U_j^{\mathrm A}-U_j\big)
=-\Delta t\sum_{j=1}^{N}\big(F_j-F_{j-1}\big)
=\Delta t\,(F_0-F_N).
$$

Each interior flux leaves one cell and enters the next in equal measure. Only the two endpoint fluxes survive, exactly as in the balance in Section 4.1. The Lax–Wendroff theorem connects the two descriptions. When a consistent conservative scheme like this converges under the theorem's hypotheses, its limit satisfies the conservation law in the weak sense, and a jump in that limit obeys the Rankine–Hugoniot condition.

To see where B loses area, expand its product and collect the terms that make up the flux difference in A,

$$
\begin{aligned}
U_j(U_j-U_{j-1})
&=U_j^2-U_jU_{j-1}\\
&=\tfrac12\big(U_j^2-U_{j-1}^2\big)+\tfrac12\big(U_j^2-2U_jU_{j-1}+U_{j-1}^2\big)\\
&=\tfrac12\big(U_j^2-U_{j-1}^2\big)+\tfrac12\big(U_j-U_{j-1}\big)^2.
\end{aligned}
$$

Starting from **the same old values** and taking one step with each form therefore gives

$$
U_j^{\mathrm B}=U_j^{\mathrm A}-\frac\lambda2\big(U_j-U_{j-1}\big)^2.
$$

The extra term in the update is always nonpositive. It appears wherever adjacent values differ. Because the difference is squared, losses at different nodes cannot cancel the way interior fluxes do. For the first step the missing area is $\tfrac\lambda2(1-2)^2h=\tfrac18\times0.01=0.00125$, exactly what we measured. In a smooth region, $U_j-U_{j-1}\approx h\,u_x$. The extra term carries one more power of $h$ than the leading term and vanishes under refinement. At a sharp jump, adjacent values can differ by $O(1)$ and the loss persists.

### 4.3 Why is the late-time speed of form B about 1.41? {#speed-of-b}

First convert the measurements from Section 4.2 into rates. On 100 cells, $\Delta t=0.0025$. B gained $0.0025$ in area, so its **area growth rate** over the first step was $0.0025/0.0025=1$. Yet the $u=1.5$ crossing only moved from $0.2450$ to about $0.24667$, giving a **crossing speed** of about $0.667$. The step is still spreading. The area gain reflects both its motion and its changing shape.

Write the discrete area of B as $M_n=h\sum_{j=1}^{N}U_j^{(n)}$. Measure the differences $\Delta U_j^{(n)}=U_j^{(n)}-U_{j-1}^{(n)}$ on B's own profile at step $n$. Multiply the update from Section 4.2 by $h$, sum over the grid, and divide by $\Delta t$ to get the area balance for that step,

$$
\frac{M_{n+1}-M_n}{\Delta t}
=F(U_0^{(n)})-F(U_N^{(n)})-D_n,\qquad
D_n=\frac12\sum_{j=1}^{N}\big(\Delta U_j^{(n)}\big)^2.
$$

While the front is inside the interval and both ends remain flat, the boundary flux difference is $1.5$. B loses area at a rate $D_n$ relative to that balance. Once the front has settled into a nearly fixed shape, translating it by $\Delta x_s$ adds approximately $(u_L-u_R)\Delta x_s$ in area. Over a time interval, the average area growth rate then gives an estimate of the average crossing speed,

$$
\bar s_{\mathrm B}\approx
\frac{F(u_L)-F(u_R)-\overline D}{u_L-u_R}
=1.5-\overline D.
$$

On 400 cells, I computed $D_n$ from each profile of B and averaged over $0.1\lt t\le0.4$. The mean loss rate was $\overline D\approx0.0880$, giving a late-time speed of $1.5-0.0880=1.4120$. Independently fitting the $u=1.5$ crossing against time over the same interval gave a slope of $1.4120$. The value $1.4116$ in Section 3.1 uses the full record from $t=0$, including the initial spreading of the step.

Why is the loss still visible on fine grids? Here are consecutive differences near B's front on $N=400$ at $t=0.4$,

$$
\begin{gathered}
-0.002,\ -0.007,\ -0.024,\ -0.072,\ -0.171,\ -0.257,\\
-0.229,\ -0.134,\ -0.062,\ -0.025,\ -0.010,\ \ldots
\end{gathered}
$$

The total drop is 1. If it were spread evenly over $k$ cells, the sum of squared differences would be $k(1/k)^2=1/k$. Our differences are uneven, but the same calculation gives a useful measure of how concentrated they are. At fixed Courant number, the sum at $t=0.4$ is about $0.176$ on each of the 400-, 800-, and 1,600-cell grids. That is equivalent to spreading the drop evenly over $1/0.176\approx5.7$ cells. The cell width shrinks, yet the main transition still occupies about five or six cells on this measure, and the loss rate stays near $0.088$. For a smooth profile whose gradient the grid resolves, $\Delta U_j\approx h\,u_x$ and the sum is approximately $h\int u_x^2\,dx$. In that case it decreases with refinement.

Keeping $N=400$ fixed and changing only the time step also changes the front shape and the loss rate. Here are the two speed measurements, again using the late-time data for $t>0.1$.

| $\Delta t$ | Slope fitted to crossing positions | Area estimate $1.5-\overline D$ |
|---|---:|---:|
| $0.25h/u_L$ | 1.4303 | 1.4303 |
| $0.5h/u_L$ | 1.4120 | 1.4120 |
| $0.9h/u_L$ | 1.3598 | 1.3598 |

The two measurements agree to four decimal places for each time step. The value near $1.412$ belongs to the baseline choice $\Delta t=0.5h/u_L$. Extrapolating at this speed from the continuous step's starting point gives $x_s(0.4)\approx0.25+1.412\times0.4\approx0.815$.

Why, then, did B's final position in Section 3.1 move from $0.8044$ on 100 cells to $0.8142$ on 1,600? By the interpolation rule in Section 2.1, the initial crossings are $0.245000$ and $0.2496875$, already $0.0046875$ apart. Measured from their own starting points, the two fronts travel about $0.55940$ and $0.56447$ by $t=0.4$. Of the roughly $0.00976$ difference in final position, about $0.00469$ comes from initial sampling. The remaining $0.00507$ accumulates during the updates, including the early spreading of the step.

### 4.4 With viscosity, do we need the whole profile to find its speed? {#viscous-flux}

With viscosity the equation reads $u_t+(u^2/2-\varepsilon u_x)_x=0$. The total flux now includes $-\varepsilon u_x$. The slope inside the front is steep, so viscosity changes the shape of the transition. Far from the front the two plateaus have zero slope, and the total fluxes are still 2 and 0.5.

Suppose a wave connects these flat states and translates at speed $s$ with its shape intact. Write $u(x,t)=\tilde u(\xi)$, where $\xi=x-st$, and let primes denote derivatives with respect to $\xi$. After substitution into the viscous equation, each term is a total derivative. Integrating once gives

$$
-s\tilde u'+\tilde u\tilde u'=\varepsilon\tilde u'',\qquad
-s\tilde u+\tfrac12\tilde u^2-\varepsilon\tilde u'=C.
$$

The left side of the integrated equation is the total flux in the frame moving with the wave. It is constant throughout the profile. On the left, $\tilde u=2$ and $\tilde u'=0$, so $C=-2s+2$. On the right, $\tilde u=1$ and $\tilde u'=0$, so $C=-s+1/2$. Equating the two values gives $s=1.5$ and $C=-1$. This is the area balance from Section 4.1 again. The far-field states and their fluxes already determine the speed of this continuous traveling wave.

We can also recover the profile. Substituting $s$ and $C$ gives $\varepsilon\tilde u'=\tfrac12(\tilde u-1)(\tilde u-2)$, which is negative for $1\lt\tilde u\lt2$. The wave decreases monotonically. Separate variables using $\frac{1}{(\tilde u-1)(\tilde u-2)}=\frac{1}{\tilde u-2}-\frac{1}{\tilde u-1}$ and place the $\tilde u=1.5$ crossing at $\xi=0$. Then

$$
\ln\frac{2-\tilde u}{\tilde u-1}=\frac{\xi}{2\varepsilon}
\quad\Longrightarrow\quad
\tilde u(\xi)=1.5-0.5\tanh\frac{\xi}{4\varepsilon}.
$$

The characteristic length of this tanh profile is $4\varepsilon=0.04$. That length spans four cells on the 100-cell grid and 32 cells on the 800-cell grid. As the grid gets finer, each adjacent pair accounts for a smaller part of the drop. From the sum of squares in Section 4.3, the advective update in B loses area at a rate of approximately $\tfrac h2\int u_x^2\,dx$. For the fully developed traveling wave, we can evaluate the integral directly,

$$
\int\tilde u'^2\,d\xi=\frac{1}{64\varepsilon^2}\int\operatorname{sech}^4\frac{\xi}{4\varepsilon}\,d\xi
=\frac{1}{64\varepsilon^2}\cdot4\varepsilon\cdot\frac43=\frac{1}{12\varepsilon}.
$$

This predicts an area loss rate of about $h/(24\varepsilon)$ for the advective term in B once the wave has settled. The table compares three measurements. The position gap comes from the two $u=1.5$ crossings. The cumulative area loss uses B's actual profile at every step. The last column applies the fully developed wave's loss rate to the entire time interval of length $0.4$. Since the step is one unit high, we can compare area and displacement directly.

| Cells $N$ | Crossing gap A − B | Cumulative area loss in B $\sum_n D_n\Delta t$ | Traveling-wave estimate $0.4\,h/(24\varepsilon)$ |
|---:|---:|---:|---:|
| 100 | 0.016063 | 0.015238 | 0.016667 |
| 200 | 0.009190 | 0.008743 | 0.008333 |
| 400 | 0.005016 | 0.004784 | 0.004167 |
| 800 | 0.002645 | 0.002527 | 0.002083 |

On 800 cells, the fully developed wave predicts an area loss of $0.002083$. The actual profiles lose $0.002527$ in total, about **21%** above that estimate. At the same time, the two crossings are $0.002645$ apart, about **27%** above the same estimate. Both quantities decrease under refinement, but one tracks area and the other a point on the front.

When does the extra loss occur? Split the 800-cell run in two and compare each interval with the traveling-wave estimate for **the same duration**. From $t=0$ to $0.1$, the actual loss is about **1.86 times** the estimate. From $0.1$ to $0.4$, the ratio is about **1.00**. The settled tanh profile accounts closely for the late-time data. Most of the excess over the full run comes from the initially sharper step, when the sum of squared differences is larger.

This brings us back to Section 4.1. For a viscous traveling wave connecting these two plateaus, the endpoint fluxes fix the speed at $(u_L+u_R)/2$ for every $\varepsilon>0$. As $\varepsilon$ tends to zero, the tanh transition narrows to a step and the speed remains $1.5$. At $t=0.4$ the front selected by this vanishing-viscosity limit reaches $0.85$, the reference position we started with.

*Based on my notes for Study 07, November 15–19, 2026. I wrote the time update and crossing interpolation, worked through the area argument for the shock speed with guidance, and predicted the position of 0.57 before running the code. Claude generated the inviscid reference data and profile plot. During review, Claude rewrote form B as form A plus a squared-difference term, estimated B's late-time speed from the measured area loss, and checked the other time steps and the viscous-profile estimate. Codex helped organize the flux derivation and the viscous time step, and checked the inviscid runs and the prediction. For this write-up, Codex reran the original viscous updates on four grids, designed the area-balance diagram, and checked the time-resolved area loss on 800 cells. GPT and I worked together on the presentation in Section 4, from the area argument for shock speed to the loss in form B and the viscous traveling wave.*
