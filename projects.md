---
layout: single
title: "Projects"
permalink: /projects/
toc: true
toc_label: "On this page"
toc_sticky: true
---

## Legendrian Links

A Legendrian knot is a knot in space that stays tangent to a field of planes, called a contact structure. One type of knot can have many different Legendrian versions, and it is often hard to see whether two of them are the same.

Legendrian Links is my code for Legendrian contact homology in subcritical Weinstein 4-manifolds, and for related invariants of Legendrian and transverse knots. [Legendrian contact homology](https://etnyre.math.gatech.edu/preprints/papers/LCHsurvey.pdf) (LCH) is an invariant that helps to tell such knots apart. [Ekholm and Ng](https://arxiv.org/abs/1307.8436) extended its combinatorial computation from ℝ³ to connected sums of S¹×S², and this code carries out that computation, building on Russell Avdek's code for links in ℝ³.

- **[Run it in your browser](https://kjtuttle.github.io/legendrian_links/):** nothing to install.
- **[How to use it](https://github.com/KJTuttle/legendrian_links#web-interface):** choosing a link, what to compute, and reading the results.
- **[Get the code](https://github.com/KJTuttle/legendrian_links#quick-start):** install it from GitHub, best for larger links.

The browser version downloads about 28 MB on the first visit, and longer computations take up to about 3 times as long as with the installed code. It has no time or memory limits, so large links may run out of memory (press Stop to end a computation). It does not save results between visits or include the command line tools.

The pictures below show what the program can do. Where there is a live page, clicking the picture opens it, and you can go through the steps yourself.

### The web app

Pick a link from the list, type it in, or draw it. The program draws the diagram and lists its invariants. Here it is the trefoil, with one of the disks that LCH counts shaded in the drawing.

<figure class="project-figure">
  <a href="https://kjtuttle.github.io/legendrian_links/#/?n_strands=4&amp;crossings=1,1,1&amp;lch_signs=True"><img src="/assets/images/projects/legendrian-links/web-app-trefoil.png" width="1028" height="851" loading="lazy" alt="The results page for the trefoil: its main invariants in a row at the top, and below them the diagram of the knot in red with one disk shaded in orange."></a>
  <figcaption>The results page for the trefoil.</figcaption>
</figure>

It also compares two links. These are Chekanov's two knots, a famous pair: they have the same knot type and the same classical invariants, but they are different Legendrian knots. The rows where they differ are marked in red.

<figure class="project-figure">
  <a href="https://kjtuttle.github.io/legendrian_links/#/compare?a=n_strands=6%26crossings=1,2,0,2,0,1,3,4,2,3,3,1&amp;b=n_strands=4%26crossings=1,2,0,2,0,1,1,0,2,2,1"><img src="/assets/images/projects/legendrian-links/compare-knots.png" width="817" height="383" loading="lazy" alt="A table that compares two knots. The number of components, tb and the rotation number agree. Four rows are marked in red because they differ, among them the linearized polynomials and the graded ruling polynomials."></a>
  <figcaption>Chekanov&#39;s two knots of type m(5₂), compared.</figcaption>
</figure>

**Try it:** [the trefoil](https://kjtuttle.github.io/legendrian_links/#/?n_strands=4&amp;crossings=1,1,1&amp;lch_signs=True) · [Chekanov's two knots](https://kjtuttle.github.io/legendrian_links/#/compare?a=n_strands=6%26crossings=1,2,0,2,0,1,3,4,2,3,3,1&amp;b=n_strands=4%26crossings=1,2,0,2,0,1,1,0,2,2,1) · [draw your own](https://kjtuttle.github.io/legendrian_links/#/editor)

### Moves between Legendrian knots

One way to show that two Legendrian knots are the same is to turn one into the other by small moves that never change the knot. Here the program found 33 moves from a knot of type 9₄₂ to the same knot with its direction reversed. In this step, two columns of the grid change places.

<figure class="project-figure">
  <a href="https://kjtuttle.github.io/legendrian_links/in_action/grid_moves.html"><img src="/assets/images/projects/legendrian-links/grid-moves.png" width="790" height="412" loading="lazy" alt="Two grid diagrams of the same knot, labeled Before and After. The two vertical edges that change places are orange."></a>
  <figcaption>Step 6 of 33, drawn on a grid.</figcaption>
</figure>

<figure class="project-figure">
  <a href="https://kjtuttle.github.io/legendrian_links/in_action/grid_moves.html"><img src="/assets/images/projects/legendrian-links/grid-moves-front.png" width="972" height="295" loading="lazy" alt="The same step drawn as two smooth front diagrams with cusps, labeled Before and After, with the two moving strands in orange."></a>
  <figcaption>The same step, drawn as Legendrian fronts.</figcaption>
</figure>

**[Open the live page](https://kjtuttle.github.io/legendrian_links/in_action/grid_moves.html)** to go through the moves one by one or play them like a film.

### Two knots that differ

Some different knots look the same to many invariants. This knot of type 9₄₂ and its Legendrian mirror have the same classical invariants and the same ruling polynomials. The program uses moves to bring each one to a simpler grid, where a theorem of Dynnikov and Shastin tells them apart.

<figure class="project-figure">
  <a href="https://kjtuttle.github.io/legendrian_links/in_action/different_knots.html"><img src="/assets/images/projects/legendrian-links/different-knots.png" width="857" height="908" loading="lazy" alt="A plan in four grids: 31 steps lead from the first grid to a smaller grid A, 46 steps lead from the second grid to a smaller grid B, and 12 steps join A to B."></a>
  <figcaption>The plan: 31 steps from the first knot to A, 46 steps from the second knot to B, then a comparison of A and B.</figcaption>
</figure>

**[Open the live page](https://kjtuttle.github.io/legendrian_links/in_action/different_knots.html)** to follow all 89 steps.

### Moves between transverse knots

Transverse knots are close relatives of Legendrian knots, and they can be drawn as braids. Here 46 moves show that two braids give the same transverse knot of type 9₄₄. On the way, the program adds a strand and later takes it away again.

<figure class="project-figure" style="max-width: 560px">
  <a href="https://kjtuttle.github.io/legendrian_links/in_action/braid_moves.html"><img src="/assets/images/projects/legendrian-links/braid-moves.png" width="654" height="595" loading="lazy" alt="A braid with four strands in four colors, labeled Before, and below it the same braid with a fifth strand added at the bottom, labeled After. The new crossing is highlighted."></a>
  <figcaption>Step 13 of 46: a fifth strand joins the braid.</figcaption>
</figure>

**Live pages:** [these 46 moves](https://kjtuttle.github.io/legendrian_links/in_action/braid_moves.html) · [two transverse knots that differ, although they have the same knot type](https://kjtuttle.github.io/legendrian_links/in_action/negative_flype.html) · [a stabilization](https://kjtuttle.github.io/legendrian_links/in_action/stabilization.html)

### Normal rulings

A normal ruling cuts the front of a knot into disks called eyes. Each eye runs from a left cusp to a right cusp. At the circled crossings, the switches, two eyes touch and turn back instead of passing through each other. Counting the rulings gives a polynomial that does not depend on how the knot is drawn.

<figure class="project-figure" style="max-width: 560px">
  <a href="https://kjtuttle.github.io/legendrian_links/in_action/rulings.html"><img src="/assets/images/projects/legendrian-links/rulings.png" width="545" height="311" loading="lazy" alt="The front of a knot with its three eyes shaded in blue, orange and green. Four crossings are circled as switches."></a>
  <figcaption>One of the five graded rulings of m(8₂₁). Each eye has its own color.</figcaption>
</figure>

**[Open the live page](https://kjtuttle.github.io/legendrian_links/in_action/rulings.html)** to see all five.

### Holomorphic disks

LCH is built by counting disks in the diagram of a knot. The program finds them all. These are the ten disks of the trefoil, and eight of them count for LCH.

<figure class="project-figure">
  <a href="/assets/images/projects/legendrian-links/trefoil-disks.svg"><img src="/assets/images/projects/legendrian-links/trefoil-disks.svg" width="1020" height="717" loading="lazy" alt="Ten small drawings of the trefoil, each with one disk shaded and plus and minus signs at its corners."></a>
  <figcaption>All ten disks of the trefoil, with + and − at their corners.</figcaption>
</figure>

### Linearized homology

Linearized homology boils LCH down to a small polynomial. The dots are the crossings and right cusps of the knot, and the arrows join them. The program cancels one pair of dots after the other until no arrows are left, and what remains is the homology.

<figure class="project-figure" style="max-width: 620px">
  <a href="https://kjtuttle.github.io/legendrian_links/in_action/homology_m8_21.html"><img src="/assets/images/projects/legendrian-links/linearized-homology.png" width="551" height="343" loading="lazy" alt="Numbered dots in three columns for the degrees 1, 0 and minus 1, joined by arrows. The dots 5 and 3 are faded because they cancel, and two new arrows are green."></a>
  <figcaption>The first step for m(8₂₁): the faded pair cancels, and the green arrows are new.</figcaption>
</figure>

**Live pages:** [m(8₂₁)](https://kjtuttle.github.io/legendrian_links/in_action/homology_m8_21.html) · Chekanov's two knots, [the first](https://kjtuttle.github.io/legendrian_links/in_action/homology_chekanov_1.html) and [the second](https://kjtuttle.github.io/legendrian_links/in_action/homology_chekanov_2.html)

### Spectral sequences

A spectral sequence computes homology in stages, called pages. The program writes out every page. This example is a sphere bent into the shape of a heart: it starts with four generators, two of them cancel, and the two that are left are the homology of the sphere.

<figure class="project-figure">
  <a href="/assets/images/projects/legendrian-links/spectral-sequence.svg"><img src="/assets/images/projects/legendrian-links/spectral-sequence.svg" width="875" height="278" loading="lazy" alt="Three pages side by side. The first has four generators and an arrow between two of them. On the later pages those two are gone, and two generators are left."></a>
  <figcaption>The pages for a heart-shaped sphere.</figcaption>
</figure>

### 1-handles

The program also works in spaces other than ℝ³. In connected sums of S¹×S², a link can run through 1-handles, drawn as pairs of boxes: a strand that enters the box on the right comes out of the box on the left.

<figure class="project-figure">
  <a href="/assets/images/projects/legendrian-links/one-handle.svg"><img src="/assets/images/projects/legendrian-links/one-handle.svg" width="897" height="360" loading="lazy" alt="A link with two strands through a 1-handle, drawn twice: on the left as you type it in, and on the right as the program uses it, with one disk shaded that ends in the right box."></a>
  <figcaption>Left: the link as you type it in. Right: the diagram that the program computes with, and a disk that ends inside the handle.</figcaption>
</figure>

### Surgery

Attaching handles along a link builds new 3- and 4-dimensional spaces. The program estimates two of their invariants, contact homology and symplectic homology, by counting words up to a chosen length. As the length grows, the numbers settle. For the Hopf link the true answer is 2 in every degree, and the table fills up with 2s.

<figure class="project-figure" style="max-width: 620px">
  <a href="/assets/images/projects/legendrian-links/symplectic-homology.svg"><img src="/assets/images/projects/legendrian-links/symplectic-homology.svg" width="704" height="486" loading="lazy" alt="A table of ranks for the Hopf link. Each row has a larger cap on the length of words, and the entries fill up with 2s from left to right as the cap grows."></a>
  <figcaption>Symplectic homology of the Hopf link. Each row allows longer words than the one above it.</figcaption>
</figure>

**More:** [Legendrian Links in Action](https://github.com/KJTuttle/legendrian_links/blob/master/docs/in_action.md) has these pictures with links to how each one works.

## Harmonic Polynomials and their Actions on the Complex Plane

Given two complex analytic polynomials p\[z\] and q\[z\], one can create harmonic polynomial h= p + Conjugate(q). It's interesting to note that these polynomials h do not respect the fundamental theorem of algebra, if p has degree n, and q has degree m, the number of zeros counting multiplicity does not need to add up to max(n,m) (see [Brooks-Lee](https://link.springer.com/content/pdf/10.1007/s40315-024-00572-1.pdf) for more info). During my undergraduate research, I worked on visualizing the behavior of such, and, adapted from previous workbooks plotting zeros, created a Wolfram Notebook that analyzes the behavior of a given harmonic polynomial on the complex plane. [Notebook](/assets/projects/Harmonic_Polynomial_Graphing_and_Transformations.nb)

<p align="center">
  <a href="/assets/images/projects/Harmonic%20Complex%20Polynomials/Sample_Image_Harmonic_Circles.pdf"><img src="/assets/images/projects/Harmonic%20Complex%20Polynomials/Sample_Image_Harmonic_Circles.png" width="600" alt="Notebook output for a harmonic polynomial: a polar grid of concentric circles and colored rays with the polynomial's zeros marked, and below it the image of those circles and rays under the harmonic map, a symmetric flower of loops."></a>
</p>

Here is a sample of a harmonic polynomial, its zeros plotted, and the image of concentric circles, and rays from the origin, under the harmonic map.
