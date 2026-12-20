# Scheme Interpreter

## Objective

Implement an interpreter for a Scheme-like language. The project demonstrates that evaluation rules, lexical environments, procedure application, and special forms can be represented as a small set of mutually understood procedures.

## Concepts

- Read, evaluate, and print loop
- Syntax representation and special-form dispatch
- Lexical environments and procedure application
- Closures and self-referential definitions
- Primitive procedures and host-language integration

## Implementation

Build a parser or reader that converts source text into expression data, then implement an evaluator that dispatches self-evaluating values, variables, quotations, assignments, definitions, conditionals, lambdas, and procedure applications. Represent compound procedures as parameters, body, and a captured environment.

Provide a REPL and a small set of primitive procedures, test factorial and recursive list or tree procedures, and add enough error reporting to distinguish syntax, lookup, application, and arity failures.

## Requirements

- Explain the evaluator's syntax and evaluation rules.
- Implement procedure definitions, application, and lexical scope.
- Implement the core special forms.
- Build a minimal read-eval-print loop.
- Write tests for recursion, closures, shadowing, and errors.
- Document design decisions and observations.

## Expected Outcome

A successful implementation will parse and evaluate Scheme expressions, execute recursive programs, preserve lexical scope, and display useful errors in an interactive loop. It should demonstrate that an interpreter is itself a program grounded in a few composable evaluation rules.

## References

- [Structure and Interpretation of Computer Programs (SICP), Chapter 4: Metalinguistic Abstraction](https://sicp.sourceacademy.org/chapters/chap4.html)
- SICP, Section 4.1: The Metacircular Evaluator
