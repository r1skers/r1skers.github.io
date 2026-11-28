---
date: '2026-11-25T00:00:00+09:00'
draft: false
title: 'Explicit Time Stepping for the Heat Equation'
summary: 'Heat spreads through an insulated box. Raising the time-step coefficient from 0.25 to 0.26 lets a checkerboard grow, even as the peak temperature initially falls. A prediction in single precision tests what sets the delay.'
description: 'Why is 1/4 the stability limit for an explicit step in two dimensions, and why can a run look stable for hundreds of steps after crossing it?'
tags: ["PDE", "Numerical Methods", "Time Stepping"]
categories: ["Notes"]
series: ["Poisson to Navier-Stokes"]
note_kind: "research"
weight: 4
---

## 1. Objective {#objective}

In the [projection experiment](/en/notes/systems/poisson-to-ns/projection-step/), the problem supplied the provisional velocity $\mathbf u^*$. In a Navier–Stokes time step, we first compute $\mathbf u^*$ from the current velocity $\mathbf u^{(n)}$, then apply the pressure projection. Evaluating viscosity and advection at the current time gives

$$
\mathbf u^*=\mathbf u^{(n)}+\Delta t\left[\nu\Delta\mathbf u^{(n)}-(\mathbf u^{(n)}\cdot\nabla)\mathbf u^{(n)}\right].
$$

This experiment isolates the first term, viscous diffusion. Drop advection, set the diffusivity $\nu=1$, and call one velocity component $T$. It satisfies the heat equation $\partial_t T=\Delta T$. I treat $T$ as temperature and start each run with the same smooth profile in a square box with four insulated walls. What changes when I change the time step?

1. **Reproduce the first crossing.** Write the explicit update and find the first step $K$ at which the absolute temperature anywhere on the grid exceeds 10. Compare the results with the reference for four grids and nine time-step coefficients.
2. **Explain the checkerboard and the delay.** With grid spacing $h$, write $r=\Delta t/h^2$. Why is $r=0.25$ the limit? At $r=0.26$, why does the peak temperature fall at first, and why does a checkerboard become visible hundreds of steps later? Why do different grids give similar values of $K$ at the same $r$? Use that explanation to predict $K$ for $N=64$, $r=0.26$ in single precision, then test the prediction.
3. **Measure a baseline for larger time steps.** The optional experiment asks for 100 steps of $\Delta t=10^{-3}$ on the $N=128$ grid to reach $t=0.1$, then a comparison of runtime and error. Here I measure the explicit baseline at that same endpoint with $r=0.2$.

## 2. Methods {#methods}

### 2.1 The equation, initial temperature, and insulated walls {#problem-setup}

As in the first study, the domain is the unit square $\Omega=[0,1]^2$. Each side has $N$ intervals of length $h=1/N$, giving $(N+1)^2$ nodes including the boundary. There are no heat sources, and no heat flows through the walls. The continuous problem is

$$
\partial_t T=\Delta T \quad \text{in }\Omega,\qquad
\frac{\partial T}{\partial n}=0 \quad \text{on }\partial\Omega.
$$

I sample $T_0(x,y)=\exp\!\big(\cos(\pi x)+\cos(\pi y)-2\big)$ at each node $(ih,jh)$. The hottest point is the lower-left corner $(0,0)$ at $1$. The coldest is the upper-right corner $(1,1)$ at $e^{-4}\approx0.0183$. The initial profile has zero normal derivative on all four walls. As heat spreads, the exact temperature stays within $[e^{-4},1]$ everywhere.

### 2.2 From a discharging capacitor to an explicit grid update {#explicit-update}

Start with a capacitor $C$ discharging through a resistor $R$. Its voltage satisfies $dV/dt=-V/(RC)$. At the start of step $n$ we know the voltage $V^{(n)}$. Using the discharge rate at that instant for the next $\Delta t$ gives $V^{(n+1)}=V^{(n)}-\Delta t\,V^{(n)}/(RC)$.

Now imagine a capacitor between each grid node and ground, with a resistor between each pair of neighbors. Whether the center warms or cools depends on the four temperature differences between it and its neighbors. With the five-point **negative Laplacian** $A_h$ from the earlier studies, the rate of change is $-A_hT$. Evaluate it once using the entire old temperature field $T^{(n)}$, then update all nodes together. This gives the forward Euler update

$$
T^{(n+1)}=T^{(n)}-\Delta t\,A_hT^{(n)},\qquad \Delta t=rh^2.
$$

At node $(i,j)$, let $S_{ij}(T^{(n)})$ be the sum of the four old neighbor temperatures, added in the order left, right, down, up. The operator at that node is $\big(4T^{(n)}_{ij}-S_{ij}(T^{(n)})\big)/h^2$. At the left wall, the missing neighbor takes the value one node inside the wall, so $T^{(n)}_{-1,j}=T^{(n)}_{1,j}$. Apply the same even reflection at the other walls and reflect in both directions at a corner. The old field and the time step now determine every new value.

<details>
<summary>The initial field and update loop from time_in.py</summary>

In `time_in.py`, `build_T` constructs the initial field and `A_h` uses `np.pad(T, 1, mode="reflect")` to fill the ghost nodes. This runnable example puts the initialization and time loop together, keeping the order of operations used in the experiment.

```python
import numpy as np


def A_h(T, h):
    Tpad = np.pad(T, 1, mode="reflect")
    S = (Tpad[:-2, 1:-1] + Tpad[2:, 1:-1]
         + Tpad[1:-1, :-2] + Tpad[1:-1, 2:])
    return (4 * T - S) / (h * h)


def first_crossing(N, r, dtype):
    h = 1.0 / N
    x = np.arange(N + 1) * h
    X, Y = np.meshgrid(x, x, indexing="ij")
    T = np.exp(np.cos(np.pi * X) + np.cos(np.pi * Y) - 2.0).astype(dtype)
    dt = r * h * h

    for k in range(200_000):
        T_new = T - dt * A_h(T, h)
        assert T_new.dtype == T.dtype, T_new.dtype
        if np.max(np.abs(T_new)) > 10:
            return T_new, k + 1
        T = T_new
    return T, None
```

For example, `first_crossing(16, 0.26, np.float64)` returns a crossing at step 558.

</details>

### 2.3 Time steps, stopping rule, and comparison runs {#measurements}

**Reproducing the reference table.** The main experiment uses double precision (FP64). For each $N=16,32,64,128$, I run $r=0.24,0.25,0.251,0.255,0.26,0.27,0.30,0.40,0.50$, sampling the initial function again at the start of each run. At fixed $r$, doubling $N$ halves $h$ and cuts the physical time step $\Delta t=rh^2$ to one quarter of its previous value.

After each update, I record $M_n=\max_{i,j}|T^{(n)}_{ij}|$ over every node, including the walls and corners. The first time $M_n>10$, I save the step number $K=n$ and the temperature field. The threshold of 10 is well above the upper bound of 1 for the exact solution, so it marks a clear sign of instability across runs. A dash in the table means the run completed 200,000 steps without crossing. The loop starts at `k=0`, so a crossing on the first update counts as $K=1$.

**Testing the single-precision prediction.** For $N=64$, $r=0.26$, I use the double-precision result to predict $K$ in single precision before running the same update. I compute the initial field in double precision, then cast the array to `float32`. At every step I check that the new array retains the old data type and apply the same $M_n>10$ stopping rule.

**Measuring the explicit baseline.** With $N=128$ and $r=0.2$, 8,192 double-precision steps reach $t=0.1$. The timer covers initialization and all the updates. After stopping it, I evaluate the exact solution at the same nodes and take the largest absolute difference. The initial temperature separates in $x$ and $y$, giving

$$
\begin{aligned}
T(x,y,t)&=B(x,t)\,B(y,t),\\
B(x,t)&=e^{-1}\Big[I_0(1)+2\sum_{m\ge1}I_m(1)\,e^{-m^2\pi^2t}\cos(m\pi x)\Big],
\end{aligned}
$$

where $I_m$ is the modified Bessel function of the first kind. I sum through $m=20$. This gives the larger-step experiment a temperature field to compare against at the same physical time.

## 3. Results {#results}

### 3.1 Which time steps took the absolute temperature above 10? {#first-crossings}

The table gives the first crossing step $K$ in double precision. My update loop reproduced the reference result in all 36 cases.

| $r$ | $N=16$ | $N=32$ | $N=64$ | $N=128$ |
|---:|---:|---:|---:|---:|
| 0.24 | — | — | — | — |
| 0.25 | — | — | — | — |
| 0.251 | 5,125 | 5,295 | 5,391 | 5,354 |
| 0.255 | 1,141 | 1,114 | 1,100 | 1,072 |
| 0.26 | 558 | 547 | 533 | 552 |
| 0.27 | 313 | 285 | 284 | 285 |
| 0.30 | 124 | 124 | 123 | 124 |
| 0.40 | 53 | 52 | 53 | 53 |
| 0.50 | 38 | 37 | 38 | 38 |

[![Left: maximum absolute temperature over time for five step coefficients on the N=64 grid. Right: alternating positive and negative temperatures at step 558 on the N=16 grid with r=0.26.](explicit-heat-stability.en.png)](explicit-heat-stability.en.png)

On the left, the $r=0.25$ curve for $N=64$ settles near $0.2169$. Raising $r$ to just $0.251$ gives a curve that follows it for a long stretch. The first crossing of 10 comes at step 5,391. On the right, the $N=16$, $r=0.26$ run stops at step 558. The corner node $(0,0)$ is around $-10.18$, while its neighbor $(0,1)$ is around $10.62$. The signs alternate across the whole box, making a checkerboard.

Reading down a column, an unstable run can take tens of steps or thousands to cross, depending on how close $r$ is to the limit. Reading across the $r=0.26$ row, increasing $N$ from 16 to 128 still gives four crossings just over 500 steps. Those are step counts. The physical time in each run is $K$ times its own $\Delta t$.

### 3.2 How accurate is a stable run at the same final time? {#explicit-baseline}

With $N=128$ and $r=0.2$, 8,192 double-precision steps reach $t=0.1$. Comparing the numerical and exact temperatures node by node gives a maximum absolute error of $5.4433\times10^{-6}$. I used the series in Section 2.3 through $m=20$. The recorded run took about 1.32 seconds for initialization and time stepping. I evaluated the exact solution afterward. The error and runtime are the baseline for a future comparison at $t=0.1$.

## 4. Discussion {#discussion}

### 4.1 What changes when a step advances physical time? {#time-and-stability}

In the earlier studies, Jacobi and conjugate gradients solved a fixed pressure equation, $A_hP=f_h$. One more iteration gave another approximation to the same pressure field. Here the same five-point operator appears in $dT/dt=-A_hT$. Once the initial temperature is given, $T^{(n)}$ approximates the field at physical time $t_n=n\Delta t$. Even if the temperature at step 100 is already accurate, I still need step 101 to find out where the heat goes during the next $\Delta t$.

Picture the little square around an interior node as a room of side $h$. Take unit thickness, unit volumetric heat capacity, and unit thermal conductivity. The room holds $h^2T$ units of heat. If the room to the right has temperature $T_R$, its center is a distance $h$ away, so the inward heat flux across the shared wall is approximately $(T_R-T)/h$ per unit area. Multiply by the wall length $h$ (at unit thickness) and the right-hand room supplies $T_R-T$ units of heat per unit time. Add the flow through all four walls and divide by the room’s heat capacity to get its rate of warming. With $s$ running over its four neighbors,

$$
\frac{dT_{ij}}{dt}=\frac{1}{h^2}\sum_{s}(T_s-T_{ij})=-(A_hT)_{ij}.
$$

This is where the time approximation enters. Heat flows into a room that is colder than its surroundings. As it warms, the temperature difference shrinks and the inflow slows. Forward Euler uses the rate at the **start** of the step for the whole interval $\Delta t$. It computes the flux again only at the next step, so a large step can overshoot.

What does the temperature overshoot? Let $m^{(n)}_{ij}$ be the mean of the four neighbors at step $n$. Multiply the rate above by $\Delta t$, add it to the old temperature, and subtract the same $m^{(n)}_{ij}$ from both sides. This gives

$$
T^{(n+1)}_{ij}-m^{(n)}_{ij}=(1-4r)\big(T^{(n)}_{ij}-m^{(n)}_{ij}\big),\qquad r=\frac{\Delta t}{h^2}.
$$

Both temperatures are measured relative to the **old neighbor mean**. For $0 \lt r \lt 1/4$, the center moves toward that mean. At $r=1/4$, it reaches the mean in one step. For $r>1/4$, the difference changes sign and the center crosses to the other side. In the first two cases, the new temperature is a weighted average of old temperatures with nonnegative weights. Reflection at a wall simply counts a neighbor twice, so every step preserves the temperature bounds there too. This gives the explicit diffusion limit $\Delta t\le h^2/4$. To see what happens across the grid beyond that limit, we also have to update the neighbors.

### 4.2 Why does a checkerboard appear after the temperature looks smooth for so long? {#checkerboard-growth}

Think of the temperature field as a smooth background with a tiny alternating component $a_n(-1)^{i+j}$ superimposed on it. The update is linear, so we can follow this component on its own. Draw one center and its four neighbors. If the center is $a_n$ above its background, each neighbor is $a_n$ below its own background. For this component, subtracting the center from a neighbor gives $-2a_n$ on each of the four edges. One step therefore changes the center’s deviation to

$$
a_{n+1}=a_n+r\,\big[4(-2a_n)\big]=(1-8r)a_n.
$$

The adjacent node starts at $-a_n$ and takes the opposite value after the update. Each reflected neighbor beyond a wall still has the opposite sign, so the entire checkerboard picks up the same factor. The $1-4r$ in Section 4.1 multiplies the signed difference between the center and its old neighbor mean. The $1-8r$ here multiplies the checkerboard amplitude when the warm and cool sets of nodes **both update**.

| Step coefficient $r$ | Checkerboard factor $1-8r$ | What happens in one step? |
|---|---|---|
| $0 \lt r \lt 1/8$ | Between 0 and 1 | Warm and cool nodes stay in place. The amplitude shrinks. |
| $r=1/8$ | $0$ | The checkerboard component vanishes in one step. |
| $1/8 \lt r \lt 1/4$ | Between $-1$ and 0 | Warm and cool nodes swap. The amplitude shrinks. |
| $r=1/4$ | $-1$ | Warm and cool nodes swap. The amplitude keeps its magnitude. |
| $r>1/4$ | Below $-1$ | Warm and cool nodes swap. The amplitude grows. |

Why does this particular pattern stand out in the temperature plot? In either grid direction it switches sign at every node and repeats after two intervals, the shortest wavelength the grid can represent. Substituting different wavelengths into the update shows that, for $r>1/4$, the checkerboard grows fastest.

<details>
<summary>Compare the checkerboard with other wavelengths using Fourier modes</summary>

Let $\theta_x$ and $\theta_y$ be the phase changes over one grid interval in each direction. At an interior node, take the wave $v_{ij}=\exp[\mathrm{i}(i\theta_x+j\theta_y)]$. Its left and right neighbors sum to $2\cos\theta_x\,v_{ij}$ and its upper and lower neighbors sum to $2\cos\theta_y\,v_{ij}$. One time step multiplies this wave by

$$
\begin{aligned}
G(\theta_x,\theta_y)
&=1-4r+2r\cos\theta_x+2r\cos\theta_y\\
&=1-4r\left(\sin^2\frac{\theta_x}{2}+\sin^2\frac{\theta_y}{2}\right).
\end{aligned}
$$

On the square with reflecting walls, the cosine modes $\cos(i\theta_x)\cos(j\theta_y)$ satisfy all four reflections and have the same factor. Each phase increment takes one of the values $0,\pi/N,\ldots,\pi$. When both are zero, the temperature is constant and $G=1$. When both are $\pi$, both squared sines equal 1. The wave is precisely $(-1)^{i+j}$ and $G=1-8r$. Every mode has a factor between $1-8r$ and 1. Once $r>1/4$, the lower endpoint falls below $-1$ and the checkerboard has the largest factor in absolute value.

</details>

Now return to the curve for $N=64$, $r=0.26$. In continuous time the checkerboard component on this grid obeys $\dot a=-8a/h^2$ and decays like the discharging capacitor. A forward Euler step at this $r$ multiplies it by $-1.08$, increasing its magnitude by 8% each time. When the component is tiny, the smooth background still sets the maximum absolute temperature. The checkerboard becomes visible when the alternating deviations grow large enough to dominate. This double-precision run crossed 10 at step 533. Sampling the initial field and rounding during later updates can both contribute a tiny component. The experiment did not directly measure when or where it first arose.

<details>
<summary>Estimate the crossing step and test the prediction in single precision</summary>

Suppose the checkerboard dominates by the time the threshold is crossed. Write $g=|1-8r|$ for the per-step growth in magnitude and $a_0$ for the effective amplitude extrapolated back to step zero. For $g>1$,

$$
a_0g^K\approx 10,\qquad K\approx\frac{\ln(10/a_0)}{\ln g}.
$$

At $r=0.251$, for example, the factor is only $1.008$ per step, yet $1.008^{5000}$ is about $2\times10^{17}$. An effective amplitude of about $5\times10^{-17}$ would take roughly five thousand steps to reach 10. At fixed $r$, $g$ is independent of $N$, and $K$ depends only logarithmically on $a_0$. Even doubling that starting amplitude at $r=0.26$ would bring the crossing forward by only $\ln 2/\ln 1.08\approx9$ steps. This helps explain why the four grid sizes give similar counts in each row.

Single precision gave me a way to test this estimate with a prediction written down in advance. The $N=64$, $r=0.26$ double-precision run crossed at step 533. If the effective starting amplitude scales with machine epsilon $\varepsilon$, changing from FP64 to FP32 multiplies it by $\varepsilon_{32}/\varepsilon_{64}=2^{29}$. With the growth factor still at $1.08$, I predicted

$$
K_{\mathrm{FP32}}\approx533-\frac{29\ln 2}{\ln 1.08}\approx272.
$$

The actual crossing was at **step 285**, thirteen steps later. Putting those thirteen steps back into the model gives an effective amplitude $1.08^{-13}\approx0.37$ times the predicted value. That ratio comes from the crossing time itself. Explaining the remaining thirteen steps would require an independent measurement of the perturbation.

</details>

<details id="handwritten-notes">
<summary>My handwritten derivation (two original pages in Chinese)</summary>

**Page 1 · How does one cell warm up?** I start with heat flowing through a single wall, then draw the center and its four neighbors to work out the change in the center relative to the old neighbor mean and the change in checkerboard amplitude.

[![First handwritten page showing a cell’s heat balance, the forward Euler update, and the five-node checkerboard calculation.](/notes/systems/poisson-to-ns/time-stepping/handwritten-heat-balance.jpg)](/notes/systems/poisson-to-ns/time-stepping/handwritten-heat-balance.jpg)

**Page 2 · Why this particular pattern?** I write the alternating perturbation as a Fourier mode and compare the factors for a constant field and for the checkerboard.

[![Second handwritten page deriving the Fourier amplification factor and evaluating it for the constant field and checkerboard.](/notes/systems/poisson-to-ns/time-stepping/handwritten-checkerboard-modes.jpg)](/notes/systems/poisson-to-ns/time-stepping/handwritten-checkerboard-modes.jpg)

</details>

*From my notes for Study 04, November 3–6, 2026. I wrote the explicit update, derived the stability limit and checkerboard factor starting from the center coefficient, and predicted the crossing step before the single-precision run. Section 4 follows my handwritten calculations. GPT and I worked together on the presentation of the cell heat balance and the Fourier calculation. Claude generated the reference data and figure. Codex checked the 36 runs, organized the crossing-step estimate, and added the comparison with the exact solution at the final time.*
