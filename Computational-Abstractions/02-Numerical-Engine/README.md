# Numerical Engine

## Objective

Implement numerical algorithms for approximation and numerical computation, building intuition for convergence, precision, floating-point behavior, and the tradeoffs between accuracy and computational cost.

## Concepts

- Root finding and fixed-point iteration
- Numerical differentiation and integration
- Convergence criteria and error estimation
- Floating-point representation and numerical stability
- Parameterizing approximations by tolerance

## Implementation

Build a numerical engine with reusable procedures for root finding, interpolation, differentiation, and integration. Implement at least one bracketing or iterative method, an approximation method for definite integrals, and convergence controls based on tolerance, iteration limits, and meaningful result criteria.

Expose numerical limitations explicitly by testing discontinuities, rapidly changing functions, repeated roots, and floating-point precision boundaries. Compare methods on the same functions and document where each method succeeds or fails.

## Requirements

- Explain the underlying approximation and convergence theory.
- Implement at least two numerical methods.
- Detect divergence and terminate safely.
- Measure or estimate approximation error.
- Test known analytical solutions and edge cases.
- Document design decisions and observations.

## Expected Outcome

A successful implementation will produce reproducible approximations and make its accuracy, convergence, and limitations visible. The engine should support multiple algorithms with comparable interfaces and provide enough diagnostics to explain why a result is or is not reliable.

## References

- [Structure and Interpretation of Computer Programs (SICP), Chapter 1: Building Abstractions with Procedures](https://sicp.sourceacademy.org/chapters/chap1.html)
- SICP, Sections 1.1.7 and 1.3: Numerical Procedures and Higher-Order Procedures
