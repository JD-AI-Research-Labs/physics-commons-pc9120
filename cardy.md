# Comparing crossings after an interior change of mesh

Let $\Omega$ be a polygonal Jordan domain of diameter at most one, made of whole closed dual cells of a planar triangulation, with the interior taken. Use four distinct degree-two boundary points $A,B,C,D$ in positive order. The free variables are fair independent colors of all the cells inside, including those next to the boundary. The quadrilateral crossing is blue from $AB$ to $CD$, or equivalently the associated pairing with alternating exterior colors. A corner where two exposed sites of different colors meet one unexposed site has degree two in this closed domain, so marks there work directly. We also allow points subdividing edges. In the mixed grid of [the tile argument](tiles.md), a dual edge runs between successive face barycenters through the intervening primal edge midpoint. For each of two discretizations assume the following uniform bounds.

* Primal triangles have diameters comparable to $\delta$ and angles bounded away from zero. Dual cells have diameter $O(\delta)$, the dual graph is trivalent in the interior, and the incidences have the usual planar embedding. Outside at most $C/\delta$ exceptional triangles the primal triangles are equilateral. A bounded number of straight bounded seams between meshes $\delta$ and $2\delta$ or $3\delta$ with shape-regular transitions satisfies this condition.
* A free monochromatic arm from a disc of radius $s$ to outside the concentric disc of radius $S$ has probability at most $C(s/S)^\alpha$ for $C_0\delta\le s\le S$, uniformly in the center. Decrease $\alpha$ to be at most one if needed. The bound is used for fair colorings, without wired exterior arcs.
* The boundary and its marks agree. The two discretizations agree outside a change set at distance at least $r$ from the boundary, $0<r\le1$. Include in that set all affected cells and adjacencies.

Then the crossing probabilities differ by at most
$$
                         C\delta^c/r
$$
for some $c>0$ depending only on the uniform constants. No geometric regularity is needed for the polygon beyond the cell description. We give the qualitative marked-domain consequence in §6.

## 1. The observable and its continuity

We adapt the mid-edge observable of [Khristoforov and Smirnov, §§1–4](https://arxiv.org/abs/2111.15612), in particular the pairing, local contour and separator arguments. Put $u_1=A,u_2=B,u_3=C$, $\omega=\exp(2\pi i/3)$. For any other dual mid-edge $z$ (or degree-two boundary point), choose uniformly a set of dual half-edges with odd degree exactly at $u_1,u_2,u_3,z$. Write $F(z)$ for the expected value of $\omega^j$ when $z$ is paired to $u_j$. All such parity classes have equal size by symmetric difference with paths. The parity class with no marks corresponds bijectively to fair colorings with yellow exterior, by taking interfaces. This follows also by assigning colors by parity of the number of crossed interfaces starting from outside.

When $z$ lies on a boundary arc between successive marks $u_i,u_j$, the value lies on the triangle side $[\omega^i,\omega^j]$. With $z=D$, the two possible pairings have probabilities equal to the crossing probability and its complement. Indeed taking alternating exterior colors gives the same bijection, and tracing the two interfaces distinguishes the opposite-side connections. This is the boundary identification in the cited paper. At any trivalent interior vertex with incident mid-edges $z_k$ in positive order we have $\sum_{k=1}^3\omega^k F(z_k)=0$. To see this, fix the half-edges away from that vertex, leaving the three inner halves undecided. The occupied outer halves number one or three by parity. If any two of the three fixed marks are already paired outside, the partner is the same for all three choices of disorder $z_k$. This includes the case of one occupied outer half. In the remaining case all three occupied outer halves lead to distinct fixed marks, and the partners run in cyclic order by planarity. Each choice gives exactly one completion, proving the relation. In particular for each interior equilateral primal triangle the sum of its positively oriented edge vectors weighted by $F$ at the corresponding dual mid-edges is zero.

Let $R_*$ be the infimum of diameters of connected curves in $\overline\Omega$ meeting all three arcs between successive marks. We will use the estimates
$$
 |F(x)-F(y)|\le C((s+\delta)/R_*)^\alpha . \tag{C1}
$$
This holds if $x,y$ are joined in $\overline\Omega$ by a curve of diameter $s$. It also holds if they lie in the closure of a common side of a simple crosscut of diameter $s$ and that side contains at most one marked point in its open boundary arc. The latter estimate also allows moving either endpoint along a boundary segment of diameter $O(\delta)$ starting on that side.

Here are details of the separator estimate, including why the mesh change causes no loss. We may assume $R_*>0$. The case $s+\delta\ge c_0 R_*$ is trivial for any fixed $c_0>0$. Otherwise let $S$ be the joining curve or the crosscut. At least one of the three arcs, say $J$ from $u_i$ to $u_j$, requires a connecting curve of diameter at least $R_*/4$ from $S$, since otherwise their union with $S$ would meet all three with diameter below $R_*$. In the crosscut case this remote arc does not intersect the chosen open boundary arc. Indeed each marked arc met by that open arc also meets a crosscut endpoint unless two marks occur within it.

For the first case form a connected dual subgraph $T$ of the edges of cells meeting $S$. For the crosscut case use the edges of cells meeting the closure of the chosen side, including any indicated endpoint adjustments. Both contain $x,y$. The remote arc and its endpoints are disjoint from $T$, and paths from them first reach $T$ within $O(\delta)$ of $S$ in the metric of least connecting diameter. Indeed a path entering the chosen side must hit the crosscut first. A path reaching a cell adjacent to that side from outside can be continued inside the cell to the side and thus passes within that diameter of the crosscut.

Move the defect from $x$ to $y$ by symmetric difference with a fixed path inside $T$. A change of partner requires both original marked strands to hit $T$, since any untouched pairing of two of the three boundary marks determines the remaining partner. Expose the strands from $u_i,u_j$ to their first hits of $T$, retaining the two prefixes. There is a path from $x$ to the third mark avoiding all prefix edges. If these defects were paired use their strand. Otherwise follow the portions of their strands to $T$ and join inside it. Select such an avoiding path deterministically from the prefixes. Taking symmetric difference with this path leaves just the defects $u_i,u_j$ and preserves the prefixes, hence is injective on the configurations considered. Indeed the prefixes are read off by following the two strands again to first entrance.

Finally toggle the boundary arc $J$. This gives an injective map to the unmarked parity class. The strand between $u_i,u_j$ had an edge at its first hit of $T$, remote from $J$. In the resulting even configuration its loop must use a toggled boundary edge, since the original open strand was simple and disjoint from the other loops. With fixed yellow exterior the blue cells along that loop give a free monochromatic connection from near $S$ to $J$. Trivalence ensures consecutive blue cells coincide or share an edge. The connection must have diameter at least $c R_*$ by the choice of $J$, and starts in a disc of radius $C(s+\delta)$. The assumed arm bound proves (C1). The argument uses only planarity, the cell diameters and the free arm bound.

## 2. Short crossings of the domain

Put
$$
 R=\delta^{\alpha^2/1000},\qquad q=\delta^{\alpha^2/100},
 \qquad t=\delta^{\alpha/10}.
$$
We can take $\delta$ small and $r\ge 100R$, since otherwise the claimed bound is trivial with $c=\alpha^3/1000$ after adjusting $C$.

If a curve of diameter at most $R$ in the closed domain joins any two opposite sides, couple the colors identically off the change set. When crossing outcomes differ, the complementary pair of sides has a monochromatic connection in one discretization that fails in the other, by planar duality. This path in the free cells must meet the change set. It also meets the short curve within $O(\delta)$ by planarity. One can perturb the short curve inside the polygon and terminate in the relative interiors of the sides at arbitrarily small extra diameter. A crossing using the shared cells alone would persist. Since the short curve is within $R$ of the boundary, one of the two systems thus has a free arm of probability at most $C(R/r)^\alpha$, giving the result.

Henceforth neither pair has such a curve. This implies $R_*\ge R$, since a curve meeting all three marked arcs meets two opposite sides of the quadrilateral. In particular the three marked points are separated by at least $R$ in the metric of least connecting diameter.

## 3. Holomorphic approximation in the interior

Write $\Omega_s=\{z\in\Omega:\operatorname{dist}(z,\partial\Omega)>s\}$. In the interior, define $f$ constant on each primal triangle, equal to one of the three corresponding observable values. For triangles at distance more than $C\delta$ from the boundary all needed mid-edges exist. We only use this extension and its convolutions there.

For any smooth test $\phi$ compactly supported farther than $C\delta$ from the boundary,
$$
 \left|\int f\,\bar\partial\phi\,dA\right|
 \le C(\delta/R)^\alpha(\|\phi\|_\infty+\|\nabla\phi\|_\infty).
 \tag{C2}
$$
Indeed use the contour formula on each triangle. On each edge subtract from the triangle value the corresponding mid-edge value, which cancels between neighbors. The difference is at most $C(\delta/R)^\alpha$ by (C1). On equilateral triangles we can further subtract a constant from $\phi$ separately on each triangle, because the weighted sum of edge vectors vanishes. This costs $C\delta^2(\delta/R)^\alpha\|\nabla\phi\|_\infty$ per triangle. The remaining triangles cost $C\delta(\delta/R)^\alpha\|\phi\|_\infty$ each, and number at most $C/\delta$.

Convolve with a smooth unit-mass kernel supported at radius $t$. On $\Omega_{2t}$ the resulting function has $\bar\partial$ bounded by $C(\delta/R)^\alpha t^{-3}$, by (C2). Subtract the Cauchy transform of that derivative restricted to $\Omega_{2t}$, using the fundamental solution $1/(\pi z)$ of $\bar\partial$. The correction is bounded by the same order, since the domain has bounded diameter. Thus there is a bounded holomorphic $g$ on $\Omega_{2t}$ differing from nearby observable values within distance $t$ by at most
$$
 E=C\big((t/R)^\alpha+(\delta/R)^\alpha t^{-3}\big)
 \le C\delta^{\alpha^2/13}. \tag{C3}
$$
This follows by (C1) inside the local disc. The estimate holds also for a boundary mid-edge reachable by a curve in the closed domain of diameter at most $10t$, by (C1) once more.

## 4. A common region of comparison

Write $g_1,g_2$ for the two approximations and $D_0=g_1-g_2$. At each point of $\partial\Omega_{3t}$ join to a closest boundary point by a segment of length $3t$ and move a further $O(\delta)$ along the boundary to a common unmarked mid-edge. By (C3), $D_0$ is within $C E$ of a line through zero parallel to a triangle side. All three of these lines have purely imaginary cubes. The maximum principle on each component gives
$$
 |\operatorname{Re}(D_0^3)|\le C E \quad\text{in }\Omega_{3t}.
$$
Consequently $|(D_0^3)'|\le C E/q$ in $\Omega_{q/2}$ by the interior gradient estimate for the real part. In any one path component of $\Omega_q$,
$$
 \operatorname{osc} D_0\le C(E/q^2)^{1/3}. \tag{C4}
$$
To see this, join points by a path there. A chain of squares of side $q/20$ following the path can be shortened by removing repetitions. At most $C/q^2$ squares occur and the whole chain lies in $\Omega_{q/2}$. The cubic varies by at most $C E/q^2$ along a connecting polygonal path of length $C/q$. If a continuous complex function has cube within $\epsilon$ of a fixed number along a path, its values lie in the union of three discs of radius $\epsilon^{1/3}$ around the cube roots, by factoring the difference of cubes. Each connected component of this union has diameter at most $6\epsilon^{1/3}$.

## 5. Reaching the relevant component from every boundary point

Map the unit disc conformally to $\Omega$ by $h$, normalized by sending the three cube roots of unity to $u_1,u_2,u_3$ in positive order. Write $d(z)$ for distance in the image plane to the polygon boundary. We recall two elementary facts for this normalization.

First, $d(h(0))\ge cR_*$. Each marked arc has harmonic measure $1/3$ at $h(0)$. A Brownian motion starting at distance $s$ from the boundary has probability at most $C(s/S)^{1/2}$ to move distance $S>s$ before exit, by the planar Beurling estimate applied to the connected complement. Taking $S$ a large constant times $s$ yields paths of diameter at most $2S$ from $h(0)$ to all three arcs, proving the bound.

Second, along any radius ending at $\zeta$, let $w$ be the first point whose image has depth $2q$. For small $\delta$ this point is outside the disc of radius $9/10$, by Koebe distortion on compact subdiscs and $q/R_*\to0$. There is a crosscut through $h(w)$, of diameter at most $C\sqrt q$, whose terminal side contains $h(\zeta)$ and at most one mark. We include the details because a long narrow fjord may separate the Euclidean boundary point from the comparison region.

Rotate so $\zeta=1$, put $v=1-w$, and consider $w_\pm=w\pm i v/8$. Join these to $w$ by segments. Their images stay within $C q$ of $h(w)$ by Koebe distortion and the conformal radius bounds. From $w_+$ a Brownian path has probability bounded below by an absolute positive constant to exit the disc in the angular interval $(v/8,v/4)$ while staying above the line $\operatorname{Im}z=v/16$ and within $3v$ of $w$ before exit. Indeed after scaling by $v$ it suffices to follow a fixed narrow tube from $i/8$ horizontally past the circle near height $3/16$, an event of positive probability by Brownian scaling and the Markov property. Use the reflected event from $w_-$. By conformal invariance and Beurling, the probability for either image path to travel distance $\sqrt q$ before exit is $O(q^{1/4})$. Hence in each half there exists a connecting curve with the indicated constraints and image diameter at most $C\sqrt q$. We may take simple curves by polygonal approximation up to an arbitrarily short final piece and erasing loops, using continuity of $h$ on the closed disc. Together with the segments, trimmed at intersections if necessary, these give the asserted crosscut. Its terminal boundary arc has angular width less than $v$, and the terminal side contains the disc of radius $v/1000$ about $w+v/100$. The latter disc maps to a set containing a disc of radius $c q$ about its image center, by Koebe. The segment up to $w+v/100$ stays at image depth at least $q$, by the local distortion estimate at $w$ and the definition of the first hitting point. On the last piece the displacement in the image is at most $5d(h(w))/100$, using the growth theorem on the disc of radius $v$ about $w$ and $v|h'(w)|\le4d(h(w))$.

For a common unmarked boundary mid-edge $y=h(\zeta)$ use the same crosscut in both discretizations. Choose observable mid-edges in the indicated terminal disc within $C\delta$ of its image center. Applying (C1), then (C3)–(C4) at that center in the component of $h(0)$, gives
$$
 \big|F_1(y)-F_2(y)-D_0(h(0))\big|
 \le C\big((\sqrt q/R)^\alpha+E+(E/q^2)^{1/3}\big).
$$
All three marked arcs contain unmarked mid-edges by the separation in §2. Their differences lie on three distinct lines through zero. Applying the estimate on two arcs forces $D_0(h(0))$ to be bounded by a constant times the same error. Evaluating at $D$ proves the comparison, since the right side is at most $C\delta^{\alpha^3/1000}$.

## 6. Qualitative Cardy convergence

The same local argument gives the qualitative Cardy formula for the indicated meshes under [Khristoforov and Smirnov, Assumption 2](https://arxiv.org/abs/2111.15612), including slit limits. Specifically, suppose the marked polygons stay bounded, every compact subset of the limiting simply connected domain is eventually inside them, the maps from the equilateral triangle normalized by the first three marks converge locally uniformly to the corresponding conformal map onto the limit, and the coordinate of the fourth mark in the triangle converges. Interpret boundary markings in the limit by prime ends.

The normalized disc maps $h_n$ also converge locally uniformly to the corresponding map $h$. Then $R_*$ is bounded below. Otherwise a curve of vanishing diameter touching all three arcs stays away from $h_n(0)$ by compact convergence. It separates one full marked boundary arc, except possibly its endpoints, from $h_n(0)$. Indeed choose one contact on each of the three arcs and connect them along the curve. The complementary boundary segment isolated from the center contains a complete marked arc, since the center can access only one gap between consecutive contacts and each gap touches at most two successive marked arcs. If contacts coincide at a mark use the same argument with the two distinct contacts, taking limiting contacts along the prescribed arcs. This would give vanishing harmonic measure by the small-target estimate below, contradicting $1/3$.

For clarity, the small-target bound just used follows already from planar Brownian motion stopped on leaving a fixed large disc. From a point bounded away from a disc of radius $s$, the probability to hit that small disc first is $O(1/\log(1/s))$ by the logarithmic harmonic function. Thus it applies without a uniform boundary regularity assumption.

By (C1) and (C2) every subsequence admits a further subsequence converging locally uniformly in the interior to a bounded holomorphic observable. One may use the approximations of §3 on each compact subset. In disc coordinates its radial boundary values lie on the appropriate triangle side almost everywhere. Indeed for fixed $\zeta$ off the three marks choose $w$ on its radius near $\zeta$. The depths $d_n(h_n(w))$ are comparable to $(1-|w|)|h'_n(w)|$ and the limsup tends to zero as $w\to\zeta$. The last assertion follows by the area bound on $h'$ squared on discs of radius $(1-|w|)/2$ around $w$. The short crosscut construction of §5 at $w$ applies with $2q$ replaced by this depth. It uses no first-hitting condition for the crosscut itself. Compare to a boundary mid-edge at $h_n(\zeta)$, moving along the boundary by $O(\delta)$ as needed. Equation (C1) and the interior estimate show that the distance to the side tends to zero in the successive limits. The same argument works for a moving $\zeta_n\to\zeta$ with $w_n=|w|\zeta_n$, and one may use the point $w_n+(1-|w|)\zeta_n/100$ on the terminal side for the interior comparison. At a marked limit point one may compare to either incident side via the terminal arc containing the mark, so the limiting value is the vertex.

Subtract the normalized conformal map from the disc to the triangle. The cube of this difference is bounded holomorphic with real part tending radially to zero almost everywhere, so its real part vanishes by the Poisson formula. The difference is constant, and the distinct side directions give zero. Applying the moving-point comparison at the fourth mark gives the stated crossing formula via the boundary identification of §1.
