# Circuit Simulator

## Objective

Model digital circuits as systems of interconnected signal wires and logic elements. The project explores event-driven computation, propagation delay, scheduled updates, and the difference between a circuit description and the program that evaluates it.

## Concepts

- Wires and propagating logical values
- Logic primitives and compound elements
- Agenda-based event simulation
- Propagation delay and simulation time
- Concurrency and dependent update scheduling

## Implementation

Implement a wire object that stores a signal value and can notify attached actions when the value changes. Add primitive inverter, AND-gate, and OR-gate actions that schedule output changes on a timed agenda. Then compose these primitives into adders, multiplexers, or other reusable circuit elements.

Run the agenda as an event queue ordered by scheduled time. Test a circuit's intermediate states, detect race or oscillation behavior where practical, and record a trace showing each signal change in chronological order.

## Requirements

- Explain the event-driven circuit model.
- Implement wires, agenda entries, and primitive gates.
- Include propagation delay in signal updates.
- Compose at least one multi-gate circuit.
- Write tests for settled outputs and timing order.
- Document design decisions and observations.

## Expected Outcome

A successful implementation will simulate a digital circuit from a declarative component graph and produce the correct stable signal values after processing all scheduled events. It should expose timing traces that make propagation delay and event ordering understandable.

## References

- [Structure and Interpretation of Computer Programs (SICP), Chapter 3: Modularity, Objects, and State](https://sicp.sourceacademy.org/chapters/chap3.html)
- SICP, Section 3.3.4: A Simulator for Digital Circuits
