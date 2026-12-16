# An oriented Ramsey bound for one-subdivisions

## Original statement

The one-subdivision of an acyclic digraph with $n$ vertices and $m$ arcs occurs in every tournament of order $26n+546m$. Parallel arcs have separate subdivision vertices.

## Source or original work

Ai, Shi and Yuster state the result and give its context in the cited edition.

## Definitions and assumptions

Graphs are finite. Arc indices are distinct even when their endpoints coincide. Embeddings into tournaments preserve oriented edges.

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

Subdivided acyclic digraphs have linear oriented Ramsey numbers

https://arxiv.org/pdf/2612.22807v1

File SHA-256: 484dcde89600e6d0ef464a5fce612385cf99e00fb916ecfb420e864c913d3c17

Section 1, Theorem 1.2

Let $D$ be an acyclic digraph with $n$ vertices and $m$ arcs, where parallel arcs are allowed. Then $\vec{r}(\operatorname{Sub}_{1}(D))\leq 26n+546m$.
