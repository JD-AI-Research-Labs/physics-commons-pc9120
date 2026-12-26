# From tile comparison to the amplitude

Use $P(r,R)$ of [the ratio estimate](ratios.md) on the lattice of mesh one. Radii can be real. In particular $P_N(t)=P(tN,N)$, with the grid centered at a lattice point. Constants may depend on $j$ and can change between estimates.

## 1. Fixed ratios

We prove existence along all real scales directly. For $0<t\le1/2$ and $N>0$, set
$$
      F_N(t)=\lim_{k\to\infty}P(t2^kN,2^kN).
$$
The limit exists by summability in [(T)](tiles.md). It is invariant under replacing $N$ by $2N$ by definition and by $3N$ by [(T')](tiles.md#5-tripling).

We need continuity in $\log N$. Changing either radius $a$ by $w\le\varepsilon_0 a$ in an annulus of ratio at least $3/2$, for $\varepsilon_0$ sufficiently small, changes the probability by at most
$$
                 C((1+w)/a)^{b_3-1}.
$$
Indeed in the longer radial range failure gives a separating circuit of white sites except for $j-1$ possible black defects. In the shorter range take a winning path avoiding those defects. On extending this path to the missing terminal it must meet the circuit on the extended piece. We may extend in the band of width $w+O(1)$ by moving radially to the required side. Some neighborhood of the changed circle therefore has two white arms with boundedly many defects along the circuit and a black arm reaching a distance comparable to $a$ toward the far terminal. This is the sector argument of [§2](tiles.md#2-what-a-change-forces) in a strip of width $w+O(1)$. Cover the circle by $O(a/(w+1))$ neighborhoods of radius $O(w+1)$, testing the arms from a sufficiently large multiple of that radius. The sector bound and a union bound give the estimate. The same proof covers strict versus non-strict inequalities at either circle.

Applying this twice for nearby scales and passing to the limit gives continuity of $F_N(t)$ in $\log N$. Its periods $\log 2$ and $\log 3$ generate a dense subgroup by unique factorization. Hence $F_N(t)$ is independent of $N$. Denote its value by $F(t)$. Compare the qualitative convergence in [Beffara and Nolin, §4, equation (4.1)](https://arxiv.org/pdf/0906.3570#page=18).

Summing [(T)](tiles.md) over $N,2N,4N,\ldots$ now gives the **quantitative** estimate
$$
                  |P(tN,N)-F(t)|\le C t^{-C}N^{-c}. \tag{6}
$$
This holds uniformly for $0<t\le1/2$ in the range of defined events. One may increase the constants where the bound is trivial. By [(5)](ratios.md#1-joining-arms), $F(t)\ge c t^C$.

## 2. Identifying the continuum ratio

For $y\ge1$ put $g_y(t)=F(t/y)/F(t)$. Apply [(4)](ratios.md) with inner radii $uR,tR$ and outer radii $R,yR$, then take $R\to\infty$. This gives
$$
 |g_y(u)-g_y(t)|\le C t^c\qquad (0<u\le t\le1/2).
$$
In particular there is a limit $G(y)$ as $t\downarrow0$, with error at most $Ct^c$. It is nonincreasing in $y$, equals one at $y=1$ and is multiplicative by
$g_{yz}(t)=g_y(t)g_z(t/y)$. Also $G(2)>0$. Otherwise $F(t/2)/F(t)\to0$ contradicts the power lower bound by iteration. We have $G(2)<1$ by requiring a blocking white circuit in the independent annulus between radii $1.2R$ and $1.8R$ upon extending from $R$ to $2R$. Hence $G(y)=y^{-\xi}$ for some $\xi>0$, by monotonicity and multiplicativity.

The continuum amplitude also exists. In fact for some $C_*>0$,
$$
                     F(t)=C_* t^\xi(1+O(t^c)). \tag{7}
$$
To see this, $\log(F(t)/t^\xi)$ changes by at most $C t^c$ when replacing $t$ by $t/y$ for $1\le y\le2$, by the uniform ratio estimate and positivity of $G(2)$. Sum the geometric error over halvings followed by any final factor between one and two. The logarithm has a finite limit with the stated error.

## 3. Returning to the lattice

For $1\le y\le2$ and $r\le tR$ with $t\le1/2$, (4) and (6) imply
$$
 \left|\frac{P(r,yR)}{P(r,R)}-y^{-\xi}\right|
                 \le C t^c+C t^{-C}R^{-c}. \tag{8}
$$
For the division in replacing $P(tR,yR)/P(tR,R)$ by $g_y(t)$, use $F(t)\ge c t^C$ and both lattice probabilities bounded above by $P(tR,R)$. This does not require the approximation error to be smaller than the denominator.

Take $t=\max(r/R,R^{-\nu})$ with $\nu>0$ sufficiently small. In the range $r_j\le r\le R/2$ the error in (8) is then at most $C(r/R)^u$ for some $u>0$ since $r_j\ge1$. For large $R/r$ this also bounds, up to a constant, the change in $\log(R^\xi P(r,R))$ under replacing $R$ by $yR$. Sum first over doublings and then over one last ratio between one and two. This yields a positive finite constant $C_j(r)$ and
$$
                 P(r,R)=C_j(r)R^{-\xi}(1+O((r/R)^u)).
                 \tag{9}
$$
The estimate is uniform as $R/r\to\infty$. In particular $\xi=\xi_j$ by the definition of the monochromatic exponent. Uniform control of **all** extension ratios in $[1,2]$ rules out a dependence of the constant on the fractional part of $\log_2 R$.

For an additional consequence, take $R=r^{1+\varepsilon}$ with $\varepsilon>0$ small enough that the error in (6), after division by $F(r/R)$, is $O(r^{-u'})$ for some $u'>0$. This is possible by the power lower bound on $F$. Combining (6), (7) and (9) gives
$$
                   C_j(r)=C_* r^{\xi_j}(1+O(r^{-u''}))
                   \qquad(r\to\infty)
$$
for some $u''>0$.

Changing the microscopic launch convention changes the constant in general. The coupling proof of (4) also applies to any fixed finite seed specification inside the first annulus, provided the event is still the existence of $j$ disjoint open paths from a fixed source set, extendible to every distance with positive probability. Condition first on any fixed finite assignment used there. The common annulus argument needs only independence and monotonicity in the unexposed sites and the deletion test for the $j$ paths. The subsequent calculations with fixed $r$ are unchanged. Finite mixtures over the assignment preserve (9), with zero contribution from assignments that cannot reach arbitrarily far. Fixed bounded outer-radius rounding changes the asymptotic only by the indicated power error after reducing $u$ if needed.

## 4. A single arm and square boxes

All steps above also apply to $j=1$. The cut in [the tile proof](tiles.md) then has no defects. The exponent is $5/48$ by [Lawler, Schramm and Werner, Theorem 1.1](https://arxiv.org/pdf/math/0108211#page=1), using the single-site seed version of §3. Hence
$$
               P(r,R)\asymp (r/R)^{5/48}\qquad (1\le r<R).
$$
Indeed for $r\ge r_1$ and large $R/r$ use (9) with $C_1(r)\asymp r^{5/48}$ from §3, using the finitely many distinct microscopic events for bounded $r$. For smaller $r$ use the same fixed-seed argument. For bounded $R/r$ use the trivial upper bound and the lower bound for a longer crossing at a sufficiently large fixed ratio.

The same two-sided estimate holds for an open arm between the boundaries of concentric lattice boxes of integer radii $1\le r<R$, counting both boundary layers as random. Take fixed constants $0<c<1<C$ so that circles of radii $cr$ and $CR$ lie strictly inside and outside the respective boxes with a lattice buffer for $r$ large. A path between those circles then crosses both box boundaries. Conversely a box crossing gives an arm from $Cr$ to $cR$ when these circles are ordered and well separated. For bounded ratios the upper bound is trivial. Bounded inner radii can also be handled by requiring the finitely many launch sites open at a constant cost by positive association, or bounding above from a larger fixed circle. This proves the mathematical bound asked in [PC-2245](https://openrsi.foundation/openrsi-physics/#commons/p/PC-2245). No formal verification for that separate task is claimed.
