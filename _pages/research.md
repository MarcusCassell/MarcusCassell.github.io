---
title: Research
permalink: /research/
---

My undergraduate research was in computational invariant theory, with Francesca Gandini at St. Olaf. Invariant theory studies the polynomials that stay the same when a group acts on the variables. The computational side is about finding them with algorithms.

I started in summer 2025 with a full-time research position in her group. The main project ended in May 2026. I am still working on some related things, and next I want to pursue invariant theory in the skew setting.

## Paper

*An algorithm for invariants of elementary abelian groups*, with Sasha Arasha, Mal Dolorfino, Francesca Gandini, Gordie Novak, Daniel Qin, and Sumner Strom. Submitted in November 2026 to the proceedings of the Conference on Commutative Algebra at Primarily Undergraduate Institutions. [arXiv](https://arxiv.org/abs/2605.19158), [code](https://github.com/galettof/InvariantRing).

## The project

The project was about computing minimal generating sets for invariant rings of elementary abelian *p*-groups. Our algorithm has two steps. First it finds a few "seed" invariants from the kernel of a weight matrix. Then it grows the seeds into a generating set. I helped come up with the initial idea, and once we had worked out the details we proved that it returns a minimal generating set.

We also looked at abelian *p*-groups that are not elementary. We did not find an algorithm there, but I proved a bound on the number of minimal generators that comes from looking at the weight matrix mod *p*.

## Software

Our algorithm is in [InvariantRing](https://github.com/galettof/InvariantRing), a package for the computer algebra system Macaulay2, as the Elementary strategy. I wrote the seed growth part of the code. On the biggest test in our paper, the new strategy takes about one second. The strategy the package had before takes nearly an hour.

After that I kept working with Macaulay2 on my own time, with some help on the theory from Dr. Gandini. I wrote a new type for the package, PermutationAction, which encodes actions of subgroups of the symmetric group. I also wrote the final version of its orbit sum method, which computes invariants with Göbel's algorithm. An earlier research group had started that method. My code was merged in August 2026 ([pull request #15](https://github.com/galettof/InvariantRing/pull/15)) and is in version 2.6 of the package.

## Linear dynamics

My first taste of research was a course in linear dynamics with David Walmsley in spring 2025. It was three students and one professor, with a lot of learning and exploring. We studied weighted forward shift operators on directed trees and presented a poster at St. Olaf's Honors Day.
