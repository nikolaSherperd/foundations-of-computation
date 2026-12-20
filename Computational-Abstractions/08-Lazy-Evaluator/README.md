# Lazy Evaluator

## Objective

Implement a lazy variant of the Scheme evaluator that defers computation of procedure arguments until their values are actually needed. The project explores how an evaluation strategy can extend the expressive power of a language while preserving the behavior of a normal-order, or call-by-need, evaluator.

## Concepts

- Normal-order and applicative-order evaluation
- Thunks and delayed argument expressions
- Memoization of evaluated thunks
- Forcing expressions and lazy procedure application
- Separating an evaluator's user-visible language from its internal implementation

## Implementation

Build the evaluator on the existing environment and expression machinery, changing procedure application so that arguments are represented as thunks rather than immediately evaluated values. Implement thunks that retain the unevaluated expression and the environment in which it was defined, then force and memoize them when a primitive or compound procedure requires the argument's actual value.

Include primitives that expose the lazy behavior, compound procedures, assignment, and conditional expressions. Test the difference between lazy and eager evaluation, verify that a thunk is evaluated only once, and document the effect of assignment and mutation on delayed expressions.

## Requirements

- Explain the distinction between call-by-name and call-by-need evaluation.
- Implement lazy procedure application using thunks.
- Memoize forced thunks without changing the surrounding environment model.
- Implement streams or other examples that demonstrate delayed computation.
- Write tests for side effects, repeated evaluation, and environment capture.
- Document design decisions and observations.

## Expected Outcome

A successful implementation will evaluate a lazy Scheme program and demonstrate that unused arguments are not computed, previously forced values are reused, and delayed expressions are evaluated in the correct lexical environment. It should clearly show how lazy evaluation enables data structures such as streams without adding special stream primitives.

## References

- [Structure and Interpretation of Computer Programs (SICP), Chapter 4: Metalinguistic Abstraction](https://sicp.sourceacademy.org/chapters/chap4.html)
- SICP, Section 4.2: Variations on a Scheme — Lazy Evaluation
