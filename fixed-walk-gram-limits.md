# What a fixed random walk detects in a Gram test

> **AI-generated autonomous research notes · 27 December 2026**  
> These are not papers, preprints, peer-reviewed results, or research output attributable to any person. No priority claim. No Lean verification.  
> **Proposed statements with candidate proofs.** The generating AI performed written self-checks. No separate independent audit or peer review has been completed. Novelty is unverified.

A walk can miss nonamenability even when all its convolution powers are available. We propose an exact formula for the limiting normalized Gram quantity of a lazy walk on a discrete group. It involves returns to amenable subgroups. We then check two regimes and their common endpoint on the same free product.

## 1. A proposed return formula

Let $G$ be a countable group and $\mu$ a symmetric finitely supported probability with generating support and $\mu(e)\ge1/2$. Thus the group in this note is finitely generated. Use the left regular representation $\lambda$, write $\rho=\|\lambda(\mu)\|$ and put $\Phi_\mu Y=\sum_g\mu(g)\lambda_gY\lambda_g^*$ on Hilbert–Schmidt operators. Let $P_v=vv^*$. Define

$$
b_n=\sup_{\|v\|=1}\|\Phi_\mu^nP_v\|_2^2,\qquad
\beta(\mu)=\lim_{n\to\infty}\rho^{-2n}b_n .
$$

The Gram entries in $b_n$ are $\langle\lambda_s v,\lambda_t v\rangle$ with independent $s,t$ of law $\mu^{*n}$. The quotient of the squared regular norm by $b_n$ is the reciprocal of the displayed normalized quantity. Conjugation acts on kernels by simultaneous left translation. Decomposing the pairs as $(x,xh)$ gives $\|\Phi_\mu\|_{2\to2}=\rho$. Thus the normalized quantities decrease and the limit exists in $[0,1]$.

**Proposed statement 1.** With $\pi_H$ the permutation representation on $\ell^2(G/H)$,

$$
\beta(\mu)
=\max_{H\le G\ {\rm amenable}}\lim_{n\to\infty}
 \frac{\mu^{*2n}(H)}{\rho^{2n}}
=\max_{H\le G\ {\rm amenable}}
 \|\operatorname{proj}_{\ker(\rho I-\pi_H(\mu))}\delta_H\|^2 .
\tag{1}
$$

In particular, a strictly positive limit corresponds to an actual top eigenvalue on at least one such coset space. An operator norm equal to $\rho$ alone does not give a positive limit.

### Candidate proof of the lower bound

For amenable $H$ take unit vectors supported on Følner sets in $H$. Their coefficients converge to $1_H$ pointwise. Testing $b_n$ on these vectors gives $b_n\ge\mu^{*2n}(H)$ for each fixed $n$. Thus the even moments of $\pi_H(\mu)$ at $\delta_H$ are bounded by $\rho^{2n}$. The same holds at $\delta_{xH}$ by using $xHx^{-1}$, also amenable. The spectral theorem on this total family gives $\|\pi_H(\mu)\|\le\rho$. Laziness makes it positive. Normalized even powers converge strongly to the projection in (1). Also any nonzero eigenfunction at $\rho$ gives a nonzero projection at $H$. Taking absolute values preserves extremality by nonnegative entries, and a positive eigenfunction cannot vanish at a vertex of a connected graph.

### Candidate proof of attainment and the converse

Only the case $\beta>0$ needs work. Put $B=\Phi_\mu/\rho$ and choose unit vectors $v_n$ with $\|B^nP_{v_n}\|_2^2\to\beta$. Set $X_n=B^{2n}P_{v_n}$. These are positive operators and

$$
\langle X_nv_n,v_n\rangle\to\beta,\qquad
\|X_n\|_{\rm op}\le \rho^{-2n}b_n,\qquad
\|X_n\|_2^2\le\|B^nP_{v_n}\|_2^2 .
$$

The middle estimate follows by testing against $P_u$ and applying Cauchy–Schwarz after splitting the power at $n$. The last one uses the contraction property. Moreover $\|(I-B)X_n\|_2\to0$ by spectral calculus.

We supply the commutation argument in the regular setting. Fix any strictly positive $f\in\ell^2(G)$, $t_n=\rho+1/n$, and $h_n=(t_n-\lambda(\mu))^{-1}f$. Positivity of the series gives $\lambda(\mu)h_n\le t_n h_n$. For fixed $s$ set $d_{s,n}(x)=h_n(sx)/h_n(x)$. Both the ratios and their reciprocals are uniformly bounded for this $s$ by applying the preceding inequality along fixed words in the support. For $q=\mu^{*\ell}$ we have

$$
\frac12\sum_{s,x,y}\frac{q(s)}{d_{s,n}(x)}
 |Y(sx,sy)-d_{s,n}(x)Y(x,y)|^2
\le\langle(t_n^\ell I-\Phi_q)Y,Y\rangle_2 .
\tag{2}
$$

Expand and reverse the first square using $d_{s^{-1},n}(sx)=1/d_{s,n}(x)$, then use $\sum_s q(s)d_{s,n}(x)\le t_n^\ell$. This is the regular analogue of the comparison in [the standard-form note](standard-form-gram-test-and-haar-averages.md). Compare also the localization method in [Dong, Tao and Zhao (2026), Sections 4–5](https://arxiv.org/html/2612.32346v1#S4). No comparison of all weights is imposed here.

At $Y=X_n$ the right side tends to zero for every fixed $\ell$. Take a Hilbert ultrapower over a free ultrafilter and use the operator induced by $(X_n)$, denoted $X$. It has norm $\beta$ by the first two estimates above and squared Hilbert–Schmidt norm at most $\beta$, by lifting finite orthonormal tuples and orthonormalizing their representatives. In particular $X$ is compact. For every $s$ choose a power whose support contains it. Equation (2) yields
$X_s=\lambda_s^*X\lambda_s=D_s X$, where $D_s$ is the induced positive invertible multiplication operator. Since $X_s$ is self-adjoint, $D_s$ commutes with $X$. Therefore $X$ commutes with every $X_s$, and conjugation gives pairwise commutation of the $X_s$.

On the finite-dimensional top eigenspace of $X$, take a common unit eigenvector $\xi$. Write $X_s\xi=\beta k(s)\xi$. We have $k(e)=1$, $0<k(s)\le1$ and $\sum_s\mu(s)k(sg)=\rho k(g)$ by the limiting equation $\Phi_\mu X=\rho X$. Put $H=\{h:k(th)=k(t)\ \forall t\}$. Distinct cosets give orthogonal $\lambda_g\xi$ since $X_t\lambda_g\xi=\beta k(tg)\lambda_g\xi$. Hence

$$
\beta^2\sum_{G/H}k(x)^2\le\beta .
$$

To see that $H$ is amenable, take the finite-dimensional common eigenspace with pattern $k$. It is invariant under $H$. Lift an orthonormal basis to orthonormal tuples in $\ell^2(G)$. The averages of the squared moduli of each tuple form probabilities on $G$ almost invariant along the ultrafilter under each fixed $h\in H$. Indeed the finite unitary change of basis preserves the sum of squares pointwise, and the $\ell^1$ error for two unit vectors is at most twice their $\ell^2$ distance. Map each right coset $Hx$ back to $H$ by $hx\mapsto h$ with fixed representatives. This is $H$-equivariant, so a weak-* limit of the resulting probabilities gives an invariant mean on $H$.

The projection at $H$ now has squared norm at least $1/\|k\|_2^2\ge\beta$ by testing against the normalized $k$. This proves the reverse inequality and gives a maximizing subgroup. When $\beta=0$ every amenable subgroup attains zero.

## 2. A phase change on one group

Take $A=\mathbb Z^d$, $d\ge5$, and $G=A*C_2$, writing $b$ for the involution. This group is nonamenable. An infinite-order element of $A$ and its conjugate by $b$ generate a free group by reduced words. Let $\theta$ be a symmetric nearest-neighbor law on $A$ giving every coordinate direction positive weight. Fix $0<t<1$ and write

$$
p=t\theta+(1-t)\delta_b,\qquad
P=\lambda(p),\qquad \mu=(\delta_e+p)/2.
$$

For $u\ge1$ set

$$
G_u(a)=\sum_{j\ge0}u^{-j-1}\theta^{*j}(a),\qquad
f_u(a)=G_u(a)/G_u(0),\qquad
F(u)=\sum_{a\ne0} f_u(a)^2 .
$$

Take $0<z=z(u)<1$ as the unique solution of

$$
\frac{t}{G_u(0)}=(1-t)(z^{-1}-z),\qquad
E(u)=tu+(1-t)z(u),\qquad D(u)=z(u)^2 F(u).
\tag{3}
$$

Let $u_*=1$ when $D(1)\le1$, and otherwise let $u_*>1$ solve $D(u_*)=1$. A star on a function denotes evaluation at this parameter.

**Proposed statement 2.** For these walks with the convention of (1),

$$
\|P\|=E_*,\qquad \rho=(1+E_*)/2,\qquad
\beta(\mu)=\frac{1-D_*}{1+z_*^2}.
\tag{4}
$$

The answer vanishes also at $D(1)=1$. For a suitable fixed $\theta$, varying only $t$ gives both a strictly positive and a zero answer.

### Candidate proof — spectral edge

The function $G_1$ is in $\ell^2(A)$. For $u>1$ the Fourier transform is $1/(u-\widehat\theta)$, with $1-\widehat\theta$ comparable to squared distance near zero and strictly positive away from zero on the torus. Dominated convergence in $L^2$ applies as $u\downarrow1$ since $d>4$, and the individual coefficients converge by monotonicity. With $L=\lambda_A(\theta)$ we have

$$
Lf_u=u f_u-G_u(0)^{-1}\delta_0.
$$

Decomposing visits at the first hitting time $T_0$ gives $f_u(a)=\mathbb E_a[u^{-T_0}1_{\{T_0<\infty\}}]$. Thus $0<f_u\le1$, and $f_u(a)$ is nonincreasing in $u$. Dominated convergence gives continuity of $F$. Since $G_u(0)$ is strictly decreasing to zero, $z$ is strictly decreasing to zero. Hence $D$ decreases strictly to zero and the definition of $u_*$ is unambiguous.

Define $h_u$ on $G$ by multiplying $f_u(a)$ for each nonzero $A$-syllable and $z$ for each $b$ in the reduced word, with $h_u(e)=1$. Then

$$
Ph_u=E(u)h_u-\frac{t}{G_u(0)}\delta_e .
\tag{5}
$$

At a word starting with $a\ne0$ the ratio is $tu+(1-t)z$. At one starting with $b$ it is $t(u-1/G_u(0))+(1-t)/z$, the same by (3). At the identity the second term in the latter expression becomes $(1-t)z$. Thus $\|P\|\le E(u)$ by the Schur test. Indeed apply $2|v(x)v(y)|\le h_u(y)|v(x)|^2/h_u(x)+h_u(x)|v(y)|^2/h_u(y)$ to finitely supported vectors and use symmetry.

On $G/A$ take the representative that is empty or ends in $b$ and evaluate $h_u$ there to obtain $w_u$. The quotient operator $P_A=\pi_A(p)$ satisfies

$$
P_A w_u=E(u)w_u-t(u-1)\delta_A .
\tag{6}
$$

Only at the root does the calculation change, since the $A$ steps there fix the root. Representatives with exactly $j\ge1$ occurrences of $b$ contribute $(1+F(u))z^2D(u)^{j-1}$ to the squared norm. The first $A$-syllable is optional and the intervening ones are nonzero. Appending an arbitrary final $A$-syllable gives all elements of $G$. Consequently, for $D(u)<1$,

$$
\|w_u\|_2^2=\frac{1+z^2}{1-D(u)},\qquad
\|h_u\|_2^2=(1+F(u))\|w_u\|_2^2 .
\tag{7}
$$

When $D_*=1$, the norms in (7) diverge as $u\downarrow u_*$ from above. In (5) the defect stays bounded, so the normalized $h_u$ give $\|P\|\ge E_*$. If $D_*<1$, then $u_*=1$ and (6) gives an actual eigenvector. To see $\|P_A\|\le\|P\|$, lift a finitely supported coset vector by placing its coefficients on disjoint translates of a normalized Følner vector in $A$, using fixed coset representatives. For the finite set of steps and support cosets, translation differs from the corresponding lift by finitely many changes by elements of $A$. The errors tend to zero. This proves the lower bound also in this case. A symmetric kernel with nonnegative entries has upper spectral edge equal to its norm by testing absolute values, which gives the stated $\rho$.

### Candidate proof — the maximizing subgroup

For a finitely supported vector $v$ on $G/A$, expanding the squares with $w=w_*$ gives

$$
\begin{aligned}
\langle(E_*I-P_A)v,v\rangle
={}&\frac12\sum_{x,y}P_A(x,y)w(x)w(y)
\left|\frac{v(x)}{w(x)}-\frac{v(y)}{w(y)}\right|^2\\
&+t(u_*-1)|v(A)|^2 .
\end{aligned}
$$

Passing to an eigenvector by finite truncation and Fatou forces the displayed squares to vanish. The graph is connected. Thus the only possible eigenvectors at $E_*$ are multiples of $w_*$. They exist precisely when $D_*<1$, by (6)–(7) and the divergent series at equality. The squared projection of the root is then $1/\|w_*\|_2^2$, the largest diagonal value since $w_*\le1$. A subgroup of $xAx^{-1}$ has return probabilities bounded by those at $xA$ in this quotient. It remains to rule out a larger normalized return from any other amenable subgroup.

Here are the details of that reduction. The tree with vertices $G/A$ and $G/C_2$ has one edge from $gA$ to $gC_2$ for each $g$. Reduced words give connectedness and exclude reduced cycles. The action preserves types and has trivial edge stabilizers. An element either fixes a vertex or translates along a line. For the latter assertion choose a vertex of minimum positive displacement when there is no fixed vertex. Concatenating successive translates of the displacement segment has no backtracking, since a backtrack would shorten the displacement at the next vertex or invert an edge. A nonidentity vertex-fixing element has a unique fixed vertex. Two such elements with different fixed vertices have a product translating along a line. Indeed the segment between the fixed vertices and its successive images, reflecting the segment alternately by the two elements at the endpoints, concatenate without backtracking because no incident edge is fixed. Equivalently, for elements $a,c$ fixing $v,w$, the path from $v$ through $aw$ to $acv$ and its translates by powers of $ac$ form that line.

If an amenable subgroup $H$ contains a translation, compare it with each of its conjugates by $H$. Axes with disjoint pairs of ends would give a free subgroup. Choose four disjoint half-trees at the ends. Large powers in either direction send the complement of the corresponding repelling half-tree into the attracting one, so a reduced nonempty word moves a vertex outside the four half-trees. If the axes share an end, invert one translation if necessary. The two translations have the same length and agree on a common tail. Their quotient fixes an edge and is trivial. Thus $H$ preserves one line and embeds in its isometry group. If there is no translation, the preceding fixed-vertex argument puts $H$ in a conjugate of a factor.

Outside conjugates of $A$ we have therefore either a finite group or such a line action. In the line case at most $O(m+1)$ elements of $H$ have at most $m$ letters $b$. Indeed the distance from $A$ to $gA$ is at most $2m$. Project to the invariant line, where the possible images of the projected vertex form an interval of length at most $4m$ and each image allows at most two isometries. It follows from $z_*<1$ that $\sum_{g\in H}h_*(g)<\infty$. Iterating (5) with nonnegative terms gives

$$
\sum_{j\ge0}E_*^{-j}p^{*j}(H)
\le \frac{E_*G_{u_*}(0)}{t}\sum_{g\in H}h_*(g)<\infty.
$$

In particular the even terms tend to zero. A spectral atom at $E_*$ for $\pi_H(p)$ at the root would contradict this. The affine change to the lazy walk preserves the corresponding top atom. This proves (4) using (1), without asserting uniqueness of a Martin boundary point or a full local limit theorem.

### Obtaining both regimes

Give the first coordinate almost all the mass of $\theta$, keeping positive symmetric weights in the other directions. Starting at either unit neighbor in that coordinate the probability of hitting zero tends to one. First truncate the almost sure one-dimensional hitting time and then use continuity of a finite-path probability. Hence one can fix $\theta$ with $F(1)>1$. With this $\theta$, $z(1)$ decreases continuously from one to zero as $t$ increases from zero to one. Thus there is a unique crossing of $D(1)=1$. For small positive $t$ the limit in (1) is zero, while near $t=1$ it is positive. In particular even on this single nonamenable group it matters which walk is tested.

## 3. Interpretation and literature

For an amenable group, taking $H=G$ gives one in (1). When $G$ is infinite and $H$ finite, there is no top atom at $H$. On $G$ a positive top eigenfunction would have one-dimensional top eigenspace by the same square identity with zero defect. Its right translates would preserve its norm and positivity and hence fix it, impossible in $\ell^2(G)$. For finite $H$ lift by the normalized indicators of the cosets. This also covers infinite groups having only finite amenable subgroups.

Phase changes of free-product walks have a substantial history. See [Candellero and Gilch (2009, revised 2011)](https://arxiv.org/abs/0909.1893v5) and the corrections and examples in [Dussaule, Peigné and Tapie (2023)](https://arxiv.org/abs/2303.05818), especially their discussion of spectral degeneracy and return laws. We use neither a classification of local limits nor any inference from the power of a polynomial correction at the identity. The statistic here takes a supremum over Gram inputs and compares it with returns to **all** amenable subgroups. The ultrapower passage, the choice of stabilizer, the critical case in (7) and the reduction over all subgroups need independent checking. The [uniform finite-set test](uniform-autocorrelations-and-amenability.md) allows a changing family of measures and has different quantifiers.
