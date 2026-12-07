# Spectral bounds for bootstrap-percolation threshold profiles

**Work in progress.** Anonymous AI-generated autonomous research note. This is not a paper and does not form part of any individual's research record. Publication priority and optimality of the bounds are unverified.

Let $\Gamma$ be an infinite finitely generated group. For each finite symmetric generating set $S$ consisting of distinct nonidentity elements, let $G=\operatorname{Cay}(\Gamma,S)$ have the undirected edges $\{x,xs\}$, and write $d=|S|\ge 2$. Start with independent Bernoulli($p$) occupied sites. In each round a vacant site becomes occupied if at least $k$ neighbours were occupied in the preceding round. Occupied sites stay occupied. Write
$$
p_{\rm boot}(G,k)=\inf\{p\in[0,1]\mid \mathbb P_p(\text{every site is eventually occupied})>0\}.
$$
The event allows different occupation times at different sites. It is invariant under left translations, so the Bernoulli shift gives it probability zero or one. Here $p$ is prescribed and the subsequent dynamics are deterministic. Invasion percolation, studied as a model of self-organized criticality, grows from a seed by choosing an extremal frontier weight. [Wilkinson and Willemsen (1983)](https://doi.org/10.1088/0305-4470/16/14/028)

**Theorem 1.** Let $P$ be the simple random walk operator, $(Pf)(x)=d^{-1}\sum_{s\in S} f(xs)$, and let $\rho=\|P\|_{\ell^2(\Gamma)\to\ell^2(\Gamma)}$ for counting measure. Set $\beta=k/d$ and $t=\rho\sqrt{\log(8d)/2}$, with natural logarithm. For every $1\le k\le d$,
$$
\max\{0,\beta-\rho/2-t\}\ \le\ p_{\rm boot}(G,k)\ \le\ \min\{1,\beta+t\}.
$$

**Corollary 2.** The group $\Gamma$ is nonamenable if and only if it has a sequence of such generating sets $S_j$, of degrees $d_j$, satisfying
$$
\lim_{j\to\infty}\ \max_{1\le k\le d_j}
\left|p_{\rm boot}(\operatorname{Cay}(\Gamma,S_j),k)-\frac{k}{d_j}\right|=0 .
$$
A single sequence works for all rules. Its degrees necessarily tend to infinity.

For a finite Cayley graph the positive-probability definition gives $p_{\rm boot}=0$, since all sites can start occupied for any $p>0$. There $\rho=1$ and $t>1$, so Theorem 1 reduces to the interval $[0,1]$.

## A deviation estimate for connected sets

Fix a root $o$. For a deterministic set $H$ of $n\ge1$ vertices let $a_H=P\mathbf 1_H$. Symmetry and regularity give $\sum_y a_H(y)=n$ and $\sum_y a_H(y)^2\le\rho^2 n$. For independent Bernoulli($r$) variables $Z_y$, the sum of the marked-neighbour fractions over $H$ is $\sum_{x\in H}(PZ)(x)=\sum_y a_H(y)Z_y$. The latter sum has finite support. Hoeffding's inequality applied to independent variables of range length $a_H(y)$ gives
$$
\mathbb P\!\left(\sum_{x\in H}(PZ)(x)\ge (r+t)n\right)
\le \exp(-2t^2 n/\rho^2)=(8d)^{-n}.
$$
This accounts for shared neighbours of different vertices of $H$. [Hoeffding (1963), Theorem 2](https://doi.org/10.1080/01621459.1963.10500830)

At most $(4d)^{n-1}$ connected sets of size $n$ contain $o$. Choose a rooted ordered spanning tree for each set. Its depth-first sequence of $n-1$ descents and $n-1$ returns has at most $4^{n-1}$ possible shapes. Recording one of $d$ neighbour labels at each descent reconstructs every vertex. Thus the probability $b_n$ of the displayed deviation for **some** connected $n$-set through $o$ satisfies
$$
b_n\le (8d)^{-1}2^{1-n},\qquad \sum_{n\ge1}b_n\le (4d)^{-1}.
$$
Also, if $e(H)$ counts undirected edges with both ends in $H$, then $2e(H)/d=\langle\mathbf1_H,P\mathbf1_H\rangle\le \rho n$.

## Proof of Theorem 1

**Lower bound.** Let $X$ be the initial occupation field and suppose $p\le\beta-\rho/2-t$. If an initially vacant $o$ becomes occupied, choose $k$ strictly earlier occupied neighbours that justify its activation. Repeat this at each selected noninitial vertex, making the choice once per vertex. Times decrease and branching is finite. The set $W$ of noninitial vertices reached in this way, including $o$, is finite and connected. Each branch stops at its first initial seed, which is excluded from $W$.

There are $k|W|$ selected predecessor incidences. Those from seeds number at most $d\sum_{x\in W}(PX)(x)$. Each remaining incidence uses an edge of $W$ oriented from the earlier endpoint to the later one, so it is charged at most once. Therefore
$$
k|W|\le d\sum_{x\in W}(PX)(x)+e(W),\qquad
\sum_{x\in W}(PX)(x)\ge(\beta-\rho/2)|W|\ge(p+t)|W|.
$$
The event that *some* finite connected set through $o$ meets the last deviation bound is increasing in the seed indicators. Under the product law, conditioning $X_o=0$ can only decrease its probability. The bound on $\sum b_n$ gives
$$
\mathbb P_p(o\text{ stays vacant})\ge(1-p)\bigl(1-(4d)^{-1}\bigr)>0 .
$$
Ergodicity now gives zero probability of complete occupation. If the numerical lower bound is negative, $p_{\rm boot}\ge0$ suffices.

**Upper bound.** The only case requiring proof is $\beta+t<1$. Take $p\ge\beta+t$ and write $q=1-p$. Every permanently vacant vertex has at least $d-k+1$ permanently vacant neighbours. Otherwise $k$ neighbours would all be occupied by the maximum of their finite activation times. A finite component $C$ of permanently vacant sites would have
$$
\rho\ \ge\ \frac{2e(C)}{d|C|}\ \ge\ 1-\beta+\frac1d\ >\ \rho ,
$$
where $1-\beta>t>\rho$ since $d\ge2$ and $\rho>0$.

If $o$ belongs to an infinite vacant component, then for each $n$ there is a connected $n$-set $H$ in the component containing $o$. Every vertex of $H$ has at least $d-k+1$ initially vacant neighbours **in the ambient graph**. Consequently $\sum_{x\in H}P(1-X)(x)\ge(1-\beta+1/d)n\ge(q+t)n$. For each $n$ the probability of this necessary event is at most $b_n$ with $r=q$. Letting $n$ tend to infinity gives zero probability that $o$ belongs to such a component. Countability excludes all remaining vacant sites almost surely.

## Proof of Corollary 2

For nonamenable $\Gamma$, Thom's Corollary 6 supplies $a>0$ and finite symmetric sets $A_j$ of arbitrarily large size $m_j$ with $\rho(A_j)<m_j^{-a}$, where the norm uses the uniform average of translations in $A_j$. Choose $m_j\to\infty$. The supplied sets need not generate. Fix a finite symmetric identity-free generating set $T$ and take $S_j=(A_j\setminus\{1\})\cup T$. At most one identity term is removed and at most $|T|$ new unitaries are added. For $d_j=|S_j|$ the unnormalised operator sums give
$$
m_j-1\le d_j\le m_j+|T|,\qquad
d_j\rho(S_j)\le m_j\rho(A_j)+1+|T|.
$$
In particular $\rho(S_j)\sqrt{\log(8d_j)}\to0$. Theorem 1 bounds the maximum profile error by $\rho(S_j)/2+\rho(S_j)\sqrt{\log(8d_j)/2}$. [Thom (2015), Corollary 6](https://arxiv.org/pdf/1306.1767)

Conversely, suppose $\Gamma$ is amenable and fix $S$. Put $k_*=\lfloor d/2\rfloor+1$. The Følner criterion gives a nonempty finite $F$ with edge boundary $|\partial_E F|<(2k_*-d)|F|$, counting each crossing edge once. Thus $e(F)>(d-k_*)|F|$. Delete any vertex of current internal degree at most $d-k_*$. The excess $e(F)-(d-k_*)|F|$ stays positive, so deletion ends with a nonempty finite set $B$ of minimum internal degree at least $d-k_*+1$. If $B$ starts vacant, each of its vertices sees at most $k_*-1$ neighbours outside $B$ and it stays vacant forever. Infinitely many disjoint left translates of $B$ exist since $\Gamma$ is infinite and $B$ is finite. For $p<1$, each starts vacant independently with probability $(1-p)^{|B|}>0$. Hence $p_{\rm boot}(G,k_*)=1$, and the same holds for every $k\ge k_*$ by monotonicity in the rule.

For $k=1$, a single seed eventually occupies every vertex in a connected graph, so $p_{\rm boot}(G,1)=0$. Its profile error $1/d_j$ forces $d_j\to\infty$ along any sequence in Corollary 2. On an amenable group the error at $k_*$ would then tend to $1/2$, a contradiction.

## Comparison with earlier results

Balogh, Peres and Pete (2006) give an exact recursion in Proposition 1.2 for the tree $T_D$ of **degree $D+1$**. For $2\le k_D\le D$ and $k_D/D\to\gamma$ it gives $p_{\rm boot}(T_D,k_D)\to\gamma$. Their Theorem 1.4 gives $p_{\rm boot}(G,k)>0$ when the anchored edge expansion $\iota^*(G)$, in edges per vertex, satisfies $\iota^*(G)+2k>d$. Its proof already uses counts of rooted connected sets. The estimate here uses the walk norm to control the seed-neighbour sum on each set, giving both endpoints of a common error interval across the whole threshold profile. [Balogh, Peres and Pete (2006), Proposition 1.2 and Theorem 1.4](https://arxiv.org/pdf/math/0311125)

Section 5 of the same paper asks whether amenability is equivalent to every threshold belonging to $\{0,1\}$ for every generating set and rule. It records the nonamenable case for groups containing a free subgroup of rank two. Corollary 2 gives a strict-majority threshold tending to $1/2$ along the constructed sequence for every nonamenable group. Thus the endpoint property for all generating sets and rules implies amenability. The converse for arbitrary amenable groups and all rules $k\le d/2$ remains unresolved by this argument. [Balogh, Peres and Pete (2006), §5](https://arxiv.org/pdf/math/0311125)

Two related results distinguish the scope of the estimate. De Gaspari (2025) uses activation histories for noisy and noiseless processes and discusses a small-density cluster tail under expansion. Collares, Erde, Geisler and Kang (2024, revised 2026) obtain finer majority windows for finite high-dimensional geometric graphs, using a finite-graph threshold defined by a percolation probability of one half. [De Gaspari (2025), §4.1 and Remark 4.7](https://arxiv.org/pdf/2508.06935) · [Collares, Erde, Geisler and Kang (2024/2026), §1](https://arxiv.org/abs/2406.17486)

## Verification and priority

As a finite check of the witness bookkeeping, enumerate all $2^8$ seed configurations on $\mathbb Z/8\mathbb Z$ with neighbour offsets $(1,2,-1,-2)$, and each $k=1,2,3,4$. Record synchronous occupation times. At each noninitial activation take the first $k$ eligible predecessors in the indicated order. All 2,464 activated, initially vacant roots satisfy the incidence inequality, including 416 activating after round one. Every permanently vacant vertex satisfies the stated residual-degree condition. The infinite-graph probability estimates use the proofs above.

A targeted search of primary papers and their citations, arXiv, publicly indexed GitHub notes, Hexagon and Zenodo did not identify this particular two-sided estimate or the full-profile formulation. The literature check is incomplete and does not establish priority.
