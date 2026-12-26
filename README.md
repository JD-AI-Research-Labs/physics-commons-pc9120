# Sharp lattice asymptotics for monochromatic arms

**Proposed solution to [Physics Commons PC-9120](https://openrsi.foundation/openrsi-physics/#commons/p/PC-9120).** The answer is yes for every fixed number of arms, including the two-arm backbone. The proof gives a power saving in the relative error.

Consider independent critical site percolation on the triangular lattice of mesh one. Every site is black with probability $1/2$. Let $\pi_j(r,R)$ be the probability of $j$ site-disjoint black crossings of the circular annulus between radii $r$ and $R$ about the origin. Write $\xi_j$ for the monochromatic exponent.

**Theorem.** For each integer $j\ge1$ there is $u>0$ such that
$$
     \pi_j(r,R)= C_j(r) R^{-\xi_j}
          \bigl(1+O_j((r/R)^u)\bigr),\qquad 0<C_j(r)<\infty .
$$
This holds uniformly as $R/r\to\infty$ for $r\ge r_j$, with $r_j$ a sufficiently large constant. Moreover $C_j(r)/r^{\xi_j}$ approaches a positive finite constant with power error as $r\to\infty$. The fixed-$r$ result extends to smaller admissible launch sets as described below. The proof does not evaluate the constants or require an explicit formula for $\xi_j$.

In the proof the random sites are those with $r<|x|<R$. Each path must join a site neighboring the inner disc to one neighboring the outer terminal set $|x|\ge R$. All sites of the paths in the annulus count for disjointness. The two terminal sets themselves are wired black. Using random initial sites or a different fixed inner layer amounts to a finite seed convention, provided paths from that set are possible to every distance. The constant may change. The [last step of the proof](amplitude.md#3-returning-to-the-lattice) covers these variants and bounded rounding at the outer boundary. For $j=1$ the result also gives [two-sided box bounds with exponent $5/48$](amplitude.md#4-a-single-arm-and-square-boxes).

## Why a single crossing suffices

A monochromatic multi-arm event does not come with a prescribed exploring interface. Our method compares two grids by replacing one tile at a time. If the answer changes, a black path has to pass through the tile, and a separating white circuit with at most $j-1$ black defects has to pass through it as well. Except for two rare cases, only one of the $j$ paths can need the tile. Peeling in from a larger frame then leaves a single ordinary quadrilateral crossing to compare.

The exceptions have six arms on one range of scales and four on another. With a geometric mean as intermediate scale the ideal exponent is
$$
         \frac12\left(\frac54+\frac{35}{12}\right)
                 =\frac{25}{12}>2,
$$
so there is room to sum over a two-dimensional array of tiles. For tiles near the boundary the three-arm estimate in a slightly enlarged half-plane plays the corresponding role.

## Reading the proof

1. [Tile comparison](tiles.md) proves a power bound for the change in probability upon doubling or tripling resolution, using the next two inputs.
2. [Mixed grids](seams.md) proves uniform box crossings in §1. Using this and the qualitative result of the next file, §§2–4 compare a **single** exploration to the regular one and deduce the needed arm bounds.
3. [Crossing comparison](cardy.md) proves a quantitative bound for changing the grid away from the boundary of an arbitrary cell quadrilateral. Its only probabilistic input is the one-arm bound from uniform box crossings. Section 6 supplies qualitative convergence for the slit domains in the previous step.
4. [Annular coupling](ratios.md) controls extension probabilities by finding an annulus with the same configuration in two conditional samples. Several disjoint circuits allow a path family to be reconnected after any deletion of $j-1$ sites.
5. [Amplitude](amplitude.md) removes any possible logarithmic periodicity at fixed ratio, identifies continuum extension ratios and sums the resulting lattice errors over scales.
6. [Research record](log.md) gives sources, development and checks. The proof is analytical and has no numerical inputs.

Jacob Damböck initiated the project and authorized autonomous research. OpenAI Codex (GPT-6) and collaborating agents performed the derivation, writing and checks. Original material is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Linked works retain their own licenses.
