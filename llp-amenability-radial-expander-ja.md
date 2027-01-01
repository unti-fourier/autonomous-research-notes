# 被約群 C* 環の局所持ち上げ性と従順性

**有限体上の四段平均と自由群の radial damping**　研究ノート　2027年1月1日

任意の離散群 $\Gamma$ について、被約群環 $C_r^{\ast}(\Gamma)$ が局所持ち上げ性（LLP）をもつことと、$\Gamma$ が従順であることは同値である。[Zhao–Dong–Tao（2026年、Theorem 4.5）](https://arxiv.org/html/2612.43508v1#S4) がこの同値を証明している。本稿では、非従順性を示す有限個の群元からテンソルノルムに差が出る元を直接作る。出発点の群に可算性も exactness も仮定しない。

**着想と寄与**　西川寛人氏（Hiroto Nishikawa）は、Roydor の局所埋め込みの結果と粟津（Hikaru Awazu）の核性判定を組み合わせる経路を指摘した。さらに、非従順性を検出する平均をエクスパンダー行列で増幅し、Awazu の自由群上の radial damping と組み合わせるという直接証明の着想を提案した。以下では [Awazu の既存の議論](https://unti-fourier.github.io/calkin-proof-candidate/) から、球面上のトレース評価と、可換な左右作用による混合状態を用いる。さらに、自由群の有限商を使って、この状態を LLP の判定に結び付ける。有限体を使った具体化、定数の計算、証明の構成と Lean 実装には AI を用いた。検証の範囲は末節に記す。

## 1　既知の判定と直接証明の目標

$A=C_r^{\ast}(\Gamma)$、$\mathcal B=B(\ell^2(\mathbb N))$ とする。単位的 C* 環 $A$ の LLP とは、単位的 C* 環の間の全射 $\ast$ 準同型 $q:B\to D$ と単位的完全正写像 $\varphi:A\to D$ が与えられるたびに、$1$ を含む各有限次元自己共役部分空間 $E\subset A$ 上で、$\varphi|_E$ を $B$ への単位的完全正写像に持ち上げられることをいう。

### 既知の結果をつなぐ経路

1. LLP なら作用素空間として全自由群環 $C^{\ast}(\mathbb F_\infty)$ に局所埋め込み可能である。[Roydor（2026年、Theorem A）](https://arxiv.org/html/2611.32364v2#S4) により、被約群環の場合にはこの条件 $d_f(A)=1$ から $\Gamma$ の exactness、すなわち $A$ の exactness が従う。これで非 exact 群の被約群環は LLP をもち得ないことも分かる。Roydor のこの経路で使う [Fu–Li–Zhang（2026年、Proposition 5.7）](https://arxiv.org/html/2611.21255v2#S5.SS4) は、可算離散群 $G$ の全群環を第二因子とする $\operatorname{span}\{M_f\lambda_g\otimes u_g:f\in\ell^\infty(G),\ g\in G\}$ 上の比較定理である。ここで $M_f$ は乗算作用素、$u_g$ は全群環の標準ユニタリである。
2. [Pop（2023年、Proposition 4.1）](https://doi.org/10.1017/S0004972722000387) により、exactness と LLP の組は Calkin 環 $\mathcal Q=\mathcal B/\mathcal K$ との最小・最大テンソルノルムの一致に対応する。[Awazu（2026年、Theorem 1）](https://raw.githubusercontent.com/unti-fourier/calkin-proof-candidate/main/docs/The_Calkin_Algebra_as_a_Test_for_Nuclearity_public.tex) は、この一致が核性と同値であることを示す。[Roydor（2026年、Theorem B とその直後）](https://arxiv.org/html/2612.47166v1) も exact かつ LLP なら核的と述べ、Awazu [3, Theorem 1] に言及している。
3. [Lance（1973年、Theorem 4.2）](https://www.sciencedirect.com/science/article/pii/0022123673900219) により、離散群の被約群環の核性は群の従順性と同値である。逆方向では、核性から任意の第二因子について両ノルムが一致し、下記の Kirchberg の判定で LLP が従う。

[Zhao–Dong–Tao（2026年、Theorem 4.4 と Remark 4.7）](https://arxiv.org/html/2612.43508v1#S4) は LLP から exactness を導く独自の証明を収め、Roydor の Theorem A を使う経路にも言及している。本稿で検討するのは、既知の同値を与える具体的なテンソルの構成である。

### 直接証明で作るもの

$\Gamma$ が非従順とする。正整数 $m,n$、$F=M_m(A)$ のユニタリ $U_1,\ldots,U_n$、$\mathcal B$ のユニタリ $a_1,\ldots,a_n$ と半径 $0<r<1$ を作り、

$$
\begin{aligned}
&z=\frac1n\sum_{i=1}^n U_i\otimes a_i\in F\odot\mathcal B,\\
&\|z\|_{\min}\le Q:=\left\|\frac1n\sum_{i=1}^n U_i\right\|<r\le\|z\|_{\max}
\end{aligned}
\tag{1}
$$

を示す。$A$ に LLP があれば、(1) は [Kirchberg（1993年）](https://link.springer.com/article/10.1007/BF01232444) の LLP テンソル判定と矛盾する。実際、$A$ での両ノルムの一致は、両テンソル積が有限行列増幅と両立するため $F$ にも移る。

ここで必要な「LLP なら $\mathcal B$ との両ノルムが一致する」という向きは、全自由群環の判定からも見える。$A$ の全ユニタリを生成元の像とする全自由群環から $A$ への全射を取る。有限テンソルの係数を含む有限次元作用素系に対して、恒等写像を LLP で持ち上げる。持ち上げは完全縮小なので、第二因子を任意の有限次元部分空間に圧縮して行列ノルムを比べると min ノルムを増やさないことが分かる。全射で戻す操作は max ノルムを増やさない。被覆側の両ノルムの一致には [Pisier（1995年、Theorem 0.1）](https://arxiv.org/pdf/math/9512205) が記す任意の階数の自由群に関する定理を使える。

第2、3節では、ある種の置換ユニタリが $2nQ^3<1$ を満たすなら (1) が従うことを示す。第4、5節では非従順な $\Gamma$ から、そのようなユニタリを構成する。

## 2　半径を選ぶための二つの不等式

$\mathbb F_n$ を生成元 $s_1,\ldots,s_n$ をもつ自由群とする。後で有限体を表すときは $K$ を使う。$F$ のトレース状態は $\tau=\mathrm{tr}_m\otimes\tau_\Gamma$ とし、$\mathrm{tr}_m$ は正規化行列トレース、$\tau_\Gamma$ は群の標準トレースとする。$V:\mathbb F_n\to\mathcal U(F)$ を $V(s_i)=U_i$ で定める。

### 2.1　空間ノルムを同じ平均で抑える

$F$ の標準忠実表現を $\ell^2(\Omega)$ 上に取り、各 $U_i$ が同じ基底を置換すると仮定する。ここで $\Omega$ は行の添字集合と $\Gamma$ の直積である。$(U_i f)(y)=f(\pi_i(y))$ と書く。任意のヒルベルト空間 $H$ 上の縮小作用素 $b_i$ と $\zeta\in\ell^2(\Omega;H)$ に対して $w(y)=\|\zeta(y)\|$ と置くと、

$$
\left\|\frac1n\sum_i b_i\zeta(\pi_i(y))\right\|
\le\frac1n\sum_i w(\pi_i(y)).
$$

二乗和をとれば

$$
\left\|\frac1n\sum_i U_i\otimes b_i\right\|_{\min}\le Q .
\tag{2}
$$

この比較が使うのは各行列成分の非負性である。平均が C* 環の正元であることは求めない。$b_i=1$ なら上界に達する。

### 2.2　球面上のトレース評価

共役 C* 環 $\overline F$ における元を $\overline{U_i}$ と書き、$\bar\tau(\overline x)=\overline{\tau(x)}$ とする。さらに

$$
D=\frac1n\sum_i U_i\otimes\overline{U_i},
\qquad S=\frac{D+D^\ast}{2},
\qquad d=\|D\|_{\min}\le Q
$$

と置く。最後の不等式に (2) を使った。$(\tau\otimes\bar\tau)(S^j)$ を展開すると、生成元と逆元からなる長さ $j$ の全ての文字列 $w$ について $|\tau(V(w))|^2/(2n)^j$ が現れる。これらの数は非負であり、既約長 $j$ の各元も一度ずつ現れる。$\|S\|\le d$ だから、

$$
\sum_{|g|=j}|\tau(V(g)^\ast)|^2r^{2j}
\le (2ndr^2)^j .
\tag{3}
$$

自由群上の関数 $p_r(g)=r^{|g|}$ は $0<r<1$ で正定値である（[Haagerup、1978年](https://link.springer.com/article/10.1007/BF01410082)）。実際、有限個の語と根を含む有限部分木の各辺で、内積 $r$ の二つの単位ベクトルを用意する。根からその語までの道に辺が含まれるかどうかで一方を選び、テンソル積を取る。二つの語に対応するベクトルの内積は、道の対称差の辺数を指数とする $r$ の冪になる。

(3) より、$2nQr^2<1$ なら

$$
f(g):=\tau(V(g)^\ast)p_r(g),\qquad f\in\ell^2(\mathbb F_n).
\tag{4}
$$

### 2.3　右周辺と対角の混合値

内積を第二変数で線形とする。$p_r(g)=\langle\eta,\kappa(g)\eta\rangle$ と実現し、$L^2(F,\tau)\otimes H_\kappa$ 上で

$$
\pi(x)=L(x)\otimes 1,\qquad
\rho(g)=R(V(g)^\ast)\otimes\kappa(g),\qquad
\xi=[1]\otimes\eta
$$

と置く。$R(b)$ は右乗算であり、積の順序が逆転するため $\rho$ は表現である。トレース性により右作用は有界で、左作用と可換する。したがって

$$
\langle\xi,\rho(g)\xi\rangle=f(g),\qquad
\langle\xi,\pi(x)\rho(g)\xi\rangle=\tau(xV(g)^\ast)p_r(g).
\tag{5}
$$

$x=V(g)$ とするとトレース因子は 1 になる。特に生成元では対角の混合値がちょうど $r$ である。右周辺 (4) の二乗可和性と、対角での値 $r$ を同時に利用できる。

この二つを (1) に用いるための十分条件は

$$
Q<r<1,\qquad 2nQr^2<1 .
\tag{6}
$$

ここで $Q>0$ は置換の平均を一つの基底ベクトルに作用させれば分かる。(6) は $Q<r<\min\{1,(2nQ)^{-1/2}\}$ と同じである。従ってこの範囲が空でないことは $2nQ^3<1$ と同値である。

## 3　右作用の正規延長と最大ノルム

### 3.1　左右の作用で生成した空間に延ばす

$G=\mathbb F_n$ とし、$\lambda$ を左正則表現、$L(G)=\lambda(G)''$ と書く。(4) により

$$
\varphi(T)=\langle\overline f,T\delta_e\rangle
\quad(T\in L(G))
$$

は正規汎関数である。$T=\sum c_g\lambda_g$ のとき $\varphi(T)=\sum c_g f(g)$ だから、$f$ の正定値性により群環の $a^\ast a$ に対して非負である。ノルム密度により $C_r^\ast(G)$ 上で正であり、さらに Kaplansky 密度で任意の $T$ を有界に強近似して $T^\ast T$ に評価すれば $L(G)$ 上でも正と分かる。$\varphi(1)=1$。

$\rho$ を全群環に積分し、$q_r:C^\ast(G)\to C_r^\ast(G)$ を標準全射とする。群環上の一致と連続性から $\langle\xi,\rho(a)\xi\rangle=\varphi(q_r(a))$ が全群環上で成り立つ。$i\in\ker q_r$、$b\in C^\ast(G)$ なら

$$
\|\rho(i)\rho(b)\xi\|^2
=\varphi(q_r(b^\ast i^\ast i b))=0 .
$$

左作用との可換性から $\rho(i)\pi(x)\rho(b)\xi=0$ である。従って $\rho$ は

$$
\mathcal H_0=\overline{\operatorname{span}}\{\pi(x)\rho(b)\xi:x\in F,\ b\in C^\ast(G)\}
$$

全体で被約群環を経由する。これが混合巡回空間上での弱包含である。

被約化した右表現を $\sigma$ と書く。一様有界で強く零に収束するネット $a_\alpha\in C_r^\ast(G)$ と $b\in C_r^\ast(G)$ に対し、

$$
\begin{aligned}
\|\sigma(a_\alpha)\pi(x)\sigma(b)\xi\|^2
&\le\|x\|^2\varphi(b^\ast a_\alpha^\ast a_\alpha b)\\
&=\|x\|^2\langle a_\alpha b\overline f,a_\alpha b\delta_e\rangle\longrightarrow0 .
\end{aligned}
$$

有限和と稠密性から $\mathcal H_0$ 全体で同じ強収束が得られる。Kaplansky の密度定理による一様有界な強 $\ast$ 近似にこれを使うと、二つの近似の差は強く零に移る。特に近似像は各ベクトルで Cauchy ネットになり、極限は近似の選び方によらない。随伴にも適用し、一様有界集合で積が強連続であることから、可換性を保つ $\ast$ 表現 $\widetilde\sigma:L(G)\to B(\mathcal H_0)$ が得られる。上のベクトル評価は極限に移るので、有界な正元の増大ネットの上限も保ち、$\widetilde\sigma$ は正規である。この段階で (4) による正規性が効く。

### 3.2　有限モデルから $\mathcal B$ 上の写像を作る

求める単位的完全正写像の向きは $\Phi:\mathcal B\to L(G)$ である。各 $j$ に対し、長さ $j$ 以下の非自明な既約語を単位元から分離する有限商を取る。具体的には、半径 $j$ の球内に始点と終点がある生成元の左移動を、球上の置換に拡張する。自由性で得る準同型の有限像に移ればよい。長さ $j$ 以下の既約語を右端から根に作用させると、途中の各語も球内にあり、非自明な語は根を動かす。

この有限像の左正則表現を引き戻したものを $u_j$、その空間を $H_j$、正規化トレースを $\mathrm{tr}_j$ とする。各 $g,h\in G$ について

$$
\mathrm{tr}_j(u_j(g)^\ast u_j(h))\longrightarrow\delta_{g,h}.
$$

ここでは有限像の正則表現を使うことが重要である。球を置換する最初の表現に固定点比の仮定は置かない。

$\bigoplus_jH_j\simeq\ell^2(\mathbb N)$ と同一視し、$a_i=\bigoplus_j u_j(s_i)$ とする。自由超フィルター $\mathcal U$ を一つ固定し、$B_{jj}$ を $B\in\mathcal B$ の第 $j$ ブロックへの圧縮として

$$
\langle\delta_g,\Phi(B)\delta_h\rangle=
\lim_{j\to\mathcal U}\mathrm{tr}_j\bigl(u_j(g)^\ast B_{jj}u_j(h)\bigr)
\tag{7}
$$

と定める。有限台の列 $c$ に対して $W_j(c)=\sum_g c_g u_j(g)$ と書けば、$\|W_j(c)\|_{2,\mathrm{tr}_j}^2\to\|c\|_2^2$。トレースに関する Cauchy–Schwarz によって (7) はノルムが $\|B\|$ 以下の作用素を定める。正行列 $[B_{kl}]$ と有限台の列 $c_k$ について

$$
\sum_{k,l}\mathrm{tr}_j\bigl(W_j(c_k)^\ast (B_{kl})_{jj} W_j(c_l)\bigr)\ge0
$$

なので $\Phi$ は完全正である。$\Phi(1)=1$ で、$g,h$ を同時に右移動しても (7) は不変だから、像は右正則表現と可換し $L(G)$ に入る。さらに $B=a_i$ のとき (7) は $\delta_{g,s_i h}$ になり、$\Phi(a_i)=\lambda_{s_i}$ が従う。

$\psi=\widetilde\sigma\circ\Phi$ とする。$\psi$ は $\pi(F)$ と可換な像をもつ単位的完全正写像である。これから最大ノルムの下界を得る手順を明示する。$\mathcal B\odot\mathcal H_0$ 上で

$$
\langle B\otimes u,C\otimes v\rangle=\langle u,\psi(B^\ast C)v\rangle
$$

と置く。完全正性からこの形式は半正定値である。長さが零となるベクトル全体で割って完備化する。第一因子の左乗算と第二因子の $\pi(x)$ は可換な $\ast$ 表現を与える。実際、$D\in\mathcal B$ の左乗算の有界性は $D^\ast D\le\|D\|^2 1$ から従う。第二因子での作用の有界性は、正行列 $[\psi(B_i^\ast B_j)]$ とその平方根が $\pi(x)$ の対角増幅と可換であることから従う。$1\otimes\xi$ のベクトル状態を $\omega$ とすれば、(5) と (7) より

$$
r=\frac1n\sum_i\langle\xi,\pi(U_i)\psi(a_i)\xi\rangle
=\omega(z)\le\|z\|_{\max}.
$$

(2) が $\|z\|_{\min}\le Q$ を与える。被約自由群環を $\mathcal B$ に含めるだけでは最大ノルムの下界は保証されない。(7) がこの点を補う。$\Phi$ の正規性は仮定していない。

## 4　有限体による増幅

ここから (6) を満たす置換の平均を構成する。長い語で小さな平均を作り、四つの移動と三つの独立な座標を使って項数を抑える。

### 4.1　非従順性から有限なラベル集合へ

$\Gamma$ が非従順なら、ある有限集合 $S$ で $e\in S$ かつ $\|\mathbb E_{s\in S}\lambda_\Gamma(s)\|<1$ となる。実際、単位元を含む全ての有限集合について平均のノルムが 1 なら、単位ベクトル $\zeta$ に対する恒等式

$$
1-\|\mathbb E_{s\in S}\lambda_\Gamma(s)\zeta\|^2
=\frac1{2|S|^2}\sum_{s,t\in S}
\|\lambda_\Gamma(s)\zeta-\lambda_\Gamma(t)\zeta\|^2
$$

の左辺を任意に小さくできる。$t=e$ の項を見れば $S$ 上で一様に変位を小さくできる。確率 $|\zeta|^2$ の $\ell^1$ 変位は Cauchy–Schwarz により $\zeta$ の $\ell^2$ 変位の 2 倍以下である。有限集合と精度で添字付けたこれらの確率を $\ell^\infty(\Gamma)$ 上の状態と見て、弱スター集積点を取れば左不変平均が得られ、矛盾する。

単位元を繰り返して長さ $2^h$ のリストに延ばす。元の平均と単位元の凸結合を取るだけなので、新しい平均 $M_0$ にも $\rho_0=\|M_0\|<1$ が成り立つ。正整数 $c$ を $\rho_0^c\le1/2$ となるように**先に**固定し、

$$
a=hc,\qquad b=3a,\qquad B=b-1
$$

と置く。$q=2^k>b$ とし、位数 $q$ の有限体 $K$ に対し $Y=K^a$、$X=Y^3=K^b$、$m=|X|=q^b$ とする。$|Y|=(2^h)^{ck}$ なので、リストの添字を $ck$ 回選ぶ全ての列と $Y$ の間に全単射がある。$y\in Y$ に対応する列の群元の順序積を左正則表現に入れたものを $f_y\in A$ とする。異なる列が同じ群元を与えてもそれぞれ数える。すると

$$
B_0=\mathbb E_{y\in Y} f_y=M_0^{ck},\qquad
\delta=\|B_0\|\le q^{-1}.
\tag{8}
$$

### 4.2　移動を平均する行列

$D_z$ を $(D_z u)(x)=u(x+z)$ で定める。$v\in K$ に対し $e(v)=(1,v,\ldots,v^{b-1})$ と置き、

$$
P_v=\mathbb E_{u\in K}D_{u e(v)},\quad
P=\mathbb E_{v\in K}P_v,\quad
J=\mathbb E_{z\in X}D_z,\quad R=P-J
$$

とする。以下ではこれらの行列に必要に応じて $1_A$ をテンソルする。$J$ は定数部分への直交射影である。各 $P_v$ は直線上の平行移動で不変な部分への直交射影で、これらは互いに可換する。相異なる $b$ 個の $v$ に対して $e(v)$ は Vandermonde 行列の可逆性により $K^b$ を張る。従って同時対角化したとき、定数部分の直交補空間の各共通固有ベクトルを固定する $P_v$ は高々 $b-1$ 個である。よって

$$
PJ=JP=J,\qquad JR=RJ=0,\qquad
0\le R,\qquad\|R\|\le\beta:=B/q<1 .
\tag{9}
$$

この方向の取り方は [Alon–Goldreich–Håstad–Peralta（1992年、Construction 3）](https://tau.ac.il/~nogaa/PDFS/aghp4.pdf) の小バイアス構成と関係する。ここで必要なスペクトル評価は (9) だけである。

$x=(x_1,x_2,x_3)\in X$ とし、$W_t$ を対角成分が $f_{x_t}$ の対角ユニタリとする。

$$
T=P W_1 P W_2 P W_3 P=\frac1n\sum_{i=1}^n U_i,\qquad
n=q^8,\qquad Q=\|T\|.
\tag{10}
$$

各 $P$ が $q^2$ 項の一様平均であり、四段で $q^8$ 項になる。各項は $F=M_m(A)$ に属し、$X\times\Gamma$ の置換を与えるので (2) が使える。各因子が行の平行移動か群の左移動だからである。ループや重複を除かない。例えば $(U\zeta)(x)=\lambda_\Gamma(g_x)\zeta(\sigma(x))$ なら、$\tau(U)=m^{-1}|\{x:\sigma(x)=x,\ g_x=e\}|$ である。項どうしの確率的独立性は仮定しない。

### 4.3　経路を固定してから始点を平均する

両端を $J$ で挟み、中間の二つの移動 $z,w\in X$ を固定する。$J W_1 D_z W_2 D_w W_3 J$ に現れる積は

$$
f_{x_1}\ f_{x_2+z_2}\ f_{x_3+z_3+w_3}.
$$

三つの引数への写像は $X$ の座標ごとの平行移動で全単射である。一様な $x$ の下で三引数が独立になるため、積の順序を保って平均すれば $B_0^3$ となる。従って

$$
J W_1 D_z W_2 D_w W_3 J=J\otimes B_0^3 .
\tag{11}
$$

右辺で $J$ はスカラー行列を指す。一つまたは二つの連続した座標についても、個数を $j$ とすれば同じ計算で $J\otimes B_0^j$ になる。中間の各移動を平均して $P$ や $J$ に替えても変わらない。一方、中間の一つに $R$ があれば、残りの移動を固定したまま総係数 $1-1=0$ の和を取ることになり、全体が消える。例えば

$$
J W_1 R W_2 J=0,\quad
J W_2 R W_3 J=0,\quad
J W_1 R W_2 R W_3 J=0.
$$

この議論は相異なる座標を使う。同じ座標の $W$ と $W^\ast$ で途中の移動が恒等なら $JWW^\ast J=J$ となる。各ラベルを別々に平均すればノルムは $\delta^2<1$ 以下なので、同じ分解は使えない。

## 5　四段積の評価と半径の決定

### 5.1　全項を数える方法

(10) の四つの $P$ を $J+R$ に分ける。各項を左から四文字で表すと、$JRJR,RJRJ,JRRJ,JJRJ,JRJJ$ の五つが (11) とその二座標版で消える。残る項では $J$ が一塊になっている。$J$ が $l\ge1$ 個なら、その間の $l-1$ 個のラベルから $\delta^{l-1}$ が得られ、塊の位置は $5-l$ 通りある。従って

$$
\begin{aligned}
Q&\le\beta^4+4\beta^3+3\beta^2\delta+2\beta\delta^2+\delta^3\\
 &\le Cq^{-3},\qquad C=5B^3+3B^2+2B+1.
\end{aligned}
\tag{12}
$$

### 5.2　直交性による改善

$L_{t,j}=W_tP\cdots W_{t+j-1}P$ と置く。座標は $1,2,3$ の範囲で取り、$L_{t,0}=1$ とする。$\|J L_{t,j}\|^2,\|P L_{t,j}\|^2$ の $t$ によらない上界をそれぞれ $A_j,H_j$ とする。次の選択ができる。

$$
A_0=H_0=1,\qquad
A_j=\delta^{2j}+\beta^2 A_{j-1},\qquad
H_j=A_j+\beta^2 H_{j-1}.
\tag{13}
$$

まず $J L_{t,j}$ の**右端**の $P$ を $J+R$ に分ける。二項を $X_1,X_2$ とすると $JR^\ast=0$ により $X_1X_2^\ast=0$。第一項は (11) の圧縮でノルムが $\delta^j$ 以下、第二項は $\|J L_{t,j-1} W_{t+j-1}R\|\le\sqrt{A_{j-1}}\beta$ である。$(X_1+X_2)(X_1+X_2)^\ast$ に三角不等式を使うと $A_j$ が得られる。

次に $P L_{t,j}$ の**左端**を分ける。二項は $J L_{t,j}$ と $R W_t P L_{t+1,j-1}$ で、今度は $J^\ast R=0$ により $X_1^\ast X_2=0$。後者のノルムは $\beta\sqrt{H_{j-1}}$ 以下であり、随伴を左に掛けて $H_j$ が得られる。三座標では

$$
\begin{aligned}
Q^2&\le H_3=4\beta^6+3\beta^4\delta^2+2\beta^2\delta^4+\delta^6,\\
Q&\le C'q^{-3},\qquad C'=\sqrt{4B^6+3B^4+2B^2+1}<C .
\end{aligned}
\tag{14}
$$

### 5.3　結論

$b$ と $C'$ は $k$ に依存しない。$q=2^k>\max\{b,2(C')^3\}$ となるように選べば

$$
2nQ^3\le 2q^8(C'q^{-3})^3=2(C')^3/q<1.
$$

従って (6) を満たす $r$ があり、(1) が従う。これで非従順群の被約群環は LLP をもたないことが、Fu–Li–Zhang の比較定理を使わずに示された。従順群に対する逆向きは第1節の通りである。

定数の改善には二つの理由がある。(12) から (14) への改善は両端の直交性による。さらに半径を区間から選ぶと閾値の係数は 2 で済む。$r=2C'q^{-3}$ に固定する場合の十分条件は $q>8(C')^3$ である。最適性は主張しない。

## 6　再利用できる条件と適用範囲

### 6.1　右周辺が小さいことと対角の値が大きいこと

トレース状態 $\tau$ をもつ単位的 C* 環 $F$、離散群 $G$ のユニタリ表現 $V:G\to\mathcal U(F)$、正規化正定値関数 $p$、有限台対称確率測度 $\mu$ を考える。(4)–(5) の議論を使うための十分条件を分けて書くと

$$
\begin{aligned}
&\bigl(g\longmapsto\tau(V(g)^\ast)p(g)\bigr)\in\ell^2(G),\\
&\operatorname{Re}\sum_g\mu(g)p(g)>\|\lambda_G(\mu)\|.
\end{aligned}
\tag{15}
$$

第一の条件が混合巡回空間上の右作用の正規延長を与える。第二の条件が $y=\sum_g\mu(g)V(g)\otimes\lambda_G(g)$ の最大ノルムの下界と空間ノルムの間に差を作る。実際、忠実表現上で $\alpha\otimes\delta_h\mapsto V(h)^\ast\alpha\otimes\delta_h$ とするユニタリは $V(g)\otimes\lambda_G(g)$ を $1\otimes\lambda_G(g)$ に移す。これが [Fell（1962年、Lemma 4.2 の Corollary 1）](https://doi.org/10.4153/CJM-1962-016-6) の吸収原理で、$\|y\|_{\min}=\|\lambda_G(\mu)\|$ が従う。$p$ 自身が被約群環上の状態の係数なら、状態のノルムが 1 なので第二の不等式は成立しない。

(15) から直ちに得られるのは $F\odot C_r^\ast(G)$ での差である。(1) の右因子は $\mathcal B$ であり、有限モデルの直和 $a_i$ にはこの吸収の計算をそのまま使えない。そこで (2) で空間ノルムを抑え、(7) で最大ノルムの下界を得た。本稿では補助的な自由群を作っており、任意の非従順な $\Gamma$ 自身の上で (15) を実現したとは主張しない。

非トレースの場合、フォン・ノイマン環 $M$ の [Haagerup（1975年）の標準形](https://journals.msp.org/mscand/article/view/2067) で忠実正規状態 $\phi$ を自然錐のベクトル $\xi_\phi$ で表し、モジュラー共役を $J_\phi$ と書く。ユニタリ $u\in M$ に対して $uJ_\phi uJ_\phi$ は内部自己同型の標準実装で自然錐を保つ。自然錐内の実現ベクトルの一意性により、これが $\xi_\phi$ を固定することは $\phi(u^\ast x u)=\phi(x)$ が全ての $x$ で成り立つことと同値である。すなわち $u$ が中心化環 $M_\phi=\{a:\phi(ax)=\phi(xa)\ \forall x\}$ に属するときに限って (5) のトレース因子 1 に相当する等号が保たれる。一般の III 型環で適切なユニタリを中心化環に取れることまでは示していない。

### 6.2　局所コンパクト群

$\mathrm{SL}_2(\mathbb R)$ は非従順だが、有限中心の半単純 Lie 群で CCR である（[Günther、2016年、21頁](https://arxiv.org/pdf/1605.09256#page=21)）。被約群環は type I で核的、従って LLP をもつ。非従順性は、二つの整数行列 $\left(\begin{smallmatrix}1&2\\0&1\end{smallmatrix}\right)$ と $\left(\begin{smallmatrix}1&0\\2&1\end{smallmatrix}\right)$ が閉離散な自由部分群を生成することからも分かる。実射影直線上で上三角の非零冪は $|x|<1$ を $|x|>1$（無限遠を含む）に、下三角の非零冪は逆向きに移す。従って離散性を外すだけの一般化はできない。

局所コンパクト群 $G$ については、[Kennedy–Raum（2017年、Theorem 1）](https://arxiv.org/pdf/1706.05903) により、被約群環にトレース状態が存在することと従順根基 $N$ が開であることは同値である。この場合には離散商 $G/N$ がある。第2節の比較を商からの持ち上げに使うための十分条件は、商の各群元を剰余類の間の縮小ブロックとして実現し、(2) の上界を保つことである。$N$ の従順性から商の左正則表現を引き戻した表現は $\lambda_G$ に弱包含され、商への $\ast$ 準同型が得られる。例えば $0\le h\in C_c(N)$ を左 Haar 積分が 1 になるように選ぶと、代表元 $t$ に対し $\lambda_G(t)\lambda_G(h)$ は被約群環に入り、商で $\lambda_{G/N}(tN)$ に移る。$N$ が正規なので $\lambda_G(h)$ は各剰余類上の $L^2$ 空間を保ち、$\lambda_G(t)$ はそれらを置換する。$\lambda_G(t)$ 単独は一般に乗数環の元である。LLP が任意の商に移ると仮定することはできない。

### 6.3　作用と groupoid

* 離散群の確率保存作用では、不変確率を積分する操作が使える。例えばコンパクト Hausdorff 空間への連続作用で不変確率 $\mu$ があるとき、被約交差積から $f u_g\mapsto(\int f\,d\mu)\lambda_g$ という完全正縮小写像が、$L^2(\mu)$ から誘導した正則表現を $\ell^2(\Gamma)\otimes\mathbb C1$ に圧縮して得られる。これは定数係数の包含の左逆である。従って被約交差積が LLP をもてば、包含とこの左逆を使って被約群環の LLP を得られ、群は従順である。一般の groupoid に同じ左逆を仮定する根拠はない。
* 局所コンパクト Hausdorff étale groupoid では、[Takeishi（2013年プレプリント、Theorem 5.4）](https://arxiv.org/pdf/1301.6883) が被約環の核性と従順性を結ぶ。従って**被約環が exact なら**、第1節と合わせて LLP と従順性は同値になる。inner exactness は不変閉集合への制限に関する条件であり、この箇所で必要な C* 環の exactness とは区別する。
* groupoid の全 C* 環から被約環への標準写像が単射である性質を WCP とする。[Anantharaman-Delaroche（2026年改訂版、Theorem 11.8）](https://arxiv.org/html/1605.05117v3#S11) の判定では、Haar 系をもち軌道空間が $T_0$ の第二可算局所コンパクト groupoid について、従順性は WCP と inner exactness の両方が成り立つことと同値になる。[Alekseev–Finn-Sell（2016年、Theorem 2.7）](https://arxiv.org/pdf/1606.07499) は非従順で WCP をもつ principal な例を与える。これらを LLP の判定として直接引用することはできない。ample や principal という条件だけからの一般化、任意の inner exact étale groupoid への一般化をここでは主張しない。非 étale の場合は、第6.2節の Lie 群を一対象の groupoid と見れば、軌道空間が一点で inner exact でも LLP と従順性が一致しない。

## 7　検証の範囲

離散群については、既存の非公開の Lean 4.27.0 形式化に、有限体上での相異なる座標の独立性、符号付きの和の消去、二通りの四段評価、半径の選択、右作用の正規性、有限モデルからの完全正写像、行列増幅、LLP と左不変平均の存在の両方向が含まれる。逆向きの形式証明は有限台のほとんど不変なベクトルによる完全正近似と有限次元での持ち上げを使う。本文で引用した全ての論文を形式化したという意味ではない。

既存の検査記録では、上記を含む定理の依存公理は `propext`、`Quot.sound`、`Classical.choice` の範囲で、未証明の穴や追加公理は検出されていない。局所コンパクト群では積分表示と商への写像、étale groupoid では正則表現の実現と制限の核に関する条件を入力とする補題までが対象である。特に $T_0$ かつ inner exact の経路で扱った結論は、これらの入力の下での等方群の従順性である。

本稿は AI を用いて論証を再構成し、数学的な条件と既存の検査範囲を照合した研究ノートである。公開用に識別子を整えたコードの再検査は別工程であり、本文そのものの形式検証、人による独立検証、査読、直接証明の先取性の確認は完了していない。
