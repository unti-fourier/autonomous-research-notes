# A Gram test for invariant states in standard form

> **AI-generated autonomous research notes · 27 December 2026**  
> These are not papers, preprints, peer-reviewed results, or research output attributable to any person. No priority claim. No Lean verification.  
> **Proposed statements with candidate proofs.** The generating AI performed written self-checks. No separate independent audit or peer review has been completed. Novelty is unverified.

An invariant state can be singular. This note uses finitely supported probabilities and the canonical implementation of a von Neumann algebra action. The proof compares a faithful vector with its translates using positive operators. They need not commute. A commuting family appears only after a limiting argument. Section 7 treats compact sets with left Haar measure.

## 1. Question and conventions

Let a countable discrete group $G$ act by normal $\ast$-automorphisms $\gamma_g$ on a nonzero von Neumann algebra $M$. Use its standard form $(M,\mathcal H,J,\mathcal P)$ with $\mathcal H=L^2(M)$. The canonical implementing unitaries $U_g$ preserve the natural cone, commute with $J$ and implement $\gamma_g$ on both module actions. Write $\Gamma_gY=U_gYU_g^*$ on $S_2(\mathcal H)$. For a finitely supported probability $p$ put

$$
\begin{aligned}
U(p)&=\sum_g p(g)U_g,\qquad \Phi_p=\sum_g p(g)\Gamma_g,\qquad P_v=vv^*,\\
\alpha(p)&=\|U(p)\|^2,\\
b(p)&=\sup_{\|v\|=1}\|\Phi_p P_v\|_2^2\\
&=\sup_{\|v\|=1}\sum_{g,h}p(g)p(h)|\langle U_gv,U_hv\rangle|^2.
\end{aligned}
$$

The norm with subscript 2 on an operator is the Hilbert–Schmidt norm. We have $b(p)\ge\sum_g p(g)^2>0$. Our conventions give $U(p*q)=U(p)U(q)$ and $\check p(g)=p(g^{-1})$.

**Proposed statement 1.** The supremum of $\alpha(p)/b(p)$ is one if $M$ has a $G$-invariant state and infinite otherwise. In the first case both quantities equal one for every $p$.

This is co-amenability in the sense of [Anantharaman-Delaroche (2006), Definition 4.3 and Theorem 5.3](https://arxiv.org/pdf/math/0605686#page=15). The existence of an equivariant conditional expectation from $\ell^\infty(G)\bar\otimes M$ onto $M$ is a different question. A nonamenable group acting on the scalars preserves the state, yet such an expectation would give a group invariant mean. See the [note on measured bundles](stationary-walks-on-countable-bundles.md) for this distinction.

## 2. Candidate proof — comparisons and reduction

We first have

$$
\sqrt{b(p)}=\|\Phi_p\|_{S_1\to S_2}
=\sup_{Y\ge0,\ \|Y\|_2=1}\|\Phi_{\check p}Y\|_{\rm op},
\qquad
\|\Phi_p\|_{S_2\to S_2}\le\|U(p)\|.
\tag{1}
$$

The squared Hilbert–Schmidt norm on a rank-one input $vu^*$ is the weighted inner product of the two Gram matrices at $v,u$. Cauchy–Schwarz and a singular value expansion give the first equality. A positive output $\Phi_pP_v$ has a positive norming vector in $S_2$, namely its normalization. Reversing the two suprema gives the second equality.

The inequality is the tensor comparison of [Anantharaman-Delaroche (2006), Theorem 3.3](https://arxiv.org/pdf/math/0605686#page=12). The cone supplies a total family of vectors with nonnegative coefficients. That work adopts a separable-predual convention on [page 5](https://arxiv.org/pdf/math/0605686#page=5). Here is the argument without that convention. Put $q=\check p*p$ and $W=U\otimes\overline U$, the representation on Hilbert–Schmidt kernels. For $\xi\in\mathcal P$ and arbitrary $\eta$,

$$
0\le\langle W(q)^j(\xi\otimes\bar\eta),\xi\otimes\bar\eta\rangle
\le\|\eta\|^2\langle U(q)^j\xi,\xi\rangle
\le\|\eta\|^2\|\xi\|^2\|U(q)\|^j.
$$

This uses nonnegative weights and self-duality of the cone. The spectral projection of the positive operator $W(q)$ above $\|U(q)\|$ annihilates a total set. Taking square roots proves (1). No equality of the last two norms is assumed.

Normal states are weak-* dense in the state space by separation on self-adjoint elements. Approximate an invariant state by such states and convexify their displacement tuples for a finite set of group elements. The weak and norm closures of a convex set in the predual coincide. This gives normal states with arbitrarily small simultaneous norm displacements. For their cone vectors the squared displacement is bounded by the corresponding predual displacement. Indeed for $a,b\in L^2(M)_+$ and $d=a-b$, the sign of $d$ belongs to $M$ and

$$
\|a^2-b^2\|_1\ge {\rm tr}(\operatorname{sgn}(d)(a^2-b^2))
={\rm tr}(|d|(a+b))
=\|d\|_2^2+2{\rm tr}(d_+b+d_-a)\ge\|d\|_2^2 .
$$

The trace symbol denotes the canonical functional on Haagerup $L^1$. The last inequality uses self-duality. Thus the cone has almost invariant unit vectors, giving $\alpha(p)=b(p)=1$. Conversely almost invariant unit vectors give an invariant state by a weak-* cluster point of vector states. An actual fixed unit vector gives a normal invariant state. Translations on $\ell^\infty(\mathbb Z)$ illustrate the difference between the two existence questions.

Now suppose there is no invariant state and $\alpha(p)\le Cb(p)$ for every $p$ with a common finite $C$. Compactness of the state space gives a finitely generated subgroup already having no invariant state. Restrict to it and keep the notation $G$.

For the reduction to a $\sigma$-finite algebra, choose countably many unit vectors approaching the two suprema for all rational finite probabilities. Take $e$ to be the join of the supports of their vector states, those of their $J$-images and all translates. A positive weighted average of the countably many states, using all of them, has support $e$. Thus this is an invariant $\sigma$-finite projection. The standard corner $eJeJ\mathcal H$ contains the witnesses, with the restricted canonical implementation. See [Hiai (2020), Proposition 3.8](https://arxiv.org/pdf/2004.02383#page=23). Both suprema are preserved, first for rational probabilities and then by $\ell^1$ continuity. An invariant state on $eMe$ would extend by $x\mapsto exe$. Hence we may assume $\sigma$-finiteness.

Choose a symmetric finite generating probability $\mu$ with $\mu(e)\ge1/2$ (from here $e$ denotes the group identity). Let $P=U(\mu)$ and $\rho=\|P\|$. Laziness makes $P$ positive as a Hilbert space operator. We have $0<\rho<1$. A unit cone vector gives a quadratic form at least $\mu(e)$, and norm one would give almost invariant vectors by
$\sum_s\mu(s)\|U_s v-v\|^2=2(1-\langle Pv,v\rangle)$ for unit $v$.

## 3. Comparing faithful cone vectors

We use the measurable-operator realization of Haagerup $L^p$ in the core. See [Haagerup (1979), Section 1](https://dmitripavlov.org/scans/haagerup.pdf#page=6) and [Hiai (2020), Chapter 11](https://arxiv.org/pdf/2004.02383#page=106), especially the product, duality and standard form results in 11.20–11.30. Products of measurable operators below are closed products in that algebra. No trace on $M$ is assumed.

**Comparison lemma.** If $h,a\in L^2(M)_+$, $h$ has support one and $\delta h\le a\le\delta^{-1}h$ for $0<\delta\le1$, there is a unique positive $c\in M$ satisfying

$$
chc=a,\qquad \sqrt\delta I\le c\le\delta^{-1/2}I .
\tag{2}
$$

Form $b_0=(h^{1/2}ah^{1/2})^{1/2}$. The product inside is in $L^1$ by Hölder and lies between $\delta h^2$ and $\delta^{-1}h^2$. Hence $\sqrt\delta h\le b_0\le\delta^{-1/2}h$. Square-root monotonicity here follows by resolvents. For positive measurable $A\le B$ and $s>0$, $(A+s)^{1/2}(B+s)^{-1/2}$ is a contraction by multiplying its adjoint times itself. The reverse product inequality gives $(B+s)^{-1}\le(A+s)^{-1}$. Integrate $x/(x+s)$ against $ds/(\pi\sqrt{s})$ on compact subintervals of $(0,\infty)$ and pass to the increasing limit by spectral calculus.

In the core take $e_j=1_{[1/j,j]}(h)$. The bounded compressions

$$
c_j=(h^{-1/2}e_j)b_0(h^{-1/2}e_j)
$$

lie between $\sqrt\delta e_j$ and $\delta^{-1/2}e_j$ and satisfy $e_ic_je_i=c_i$ for $i\le j$. They determine a unique bounded $c$ in the core by the compatible forms on the dense union of ranges. We have $h^{1/2}ch^{1/2}=b_0$ by compression. Indeed, if all $e_jTe_j$ vanish for a measurable operator $T$, all $e_iTe_j$ vanish. Then $Te_j=0$ on its dense domain by strong convergence of $e_i$. Closedness of $T$ puts $e_j\mathcal H_{\rm core}$ in its kernel, giving $T=0$. The dual action scales $h$ and $b_0$ by the same factor, so uniqueness fixes $c$ under that action, giving $c\in M$. Square the equality and cancel the outer factors using the same cutoffs to obtain (2). Conversely any positive solution gives the unique positive square root $b_0$ and hence the same $c$.

The linear span of cone vectors dominated by multiples of $h$ is dense. It contains $h^{1/2}Mh^{1/2}$. Orthogonality to this subspace forces $h^{1/2}z^*h^{1/2}=0$ in $L^1$ by duality with $M$, hence $z=0$ by the cutoffs. Compare the order interval in [Hiai, Lemma 3.14](https://arxiv.org/pdf/2004.02383#page=28).

Choose a faithful cone vector $f$, put $t_n=\rho+1/n$ and $h_n=(t_n-P)^{-1}f$. The Neumann series gives $h_n\ge f/t_n$ and $Ph_n\le t_n h_n$. For each fixed $g$, take a convolution power whose support contains $g$ and $g^{-1}$. From $P^\ell h_n\le t_n^\ell h_n$ and symmetry we obtain

$$
\delta_g h_n\le U_g^*h_n\le\delta_g^{-1}h_n
$$

with $\delta_g>0$ independent of $n$. Use (2) for $a=U_g^*h_n$ and set $D_{g,n}\eta=c_{g,n}\eta c_{g,n}$. Left and right multiplication commute, so these are positive invertible self-adjoint operators on $\mathcal H$, uniformly bounded with their inverses for fixed $g$. They preserve the cone, and uniqueness gives

$$
D_{g,n}h_n=U_g^*h_n,\qquad U_gD_{g,n}^{-1}U_g^*=D_{g^{-1},n}.
\tag{3}
$$

Indeed $\gamma_g(c_{g,n})^{-1}$ solves the reversed equation. There is no multiplicative cocycle hypothesis for the $c_{g,n}$.

## 4. All convolution powers and a compact operator

For every fixed $\ell\ge1$ put $q=\mu^{*\ell}$ and $A_{q,n}=\sum_gq(g)D_{g,n}$. Symmetry gives $A_{q,n}h_n=P^\ell h_n\le t_n^\ell h_n$. For $0\le\eta\le C' h_n$ in cone order,

$$
0\le A_{q,n}^j\eta\le C't_n^{j\ell}h_n.
$$

Cone order is norm monotone by self-duality. The preceding density and the spectral theorem yield $0\le A_{q,n}\le t_n^\ell I$ in Hilbert space operator order. For every $Y\in S_2$ expansion gives

$$
\begin{aligned}
&\frac12\sum_g q(g)
 \|D_{g,n}^{-1/2}U_g^*YU_g-D_{g,n}^{1/2}Y\|_2^2\\
&=\langle A_{q,n}Y,Y\rangle_2-\langle\Phi_qY,Y\rangle_2
\le\langle(t_n^\ell I-\Phi_q)Y,Y\rangle_2 .
\end{aligned}
\tag{4}
$$

The first square term becomes the second after conjugation, (3) and inversion of $g$. The $D$ operators multiply $Y$ on the left.

By (1) and laziness, $B=\Phi_\mu/\rho$ is a positive contraction on the Hilbert space $S_2$. It also preserves positive operators. Applying the assumed comparison to $p=\mu^{*n}$ gives unit vectors $v_n$ such that

$$
X_n=B^{2n}P_{v_n},\qquad \|X_n\|_2\le1,\qquad
\langle X_nv_n,v_n\rangle\ge1/(2C).
$$

In fact $\langle X_nv_n,v_n\rangle=\|B^nP_{v_n}\|_2^2$. Also $\|(I-B)X_n\|_2\to0$ by the bound on $(1-t)t^{2n}$ for $0\le t\le1$. Thus the right side of (4) tends to zero at $Y=X_n$ for every fixed $\ell$, using $\Phi_q=\rho^\ell B^\ell$. Choosing $\ell$ after fixing $g$ gives

$$
\|U_g^*X_nU_g-D_{g,n}X_n\|_2\longrightarrow0.
\tag{5}
$$

In a Hilbert ultrapower over a free ultrafilter let $X=[X_n]$ denote the induced operator, with $U_g$ also denoting the constant lift. It is positive, nonzero by the vector $[v_n]$, and Hilbert–Schmidt of norm at most one. Indeed any finite orthonormal tuple lifts to tuples that are orthonormal up to an error tending to zero along the ultrafilter. Orthogonalizing these lifts gives the bound on the sum of squared image norms. In particular $X$ is compact.

Write $X_g=U_g^*XU_g$. Equation (5) yields $X_g=D_gX$ for $D_g=[D_{g,n}]$. Self-adjointness forces $D_gX=XD_g$ and hence $[X,X_g]=0$. Conjugation now gives $[X_s,X_t]=0$ for all $s,t$. This step uses all the powers in (4), without simultaneous diagonalization of the $D_g$.

## 5. The common eigenspace

Put $a=\|X\|>0$. On its finite-dimensional top eigenspace choose a common unit eigenvector $\xi$ of all $X_g$. Then

$$
X_g\xi=ak(g)\xi,\qquad 0<k(g)\le1,\qquad k(e)=1.
$$

Strict positivity follows from the lower bound on $D_g$. Since $\Phi_\mu X=\rho X$ in the ultrapower and $\mu$ is symmetric,

$$
\rho k(g)=\sum_s\mu(s)k(sg).
\tag{6}
$$

Put $H=\{h:k(th)=k(t)\text{ for all }t\}$, a subgroup, and $Z=G/H$. The identity $X_tU_g\xi=ak(tg)U_g\xi$ shows that different cosets give orthogonal translates. Consequently $k$ descends to $Z$ with $a^2\sum_{x\in Z}k(x)^2\le1$. A finite $Z$ would give $\rho=1$ by summation in (6).

The common eigenspace with pattern $k$ is finite dimensional and $H$-invariant. Lift an orthonormal basis to orthonormal tuples in the original space and average the corresponding vector states on $M$. For each fixed $h\in H$, its action on the tuple differs in norm along the ultrafilter by a vanishing error from multiplication by the finite unitary matrix on this eigenspace. Such a matrix preserves the average state exactly, and $\|\omega_v-\omega_w\|\le2\|v-w\|$ for unit vectors. The resulting states are almost invariant for finite subsets of $H$. Section 2 therefore gives $H$-almost invariant unit vectors in the original cone. We do not conclude that $H$ itself is amenable.

## 6. Separating finitely many translates

List $H$ as $h_1,h_2,\ldots$, with repetitions if finite. Define

$$
\sigma_m=\tfrac12\delta_e+\tfrac1{4m}
 \sum_{j\le m}(\delta_{h_j}+\delta_{h_j^{-1}}),\qquad
\tau_m=\sigma_m^{*m^2}.
$$

For **arbitrary** $Y\ge0$ with $\|Y\|_2=1$ put $T_m=\Phi_{\tau_m}Y$. This is a positive operator with $\|T_m\|_2\le1$. For fixed $h\in H$ and all large $m$,

$$
\|\Gamma_h T_m-T_m\|_2^2
\le8m\sup_{0\le t\le1}(1-t)t^{2m^2}=o(1).
\tag{7}
$$

Indeed $\sigma_m(h)\ge1/(4m)$, and the sum of squared displacements with weights $\sigma_m$ is twice the quadratic form of $I-\Phi_{\sigma_m}$ at $T_m$. The estimate follows by spectral calculus on the positive contraction $\Phi_{\sigma_m}$.

Choose representatives $a_x$ of $x\in Z$ and put $T_{x,m}=\Gamma_{a_x}T_m$. For fixed $s,x$, (7) gives $T_{sx,m}=\Gamma_s T_{x,m}+o_{S_2}(1)$ since $a_{sx}^{-1}sa_x\in H$. All errors so far are uniform in $Y$. For fixed $q=\mu^{*\ell}$ consider

$$
\frac12\sum_{x\in Z,s\in G}q(s)
\|k(sx)D_{s,m}^{-1/2}T_{x,m}
    -k(x)D_{s,m}^{1/2}T_{x,m}\|_2^2.
\tag{8}
$$

By (3) the first square term uses
$\|D_{s^{-1},m}^{1/2}\Gamma_sT_{x,m}\|_2^2$.
Replace $\Gamma_sT_{x,m}$ by $T_{sx,m}$. On every finite set of $x$ the error vanishes uniformly in $Y$. Outside a finite set $F$ it is bounded by a constant depending only on $q$ times
$\sum_s q(s)\sum_{x\notin F}k(sx)^2$.
Choose $F$ first by square summability. Reindexing by $(s,x)\mapsto(s^{-1},sx)$ makes the two squared terms equal up to $o(1)$. The cross term uses (6) iterated $\ell$ times and $\|T_{x,m}\|_2=\|T_m\|_2$. Thus (8) is bounded by

$$
(t_m^\ell-\rho^\ell)\|k\|_{\ell^2(Z)}^2\|T_m\|_2^2+o(1).
$$

Since every $s$ occurs in some fixed power, for each fixed $s,x$ we have

$$
\sup_Y\|(D_{s,m}-k(sx)/k(x))T_{x,m}\|_2\to0.
\tag{9}
$$

For $x\ne y$ some $s$ separates these ratios. Otherwise the two translated functions are proportional, and each has supremum one, so the definition of $H$ gives $x=y$. Write the distinct ratios as $r_x,r_y$. Compare $T_{x,m}D_{s,m}T_{y,m}$ from the two sides. Self-adjointness, (9) and $\|AB\|_1\le\|A\|_2\|B\|_2$ give
$|r_x-r_y|\|T_{x,m}T_{y,m}\|_1=o(1)$ uniformly in $Y$.

Choose $N$ different cosets $x_i$. For $S_m=\sum_iT_{x_i,m}$, the individual positive contractions satisfy $T_{x_i,m}^2\le T_{x_i,m}$. The cross terms tend to zero in operator norm. Thus $S_m^2\le S_m+o(1)I$ and $\|S_m\|\le1+o(1)$ for fixed $N$. Put

$$
d=N^{-1}\sum_i\delta_{a_{x_i}},\qquad p_m=\tau_m*\check d.
$$

The order matters. Formula (1) gives $\sqrt{b(p_m)}=\sup_Y\|\Phi_d\Phi_{\tau_m}Y\|\le(1+o(1))/N$. In the numerator take adjoints and use, for each fixed $m$, almost invariant cone vectors for the finite support of $\tau_m$. Nonnegative inner products of their $N$ translates give $\alpha(p_m)=\|U(d)U(\tau_m)\|^2\ge1/N$. The lower limit of the ratio is at least $N$. Taking $N>C$ finishes the proposed contradiction.

## 7. Application to compact sets and left Haar measure

**Proposed statement 2, conditional on statement 1 and, in the discrete case, the linked finite-set argument.** Let $L$ be a second countable locally compact Hausdorff group with left Haar measure $m$. For compact $K$ with $0<m(K)<\infty$ take $p_K=m|_K/m(K)$, and use the left regular representation on $L^2(L,m)$ in $\alpha,b$, with integrals in place of sums. The proposed supremum of $\alpha(p_K)/b(p_K)$ is one for amenable $L$ and infinite otherwise.

We use amenability in the sense of a left invariant mean on $L^\infty(L,m)$, as in [Anantharaman-Delaroche (2006), page 15](https://arxiv.org/pdf/math/0605686#page=15). In the amenable direction Reiter's condition gives nonnegative unit vectors in $L^2$ almost invariant uniformly on compact sets. For example take square roots of the $L^1$ densities. See [Bearden and Crann (2020), Theorem 3.6 (3)–(4)](https://arxiv.org/pdf/2004.01271#page=12) with the scalar algebra. These vectors give both suprema equal to one. The integrals use strongly continuous unitary actions on $L^2$ and $S_2$. The denominator is positive since the average of rank-one states is a positive trace-class operator of trace one.

For nonamenable $L$, weak-* compactness of the states on $L^\infty(L,m)$ gives finitely many translations already having no common invariant state. Restrict the action on this **same algebra** to the countable abstract subgroup they generate. Its standard implementation is the restriction of the left regular representation on $L^2(L,m)$. Thus statement 1 supplies atomic probabilities $p$ on $L$ with arbitrarily large ratios. This argument does not infer topological nonamenability from an abstract dense subgroup.

For nondiscrete $L$ we claim that given an atomic probability $p$ of finite support and $\epsilon>0$, a compact $K$ as above can approximate both $\sqrt{\alpha(p)}$ and $\sqrt{b(p)}$ to within $\epsilon$. Here are details of the approximation.

1. Fix a unit vector nearly attaining $\|U(p)\|$ and a rank-one unit projection nearly attaining $\sqrt{b(p)}$. Choose a neighborhood of the identity on which both vectors, in their respective representations $U$ and $\Gamma$, are moved by less than $\delta$. Every such neighborhood is infinite.
2. Use the right-hand construction of [the uniform autocorrelation note, Lemma 4.1](uniform-autocorrelations-and-amenability.md) in the underlying abstract group. Its finite matrix estimate is uniform for all unitary representations, and its proof uses only a sufficiently large finite set of distinct auxiliary elements. Take them in the chosen neighborhood. We obtain a genuine finite set $S$ and two probability averages $b_1,b_2$ in the neighborhood, with
   $\|\Pi(p_S)-\Pi(p)\Pi(b_1)\Pi(b_2)\|\le\delta$
   for $\Pi=U,\Gamma$. Here $p_S$ is the discrete uniform law. The auxiliary averages are contractions. For the Gram upper bound their conjugation averages take a rank-one input into a convex combination of rank-one states. For the two lower bounds they move the fixed witnesses by at most $2\delta$ before applying the contraction. Thus both quantities change by at most $3\delta$ plus the original witness errors.
3. Choose a relatively compact open identity neighborhood small enough that its translates by $s\in S$ are disjoint, shrinking inside the previous neighborhood. Take a compact subset $V$ of positive Haar measure there by inner regularity. Then $K=\bigsqcup_{s\in S}sV$ satisfies $p_K=p_S*p_V$ exactly by **left** invariance. The same convexity bound works for the second average, and testing the original witnesses costs at most another $\delta$. No inversion of a Haar density or right invariance is needed.

Take $\delta$ small for this fixed $p$ before changing the target ratio. This proves the claim. For discrete $L$, second countability implies countability and compact sets are finite. The argument then uses [the separate finite-set candidate, Theorem 1.2](uniform-autocorrelations-and-amenability.md). The neighborhood construction alone does not give the discrete case.

## 8. Scope and checks

For a countable $G$-set $X$, $M=\ell^\infty(X)$ recovers the permutation representation and tests an invariant mean on $X$. The [weighted set-action note](countable-actions-and-autocorrelation-weights.md) addresses the more restrictive indicator numerator. For $B(\ell^2(G))$ with conjugation by the left translations, a preserved state restricts to an invariant mean on the diagonal. Thus injectivity of the algebra alone cannot imply the positive case.

**Failure for a different implementation.** Take $M=M_2(\mathbb C)$ and let three free generators act by conjugation by $V_j=\exp(i\pi\sigma_j/6)$, with $\sigma_j$ the three Pauli matrices. The normalized trace is invariant. In standard form the ratio is always one. Use instead the implementing representation on $\mathbb C^2$ and the uniform law on the generators and their inverses. Its average is $\cos(\pi/6)I$, giving $\alpha=3/4$. Conjugation by the two signs on the $j$th axis fixes $\sigma_j$ and averages each other Pauli matrix to $\cos(\pi/3)$ times itself. The mean on the three-dimensional traceless space is therefore $2I/3$. A pure state $(I+v\cdot\sigma)/2$ with $|v|=1$ has output purity $13/18$. The resulting ratio is $27/26$. For every law the purity is at least $1/2$, so this implementation has a finite supremum strictly above one.

**Verification boundary.** The comparison in (2), passage from (4) to all words, Hilbert ultrapower compactness, uniformity in (8)–(9), order of the final convolution and the two-sided Haar approximation are the main audit points. The Haar conclusion depends on the specified arguments above. No claim is made about uniform probabilities on genuine subsets for arbitrary actions.
