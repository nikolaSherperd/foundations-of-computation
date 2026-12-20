# Symbolic Algebra

## Objective

Represent mathematical expressions as data and manipulate them symbolically rather than immediately evaluating every term numerically. The project explores tagged data, expression trees, simplification, differentiation, and rules for dispatching operations by expression type.

## Concepts

- Expression trees and symbolic representations
- Tagging and type-directed operation
- Algebraic simplification rules
- Symbolic differentiation
- Generic arithmetic and extensible dispatch

## Implementation

Implement a symbolic representation for constants, variables, sums, products, quotients, and powers. Add constructors and selectors that canonicalize expressions where possible, followed by simplification rules for zero and one identities, nested sums and products, and coefficient or factor combinations.

Implement symbolic differentiation and optional polynomial or rational-expression operations. Use tagged data or a dispatch table to keep operation logic separate from expression representation, and test both expanded and simplified forms.

## Requirements

- Explain the expression representation and data-directed operations.
- Implement constructors, selectors, and simplification.
- Implement symbolic differentiation.
- Support algebraic simplification and structural equality.
- Write tests for variables, nested expressions, and edge cases.
- Document design decisions and observations.

## Expected Outcome

A successful implementation will accept algebraic expressions, apply transformations, and return human-readable symbolic results. The system should demonstrate how the same expression can be represented internally as data and processed by rules independent of numeric evaluation.

## References

- [Structure and Interpretation of Computer Programs (SICP), Chapter 2: Building Abstractions with Data](https://sicp.sourceacademy.org/chapters/chap2.html)
- SICP, Sections 2.3.2 and 2.5: Symbolic Differentiation and Systems with Generic Operations
