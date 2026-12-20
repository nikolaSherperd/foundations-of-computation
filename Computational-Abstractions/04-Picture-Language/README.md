# Picture Language

## Objective

Build a compositional language for creating and transforming pictures. The project uses procedural abstraction and geometry to show how complex images can emerge from a small set of painters and frame transformations.

## Concepts

- Frames and vector-based coordinate systems
- Painters as procedures
- Frame transformations and coordinate mapping
- Procedural composition and juxtaposition
- Closure and higher-order picture operations

## Implementation

Represent a frame by an origin and two edge vectors. Implement frame-to-frame coordinate mapping and a painter interface that draws primitive elements in a transformed frame. Add operations for flipping, rotating, positioning, beside, below, and recursively combining painter procedures.

Choose a simple image backend suitable for generated raster or vector output. Use the picture language to compose a recognizable pattern or scene, then verify the same painter under multiple frame transformations.

## Requirements

- Explain frame geometry and coordinate transformation.
- Implement a painter abstraction and primitive painters.
- Compose pictures with higher-order painters.
- Support at least flips and two-dimensional subdivision.
- Add a small recursive composition example.
- Write tests for geometric mapping and composition.
- Document design decisions and observations.

## Expected Outcome

A successful implementation will generate a picture from composable procedures and demonstrate that the same painter behavior remains valid across nested, rotated, or resized frames. The result should make closure under composition and the separation of geometry from rendering visible.

## References

- [Structure and Interpretation of Computer Programs (SICP), Chapter 2: Building Abstractions with Data](https://sicp.sourceacademy.org/chapters/chap2.html)
- SICP, Section 2.2.4: Example — A Picture Language
