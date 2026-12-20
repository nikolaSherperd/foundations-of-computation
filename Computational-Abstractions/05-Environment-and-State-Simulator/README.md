# Environment and State Simulator

## Objective

Model computational environments and mutable state. The project makes lexical scope, local bindings, variable assignment, shared identity, and the lifetime of local state visible through a small interpreter or state-machine simulator.

## Concepts

- Frames and environment chains
- Lexical scope and closure construction
- Variable lookup and mutation
- State, identity, and shared object references
- Aliasing and sequencing effects

## Implementation

Implement environment frames as mutable collections of bindings linked to a parent environment. Add definitions, lookup, assignment, procedure calls, local frames, and closures that retain the environment in which they were created.

Build or reuse a small evaluator to execute programs that distinguish local state from global state. Include examples with counters, shared state, and assignment order, and expose tracing or snapshots so the environment changes can be inspected.

## Requirements

- Explain lexical scope and environment extension.
- Implement frame lookup and assignment.
- Implement closures that retain environment references.
- Demonstrate local state and shared mutation.
- Write tests for shadowing, unbound variables, and assignment.
- Document design decisions and observations.

## Expected Outcome

A successful implementation will execute stateful programs and expose the current environment and frame transitions for each step. It should demonstrate that closures preserve their defining environment and that mutation affects bindings rather than creating separate variable values.

## References

- [Structure and Interpretation of Computer Programs (SICP), Chapter 3: Modularity, Objects, and State](https://sicp.sourceacademy.org/chapters/chap3.html)
- SICP, Section 3.2: The Environment Model of Evaluation
