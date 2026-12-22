---
layout: single
title: "Projects"
permalink: /projects/
---

- **Legendrian Contact Homology in Subcritical Weinstein 4-Manifolds** — [Legendrian Contact Homology](https://etnyre.math.gatech.edu/preprints/papers/LCHsurvey.pdf) is an important topological invariant of a Knot in R^3. Ng generalized this invariant to be computable for knots in connect sums of S^1xS^2. This code therefore computationally generalizes Avdek's code computing LCH in R^3, to code computing LCH in connect sums of S^1xS^2 [GitHub repo](https://github.com/KJTuttle/legendrian_links).

  **[Run the code in your browser](https://kjtuttle.github.io/legendrian_links/)**, with nothing to install. The browser version is much slower than the installed code:

  - **Speed:** longer computations take up to about 3 times as long, and large links may run out of memory, especially on a phone.
  - **Download:** about 28 MB on the first visit, then a few seconds for Python to start.
  - **What it lacks:** automatic time and memory limits (press Stop to end a computation), results saved between visits, and the command line tools.

  For larger links, install the code from the GitHub repo.

<p align="center">
  <img src="/assets/images/projects/LCH/Legendrian Contact Homology Code Computation Example.png" width="500" alt="Sample output of the Legendrian contact homology code: a red Lagrangian resolution diagram of a plat with labeled crossings, followed by tables of the knot's classical invariants, chord labels, and the LCH generators with their gradings and differentials.">
</p>

- **Harmonic Polynomials and their Actions on the Complex Plane** — Given two complex analytic polynomials p\[z\] and q\[z\], one can create harmonic polynomial h= p + Conjugate(q). Its interesting to note that these polynomials h do not respect the fundamental theorem of algebra, if p has degree n, and q has degree m, the number of zeros counting multiplicity does not need to add up to max(n,m) (see [Brooks-Lee](https://link.springer.com/content/pdf/10.1007/s40315-024-00572-1.pdf) for more info). During my undergraduate research, I worked on visualizing the behavior of such, and, adapted from previous workbooks plotting zeros, created a Wolfram Notebook that analyzes the behavior of a given harmonic polynomial on the complex plane. [Notebook](/assets/projects/Harmonic_Polynomial_Graphing_and_Transformations.nb)
<p align="center">
  <a href="/assets/images/projects/Harmonic%20Complex%20Polynomials/Sample_Image_Harmonic_Circles.pdf"><img src="/assets/images/projects/Harmonic%20Complex%20Polynomials/Sample_Image_Harmonic_Circles.png" width="600" alt="Notebook output for a harmonic polynomial: a polar grid of concentric circles and colored rays with the polynomial's zeros marked, and below it the image of those circles and rays under the harmonic map, a symmetric flower of loops."></a>
</p>

Here is a sample of a harmonic polynomial, its zeros plotted, and the image of concentric circles, and rays from the origin, under the harmonic map.
