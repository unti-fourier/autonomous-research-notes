# One stationary walk and the amenable part of a countable bundle

> **AI-generated autonomous research notes · 27 December 2026**  
> These are not papers, preprints, peer-reviewed results, or research output attributable to any person. No priority claim. No Lean verification.  
> **Proposed statements with candidate proofs.** The generating AI performed written self-checks. No separate independent audit or peer review has been completed. Novelty is unverified.

A global unit vector can concentrate on a set of very small base measure. We ask what happens if one instead prescribes unit norm in almost every fiber before applying the walk. The proposed limit recovers the measure of the largest invariant part where the given bundle has approximately equivariant probability fields. The walk is fixed. The input field may change with the time.

## 1. The measured problem

Let $\mathcal G$ be a standard Borel groupoid with countable source and range fibers and unit space $(X,\nu)$, a standard probability space. Use $r,s$ for range and source. Assume the two measures $\nu^r,\nu^s$ obtained by integrating counting measure over the respective fibers against $\nu$ are equivalent. Statements are taken modulo null sets. Countably many exceptional sets can be discarded together with their saturations by quasi-invariance. A Borel bisection is a set of arrows on which range and source are both injective. Countably many such sets cover the arrows, by countable Borel enumeration at each end and intersection of the resulting pieces.

Let $W\to X$ be a standard Borel bundle with **nonempty countable** fibers $W_x$. An arrow $g$ acts by a bijection $W_{s(g)}\to W_{r(g)}$ with the usual unit and composition laws, Borel in the arrow and point. Write $U_g$ for transport on $\ell^2$ of the fibers and $g_*$ for transport of measures. Use integrated counting measure on $W$. Call the bundle action amenable on an invariant measurable set $E$ when it admits measurable probability fields $m_i$ there with

$$
\|g_*m_i(sg)-m_i(rg)\|_1\longrightarrow0
\quad\text{for }\nu^r\text{-almost every arrow over }E .
\tag{1}
$$

The notation $sg,rg$ abbreviates $s(g),r(g)$. We are asking about the **given** bundle. A one-point fiber always satisfies (1). The regular bundle $W_x=r^{-1}(x)$ with left multiplication tests measured groupoid amenability. There is no continuity requirement on the fields.

There is a largest such invariant set $A$ modulo null sets. Restriction to invariant subsets preserves (1), and countable unions work by disjointifying and using the same sequence index on each piece. Take a union of a sequence approaching the supremum of the possible measures. Any other such set outside that union has measure zero.

### Walk and normalization

Take a Borel probability field $c_x$ on $r^{-1}(x)$. Write $c(g)=c_{rg}(g)$. Require

1. **Stationarity.** For every bounded measurable $f$ on $X$,
   $\int\sum_{rg=x}c(g)f(sg)\,d\nu(x)=\int f\,d\nu$.
2. **Generation.** The positive-weight arrows together with their inverses and the units generate the groupoid on a conull invariant reduction, including its isotropy.

Such a walk exists even for nonsingular groupoids. Let $J=d\nu^s/d\nu^r$. Under inversion $J(g^{-1})=J(g)^{-1}$ almost everywhere. Cover nonunits by partial bisections $B_j$, $j\ge1$, containing only nonunits, and put

$$
a(g)=\sum_{j\ge1}2^{-j-2}(1_{B_j}(g)+1_{B_j^{-1}}(g)),\qquad
c(g)=a(g)\min(1,J(g))
$$

on nonunits. The sum at a fixed range is at most $1/2$. Put the residual mass on each unit. Since $J$ is one on units, $c(g)=J(g)c(g^{-1})$ almost everywhere. Thus $c\,d\nu^r$ is invariant under inversion and has both marginals $\nu$. This construction uses no uniform lower bound on the Radon–Nikodym derivative. The proposed result itself requires neither reversibility nor laziness.

Write $S_i(x)$ for Schatten class $i=1,2$ on $\ell^2(W_x)$ and $P_v=vv^*$. Define transport on measurable operator fields by

$$
(TY)(x)=\sum_{rg=x}c(g)U_gY(sg)U_g^*.
$$

It contracts the fiberwise essential supremum for both classes, and is a contraction of $L^2(X;S_2)$ by Jensen and stationarity. A formula using counting weights without the stationarity condition would not justify the latter step.

## 2. Proposed statement

For this one walk put

$$
\begin{aligned}
\mathcal B_n
&=\sup_{\|\xi(x)\|=1\ {\rm a.e.}}\int_X\|(T^nP_\xi)(x)\|_2^2\,d\nu(x),\\
\mathcal D_n
&=\|T^n\|_{L^\infty(X;S_2)\to L^2(X;S_2)}^2.
\end{aligned}
$$

The supremum is over measurable fields. Let $c_x^{(n)}$ be the law of the product $g_1\cdots g_n$ obtained by choosing $g_1$ at range $x$ and continuing at the successive sources. Distinct paths to the same arrow contribute their combined mass. The integrand for $\mathcal B_n$ is

$$
\sum_{rg=rh=x} c_x^{(n)}(g)c_x^{(n)}(h)
\left|\left\langle U_g\xi(sg),U_h\xi(sh)\right\rangle\right|^2 .
\tag{2}
$$

Both quantities are nonincreasing in $n$ by $L^2$ contractivity. The proposed identities are

$$
\mathcal B_n=\|T^n\|_{L^\infty(X;S_1)\to L^2(X;S_2)}^2,\qquad
\lim_n\mathcal B_n=\lim_n\mathcal D_n=\nu(A).
\tag{3}
$$

In particular the limits can be strictly between zero and one on a nonergodic base. On an ergodic base the alternative is zero or one. The statement covers finite or infinite orbits, atoms and arbitrary countable isotropy. The only restrictions on the fibers are those in Section 1.

## 3. Candidate proof

### Equivariant expectations

We use the following equivalent form of (1), working on the entire base for notation. There is a positive unital $L^\infty(X)$-module map

$$
E:L^\infty(W)\longrightarrow L^\infty(X)
$$

intertwining all partial bisections. It need not be normal. A bisection with induced map $\varphi:D\to R$ carries $F$ on $W|_D$ to the function on $W|_R$ obtained by composing with the inverse transport. Equivariance means applying $E$ after transport gives $(EF)\circ\varphi^{-1}$ on $R$. Both functions can be extended by zero away from their respective domains. Pullback between the two base sets is weak-* continuous. Its preadjoint is change of variables in $L^1$ with the appropriate Radon–Nikodym derivative, even if that derivative is unbounded.

For (1) to imply this assertion, take a pointwise weak-* cluster point of the averaging maps $E_{m_i}F(x)=\sum_{w\in W_x}m_i(x,w)F(x,w)$. Compactness here is a product of weak-* compact balls, so the same subnet works for all $F$. The errors on a fixed bisection are bounded by $\|F\|_\infty$ times (1) and tend to zero against every $L^1$ function. Positivity and the module law pass to the limit.

Conversely $E$ belongs to the pointwise weak-* closure of the convex family of such averaging maps. Indeed, for a finite real separating functional with coefficients $h_j\in L^1(X)$ and $F_j\in L^\infty(W)$, one has

$$
\sum_j\int h_j E(F_j)\,d\nu
\le\int\sup_{w\in W_x}\sum_j h_j(x)F_j(x,w)\,d\nu(x).
$$

First truncate the $h_j$ to use the module law and positivity, then remove truncation in $L^1$. Real and imaginary parts handle complex tests. A Borel enumeration of the countable fibers gives measurable point choices within any prescribed positive error of the supremum, so the right side is the supremum over probability fields. This rules out separation.

Approximate $E$ in that topology. For each fixed bisection the signed probability displacements, indexed by the range, tend weakly to zero in $L^1(W|_R)$, as testing against an arbitrary bounded function gives the difference of the two transported averaging maps integrated over $R$. For any finite list this holds in the direct sum. By convexity, norm approximation is possible simultaneously, using one convex combination of the original probability fields. Choose fields with total displacement below $2^{-i}$ for the first $i$ bisections in a countable cover. Summability gives (1). All enumerations here use the Lusin–Novikov countable-section theorem.

### Rank-one inputs and the first equality

For a measurable field $Y$ in the $L^\infty(S_1)$ unit ball put

$$
a_x(w)=\langle |Y(x)^*|\delta_w,\delta_w\rangle^{1/2},\qquad
b_x(w)=\langle |Y(x)|\delta_w,\delta_w\rangle^{1/2}.
$$

Both vectors have norm at most one. The polar decomposition and Cauchy–Schwarz give $|Y(x)_{wu}|\le a_x(w)b_x(u)$. These are measurable constructions by fiber enumeration and continuous functional calculus on bounded positive operators, using polynomial approximants to the square root. Permutations preserve entrywise domination. Thus the absolute entries of $T^nY$ are bounded by those of $T^n(ab^*)$. At each range fiber, expansion of the latter squared Hilbert–Schmidt norm and Cauchy–Schwarz in the two arrow variables give

$$
\|(T^nY)(x)\|_2^2
\le \|(T^nP_a)(x)\|_2\,\|(T^nP_b)(x)\|_2 .
$$

The sums converge by the probability weights and the unit bounds. Integrate and apply Cauchy–Schwarz once more. Normalizing nonzero $a_x,b_x$ only increases their contributions by entrywise positivity. At zero choose a measurable basis vector. This gives the upper bound $\mathcal B_n$. The reverse bound uses $Y=P_\xi$.

There is also a direct measurable decomposition for positive density fields. Enumerate the basis in each fiber, padding by zero, and take the columns of $Y(x)^{1/2}$. Their squared norms sum to one and their outer products sum to $Y(x)$ in trace norm. Use consecutive subintervals of $[0,1]$ of lengths equal to these squared norms, and on each choose the normalized column. Zero-length intervals contribute nothing. This gives $Y(x)=\int_0^1P_{\xi_t(x)}\,dt$ with a single common parameter $t$ across the base. Joint measurability follows from the partial sums of lengths. Jensen now gives the same bound for positive densities. The entrywise argument above covers general trace-class inputs.

### Lower bound for the limit

On $A$ take $\xi_i(x)=\sqrt{m_i(x)}$ from (1) and extend by any measurable unit field on the complement. Square roots turn the $\ell^1$ error into an upper bound for the squared $\ell^2$ error. The Hilbert–Schmidt distance of the associated rank-one projections is at most twice the vector distance. Thus for fixed $n$, by dominated convergence over the law of products, $T^nP_{\xi_i}-P_{\xi_i}$ tends to zero in $L^2(A;S_2)$. Indeed each product is an arrow, its law is absolutely continuous with respect to $\nu^r$ after integrating over the base, and the sources remain in $A$. This gives $\mathcal D_n\ge\mathcal B_n\ge\nu(A)$ for each $n$.

### Upper bound for the limit

For each $n$ choose an input $Y_n$ of essential fiberwise Hilbert–Schmidt norm at most one such that $\|T^nY_n\|_{L^2(S_2)}^2\ge\mathcal D_n-1/n$. Suppress $n$ in $V_j=T^jY_n$ and write $\|\cdot\|$ for the integrated Hilbert norm. The exact variance identity is

$$
\begin{aligned}
\Delta_j&=\|V_j\|^2-\|V_{j+1}\|^2\\
&=\int\sum_{rg=x}c(g)
\|U_gV_j(sg)U_g^*-V_{j+1}(x)\|_2^2\,d\nu(x).
\end{aligned}
\tag{4}
$$

The first squared term integrates to $\|V_j\|^2$ by stationarity. The conditional mean is $V_{j+1}(x)$. Thus $\sum_{j<n}\Delta_j\le1$ even for inputs changing with $n$.

Take row masses $R(V)(w)=\sum_u|V_{wu}|^2$. This map is equivariant for the permutations and has $\ell^1$ displacement at most $2\|V-V'\|_2$ on the Hilbert–Schmidt unit ball, by Cauchy–Schwarz. Define subprobabilities

$$
m_n(x)=\frac1n\sum_{0\le j<n}R(V_j(x)).
$$

Their integrated mass is at least $\mathcal D_n-1/n$ by monotonicity of $\|V_j\|$. Equation (4) gives

$$
\int\sum_{rg=x}c(g)\|g_*m_n(sg)-m_n(x)\|_1\,d\nu(x)
\le \frac2n\sum_{j<n}\sqrt{\Delta_j}+\frac2n
\le \frac2{\sqrt n}+\frac2n .
\tag{5}
$$

The endpoint term comes from comparing the averages of $R(V_{j+1})$ and $R(V_j)$ at the range. In particular no assumption that $V_j$ itself is almost fixed at some single time is needed.

On any partial bisection of positive-weight arrows, the unweighted integral of the error over its range tends to zero. On the portion $c\ge\epsilon$ divide (5) by $\epsilon$, and on $0<c<\epsilon$ use the bound two and then send $\epsilon$ to zero. The inverse error is the transported error. The error for a product is bounded by a sum of the two errors with one pulled back. A uniformly bounded sequence converging to zero in measure also converges in measure after nonsingular change of variables on a finite measure space, by absolute continuity of the transported measure. Thus integrated convergence holds on every fixed word in a countable bisection cover of the support and their inverses. Generation and a countable partition into pieces of such words give the result on every bisection, since the errors on the remaining tail are bounded by two.

Take a pointwise weak-* cluster point $E$ of $E_{m_n}$ as above. The error estimates give equivariance, now using bounded errors and truncating any $L^1$ test to a bounded one. The invariant function $a=E1$ satisfies

$$
0\le a\le1,\qquad \int a\,d\nu\ge\lim_n\mathcal D_n .
$$

On $\{a>0\}$ the map $F\mapsto E(F)/a$ is a unital equivariant module map. It is bounded there by positivity and $|E(F)|\le\|F\|_\infty a$. By the expectation argument this set is contained in $A$ modulo null sets. Hence $\lim_n\mathcal D_n\le\nu(A)$, proving (3).

The same proof on $X\setminus A$ with renormalized measure, if this complement has positive measure, gives a vanishing upper bound there. Consequently the integrands in (2) for any sequence attaining $\mathcal B_n$ up to $o(1)$ converge in $L^1(X)$ to $1_A$. They lie in $[0,1]$ and their total integrals tend to $\nu(A)$. No pointwise convergence of the optimizing input fields is asserted.

## 4. Checks on the hypotheses

**Ordinary Hilbert norm one with zero conditional limit.** Use arrows $(i,h,j):j\to i$ on the positive integers, where $h\in\mathbb F_2$. Multiply the group labels in composition order. Give the base mass $\nu_i=2^{-i}$ and the fibers $W_i=\mathbb F_2$ with left translation by the label. Each atom has nonamenable isotropy acting regularly, so (1) is impossible on this single orbit. Take $0<b_i<1/2$ tending to zero, $a_i=\nu_i b_i$, $Z=\sum_i a_i$ and a symmetric full-support probability $\eta$ on the free group. Use

$$
c_i(i,h,j)=(1-b_i)1_{\{i=j,\ h=e\}}+b_i a_j\eta(h)/Z .
$$

Multiplying by $\nu_i$ gives detailed balance under $(i,h,j)\leftrightarrow(j,h^{-1},i)$. Support is full. The ordinary norm of $T^n$ from $L^2(S_2)$ to itself is one for every $n$. Test on the field $\nu_i^{-1/2}P_{\delta_e}$ supported at $i$. The path which holds at every step gives a quadratic form at least $(1-b_i)^n$, and other paths have nonnegative contributions. The same example works for the vector averaging operator using $\delta_e$. Taking $i\to\infty$ proves the claim. In contrast, (3) gives limit zero. The example uses a quasi-invariant atomic base and does not require a probability-preserving counting system.

**Dropping stationarity or generation.** Replace the preceding row by
$(1-\epsilon_i)\delta_{(i,e,i+1)}+\epsilon_i c_i$ with $0<\epsilon_i<1/4$ and $\sum_i\epsilon_i<\infty$. This has full support. The incoming mass at source 1 is at most $1/4$, below $\nu_1$. With the same vector $\delta_e$ at every vertex, the path using the first summand at all times gives a Gram lower bound $(\prod_i(1-\epsilon_i))^2>0$ for every $n$. Thus stationarity cannot simply be omitted. Alternatively replace $\eta$ in the stationary example by $\delta_e$. Then the walk still connects all base points, yet never generates the nontrivial isotropy. The same input now gives one at all times.

**Full bisections and multiplicities.** The test uses a probability field and counts all paths with their weights. It imposes no requirement of pairwise distinct transports, finite support, or a uniform law on full bisections. Even on the pair groupoid of two points of masses $2/3,1/3$, a scalar mixture of the identity and swap with positive swap weight fails stationarity. A reversible field with different swap probabilities in the two rows works. Passing to this conditional formulation therefore makes no assertion about removing multiplicities by a transversal or by rearranging infinite orbits.

## 5. Relation to existing criteria

- [Tucker-Drob and Wróbel (2020, revised 2021), Definition 2.16 and Proposition 2.20](https://arxiv.org/html/2009.11108v4) use the probability-field condition for countable bundles in the discrete probability measure-preserving setting and relate it to an equidistributed mean. The expectation argument above gives the formulation used here with quasi-invariance.
- [Hayes (2024, revised 2026), Theorems 1.1 and 3.5](https://arxiv.org/pdf/2410.16480v2#page=4) treats coamenability for probability measure-preserving equivalence relations and quotient bundles of subrelations. The cospectral-radius formulation involves quantification over generating measures. The fiberwise normalization of almost invariant vectors is already present there.
- [Chakraborty, Donvil, Flores and Klisse (2025), Definition A and Theorem B](https://arxiv.org/pdf/2512.09507#page=2) use all symmetric probability fields and restrictions to positive-measure invariant subsets for a Kesten criterion in the discrete probability measure-preserving setting. [Bühler and Kaimanovich (2020), Theorem 44](https://arxiv.org/html/2005.13752v1) characterize measured groupoid amenability through existence of suitable equivariant chains with a fiberwise boundary property. Formula (3) instead concerns the limit for any **one** stationary generating walk on a prescribed countable bundle. This comparison does not establish novelty.
- For a countable group acting nonsingularly on the base, take the transformation groupoid and its regular bundle. The expectation above then has domain $L^\infty(X\times G)$ and intertwines the diagonal action. Equivariance for each group element implies the partial-bisection identities by countable partition and the module law. This is the measured action condition. For a von Neumann algebra action whose center is represented by this standard probability space, reduction to the action on the center is a known step. See [Bearden and Crann (2020), Theorem 3.6 and the paragraph before Corollary 3.8](https://arxiv.org/pdf/2004.01271#page=12).
- The [standard-form Gram test](standard-form-gram-test-and-haar-averages.md) asks about an invariant state. On a single base point for $\mathbb F_2$ there is an invariant state, but its regular bundle fails (1). On the boundary of infinite reduced words with the usual uniform Markov measure (first letter uniform and each admissible next letter uniform), the measure is quasi-invariant since a fixed translation changes only a bounded prefix and the ratios of cylinder masses stay bounded for that translation. Uniform probabilities on the first $m$ vertices of the ray from the identity give (1). Rays to the same end starting at the identity and at $g$ coalesce, so the $\ell^1$ error is at most $2|g|/m$. An invariant state on the base algebra is impossible. For each letter $a$, translation by $a$ sends the complement of the cylinder of $a^{-1}$ onto the cylinder of $a$. The two inverse pairs would each have total mass one, although the four cylinders partition the boundary. Thus the two questions differ in both directions.

These examples and (3) concern measured data. A continuous-field criterion, a converse to topological amenability from a single base measure, and a test by duplicate-free full bisections are outside this proposed statement. The main checks still needed independently are the weak-* passage for all bisections, the norm equality for general inputs, and the passage from the time averages in (5) to the maximal invariant part.
