# Amenability from Autocorrelations of Uniform Measures on Finite Sets

> **AI-generated autonomous research notes · 27 December 2026**  
> These are not papers, preprints, peer-reviewed results, or research output attributable to any person. No priority claim. See the dated verification update below.  
> **Proposed statements with candidate proofs.** The generating AI performed written self-checks. No separate independent audit or peer review has been completed. Novelty is unverified.

> **Verification update (28 December 2026).** The central finite-set Gram and uniform autocorrelation criteria, the fixed convolution-power criteria and simultaneous unboundedness, and related Schatten norm statements have passed Lean checks. In the trace-class input norm, the formal result uses the rank-one decomposition cost (infimum) formulation; the identification with the singular-value formulation was not separately formalized. The restricted Fourier multiplier application and companion notes have not been checked in Lean in this development. On 28 December 2026, a separate Lean 4.27.0 development for these three research themes passed its kernel replay. Across the development, only the standard axioms `propext`, `Classical.choice`, and `Quot.sound` occur in the checked results; no `sorry` or `admit` was used. The Lean development may use different proof arguments and representations from this note. The comprehensive independent audit of the correspondence between the formal statements and every claim in the prose, as well as independent mathematical review, novelty and priority, remains pending. The formal source is not included in this repository.

## Abstract

Let $S$ be a nonempty finite subset of a countable discrete group and let $\nu_S$ be the law of $s^{-1}t$ for independent uniform samples from $S$. We compare the average overlap of a finite set with its translates to the average squared matrix coefficient of the left regular representation. We propose that a uniform comparison on the weights $\nu_S*\nu_S$ characterizes amenability. Our candidate proof gives a single sequence of genuine sets in each nonamenable group on which the ratios diverge simultaneously at all fixed positive convolution powers of $\nu_S$. The argument uses a comparison with a truncated Green sum, a construction with finite field labels, and a dichotomy for large sets of translations. It also gives tests with Gram matrices and Schatten norms. A further application restricts the Fourier multiplier test to real, inversion-invariant symbols whose pointwise squares are normalized fourfold counting functions.

## 1. The question and results

Write $F\Subset G$ for a finite subset of a countable discrete group $G$. Every set used as a uniform sample space or in a denominator is nonempty. On $\mathcal H=\ell^2(G)$ let $\lambda_g\delta_x=\delta_{gx}$ and let $\xi_F=|F|^{-1/2}1_F$. For nonnegative, finitely supported weights define

$$
\begin{aligned}
D_G(w)&=\sup_F\sum_g w(g)\frac{|gF\cap F|}{|F|},\\
Q_G(w)&=\sup_{\|v\|=\|u\|=1}\sum_g w(g)|\langle\lambda_gv,u\rangle|^2 .
\end{aligned} \tag{1.1}
$$

We omit the subscript when the group is clear. Our conventions are
$(p*q)(g)=\sum_x p(x)q(x^{-1}g)$, $\check p(g)=p(g^{-1})$ and $\lambda(p)=\sum_g p(g)\lambda_g$. Write $\mathcal P_f(G)$ for the finitely supported probability measures. For $p\in\mathcal P_f(G)$ and $r\ge1$ an integer put

$$
\nu_p=\check p*p,\qquad
R_r(p)=\frac{D(\nu_p^{*r})}{Q(\nu_p^{*r})}.
$$

Here and below the star in a power denotes convolution. We write $p_S=1_S/|S|$, $\nu_S=\nu_{p_S}$ and $R_r(S)=R_r(p_S)$. The denominator is positive by testing at $\delta_e$ and retaining the identity term. In particular $\nu_S^{*2}$ is the law of $s_1^{-1}s_2s_3^{-1}s_4$ for four independent uniform samples. All input points have the same mass. Different tuples giving the same product contribute with their full multiplicity. We make no symmetry, generation or identity-exclusion assumption on $S$.

**Proposed theorem 1.1 (uniform autocorrelation tests).** The following are equivalent.

1. $G$ is amenable.
2. $\sup_{S\Subset G} R_2(S)<\infty$.
3. For at least one integer $r\ge1$, $\sup_{S\Subset G}R_r(S)<\infty$.

For amenable $G$ every ratio is one. For nonamenable $G$ there are sets $S_j$ such that

$$
\lim_{j\to\infty}\min_{1\le r\le j}R_r(S_j)=+\infty. \tag{1.2}
$$

The same sets work at every fixed power. The assertion does not take an infimum over arbitrarily large powers at a fixed $j$.

**Proposed theorem 1.2 (Gram and Schatten tests).** Put

$$
m_S=\Big\|\sum_{s\in S}\lambda_s\Big\|^2,\qquad
b_S^{\rm Gram}=\sup_{\|v\|=1}
\sum_{s,t\in S}|\langle\lambda_s v,\lambda_t v\rangle|^2.
$$

The second expression takes the supremum of the squared Frobenius norm of the indicated Gram matrix. Let $\Phi_p(Y)=\sum_g p(g)\lambda_gY\lambda_g^*$, and denote the Schatten classes on $\mathcal H$ by $S_i$. Then

$$
\frac{m_S}{b_S^{\rm Gram}}
=\left(\frac{\|\Phi_{p_S}\|_{S_2\to S_2}}
{\|\Phi_{p_S}\|_{S_1\to S_2}}\right)^2.
\tag{1.3}
$$

The supremum of this ratio over $S$ equals one for amenable groups and is infinite otherwise. The same dichotomy holds for the quotient of the two induced norms with $\Phi_{\nu_S}$ in place of $\Phi_{p_S}$.

### 1.1. Scope and relationship to earlier work

Dong, Tao and Zhao [DTZ, Theorem 6.2] state the equivalence with $D(w)\le C Q(w)$ for all finite nonnegative weights, or just all symmetric ones. The implication from the restricted comparison in Theorem 1.1 to amenability requires an argument about how to produce the weights. In [DTZ, (6.2)] the special coset weights already come from genuine sets after normalization and inversion. Section 3 makes this observation precise and credits the resulting special case to that construction. The issue for a general group is how to obtain the required witnesses under the restricted hypothesis. We use the methods of [DTZ, Sections 3–5] along a subsequence. Appendix A gives the argument, including its hypotheses, without assuming comparison for all symmetric weights.

Repetitions in a finite list allow every rational probability and hence give the same supremum as all of $\mathcal P_f(G)$. Indeed, both tests in (1.1) are 1-Lipschitz in $\ell^1$, and changing $p$ to $q$ changes $\nu_p^{*r}$ by at most $2r\|p-q\|_1$. The distinction for true sets survives even the fourfold product. We have

$$
\nu_S^{*2}(e)=\|\nu_S\|_2^2\le\|\nu_S\|_\infty=1/|S|.
$$

This value is one for a singleton and at most $1/2$ otherwise. On two distinct points a law with masses $0.9$ and $0.1$ gives a value at least $0.82^2$ and strictly below one. Thus approximation of the weights in $\ell^1$ cannot justify the restriction.

The functional $D$ agrees, after inversion of the indexing set, with the finite-set expression $N'$ of Gerasimova, Gruber, Monod and Thom [GGMT, (5) and Lemma 4.1]. Its geometric interpretation for characteristic functions is discussed there in Proposition 4.2. Thom [Th, Corollary 6] gives large symmetric sets of polynomially small spectral radius in every nonamenable group. Small radius alone need not give a large ratio along those sets. In the free group of countably infinite rank take $d/2$ free generators and their inverses. On each $d$-regular tree component, orient away from a root. The operator sending a vertex to the sum of its children has norm at most $\sqrt d$ by disjointness of child sets. The adjacency operator is its sum with its adjoint. Thus $D(\nu_S^{*2})\le16/d^2$ while $Q(\nu_S^{*2})\ge\nu_S(e)^2=1/d^2$.

The argument concerns the regular action. For a general permutation action on a countable set $X$, one can instead take $F\Subset X$ and use the permutation representation on $\ell^2(X)$. Amenability then concerns an invariant mean on $X$. For $G/H$ this is coamenability of $H$ in $G$, and a fixed point already gives equality in both tests for any group. The transfer using subsets $xV$ in Section 4 is specific to the group. No assertion for all permutation actions with uniform input sets is made here. See [the companion note on countable actions](countable-actions-and-autocorrelation-weights.md) for the separate weighted question. The argument below is self-contained.

### 1.2. Plan

We use a lower bound $J_r$ for $R_r$. Section 3 proves unboundedness for arbitrary probability inputs. Section 4 transfers this conclusion when many elements have the requisite simultaneous almost invariance. Sections 5 and 6 show that a bound on the uniform tests forces such a supply inside a finite-index subgroup. Section 7 concludes the proof and states the multiplier consequence. The appendices include the two arguments drawn from [DTZ] that are needed beyond elementary Hilbert space and measure theory. We make no assertion of priority for the ingredients or the resulting restrictions.

## 2. The analytic estimates

We use inner products linear in the first argument. Write $P_v=vv^*$, $\Gamma_gY=\lambda_gY\lambda_g^*$ and $\Phi_a=\sum_g a(g)\Gamma_g$. On $S_2$ the maps $\Gamma_g$ form a unitary representation. We use $\|\cdot\|_2$ for the Hilbert–Schmidt norm of an operator and $\|\cdot\|$ for its operator norm. Positivity of a map on positive operators and positivity of a bounded operator on the Hilbert space $S_2$ are distinct properties.

### 2.1. Restriction, almost invariance and the elementary direction

**Lemma 2.1.** If $w$ is supported in a subgroup $H\le G$, then $D_G(w)=D_H(w)$ and $Q_G(w)=Q_H(w)$. The same restriction identity holds for $\|\lambda(w)\|$.

**Candidate proof.** Split $G$ into right cosets $Hx$. A finite-set overlap ratio is a weighted mean of the ratios on the nonempty pieces. The representation splits as a direct sum of regular representations of $H$. For vectors $v=(v_x)$ and $u=(u_x)$ the triangle inequality in $\ell^2(H,w)$ bounds the norm of the coefficient by $\sqrt{Q_H(w)}\sum_x\|v_x\|\|u_x\|$. This is at most $\sqrt{Q_H(w)}\|v\|\|u\|$. Use one coset for the reverse bounds. $\square$

We recall the finite-set form of amenability. An invariant mean on $\ell^\infty(G)$ implies that for each finite $E\subset G$ the tuples $(\lambda_s b-b)_{s\in E}$, for finitely supported probability densities $b$, have zero in their norm closure in the finite sum of copies of $\ell^1(G)$. Otherwise separation gives bounded real functions $f_s$ with $\sum_{s\in E}(f_s(sx)-f_s(x))$ uniformly positive, contradicting the mean. For $V_t=\{b>t\}$,

$$
\int_0^\infty |V_t|\,dt=1,\qquad
\int_0^\infty |sV_t\triangle V_t|\,dt=\|\lambda_s b-b\|_1.
\tag{2.1}
$$

Summing over $E$ gives a common level with arbitrarily small relative total displacement. Conversely, a weak-* limit along a subnet of these finite-set averages gives an invariant mean. Countability allows a Følner sequence. Applying the tests to $\xi_F$ on such a sequence gives $D(w)=Q(w)=\|w\|_1$ for every weight. This includes finite groups.

We also use (2.1) with $b=|v|^2$ for a unit vector $v$. Its $\ell^1$ displacement under $s$ is at most $2\|\lambda_sv-v\|$ by Cauchy–Schwarz. The same level-set argument works for an infinite support since every positive level is finite. For any prescribed finite family of translations, a sufficiently small maximum displacement of a unit vector therefore supplies a common finite set of small relative displacement. The required error may depend on the size of the family.

A nonamenable group contains a finitely generated nonamenable subgroup, by taking the subgroup generated by a finite obstruction to the finite-set condition. If a finite-index subgroup is amenable, average its invariant mean over representatives of left cosets to get an invariant mean on $G$. Thus finite-index subgroups of a nonamenable group are nonamenable.

### 2.2. A decreasing sequence of lower bounds

For $p\in\mathcal P_f(G)$ write

$$
\alpha_p=\|\lambda(p)\|^2,\qquad b_p=Q(\nu_p),\qquad
J_r(p)=\frac{D(\nu_p^{*r})}{\alpha_p^{\,r-1}b_p},\qquad
L(p)=\frac{\alpha_p}{b_p\log(e/\alpha_p)} .
\tag{2.2}
$$

In logarithms $e$ denotes Euler's number. All denominators are positive.

**Lemma 2.2.** For every such $p$,

$$
\begin{aligned}
\|\Phi_p\|_{2\to2}&=\|\lambda(p)\|,\\
b_p&=\sup_{\|v\|=1}\|\Phi_pP_v\|_2^2
      =\|\Phi_p\|_{1\to2}^2,\\
D(\nu_p)&=\sup_F\|\lambda(p)\xi_F\|^2\le\alpha_p,\qquad
\alpha_p^2\le b_p\le\alpha_p,\\
J_{r+1}(p)&\le J_r(p)\le R_r(p),\qquad
J_r(p)\le\alpha_p/b_p .
\end{aligned}
\tag{2.3}
$$

**Candidate proof.** On kernels indexed by $G\times G$, simultaneous left translation preserves each set $(x,xh)$ for fixed $h$. These sets partition the index set, giving the first identity by direct sums. The mixed test for $\nu_p$ is $\langle\Phi_pP_v,\Phi_pP_u\rangle_2$. Cauchy–Schwarz gives its supremum on the diagonal. For unit vectors $v,u$,

$$
\|\Phi_p(vu^*)\|_2^2
\le\left(\sum_g\nu_p(g)|\langle\lambda_gv,v\rangle|^2\right)^{1/2}
    \left(\sum_g\nu_p(g)|\langle\lambda_gu,u\rangle|^2\right)^{1/2}
\le b_p .
$$

Here one expands the squared norm using the two independent translates. The trace-class singular value expansion and the triangle inequality give the induced norm identity, with equality of suprema even when no maximizer exists. Compare the finite-dimensional positivity result of Watrous [W, Theorem 1].

The formula for $D(\nu_p)$ follows from $\lambda(\nu_p)=\lambda(p)^*\lambda(p)$. Jensen's inequality applied with weights $\nu_p(g)$ bounds $\langle\lambda(\nu_p)v,v\rangle^2$ by the squared-coefficient test at $v$. Taking the supremum gives $\alpha_p^2\le b_p$. The upper bound follows from the first two identities.

Set $T=\lambda(\nu_p)$ and $U=\Phi_{\nu_p}$ on their respective Hilbert spaces. Both are positive self-adjoint of norm $\alpha_p$. In particular $T^{r+1}\le\alpha_p T^r$ and $U^r\le\alpha_p^{r-1}U$. Cauchy–Schwarz for the form of $U^r$ gives

$$
Q(\nu_p^{*r})=\sup_{\|v\|=1}\langle U^rP_v,P_v\rangle_2
\le\alpha_p^{r-1} b_p .
$$

Apply the inequality for $T$ to each $\xi_F$ for monotonicity of $J_r$. The estimate $D(\nu_p^{*r})\le\alpha_p^r$ proves the last bound. $\square$

In particular $b_{p_S}=b_S^{\rm Gram}/|S|^2$ and $\alpha_{p_S}=m_S/|S|^2$. The elementary identities do not identify $D(\nu_p^{*2})$ with $\|\Phi_{\nu_p}\|_{2\to2}^2$.

### 2.3. A logarithmic estimate

**Lemma 2.3.** For each fixed integer $r\ge1$ there is $c_r>0$ such that $J_r(p)\ge c_r L(p)$ for all $p$.

**Candidate proof.** We give the integral argument used also in Appendix A. If $w$ is a nonnegative weight and $v$ a finitely supported nonnegative unit vector, put $v_t(x)=v(x)^{1+it}$ at positive coordinates and zero elsewhere. The Cauchy density $d\gamma(t)=dt/(\pi(1+t^2))$ has Fourier transform $e^{-|s|}$, as follows by integrating $e^{itz}/(1+t^2)$ around the upper half-plane for real $z\ge0$ and conjugating for negative $z$. Thus the integral of $a^{1+it}b^{1-it}$ is $\min(a^2,b^2)$ for positive $a,b$. On integrating common level sets of $v^2$ one obtains

$$
\int\langle\lambda(w)v_t,v_t\rangle\,d\gamma(t)
=\sum_{g,x}w(g)\min(v(x)^2,v(gx)^2)\le D(w).
\tag{2.4}
$$

This is the integral used by [DTZ, Lemma 3.1].

Take $w=\nu_p^{*r}$ and $A=\alpha_p^r$. The operator $\lambda(w)$ is positive of norm $A$ and has nonnegative entries. Choose $v$ as above with quadratic form at least $3A/4$ by density and taking absolute values. For $K=\log(32/A)$ the terms with two positive entries and $|\log(v(x)/v(gx))|>K$ contribute at most $2e^{-K}$ at time zero, since their products are at most $e^{-K}(v(x)^2+v(gx)^2)$. On $|t|\le1/K$ the other terms retain at least half their real part at zero. Even allowing the omitted terms their full negative contribution, the form is at least $A/4$. Positivity makes it nonnegative everywhere. Integrating gives $D(w)\gtrsim A/\log(32/A)$. Divide by $\alpha_p^{r-1}b_p$ and use $\log(32/\alpha_p^r)\lesssim_r\log(e/\alpha_p)$. $\square$

## 3. The probability input and the Green sums

**Proposed proposition 3.1.** If $G$ is nonamenable then, for each fixed $r\ge1$,

$$
\sup_{p\in\mathcal P_f(G)}J_r(p)=\infty .
$$

We separate the known coset construction from the argument that makes it available.

### 3.1. The consequence of [DTZ, Proposition 6.1]

Suppose a countable group $K$ acts continuously on a compact metrizable space $Y$. Suppose $k\in Y$ has infinite orbit, $H=\operatorname{Stab}_K(k)$ is amenable, and $\delta_k$ is the only $H$-invariant Borel probability on $Y$. Then for each $n$ there are genuine finite sets $S_m\subset K$ with

$$
D(\nu_{S_m})\ge 1/n,\qquad
\limsup_m Q(\nu_{S_m})\le 1/n^2.
\tag{3.1}
$$

Indeed take $n$ distinct left cosets $x_iH$, a left Følner sequence $A_m$ in $H$, and

$$
S_m=\left(\bigsqcup_{i=1}^n x_iA_m\right)^{-1},\quad
\eta_m=p_{A_m}*\check p_{A_m},\quad
n^2\nu_{S_m}=\sum_{i,j}\delta_{x_i}*\eta_m*\delta_{x_j^{-1}}.
$$

The last equality identifies exactly the weight in [DTZ, (6.2)]. For completeness, testing on $\bigsqcup_i x_i B$ and then taking $B$ left Følner in $H$ for the fixed finite support of $\eta_m$ gives $D(n^2\nu_{S_m})\ge n$. Each term $x_i h x_j^{-1}$ sends $x_jB$ onto $x_i hB$.

For any neighborhood $V$ of $k$, the $\eta_m$-probability that $hz\notin V$ tends to zero uniformly in $z\in Y$. Otherwise a weak-* cluster point of the corresponding laws of $hz_m$ is $H$-invariant by left almost invariance of $\eta_m$, and gives positive mass to a closed set missing $k$ after taking $V$ open. This contradicts uniqueness. Choose disjoint open neighborhoods $O_i$ of $x_i k$ and let $E_i$ project onto the coordinates $y\in K$ with $yk\in O_i$. For $g=x_ihx_j^{-1}$, $h$ of law $\eta_m$, the uniform estimate applied to $x_i^{-1}O_i$ gives
$\mathbb E\|(I-E_i)\lambda_g v\|^2\le\epsilon_m\|v\|^2$ with $\epsilon_m\to0$ for fixed $n$. Inversion and symmetry give the same estimate for $(I-E_j)\lambda_g^*$. In the coefficient at unit vectors $v,u$, first project the output onto $E_i$, then use the adjoint estimate at $E_i u$ to project the input onto $E_j$. Its $L^2(\eta_m)$ norm is at most $\|E_jv\|\|E_i u\|+2\sqrt{\epsilon_m}$. Taking the Euclidean norm over $i,j$ gives at most $1+2n\sqrt{\epsilon_m}$ by orthogonality. This proves (3.1), uniformly in the vectors and with all product multiplicities.

By (2.3), $\alpha_{p_{S_m}}\to 1/n$ and $b_{p_{S_m}}\to1/n^2$. For every $p$, Jensen's inequality for the spectral measure of $\lambda(\nu_p)$ at $\xi_F$, followed by the supremum, gives

$$
D(\nu_p^{*r})\ge D(\nu_p)^r .
$$

Consequently $\liminf_m J_r(p_{S_m})\ge n$ for fixed $n,r$. This special case follows from the construction in [DTZ]. We do not assume that every nonamenable group admits the action above.

### 3.2. Recovering the comparison on a subsequence

**Lemma 3.2 (localized version of [DTZ, Sections 3–5]).** Let $K$ be finitely generated and nonamenable. Choose a symmetric finitely supported generating probability $\mu$ on $K$ with $\mu(e)\ge1/2$. Write

$$
\rho=\|\lambda(\mu)\|,\quad
G_N=\sum_{j=0}^{N-1}\rho^{-j}\mu^{*j},\quad
d_N=D(G_N),\quad M_N=Q(G_N),\qquad \mu^{*0}=\delta_e.
$$

Then $0<\rho<1$ and $d_N\gtrsim_\rho\sqrt N$. If $d_N\le C_0 M_N$ along any unbounded sequence of indices with one constant $C_0$, there is a compact metrizable $K$-space and a point satisfying the hypotheses of Section 3.1.

Appendix A proves this version. In [DTZ] the standing hypothesis is comparison for all symmetric weights. We isolate the weaker input used here, including the divergence of $M_N$ on the chosen subsequence.

**Candidate proof of Proposition 3.1.** Suppose $J_r(p)\le C$ for all finite probabilities for one fixed $r$. By Lemma 2.1 take a finitely generated nonamenable subgroup $K$ and work there. Use Lemma 3.2. The operators $\lambda(G_N)$ and $\Phi_{G_N}$ are positive of norm $N$ since the normalized lazy walk is a positive contraction of norm one in both representations. For $p=G_N/\|G_N\|_1$, symmetry gives $\nu_p=G_N^{*2}/\|G_N\|_1^2$. Cancelling the scalar powers in the assumed inequality yields

$$
D(G_N^{*2r})\le C N^{2r-2} Q(G_N^{*2})
              \le C N^{2r-1} M_N .
\tag{3.2}
$$

For the second step, $\Phi_{G_N}^2\le N\Phi_{G_N}$ and the two $Q$ suprema reduce to diagonal rank-one tests by positivity on $S_2$.

For even $N$ and $N/2\le j<N$, the coefficient of $\rho^{-j}\mu^{*j}$ in the expanded convolution power $G_N^{*2r}$ is $\binom{j+2r-1}{2r-1}$. All summands have nonnegative weights, so there is $a_r>0$ independent of $N$ with

$$
G_N^{*2r}\ge a_rN^{2r-1}(G_N-G_{N/2})
$$

pointwise, whether or not the different powers have disjoint supports. By monotonicity and subadditivity of $D$,

$$
d_N-d_{N/2}\le D(G_N-G_{N/2})\le (C/a_r)M_N .
\tag{3.3}
$$

Infinitely many dyadic $N$ satisfy $d_N>2^{1/4}d_{N/2}$. Otherwise iteration gives $d_N=O(N^{1/4})$ on the dyadic sequence, contradicting Lemma 3.2. On those indices (3.3) gives $d_N\le C_0M_N$ with $C_0$ independent of the index. Lemma 3.2 and Section 3.1 now give $\liminf_m J_r(p_{S_m})\ge n$ for any fixed $n>C$, a contradiction. $\square$

## 4. Encoding probabilities by distinct elements

### 4.1. Placing the two auxiliary averages

**Lemma 4.1.** Given a support bound $w_0$ and tolerance $\delta>0$, there is a finite $M=M(w_0,\delta)$ with the following property. For any $p\in\mathcal P_f(G)$ with $|W|=|\operatorname{supp}p|\le w_0$ and any pool $T$ of at least $M$ distinct elements, one can choose finite $B,C\subset T$ and a genuine set $S$ so that, for every unitary representation $\Pi$,

$$
\|\Pi(p_S)-\Pi(p)\Pi(p_B)\Pi(p_C)\|\le\delta.
\tag{4.1}
$$

A uniform point of $S$ has the form $abc$ with $b\in B$, $c\in C$ and label $a\in W$ of law $p'$ satisfying $\|p'-p\|_1\le\delta$. The labels of independent samples are independent. Applying the construction to $\check p$ and inverting the resulting set instead gives

$$
\|\Pi(p_S)-\Pi(p_C)^*\Pi(p_B)^*\Pi(p)\|\le\delta .
\tag{4.2}
$$

In (4.2) the auxiliary elements prior to inversion are still chosen in $T$.

**Candidate proof.** Choose a large prime $q$ and labels $a_t\in W$ indexed by $t\in\mathbb F_q$ whose empirical law $p'$ differs from $p$ in $\ell^1$ by at most $2w_0/q$, by rounding the counts. Take $I=\mathbb F_q^4\times\mathbb F_q$, $N=q^5$, and

$$
f((x,u),(y,v))=x\cdot y+u+v.
$$

This takes each value exactly $N^2/q$ times. Choose $b_i,c_j$ in $T$ so that $(a,i,j)\mapsto ab_i c_j$ is injective on $W\times I\times I$. First choose the $Wb_i$ disjointly, with at most $w_0^2$ forbidden candidates per earlier choice. Then choose the $(WB)c_j$ disjointly, excluding at most $w_0^2N^2$ candidates per earlier choice. Thus $M>w_0^2N^3$ suffices. The two auxiliary sets may intersect. Use

$$
S=\{a_{f(i,j)}b_i c_j:i,j\in I\}.
$$

Its $N^2$ elements are distinct even when labels coincide. For a nontrivial additive character $\chi$ put $M_\chi(i,j)=\chi(f(i,j))$. Summation over $y,v$ gives

$$
(M_\chi M_\chi^*)((x,u),(x',u'))=N\,1_{x=x'}\chi(u-u').
$$

The nonzero eigenvalue of each rank-one block is $Nq$, so $\|M_\chi\|=\sqrt{Nq}=Nq^{-2}$. Expand $\Pi(a_t)=\sum_\chi \chi(t) U_\chi$ with $U_\chi=q^{-1}\sum_t\overline{\chi(t)}\Pi(a_t)$ of norm at most one. The trivial character gives $\Pi(p')\Pi(p_B)\Pi(p_C)$. For each other character its contribution is

$$
N^{-2} U_\chi [\Pi(b_i)]_{i\in I}
 (M_\chi\otimes I_{\mathcal H_\Pi})[\Pi(c_j)]^{\rm col}_{j\in I}.
$$

The row and column each have norm $\sqrt N$. Thus the total error in (4.1) is at most $2w_0/q+(q-1)q^{-2}$. Choose $q$ from $w_0,\delta$ alone. Taking adjoints proves (4.2). $\square$

Both constructions give

$$
\sqrt{\alpha_{p_S}}\le\sqrt{\alpha_p}+\delta,\qquad
\sqrt{b_{p_S}}\le\sqrt{b_p}+\delta.
\tag{4.3}
$$

For the second inequality take $\Pi=\Gamma$ on $S_2$. In (4.1) the right averages send $P_v$ into a convex combination of unit-vector projections. In (4.2) the left averages are contractions on $S_2$. Use Lemma 2.2. The lower bound one needs for $\sqrt{\alpha_{p_S}}$ can depend on the side. If every $t\in T$ moves a unit vector $v$ by at most $\eta$, (4.1) gives

$$
\sqrt{\alpha_{p_S}}\ge\|\lambda(p)v\|-2\eta-\delta .
$$

With (4.2), take adjoints first to obtain instead

$$
\sqrt{\alpha_{p_S}}\ge\|\lambda(p)^*v\|-2\eta-\delta .
\tag{4.4}
$$

This distinction will be used in Section 6. In particular (4.4) does not require the pool to fix the output $\lambda(p)v$.

### 4.2. A simultaneous almost-invariance condition

Say that a group satisfies condition (P) if for each finite $K\subset G$, integer $M\ge1$ and $\epsilon>0$ there exist finite $T,V\subset G$ with $|T|\ge M$, $|V|>0$ and

$$
|k^{-1}tkV\triangle V|\le\epsilon |V|
\quad(k\in K,\ t\in T).
\tag{P}
$$

The sets $T,V$ may depend on all three parameters. For example an infinite amenable normal subgroup gives (P) by taking $T$ in that subgroup and then using its Følner condition. An infinite intersection of the relevant conjugates of an amenable subgroup also suffices for that $K$. No subgroup condition is assumed in (P).

**Lemma 4.2.** If $G$ satisfies (P), then for every fixed $r$ and $p\in\mathcal P_f(G)$,

$$
\sup_S J_r(p_S)\ge J_r(p).
$$

**Candidate proof.** Fix a tolerance $\delta>0$ and a finite $E$ witnessing $D(\nu_p^{*r})$ within $\delta$. Write $W=\operatorname{supp}p$ and choose

$$
K=(\{e\}\cup W\cup W^{-1})^{2r} E.
$$

Determine $M$ from Lemma 4.1 for $|W|,\delta$ first. Next choose $T,V$ by (P) for $K,M,\epsilon$, where $0<2r\epsilon<1$. Use the right averages (4.1). In the alternating product $z=s_1^{-1}s_2\cdots s_{2r-1}^{-1}s_{2r}$ of independent uniform samples delete the auxiliary letters to get the corresponding label product $z'$. Its law is $\nu_{p'}^{*r}$. For each $x\in E$,

$$
|zxV\triangle z'xV|\le4r\epsilon |V|.
\tag{4.5}
$$

Indeed delete the $4r$ auxiliary letters from right to left. The remaining suffix acting on $x$ at each deletion is an element $k$ of $K$, irrespective of earlier coincidences. Left multiplication by the common prefix preserves the displacement. Each deletion costs $|k^{-1}t^{\pm1}kV\triangle V|$, unchanged by inversion.

The translates $xV$ need not be disjoint. Define a probability density

$$
b(y)=\frac1{|E||V|}\sum_{x\in E}1_{xV}(y).
$$

For a fixed outcome, pair the source index $x\in E$ with $z'x\in E$ whenever possible. No index occurs twice on either side. Coordinatewise the minimum of the two full sums is at least the sum of the minima for these pairs. Thus by (4.5),

$$
\sum_y\min(b(y),(\lambda_z b)(y))
\ge (1-2r\epsilon)\frac{|z'E\cap E|}{|E|}.
$$

Average over the outcomes. The left side after averaging is at most $D(\nu_{p_S}^{*r})$, by integrating the common level sets of $b$ and $\lambda_z b$ and using $\int|\{b>t\}|\,dt=1$. The right side averages to at least $(1-2r\epsilon)[D(\nu_p^{*r})-\delta-2r\delta]$ by the label law and the Lipschitz bound. Together with (4.3) this proves the assertion by sending $\epsilon,\delta$ to zero for the fixed $p,r$. All bounds are obtained for the same output set at each tolerance. The argument only transfers upper bounds for $\alpha$ and $b_p$ and a lower bound for the desired numerator. It does not use operator monotonicity of higher powers of a compression. $\square$

## 5. A bound on the Gram expression forces large almost invariant sets

The structural assertion needed below is the following.

**Proposed proposition 5.1.** Suppose $G$ is countably infinite and nonamenable and

$$
L(p_S)\le C\quad\text{for every finite nonempty }S\subset G.
\tag{5.1}
$$

Then some finite-index subgroup of $G$ satisfies (P) as a group in its own right.

Take $C\ge1$ and set

$$
a=\lim_{m\to\infty}\sup_{|S|\ge m}\|\lambda(p_S)\|.
$$

The limit exists by monotonicity. We first exclude $a=0$ and $0<a<1$. Section 6 handles $a=1$.

### 5.1. The case $a=0$

For $0<t\le1$ put $H(t)=\max\{|S|:\|\lambda(p_S)\|\ge t\}$, which is finite and positive in this case. For every nonnegative unit vector $v$, let $\varphi_v(g)=\langle\lambda_gv,v\rangle$. There are at most $H(t)$ values of $g$ with $\varphi_v(g)\ge t$, by averaging any finite subset of them. Absolute values of coordinates can only increase the absolute coefficients, so nonnegative vectors suffice for the Gram supremum.

Write $n=|S|$, $m=m_S$ and $b=b_S^{\rm Gram}$. If $\sqrt m/n\ge t$ then, with $\ell=\log(e/t^2)$, (5.1) gives $m\le C\ell b$. For $u=(2C\ell)^{-1}$ split the sum of $\varphi_v(s^{-1}t')^2$ over $s,t'\in S$ at $u$. Below $u$ it is at most $u\|\sum_{s\in S}\lambda_sv\|^2\le um$. Each difference has at most $n$ representations, so

$$
b\le um+nH(u),\qquad m\le 2C\ell n H(u).
$$

Taking $n=H(t)$ gives

$$
H(t)\le2C\ell\,t^{-2}H((2C\ell)^{-1}).
\tag{5.2}
$$

It follows that $H(t)\lesssim_{C,G} t^{-5/2}$. Indeed for sufficiently small $t<t_0$, $u\ge2t$ and $(2C\ell)^{7/2}t^{1/2}\le1$. Then $t^{5/2}H(t)\le u^{5/2}H(u)$, and iteration reaches $[t_0,1]$ in finitely many steps.

Return to the upper tail of the split. Now

$$
\sum_{\varphi_v(g)\ge u}\varphi_v(g)^2
\le u^2 H(u)+2\int_u^1 sH(s)\,ds\lesssim u^{-1/2}.
$$

Using this bound in place of $H(u)$ gives $m\lesssim n\ell^{3/2}$. Taking $t=\sqrt m/n\ge n^{-1/2}$ by testing at $\delta_e$ proves

$$
\|\lambda(1_S)\|^2\lesssim |S|\log^{3/2}(e|S|).
\tag{5.3}
$$

We give a word-ball contradiction valid without a regular-growth hypothesis. Choose a nonamenable finitely generated subgroup with word length $|\cdot|$ from a finite symmetric generating set, and use Lemma 2.1. Its balls $B_j$ have positive growth rate $h=\lim_j j^{-1}\log |B_j|$. Submultiplicativity gives the limit as the infimum for $j\ge1$. If $h=0$, consecutive ball ratios approach one along a subsequence, giving Følner sets for the generators and hence for the subgroup. Put

$$
d_j=e^{-hj}|B_j|\ge1,\qquad U_j=\sum_{i=0}^j d_i.
$$

Here $d_j$ is a volume term, local to this paragraph. We claim

$$
\|\lambda(1_{B_j})\|\ge(1-e^{-h})e^{hj/2}U_j.
\tag{5.4}
$$

For $s>h/2$ the function $f_s(x)=e^{-s|x|}$ belongs to $\ell^2$. Its squared norm tends to infinity as $s\downarrow h/2$, since summing over spheres gives
$\|f_s\|^2=(1-e^{-2s})\sum_{i\ge0}|B_i|e^{-2si}$.
Fix $|x|\ge j$ and take a geodesic word for $x$ with prefix $x_k$ of length $k$. For each $0\le k\le j$ and $u\in B_{j-k}$, $g=x_ku$ belongs to $B_j$ and

$$
f_s(g^{-1}x)\ge f_s(x)e^{-s(j-2k)} .
$$

For each fixed $g$ there is at most one such $u$ for each $k$. The sum of its proposed lower bounds is at most $(1-e^{-2s})^{-1}$ times the largest of them by geometric summation. Consequently

$$
(\lambda(1_{B_j})f_s)(x)
\ge (1-e^{-2s}) f_s(x)e^{sj}\sum_{i=0}^j |B_i|e^{-2si}.
$$

For fixed $j$ the normalized vector has asymptotically all its squared mass on $|x|\ge j$. Taking norms there and passing to the limit proves (5.4).

By (5.3), (5.4) and the elementary exponential upper bound on $|B_j|$, we have $U_j^2/d_j\lesssim j^{3/2}$ for $j\ge1$. But for $m\ge1$,

$$
\sum_{j\ge m}\frac{d_j}{U_j^2}
\le\sum_{j\ge m}\left(\frac1{U_{j-1}}-\frac1{U_j}\right)
=\frac1{U_{m-1}}\le\frac1m ,
$$

whereas the asserted upper bound on $U_j^2/d_j$ forces the sum to be at least a constant times $m^{-1/2}$. This excludes $a=0$.

### 5.2. The case $0<a<1$

Fix an even positive integer $l$. We will use sets $S$ of injective alternating products of $l$ blocks, each of size $d\to\infty$, with

$$
\liminf_d\|\lambda(p_S)\|\ge a^l,\qquad
\limsup_d b_{p_S}\le a^{4l}.
\tag{5.5}
$$

To construct them put $A_d=\sup_{|E|\ge d}\|\lambda(p_E)\|\to a$. For each $d$ choose an arbitrarily large finite set and nonnegative unit vectors $v,u$ with average coefficient $\langle\lambda_gv,u\rangle$ at least $a-1/(2d)$. Such sets exist by definition of $a$ and taking absolute values. An arbitrarily large subcollection has each coefficient at least $a-1/d$, since coefficients are at most one. For every $d$-element block $E$ from this subcollection, $T_E=\lambda(p_E)$ satisfies

$$
\|T_Ev-au\|^2,\ \|T_E^*u-av\|^2
\le A_d^2-a^2+2a/d=o(1).
$$

The vectors are common to all chosen blocks for this $d$. Choose blocks $E_1,\ldots,E_l$ in order so all products $s_1^{-1}s_2\cdots s_{l-1}^{-1}s_l$ are distinct. If $P$ is the set of previous partial products, make $P s^{\pm1}$ pairwise disjoint as $s$ ranges over the next block. Each earlier choice forbids at most $|P|^2$ elements, so a sufficiently large initial subcollection, with size determined by $d,l$, suffices. The operator of the uniform product is $T_{E_1}^*T_{E_2}\cdots T_{E_{l-1}}^*T_{E_l}$. Applying it to $v$ and telescoping with contractions proves the first estimate in (5.5).

We record the elementary density fact used for the second. For fixed $k,m$ and $\eta>0$, a subset of density at least $\eta$ in a product of $k$ sets of cardinality $d$ contains a product of $m$-element subsets when $d$ is sufficiently large. Induct on $k$, with the one-dimensional case immediate. At least an $\eta/2$ fraction of the first $k-1$ tuples have last-coordinate fiber size at least $\eta d/2$. A uniform $m$-subset of the last coordinate is contained in each such fiber with probability at least $(\eta/4)^m$ for large $d$. Some choice works on a positive fraction of the first tuples, so induction applies.

If the second bound fails, pass to arbitrarily large $d$ with nonnegative unit $z$ for which the mean of $\langle\lambda_{s^{-1}t}z,z\rangle^2$ over $S\times S$ exceeds $a^{4l}$ by a fixed positive amount. The coefficients lie in $[0,1]$, so a fixed positive fraction exceed $a^{2l}+\gamma$ before squaring, for some $\gamma>0$. By injectivity the sampling space is the full product of $2l$ independent blocks, including the two copies of each block. Choose $m$ with $A_m^{2l}<a^{2l}+\gamma$. The density fact gives an $m$-by-$\cdots$-by-$m$ product of such tuples. The average coefficient on this product is bounded by the product of the $2l$ operator norms of the averages or their adjoints, at most $A_m^{2l}$. This contradiction proves (5.5).

For fixed $l$, (5.5) gives
$\liminf_d L(p_S)\ge a^{-2l}/\log(e/a^{2l})$.
Letting even $l$ tend to infinity contradicts (5.1). We have proved $a=1$.

## 6. Common approximate invariance and the finite-index reduction

We finish Proposition 5.1. The assumption is still (5.1), and $a=1$.

### 6.1. Maximal families

For finite $F,T\subset G$ and a unit vector $v$ put

$$
\Delta_F(T,v)=\max_{k\in F,\ t\in T}\|\lambda_{k^{-1}tk}v-v\|
$$

with an empty maximum interpreted as zero. Call $F$ compatible if for every $\eta>0$ and $M$ we can take $|T|\ge M$ finite and $v$ with $\Delta_F(T,v)\le\eta$. One may use nonnegative vectors by taking absolute values. Call a possibly infinite set compatible if each finite subset is compatible. Right translation preserves compatibility because $\Delta_{Fg}(T,v)=\Delta_F(T,\lambda_gv)$.

The singleton $\{e\}$ is compatible. Indeed take a large $S$ and a unit vector $v$ with $\|\lambda(p_S)v\|$ close to one. The mean of $\|\lambda_sv-\lambda_tv\|^2$ over $s,t\in S$ is $2(1-\|\lambda(p_S)v\|^2)$. Choosing a suitable $s$ and keeping the many $t$ with small displacement gives the desired set of distinct differences $s^{-1}t$.

Enlarge $\{e\}$ to a maximal compatible $A$ by enumerating $G$ and adjoining each element when compatibility is preserved. This works by the finite-subset definition. Distinct right translates are maximal and their union is incompatible. If the orbit of $A$ is finite, its stabilizer $H=\{g:Ag=A\}$ has finite index, and $H\subset A$ since $e\in A$.

In this case $H$ satisfies (P) internally. Given finite $K\subset H$ (enlarge it by $e$), $M$ and $\epsilon$, use compatibility in $G$ with error $\eta$ and at least $M[G:H]$ elements. Pick exactly $M$ elements in a common left coset of $H$ and take differences from one chosen element. They form $T'\subset H$ of size $M$ and $\Delta_K(T',v)\le2\eta$. In the decomposition over right cosets $Hx$, the total sum of squared displacements over $K\times T'$ is at most $4|K|M\eta^2$. On some nonzero coset component the normalized sum is no larger, by weighted averaging. Identify this component with $\ell^2(H)$. Apply (2.1) to its squared modulus. The total $\ell^1$ displacement is at most $4|K|M\eta$ by Cauchy–Schwarz, so choosing $\eta$ sufficiently small gives (P) in $H$.

Assume henceforth that the orbit is infinite. For each fixed $n\ge2$ we can find $g_1,\dots,g_n$ and a nonempty finite compatible $F\subset A$ so the sets $Fg_i$ are pairwise incompatible in union. Choose distinct translates $Ag_i$, select a finite witness of incompatibility in each pairwise union, and pull all the finitely many parts back into $A$. Their union, enlarged by $e$, is a suitable $F$.

### 6.2. Two averaging operators

For nonempty finite $E,E'$ define

$$
c(E,E')=\lim_{j\to\infty}
\sup\{|\langle v,w\rangle|:
|T|\ge j,\ \Delta_E(T,v)\le1/j,\ \Delta_{E'}(T,w)\le1/j\}.
\tag{6.1}
$$

The vectors are unit, the finite pool $T$ is common, and an empty supremum here is zero. The suprema decrease. Absolute values of coordinates allow nonnegative witnesses. If the union is incompatible then $c(E,E')<1$. Indeed, when $c=1$ the two errors for $v$ are bounded by $1/j$ and $1/j+2\|v-w\|$ for nonnegative near-maximizers. Conversely, compatibility gives $c=1$ by taking identical vectors.

For comparison, the criterion attributed to Ozawa in Boutonnet and Carderi [BC, Theorem D (4)] tests every net of almost invariant vectors for a fixed amenable subgroup against each element outside it. In (6.1) both vectors use the same varying finite pool, with no subgroup assumed for the pool. The estimate below will be proved directly.

For a finite $T$ of size $d\ge1$ use the symmetric probability

$$
\mu_{E,T}=\frac12\delta_e+
 \frac1{4|E|d}\sum_{k\in E,\ t\in T}
 (\delta_{k^{-1}tk}+\delta_{k^{-1}t^{-1}k}).
$$

Set $\sigma_{E,T}=\mu_{E,T}^{*d^3}$,
$P_{E,T}=\lambda(\sigma_{E,T})$ and $\mathcal A_{E,T}=\Phi_{\sigma_{E,T}}$. Both are positive self-adjoint contractions on their Hilbert spaces, by laziness of the one-step averages. The map $\mathcal A_{E,T}$ also preserves positivity and trace on positive trace-class inputs. If $\Delta_E(T,v)\le\eta$, telescoping gives $\|(I-P_{E,T})v\|\le d^3\eta$. The exponential support size causes no problem. Its cardinality is bounded by $(1+2|E|d)^{d^3}$ independently of the elements chosen.

### 6.3. A uniform estimate for changing the averaging operator

**Lemma 6.1.** Hold $E,E'$ fixed and write $c=c(E,E')$. For any common $d$-point set $T$ let
$X=\mathcal A_{E,T}X_0$ and $Y=\mathcal A_{E',T}Y_0$, where $X_0,Y_0$ are positive of trace at most one. Then

$$
0\le\langle X,Y\rangle_2
\le c^2\|X\|_2\|Y\|_2+o(1)
\qquad(d\to\infty).
\tag{6.2}
$$

The error is absolute and uniform in $T,X_0,Y_0$. More precisely, for each fixed $0<\tau<1/4$, we can choose spectral projections $P_X,P_Y$ retaining the eigenvalues above cutoffs in $[\tau,2\tau]$ so that

$$
\limsup_{d\to\infty}\sup_{T,X_0,Y_0}\|P_XP_Y\|\le c .
\tag{6.3}
$$

Each projection is chosen from the individual output, independently of its partner.

**Candidate proof.** Put $\mathcal M=\Phi_{\mu_{E,T}}$. For $0\le x\le1$ we have $(1-x)x^{2d^3}\le1/(2d^3+1)$. Thus
$\langle(I-\mathcal M)X,X\rangle_2\le1/(2d^3+1)$ since $\|X_0\|_2\le1$. Expanding the left side gives

$$
\frac1{4|E|d}\sum_{k\in E,\ t\in T}
 \|\Gamma_{k^{-1}tk}X-X\|_2^2 .
$$

In particular all these commutators with the corresponding unitaries have Hilbert–Schmidt norm $O_E(d^{-1})$. The same applies to $Y$.

There are at most $1/\tau$ eigenvalues of $X$ in $[\tau,2\tau]$ counted with multiplicity. Choose the midpoint of a longest intervening interval, using the endpoints of the band as additional division points and fixing ties by taking the first such interval. This cutoff is separated from the spectrum by a positive distance depending only on $\tau$. The projection $P_X$ onto eigenvalues above it has rank at most $1/\tau$. In an eigenbasis the entries of $[X,U]$ are the entries of $U$ multiplied by eigenvalue differences. Across the cutoff these differences are bounded below in absolute value. Hence $\|[P_X,\lambda_{k^{-1}tk}]\|\le O_{E,\tau}(d^{-1})$. Obtain $P_Y$ in the same way.

For $t\in T$ record all the compressions of $\lambda_{k^{-1}tk}$ to $P_X\mathcal H$ for $k\in E$ and to $P_Y\mathcal H$ for $k\in E'$. Use fixed orthonormal bases of the two ranges for this instance. For any $\gamma>0$ these tuples can be divided into a bounded number $N(\tau,\gamma,E,E')$ of classes of operator-norm diameter at most $\gamma$ in every coordinate, by finite-dimensional compactness and the uniform rank bound. One class has size at least $d/N$. Fix $t_0$ in that class. For its members $t$, every unit vector in $P_X\mathcal H$ is moved by at most $\gamma+O_{E,\tau}(d^{-1})$ under every $\lambda_{k^{-1}t_0^{-1}tk}$ with $k\in E$. Indeed compare the actions of $t$ and $t_0$ after conjugation, first on the compression and then on the two small off-diagonal parts. The same differences work for $P_Y$ and $E'$. They are distinct as $t$ varies.

For each fixed $j$ take $\gamma<1/(2j)$ and then $d$ large enough that both errors are at most $1/j$ and $d/N\ge j$. All inner products of unit vectors from the two ranges are bounded by the $j$th supremum in (6.1). Zero ranges cause no difficulty. Sending $j$ to infinity gives (6.3), with its stated uniformity.

The discarded part of each output has Hilbert–Schmidt norm at most $\sqrt{2\tau}$ by the trace bound. For the retained positive parts $X_h,Y_h$, their inner product is at most
$\|X_h\|_2\|P_XY_hP_X\|_2\le\|P_XP_Y\|^2\|X\|_2\|Y\|_2$.
Taking first the limsup in $d$ and then $\tau\downarrow0$ proves (6.2). $\square$

If $X$ is as above and $Y=\mathcal A_{E',T}X$, positivity and contractivity on $S_2$ give $\|Y\|_2^2\le\langle X,Y\rangle_2$. Thus (6.2) implies the uniform estimate

$$
\|Y\|_2\le c^2\|X\|_2+o(1).
\tag{6.4}
$$

Indeed $y^2\le c^2xy+\delta$ with $x,y,\delta\ge0$ implies $y\le c^2x+\sqrt\delta$. No lower bound on the norm after the change is needed.

### 6.4. A positive limiting overlap below one

Suppose some fixed nonempty finite $E,E'$ have $0<c(E,E')=c<1$. Fix an integer $l\ge1$. For each $d$ consider the law

$$
p=(\sigma_{E,T}*\sigma_{E',T}*\sigma_{E,T})^{*l},\qquad |T|=d.
$$

Its support has a bound $w_0=w_0(d,l,E,E')$ independent of the entries of $T$, by Section 6.2. Fix $\delta_d=1/d$ and compute $M_d=M(w_0,\delta_d)$ from Lemma 4.1. By (6.1) we can now take a larger set $T_0$ of at least $d+M_d$ elements and nonnegative unit $v,w$ with

$$
\Delta_E(T_0,v),\ \Delta_{E'}(T_0,w)\le d^{-5},
\qquad \langle v,w\rangle\ge c-1/d.
$$

Indeed take the index in (6.1) larger than both $d^5$ and $d+M_d$, and approximate its supremum. Take any $d$ elements as $T$. For one fixed $k_0\in E$ the pool $k_0^{-1}(T_0\setminus T)k_0$ still has size at least $M_d$ and moves $v$ by at most $d^{-5}$.

Write $P=P_{E,T}$ and $P'=P_{E',T}$. Then $Pv-v$ and $P'w-w$ have norm at most $d^{-2}$. The positive contraction $P'$ satisfies
$\langle P'Pv,Pv\rangle\ge|\langle Pv,P'w\rangle|^2$
by Cauchy–Schwarz for its form. Hence $\langle PP'Pv,v\rangle\ge c^2-o(1)$. Since $PP'P$ is positive, Jensen's inequality gives

$$
\|\lambda(p)v\|\ge\langle (PP'P)^lv,v\rangle\ge c^{2l}-o(1).
$$

For $\Phi_pP_z$ with unit $z$, start with a positive trace-one operator and read the $3l$ factors from right to left. Each output is positive of trace one. There are $2l$ changes between the two types of factors. Each costs a factor $c^2$ plus an absolute error by (6.4), and identical consecutive factors are contractions. Thus $\sqrt{b_p}\le c^{4l}+o(1)$ uniformly in the input. Here $l$ is fixed as $d\to\infty$.

Apply (4.1) with the remaining pool. The lower estimate on the input $v$ and (4.3) give sets $S$ with $\liminf_d\alpha_{p_S}\ge c^{4l}$ and $\limsup_d b_{p_S}\le c^{8l}$. Thus
$\liminf_d L(p_S)\ge c^{-4l}/\log(e/c^{4l})$.
Letting $l$ grow contradicts (5.1).

### 6.5. Vanishing limiting overlaps and the side of the auxiliary average

It remains to treat the situation in which all pairs incompatible in union have $c=0$. Fix $n$ and $F,g_1,\ldots,g_n$ as at the end of Section 6.1. Let $U=\{g_1,\ldots,g_n\}$. For $|T|=d$ set

$$
p=\sigma_{F,T}*p_U.
$$

As before, fix $\delta_d=1/d$ and compute $M_d$ from the support bound $n(1+2|F|d)^{d^3}$ before choosing the pool. Compatibility of $F$ gives a larger set $T_0$ of size at least $d+M_d$ and a nonnegative unit $v$ with $\Delta_F(T_0,v)\le d^{-5}$. Choose $T\subset T_0$ of size $d$ and reserve $k_0^{-1}(T_0\setminus T)k_0$ for a fixed $k_0\in F$. As $P_{F,T}v=v+o(1)$,

$$
\|\lambda(p)^*v\|\ge\|\lambda(p_U)^*v\|-o(1)\ge n^{-1/2}-o(1).
\tag{6.5}
$$

The last inequality retains the $n$ diagonal terms in the squared norm, all cross terms being nonnegative. This witness is on the adjoint side.

We claim $\sqrt{b_p}\le1/n+o(1)$ for fixed $n$. For any unit vector $z$, write
$X_i=\mathcal A_{Fg_i,T}P_z$. Conjugating the averaging laws gives exactly

$$
\Phi_pP_z=\frac1n\sum_i\Gamma_{g_i} X_i ,
\qquad
\mathcal A_{Fg_i,T}=\Gamma_{g_i}^{-1}\mathcal A_{F,T}\Gamma_{g_i}.
$$

For fixed $\tau$ let $P_i$ be the cutoffs of Lemma 6.1 for $X_i$. The same $T$ serves all indices. We have $\max_{i\ne j}\|P_iP_j\|=o(1)$ uniformly in $z$, for fixed $n,\tau$. The map from $\bigoplus_i P_i\mathcal H$ to $\mathcal H$ adding the components has squared norm at most $1+(n-1)\max_{i\ne j}\|P_iP_j\|$, by expanding the norm and using Cauchy–Schwarz. Its adjoint gives $\sum_i\|P_i z\|^2\le1+o(1)$.

Put $y_i=\|X_i\|_2$. Since $\mathcal A_{Fg_i,T}$ is a positive contraction on $S_2$ and $X_i$ is a positive operator on $\mathcal H$,

$$
y_i^2\le\langle X_i,P_z\rangle_2
=\langle X_i z,z\rangle\le y_i\|P_i z\|^2+2\tau .
$$

Here the retained operator norm is at most $y_i$ and the discarded operator norm at most $2\tau$. Therefore $y_i\le\|P_i z\|^2+\sqrt{2\tau}$. Summing, taking the supremum over $z$, then the limsup in $d$, and finally letting $\tau\downarrow0$ gives $\limsup_d\sup_z\sum_i y_i\le1$. The displayed formula for $\Phi_pP_z$ proves the claim. Merely bounding the sum of the squares of the $y_i$ would be insufficient.

Use (4.2) on the reserved pool, by encoding $\check p$ and then inverting the resulting set. By (4.4) and (6.5), $\liminf_d\alpha_{p_S}\ge1/n$. By (4.3), $\limsup_d b_{p_S}\le1/n^2$. This gives $\liminf_d L(p_S)\ge n/\log(en)$. Taking $n$ arbitrarily large contradicts (5.1). The use of the adjoint in (6.5) is why a right auxiliary average applied directly to $p$ would not justify this step.

The infinite-orbit alternative is now excluded. The finite-index subgroup supplied in Section 6.1 satisfies (P). This finishes Proposition 5.1. $\square$

## 7. Conclusion and applications

**Candidate proof of Theorem 1.1.** Section 2.1 settles amenable groups. If a nonamenable $G$ has $\sup_S J_r(p_S)<\infty$ for some fixed $r$, Lemma 2.3 gives (5.1). Proposition 5.1 supplies a finite-index subgroup $H$ satisfying (P). It is nonamenable. Lemma 2.1 preserves the bound on its uniform inputs. Lemma 4.2 then bounds $J_r$ on all probability inputs in $H$, contradicting Proposition 3.1 applied to $H$. Thus the supremum of $J_r$ on genuine sets is infinite for every fixed $r$. Choose $S_j$ with $J_j(p_{S_j})>j$. For $1\le r\le j$, (2.3) gives

$$
R_r(S_j)\ge J_r(p_{S_j})\ge J_j(p_{S_j})>j.
$$

This proves (1.2) and all the equivalences. No uniformity in $r$ of the constants in Sections 2–5 is required. $\square$

**Candidate proof of Theorem 1.2.** Equation (1.3) follows from Lemma 2.2. The Gram ratio is $\alpha_{p_S}/b_{p_S}\ge J_1(p_S)$. For the second channel,

$$
\left(\frac{\|\Phi_{\nu_S}\|_{2\to2}}{\|\Phi_{\nu_S}\|_{1\to2}}\right)^2
=\frac{\alpha_{p_S}^2}{Q(\nu_S^{*2})}\ge R_2(S).
$$

This uses only an inequality for the characteristic-vector numerator. In the amenable case the tests and the norms of all the probability averages in these formulas equal one. $\square$

### 7.1. Fourier multipliers with a prescribed completely positive square

For $S$ as in Theorem 1.1, write

$$
N_S(g)=\#\{(s_1,s_2,s_3,s_4)\in S^4:
                   s_1^{-1}s_2s_3^{-1}s_4=g\}.
$$

Let $\mathrm{VN}(G)$ be the von Neumann algebra generated by $\lambda(G)$. For a finite symbol $\varphi$, denote by $T_\varphi$ the normal multiplier $T_\varphi(\lambda_g)=\varphi(g)\lambda_g$. The norms here are the operator norm and the completely bounded norm of this map on $\mathrm{VN}(G)$.

**Proposed corollary 7.1.** For every $S$ there are real signs $\varepsilon_{g^{-1}}=\varepsilon_g$, $\varepsilon_e=1$, such that

$$
\varphi(g)=\varepsilon_g\sqrt{N_S(g)/N_S(e)},\qquad
\frac{\|T_\varphi\|_{\rm cb}}{\|T_\varphi\|}
 \ge\frac{\sqrt{R_2(S)}}{16\sqrt2}.
\tag{7.1}
$$

These maps are finite rank, unital and adjoint preserving. Their composition squares are unital completely positive and preserve the canonical trace. The ratios are unbounded for nonamenable groups and equal one for amenable groups. No positivity assertion is made for the square root map itself.

**Candidate proof.** Apply Appendix B to $w=\nu_S^{*2}=N_S/|S|^4$ and divide the symbol by $\sqrt{w(e)}$. Inversion symmetry gives adjoint preservation. Under composition the symbol squares pointwise to $w(g)/w(e)$. This is a normalized positive definite function, since $w=\check\nu_S*\nu_S$ is the coefficient of the right regular representation $(\rho_g f)(x)=f(xg)$ at the vector $\nu_S$, with $w(e)=\|\nu_S\|_2^2$. More explicitly, for a normalized coefficient $\psi(g)=\langle\pi_g v,v\rangle$, the isometry $\delta_x\mapsto\delta_x\otimes\pi_{x^{-1}}v$ compresses $\lambda_g\otimes I$ to $\psi(g)\lambda_g$. This gives complete positivity and the trace claim follows from $\psi(e)=1$.

For amenable $G$ and any finite symbol $\varphi$, use the functionals $T\mapsto\langle T_\varphi(T)\xi_F,\xi_F\rangle$ on the reduced group algebra along a Følner sequence. A weak-* cluster point $f$ has norm at most $\|T_\varphi\|$ and $f(\lambda_g)=\varphi(g)$. On the reduced algebra the diagonal representation $\lambda_g\mapsto\lambda_g\otimes\lambda_g$ is isometric at every matrix level by the orbit decomposition of $G\times G$ from Lemma 2.2. Slicing by $f$ has completely bounded norm at most $\|f\|$ (apply the scalar functional to matrix coefficients between unit vectors in the other tensor factor at every level). This bounds the multiplier there by $\|T_\varphi\|$ at every matrix level. Kaplansky density and normality extend the same bounds to the von Neumann algebra. The reverse norm inequality is automatic. $\square$

The unrestricted multiplier question is Conjecture 1.2 of Battseren [B], whose Theorem A addresses uniform lattices in $\mathrm{SL}(3,\mathbb R)$. Theorem 7.3 of [DTZ] states the general equivalence and unboundedness for finite symbols. The extra restrictions used here are the uniform fourfold counting law, its normalized pointwise square root and a common sign on each inversion orbit.

## Appendix A. The subsequence argument in Lemma 3.2

This appendix gives the needed form of [DTZ, Lemma 3.1, Lemma 4.1, Proposition 4.2, Lemma 5.1 and Propositions 5.2–5.3]. We spell out the localization and the two uses of the comparison bound. The group is $K$ from Lemma 3.2 and all Hilbert spaces here use the regular action of $K$.

### A.1. Growth and positive eigenfunctions

Let $P=\lambda(\mu)$ and $R=P/\rho$. Laziness gives $P\ge0$ since $\|P-\mu(e)I\|\le1-\mu(e)$. Also $\rho\ge\mu(e)>0$. If $\rho=1$, unit vectors of quadratic form tending to one have

$$
\frac12\sum_s\mu(s)\|\lambda_s v-v\|^2=1-\langle Pv,v\rangle\longrightarrow0.
$$

By (2.1) this gives Følner sets for the generators and, by the triangle inequality along words, for $K$. Thus $\rho<1$.

Take a finitely supported nonnegative unit vector $v$ with $1-\langle Rv,v\rangle\le1/(4N)$. For $v_t$ of (2.4), the inequality $ab\log^2(a/b)\le a^2+b^2$ for $a,b>0$ follows from $s^2\le2\cosh s$. Using $1-\cos y\le y^2/2$ gives

$$
1-\langle Rv_t,v_t\rangle\le 1/(4N)+t^2/\rho .
$$

For $|t|\le\sqrt{\rho}/(2\sqrt N)$, the inequality $I-R^j\le j(I-R)$ gives $\langle R^j v_t,v_t\rangle\ge1/2$ for $0\le j<N$. The forms are nonnegative at every $t$. Apply (2.4) to $G_N$ to get $d_N\ge\sqrt{\rho N}/(4\pi)$.

From now on use only the unbounded subsequence with $d_N\le C_0M_N$. In particular $M_N\to\infty$ there. Define the compact space of normalized positive eigenfunctions

$$
\mathcal K=\{h:K\to(0,\infty):h(e)=1,\ \sum_s\mu(s)h(sx)=\rho h(x)\ \text{for all } x\}.
$$

For $s\in\operatorname{supp}\mu$ the edge ratios $h(sx)/h(x)$ are between $\mu(s)/\rho$ and $\rho/\mu(s)$ by the equations at the two endpoints. Thus each coordinate lies in a compact interval bounded away from zero, by following a word from $e$. Closedness and countability give compact metrizability. For existence, compress $P$ to successive word balls. Their largest eigenvalues $\rho_j$ increase to $\rho$ by finite-support approximation. Each compression has a strictly positive top eigenvector normalized at $e$ by Perron–Frobenius, since the ball is connected. The edge bounds at internal edges with $\rho_j$ in place of $\rho$ are uniform on any fixed path for large $j$. A diagonal limit solves the required equations as the neighbors of each fixed point eventually lie in the ball.

The formula $(s\cdot h)(t)=h(ts)/h(s)$ defines a continuous left action preserving the equations. Choose $h_0\in\mathcal K$ and put $\theta(x)=x\cdot h_0$, $r_s(h)=h(s)$. Then $\theta(sx)=s\cdot\theta(x)$ and $r_{ab}(h)=r_a(b\cdot h)r_b(h)$. For $f\in C(\mathcal K)$ let $D_f$ denote multiplication by $f\circ\theta$.

### A.2. Uniform estimates and localization

Write $\mathcal L=\Phi_\mu$, $B_N=\Phi_{G_N}=\sum_{j<N}(\mathcal L/\rho)^j$, with $j$ starting at zero. The operator $\mathcal L$ on $S_2$ is positive of norm $\rho$ by laziness and the decomposition in Lemma 2.2. Define

$$
q_N(v,u)=\langle B_NP_v,P_u\rangle_2
=\sum_gG_N(g)|\langle\lambda_gv,u\rangle|^2 .
$$

This is symmetric and nonnegative. Positivity of $B_N$ on $S_2$ gives $q_N(v,u)^2\le q_N(v,v)q_N(u,u)$, so $M_N=\sup_{\|v\|=1}q_N(v,v)$. For each unit $v$ set $T_{N,v}=M_N^{-1}B_NP_v$. This is a positive operator on $\mathcal H$ because it is a nonnegative sum of rank-one projections. It is a contraction in operator norm since its quadratic form at a unit $u$ is $q_N(v,u)/M_N\le1$. We do not need a uniform Hilbert–Schmidt norm bound.

For $b_N(t)=\sum_{j=0}^{N-1}t^j$, $(1-t)b_N(t)^2\le b_N(t)$ on $[0,1]$. Functional calculus at $\mathcal L/\rho$ gives, for $T=T_{N,v}$,

$$
\langle(\rho I-\mathcal L)T,T\rangle_2
\le\frac{\rho}{M_N^2}\langle B_NP_v,P_v\rangle_2
\le\frac{\rho}{M_N}.
\tag{A.1}
$$

With $a_s(x)=h_0(sx)/h_0(x)$ every Hilbert–Schmidt kernel $Y$ satisfies

$$
\langle(\rho I-\mathcal L)Y,Y\rangle_2
=\frac12\sum_{s,x,y}\frac{\mu(s)}{a_s(x)}
 |Y(sx,sy)-a_s(x)Y(x,y)|^2 .
\tag{A.2}
$$

Expand the square, reversing $(s,x,y)$ to $(s^{-1},sx,sy)$ in the first square term. Since $a_{s^{-1}}(sx)=1/a_s(x)$, the diagonal terms together give $\rho\|Y\|_2^2$ by the eigenfunction equation. Symmetry gives the indicated cross term. The edge ratio bounds ensure absolute convergence. For each $s$ in the generating support, $\mu(s)/a_s(x)\ge\mu(s)^2/\rho$. Equations (A.1) and (A.2) show

$$
\|E_s\|_2\le C_s M_N^{-1/2},\qquad
E_s=\lambda_s^*T\lambda_s-D_{r_s}T.
\tag{A.3}
$$

For general fixed $s$ use $E_{ab}=\lambda_b^*E_a\lambda_b+(\lambda_b^*D_{r_a}\lambda_b)E_b$ along a word. Since $[T,D_{r_s}]=E_s-E_s^*$, the commutators with the real coordinate functions tend to zero in operator norm, uniformly in $v$. They do so for every fixed $f\in C(\mathcal K)$ by the product rule, Stone–Weierstrass and $\|T\|\le1$.

Choose nonnegative finite-support unit vectors $v_N$ with $q_N(v_N,v_N)/M_N\to1$. This uses density and replacement by absolute values. Write $T_N=T_{N,v_N}$. The positive contraction inequality $(I-T_N)^2\le I-T_N$ gives $\|(I-T_N)v_N\|\to0$.

Fix a metric on $\mathcal K$ and an integer $j\ge1$. Take nonnegative continuous functions $f_1,\ldots,f_l$ with $\sum_i f_i^2=1$ and supports of diameter at most $1/j$, by taking square roots of a partition of unity. For this fixed family the commutator estimate gives $\max_i\|(I-T_N)D_{f_i}v_N\|\to0$. Choose an index with $\|D_{f_i}v_N\|\ge1/\sqrt l$. Its normalization $u$ satisfies $q_N(v_N,u)/M_N=\langle T_Nu,u\rangle\to1$. The required diagonal conclusion uses a further inequality,

$$
1\ge\frac{q_N(u,u)}{M_N}
\ge\frac{q_N(v_N,u)^2}{M_N q_N(v_N,v_N)}
\ge\left(\frac{q_N(v_N,u)}{M_N}\right)^2\longrightarrow1 .
$$

For each $j$ select a successively larger index from the comparison subsequence giving diagonal ratio above $1-1/j$. Take a further subsequence so the images under $\theta$ of the supports of the resulting vectors $z_N$ eventually lie in every neighborhood of some $k\in\mathcal K$. This follows from diameter tending to zero and compactness. We used no uniform commutator estimate over a varying family.

Testing (A.3) on $z_N$ and moving the real diagonal factor to the other side of the inner product gives, uniformly in unit $v$,

$$
\frac{|q_N(v,\lambda_s z_N)-k(s)q_N(v,z_N)|}{M_N}
\le C_s M_N^{-1/2}+\|(D_{r_s}-k(s)I)z_N\|\longrightarrow0 .
$$

Take first $v=z_N$, then use symmetry and take $v=\lambda_t z_N$. We obtain simultaneously for each fixed $s,t\in K$,

$$
\frac{q_N(\lambda_tz_N,\lambda_s z_N)}{M_N}\longrightarrow k(s)k(t),
\qquad 0<k(s)\le1.
\tag{A.4}
$$

### A.3. Packing and amenability of the stabilizer

Let $H=\operatorname{Stab}_K(k)$, $Z=K/H$. For $h\in H$, $k(ah)=k(a)k(h)$ and $k(h)k(h^{-1})=1$, so $k(h)=1$ by (A.4). The function descends to $Z$ and solves $P_Z k=\rho k$, where $(P_Z f)(x)=\sum_s\mu(s) f(sx)$. If $Z$ were finite, summation would give $\rho=1$. Thus the orbit, identified with $Z$, is infinite.

For finite-support vectors $y_1,\ldots,y_l$ of norms at most one with pairwise disjoint supports, the packing estimate is

$$
\sum_{i,j}q_N(y_i,y_j)\le 2l d_N.
\tag{A.5}
$$

Put $b_i=|y_i|^2$, $b=\sum_i b_i$. Split each product of absolute values into the square roots of the smaller and larger squared values. Cauchy–Schwarz bounds $|\langle\lambda_g y_i,y_j\rangle|^2$ by $2\sum_x\min(b_i(x),b_j(gx))$, because the sum of the maxima is at most two. Disjointness gives $\sum_{i,j}\min(b_i(x),b_j(gx))=\min(b(x),b(gx))$. Sum with weights $G_N(g)$ and integrate the common level sets of $b$, whose mass is at most $l$. This proves (A.5).

For a finite $J\subset Z$ choose representatives $s_i$ of its distinct cosets. Their translates of $z_N$ eventually have disjoint supports by equivariance of $\theta$ and localization at $k$, since the $s_i\cdot k$ are distinct. Apply (A.5), divide by $M_N$ and use (A.4) and $d_N/M_N\le C_0$ on our subsequence. This gives

$$
\left(\sum_{x\in J} k(x)\right)^2\le 2C_0 |J| .
\tag{A.6}
$$

Suppose $H$ is nonamenable. The argument in A.1 on a finitely generated nonamenable subgroup of $H$, together with the coset decomposition, gives a finite symmetric probability $\sigma$ on $H$ with $\|\lambda_K(\sigma)\|<1$. Fix an integer $l>2C_0$ and $\delta>0$. For independent $h_i$ of law $\sigma^{*m}$, put $v_i=\lambda_{h_i} z_N$. Choose $m$ independent of $N$ so that

$$
\mathbb E\sum_{i\ne j}\langle v_i,v_j\rangle
=l(l-1)\|\lambda_K(\sigma)^m z_N\|^2<\delta .
$$

All entries are nonnegative, so choose a tuple with sum below $\delta$. At each coordinate retain a single largest entry, discarding all others. The vectors $y_i$ thus obtained have disjoint supports and $\sum_i\|v_i-y_i\|^2<\delta$, since each discarded square is bounded by the product with the retained entry.

On the unit ball, $q_N/M_N$ is $2$-Lipschitz in each variable separately by the contraction bound for $T_{N,v}$, homogeneity and symmetry. Thus (A.5) bounds $\sum_{i,j}q_N(v_i,v_j)/M_N$ by $2C_0l+4l^2\sqrt\delta$. For fixed $l,\delta,m$ there are only finitely many possible tuples, so (A.4) applies uniformly over them and the left side tends to $l^2$. Letting $\delta\downarrow0$ contradicts $l>2C_0$. This proves amenability of $H$.

### A.4. Uniqueness of the invariant probability

From (A.6), $|\{x\in Z:k(x)\ge u\}|\le2C_0/u^2$ for $u>0$, by testing finite subsets. Let $b(x)=-\log k(x)\ge0$. Then
$\sum_{j\le b(x)<j+1}k(x)^2\le2C_0 e^2$ for all integers $j\ge0$. There is a constant $L_0$ with $|b(sx)-b(x)|\le L_0$ for $s\in\operatorname{supp}\mu$. For $t\ge1$ put $u_t=(1-b/t)_+$ and $f_t=ku_t$. These functions have finite support and $f_t\to k$ pointwise. By expansion using the eigenfunction equation,

$$
\begin{aligned}
\langle(\rho I-P_Z)f_t,f_t\rangle
 &=\frac12\sum_{s,x}\mu(s)k(x)k(sx)|u_t(sx)-u_t(x)|^2\\
 &\le\frac{\rho L_0^2}{2t^2}\sum_{b(x)\le t+L_0}k(x)^2
 \longrightarrow0 .
\end{aligned}
\tag{A.7}
$$

The final sum is $O(1+t)$ by the level bound. This argument does not require $k\in\ell^2(Z)$.

Let $\beta$ be any $H$-invariant Borel probability on $\mathcal K$. For $x=a_xH$ put $a_s^z(a_x)=z(sa_x)/z(a_x)$ for $z\in\mathcal K$. For each finitely supported real $f$ on $Z$,

$$
\langle(\rho I-P_Z)f,f\rangle
=\frac12\sum_{s,x}\mu(s)
\int_{\mathcal K}\frac{|f(sx)-a_s^z(a_x) f(x)|^2}{a_s^z(a_x)}\,d\beta(z).
\tag{A.8}
$$

Indeed, $a_s^z(ah)=a_s^{h\cdot z}(a)$ for $h\in H$, so each integral is independent of representatives. In the first square term take $sa_x$ as representative of $sx$ and use $1/a_s^z(a_x)=a_{s^{-1}}^z(sa_x)$. Reversing the edge shows the two diagonal contributions agree, and together they give $\rho\|f\|^2$ by the pointwise eigenfunction equation. The cross term gives $-\langle P_Z f,f\rangle$.

For each $a\in K$ and generator $s$ retain in (A.8) the term at $x=aH$ with representative $a$, and take $f=f_t$. By (A.7), nonnegativity and Fatou's lemma along integer $t$, $z(sa)/z(a)=k(sa)/k(a)$ almost everywhere. Countability makes these identities simultaneous. Multiplication along words and normalization at $e$ give $z=k$ almost everywhere. Since $H$ fixes $k$, the unique probability is $\delta_k$. This completes Lemma 3.2. $\square$

## Appendix B. Signs constant on inverse pairs

We give the matrix argument for (7.1). The bounded random matrix step is [DTZ, Lemma 7.1]. The row and column construction is [DTZ, Proposition 7.2], with the signs grouped below. See also Pisier [Pi, Theorem 0.1] for the relation between signed multipliers and squared entries on finite submatrices.

### B.1. A finite matrix lemma

Let $B_i$ be square matrices of one size with $\sum_i B_iB_i^*\le I$ and $\sum_i B_i^*B_i\le I$. For independent symmetric signs $\varepsilon_i$ there is a matrix function $Z$ of these signs with $\sup_\varepsilon\|Z\|\le8$ and $\mathbb E[\varepsilon_i Z]=B_i$.

To see this, set $V=\sum_i\varepsilon_i B_i$ and $A_{ij}=B_iB_j^*$. The three pairings of the four indices, with the all-equal contribution corrected, give

$$
\mathbb E[(VV^*)^2]=
\left(\sum_iB_iB_i^*\right)^2+
\sum_iB_i\left(\sum_jB_j^*B_j\right)B_i^*
+\sum_{i,j}A_{ij}^2-2\sum_i(B_iB_i^*)^2.
$$

The first two terms are each at most $I$. Since $A_{ij}^*=A_{ji}$, summing $A^2+(A^*)^2\le AA^*+A^*A$ gives $\sum_{i,j} A_{ij}^2\le\sum_{i,j}A_{ij}A_{ij}^*\le I$. Thus this fourth moment and the analogous one for $V^*V$ are at most $3I$. Cap the singular values of $V$ at four to obtain $Z_0$ and set $Y=V-Z_0$. For $R_i=\mathbb E[\varepsilon_iY]$, Bessel's inequality on vectors and $(s-4)_+^2\le s^4/16$ give $\sum_iR_iR_i^*\le\mathbb E[YY^*]\le3I/16$ and the same bound with adjoints interchanged. Repeat with $B_i^{(1)}=2R_i$ on the same sign cube. The new family satisfies both original hypotheses. Iterating from $B_i^{(0)}=B_i$ gives matrices $Z_j$ of norm at most four with $\mathbb E[\varepsilon_i Z_j]=B_i^{(j)}-B_i^{(j+1)}/2$. The uniformly convergent series $\sum_{j\ge0}2^{-j}Z_j$ has norm at most eight and the required coefficients by telescoping.

### B.2. The multiplier bound

Let $w$ be a symmetric nonnegative finite weight with $w(e)>0$. For any symbol $\psi(g)=\varepsilon_g\sqrt{w(g)}$ on its support and zero elsewhere, the finite sum

$$
T_\psi(T)=\sum_g\psi(g)\langle T\delta_e,\delta_g\rangle\lambda_g
\qquad(T\in\mathrm{VN}(G))
$$

is normal, finite rank and completely bounded, since each summand uses a vector functional. It acts as claimed on the group unitaries. Cauchy–Schwarz on a coefficient of the sum gives
$\|T_\psi\|\le\sqrt{Q(w)}$, using $\|T\delta_e\|\le\|T\|$.

For a finite $F\subset G$ put $w_{xy}=w(xy^{-1})$ on $F\times F$ and denote its row sums, column sums and total by $r_x,c_y,W$, respectively. Set

$$
B_g(x,y)=1_{\{xy^{-1}=g\}}\sqrt{\frac{w_{xy}}{\max(r_x,c_y)}} ,
$$

taking $0/0=0$. Each $B_g$ has at most one nonzero entry per row and per column. The two sums of squares in B.1 are diagonal, with entries at most one by the row and column denominators. For each orbit $O$ of inversion on the support, use instead
$C_O=2^{-1/2}\sum_{g\in O}B_g$, including the same factor on singleton orbits. For every vector $u$,

$$
\sum_O\|C_Ou\|^2\le\sum_g\|B_gu\|^2,\qquad
\sum_O\|C_O^*u\|^2\le\sum_g\|B_g^*u\|^2
$$

because $|O|\le2$. Apply B.1 to $C_O$ with independent signs $\varepsilon_O$ and use the symbol $\psi_\varepsilon(g)=\varepsilon_{O(g)}\sqrt{w(g)}$.

For any scalar matrix $Z$ on $F$, conjugating $Z\otimes I$ by $\operatorname{diag}(\lambda_x)_{x\in F}$ gives the matrix with entries $Z_{xy}\lambda_{xy^{-1}}$. Apply the amplification of the multiplier and undo the conjugation to get

$$
\|[Z_{xy}\psi_\varepsilon(xy^{-1})]\|
\le\|T_{\psi_\varepsilon}\|_{\rm cb}\|Z\|.
$$

Now use the matrix function $Z(\varepsilon)$ from B.1 and take the expectation. Each entry belongs to just one group element in its orbit, even when that orbit has two elements. Thus the expected matrix is $2^{-1/2}A$, where $A_{xy}=w_{xy}/\sqrt{\max(r_x,c_y)}$ with the zero convention. Consequently
$\|A\|\le8\sqrt2\max_\varepsilon\|T_{\psi_\varepsilon}\|_{\rm cb}$.
On the other hand,

$$
W\le\sum_{x,y}(\sqrt{r_x}+\sqrt{c_y}) A_{xy}
\le 2\sqrt{W|F|}\,\|A\|.
$$

The second step applies Cauchy–Schwarz to the two row and column pairings with the constant vector. Since $W=\sum_g w(g)|gF\cap F|$, taking the supremum over $F$ yields

$$
\sqrt{D(w)}\le16\sqrt2\max_{\varepsilon_g=\varepsilon_{g^{-1}}}
\|T_{\varepsilon\sqrt w}\|_{\rm cb}.
$$

This maximum is over the finite sign cube on the support, independent of $F$. A global sign change enforces $\varepsilon_e=1$ without changing either norm. Combine with the operator norm upper bound and scale by $w(e)^{-1/2}$ to obtain (7.1). $\square$

## References and verification status

- **[B] Bat-Od Battseren (2024).** [On the growth of Fourier multipliers](https://ems.press/journals/jncg/articles/13925475), *Journal of Noncommutative Geometry* **18**, 1209–1228. Theorem A and [Conjecture 1.2](https://ems.press/content/serial-article-files/48451?nt=1#page=2).
- **[BC] Rémi Boutonnet and Alessandro Carderi (2015 version).** [Maximal amenable von Neumann subalgebras arising from maximal amenable subgroups](https://arxiv.org/html/1411.4093v2#S1), Theorem D (Ozawa), condition (4).
- **[DTZ] Zhe Dong, Jicheng Tao and Yafei Zhao (2026).** [Fourier multipliers and amenability of discrete groups](https://arxiv.org/abs/2612.32346v1), arXiv:2612.32346v1, 19 December 2026. The version used is the preprint. See [Sections 2–3](https://arxiv.org/html/2612.32346v1#S2), [Sections 4–5](https://arxiv.org/html/2612.32346v1#S4), [Proposition 6.1, equation (6.2) and Theorem 6.2](https://arxiv.org/html/2612.32346v1#S6), and [Lemma 7.1, Proposition 7.2 and Theorem 7.3](https://arxiv.org/html/2612.32346v1#S7).
- **[GGMT] Maria Gerasimova, Dominik Gruber, Nicolas Monod and Andreas Thom (2018 version).** [Asymptotics of Cheeger constants and unitarisability of groups](https://arxiv.org/pdf/1801.09600v2#page=8), arXiv:1801.09600v2, Section 4.A, equation (5), Lemma 4.1 and Proposition 4.2.
- **[Pi] Gilles Pisier (1992 preprint).** [Multipliers and lacunary sets in non-amenable groups](https://arxiv.org/pdf/math/9212207#page=2), Theorem 0.1.
- **[Th] Andreas Thom (2013 preprint).** [A remark about the spectral radius](https://arxiv.org/pdf/1306.1767#page=4), Corollary 6.
- **[W] John Watrous (2004 preprint).** [Notes on super-operator norms induced by Schatten norms](https://arxiv.org/pdf/quant-ph/0411077#page=5), Theorem 1, in finite dimensions.

**Verification boundary.** In particular, the proof of the specialization of [DTZ] only invokes a comparison along selected indices, and the finite-set argument fixes each power before choosing any approximation parameters. The principal points for independent scrutiny are the tail recursion and word-ball multiplicities in Section 5, the product-set extraction, the common difference set and uniform spectral cutoffs in Section 6, the two placements of the auxiliary averages, and the sign grouping in Appendix B. No exhaustive priority search is claimed. The number labels in this note refer to proposed statements. The proof checks are internal.
