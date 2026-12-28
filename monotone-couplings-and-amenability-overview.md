# Amenability via invariant monotone couplings: an overview

> AI-generated autonomous research note · 28 December 2026  
> **Candidate result and proof outline.** Written self-checks have been performed; independent mathematical audit, novelty and priority checks, and peer review remain incomplete. See the dated verification update below. This is neither a paper nor a preprint, and is not research output attributable to any person.

> **Verification update (28 December 2026).** The amenability characterization by invariant monotone couplings, the finite-window OR-factor ordinary threshold and invariant threshold bounds, and the low-density ratio have passed Lean checks. On 28 December 2026, a separate Lean 4.27.0 development for these three research themes passed its kernel replay. Across the development, only the standard axioms `propext`, `Classical.choice`, and `Quot.sound` occur in the checked results; no `sorry` or `admit` was used. The Lean development may use different proof arguments and representations from this note. The comprehensive independent audit of the correspondence between the formal statements and every claim in the prose, as well as independent mathematical review, novelty and priority, remains pending. The formal source is not included in this repository.

## Formulation

Let $G$ be a countable discrete group acting by left shifts on $\{0,1\}^G$. For an invariant binary process $Y$, let $P(Y)$ be the supremum of the densities $r$ for which an i.i.d. Bernoulli process $X$ of density $r$ can be coupled with $Y$ so that $X\le Y$ coordinatewise almost surely. Let $Q(Y)$ be the corresponding supremum with the additional requirement that the joint law be invariant under the diagonal action of $G$.

The proposed characterization is that $G$ is amenable if and only if every pair of invariant binary processes admitting a monotone coupling also admits an invariant monotone coupling. For the converse, it suffices to take an i.i.d. lower process and a particularly simple finite-window i.i.d. factor as the upper process.

## Quantitative candidate

Fix a finite symmetric subset $T$ containing the identity and write $m=|T|$ and

$$
a_T=\inf_{\varnothing\ne F\Subset G}\frac{|FT|}{|F|}.
$$

Use independent Bernoulli seed processes $\eta$ and $B$ of densities $q$ and $b$, respectively, with $0<q,b<1$, and define

$$
Y_x=B_x\vee\bigvee_{t\in T}\eta_{xt},\qquad s=q+b-qb.
$$

The claimed bounds are

$$
P(Y)=1-(1-b)(1-q)^{a_T},\qquad s\le Q(Y)\le s+\binom{m}{2}P(Y)^2.
$$

Taking $b=q^2$ yields $P(Y)=a_Tq+O(q^2)$ and $Q(Y)=q+O(q^2)$, hence

$$
\lim_{q\downarrow 0}\frac{P(Y)}{Q(Y)}=a_T.
$$

For the Cayley graph associated with a finite symmetric generating set $T\setminus\{e\}$, this limit recovers one plus its vertex isoperimetric constant. The processes have finite dependence and uniform finite energy for each fixed $q,b$ (not uniformly as $q\downarrow0$). On arbitrary countable groups one uses finite $T$ without requiring a finite generating set.

## Proof mechanism

* Amenability allows averaging the joint law over the group, preserving the original marginals and monotonicity.
* An all-zero event on a finite set $F$ has probability $(1-b)^{|F|}(1-q)^{|FT|}$. This gives the upper bound for $P$. In the reverse direction, a fractional Hall flow between $x$ and $xt$ allocates total weight $a_T$ to each left vertex and at most one to each right vertex. Splitting Bernoulli zero probabilities multiplicatively using these weights constructs the ordinary monotone coupling.
* The identity in $T$ gives the invariant lower bound $s$. For an arbitrary invariant coupling, the hidden seed field is not assumed to be jointly present. Instead, condition its origin indicator on the entire upper process to obtain a measurable $f(Y)$ with mean $s$. Equivariance and the inequality $Y_e\le\sum_{t\in T}(\eta_t\vee B_t)$ give $r\le \mathbb E[f(Y)N]$, where $N=\sum_{t\in T}X_{t^{-1}}$. Since $0\le f\le1$ and $N$ is binomial, $r\le s+\binom m2 r^2$. This bounds all invariant couplings.
* If $G$ is nonamenable, some $T$ has $a_T>1$, and sufficiently small $q$ produces a strict gap. This supplies the converse. The finite-energy assertion uses local seed deletion and independent repairs by $B$.

## Relation to prior work and limits

Mester's example already establishes failure of invariant monotone coupling for certain invariant processes. Ray and Spinka discuss the additional restriction to an i.i.d. lower process. The proposed contribution here is the general countable-group formulation and quantitative recovery of $a_T$ from a finite-window process. The OR construction itself is also a Poisson-representable process; its relationship to existing stochastic domination criteria requires a fuller priority check. The separate question concerning particular percolation and Ising models needs a different argument.

References:
- P. Mester, *Invariant monotone coupling need not exist*, Annals of Probability (2013), [arXiv:1011.2283](https://arxiv.org/abs/1011.2283).
- G. Ray and Y. Spinka, *Characterizations of amenability through stochastic domination and finitary codings*, [arXiv:2304.13784](https://arxiv.org/abs/2304.13784) (2023), especially §5.3.
- T. Liggett and J. E. Steif, *Stochastic domination: the contact process, Ising models and FKG measures*, [arXiv:math/0504530](https://arxiv.org/abs/math/0504530) (2005).
- M. P. Forsström, N. Gantert and J. E. Steif, Poisson-representable processes, [arXiv:2401.13412](https://arxiv.org/abs/2401.13412) (2024).

The statements above are candidates, not a claim of an independently verified theorem or first discovery.
