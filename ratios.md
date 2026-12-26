# Forgetting the inner boundary

Work now on the regular triangular lattice of mesh one with independent fair site colors. Write $A(r,R)$ for the $j$ disjoint black arm event of [the tile comparison](tiles.md), and $P(r,R)$ for its probability. We always take $r\ge r_j$ large enough to have positive probability, with $j$ fixed. The following estimate does not need any comparison of different lattices. For $r\le t\le R/2$ and $R'\ge R$,
$$
 \left|\frac{P(r,R')}{P(r,R)}-\frac{P(t,R')}{P(t,R)}\right|
       \le C(t/R)^c . \tag{4}
$$
This is an absolute error uniform even over the length of the proposed extension.

## 1. Joining arms

A useful consequence of Menger's theorem is the following. Suppose an annular overlap contains $j$ site-disjoint black circuits surrounding zero. Suppose there are $j$ disjoint black paths from the inner terminal to beyond the overlap, and $j$ disjoint black paths from before the overlap to the outer terminal. Then the full $j$-arm event occurs. Indeed, after deleting any $j-1$ black sites some circuit survives intact. At least one path from each family survives and meets that circuit. Thus the deletion has failed to disconnect, proving the claim. It is enough to use the portions reaching the surviving circuit from the two ends. In particular these portions may come from different completions agreeing throughout the overlap, provided each portion is used only on the side where its colors agree. We use circuits strictly in the overlaps with a lattice buffer.

We use the usual critical site RSW estimates and Harris's inequality for increasing events. At a fixed ratio, the probability of $j$ disjoint black arms is bounded below by a positive constant, by requiring crossings in $j$ separate strips. Similarly one can require $j$ disjoint black circuits in any fixed-ratio annulus by using disjoint subannuli. All constants here may depend on the ratios and $j$.

One immediate estimate for later use is
$$
                 P(u,v)\ge c (u/v)^C\qquad (v\ge2u,\ u\ge r_j). \tag{5}
$$
Indeed use $O(1+\log(v/u))$ overlapping annuli of fixed ratios, with $j$ arms in each and $j$ disjoint black circuits in each overlap. One can start with annuli of ratio four at successive doublings of the inner radius, stopping once the outer radius is at least $v$. Intersect by Harris's inequality and use the deletion argument across all the overlaps.

## 2. A common annular law

Condition one sample on $A(r,R)$ and another on $A(t,R)$. We couple from the inside out. Consider any intermediate scale $s$ with $s/8>t$ and $16s<R$. We may have exposed arbitrary colors up to a radius below $s/8$ in each sample. Each separate history is assumed to have positive conditional probability. In the next step reveal first the colors in the common annulus
$$
                        Q=\{s\le |x|\le 2s\}.
$$
The conditional laws of these colors both dominate in the sense of measures one fixed positive subprobability law on assignments containing $j$ disjoint surrounding black circuits. Its mass is bounded below uniformly in the histories and the scale. This domination concerns **all assignments** in the indicated support.

To prove this consider one sample with inner radius $u=r$ or $u=t$, and take probabilities in the product law given its history before imposing $A(u,R)$. This arm event requires both
$$
                   L=A(u,s/2),\qquad H=A(4s,R).
$$
They use disjoint sites away from $Q$. Define an increasing event $W$ requiring

* $j$ disjoint black arms in the annulus from $s/4$ to $8s$,
* $j$ disjoint black circuits in each of the annuli of radii $(s/3,2s/5)$, $(s,2s)$ and $(5s,6s)$, all surrounding zero.

By §1, $L\cap W\cap H$ implies $A(u,R)$. All circuits can be required strictly inside the indicated annuli. The event $W$ uses no history sites and has probability bounded below by a constant by RSW and Harris's inequality.

Let $\nu$ be the product law on $Q$ and $g(\eta)=\Pr(W\mid Q=\eta)$ the product conditional probability. This function is independent of the history. Given $\eta$, the remaining sites are still independent before the arm conditioning. Hence Harris's inequality gives
$$
 \Pr(A(u,R)\mid Q=\eta)\ge \Pr(L)\Pr(H)g(\eta),
 \qquad
 \Pr(A(u,R))\le\Pr(L)\Pr(H),
$$
with the history fixed throughout. Bayes' formula proves domination of the same law $g\,d\nu$ in both samples. Its mass is $\Pr(W)$, and its support has the required circuits.

## 3. Coupling and extension

Use steps $s$ in geometric progression, for example starting at $16t$ and increasing by a factor $32$, while $16s<R$. At each step, couple the two conditional laws on $Q$ to take an identical value from their common subprobability with its mass as success probability. Complete the remaining gap of each history up to $Q$ using the conditional law given its own history and the sampled annulus. On failure move to the next scale. This uses fresh conditional laws of each sample at every step. The number of opportunities is at least $c_1\log(R/t)-C_1$, so failure throughout has probability at most $C(t/R)^c$.

On success the two histories through radius $2s$ have a common annulus with the required circuits. Both are extendible to $R$. For either history, a possible continuation outside $2s$ is admissible for the event to $R$ if and only if it is admissible with the other history. Indeed take any witness for the other history to $R$ and use its inner portions, together with the proposed continuation's witness from the outside. After any deletion of $j-1$ sites use the surviving common circuit as in §1. The inner portion up to the first meeting is inside radius $2s$, and the outer portion after the last meeting stays outside radius $s$. This is precisely where agreement on the entire annulus is useful.

Thus the remaining conditional laws are identical, being product laws restricted to the same set of continuations. Sample a common exterior, including all the previously unused sites at and beyond $R$. For the event of extension to $R'$ the same gluing works in both directions. The inner portion still needs only the witness to $R$, since that witness already traverses the common annulus. The two extension indicators therefore agree on coupling success. Their probabilities are the two ratios in (4), proving that estimate.
