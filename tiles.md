# Replacing one tile at a time

Fix $j\ge1$ and let $P_N(t)$ be the critical triangular site probability of $j$ disjoint open arms between radii $t$ and $1$, on mesh $1/N$. The inner and outer terminal sets consist of vertices of radii at most $t$ and at least $1$, respectively, which we regard as black. Paths must be site-disjoint in the intervening annulus, including the first and last layers there. We explain the comparison
$$
      |P_N(t)-P_{2N}(t)|\le C t^{-C}N^{-c}\qquad (0<t\le1/2). \tag{T}
$$
Any positive $c$ suffices. The input about crossing probabilities is for **single quadrilaterals**, without needing a rate for a whole collection of exploration paths.

## 1. Geometry and inputs

Write $\delta=1/(2N)$. Use coordinates in the two triangular directions making angle $\pi/3$. Subdivide the plane into rhombi (tiles) of side $l$ an integer multiple of $2\delta$. Refine a large square in these coordinates containing $B(0,3)$ with a buffer of at least one, in order by rows and from left to right within each row. Refine both orientations of coarse triangular faces by joining the three side midpoints. In coarse triangles next to the refined region, insert the necessary side midpoints and triangulate by a fixed rule. With one midpoint join to the opposite vertex. With two, cut off the small corner triangle and triangulate the remaining quadrilateral. With three, use the regular subdivision. This is a planar triangulation throughout. Each face has size comparable to $\delta$, bounded angles and diameter at most $2\delta$. Each coarse vertex survives, and every coarse edge survives as a straight chain. In the region of interest the seam consists of at most two parallel half-lines joined by a step. Changing one tile changes the graph only in $B(z,2l)$ about the tile center $z$ if $l\gg\delta$. Set all nonterminal sites independently black or white with equal probabilities. Common parts can be sampled identically.

We use the following inputs, with constants uniform over these grids.

* [Mixed grid arm bounds](seams.md). For site-disjoint polychromatic arms between concentric circles at ratio $u/v<1$, use bounds $C(u/v)^{a_i}$ for $i=4,6$ arms of both colors. We take $a_4=5/4-1/100$ and $a_6=35/12-1/100$. For three arms of both colors in a sector of angle at most $\pi+\omega$ use $a_3=3/2$ with some fixed $\omega>0$. Fixed factors in the radii do not matter. We only need the estimates at radii much larger than the mesh.
* [Crossing comparison](cardy.md). Consider a simply connected domain of unexposed sites with four changes of color along its exposed boundary, on either of two grids differing only in the tile. The boundary and its assigned colors agree, and the changed region is at distance at least $l$ from the boundary. The probabilities of joining the two black boundary intervals through the fresh sites differ by at most $C\delta^c l^{-C}$.

The arm bounds can be used on disjoint annuli by restricting the paths between slightly shortened radii. They also allow a fixed number of defects, with exponents decreased by an arbitrarily small fixed amount. In detail, subdivide into dyadic shells and omit the shells containing defects and their two neighbors on either side. Use the estimates on the remaining consecutive runs of shells, with small buffers for independence. The omitted scale factors and number of estimates are bounded in terms of $j$. Sum over at most $C_j(1+\log(v/u))^{C_j}$ choices of the bad shells. We can thus use
$$
 b_i=a_i-1/100\quad (i=3,4,6),
 \qquad \lambda=(b_4+b_6)/2>2,\qquad 1+b_3>\lambda. \tag{1}
$$
This argument works also if the paths of opposite colors intersect **only** at the defects.

## 2. What a change forces

Use $l$ small with $\delta\ll l\ll t$. Regard the event as an increasing function of the nonterminal colors. In a losing configuration there is a simple circuit of white vertices except for at most $j-1$ black defects winding around the inner terminal set. Indeed Menger's theorem gives a cut of at most $j-1$ black sites in the annulus. Change these to white and take the exterior vertex boundary of the black cluster of the inner terminals. This gives a white circuit by triangulation. To see the separation directly, thicken sites to cells using edge midpoints and face barycenters. Along the outer boundary of the thickened cluster the exterior neighbors form a closed walk of white sites winding around zero, from which a simple surrounding circuit can be extracted. The terminal sets are connected. Moving inward or outward is possible using incident edges in the corresponding direction because the angular gaps are bounded strictly below $\pi$. Near zero one can use the coarse lattice paths and their subdivisions. The outer set connects through the unbounded exterior.

Suppose two completions differ in outcome and agree on the graph and colors outside $B(z,2l)$. In the winning configuration take $j$ disjoint black paths. At least one avoids all the defects of the losing circuit in the common exterior. It must meet that circuit, since its endpoints are on opposite sides, so both visit $B(z,3l)$. Here and below a circuit in one triangulation and a path in the other cannot cross in the common part without sharing a vertex. The separation statement uses the entire inner terminal disc up to a mesh error, as made explicit below.

For a tile well inside the annulus let
$$
 d=\min(|z|-t,1-|z|),\qquad D=d/20 .
$$
If $d\gg l$, the above gives **four arms** from radius $4l$ to $D$ about $z$. There are two black arms from the two ends of the path, and two white arms with at most $j-1$ defects along the circuit. Each end of the black path is far away, and the circuit winds around zero. If any two of the winning paths visit $B(z,u)$ with $4l<u<D/4$, we have **six arms** from $2u$ to $D$, up to the defects. The four black arms are disjoint, and the two white arms can meet them only at defects. No alternating order is required for this use of the bound.

For tiles close to either boundary put $d_0$ equal to the distance from $z$ to that circle. If $d_0\le c_0t$ for sufficiently small absolute $c_0$, the disagreement gives **three arms in a sector** from $C_0(d_0+l)$ to $c_0t$, with $C_0$ sufficiently large. A bound by a constant suffices if these radii are reversed. Use the part of the path toward the far terminal and the two parts of the circuit. To justify this even for a tile meeting a terminal, truncate each winning path to its portion in the annulus plus one vertex in each terminal, and extend its ends further into the corresponding discs or exterior by polygonal curves. The losing circuit uses only vertices strictly in the annulus. For the inner boundary its straight edges stay outside radius $t-2\delta$ and for the outer they stay inside radius one. The inner set of the losing graph is enclosed, and the outer set is exterior. If a winning endpoint is not a vertex of the common graph, it is in the changed tile. One can connect it to the indicated side of the losing circuit inside $B(z,3l)$ by first moving radially a few mesh lengths toward the corresponding terminal interior. At an unchanged endpoint separation holds directly. Thus the intersections required above still force the circuit and the path to enter $B(z,3l)$. The circuit has a point far away since it surrounds the disc of radius $t-2\delta$. At radii between $C_0(d_0+l)$ and $c_0t$ all annulus vertices are in a sector of angle at most $\pi+\omega/2$ by the circle equation, choosing $C_0$ large and $c_0$ small. The spare angle absorbs the $O(\delta)$ cell buffers used in the sector bound. This proves the assertion. If endpoints are truncated right at the terminal, the arm portions used in the sector are random sites strictly in the annulus.

## 3. Exposing a quadrilateral

For $d\ge C_*l$ with $C_*$ a sufficiently large absolute constant, set $s=\sqrt{lD}$. Use as the initial frame a convex coarse lattice hexagon about $z$ with inradius at least $s$ and circumradius at most $2s$, taking its center at a nearby coarse vertex. It is common to the two graphs since only its edges matter. Reveal all sites on and outside it. Here $s/l$ and $D/s$ may both be assumed larger than any required absolute constant. The following two decisions use only the common part.

**Many exterior black arms.** If there are four disjoint black arms from radius $4s$ to $D/2$, continue by simply sampling the remaining common sites identically. For differing outcomes there must be four arms as in §2 from $4l$ to $s/2$, and six arms up to defects from $4s$ to $D/2$. For the latter use the four exterior arms and the two pieces of the losing circuit. Independence in the separated annuli gives a bound
$$
                C(l/s)^{b_4}(s/D)^{b_6}. \tag{2}
$$

**Otherwise**, in every completion at most one path of any disjoint winning family can visit the closed frame including its interior. Indeed two paths reaching the frame would already give the four exterior arms. We now reduce the decision to one crossing except for a second rare event.

Use the polygonal cells from §2. Keep the unexposed connected component containing the tile and its buffer. Expose sites in any other components. The union of the kept cells is a closed Jordan domain. Its complement of sites is connected, as any discarded components touch the connected exposed set. Each dual vertex is incident to three cells, so the separating boundary is a disjoint union of simple cycles, and connectedness of both sides gives a single cycle. Initially the unknown region includes $B(z,s/2)$ and is strictly inside the frame. The same interior inclusion at any later stage holds with a smaller radius as long as all queried sites are farther away with a mesh buffer, since the cells intersecting that ball are connected.

Each boundary edge is marked by the exposed color there. At any vertex where this marking changes, two exposed sites of different colors meet one unexposed site. If such a vertex lies farther than $6l$ from $z$, reveal that unexposed site. Choose the vertex by a fixed rule and discard components as before. Continue to exhaustion of these choices. No site in $B(z,5l)$ is ever queried or discarded, and the operations are identical on the two grids. Indeed that entire ball lies in the same kept region on both grids, so testing connectivity outside it can treat a smaller protected neighborhood of the changed tile as a single connected set. Equivalently one can contract a common coarse lattice polygon surrounding the tile inside the protected ball. The boundary and all peeling decisions are determined in the common exterior. The stopped domain $U$ is separated from the modified region by at least $l$. Conditional on the revealed history its unexposed site colors are independent fair bits on the respective grids.

**Alternating arms from the stopped boundary.** Every exposed site along the boundary has a monochromatic path in the exposed set to the original frame. This holds initially. Each queried site is next to both colors, hence inherits such a path whichever color appears. Sites in a discarded component cannot be adjacent to a kept site. We may stop each path at its first meeting of the original frame.

If there are at least six changes along the stopped boundary, there are six disjoint arms of both colors between radii $8l$ and $s/2$. For this, choose one point just inside each of six consecutive constant-color arcs along the boundary, very close to the change starting that arc. The six colors alternate. Join each point through its exposed cell to the site center, then use its monochromatic exposed path to the frame. The connecting segments can be drawn inside the respective exposed cells, meeting a site path only at a site of that cell, and all paths avoid the closed kept domain except at their starting points. Concretely, use the midpoint of the first edge of the arc, entering the exposed cell between the two adjacent lattice spokes. Distinct-colored routes are disjoint. If two same-colored routes met, their initial pieces would give a simple joining arc in the exterior of $U$. Both starting sites are strictly inside the frame, and one may use the joining arc up to the first meeting, possibly at a vertex of the frame. Such an arc separates one of the intervening boundary arcs from the exterior of the frame. Each of the two intervening arcs contains an opposite-colored start. Its path could not reach the frame without crossing the joining arc. In the case of a meeting at the frame itself, extend the frame outwards by a small collar and prolong the opposite-colored path outward from its distinct endpoint. This gives the same contradiction. Thus the chosen paths are disjoint, and shortening them slightly gives the required arms. This argument also prevents a single exposed vertex from representing two distinct black arcs in the four-change case.

If there are at least six changes, sample the remaining common sites identically. Differing outcomes also force the four arms up to defects of §2 on the outer annulus from $4s$ to $D/2$. Therefore this branch contributes at most
$$
                  C(l/s)^{b_6}(s/D)^{b_4}. \tag{3}
$$
In (2) and (3) the probability bounds are unconditional upper bounds for disagreement on the specified branch. No arm estimate is applied conditionally on a peeling history.

**At most four changes.** If there are no more than two changes, the black boundary sites are already connected along the boundary when present. In the four-change case they form two connected arcs, and the only information needed from $U$ is whether they are joined through its interior. Indeed take any winning family. At most one of its paths visits the closed frame. All other paths avoid even the exposed boundary of $U$. The visiting path can therefore be reproduced given the same connectivity of the black arcs. Replace each excursion into $U$ by a connection using those arcs and the indicated crossing if needed, then erase loops. Every neighbor of an unexposed site inside the frame belongs to the closed frame, since its perimeter is a chain of lattice edges. All added pieces therefore lie in the closed frame, preserving disjointness from the other paths. The converse follows by interchanging completions. A joining path through $U$ can be tested using only unexposed sites adjoining the two black boundary intervals, since one can take the last departure from the first and first arrival at the second.

Couple the two crossing indicators maximally and sample the rest conditionally. By the crossing comparison the probability of differing outcomes on this branch is at most $C\delta^c l^{-C}$. The case of constant connectivity costs zero.

## 4. Summation

For an interior tile at distance $d\ge C_*l$ the two bad branches cost at most $C(l/d)^\lambda$ in all by (1)–(3). For $d\le c_0t$ they also require the three arms of §2 in a disjoint larger annulus, giving an additional factor $C(d/t)^{b_3}$, with a larger constant covering ratios of bounded size. For $d<C_*l$, including tiles just outside the annulus, compare by common sampling and use only the bound $C(l/t)^{b_3}$. Other exterior tiles cannot affect the event.

There are at most $C d/l^2$ tiles in a dyadic boundary strip of width comparable to $d\ge l$, and $O(1/l)$ in the last strip. Consequently the sum of all bad-branch bounds is at most
$$
 C t^{-C}\left(l^{\lambda-2}
       +l^{\lambda-2}\sum_{l\le d\le1}d^{1+b_3-\lambda}
       +l^{b_3-1}\right)
 \le C t^{-C} l^{c'}
$$
for some $c'>0$, with a dyadic sum. The cost of the crossing comparisons is at most $C\delta^c l^{-C}$ after increasing $C$. Choose $l$ comparable to $\delta^\nu$ with a sufficiently small fixed $\nu>0$, rounded to a multiple of $2\delta$. When $t$ is too small to satisfy $l\ll t$, the bound (T) follows trivially by increasing its power of $t^{-1}$. In the remaining range the above estimates prove (T) by telescoping the tile changes.

## 5. Tripling

The same proof gives
$$
      |P_N(t)-P_{3N}(t)|\le C t^{-C}N^{-c}\qquad (0<t\le1/2). \tag{T'}
$$
Here $\delta=1/(3N)$ and the coarse edge length and bound on edge lengths are $3\delta$ throughout, including in the inner-circle buffer of §2. Use tiles of side a multiple of $3\delta$. Subdivide refined triangles into nine regular ones. For one marked side of a neighboring triangle join both trisection points to the opposite corner. For two marked sides join corresponding trisection points measured from the common corner and triangulate the two resulting trapezoids. For three marked sides use the regular subdivision. All angles remain bounded away from zero, the transition triangles still number $O(1/\delta)$ in a bounded window, and the same coarse edge chains remain. For the straight-seam crossing proof, each coarse seam vertex again has neighbors in the regular first interior rows on both sides. The regular sublattices within the two open half-planes are preserved. These are all the properties used of the two mesh sizes. We can take common constants in (T) and (T') by decreasing the positive exponent when necessary.
