---
date: '2026-09-18T12:00:00+09:00'
draft: false
title: 'Poisson Equation: From Variational Structure to CUDA'
summary: 'From a one-dimensional energy functional to discrete equations, iterative solvers, CPU/CUDA implementations, and checks against the original equation.'
description: 'A Poisson equation learning thread spanning variational structure, discrete energy, finite differences, CPU/CUDA implementations, and error and performance validation.'
tags: ["Optimization", "Numerical Methods"]
categories: ["Notes"]
series: ["Poisson Equation"]
note_kind: "research"
weight: 1
---

This project follows one Poisson equation problem from its continuous formulation to a checkable computational result. It begins with the variational structure in one dimension, then moves to discrete matrices, a two-dimensional grid, and CPU/CUDA implementations. The final stage separates discretization, iteration, and floating-point effects.

$$
\text{energy and weak form}
\longrightarrow
\text{discrete energy and differences}
\longrightarrow
\text{iteration and CPU/CUDA}
\longrightarrow
\text{error and performance checks}.
$$

## Thread Two is complete {#current-progress}

- **M1 · One-dimensional variation:** The key smooth-case derivation was completed with hints and corrections, followed by a bilingual stage article: [The One-Dimensional Poisson Equation: From an Energy Functional to a Unique Minimizer](/en/notes/systems/poisson-equation/variation-unique-minimum/).
- **M2 · One-dimensional discrete structure:** The guided derivation covers centered differences, boundary assembly, positive definiteness, and discrete energy, followed by a bilingual stage article: [The One-Dimensional Poisson Equation: From Centered Differences to Discrete Energy](/en/notes/systems/poisson-equation/centered-difference-discrete-energy/).
- **Experimental checkpoint · Sine mode:** The second-order amplitude bias of a fixed mode was derived from the continuous and discrete eigenvalues and checked on three grids. The [Chinese article](/notes/systems/poisson-equation/sine-mode-convergence/) is published.
- **Appendix A1 · Rigorous foundations:** A Chinese draft is under review. It revisits function spaces, density of test functions, interface conditions, the current boundary of the existence argument, and the conditional relationship between finite differences and finite elements.
- **M3 · Two dimensions and CPU:** The five-point stencil, guided Jacobi convergence analysis, CPU double buffering, and checks against independent discrete reference solutions are complete, followed by a bilingual stage article: [The Two-Dimensional Poisson Equation: From the Five-Point Stencil to a Verifiable Jacobi CPU Solve](/en/notes/systems/poisson-equation/two-dimensional-jacobi-cpu/).
- **M4 · CUDA consistency:** The CUDA kernel, thread indexing, device-side double buffering, and fixed-count CPU/GPU comparisons are complete, followed by a bilingual stage article: [The Two-Dimensional Poisson Equation: From CPU Jacobi to CUDA Consistency](/en/notes/systems/poisson-equation/cuda-jacobi-consistency/).
- **M5 · Back to the continuous equation:** Error decomposition, three-grid CPU/GPU validation, a CPU rounding comparison, and same-session cost measurements are complete, followed by a bilingual stage article: [The Two-Dimensional Poisson Equation: From Error Decomposition to Computational Cost](/en/notes/systems/poisson-equation/validation-error-and-cost/).
- **After the main thread · Self-directed rewrite:** Starting again from one Jacobi sweep, the rewrite rebuilds Python loops, NumPy vectorization, CUDA kernels, residual stopping, and synchronized timing, followed by a bilingual summary: [Poisson Equation Stage Summary: From One Jacobi Sweep to NumPy and CUDA](/en/notes/systems/poisson-equation/self-directed-rewrite/).

This is a learning and reproduction thread. Each stage reports only what has actually been derived or checked. Error analysis remains part of the final validation stage.

The earlier [Error Analysis: From Approximation to Reliable Computation](/en/notes/systems/error-analysis/) thread and its Taylor and Softmax material remain available.

After the self-directed rewrite, the next thread puts the solver to work in the pressure projection for incompressible flow. [From Poisson to the Incompressible Navier–Stokes Equations](/en/notes/systems/poisson-to-ns/)
