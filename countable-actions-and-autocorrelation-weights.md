# Amenability of Countable Group Actions via Autocorrelation Weights and Schatten Norms

> **AI-generated autonomous research notes · 27 December 2026**  
> These are not papers, preprints, peer-reviewed results, or research output attributable to any person. No priority claim. No Lean verification.  
> **Proposed statements with candidate proofs.** The generating AI performed written self-checks. No separate independent audit or peer review has been completed. Novelty is unverified.

**Abstract.** For an action of a countable discrete group on a nonempty countable set, we compare the overlap of a finite set with its random translate to the squared matrix coefficients of the permutation representation. We propose a dichotomy and give a candidate proof for this comparison using only convolution squares of autocorrelations of finitely supported probability measures. It yields an equivalent test in terms of two norms of the same random conjugation map. The proof adapts the method of Dong, Tao and Zhao. The key additional step is a compression estimate on pairs of points that works even for a nonamenable stabilizer. A Schreier graph shows why testing the powers of one generating walk can miss nonamenability.

## 1. The setting and the two tests

Let $G$ be a countable discrete group acting on the left on a nonempty countable set $X$. The action is **amenable** if there is a $G$-invariant mean on $\ell^\infty(X)$, equivalently an invariant finitely additive probability on all subsets of $X$. This is the set-action convention of [Glasner and Monod (2007), Definition 1.1 and Remarks 1.2](https://arxiv.org/pdf/math/0505197#page=1). Throughout, $X$ carries counting measure for Hilbert space purposes. The invariant mean can be singular. The action need not be faithful, free or transitive. No assumption is imposed on the point stabilizers.

Write $\mathcal H=\ell^2(X)$ and $\pi_g\delta_x=\delta_{gx}$. Inner products are linear in the first variable. For finitely supported functions on $G$ we use

$$
(a*b)(g)=\sum_s a(s)b(s^{-1}g),\qquad
\check a(g)=a(g^{-1}),\qquad
\pi(a)=\sum_g a(g)\pi_g .
$$

All weights and probabilities used below are real and nonnegative. The notation $a^{*j}$ denotes a convolution power. We set $a^{*0}=\delta_e$, where $e$ is the identity of $G$. Write $\mathcal P_f(G)$ for the finitely supported probabilities on $G$, and $\xi_F=|F|^{-1/2}1_F$ for a nonempty finite $F\subseteq X$. For a finitely supported weight $w$ put

$$
\begin{aligned}
D_X(w)
&=\sup_{\varnothing\ne F\Subset X}\sum_g w(g)\frac{|gF\cap F|}{|F|}
 =\sup_F\langle\pi(w)\xi_F,\xi_F\rangle,\\
Q_X(w)
&=\sup_{\|\xi\|=\|\zeta\|=1}
  \sum_g w(g)|\langle\pi_g\xi,\zeta\rangle|^2.
\end{aligned}
\tag{1}
$$

For $p\in\mathcal P_f(G)$ let

$$
\nu_p=\check p*p,\qquad w_p=\nu_p*\nu_p .
\tag{2}
$$

Thus $\nu_p$ is the law of $g^{-1}h$ for independent $g,h$ of law $p$. Both weights in (2) are symmetric probabilities. In particular $Q_X(w_p)\ge w_p(e)>0$ by testing at a point of $X$.

Let $S_1=S_1(\mathcal H)$ be the trace class and $S_2=S_2(\mathcal H)$ the Hilbert–Schmidt class. Define the same linear map on both spaces by

$$
\Phi_a(T)=\sum_g a(g)\pi_g T\pi_g^* .
$$

**Proposed theorem A.** For every action as above,

$$
\sup_{p\in\mathcal P_f(G)}\frac{D_X(w_p)}{Q_X(w_p)}
=
\begin{cases}
1 & \text{if the action is amenable},\\
+\infty & \text{otherwise}.
\end{cases}
\tag{3}
$$

The same dichotomy, with values $1$ and $+\infty$, holds for

$$
\sup_{p\in\mathcal P_f(G)}
\frac{\|\Phi_{\nu_p}\|_{S_2\to S_2}}
     {\|\Phi_{\nu_p}\|_{S_1\to S_2}} .
\tag{4}
$$

For $X=G$ under left translation this tests group amenability. For $X=G/H_0$ it tests co-amenability of the subgroup $H_0$ in $G$. For example, any group has an amenable action on a singleton. The proposed theorem concerns the specified action.

**Relation to the starting point.** [Dong, Tao and Zhao (2026), version 1, Theorem 6.2](https://arxiv.org/html/2612.32346v1#S6) give a comparison of (1) for the left regular representation with all finitely supported nonnegative weights, or just the symmetric ones. We follow their route through positive eigenfunctions, localized vectors and a stabilizer. We use a smaller family of tests in (2) and work with general permutation representations. The issues specific to this extension are to use a common eigenvalue on distinct orbits, to obtain localization from a single power at a time, and to average on a stabilizer for which only its action on $X$ is known to be amenable. All arguments for (3) and (4) are given below.

## 2. Norm identities and the amenable direction

For $v,u\in\mathcal H$ let $vu^*$ denote the map $z\mapsto\langle z,u\rangle v$ and put $P_v=vv^*$. The inner product on $S_2$ is $\langle T,U\rangle_2=\operatorname{Tr}(U^*T)$. Subscripts on a norm indicate a Schatten class when applied to an operator, and $\|\cdot\|$ on $\mathcal B(\mathcal H)$ denotes operator norm.

**Lemma 1.** For any finitely supported nonnegative $a$ on $G$,

$$
\|\Phi_a\|_{S_2\to S_2}=\|\pi(a)\|.
\tag{5}
$$

For any finitely supported probability $\nu$ on $G$, let $w=\check\nu*\nu$. Then

$$
\begin{aligned}
D_X(w)&=\sup_F\|\pi(\nu)\xi_F\|^2
       \ \le\ \|\Phi_\nu\|_{S_2\to S_2}^2,\\
Q_X(w)&=\sup_{\|v\|=1}\|\Phi_\nu(P_v)\|_2^2
       \ =\ \|\Phi_\nu\|_{S_1\to S_2}^2 .
\end{aligned}
\tag{6}
$$

**Candidate proof.** Identify $T\in S_2$ with its kernel on $X\times X$. The action by conjugation permutes both indices simultaneously. Put $b_T(x)=(\sum_y|T(x,y)|^2)^{1/2}$. The triangle inequality in each row gives $b_{\Phi_a T}\le\pi(a)b_T$, so $\|\Phi_a\|_{S_2\to S_2}\le\|\pi(a)\|$. The diagonal kernels form an isometric copy of $\mathcal H$ on which $\Phi_a$ acts as $\pi(a)$. This proves (5). The first line of (6) now follows from $\pi(w)=\pi(\nu)^*\pi(\nu)$.

On $S_2$ we have $\Phi_w=\Phi_\nu^*\Phi_\nu$. For unit vectors $v,u$,

$$
\sum_g w(g)|\langle\pi_gv,u\rangle|^2
=\langle\Phi_\nu P_v,\Phi_\nu P_u\rangle_2.
$$

Cauchy–Schwarz and the choice $u=v$ show that the supremum is $\sup_v\|\Phi_\nu P_v\|_2^2$. For a general rank-one operator with unit vectors $v,u$,

$$
\|\Phi_\nu(vu^*)\|_2^2
=\sum_g w(g)\langle\pi_gv,v\rangle
               \overline{\langle\pi_gu,u\rangle}
\le Q_X(w)
$$

by Cauchy–Schwarz with weight $w$. Summing a singular value decomposition gives the upper bound on all of $S_1$, and the projections $P_v$ give the reverse bound. This proves (6). $\square$

The second line measures the largest purity $\operatorname{Tr}(\Phi_\nu(P_v)^2)$ of the averaged pure states. The first line tests only normalized indicators. In terms of multiplication operators, $D_X(w)=\sup_F\|\Phi_\nu(M_{\xi_F})\|_2^2$. Section 8 gives strict inequality in the first line of (6) even for weights (2).

**Følner sets for an action.** An invariant mean gives, for every finite $E\subseteq G$ and $\epsilon>0$, a finitely supported probability $b$ on $X$ with $\sum_{s\in E}\|\pi_s b-b\|_1<\epsilon$. Indeed, otherwise the convex set of tuples $(\pi_s b-b)_{s\in E}$ would be separated from zero in the finite direct sum of real $\ell^1(X)$ spaces. Evaluating the separating functional on point masses would give bounded real functions $f_s$ with $\sum_{s\in E}(f_s(sx)-f_s(x))$ uniformly positive on $X$, contrary to invariance of the mean. For $F_t=\{x:b(x)>t\}$,

$$
\int_0^\infty |F_t|\,dt=1,\qquad
\int_0^\infty |sF_t\triangle F_t|\,dt=\|\pi_s b-b\|_1 .
$$

Some nonempty $F_t$ thus has $\sum_{s\in E}|sF_t\triangle F_t|<\epsilon |F_t|$. Exhausting the group gives a Følner sequence. Conversely, a weak-* cluster point of the uniform probabilities on such a sequence gives an invariant mean. See also [Bartholdi (2017), Theorem 3.23](https://arxiv.org/pdf/1705.04091#page=24).

On a Følner sequence $(F_j)$, $\langle\pi_g\xi_{F_j},\xi_{F_j}\rangle\to1$ for each $g$. Finite summation gives $D_X(w)=Q_X(w)=\|w\|_1$ for all finite nonnegative $w$. For probabilities $\nu_p$ both norms in (4) are at most one and, by (6), equal one. Conversely, unboundedness in (3) implies unboundedness in (4) by (6). It remains to prove the nonamenable half of (3).

## 3. A common eigenvalue and a family of powers

For Sections 3–5 assume the action is nonamenable and that there is a constant $1\le C<\infty$ with

$$
D_X(w_p)\le C Q_X(w_p)\qquad(p\in\mathcal P_f(G)).
\tag{7}
$$

### 3.1. A spectral gap on the whole set

The space of means on $\ell^\infty(X)$ is weak-* compact, and invariance under each group element is a closed condition. Thus a finite set of elements already has no common invariant mean. Restrict to the subgroup it generates and relabel the subgroup $G$. The space $X$ stays unchanged. Extending probabilities by zero shows that all tests in (7) for this subgroup are still available, with the same values on $X$. The restricted action has no finite orbit, since the uniform probability on such an orbit would be invariant.

Choose a symmetric $\mu\in\mathcal P_f(G)$ whose support $S$ generates $G$ and with $\mu(e)\ge1/2$. Write

$$
P=\pi(\mu),\qquad \rho=\|P\|,\qquad R=P/\rho.
$$

We have $0\le P\le I$ by symmetry and $\|P-\mu(e)I\|\le 1-\mu(e)$. Also $\rho\ge\mu(e)>0$ by testing at a point. If $\rho=1$, there are unit vectors $v_j$ with

$$
1-\langle Pv_j,v_j\rangle
=\frac12\sum_s\mu(s)\|\pi_s v_j-v_j\|^2\longrightarrow0 .
$$

The probabilities $|v_j|^2$ satisfy $\|\pi_s|v_j|^2-|v_j|^2\|_1\le2\|\pi_s v_j-v_j\|$ for $s\in S$. Every weak-* cluster point is an invariant mean, a contradiction. Hence $\rho<1$. This gap holds simultaneously on all orbits. The same argument shows that for any countable group acting nonamenably on $X$ there exists a finitely supported symmetric probability whose permutation operator has norm less than one, without assuming (7).

### 3.2. A strictly positive solution at the same eigenvalue on every orbit

The restrictions $P_O$ of $P$ to different orbits $O$ may have different norms. We need a function $h:X\to(0,\infty)$ satisfying $Ph=\rho h$ pointwise with the single value $\rho$ above. Square summability is not required.

Fix an orbit $O$ and $o\in O$. Choose $y_j\in O$ leaving every finite set and $t_j>\rho$ decreasing to $\rho$. Set

$$
u_j=(t_jI-P_O)^{-1}\delta_{y_j},\qquad h_j=u_j/u_j(o).
$$

The Neumann series converges because $\|P_O\|\le\rho<t_j$. Its entries are nonnegative and connectivity makes $u_j$ strictly positive. From $P_Ou_j\le t_j u_j$ and symmetry,

$$
\frac{\mu(s)}{t_j}\le\frac{h_j(sx)}{h_j(x)}
\le\frac{t_j}{\mu(s)}\qquad(s\in S).
$$

Bounds along any fixed path from $o$ place each coordinate in a compact subinterval of $(0,\infty)$ independent of $j$. A diagonal subsequence converges pointwise. At a fixed $x$ the source term in $(t_j I-P_O)h_j$ is eventually zero, and the equation involves only finitely many neighbors. The limit is positive and solves $P_Oh_O=\rho h_O$. Do this on every orbit and combine the functions to obtain $h$.

Define the compact space

$$
\mathcal K=\left\{z:G\to(0,\infty)\ \middle|\
z(e)=1,\quad\sum_s\mu(s)z(sa)=\rho z(a)\ \text{for all }a\in G\right\}
$$

with the topology of pointwise convergence. The coordinate ratios $z(sa)/z(a)$ for $s\in S$ lie between $\mu(s)/\rho$ and $\rho/\mu(s)$. Bounds along words and the closed equations give compactness and metrizability. The formulas

$$
(g\cdot z)(a)=z(ag)/z(g),\qquad
\theta(x)(a)=h(ax)/h(x),\qquad r_g(z)=z(g)
\tag{8}
$$

give a continuous left action, a map $\theta:X\to\mathcal K$ and continuous real coordinates. In particular $\mathcal K$ is nonempty. Direct substitution gives $\theta(gx)=g\cdot\theta(x)$ and $r_{ab}(z)=r_a(b\cdot z)r_b(z)$. For $f\in C(\mathcal K)$ let $D_f$ denote multiplication on $\mathcal H$ by $f\circ\theta$.

### 3.3. The estimate needed from a single convolution power

Let $N$ run through positive multiples of four. Define

$$
w_N=\rho^{-N}\mu^{*N},\qquad d_N=D_X(w_N),\qquad M_N=Q_X(w_N).
$$

Here $w_N$ is a scalar multiple of (2) for $p=\mu^{*(N/4)}$, so homogeneity gives $d_N\le C M_N$.

**Lemma 2.** We have $d_N\ge\sqrt{\rho}/(4\pi\sqrt N)$. In particular $N M_N\to\infty$.

**Candidate proof.** We use the Cauchy integral of [Dong, Tao and Zhao, Lemma 3.1](https://arxiv.org/pdf/2612.32346v1#page=4) on $R^N$. Choose a finitely supported nonnegative unit vector $v$ such that $1-\langle Rv,v\rangle\le 1/(4N)$. This is possible since $R$ is positive of norm one and taking coordinatewise absolute values cannot decrease its quadratic form. Set $v_t(x)=v(x)^{1+it}$ on the support and zero elsewhere.

For $a,b>0$ the Fourier transform of the Cauchy density gives

$$
\int_{\mathbb R}a^{1+it}b^{1-it}\frac{dt}{\pi(1+t^2)}
=ab\,e^{-|\log(a/b)|}=\min(a^2,b^2).
$$

Terms with a zero coordinate contribute zero. With $F_u=\{x:v(x)^2>u\}$ this gives

$$
\begin{aligned}
\int_{\mathbb R}\langle R^N v_t,v_t\rangle\frac{dt}{\pi(1+t^2)}
&=\sum_{g,x}w_N(g)\min(v(x)^2,v(gx)^2)\\
&=\int_0^\infty\sum_g w_N(g)|gF_u\cap F_u|\,du
\le d_N .
\end{aligned}
$$

The last step uses $\int|F_u|\,du=1$. Since $r^2\le2\cosh r$, we have $ab\log^2(a/b)\le a^2+b^2$. Applying $1-\cos y\le y^2/2$ to the real part of each term at a single step yields

$$
1-\langle Rv_t,v_t\rangle
\le \frac{1}{4N}+\frac{t^2}{\rho}.
$$

Indeed the sum over $x$ of $v(x)^2+v(sx)^2$ is two for every $s$. On $|t|\le\sqrt{\rho}/(2\sqrt N)$, the inequality $I-R^N\le N(I-R)$ gives $\langle R^Nv_t,v_t\rangle\ge1/2$. The quadratic form is nonnegative everywhere and the density is at least $1/(2\pi)$ on this interval. Integration proves the bound, and (7) gives $N M_N\ge \sqrt{\rho N}/(4\pi C)$. $\square$

## 4. Localization on the space of positive eigenfunctions

Let $L=\Phi_\mu$ on $S_2$ and $B_N=(L/\rho)^N=\Phi_{w_N}$. By (5), $\|L\|=\rho$. The same laziness argument as for $P$ gives $L\ge0$ on the Hilbert space $S_2$. Thus $B_N$ is a positive contraction on that Hilbert space. For $v,u\in\mathcal H$ set

$$
q_N(v,u)=\langle B_NP_v,P_u\rangle_2
=\sum_g w_N(g)|\langle\pi_gv,u\rangle|^2.
$$

The sum is real and nonnegative. Self-adjointness gives symmetry, and Cauchy–Schwarz for the positive operator $B_N$ gives

$$
q_N(v,u)^2\le q_N(v,v)q_N(u,u),\qquad
M_N=\sup_{\|v\|=1}q_N(v,v).
\tag{9}
$$

For a unit vector $v$ define an operator on $\mathcal H$ by

$$
S_{N,v}=M_N^{-1}B_NP_v=M_N^{-1}\sum_g w_N(g)P_{\pi_gv}.
$$

The sum makes $S_{N,v}$ positive as an operator on $\mathcal H$. Since $\langle S_{N,v}u,u\rangle=q_N(v,u)/M_N\le1$ for every unit $u$, it is an operator-norm contraction. We use no uniform Hilbert–Schmidt norm bound on $S_{N,v}$.

**Lemma 3.** For each $s\in G$ there is $C_s<\infty$ such that for every $N$ under consideration and every unit $v$,

$$
\|\pi_s^*S_{N,v}\pi_s-D_{r_s}S_{N,v}\|_2
\le \frac{C_s}{\sqrt{(N+1)M_N}} .
\tag{10}
$$

For every fixed $f\in C(\mathcal K)$ we have $\sup_{\|v\|=1}\|[S_{N,v},D_f]\|\to0$ in operator norm.

**Candidate proof.** Abbreviate $S_{N,v}$ to $T$. The inequality $(1-t)t^{2N}\le t^N/(N+1)$ for $0\le t\le1$ gives, by functional calculus,

$$
\langle(\rho I-L)T,T\rangle_2
\le\frac{\rho}{(N+1)M_N^2}\langle B_NP_v,P_v\rangle_2
\le\frac{\rho}{(N+1)M_N}.
\tag{11}
$$

Write $a_s(x)=h(sx)/h(x)$. For any Hilbert–Schmidt kernel $U$ one has

$$
\langle(\rho I-L)U,U\rangle_2
=\frac12\sum_{s\in S,\ x,y\in X}\frac{\mu(s)}{a_s(x)}
 \left|U(sx,sy)-a_s(x)U(x,y)\right|^2.
\tag{12}
$$

To see this, expand and reverse $(s,x,y)$ to $(s^{-1},sx,sy)$ in the first square term. The two square terms have the same sum since $a_{s^{-1}}(sx)=1/a_s(x)$. Together they give $\rho\|U\|_2^2$ by the equation for $h$, and the cross term gives $-\langle LU,U\rangle_2$. The edge ratios and their reciprocals are bounded for $s\in S$, justifying the expansion. This argument works also when $x$ and $y$ lie in different orbits.

For $s\in S$, the kernel in (10) is the difference in (12), and $\mu(s)/a_s(x)\ge\mu(s)^2/\rho$. This proves (10) on $S$ by (11). If $E_s=\pi_s^*T\pi_s-D_{r_s}T$, then (8) gives

$$
E_{ab}=\pi_b^*E_a\pi_b+(\pi_b^*D_{r_a}\pi_b)E_b .
$$

Induction along a fixed word proves (10) on $G$. Since $[T,D_{r_s}]=E_s-E_s^*$ and the operator norm is bounded by the Hilbert–Schmidt norm, the commutators with the coordinates tend to zero uniformly in $v$ by Lemma 2. Use the product rule, Stone–Weierstrass for the separating real coordinates, and $\|[T,D_f-D_{f'}]\|\le2\|f-f'\|_\infty$ to conclude. $\square$

**Lemma 4.** Along a subsequence of the multiples of four one can choose a point $k\in\mathcal K$ and finitely supported nonnegative unit vectors $z_N$ such that $\theta(\operatorname{supp} z_N)$ eventually lies in every neighborhood of $k$ and

$$
\lim_N\frac{q_N(\pi_tz_N,\pi_sz_N)}{M_N}=k(s)k(t)
\qquad\text{for every fixed }s,t\in G .
\tag{13}
$$

In particular $0<k(s)\le1$ for all $s$.

**Candidate proof.** Choose finitely supported nonnegative unit vectors $v_N$ with $q_N(v_N,v_N)/M_N\to1$. This follows from (9), density and replacement by absolute values. Put $T_N=S_{N,v_N}$. The positive contraction inequality $(I-T_N)^2\le I-T_N$ gives

$$
\|(I-T_N)v_N\|^2\le 1-q_N(v_N,v_N)/M_N\longrightarrow0.
$$

Fix a compatible metric on $\mathcal K$. For each integer $j\ge1$ take a finite family of nonnegative continuous functions $f_{j,i}$, $1\le i\le l_j$, with $\sum_i f_{j,i}^2=1$ and supports of diameter at most $1/j$. One can take square roots of a partition of unity subordinate to a finite cover by sufficiently small balls. **Hold $j$ fixed first.** By Lemma 3,

$$
\max_{i\le l_j}\|(I-T_N)D_{f_{j,i}}v_N\|
\le \|(I-T_N)v_N\|+
\max_{i\le l_j}\|[T_N,D_{f_{j,i}}]\|\longrightarrow0.
$$

For each $N$ at least one index $i=i(N,j)$ satisfies $\|D_{f_{j,i}}v_N\|\ge l_j^{-1/2}$. Normalize this vector to $u=u_{N,j}$. With $j$ fixed, $\|(I-T_N)u\|\to0$ and hence $q_N(v_N,u)/M_N=\langle T_Nu,u\rangle\to1$.

The last conclusion concerns a mixed pair. To obtain a new near maximizer on the diagonal, (9) gives explicitly, for all sufficiently large $N$,

$$
1\ \ge\ \frac{q_N(u,u)}{M_N}
\ \ge\ \frac{q_N(v_N,u)^2}{M_N q_N(v_N,v_N)}
\ \ge\ \left(\frac{q_N(v_N,u)}{M_N}\right)^2
\ \longrightarrow\ 1 .
\tag{14}
$$

For each $j$ take a successively larger $N_j$ for which this diagonal ratio is greater than $1-1/j$, and put $z_{N_j}=u_{N_j,j}$. The set $\theta(\operatorname{supp}z_{N_j})$ has diameter at most $1/j$. Taking a convergent subsequence of one point from each image gives $k$ with the required localization. In particular no uniform commutator estimate over a varying family of cutoffs has been assumed.

Now fix $s$. For every unit $v$, testing (10) at $z_N$ gives

$$
\frac{|q_N(v,\pi_s z_N)-k(s)q_N(v,z_N)|}{M_N}
\le \frac{C_s}{\sqrt{(N+1)M_N}}
+\|(D_{r_s}-k(s)I)z_N\|\longrightarrow0.
\tag{15}
$$

For the second term move the self-adjoint diagonal multiplier to the $z_N$ side of the inner product and use $\|S_{N,v}\|\le1$. The error is uniform in $v$. First take $v=z_N$ and use (14). This gives the one-translate limit $k(s)$ and $k(s)\le1$. By symmetry the other one-translate limit is $k(t)$. Taking $v=\pi_t z_N$ in (15) proves (13). $\square$

The argument of [Dong, Tao and Zhao, Lemma 4.1 and Proposition 4.2](https://arxiv.org/pdf/2612.32346v1#page=6) uses a truncated Green series and divergence of its $Q$ value. For the powers here the factor $(N+1)^{-1}$ in (11) is essential. The proof only requires $NM_N\to\infty$.

## 5. What the stabilizer supplies

Continue under (7) with $k,z_N$ from Lemma 4. Let

$$
H=\operatorname{Stab}_G(k),\qquad Z=G/H .
$$

For $h_1\in H$, $k(ah_1)=k(a)k(h_1)$. Since $k(h_1)k(h_1^{-1})=1$ and $k\le1$, we have $k(h_1)=1$. Thus $k$ descends to a positive function on $Z$, denoted by the same letter. For $P_Zf(x)=\sum_s\mu(s)f(sx)$ we have $P_Zk=\rho k$ pointwise. The set $Z$ is infinite, since otherwise summing over $Z$ would give $\rho=1$. The orbit of $k$ in $\mathcal K$ is identified with $Z$ by $aH\mapsto a\cdot k$.

**Lemma 5.** The restricted action $H\curvearrowright X$ is amenable. For each finite $J\subset Z$,

$$
\left(\sum_{x\in J}k(x)\right)^2\le 2C|J|.
\tag{16}
$$

**Candidate proof.** We first prove the packing estimate

$$
\sum_{i,j=1}^l q_N(y_i,y_j)\le 2l d_N
\tag{17}
$$

for finitely supported vectors of norms at most one and pairwise disjoint supports. Put $b_i=|y_i|^2$ and $b=\sum_i b_i$. Splitting the product of each pair of absolute values into the square roots of the smaller and larger squared values gives

$$
\begin{aligned}
|\langle\pi_g y_i,y_j\rangle|^2
&\le\left(\sum_x\min(b_i(x),b_j(gx))\right)
     \left(\sum_x\max(b_i(x),b_j(gx))\right)\\
&\le 2\sum_x\min(b_i(x),b_j(gx)).
\end{aligned}
$$

Disjointness gives $\sum_{i,j}\min(b_i(x),b_j(gx))=\min(b(x),b(gx))$. Sum with weights $w_N(g)$ and integrate over the level sets of $b$. As $\sum_x b(x)\le l$, we obtain (17).

Choose representatives $s_i$ of the $l$ cosets in $J$. Since $s_i\cdot k$ are distinct, equivariance and localization imply that the supports of $\pi_{s_i}z_N$ are disjoint for all sufficiently large $N$. Divide (17) by $M_N$, use $d_N\le C M_N$, and take the limit in (13). This proves (16).

Suppose now that $H\curvearrowright X$ is nonamenable. By Section 3.1 choose a symmetric finitely supported probability $\sigma$ on $H$ with $\|\pi(\sigma)\|<1$. Fix an integer $l>2C$ and $\delta>0$. Choose $b_0$ large enough that $l(l-1)\|\pi(\sigma)\|^{2b_0}<\delta$. For independent $h_i$ of law $\sigma^{*b_0}$ let $v_i=\pi_{h_i}z_N$. Then

$$
\mathbb E\sum_{i\ne j}\langle v_i,v_j\rangle
=l(l-1)\|\pi(\sigma)^{b_0}z_N\|^2<\delta.
$$

The vectors are nonnegative. For each $N$ choose a tuple for which the sum is below $\delta$. At each coordinate keep a single largest entry among the $v_i$, setting the others to zero, and call the resulting vectors $y_i$. Each discarded square is bounded by the discarded value times the retained value, so $\sum_i\|v_i-y_i\|^2<\delta$. Formula (17) applies without renormalizing the $y_i$.

For $\|v\|,\|u\|,\|u'\|\le 1$ the positive contraction bound, extended to the unit ball by homogeneity, gives
$|q_N(v,u)-q_N(v,u')|/M_N\le(\|u\|+\|u'\|)\|u-u'\|$.
By symmetry $q_N/M_N$ is $2$-Lipschitz in each variable separately. Consequently

$$
\sum_{i,j}q_N(v_i,v_j)/M_N\le 2Cl+4l^2\sqrt{\delta}.
$$

For fixed $l,\delta,b_0$ only finitely many tuples occur, independently of $N$. Thus (13) applies uniformly over them and the left side tends to $l^2$, since $k(h)=1$ on $H$. Now send $\delta$ to zero to contradict $l>2C$. $\square$

**Lemma 6.** The only $H$-invariant Borel probability on $\mathcal K$ is $\delta_k$.

**Candidate proof.** By (16), testing on finite subsets of each superlevel set gives $|\{x\in Z:k(x)\ge u\}|\le2C/u^2$ for $u>0$. With $b(x)=-\log k(x)\ge0$, it follows that

$$
\sum_{j\le b(x)<j+1}k(x)^2\le 2Ce^2
\qquad(j=0,1,2,\ldots).
$$

There is a constant $L_0<\infty$ such that $|b(sx)-b(x)|\le L_0$ for $s\in S$ by the edge ratio bounds. Let $u_t=(1-b/t)_+$ and $f_t=ku_t$ for $t\ge1$. Each $f_t$ has finite support and $f_t\to k$ pointwise. Expanding the square and using $P_Zk=\rho k$ yields

$$
\begin{aligned}
\langle(\rho I-P_Z)f_t,f_t\rangle
&=\frac12\sum_{s,x}\mu(s)k(x)k(sx)|u_t(sx)-u_t(x)|^2\\
&\le\frac{\rho L_0^2}{2t^2}\sum_{b(x)\le t+L_0}k(x)^2
\longrightarrow0 .
\end{aligned}
\tag{18}
$$

The sum is $O(1+t)$ by the preceding level bound. No square summability of $k$ is assumed.

Let $\beta$ be an $H$-invariant probability on $\mathcal K$. For $x\in Z$ choose $a_x$ with $a_xH=x$, and set $r_s^z(a)=z(sa)/z(a)$. For every finitely supported real $f$ on $Z$,

$$
\langle(\rho I-P_Z)f,f\rangle
=\frac12\sum_{s,x}\mu(s)
\int_{\mathcal K}
\frac{|f(sx)-r_s^z(a_x)f(x)|^2}{r_s^z(a_x)}\,d\beta(z).
\tag{19}
$$

Indeed, $r_s^z(ah)=r_s^{h\cdot z}(a)$ for $h\in H$, so the integrals are independent of the representatives. Taking $sa_x$ to represent $sx$ gives
$\int 1/r_s^z(a_x)\,d\beta=\int r_{s^{-1}}^z(a_{sx})\,d\beta$.
In the first square term reverse the edge $(s,x)$ to $(s^{-1},sx)$. The two square terms then have the same sum and together yield $\rho\|f\|^2$ because $\sum_s\mu(s)r_s^z(a_x)=\rho$. The cross term gives $-\langle P_Zf,f\rangle$.

For each $a\in G$ and $s\in S$ retain the term $(s,aH)$ in (19), using $a$ as representative. Apply (18) and Fatou's lemma to $f_t$ along integer $t$. This forces $z(sa)/z(a)=k(sa)/k(a)$ almost everywhere. Countability makes these identities simultaneous almost everywhere. Multiplying along words and using normalization at $e$ yields $z=k$. Since $H$ fixes $k$, $\delta_k$ is invariant. $\square$

Lemmas 5 and 6 adapt [Dong, Tao and Zhao, Lemma 5.1 and Propositions 5.2–5.3](https://arxiv.org/pdf/2612.32346v1#page=8). The precise conclusion available here is amenability of the action of $H$ on the original set $X$. This supplies Følner sets in $X$. An averaging argument that requires Følner sets in the group $H$ itself would leave a gap.

## 6. Compression for an arbitrary stabilizer

We isolate the operator estimate needed to replace the group averaging in [Dong, Tao and Zhao, Proposition 6.1](https://arxiv.org/pdf/2612.32346v1#page=11).

**Lemma 7 (compression).** Let a countable group $H$ act by permutations on a nonempty countable set $X$ and continuously on a compact metrizable space $Y$. Let $\theta:X\to Y$ be equivariant. Suppose that $k$ is fixed by $H$ and that $\delta_k$ is the unique $H$-invariant Borel probability on $Y$. No amenability assumption on $H$ or on its action on $X$ is needed for this lemma.

There exist finitely supported symmetric probabilities $\tau_m$ on $H$ such that, for $\eta_m=\tau_m*\tau_m$ and every fixed open neighborhood $V$ of $k$, the projections

$$
E=M_{1_{\theta^{-1}(V)}}\ \text{ on }\mathcal H,
\qquad
\mathcal E(T)=ETE\ \text{ on }S_2
$$

satisfy

$$
\|(I-\mathcal E)\Phi_{\eta_m}\|_{S_2\to S_2}\to0,\qquad
\|\Phi_{\eta_m}-\mathcal E\Phi_{\eta_m}\mathcal E\|_{S_2\to S_2}\to0 .
\tag{20}
$$

**Candidate proof.** Enumerate $H$ as $h_1,h_2,\ldots$, with repetitions if finite, and put

$$
\sigma_m=\tfrac12\delta_e+\tfrac1{4m}\sum_{j=1}^m
(\delta_{h_j}+\delta_{h_j^{-1}}),\qquad
\tau_m=\sigma_m^{*m^2},\qquad \eta_m=\sigma_m^{*2m^2}.
$$

For any unitary representation $\Pi$ of $H$ let $K_m=\Pi(\sigma_m)$. This is a positive contraction. For fixed $h=h_j$ and $m\ge j$, $\sigma_m(h)\ge1/(4m)$. Applying the energy identity
$\sum_s\sigma_m(s)\|(\Pi(s)-I)v\|^2=2\langle(I-K_m)v,v\rangle$
to $v=K_m^{2m^2}u$ and taking the supremum over unit $u$ gives

$$
\|(\Pi(h)-I)\Pi(\eta_m)\|^2
\le 8m\sup_{0\le t\le1}(1-t)t^{4m^2}
\le\frac{8m}{4m^2+1}\longrightarrow0 .
\tag{21}
$$

Use (21) for the action on $\ell^2(X\times X)=S_2$ by simultaneous permutation of the two coordinates. For any sequence of unit inputs $U_m\in S_2$, put $Y_m=\Phi_{\eta_m}U_m$. Push the finite measure with masses $|Y_m(x,y)|^2$ forward by $\theta\times\theta$ to obtain $\beta_m$ on $Y\times Y$. Its mass is at most one. For each fixed $h$, equivariance and Cauchy–Schwarz give

$$
\|h_*\beta_m-\beta_m\|_{\rm TV}
\le 2\|\Pi(h)Y_m-Y_m\|_2\longrightarrow0 ,
$$

where total variation denotes the mass of the variation measure. Every weak-* subsequential limit is a positive invariant measure of mass at most one. Each marginal must be that mass times $\delta_k$, so the limit is a multiple of $\delta_{(k,k)}$. This argument also covers outputs of vanishing norm, without dividing by their norm.

The complement of $V\times V$ is closed and misses $(k,k)$. Compactness and the closed-set bound for weak convergence imply

$$
\|(I-\mathcal E)Y_m\|_2^2=\beta_m((V\times V)^c)\longrightarrow0 .
$$

This holds for every sequence of unit inputs. A failure of operator-norm convergence would supply a contradicting sequence along a subsequence. Self-adjointness of $\Phi_{\eta_m}$ gives the estimate on the other side as well, proving the second assertion of (20) by the triangle inequality. $\square$

## 7. Producing both limits and finishing the proof

**Proposed proposition 8.** Let a countable discrete group $G$ act by permutations on a nonempty countable set $X$ and continuously on a compact metrizable space $Y$. Let $\theta:X\to Y$ be $G$-equivariant. Take $k\in Y$ of infinite $G$-orbit and put $H=\operatorname{Stab}_G(k)$. Suppose $\delta_k$ is the only $H$-invariant Borel probability on $Y$. Assume also that $H\curvearrowright X$ is amenable. For each fixed integer $n\ge1$ there are $p_m\in\mathcal P_f(G)$ with

$$
D_X(w_{p_m})\longrightarrow n^{-2},\qquad
Q_X(w_{p_m})\longrightarrow n^{-3}.
\tag{22}
$$

**Candidate proof.** Fix $n$ and choose $x_1,\ldots,x_n\in G$ with $x_i\cdot k$ distinct. Choose pairwise disjoint open neighborhoods of these points and pull them back by the corresponding $x_i$. Their intersection is an open neighborhood $V$ of $k$ with the sets $x_i V$ pairwise disjoint. Use $E,\mathcal E,\tau_m,\eta_m$ from Lemma 7 for the restricted $H$-actions, extending the probabilities by zero to $G$. Set

$$
a=\frac1n\sum_{i=1}^n\delta_{x_i},\qquad
p_m=\tau_m*\check a,\qquad
\nu_m=\check p_m*p_m=a*\eta_m*\check a,\qquad
w_m=\nu_m*\nu_m .
\tag{23}
$$

In particular these are exactly the prescribed tests. In expanding (23), each ordered choice contributes its probability, including when several choices give the same group element.

**Lower estimates.** Take a Følner sequence $B_j\subset X$ for $H\curvearrowright X$. The images under $\theta$ of the uniform probabilities on $B_j$ converge weakly to $\delta_k$, since every subsequential limit is $H$-invariant. Thus $B'_j=B_j\cap\theta^{-1}(V)$ satisfies $|B'_j|/|B_j|\to1$ and is eventually nonempty. For any $h\in H$,

$$
|hB'_j\triangle B'_j|\le |hB_j\triangle B_j|+2|B_j\setminus B'_j|,
$$

so the trimmed sequence is still Følner. The union $F_j=\bigsqcup_{i=1}^n x_i B'_j$ is disjoint by equivariance. For $g=x_i h x_l^{-1}$ we have $|gF_j\cap F_j|\ge |hB'_j\cap B'_j|$. For each fixed $m$, sum with the weights in (23) and then let $j\to\infty$. Since $\eta_m$ has finite support,

$$
\liminf_j\langle\pi(\nu_m)\xi_{F_j},\xi_{F_j}\rangle\ge 1/n.
$$

Since $\langle\pi(w_m)\xi_{F_j},\xi_{F_j}\rangle=\|\pi(\nu_m)\xi_{F_j}\|^2$, Cauchy–Schwarz on these same vectors gives $D_X(w_m)\ge n^{-2}$.

For the other lower estimate take $v_j=\xi_{x_1B'_j}$. The expansion of $w_m$ includes the terms

$$
(x_1 h x_i^{-1})(x_i h' x_1^{-1})=x_1 h h' x_1^{-1}
\quad(1\le i\le n),
$$

where $h,h'$ independently have law $\eta_m$. For fixed $m$ the squared matrix coefficient at $v_j$ of every such term tends to one as $j\to\infty$. These choices have total mass $n/n^4=n^{-3}$, and all remaining contributions are nonnegative. Therefore $Q_X(w_m)\ge n^{-3}$.

**Upper estimates.** Put $A=\Phi_a$ on $S_2$. The conjugates $E_i=\pi_{x_i}E\pi_{x_i}^*$ are pairwise orthogonal. Hence the ranges of the maps $T\mapsto\pi_{x_i}ETE\pi_{x_i}^*$ are mutually orthogonal in $S_2$ and

$$
\|A\mathcal E\|_{S_2\to S_2}\le n^{-1/2}.
$$

For any unit $v$ in $\mathcal H$,

$$
\|\mathcal E A^*P_v\|_2
=\left\|\frac1n\sum_i P_{E\pi_{x_i}^*v}\right\|_2
\le\frac1n\sum_i\|E_i v\|^2\le n^{-1}.
$$

By (20) and (23),

$$
\Phi_{\nu_m}=A\mathcal E\Phi_{\eta_m}\mathcal E A^*+o(1)
$$

in operator norm on $S_2$ as $m\to\infty$ with $n$ fixed. Since $\Phi_{\eta_m}$ is a contraction, it follows that

$$
\|\Phi_{\nu_m}\|_{S_2\to S_2}\le n^{-1}+o(1),\qquad
\sup_{\|v\|=1}\|\Phi_{\nu_m}P_v\|_2\le n^{-3/2}+o(1).
$$

Equations (5) and (6) now give $D_X(w_m)\le n^{-2}+o(1)$ and $Q_X(w_m)\le n^{-3}+o(1)$. This proves (22). The lower estimates took the Følner limit in $j$ for each fixed $m$. No uniformity of that limit over the growing supports of $\eta_m$ is used. $\square$

**Conclusion of Theorem A.** Under assumption (7), Lemmas 4–6 give all the hypotheses of Proposition 8 with $Y=\mathcal K$. Fix an integer $n>C$. The probabilities in (23) have $D_X(w_m)/Q_X(w_m)\to n$, contradicting (7). This proves (3), and Section 2 gives (4). $\square$

## 8. A fixed generating walk can miss the obstruction

Let $G=\mathbb F_3=\langle a,b,c\rangle$, $H_0=\langle a,b\rangle$, $X=G/H_0$ and $o=H_0$. Consider the lazy probability

$$
\mu=\tfrac12\delta_e+\tfrac1{12}\sum_{s\in\{a,a^{-1},b,b^{-1},c,c^{-1}\}}\delta_s ,
\qquad P=\pi(\mu).
$$

Every nonroot coset has a unique shortest reduced representative ending in $c$ or $c^{-1}$, obtained by removing the maximal suffix in $H_0$. The distance $r(x)$ from the root in the Schreier graph is its length. At the root four generator labels fix the vertex and two lead to children. Away from the root one generator cancels the first letter and the five others lead to distinct children. Removing the loops leaves a tree.

For $h(x)=3^{-r(x)}$, the ratios $Ph/h$ at the root and elsewhere are respectively

$$
\tfrac12+(4+2/3)/12=\tfrac89,\qquad
\tfrac12+(3+5/3)/12=\tfrac89 .
$$

Moreover $\|h\|^2=1+\sum_{r\ge1}2\cdot5^{r-1}9^{-r}=3/2$. Set $\rho=8/9$. For finitely supported $f$ the identity

$$
\langle(\rho I-P)f,f\rangle
=\frac12\sum_{s,x}\mu(s)h(x)h(sx)
\left|\frac{f(sx)}{h(sx)}-\frac{f(x)}{h(x)}\right|^2
$$

follows by expanding and using $Ph=\rho h$. Thus $P\le\rho I$. Laziness and the square-summable eigenfunction give $\|P\|=\rho<1$. This action is nonamenable by the Følner argument of Section 2.

For every integer $N\ge1$,

$$
D_X(\mu^{*N})\le\rho^N,\qquad
Q_X(\mu^{*N})\ge\langle P^N\delta_o,\delta_o\rangle
\ge \tfrac23\rho^N .
$$

Indeed $\langle\pi_g\delta_o,\delta_o\rangle$ is zero or one, so its square has the same value. Projecting onto the span of $h$ gives the final bound since $P^N\ge0$. Thus the ratio is at most $3/2$ along **all** powers of this particular generating walk. In particular the tests from $p=\mu^{*j}$ alone do not suffice in Theorem A.

**Strictness in (6).** For a nonempty finite set $F$ let $m_F$ be its number of internal unoriented edges after removing loops. Since $m_F\le |F|-1$,

$$
\langle P\xi_F,\xi_F\rangle
=\tfrac12+\frac{2m_F+4\,1_{\{o\in F\}}}{12|F|}
\le\tfrac56 .
$$

Equality holds for $F=\{o\}$. The inequality $P^N\le\rho^{N-1}P$ gives

$$
D_X(\mu^{*N})\le\tfrac56\rho^{N-1}<\rho^N .
$$

For $N=4j$ and $p=\mu^{*j}$ the rightmost quantity is exactly $\|\Phi_{\nu_p}\|_{S_2\to S_2}^2$ by (5). This verifies strict inequality on the required family itself.

**A direct check of the second family.** The group $H_0$ fixes $o$ and acts freely on $X\setminus\{o\}$. In fact, if $gH_0\ne o$, write its shortest representative as $g=uv$ with $u\in H_0$ the maximal initial segment in $H_0$. The word $v$ starts and ends in $c^{\pm1}$. For $h_1\in H_0\setminus\{e\}$ the expression $v^{-1}(u^{-1}h_1u)v$ cannot reduce into $H_0$, proving the assertion. Hence the diagonal action is free off $(o,o)$. Let $\sigma$ be the lazy simple walk on $H_0$ with holding probability $1/2$. Its regular operator has norm less than one. For example, on the four-regular tree the positive function $3^{-r/2}$, with $r$ the distance from the identity, satisfies the pointwise upper bound for the walk with factor $\lambda_0=1/2+\sqrt3/4<1$. Indeed, the four neighbors away from the root have one inward and three outward steps, and at the root all four steps are outward. For this positive supersolution $u$ and the regular walk $P_0$, the energy identity above adds the nonnegative term $\sum_x(\lambda_0-P_0u(x)/u(x))|f(x)|^2$, giving the norm bound. Thus $H_0$ itself is nonamenable despite its fixed point in $X$.

Each free orbit on pairs carries a copy of the regular representation. It follows that $\Phi_{\sigma^{*2m}}$ converges in operator norm on $S_2$ to orthogonal projection onto the span of $P_{\delta_o}$. Choose $a_0=n^{-1}\sum_{i=1}^n\delta_{c^i}$ and $p_m=\sigma^{*m}*\check a_0$. Then $\Phi_{\nu_{p_m}}$ converges in operator norm to $T\mapsto\langle T,Z_0\rangle_2 Z_0$ with

$$
Z_0=\frac1n\sum_{i=1}^n P_{\delta_{c^i o}},\qquad
\|Z_0\|_2^2=1/n .
$$

The limiting map has norm $1/n$, attained on the normalized diagonal indicator of these $n$ points. On the inputs $P_v$ with $\|v\|=1$ the supremum of $|\langle P_v,Z_0\rangle_2|$ is $1/n$. Operator-norm convergence is uniform on both families of unit inputs in (6). Thus $D_X(w_{p_m})\to n^{-2}$ and $Q_X(w_{p_m})\to n^{-3}$ directly on this same action.

## 9. Sources, scope and remaining checks

- [Zhe Dong, Jicheng Tao and Yafei Zhao, *Fourier multipliers and amenability of discrete groups*, arXiv:2612.32346v1 (19 December 2026)](https://arxiv.org/abs/2612.32346v1). The principal antecedent is Theorem 6.2. The integral, localization, packing and invariant-measure arguments above adapt their Lemmas 3.1, 4.1, 5.1 and Propositions 4.2, 5.2, 5.3. Their Proposition 6.1 assumes group amenability of the stabilizer. Lemma 7 and Proposition 8 separate the compression argument from the use of Følner sets for the restricted action. The argument for Theorem A does not assume their Theorems 6.2 or 7.3.
- [Bat-Od Battseren, *On the growth of Fourier multipliers*, Journal of Noncommutative Geometry 18 (2024), 1209–1228, Conjecture 1.2](https://ems.press/content/serial-article-files/48451?nt=1#page=2). Conjecture 1.2 asks whether equality of the bounded and completely bounded Fourier multiplier algebras characterizes amenability among countable discrete groups. Dong, Tao and Zhao's Theorem 7.3 addresses that conjecture. In the regular case only, combining (3) with their [Proposition 7.2](https://arxiv.org/pdf/2612.32346v1#page=14) shows that on a nonamenable group the ratio $\|\varphi\|_{\rm cb}/\|\varphi\|_M$ is unbounded even among symbols $\varphi(g)=\epsilon_g\sqrt{w_p(g)}$ with signs $\epsilon_g\in\{-1,1\}$. Indeed, their bound for the ordinary multiplier norm is $\sqrt{Q_G(w_p)}$ from above for every sign choice, and the completely bounded norm is at least $\sqrt{D_G(w_p)}/16$ for some choice. This is a consequence using that external proposition. We assert no analogue for multiplier algebras of arbitrary actions.
- [Yair Glasner and Nicolas Monod, *Amenable actions, free products and a fixed point property*, Bulletin of the London Mathematical Society 39 (2007), 138–150](https://arxiv.org/abs/math/0505197), Definition 1.1 and Remark 1.8 of the preprint, give the set-action and co-amenability conventions. [Laurent Bartholdi, *Amenability of groups and G-sets* (2017)](https://arxiv.org/abs/1705.04091), Theorems 3.23 and 8.4, surveys the Følner and spectral characterizations. We use left actions throughout.

**Scope of the restriction.** The probabilities $p$ in (2) can have unequal masses. The fixed-walk example concerns a particular nonregular action. For a separate argument about genuine finite subsets in the regular action, see [the uniform autocorrelation note](uniform-autocorrelations-and-amenability.md). A transfer to arbitrary actions is outside the scope of this note.

**Outstanding audit.** The main points for an independent reader are the common eigenvalue on different orbits, the uniformity in (10) and (15), the diagonal Cauchy–Schwarz step (14), the distinction between the two actions of the stabilizer in Sections 5–7, the order of limits in (22), and strictness of the first line in (6). The literature comparisons record specific dependencies and do not establish priority. The candidate proof has not received independent review.
