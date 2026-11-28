---
title: Research
permalink: /research/
---

I did research in computational invariant theory with [Francesca Gandini](https://fragandi.github.io/web/) at St. Olaf. It started in summer 2025 as a full-time research position in her group. The main project ended in May 2026. I am still working on some related things, and next I want to pursue invariant theory in the skew setting.

## Paper

*An algorithm for invariants of elementary abelian groups*, with Sasha Arasha, Mal Dolorfino, Francesca Gandini, Gordie Novak, Daniel Qin, and Sumner Strom. Submitted. [arXiv](https://arxiv.org/abs/2605.19158), [code](https://github.com/galettof/InvariantRing).

## The project

The project was how to compute minimal generating sets for invariant rings of elementary abelian *p*-groups. Our algorithm has two steps. First it finds a few "seed" invariants from the kernel of a weight matrix. Then it grows the seeds into a generating set. I helped come up with the initial idea, and once we had worked out the formalities we proved that it returns a minimal generating set.

We also looked at abelian *p*-groups that are not elementary. We did not find an algorithm there, but I proved a bound on the number of minimal generators that comes from looking at the weight matrix mod *p*.

## Software

Our algorithm is in the [InvariantRing](https://github.com/galettof/InvariantRing) package for Macaulay2 as the Elementary strategy. I wrote the seed growth part of the code. On the biggest test in our paper the new strategy takes about one second and the old one takes nearly an hour.

After that I kept working with Macaulay2 on my own time, with some theory help from Dr. Gandini. I built a new object for the package, PermutationAction, which lets you encode group actions by subgroups of the symmetric group. I also wrote the final version of its orbit sum method, which computes invariants with Göbel's algorithm. An earlier research group had started that method. My code was merged in August 2026 ([pull request #15](https://github.com/galettof/InvariantRing/pull/15)) and is in version 2.6 of the package.

## Linear dynamics

My first research was a directed project in linear dynamics with David Walmsley in spring 2025. We studied weighted forward shift operators on directed trees and presented a poster at St. Olaf's honors day.
