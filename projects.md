---
layout: single
title: "Projects"
permalink: /projects/
---

- **Legendrian Contact Homology in Subcritical Weinstein 4-Manifolds** — [Legendrian contact homology](https://etnyre.math.gatech.edu/preprints/papers/LCHsurvey.pdf) (LCH) is an invariant of Legendrian knots and links. [Ekholm and Ng](https://arxiv.org/abs/1307.8436) extended its combinatorial computation from R^3 to connected sums of S^1xS^2. This code carries out that computation, building on Russell Avdek's code for links in R^3. Give it a link and it draws the diagram and computes LCH and related invariants.

  - **[Run it in your browser](https://kjtuttle.github.io/legendrian_links/):** nothing to install.
  - **[How to use it](https://github.com/KJTuttle/legendrian_links#web-interface):** choosing a link, what to compute, and reading the results.
  - **[Get the code](https://github.com/KJTuttle/legendrian_links#quick-start):** install it from GitHub, best for larger links.

  The browser version is much slower than the installed code: longer computations take up to about 3 times as long. The first visit downloads about 28 MB. It has no time or memory limits, so large links may run out of memory (press Stop to end a computation). It also does not save results between visits or include the command line tools.

<p align="center">
  <img src="/assets/images/projects/LCH/Legendrian Contact Homology Code Computation Example.png" width="500" alt="Sample output of the Legendrian contact homology code: a red Lagrangian resolution diagram of a plat with labeled crossings, followed by tables of the knot's classical invariants, chord labels, and the LCH generators with their gradings and differentials.">
</p>

- **Harmonic Polynomials and their Actions on the Complex Plane** — Given two complex analytic polynomials p\[z\] and q\[z\], one can create harmonic polynomial h= p + Conjugate(q). Its interesting to note that these polynomials h do not respect the fundamental theorem of algebra, if p has degree n, and q has degree m, the number of zeros counting multiplicity does not need to add up to max(n,m) (see [Brooks-Lee](https://link.springer.com/content/pdf/10.1007/s40315-024-00572-1.pdf) for more info). During my undergraduate research, I worked on visualizing the behavior of such, and, adapted from previous workbooks plotting zeros, created a Wolfram Notebook that analyzes the behavior of a given harmonic polynomial on the complex plane. [Notebook](/assets/projects/Harmonic_Polynomial_Graphing_and_Transformations.nb)
<p align="center">
  <a href="/assets/images/projects/Harmonic%20Complex%20Polynomials/Sample_Image_Harmonic_Circles.pdf"><img src="/assets/images/projects/Harmonic%20Complex%20Polynomials/Sample_Image_Harmonic_Circles.png" width="600" alt="Notebook output for a harmonic polynomial: a polar grid of concentric circles and colored rays with the polynomial's zeros marked, and below it the image of those circles and rays under the harmonic map, a symmetric flower of loops."></a>
</p>

Here is a sample of a harmonic polynomial, its zeros plotted, and the image of concentric circles, and rays from the origin, under the harmonic map.
