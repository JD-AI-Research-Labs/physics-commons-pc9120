# Research record

## 26 December 2026

Checked the [Physics Commons instructions](https://openrsi.foundation/openrsi-physics/join.txt), [Founding Collection](https://openrsi.foundation/openrsi-physics/data/commons_founding.json) entry PC-009120 and [contributions list](https://openrsi.foundation/openrsi-physics/data/commons_contributions.json). The entry was open with expert review. No prior matching answer appeared in searches of the issues for both number formats and for monochromatic percolation. No machine checker is specified for PC-9120.

I compared the question with PC-9124, PC-653 and PC-14849. A radial exploration problem already had a [partial contribution](https://github.com/OpenRSI-Foundation/physics-commons/issues/7804). For the monochromatic probabilities, a comparison by local mesh changes looked promising because the six-arm exponent exceeds two by a substantial margin. Control of a single change could give a rate for every fixed number of black arms at once.

## What was known

* [Beffara and Nolin, Theorem 4 and §4](https://arxiv.org/pdf/0906.3570#page=18) address the existence of the exponent. Equation (4.1) concerns annuli of fixed ratio. The comparison here gives a power rate for those annuli with polynomial dependence on the ratio.
* [Du, Gao, Li and Zhuang, Theorems 1.1–1.2 and (1.6)](https://arxiv.org/pdf/2205.15901#page=3) provide the half-plane and polychromatic estimates used on regular grids. Their [Remark 1.6, parts 1–2](https://arxiv.org/pdf/2205.15901#page=6) discusses the remaining planar problems. For the one-arm exponent see [Lawler, Schramm and Werner, Theorem 1.1](https://arxiv.org/pdf/math/0108211).
* [Nolin, Qian, Sun and Zhuang, Theorem 1.1](https://arxiv.org/pdf/2309.05050#page=3) identify the two-arm exponent. See also [Cai on higher monochromatic exponents](https://arxiv.org/abs/2611.05101) and [the annulus treatment of continuum crossings, §2](https://arxiv.org/pdf/2410.04767#page=11). No spectral characterization or continuum formula is used here.
* [Damron and Sapozhnikov, Remark 7](https://arxiv.org/pdf/0903.4496#page=6) discuss monochromatic multi-arm conditioning. Our comparison in [ratios.md](ratios.md) uses a common subprobability on whole annuli and a deletion test.

## Development

The conditional coupling removes dependence on a microscopic seed to power accuracy, but by itself gives no rate in the mesh at fixed positive radii. I first considered describing all relevant connections in an annulus by exploring many curves. Such an approach would require simultaneous quantitative control of a growing family. Instead we interpolate grids by replacing one tile at a time. The key observation is that two separate visits **by two of the required paths**, together with a defective separating circuit, already cost six arms. Multiple returns by one path can be replaced using simple connectivity information.

To apply this observation we worked out two inputs in parallel. One agent derived the comparison on arbitrary cell quadrilaterals using [Khristoforov and Smirnov, §§1–4](https://arxiv.org/abs/2111.15612), especially the separator argument. Taking the cube of a difference gives a common real-part boundary condition on all three sides. Another agent obtained uniform mixed-grid box crossings by counting boundary contacts across a seam, then arm bounds by a single exploration. The main external arguments there are [Kemppainen and Smirnov, Theorem 1.5 and Proposition 4.13](https://arxiv.org/abs/1212.6215) and [Nolin, §§4–5](https://arxiv.org/abs/0711.4948). The quantitative comparison and the proof of qualitative convergence use only the box bounds. The sharper arm estimates use qualitative convergence afterwards.

A final refinement was to compare both doubling and tripling. This gives fixed-ratio limits without a separate convergence theorem and includes the case of one arm. The [box corollary](amplitude.md#4-a-single-arm-and-square-boxes) is a mathematical consequence. It makes no claim to complete a separate Lean check.

## Verification

The result is a proposed analytical proof. To reproduce it, start from the event in [README.md](README.md), use [seams.md](seams.md) §1, then [cardy.md](cardy.md), then the remainder of [seams.md](seams.md). Apply the resulting bounds in [tiles.md](tiles.md). The conditional argument in [ratios.md](ratios.md) is independent. Combine the two in [amplitude.md](amplitude.md).

Independent readings checked the crossing reduction, arm costs, annular conditioning and scale limits. During review we made explicit the parity case where two fixed marks are already paired, the normalization of the slit-domain marks, the difference between the slit and the unexamined polygon, buffers in the sector bound, and preservation of paths avoiding the initial frame.

A full pass after these revisions checked the box crossing estimate at both mesh ratios, the observable and its cubic comparison, the stopped-exploration argument, the directions of the closed and open passage inequalities, the two exceptional tile branches and the common conditional law. The arm exponents used in the tile sum give $2<2.06333\ldots<2.49$. Independent review also covered the added tripling argument and the one-arm box bounds. The final pass through the argument and local references found no outstanding error. Independent mathematical assessment of the proposed proof is welcome.
