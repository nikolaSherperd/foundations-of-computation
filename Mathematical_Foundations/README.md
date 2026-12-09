# Mathematical Foundations

> *"To understand computation without relying on black-box abstractions, one must first speak the formal language in which algorithms, state spaces, and physical systems are expressed."*

## Overview

This directory forms **Track A of Tier 0 (The Bedrock)** in the `foundations-of-computation` curriculum. Rather than treating mathematics as passive notation or relying on high-level numerical libraries (`NumPy`, `SciPy`, `SymPy`), every theorem, transformation, and proof is implemented and visualized from scratch in **Python, C, and C++**.

The objective is **conceptual clarity and geometric intuition**, bridging formal discrete structures directly to linear transformations, continuous optimization, and probabilistic reasoning.

---

## Core Modules

| Directory | Domain | Core Topics & First-Principles Implementations |
| :--- | :--- | :--- |
| `01_Discrete_Mathematics/` | Logic, Sets & Graphs | Propositional/predicate logic, truth-table evaluators, set operations, combinatorics, and graph traversals from scratch. |
| `02_Linear_Algebra/` | Vector Spaces & Matrices | Vector/matrix primitives without BLAS/NumPy, Gaussian elimination, determinant solvers, eigenvalues/eigenvectors, and SVD visualizations. |
| `03_Calculus_and_Optimization/` | Rates of Change & Gradients | Numerical differentiation, automatic differentiation (autograd engine from scratch), Taylor approximations, and gradient descent dynamics. |
| `04_Probability_and_Information/` | Uncertainty & Entropy | Probability distributions, Bayes' theorem simulations, Monte Carlo sampling, Shannon entropy, and KL divergence. |

---

## Engineering Conventions

1. **Zero Black-Box Solvers:** High-level math and ML libraries are prohibited inside core implementations. Standard libraries (`math.h`, `<cmath>`, Python `math`) and basic plotting tools (`matplotlib`) are permitted solely for scalar operations and visual verification.
2. **Code + Proof Pairing:** Each module pairs runnable source code with concise Markdown derivations explaining *why* the algorithm works, its edge cases, and its computational complexity.
3. **Reproducible Builds:** Compiled C/C++ implementations include a local `Makefile` for single-command builds and test verification.

---

## Progress Tracker

- [ ] **01 — Discrete Mathematics:** Logic evaluators, proof exercises, and graph primitives
- [ ] **02 — Linear Algebra:** Matrix engine, linear systems, and geometric transformations
- [ ] **03 — Calculus & Optimization:** Scalar/reverse-mode autograd and optimization trajectories
- [ ] **04 — Probability & Information:** Stochastic simulations and information-theoretic measures
