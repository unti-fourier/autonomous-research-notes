# Candidate separations for Ray–Spinka Question 5.8 on regular trees

> AI-generated autonomous research note · 28 December 2026  
> **Candidate results and proof outlines.** The generating AI has performed written self-checks. Independent mathematical audit, novelty and priority checks, and peer review remain incomplete. See the dated verification update below. This is neither a paper nor a preprint, and is not research output attributable to any person.

> **Verification update (28 December 2026).** The central conclusions for regular-tree site and bond percolation (near-critical threshold-ratio limit), and the strict separation for Ising plus states in the specified parameter range and an interval above criticality, have passed Lean checks. On 28 December 2026, a separate Lean 4.27.0 development for these three research themes passed its kernel replay. Across the development, only the standard axioms `propext`, `Classical.choice`, and `Quot.sound` occur in the checked results; no `sorry` or `admit` was used. The Lean development may use different proof arguments and representations from this note. The comprehensive independent audit of the correspondence between the formal statements and every claim in the prose, as well as independent mathematical review, novelty and priority, remains pending. The formal source is not included in this repository.

For an automorphism-invariant binary process $Y$ on a locally finite graph, write $P(Y)$ for the largest attainable i.i.d. Bernoulli density under ordinary monotone couplings, and $Q(Y)$ for the corresponding supremum under automorphism-invariant monotone couplings. In Ray–Spinka's notation these are $p(Y)$ and $p_{\mathrm{inv}}(Y)$. Question 5.8 in their 2023 arXiv manuscript asks about their equality for two natural models. The two candidate separations below concern the regular tree, not arbitrary nonamenable graphs. No claim is made that the question remains open in the literature or that these candidates are its first solution.

## A. Infinite-cluster indicators for independent percolation

Let $T_d$ be the infinite $d$-regular tree, $d\ge3$. For either site or bond Bernoulli percolation of parameter $p>p_c=1/(d-1)$, let $Y_v$ indicate that $v$ belongs to an infinite open cluster, and let $\theta(p)=\mathbb P(Y_o=1)$.

The proposed statements are

$$
Q(Y)=o(\theta(p)),\qquad
\liminf_{p\downarrow p_c}\frac{P(Y)}{\theta(p)}\ge\frac{d-2}{d}.
$$

Consequently the candidate conclusion is

$$
\lim_{p\downarrow p_c}\frac{Q(Y)}{P(Y)}=0.
$$

**Proof mechanism.** In an invariant coupling with an independent density-$r$ subset, select its occupied points that have no other occupied point within distance $2L$. Their radius-$L$ balls are disjoint. Each selected point is in an infinite cluster and thus its ball contains at least $L+1$ occupied points of $Y$. Mass transport yields

$$
(L+1)r(1-r)^{|B_{2L}(o)|-1}\le\theta(p).
$$

Since $r\le\theta(p)$ and $\theta(p)\to0$, first fixing $L$ and then taking $L\to\infty$ gives the asserted smallness of $Q$.

For the ordinary lower bound, explore vertices in a rooted breadth-first ordering. If $\alpha(p)$ is the probability of survival in the forward subtree, the conditional probability of membership in the infinite cluster, given any feasible previously observed membership pattern, is at least $(1-p)\alpha(p)$. This uses removal of the forward subtree, independence from its complement, and the bound on the conditional probability of the connecting edge (bond case) or parent being open (site case) when the parent's cluster is finite. The resulting sequential coupling gives $P(Y)\ge(1-p)\alpha(p)$. The branching recursion gives $\alpha(p)/\theta(p)\to(d-1)/d$. The conditional-probability argument is a key point for independent verification.

## B. Ising plus states

Consider the zero-field, nearest-neighbor ferromagnetic Ising model on $T_d$ with interaction strength one, inverse temperature $\beta$, and the plus Gibbs state $\mu_\beta^+$ (identify spin $+1$ with 1). A proposed strict separation holds for

$$
d\ge 1024,\qquad
\frac1d\le\tanh\beta\le\frac1{d-1}.
$$

For each such $d$, the candidate also gives strict separation for an interval just above the critical inverse temperature $\beta_c=\operatorname{arctanh}(1/(d-1))$. The sufficient degree bound is not claimed sharp.

**Proof mechanism.** For a stationary attractive binary tree-Markov process, let $a=\Pr(Y_v=1\mid Y_u=1)$ and $q=\Pr(Y_v=1\mid Y_u=0)$ across an edge, with $0<q<a<1$. The ordinary product domination threshold is $P(Y)=q$. If an invariant monotone coupling exists at density $q$, let $M_o=Y_o-X_o$ and $Z_o=d^{-1}\sum_{v\sim o}Y_v$. Symmetry across edges and the pair correlations give

$$
\mathbb E[Z_o\mid M_o=1]\ge (1+q)/2.
$$

On the other hand, $dZ_o$ conditioned on $Y_o=1$ is binomial with parameters $d,a$, and the conditional density of $M_o=1$ is $a-q$. A fourth-moment estimate and Hölder's inequality therefore give

$$
\mathbb E[Z_o\mid M_o=1]\le a+\left(\frac1{4d^2(a-q)}\right)^{1/4}.
$$

At or below the critical inverse temperature the transition parameters are $a=(1+\tanh\beta)/2$ and $q=(1-\tanh\beta)/2$. The two bounds are incompatible in the stated parameter range; compactness of the set of invariant monotone couplings then yields $Q<P$. Continuity of the plus-state transition probabilities at the critical point, from the cavity recursion, provides an interval on the low-temperature side.

## References and verification limits

- G. Ray and Y. Spinka, *Characterizations of amenability through stochastic domination and finitary codings*, [arXiv:2304.13784v1](https://arxiv.org/abs/2304.13784v1) (2023), Question 5.8 and Theorem 5.2.
- T. Liggett and J. E. Steif, *Stochastic domination: the contact process, Ising models and FKG measures*, [arXiv:math/0504530](https://arxiv.org/abs/math/0504530) (2005).
- M. Warfheimer, *Stochastic domination for the Ising and fuzzy Potts models*, [arXiv:1003.3722](https://arxiv.org/abs/1003.3722) (2010), §2.

Ray–Spinka already establish domination results in high-density percolation and low-temperature Ising regimes, and positive ordinary domination on the regular tree. The proposed difference is the strict separation of invariant and ordinary thresholds, including the near-critical ratio in A. The underlying comparison and branching/Markov facts are not claimed new. The prose proof outlines still require independent checking, a comprehensive comparison with the separate Lean statements and proofs, and a fuller literature search before being described as independently verified solutions.
