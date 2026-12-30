---
layout: single
title: "Research"
permalink: /research/
---

<figure class="align-right" style="width: 240px">
  <img src="/assets/images/topology/figure-eight-knot-rotating.gif" alt="An animation of the figure-eight knot, a blue tube knotted with four crossings, rotating in space">
  <figcaption>The figure-eight knot. Image: Jim.belk (public domain), via Wikimedia Commons.</figcaption>
</figure>

## Overview
My research is in low-dimensional topology, specifically contact 3-manifolds and the symplectic 4-manifolds they bound. Dimensions 3 and 4 are the lowest dimensions where unusual phenomena occur; dimension 4, for example, is the only dimension in which ℝ⁴ has uncountably many different smooth structures. The tools for studying these manifolds draw on algebraic geometry, complex analysis, homological algebra, dynamics, and combinatorics.

[Read my research statement (PDF)](/assets/statements/Kevin_Tuttle_Research_Statement.pdf)

<div style="clear: both;"></div>

## Dissertation
**Algorithmic Legendrian Realization of Open Book Decompositions of Contact 3-manifolds**, under Dr. Jeremy Van Horn-Morris. Defense expected May 2027.

My work centers on the algorithmic use of the Giroux Correspondence: an equivalence between contact structures on a 3-manifold, usually described by knot surgery diagrams, and open book decompositions, which describe the manifold through mapping class groups. Bourgeois, Ekholm, and Eliashberg's differential graded algebra (DGA) invariants are computed from Legendrian surgery diagrams, so a long-standing question is whether such invariants can be computed directly from an open book decomposition. Avdek and Stenhede, among others, have worked out how to convert open books into surgery diagrams, and my work concerns the algorithmic side of that conversion.

<figure style="max-width: 460px; margin: 1.75em auto; text-align: center;">
  <img src="/assets/images/research/legendrian-trefoil-front.png" alt="Front projection of the standard Legendrian trefoil in plat position: two left cusps, two right cusps, and three crossings in the middle.">
  <figcaption>The standard Legendrian trefoil in front projection (plat position), with two left cusps, two right cusps, and three crossings.</figcaption>
</figure>

Specifically, I am interested in the process of entering an open book decomposition into a program, getting back a surgery diagram in Gompf normal form, and then computing invariants of the contact structure from it, such as Legendrian contact homology or the d₃ invariant. Part of this work is Python code, which you can find on [GitHub](https://github.com/KJTuttle/legendrian_links).

One motivation comes from corks: a cork twist on a 4-manifold can descend to a monodromy substitution on a Lefschetz fibration, and so to a monodromy substitution on the open book decomposition of the boundary 3-manifold. Realizing those substitutions with Legendrian knots is what makes them visible in a surgery diagram.

<div style="clear: both;"></div>

## Recent talk
I presented this work at the AMS Fall Eastern Sectional Meeting (October 3, 2026). This work further develops methods from R. Avdek's *Contact surgery and supporting open books* (Algebr. Geom. Topol. 13, 2013) and E. Stenhede's [*An algorithm to Legendrian realize a curve on a ribbon surface*](https://arxiv.org/abs/2604.08010) (2026). The talk covered:

- open books and the Giroux Correspondence;
- contact cell decompositions and ribbons;
- Avdek's algorithms, which pass between surgery diagrams and open books, with worked examples;
- Stenhede's improvement, which gives an explicit Legendrian realization of arbitrary homologically nontrivial curves on a ribbon, beyond the Lickorish curves in Avdek's setting;
- the computational side, including plat presentations of Legendrian links and Legendrian contact homology.

[Slides (PDF)](/assets/talks/AMS_DC_2026_Kevin_Tuttle_Presentation.pdf)

## Research interests
- Contact and symplectic topology
- Legendrian knot invariants
- 3‑manifold geometry
- Computational visualization

## Mentoring undergraduate research
I hope to mentor undergraduates in research projects, and knot theory is a very accessible way in. Without the full topological machinery, there are several homology theories for calculating knot invariants, for example:

1. Legendrian contact homology
2. Knot Floer homology (via grid diagrams)
3. Khovanov homology

Calculating such invariants would give students experience with knot theory, with algebraic ideas like the homology of a chain complex or DGA, and with algorithmic thinking. Coding is optional depending on the project, but it can be a valuable skill to take into a career. Students could compute invariants for specific families of knots and contribute to the community's knot atlases as part of a thesis.

## Computation and visualization
See my [Legendrian Links Code](/projects/) page for the program, with pictures and live pages of what it can compute, including Legendrian contact homology.

## Harmonic Polynomials and their Actions on the Complex Plane

Given two complex analytic polynomials p\[z\] and q\[z\], one can create harmonic polynomial h= p + Conjugate(q). It's interesting to note that these polynomials h do not respect the fundamental theorem of algebra, if p has degree n, and q has degree m, the number of zeros counting multiplicity does not need to add up to max(n,m) (see [Brooks-Lee](https://link.springer.com/content/pdf/10.1007/s40315-024-00572-1.pdf) for more info). During my undergraduate research, I worked on visualizing the behavior of such, and, adapted from previous workbooks plotting zeros, created a Wolfram Notebook that analyzes the behavior of a given harmonic polynomial on the complex plane. [Notebook](/assets/projects/Harmonic_Polynomial_Graphing_and_Transformations.nb)

<p align="center">
  <a href="/assets/images/projects/Harmonic%20Complex%20Polynomials/Sample_Image_Harmonic_Circles.pdf"><img src="/assets/images/projects/Harmonic%20Complex%20Polynomials/Sample_Image_Harmonic_Circles.png" width="600" alt="Notebook output for a harmonic polynomial: a polar grid of concentric circles and colored rays with the polynomial's zeros marked, and below it the image of those circles and rays under the harmonic map, a symmetric flower of loops."></a>
</p>

Here is a sample of a harmonic polynomial, its zeros plotted, and the image of concentric circles, and rays from the origin, under the harmonic map.
