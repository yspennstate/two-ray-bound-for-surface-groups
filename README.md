# At most two minimizing rays per direction on standard surface Cayley graphs

**Yitzchak Shmalo** · December 2026 · Research preprint

[Read the paper](main.pdf) · [Theorem 1](main.pdf#page=2) · [LaTeX source](main.tex) · [Table of notation](main.pdf#page=8)

Imagine a tiling with eight octagons meeting at each vertex. Crossing an edge takes a random amount of time, chosen independently and uniformly between zero and one. Two fastest routes can start at the same vertex, split, and head toward the same point at infinity. Can there be three?

Almost surely the answer is no, even if you choose the direction after seeing all the travel times. The bound is sharp. Allowing the starting vertex to vary still gives at most two classes of routes in any direction when routes that eventually coincide count as one. The proof does not show that every starting vertex sees both classes.

## Why the third route is expensive

- [Section 2](main.pdf#page=2) counts the edges leaving a path between two others. Take three simple paths in the octagonal tiling that meet only at their endpoints. If the endpoints are at graph distance D of at least two, the two outer paths have at least 34D − 20 edges altogether.
- [Section 3](main.pdf#page=3) bounds how many cycles can be cheap enough to contain the outer paths.
- [Section 4](main.pdf#page=4) builds the short connections needed to turn the three routes into such a cycle.
- [Section 5](main.pdf#page=5) gives an example with a continuum of routes when all edge times are equal.

The theorem covers the standard surface Cayley graphs in every genus at least two. Its hypothesis on the edge law is in equation (1). After rescaling, every nondegenerate uniform interval of nonnegative times qualifies. This treats a family of cases of [Basu and Mj’s Question 6.5](https://arxiv.org/abs/2607.25567).

The proof requires no computation or external data. The final table links each entry to its section and defining passage. The [notation map](main.notation.json) records the destinations for this source and PDF.
