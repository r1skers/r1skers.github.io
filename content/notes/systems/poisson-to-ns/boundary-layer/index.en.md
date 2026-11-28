---
date: '2026-11-28T00:00:00+09:00'
draft: false
title: 'A Steady Boundary Layer: Why Is the Concentration Negative One Cell from the Outlet?'
summary: 'On a 20-cell grid, the exact concentration one cell from the outlet is 0.00674. Centered differences give −0.429 and upwinding gives 0.167. Following the change across each cell explains both values and suggests a three-point scheme that is exact at the nodes.'
description: 'Write the successive concentration increments as a geometric sequence to find the onset of oscillations, measure the extra diffusion from upwinding, and derive an exponentially fitted scheme.'
tags: ["PDE", "Numerical Methods", "Boundary Layer"]
categories: ["Notes"]
series: ["Poisson to Navier-Stokes"]
note_kind: "research"
weight: 6
---

## 1. Objective {#objective}

[Study 04](/en/notes/systems/poisson-to-ns/time-stepping/) followed diffusion as it smoothed a temperature field. [Study 05](/en/notes/systems/poisson-to-ns/advection/) followed advection as it carried a pulse to the right. This time both terms act together. Hold the concentrations at the two ends at 0 and 1. At steady state the concentration is close to zero through most of the interval and rises sharply to 1 in a thin region next to the right boundary. This is the **boundary layer**.

If one grid cell is wider than that layer, what value should we find one node in from the right? With 20 cells the exact value there is only 0.00674. Changing just the difference used for advection can push the computed concentration below zero or give a value more than twenty times the exact one. I set three goals for the experiment.

1. **Reproduce the nodal solutions.** Use centered and upwind differences on eight grids. Record the largest nodal error and the lowest concentration.
2. **Find where the sawtooth disappears.** Why does the centered scheme give negative values? Why does one particular grid give zero at every interior node? Reduce the diffusivity tenfold, predict the minimum number of cells needed to avoid negative concentrations, then test the prediction.
3. **Keep the three-node stencil and change its coefficients.** On the same 20-cell grid, bring the error below $10^{-10}$ at every node.

## 2. Methods {#methods}

### 2.1 What profile do two fixed boundary values produce? {#problem-setup}

Think of carriers drifting and diffusing in a semiconductor. Let $u(x)$ be their concentration. They drift to the right at speed $c=1$, while the concentration gradient drives a diffusive flux $-\varepsilon u'$. The total flux is $F=u-\varepsilon u'$. At steady state, each segment passes on as much as it receives, just as every component in a series circuit carries the same current. Setting $F'=0$ and applying the boundary conditions gives

$$
-\varepsilon u''+u'=0,\qquad 0\le x\le1,\qquad u(0)=0,\quad u(1)=1.
$$

Trying $u=e^{\lambda x}$ gives $-\varepsilon\lambda^2+\lambda=0$, with roots 0 and $1/\varepsilon$. The solution is a constant plus an exponential. The boundary values fix both coefficients, giving the exact profile used in the comparisons,

$$
u(x)=\frac{\exp((x-1)/\varepsilon)-\exp(-1/\varepsilon)}
           {1-\exp(-1/\varepsilon)}.
$$

The baseline diffusivity is $\varepsilon=0.01$. Near the right boundary, $u(x)$ is very nearly $\exp((x-1)/\varepsilon)$. Go left by $0.01$ and the concentration falls from 1 to about $e^{-1}$. At $x=0.95$ it has fallen to $e^{-5}\approx0.00674$. This decay length is what a layer of thickness about $\varepsilon$ looks like here.

The flux gives a physical reason for that length. The higher concentration on the right drives diffusion to the left, against the drift. For the exponential approximation $u'=u/\varepsilon$, so the total flux $F=u-\varepsilon u'$ is nearly zero. Diffusion carries back almost everything drift carries forward. To sustain that balance, the concentration needs a gradient of about $u/\varepsilon$, which confines its rise to a layer of thickness about $\varepsilon$ at the outlet. An isothermal atmosphere has a similar exponential density profile, with gravity and thermal motion setting its decay length.

### 2.2 Two schemes that differ in one derivative {#discretization}

Divide the interval into $N$ cells of width $h=1/N$. The nodes $x_j=jh$ include both endpoints. Write $U_j$ for the computed concentration. Both schemes use the two neighbors to approximate the second derivative. For the first derivative, the centered scheme looks to both sides while the upwind scheme looks to the left, upstream for this positive drift speed.

| Equation at interior node $j$ | First derivative |
|---|---|
| $-\varepsilon\dfrac{U_{j+1}-2U_j+U_{j-1}}{h^2}+\dfrac{U_{j+1}-U_{j-1}}{2h}=0$ | Centered |
| $-\varepsilon\dfrac{U_{j+1}-2U_j+U_{j-1}}{h^2}+\dfrac{U_j-U_{j-1}}{h}=0$ | Upwind |

One ratio will recur throughout,

$$
\mathrm{Pe}=\frac{h}{2\varepsilon}.
$$

It measures the strength of advection relative to diffusion over a grid cell. I use this definition of the **cell Péclet number**, which includes a factor of two in the denominator. For $\varepsilon=0.01$ and $N=20$, $\mathrm{Pe}=2.5$.

There are $N-1$ interior unknowns. My `boundary.py` also keeps the endpoints in the array and sets $U_0=0$ and $U_N=1$ in the first and last matrix rows. There is no time step here, and the advection term makes the matrix nonsymmetric, so the conjugate gradient method from Study 03 does not apply directly. A single double-precision call to `np.linalg.solve(A, b)` gives the whole steady profile.

### 2.3 What does each run measure? {#measurements}

Hold $\varepsilon=0.01$ and take $N=10,20,40,50,80,160,320,640$. Compare each computed value with the **exact solution at the same node**. Record the maximum error $E_\infty=\max_j\lvert U_j-u(x_j)\rvert$ and the minimum value $\min_j U_j$. Following the experiment README, I count a concentration as negative if it falls below $-10^{-12}$. This separates visible oscillations from roundoff on the order of $10^{-15}$ near the boundary.

## 3. Results {#results}

### 3.1 What does the profile look like near the outlet? {#outlet-profile}

[![The left panel compares the exact, centered, and upwind profiles near the outlet on 20 cells and lists the three values at x = 0.95. The right panel shows the maximum nodal error as the grid is refined.](boundary-layer-central-upwind.en.png)](boundary-layer-central-upwind.en.png)

In the left panel all three curves reach 1 at the outlet because the boundary condition fixes that value. Go one cell left to $x=0.95$ and the centered scheme gives $-0.42857$. One more cell left and it is positive again. The upwind curve rises monotonically but has already reached $0.16667$ at $x=0.95$, where the exact concentration is only $0.00674$. The centered curve repeatedly crosses zero. The upwind curve spreads the rise over too much of the interval. Section 4.1 recovers all three values by asking how much the concentration increment changes from one cell to the next.

| Cells $N$ | Centered max error | Centered minimum | Upwind max error |
|---:|---:|---:|---:|
| 10 | 6.961e−1 | −6.961e−1 | 9.086e−2 |
| 20 | 4.353e−1 | −4.286e−1 | 1.599e−1 |
| 40 | 1.932e−1 | −1.111e−1 | 2.036e−1 |
| 50 | 1.353e−1 | 0 | 1.980e−1 |
| 80 | 5.574e−2 | 0 | 1.579e−1 |
| 160 | 1.213e−2 | 0 | 9.219e−2 |
| 320 | 3.021e−3 | 0 | 5.068e−2 |
| 640 | 7.490e−4 | 0 | 2.698e−2 |

On all eight grids the upwind minimum is zero to the roundoff tolerance. The centered scheme gives no negative values from $N=50$ onward. On the 50-cell grid, though, every interior value is exactly zero and the entire jump occurs in the last cell. At the penultimate node, $x=0.98$, the exact concentration is about $0.1353$. That missed rise accounts for the maximum error in the corresponding table row.

### 3.2 How did the grid threshold and the new stencil fare? {#prediction-and-fit}

**Ten times less diffusion.** With $\varepsilon=0.001$, my prediction before running the code was that a grid with interior nodes would need at least **500 cells** to avoid negative values with centered differences. At the node just left of the outlet, 499, 500, and 501 cells gave $-0.001001$, $0$, and $+0.000999$, respectively. At 499 cells this was the lowest value on the grid. At 500 every interior value was zero. At 501 the profile rose monotonically from left to right. Section 4.2 derives the threshold from the ratio of successive increments.

**A new three-point formula on the same 20 cells.** With $\varepsilon$ back at 0.01, I put the coefficients derived in Section 4.4 into `central_repair`. The maximum nodal error fell from $0.4353$ with centered differences to $4.770\times10^{-17}$, well below the $10^{-10}$ target. This measures the error at the nodes. A straight line between the last two still departs from the steep exponential between them.

## 4. Discussion {#discussion}

### 4.1 How much does the increment grow across one cell? {#increment-ratios}

I started at $U_0=0$ and compared $U_1,U_2,U_3$ in turn. To carry the comparison across the grid, track the **increment** $\Delta U_j=U_j-U_{j-1}$. It gives a simple expression for both the second difference and the centered first difference,

$$
U_{j+1}-2U_j+U_{j-1}=\Delta U_{j+1}-\Delta U_j,\qquad U_{j+1}-U_{j-1}=\Delta U_{j+1}+\Delta U_j.
$$

Multiply each equation in Section 2.2 by $h^2$ and substitute these increments to get

$$
\begin{aligned}
\text{Centered}&\quad -\varepsilon(\Delta U_{j+1}-\Delta U_j)+\tfrac h2(\Delta U_{j+1}+\Delta U_j)=0\\
&\quad\Longrightarrow\quad (1-\mathrm{Pe})\,\Delta U_{j+1}=(1+\mathrm{Pe})\,\Delta U_j,\\[6pt]
\text{Upwind}&\quad -\varepsilon(\Delta U_{j+1}-\Delta U_j)+h\,\Delta U_j=0\\
&\quad\Longrightarrow\quad \Delta U_{j+1}=(1+2\mathrm{Pe})\,\Delta U_j.
\end{aligned}
$$

Let $\rho$ be the factor that takes one increment to the next. For the centered scheme we may divide by $1-\mathrm{Pe}$ when $\mathrm{Pe}\ne1$, giving $\rho_c=(1+\mathrm{Pe})/(1-\mathrm{Pe})$. At $\mathrm{Pe}=1$ we need the equation before that division, as Section 4.2 shows. The upwind factor is simply $\rho_u=1+2\mathrm{Pe}$.

The exact solution has a factor of its own. Subtract the values at neighboring nodes and the constant drops out. Moving one cell to the right multiplies the remaining exponential by $e^{h/\varepsilon}=e^{2\mathrm{Pe}}$.

Whenever $\rho$ is fixed and defined, $\Delta U_1,\ldots,\Delta U_N$ form a geometric sequence starting at $\Delta U_1=U_1$. The boundary values fix the sum of the increments,

$$
\Delta U_1+\cdots+\Delta U_N=U_N-U_0=1
\quad\Longrightarrow\quad
\Delta U_1=\frac{\rho-1}{\rho^N-1}.
$$

Summing the first $j$ increments then gives

$$
U_j=\frac{\rho^j-1}{\rho^N-1}.
$$

Substituting $j=0$ and $j=N$ recovers the two boundary values, 0 and 1. For sufficiently large $\lvert\rho\rvert$, the value one node in from the right is approximately

$$
U_{N-1}=\frac{\rho^{N-1}-1}{\rho^N-1}\approx\frac1\rho .
$$

| | Factor per cell $\rho$ | $\rho$ at $N=20$ | Value at $x=0.95$, approximately $1/\rho$ |
|---|---|---:|---:|
| Exact | $e^{2\mathrm{Pe}}$ | $e^5\approx148$ | $0.00674$ |
| Centered | $\dfrac{1+\mathrm{Pe}}{1-\mathrm{Pe}}$ | $-7/3$ | $-0.42857$ |
| Upwind | $1+2\mathrm{Pe}$ | $6$ | $0.16667$ |

This is where the three values in Section 3.1 come from. One cell further left the value is about $1/\rho^2$. Centered differences give $9/49\approx0.184$, the point at $x=0.9$ in the left panel. The exact solution has such a large $\rho$ that the preceding increments are tiny. Almost the entire rise lies in the last cell. The next three sections follow the three factors in the table.

### 4.2 Why does the centered solution oscillate, and why are all interior values zero at 50 cells? {#centered-oscillations}

The sign of $1-\mathrm{Pe}$ in the centered equation tells us how the increments propagate across the grid.

- For $\mathrm{Pe}\lt1$, $\rho_c>1$. Successive increments have the same sign and the solution is monotone.
- At $\mathrm{Pe}=1$, the left side vanishes and the equation reduces to $0=2\Delta U_j$. Hence $\Delta U_1,\ldots,\Delta U_{N-1}$ all vanish. Starting at $U_0=0$, every interior value stays at zero. The right boundary value $U_N=1$ then fixes the last increment at $\Delta U_N=1$. For $\varepsilon=0.01$, the critical spacing is $h=0.02$, exactly 50 cells.
- For $\mathrm{Pe}>1$, $\rho_c\lt0$. Successive increments change sign and the profile develops a sawtooth.

The centered solution is monotone when $\mathrm{Pe}\le1$, or $h\le2\varepsilon$. At $\varepsilon=0.001$ that takes at least $N=500$ cells. On either side of the threshold, $U_{N-1}\approx1/\rho_c=(1-\mathrm{Pe})/(1+\mathrm{Pe})$ estimates the value one node in from the outlet. It gives $-1/999$ at 499 cells and $+1/1001$ at 501, explaining the signs and sizes measured in Section 3.2.

**Does a monotone profile already have the right shape?** Take $\mathrm{Pe}=0.9$. The centered increment grows by a factor of 19 per cell, while the exact factor is only $e^{1.8}\approx6.05$. Both profiles rise monotonically, yet the rise near the outlet is much steeper for the centered scheme. Refine the grid until $\mathrm{Pe}$ is small compared with 1 and expand the two factors,

$$
\begin{aligned}
\frac{1+\mathrm{Pe}}{1-\mathrm{Pe}}&=1+2\mathrm{Pe}+2\mathrm{Pe}^2+2\mathrm{Pe}^3+\cdots,\\
e^{2\mathrm{Pe}}&=1+2\mathrm{Pe}+2\mathrm{Pe}^2+\tfrac43\mathrm{Pe}^3+\cdots.
\end{aligned}
$$

They agree through $\mathrm{Pe}^2$, so the first discrepancy in the one-cell factor is of order $\mathrm{Pe}^3$. At fixed $\varepsilon$, $\mathrm{Pe}$ decreases with $h$. In the table in Section 3.1 the maximum centered error drops by about a factor of four from 320 to 640 cells. Second-order convergence is visible on those grids.

<details>
<summary>Why does the first interior value change sign with grid parity, and can double precision resolve it?</summary>

For $\mathrm{Pe}>1$, isolate the central value in the centered equation,

$$
U_j=\frac{1+\mathrm{Pe}}{2}U_{j-1}+\frac{1-\mathrm{Pe}}{2}U_{j+1}.
$$

The right-hand neighbor has a negative weight. With $N=20$ the first row reads $U_1=-0.75U_2$. If $U_1=0$, working through the rows would force $U_N=0$, contradicting the prescribed 1. Thus $U_1$ and $U_2$ have opposite signs. Now write an interior row as $0.75U_{j+1}=1.75U_{j-1}-U_j$. Whenever $U_{j-1}$ and $U_j$ have opposite signs, both terms on the right have the sign opposite to $U_j$, so the sign flips again at the next node.

The same sign argument applies on every grid with $\mathrm{Pe}>1$. There are $N-1$ flips from $U_1$ to $U_N=1$, so $U_1$ is negative for even $N$ and positive for odd $N$. How small is that first value? The table compares the closed-form discrete solution from Section 4.1 with the local double-precision result from `central(0.01, N)[1]` in `boundary.py`.

| Cells $N$ | Closed-form $U_1$ | Double-precision matrix solve for $U_1$ |
|---:|---:|---:|
| 20 | $-1.46\times10^{-7}$ | $-1.46\times10^{-7}$ |
| 40 | $-6.77\times10^{-38}$ | $-1.56\times10^{-18}$ |

With 40 cells the two numbers have the same sign but differ by about 19 orders of magnitude. Double precision can represent numbers of order $10^{-38}$. In this matrix solve, however, the absolute error at the first interior node is about $1.56\times10^{-18}$, large enough to overwhelm the value we were trying to compute.

</details>

In Study 05 the factor $1-2\nu$ described the change in a sawtooth over one **time step**. Here $\rho_c$ describes the change from one **spatial increment** to the next. A negative factor produces a sawtooth in a single steady solve.

### 4.3 Why is the upwind profile monotone, and why is the layer too thick? {#upwind-diffusion}

The upwind factor $\rho_u=1+2\mathrm{Pe}$ exceeds 1 for every positive $\mathrm{Pe}$, so all increments have the same sign. Their sum is $U_N-U_0=1$, which makes them all positive. The upwind concentration rises from 0 to 1.

But $1+2\mathrm{Pe}$ matches only the first two terms of $e^{2\mathrm{Pe}}$. This first-order approximation is poor at large $\mathrm{Pe}$. With 20 cells the increments grow by a factor of 6 on the upwind grid and by $e^5\approx148$ in the exact profile. Working back from the outlet, an exact increment falls to about $1/148$ of its size one cell earlier. The upwind increment retains $1/6$. This is why the orange curve starts rising so far to the left.

To quantify the extra diffusion, subtract the centered first difference from the upwind first difference,

$$
\frac{U_j-U_{j-1}}h-\frac{U_{j+1}-U_{j-1}}{2h}
=-\frac h2\,\frac{U_{j+1}-2U_j+U_{j-1}}{h^2}.
$$

The right side is the existing second difference multiplied by $-h/2$. The upwind equation is therefore **exactly the centered scheme with diffusivity $\varepsilon+h/2$**. At 20 cells $h/2=0.025$, already more than the physical diffusivity $0.01$. In Study 05 the numerical diffusion $\tfrac{ch}{2}(1-\nu)$ combined $+\tfrac{ch}{2}$ from the backward space difference with $-\tfrac{c^2\Delta t}{2}$ from forward Euler. Only the spatial contribution enters this steady equation.

We can check the equivalence by recomputing the cell Péclet number with the new diffusivity,

$$
\mathrm{Pe}'=\frac{h}{2(\varepsilon+h/2)}=\frac{\mathrm{Pe}}{1+\mathrm{Pe}}\lt1.
$$

This puts the centered scheme in its monotone regime. Substituting $\mathrm{Pe}'$ into $(1+\mathrm{Pe}')/(1-\mathrm{Pe}')$ gives exactly $1+2\mathrm{Pe}$. Upwinding has added enough diffusion to bring the effective cell Péclet number below 1.

The rise and fall of the upwind error in the table can also be read from $U_{N-1}\approx1/\rho$. On the coarse grids the largest error occurs at that node, giving

$$
E_u\approx\frac{1}{1+2\mathrm{Pe}}-e^{-2\mathrm{Pe}}.
$$

| $N$ | $\mathrm{Pe}$ | Estimate | Measured |
|---:|---:|---:|---:|
| 10 | 5 | 0.0909 | 0.0909 |
| 20 | 2.5 | 0.1599 | 0.1599 |
| 40 | 1.25 | 0.2036 | 0.2036 |
| 50 | 1 | 0.1980 | 0.1980 |
| 80 | 0.625 | 0.1579 | 0.1579 |

At very large $\mathrm{Pe}$, the node lies so far outside the layer that both its exact and upwind values are close to zero. Refining the grid brings it into the layer, where the upwind excess becomes visible. Setting the derivative of this estimate with respect to $\mathrm{Pe}$ to zero gives $e^{\mathrm{Pe}}=1+2\mathrm{Pe}$. Its positive root, $\mathrm{Pe}\approx1.26$, corresponds to about 40 cells and a maximum error of about $0.2036$, the peak in the table. From 160 cells on, the largest error moves farther into the interval. The penultimate-node estimate then measures a different quantity from the maximum.

For fixed $\varepsilon$ on sufficiently fine grids, the centered error is second order. The extra diffusion $h/2$ in the upwind scheme introduces a first-order concentration error. Doubling the cell count from 320 to 640 leaves about 25% of the centered error and 53% of the upwind error.

### 4.4 Can a three-point stencil give the right values on just 20 cells? {#exponential-fit}

The last two sections compared each discrete growth factor with $e^{2\mathrm{Pe}}$. Now work backwards and require the discrete factor to equal the exact one. Set $r=e^{h/\varepsilon}$ and write the increment relation itself as the nodal equation,

$$
U_{j+1}-U_j=r(U_j-U_{j-1})
\quad\Longrightarrow\quad
-rU_{j-1}+(r+1)U_j-U_{j+1}=0.
$$

In the matrix, replace the left, center, and right coefficients of each interior row by $-r,\ r+1,\ -1$. Keep the two boundary rows. The first increment determines all subsequent ones, and the two endpoints fix their sum at 1. This uniquely determines every nodal value. The exact samples satisfy every row, so for this constant-coefficient problem the error can reach the level of double-precision roundoff. The positive $r$ also gives a monotone profile.

This fitted formula can itself be written as a centered scheme with added diffusion. Require the centered growth factor to equal $e^{2\mathrm{Pe}}$ and solve for the effective diffusivity,

$$
\frac{1+\mathrm{Pe}^*}{1-\mathrm{Pe}^*}=e^{2\mathrm{Pe}}
\quad\Longrightarrow\quad
\mathrm{Pe}^*=\tanh \mathrm{Pe},
\qquad
\varepsilon^*=\frac{h}{2\tanh \mathrm{Pe}}=\varepsilon\,\mathrm{Pe}\coth \mathrm{Pe}.
$$

| Scheme | Effective diffusivity | $N=20$ |
|---|---|---:|
| Centered | $\varepsilon$ | 0.0100 |
| Exponential fitting | $\varepsilon\,\mathrm{Pe}\coth \mathrm{Pe}$ | 0.0253 |
| Upwind | $\varepsilon+h/2=\varepsilon(1+\mathrm{Pe})$ | 0.0350 |

For 20 cells, the diffusivity required by the fit lies between the centered and upwind values. As $\mathrm{Pe}\to0$, $\mathrm{Pe}\coth \mathrm{Pe}\approx1+\mathrm{Pe}^2/3$ and the effective diffusivity approaches the physical value $\varepsilon$. At large $\mathrm{Pe}$, the leading term of both effective diffusivities, fitted and upwind, is $h/2$. This exponential fitting is known as the Il'in–Allen–Southwell scheme in numerical analysis and corresponds to the Scharfetter–Gummel scheme for semiconductor drift and diffusion.

<details>
<summary>How can the coefficients be computed without overflow when a cell is much wider than the layer?</summary>

In the 20-cell test $h/\varepsilon=5$, and `central_repair` computes $r=e^5$ directly. If a positive exponent would exceed the double-precision range, first divide the interior equation by $r$ algebraically. Then compute `q = np.exp(-h / epsilon)` directly and use the three coefficients $-1,\ 1+q,\ -q$. Only the decaying exponential enters the calculation.

</details>

Return to the original 20 cells. Here the coefficients are constant and there is no source, so each increment is exactly $e^5$ times the one before it. Putting that factor into the equation brings the concentration one cell from the outlet from the centered value of $-0.42857$ to the exact $0.00674$. Now look halfway across the last cell at $x=0.975$. A straight line through the two fitted nodes gives about $0.5034$, while the exponential there is only $0.0821$. Even with both endpoint values correct, the curvature inside this single cell is substantial.

*These experiments are recorded in Study 06, November 9–19, 2026. I assembled and solved the centered and upwind systems. With guidance, I derived the sawtooth criterion, the extra upwind diffusion, and the fitted three-point formula. I predicted the 500-cell threshold before running the test. Claude generated the reference data and figure, used the increment ratios to bring the three schemes together during review, and worked out the location of the peak upwind error and the effective diffusivity of the fitted scheme. Codex checked the derivations, corrected the sign of the left-neighbor coefficient in `central_repair`, and helped write up the experiment from the log. GPT and I developed the explanation in Section 4 that leads from the increment ratios to the sawtooth criterion, the extra diffusion of upwinding, and the exponentially fitted scheme.*
