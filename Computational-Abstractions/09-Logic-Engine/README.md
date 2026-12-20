# Logic Engine

## Objective

Build a logic-programming system that answers queries by unifying patterns and searching a database of facts and rules. The project explores declarative computation: a program describes relationships, while the engine determines whether a query can be satisfied and produces all possible bindings.

## Concepts

- Pattern matching and unification
- Variables, substitutions, and environments
- Backtracking and nondeterministic search
- Facts and Horn-like rules
- Query evaluation and stream-based result generation

## Implementation

Implement a query interpreter with data-base assertions, pattern matching, and simple rules. Represent bindings as substitutions and use unification to extend them with consistent variable assignments. Apply rules by renaming variables to avoid collisions, searching for rule premises in the same database, and streaming each resulting binding back to the original query.

Support compound queries that combine predicates with `and`, `or`, and `not`, and provide a `lisp-value` mechanism for invoking ordinary procedures where appropriate. Include examples such as family relationships, ancestry, job assignments, or graph reachability, plus tests for missing facts, multiple solutions, cycles, and inconsistent bindings.

## Requirements

- Explain unification, substitution, and rule application.
- Implement fact matching and variable binding.
- Implement at least `and`, `or`, and `not` query operations.
- Prevent variable collisions when a rule is applied.
- Generate and display every valid result or binding.
- Write tests for backtracking, multiple solutions, negation, and rule chaining.
- Document design decisions and observations.

## Expected Outcome

A successful implementation will accept queries against a relational database and return every consistent solution rather than a single imperative control-flow result. It should demonstrate that the engine can derive new facts through rule chaining and that rule variables remain isolated between separate applications.

## References

- [Structure and Interpretation of Computer Programs (SICP), Chapter 4: Metalinguistic Abstraction](https://sicp.sourceacademy.org/chapters/chap4.html)
- SICP, Section 4.4: Logic Programming
