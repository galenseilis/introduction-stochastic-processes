# Random Variables and Modes of Convergence

A probability space $(\Omega,\mathcal{F},\mathbb{P})$ models randomness only through measurable maps $X:\Omega\to\mathbb{R}$ called random variables, and every probabilistic question is phrased in terms of the laws these maps induce. This chapter develops the two pillars needed for everything that follows: independence and the several inequivalent modes of convergence. It presupposes the toolkit of [Measure Theory for Probability](./measure-theoretic-probability.md); conditional expectation is recalled inline, with the full treatment in [Conditional Expectation](./conditional-expectation.md). The modes developed here feed the martingale limit theorems of Part II and the ergodic theorems of Part VI.

## Random variables and generated σ-algebras

**Definition 1 (Random variable; random element).** Let $(\Omega,\mathcal{F},\mathbb{P})$ be a probability space and $(E,\mathcal{E})$ a measurable space. A map $X:\Omega\to E$ is a *random element with values in $(E,\mathcal{E})$* if $X^{-1}(B)\in\mathcal{F}$ for every $B\in\mathcal{E}$. A random element with values in $(\mathbb{R},\mathcal{B}(\mathbb{R}))$ is a *random variable*. It is *integrable* if $\mathbb{E}|X|<\infty$, *square integrable* if $\mathbb{E}X^2<\infty$, and *bounded* if $|X|\le C$ a.s. for some constant $C$.

The collection $\sigma(X)=\{X^{-1}(B):B\in\mathcal{E}\}$ is a σ-algebra, and $X$ is $\sigma(X)$-measurable.

**Lemma 2 (Minimality of the generated σ-algebra).** Let $X:\Omega\to E$ be measurable with respect to a σ-algebra $\mathcal{G}\subseteq\mathcal{F}$. Then $\sigma(X)\subseteq\mathcal{G}$. Hence $\sigma(X)$ is the smallest σ-algebra on $\Omega$ with respect to which $X$ is measurable.

*Proof.* The collection $\{X^{-1}(B):B\in\mathcal{E}\}$ is a σ-algebra: $X^{-1}(E)=\Omega$, $X^{-1}(B^c)=(X^{-1}(B))^c$, and $X^{-1}(\bigcup_n B_n)=\bigcup_n X^{-1}(B_n)$. If $X$ is $\mathcal{G}$-measurable then every $X^{-1}(B)$ belongs to $\mathcal{G}$, hence $\sigma(X)\subseteq\mathcal{G}$. ∎

**Definition 3 (Law and distribution function).** Let $X$ be a random element with values in $(E,\mathcal{E})$. The *law* (or *distribution*) of $X$ is the pushforward measure $\mu_X=\mathbb{P}\circ X^{-1}$, that is, $\mu_X(B)=\mathbb{P}(X\in B)$. In the real-valued case the *distribution function* $F_X(x)=\mathbb{P}(X\le x)=\mu_X((-\infty,x])$ determines $\mu_X$ on $\mathcal{B}(\mathbb{R})$: intervals $(a,b]$ with $a,b$ continuity points of $F_X$ are determined by $F_X$, such intervals generate $\mathcal{B}(\mathbb{R})$, and uniqueness follows from the π-system lemma (Lemma 5 below). A distribution function is nondecreasing and right-continuous. By the change-of-variables theorem, $\mathbb{E}[g(X)]=\int_E g\,d\mu_X$ for every nonnegative measurable $g$ and, when $\mathbb{E}|g(X)|<\infty$, for every Borel $g$.

## Independence

**Definition 4 (Independence of random elements).** A family $\{X_i\}_{i\in I}$ of random elements, $X_i$ taking values in $(E_i,\mathcal{E}_i)$, is *independent* if for every finite subset $J\subseteq I$ and all $B_j\in\mathcal{E}_j$, $j\in J$,
$$\mathbb{P}\Big(\bigcap_{j\in J}\{X_j\in B_j\}\Big)=\prod_{j\in J}\mathbb{P}(X_j\in B_j).$$
Equivalently, the sub-σ-algebras $\sigma(X_i)$, $i\in I$, satisfy $\mathbb{P}(\bigcap_{j\in J}A_j)=\prod_{j\in J}\mathbb{P}(A_j)$ for all $A_j\in\sigma(X_j)$ and finite $J$. *Pairwise independence* requires the identity only for pairs $|J|=2$. For integrable $X,Y$, *uncorrelated* means $\mathbb{E}[XY]=\mathbb{E}X\,\mathbb{E}Y$; independence implies uncorrelatedness, and the converse fails badly: $X$ uniform on $\{-1,0,1\}$ and $Y=X^2$ are uncorrelated, though $Y$ is a function of $X$.

**Lemma 5 (π-system lemma).** Let $\mathcal{P}$ be a π-system (a family closed under pairwise intersections) in a set $\Omega$, and let $\mu_1,\mu_2$ be two probability measures on $\sigma(\mathcal{P})$ that agree on $\mathcal{P}$. Then $\mu_1=\mu_2$ on $\sigma(\mathcal{P})$.

*Proof.* Let $\mathcal{L}=\{A\in\sigma(\mathcal{P}):\mu_1(A)=\mu_2(A)\}$. Then $\Omega\in\mathcal{L}$; if $A,B\in\mathcal{L}$ with $A\subseteq B$ then $\mu_i(B\setminus A)=\mu_i(B)-\mu_i(A)$, so $B\setminus A\in\mathcal{L}$; and if $A_n\uparrow A$ with $A_n\in\mathcal{L}$ then $\mu_i(A)=\lim_n\mu_i(A_n)$, so $A\in\mathcal{L}$. Thus $\mathcal{L}$ is a λ-system containing $\mathcal{P}$, and the Dynkin π–λ theorem gives $\sigma(\mathcal{P})\subseteq\mathcal{L}$. ∎

**Proposition 6 (Independence from generators).** For each $i\in I$ let $X_i$ be a random element with values in $(E_i,\mathcal{E}_i)$, and let $\mathcal{P}_i$ be a π-system with $\sigma(\mathcal{P}_i)=\mathcal{E}_i$. Suppose the $\mathcal{P}_i$-preimages are independent: $\mathbb{P}(\bigcap_{j\in J}X_j^{-1}(C_j))=\prod_{j\in J}\mathbb{P}(X_j^{-1}(C_j))$ for every finite $J\subseteq I$ and all $C_j\in\mathcal{P}_j$. Then $\{X_i\}_{i\in I}$ is independent.

*Proof.* Fix a finite $J\subseteq I$ and put $\nu_j=\mathbb{P}\circ X_j^{-1}$. The joint law $\mu$ of $(X_j)_{j\in J}$ on $\bigotimes_{j\in J}\mathcal{E}_j$ is a probability measure, and the hypothesis says $\mu=\bigotimes_{j\in J}\nu_j$ on the rectangles $\prod_{j\in J}C_j$ with $C_j\in\mathcal{P}_j$. These rectangles form a π-system (a finite intersection is a rectangle of intersections) generating $\bigotimes_{j\in J}\mathcal{E}_j$, since each $\mathcal{P}_j$ generates $\mathcal{E}_j$. By Lemma 5, $\mu=\bigotimes_{j\in J}\nu_j$ on the whole product σ-algebra, i.e. $(X_j)_{j\in J}$ are independent. ∎

**Counterexample 7 (Pairwise is not mutual independence).** Let $X$ be a Rademacher variable, $\mathbb{P}(X=1)=\mathbb{P}(X=-1)=1/2$, and set $X_1=X$, $X_2=X$, $X_3=-X$. Any two of the variables are independent: for instance $\mathbb{P}(X_1=1,X_2=-1)=0=\mathbb{P}(X_1=1)\mathbb{P}(X_2=-1)$, the remaining cases being similar. But $\mathbb{P}(X_1=1,X_2=1,X_3=1)=0\ne 1/8$, so the family is not independent: pairwise independence is strictly weaker than mutual independence.

Independence of infinitely many real random variables is checked through Proposition 6 applied to half-lines (a π-system generating $\mathcal{B}(\mathbb{R})$): a family of real random variables is independent if and only if
$$\mathbb{P}(X_1\le x_1,\dots,X_n\le x_n)=\prod_{i=1}^n F_{X_i}(x_i)\qquad\text{for all }x_1,\dots,x_n\in\mathbb{R},$$
that is, if and only if the joint distribution function factorizes into the marginals; the analogous consistency requirement for processes is treated in [Constructing Processes](./construction-of-processes.md).

## The Borel–Cantelli lemmas

**Theorem 8 (First Borel–Cantelli lemma).** Let $(\Omega,\mathcal{F},\mathbb{P})$ be a probability space and $(A_n)_{n\ge1}$ events with $\sum_{n\ge1}\mathbb{P}(A_n)<\infty$. Then $\mathbb{P}(A_n \text{ i.o.})=0$, where $A_n\text{ i.o.}=\bigcap_{m\ge1}\bigcup_{n\ge m}A_n$ is the event that $A_n$ occurs infinitely often.

*Proof.* For fixed $m$, $\mathbb{P}(A_n\text{ i.o.})\le\mathbb{P}(\bigcup_{n\ge m}A_n)\le\sum_{n\ge m}\mathbb{P}(A_n)$ by countable subadditivity, and the right-hand side is the tail of a convergent series, hence tends to $0$ as $m\to\infty$. ∎

**Theorem 9 (Second Borel–Cantelli lemma).** Let $(A_n)_{n\ge1}$ be *independent* events with $\sum_{n\ge1}\mathbb{P}(A_n)=\infty$. Then $\mathbb{P}(A_n\text{ i.o.})=1$.

*Proof.* The complement of $A_n$ i.o. is $\bigcup_{m\ge1}\bigcap_{n\ge m}A_n^c$; we show it is null. For fixed $m$, independence gives, for every $N\ge m$,
$$\mathbb{P}\Big(\bigcap_{n=m}^N A_n^c\Big)=\prod_{n=m}^N\big(1-\mathbb{P}(A_n)\big)\le\exp\Big(-\sum_{n=m}^N\mathbb{P}(A_n)\Big),$$
using $1-x\le e^{-x}$ for $x\in[0,1]$. Letting $N\to\infty$ and using that the series diverges, $\mathbb{P}(\bigcap_{n\ge m}A_n^c)=0$ for every $m$. A countable union of null sets is null. ∎

Under independence the two lemmas are exact converses. Without independence neither converse holds: taking $A_n=A$ for all $n$ with $0<\mathbb{P}(A)<1$ gives $\sum\mathbb{P}(A_n)=\infty$ but $\mathbb{P}(A_n\text{ i.o.})=\mathbb{P}(A)<1$, and disjoint events with $\mathbb{P}(A_n)=1/n$ give $\sum\mathbb{P}(A_n)=\infty$ yet $\mathbb{P}(A_n\text{ i.o.})=0$ by Theorem 8.

## Kolmogorov's zero–one law

**Definition 10 (Tail σ-algebra).** Let $(X_n)_{n\ge1}$ be independent random elements. The *tail σ-algebra* is
$$\mathcal{T}=\bigcap_{m\ge1}\sigma(X_n:n\ge m).$$
An event in $\mathcal{T}$ is a *tail event*; a random variable measurable with respect to $\mathcal{T}$ is a *tail random variable*. A tail event lies in every σ-algebra of far-out coordinates, so it cannot depend on any finite initial segment.

**Theorem 11 (Kolmogorov zero–one law; Kolmogorov, 1933).** Every tail event of an independent sequence has probability $0$ or $1$; equivalently, every tail random variable is almost surely constant.

*Proof.* Let $A\in\mathcal{T}$ and $\mathcal{G}_n=\sigma(X_1,\dots,X_n)$. Since $A\in\sigma(X_m: m\ge n+1)$ for every $n$, the event $A$ is independent of $\mathcal{G}_n$, being determined by $(X_m)_{m>n}$ whereas $\mathcal{G}_n$ is determined by $(X_m)_{m\le n}$. Recall that the conditional expectation $\mathbb{E}[Z\mid\mathcal{G}]$ is the a.s. unique $\mathcal{G}$-measurable $W$ with $\mathbb{E}[W H]=\mathbb{E}[ZH]$ for all bounded $\mathcal{G}$-measurable $H$ (see [Conditional Expectation](./conditional-expectation.md)); independence says $\mathbb{E}[\mathbf{1}_A H]=\mathbb{P}(A)\mathbb{E}[H]$ for such $H$, that is,
$$\mathbb{E}[\mathbf{1}_A\mid\mathcal{G}_n]=\mathbb{P}(A)\quad\text{a.s. for every }n.$$
Also $A\in\mathcal{T}\subseteq\sigma(X_1,X_2,\dots)=\mathcal{G}_\infty$, where $\mathcal{G}_\infty=\sigma\big(\bigcup_n\mathcal{G}_n\big)$, and Lévy's upward theorem gives $\mathbb{E}[\mathbf{1}_A\mid\mathcal{G}_n]\to\mathbb{E}[\mathbf{1}_A\mid\mathcal{G}_\infty]=\mathbf{1}_A$ almost surely. Hence $\mathbf{1}_A=\mathbb{P}(A)$ a.s., forcing $\mathbb{P}(A)\in\{0,1\}$. The equivalent assertion follows since $\{X\in B\}$ is a tail event for every Borel $B$ when $X$ is tail measurable. ∎

Typical tail events are $\{\limsup_n X_n=\infty\}$, $\{X_n \text{ converges in } \mathbb{R}\}$, and $\{\limsup_n \frac{1}{n}\sum_{k\le n}X_k\ge c\}$. The zero–one law is the prototype for later zero–one laws (exchangeable sequences, Gaussian processes).

## Modes of convergence

**Definition 12 (Modes of convergence).** Let $(X_n)_{n\ge1}$ and $X$ be random variables on $(\Omega,\mathcal{F},\mathbb{P})$ with values in $\mathbb{R}^d$ (for the $L^p$ mode the values lie in $\mathbb{R}^d$ or a separable Banach space).

- $X_n\to X$ *almost surely* ($X_n\to X$ a.s.) if $\mathbb{P}(\{\omega: X_n(\omega)\to X(\omega)\})=1$.
- $X_n\to X$ *in probability* if $\mathbb{P}(|X_n-X|>\varepsilon)\to0$ for every $\varepsilon>0$.
- $X_n\to X$ *in $L^p$*, $p\ge1$, if $\mathbb{E}|X_n-X|^p\to0$; this presupposes $X_n,X\in L^p$.
- $X_n\to X$ *in distribution* (weakly), written $X_n\Rightarrow X$, if $\mathbb{E}[g(X_n)]\to\mathbb{E}[g(X)]$ for every bounded continuous $g:\mathbb{R}^d\to\mathbb{R}$. This is equivalent to $F_{X_n}(x)\to F_X(x)$ at every continuity point $x$ of $F_X$ (Proposition 13; the converse is a standard regularity argument, Durrett 2019, §3.3).

Convergence in distribution involves only the laws, so it applies when the $X_n$ live on different probability spaces — as in a central limit theorem.

**Proposition 13 (Implications among the modes).** On a common probability space: (i) almost sure convergence implies convergence in probability; (ii) $L^p$ convergence implies convergence in probability; (iii) convergence in probability implies convergence in distribution; (iv) if $X_n\Rightarrow x_0$ for a constant $x_0$, then $X_n\to x_0$ in probability.

*Proof.* (i) Fix $\varepsilon>0$. The events $B_m=\bigcup_{n\ge m}\{|X_n-X|>\varepsilon\}$ decrease to $\limsup_n\{|X_n-X|>\varepsilon\}\subseteq\{\limsup_n|X_n-X|\ge\varepsilon\}$, a null set. Continuity from above gives $\mathbb{P}(B_m)\downarrow0$, and $\mathbb{P}(|X_n-X|>\varepsilon)\le\mathbb{P}(B_m)$ for $n\ge m$.

(ii) Chebyshev's inequality: $\mathbb{P}(|X_n-X|>\varepsilon)\le\varepsilon^{-p}\mathbb{E}|X_n-X|^p\to0$.

(iii) For $F=(-\infty,x]$, the continuous functions $g_k=\max(0,1-k\,d(\cdot,F))$ satisfy $\mathbf{1}_F\le g_k\downarrow\mathbf{1}_F$, so $\mathbb{P}(X_n\le x)\le\mathbb{E}[g_k(X_n)]$, and since bounded functions transfer under convergence in probability, $\limsup_n\mathbb{P}(X_n\le x)\le\mathbb{E}[g_k(X)]\downarrow F_X(x)$ as $k\to\infty$, by dominated convergence. Similarly $h_k=\min(1,k\,d(\cdot,[x,\infty)))$ increases to $\mathbf{1}_{(-\infty,x)}$ from below, and the same transfer gives $\liminf_n\mathbb{P}(X_n<x)\ge\mathbb{E}[h_k(X)]\uparrow F_X(x-)$ as $k\to\infty$. At a continuity point $x$ of $F_X$ we have $F_X(x-)=F_X(x)$ and $\mathbb{P}(X_n\le x)\ge\mathbb{P}(X_n<x)$, so $F_{X_n}(x)\to F_X(x)$.

(iv) Fix $\varepsilon>0$ and choose a bounded continuous $g$ with $g=\mathbf{1}$ on $\{|x-x_0|\le\varepsilon\}$ and $g=0$ off $\{|x-x_0|\le 2\varepsilon\}$ (a piecewise linear cutoff). Since $X_n\Rightarrow x_0$, $\mathbb{P}(|X_n-x_0|\le\varepsilon)\le\mathbb{E}[g(X_n)]\to g(x_0)=1$, so $\mathbb{P}(|X_n-x_0|>\varepsilon)\to0$. ∎

**Lemma 14 (Subsequence principle).** For random variables on a common probability space, $X_n\to X$ in probability if and only if every subsequence of $(X_n)$ admits a further subsequence converging to $X$ almost surely.

*Proof.* ($\Rightarrow$) Let $(X_{n_k})$ be a subsequence. Choose a further subsequence with $\mathbb{P}(|X_{n_{k_j}}-X|>2^{-j})<2^{-j}$. Then $\sum_j\mathbb{P}(|X_{n_{k_j}}-X|>2^{-j})<\infty$, and the first Borel–Cantelli lemma (Theorem 8; no independence needed) gives $\mathbb{P}(|X_{n_{k_j}}-X|>2^{-j}\text{ i.o.})=0$. Hence $|X_{n_{k_j}}-X|\le 2^{-j}$ for large $j$ almost surely, and $X_{n_{k_j}}\to X$ a.s.

($\Leftarrow$) If $X_n\not\to X$ in probability, some $\varepsilon>0$ admits a subsequence with $\mathbb{P}(|X_{n_k}-X|>\varepsilon)>\delta>0$ for all $k$; a further subsequence converging a.s. to $X$ would converge in probability by Proposition 13(i), a contradiction. ∎

**Counterexample 15 (Every converse fails).** All converses in Proposition 13 fail, and $L^p$ convergence is incomparable with almost sure convergence.

1. *Convergence in probability does not give almost sure convergence.* The *typewriter sequence*: on $([0,1],\mathcal{B},\mathrm{Leb})$, partition $[0,1]$ into $n$ equal intervals at each level $n$, enumerate the pairs $(n,k)$, $1\le k\le n$, lexicographically, and set $X_m=\mathbf{1}_{I_{n,k}}$ for the $m$-th pair. Then $\mathbb{E}X_m=1/n\to0$, so $X_m\to0$ in probability and in every $L^p$; but each $\omega$ lies in one interval per level, so $X_m(\omega)$ takes the values $0$ and $1$ infinitely often.

2. *Convergence in distribution does not give convergence in probability.* Let $(B_n)_{n\ge1}$ be independent Rademacher variables and $X\equiv B_1$. Then $B_n\Rightarrow B_1$ (all the laws are Rademacher), yet for $0<\varepsilon<2$, $\mathbb{P}(|B_n-B_1|>\varepsilon)=\mathbb{P}(B_n\ne B_1)=1/2$ for every $n\ge2$.

3. *$L^p$ convergence does not give almost sure convergence.* The typewriter sequence of item 1 again: it converges to $0$ in every $L^p$ but not almost surely.

4. *Convergence in probability does not give $L^p$ convergence.* The variables $Y_n=n^{1/p}\mathbf{1}_{[0,1/n]}$ satisfy $\mathbb{P}(Y_n>0)=1/n\to0$ but $\mathbb{E}|Y_n|^p=1$; and $Z_n=n\mathbf{1}_{[0,1/n]}$ converges to $0$ in probability with $\mathbb{E}|Z_n|=1\not\to0$.

Converses involving convergence in distribution need extra hypotheses; Skorokhod's theorem shows this generality is essentially costless on standard measurable spaces.

## Representation, continuous mapping, and Slutsky

**Theorem 16 (Skorokhod representation).** Let $(E,d)$ be a separable complete metric space (for instance $\mathbb{R}^k$), and let $X_n,X$ be random elements, on possibly different probability spaces, with $X_n\Rightarrow X$. Then there exist random elements $Y_n,Y$ on a common probability space $(\Omega',\mathcal{F}',\mathbb{P}')$ such that $Y_n\stackrel{d}{=}X_n$ and $Y\stackrel{d}{=}X$ for all $n$, and $Y_n\to Y$ almost surely.

*Stated without proof. Completeness of the metric is essential, and the conclusion can fail on general measurable spaces. See Kallenberg (2021, §3) or Billingsley (1995, §30).*

The representation theorem converts weak-convergence problems into almost-sure ones, at the price of a coupling that depends on the whole sequence.

**Theorem 17 (Continuous mapping theorem).** Let $X_n\Rightarrow X$ be random elements of a separable metric space, and let $g$ be a function whose set $D_g$ of discontinuity points satisfies $\mathbb{P}(X\in D_g)=0$. Then $g(X_n)\Rightarrow g(X)$. In particular this holds when $g$ is continuous $\mathbb{P}_X$-almost surely, and always when $g$ is continuous everywhere.

*Proof.* By Skorokhod's representation (Theorem 16) there are $Y_n\stackrel{d}{=}X_n$, $Y\stackrel{d}{=}X$ on a common space with $Y_n\to Y$ a.s. Discarding the null set where $Y\in D_g$, continuity of $g$ at each remaining $Y(\omega)$ gives $g(Y_n(\omega))\to g(Y(\omega))$. Hence $g(Y_n)\to g(Y)$ a.s., so in probability by Proposition 13(i), so $g(Y_n)\Rightarrow g(Y)$; since laws are unchanged under the coupling, $g(X_n)\Rightarrow g(X)$. ∎

**Theorem 18 (Slutsky's theorem).** Let $X_n\Rightarrow X$ and let $c$ be a constant such that $Y_n-c\to0$ in probability. Then:

1. $(X_n,Y_n)\Rightarrow(X,c)$ on $\mathbb{R}^2$;
2. $X_n+Y_n\Rightarrow X+c$ and $X_nY_n\Rightarrow cX$; if moreover $c\ne0$ and $\mathbb{P}(Y_n=0)\to0$, then $X_n/Y_n\Rightarrow X/c$.

*Proof.* We prove 1; assertion 2 follows from 1 and the continuous mapping theorem (Theorem 17) applied to $(x,y)\mapsto x+y$, $(x,y)\mapsto xy$ and, on $\{y\ne0\}$, $(x,y)\mapsto x/y$. For $s,t\in\mathbb{R}$, writing $\varphi$ for a characteristic function (Definition 30 below),
$$\big|\mathbb{E}[e^{itX_n+isY_n}]-\mathbb{E}[e^{itX_n+isc}]\big|\le\mathbb{E}\big|e^{is(Y_n-c)}-1\big|\to0,$$
because $e^{is(Y_n-c)}\to1$ in probability; along almost surely convergent subsequences (Lemma 14) the bounded integrand converges a.s. and dominated convergence applies, and a sequence all of whose subsequential limits are $0$ tends to $0$. Also $\mathbb{E}[e^{itX_n+isc}]=e^{isc}\varphi_{X_n}(t)\to e^{isc}\varphi_X(t)$. Since $(s,t)\mapsto\mathbb{E}[e^{isX+itc}]$ is continuous at $(0,0)$, the continuity theorem (Theorem 32, in dimension $2$) yields $(X_n,Y_n)\Rightarrow(X,c)$. ∎

## Uniform integrability and Vitali convergence

Convergence in probability alone never controls expectations; uniform integrability repairs this, decisively so for the martingale theory of Part II.

**Definition 19 (Uniform integrability).** A family $\{X_i\}_{i\in I}$ of integrable random variables is *uniformly integrable* (UI) if
$$\lim_{K\to\infty}\sup_{i\in I}\mathbb{E}\big[|X_i|\mathbf{1}_{\{|X_i|>K\}}\big]=0.$$
A UI family is bounded in $L^1$. Bounded families in $L^p$, $p>1$, are UI in $L^1$ by Hölder's inequality, as is any family dominated by a single integrable variable. Uniform integrability rules out escape of mass to infinity in rare events; item 4 of Counterexample 15 is exactly such a failure.

**Theorem 20 (de la Vallée Poussin criterion).** A family $\{X_i\}_{i\in I}$ of integrable random variables is UI if and only if there exists a Borel function $G:[0,\infty)\to[0,\infty)$, convex, nondecreasing, with $G(s)/s\to\infty$ as $s\to\infty$, such that $\sup_{i\in I}\mathbb{E}[G(|X_i|)]<\infty$.

*Proof.* ($\Leftarrow$) Suppose $\mathbb{E}[G(|X_i|)]\le C<\infty$ for all $i$, with $G\ge0$ nondecreasing. Given $\varepsilon>0$, choose $K$ with $G(s)\ge s/\varepsilon$ for all $s\ge K$ (possible since $G(s)/s\to\infty$). Then
$$\mathbb{E}\big[|X_i|\mathbf{1}_{\{|X_i|>K\}}\big]\le\varepsilon\,\mathbb{E}\big[G(|X_i|)\mathbf{1}_{\{|X_i|>K\}}\big]\le\varepsilon C,$$
uniformly in $i$; since $\varepsilon$ was arbitrary, the family is UI.

($\Rightarrow$) *Proof sketch.* From the uniform tail bounds one extracts a finite subfamily whose truncations already approximate every member of the family in $L^1$, builds $G$ from the finitely many truncation envelopes as a convex majorant with $G(s)/s\to\infty$, and verifies $\sup_i\mathbb{E}[G(|X_i|)]<\infty$ using the uniform tail bounds again. See Billingsley (1995, §6) or Kallenberg (2021, §3). ∎

**Lemma 21 (ε-decomposition).** For a family $\{X_i\}_{i\in I}$ of integrable random variables, uniformly bounded in $L^1$, the following are equivalent: (i) $\{X_i\}$ is UI; (ii) for every $\varepsilon>0$ there exists $\delta>0$ such that $\mathbb{P}(A)<\delta$ implies $\sup_i\mathbb{E}[|X_i|\mathbf{1}_A]\le\varepsilon$; (iii) for every $\varepsilon>0$ there exist $K<\infty$ and $\delta>0$ such that each $X_i=X_i^{(K)}+R_i$ with $X_i^{(K)}=X_i\mathbf{1}_{\{|X_i|\le K\}}$ bounded, $\mathbb{P}(R_i\ne0)\le\delta$ and $\mathbb{E}|R_i|\le\varepsilon$ for all $i$.

*Proof.* (i)$\Rightarrow$(ii): given $\varepsilon>0$, pick $K$ with $\sup_i\mathbb{E}[|X_i|\mathbf{1}_{\{|X_i|>K\}}]\le\varepsilon/2$ and set $\delta=\varepsilon/(2K)$. For $\mathbb{P}(A)<\delta$,
$$\mathbb{E}\big[|X_i|\mathbf{1}_A\big]\le K\mathbb{P}(A)+\mathbb{E}\big[|X_i|\mathbf{1}_{\{|X_i|>K\}}\big]<\varepsilon.$$
(ii)$\Rightarrow$(iii): fix $\varepsilon>0$ and let $\delta$ be as in (ii); take $K>(\sup_i\mathbb{E}|X_i|)/\delta$. Then $\mathbb{P}(|X_i|>K)\le\delta$ by Markov's inequality, so applying (ii) to $A=\{|X_i|>K\}$ gives $\mathbb{E}[|X_i|\mathbf{1}_{\{|X_i|>K\}}]\le\varepsilon$, i.e. $R_i=X_i\mathbf{1}_{\{|X_i|>K\}}$.

(iii)$\Rightarrow$(i): since $R_i=X_i\mathbf{1}_{\{|X_i|>K\}}$, the requirement $\mathbb{E}|R_i|\le\varepsilon$ for a single $K$ depending only on $\varepsilon$ is exactly $\sup_i\mathbb{E}[|X_i|\mathbf{1}_{\{|X_i|>K\}}]\le\varepsilon$; this supremum is nonincreasing in $K$, which is (i). ∎

**Theorem 22 (Vitali convergence theorem).** Let $p\ge1$ and let $X_n,X$ be random variables on a common probability space with values in $\mathbb{R}^d$, with $X_n\to X$ in probability and $\{|X_n|^p\}_{n\ge1}$ UI. Then $X\in L^p$, the family $\{|X_n|^p\}\cup\{|X|^p\}$ is UI, $\mathbb{E}|X_n-X|^p\to0$, and in particular $\mathbb{E}|X_n|^p\to\mathbb{E}|X|^p$.

*Proof.* Two observations.

*Observation A (UI passes to almost sure limits).* Suppose $Z_n\to Z$ a.s. and $\{Z_n\}$ is UI. Then $Z\in L^1$ and $\{Z_n\}\cup\{Z\}$ is UI: Fatou gives $\mathbb{E}|Z|\le\liminf_n\mathbb{E}|Z_n|\le\sup_n\mathbb{E}|Z_n|<\infty$, and given $\varepsilon>0$, with $\delta$ from Lemma 21(ii) for $\{Z_n\}$ at level $\varepsilon$, for any $A$ with $\mathbb{P}(A)<\delta$ Fatou gives
$$\mathbb{E}\big[|Z|\mathbf{1}_A\big]=\mathbb{E}\big[\liminf_n|Z_n|\mathbf{1}_A\big]\le\liminf_n\mathbb{E}\big[|Z_n|\mathbf{1}_A\big]\le\varepsilon,$$
so $\{Z_n\}\cup\{Z\}$ satisfies Lemma 21(ii).

*Observation B (ε-trick).* If $\{Z_n\}$ is UI and $Z_n\to Z$ a.s., then $\mathbb{E}|Z_n-Z|\to0$. By Observation A, $\{|Z_n|\}\cup\{|Z|\}$ is UI; put $M=\sup_n\mathbb{E}|Z_n|+\mathbb{E}|Z|<\infty$ and $W_n=|Z_n-Z|$. The family $\{W_n\}$ is UI: let $\delta$ come from Lemma 21(ii) for the family $\{|Z_n|\}\cup\{|Z|\}$ at level $\varepsilon/4$, and take $L$ with $M/L<\delta$; with $B_n=\{W_n>L\}$, Markov gives $\mathbb{P}(B_n)\le M/L<\delta$, so Lemma 21(ii) yields $\mathbb{E}[|Z_n|\mathbf{1}_{B_n}]+\mathbb{E}[|Z|\mathbf{1}_{B_n}]\le\varepsilon/2$, hence $\sup_n\mathbb{E}[W_n\mathbf{1}_{\{W_n>L\}}]\le\varepsilon/2$. For all large $n$ we also have $\mathbb{E}[W_n\mathbf{1}_{\{W_n\le L\}}]\le\varepsilon/2$, since the integrand is bounded by $L$ and vanishes in probability ($W_n\to0$). Hence
$$\mathbb{E}W_n=\mathbb{E}\big[W_n\mathbf{1}_{\{W_n\le L\}}\big]+\mathbb{E}\big[W_n\mathbf{1}_{\{W_n>L\}}\big]\le\varepsilon.$$

Now to the theorem. Suppose toward a contradiction that $\mathbb{E}|X_n-X|^p\not\to0$, and pick a subsequence with $\mathbb{E}|X_{n_k}-X|^p\ge\varepsilon>0$; by Lemma 14 refine it (still written $n_k$) to $X_{n_k}\to X$ a.s. The inequality $|x-y|^p\le 2^{p-1}(|x|^p+|y|^p)$, the UI hypothesis on $\{|X_{n_k}|^p\}$, and Observation A show that $\{|X_{n_k}-X|^p\}$ is UI, and Observation B applied with limit $0$ yields $\mathbb{E}|X_{n_k}-X|^p\to0$, a contradiction. Hence $\mathbb{E}|X_n-X|^p\to0$, and $X\in L^p$ follows from the triangle inequality in $L^p$. Finally, $\big|\,|x|^p-|y|^p\big|\le p\,|x-y|\,(|x|+|y|)^{p-1}$ and Hölder's inequality with exponents $p$ and $p/(p-1)$, together with the uniform $L^p$ bound from UI, give $\mathbb{E}|X_n|^p\to\mathbb{E}|X|^p$. ∎

**Corollary 23 (Dominated convergence, as a special case).** If $X_n\to X$ almost surely (or in probability) and $|X_n|\le Y$ a.s. for all $n$ with $\mathbb{E}Y^p<\infty$, then $\mathbb{E}|X_n-X|^p\to0$.

*Proof.* The family $\{|X_n|^p\}$ is UI: for $K>0$, $\mathbb{E}[|X_n|^p\mathbf{1}_{\{|X_n|>K\}}]\le\mathbb{E}[Y^p\mathbf{1}_{\{Y>K\}}]\to0$ as $K\to\infty$, since $Y^p\mathbf{1}_{\{Y>K\}}\downarrow0$ a.s. and is dominated by $Y^p$. Apply Theorem 22. ∎

**Remark 24.** Uniform integrability is exactly what converts almost sure convergence into $L^1$ convergence for martingales: an $L^1$-bounded martingale converges almost surely and in $L^1$ precisely when it is UI (see [Martingale Convergence Theorems](../martingales/convergence-theorems.md)). It also upgrades weak laws of large numbers to convergence of moments, as Exercise 5 shows.

## Laws of large numbers

**Proposition 25 (Weak law of large numbers; Chebyshev).** Let $(X_n)$ be i.i.d. with $\mathbb{E}X_1=\mu$ and $\operatorname{Var}(X_1)=\sigma^2<\infty$. Writing $\bar X_n=n^{-1}\sum_{k\le n}X_k$, we have $\mathbb{E}\bar X_n=\mu$, $\operatorname{Var}(\bar X_n)=\sigma^2/n$, and $\bar X_n\to\mu$ in probability.

*Proof.* Independence and identical distribution give $\mathbb{E}\bar X_n=\mu$ and $\operatorname{Var}(\bar X_n)=n^{-2}\sum_{k\le n}\sigma^2=\sigma^2/n$; Chebyshev's inequality $\mathbb{P}(|Y-\mathbb{E}Y|>\varepsilon)\le\operatorname{Var}(Y)/\varepsilon^2$ applied to $Y=\bar X_n$ gives $\mathbb{P}(|\bar X_n-\mu|>\varepsilon)\le\sigma^2/(n\varepsilon^2)\to0$. ∎

The strong law requires a maximal inequality, to pass from a sparse subsequence to the whole sequence.

**Theorem 26 (Kolmogorov maximal inequality).** Let $(X_k)_{1\le k\le n}$ be independent random variables with $\mathbb{E}X_k=0$ and $\mathbb{E}X_k^2=\sigma_k^2<\infty$, let $S_k=\sum_{i\le k}X_i$ and $\sigma^2=\sum_{k\le n}\sigma_k^2$. Then for every $\lambda>0$,
$$\mathbb{P}\Big(\max_{1\le k\le n}|S_k|\ge\lambda\Big)\le\frac{\sigma^2}{\lambda^2}.$$

*Proof.* Let $A=\{\max_{k\le n}|S_k|\ge\lambda\}$ and $A_k=\{|S_k|\ge\lambda,\ |S_i|<\lambda\text{ for }i<k\}$. The $A_k$ are disjoint, belong to $\sigma(X_1,\dots,X_k)$, and $\bigcup_{k\le n} A_k=A$. On $A_k$ we have $S_k^2\ge\lambda^2$, hence
$$\lambda^2\mathbb{P}(A)=\sum_{k=1}^n\lambda^2\mathbb{P}(A_k)\le\sum_{k=1}^n\mathbb{E}\big[S_k^2\mathbf{1}_{A_k}\big].$$
Independence and mean zero give, conditionally on $\sigma(X_1,\dots,X_k)$,
$$\mathbb{E}\big[S_n^2\mid\sigma(X_1,\dots,X_k)\big]=S_k^2+\sum_{i=k+1}^n\sigma_i^2\ge S_k^2\quad\text{a.s.}$$
Therefore, using $A_k\in\sigma(X_1,\dots,X_k)$,
$$\sum_{k=1}^n\mathbb{E}\big[S_k^2\mathbf{1}_{A_k}\big]\le\sum_{k=1}^n\mathbb{E}\big[\mathbb{E}[S_n^2\mid\sigma(X_1,\dots,X_k)]\,\mathbf{1}_{A_k}\big]=\sum_{k=1}^n\mathbb{E}\big[S_n^2\mathbf{1}_{A_k}\big]=\mathbb{E}\big[S_n^2\mathbf{1}_A\big]\le\mathbb{E}S_n^2=\sigma^2.$$
∎

**Lemma 27 (Fourth-moment bound).** Let $(Y_i)_{i\ge1}$ be i.i.d. with $\mathbb{E}Y_1=0$, $\sigma^2=\mathbb{E}Y_1^2<\infty$ and $m_4=\mathbb{E}Y_1^4<\infty$. Then $\mathbb{E}\big[\big(\sum_{i=1}^nY_i\big)^4\big]\le 3n^2(\sigma^4+m_4)$ for all $n\ge1$.

*Proof.* Expand the fourth power and use independence: a mixed moment $\mathbb{E}[Y_{i_1}Y_{i_2}Y_{i_3}Y_{i_4}]$ vanishes unless the indices are all equal or pair off into two equal pairs (odd multiplicities force a factor $\mathbb{E}Y_1=0$). Diagonal terms contribute $n\,m_4$; each of the $\binom{n}{2}$ unordered pairs $\{i,j\}$, $i\ne j$, contributes $6\,\mathbb{E}[Y_i^2]\mathbb{E}[Y_j^2]=6\sigma^4$. Hence
$$\mathbb{E}\Big[\Big(\sum_{i=1}^nY_i\Big)^4\Big]=n\,m_4+3n(n-1)\sigma^4\le n\,m_4+3n^2\sigma^4\le 3n^2(m_4+\sigma^4).$$
∎

**Theorem 28 (Strong law of large numbers, fourth-moment case).** Let $(X_n)$ be i.i.d. with $\mathbb{E}X_1=\mu$ and $\mathbb{E}X_1^4<\infty$. Then $\bar X_n=n^{-1}\sum_{k\le n}X_k\to\mu$ almost surely.

*Proof.* Put $Y_i=X_i-\mu$ and $S_n=\sum_{i\le n}Y_i$. By Lemma 27 there is $C<\infty$ (e.g. $C=3(\sigma^4+m_4)$, with $\sigma^2=\operatorname{Var}(X_1)$, $m_4=\mathbb{E}[(X_1-\mu)^4]$) such that $\mathbb{E}S_n^4\le Cn^2$ for all $n$.

*Step 1 (the subsequence $n_k=k^2$).* By Lemma 27, $\mathbb{E}S_{k^2}^4\le Ck^4$ for every $k$, so Markov's inequality on the fourth power yields
$$\sum_{k\ge1}\mathbb{P}\big(|S_{k^2}|>\varepsilon k^2\big)\le\sum_{k\ge1}\frac{Ck^4}{\varepsilon^4k^8}=\frac{C}{\varepsilon^4}\sum_{k\ge1}\frac{1}{k^4}<\infty.$$
The first Borel–Cantelli lemma gives $\mathbb{P}(|S_{k^2}|>\varepsilon k^2\text{ i.o.})=0$ for every $\varepsilon>0$, hence $S_{k^2}/k^2\to0$ a.s.

*Step 2 (control between consecutive squares).* The variables $Y_{(k-1)^2+1},\dots,Y_{k^2}$ are independent and centred with total variance at most $(2k-1)\sigma^2$, so Kolmogorov's maximal inequality (Theorem 26) gives
$$\sum_{k\ge2}\mathbb{P}\Big(\max_{(k-1)^2<j\le k^2}|S_j-S_{(k-1)^2}|>\varepsilon k^2\Big)\le\sum_{k\ge2}\frac{(2k-1)\sigma^2}{\varepsilon^2k^4}<\infty,$$
and a second application of Borel–Cantelli shows that, almost surely for all large $k$, $\max_{(k-1)^2<j\le k^2}|S_j-S_{(k-1)^2}|\le\varepsilon k^2$.

*Conclusion.* Let $(k-1)^2<n\le k^2$. Then $(k-1)^2/n<1$, and $k\le\sqrt{n}+1$ gives $k^2\le 2n$ for large $n$. Hence
$$\frac{|S_n|}{n}\le\frac{|S_{(k-1)^2}|}{(k-1)^2}\cdot\frac{(k-1)^2}{n}+\frac{\varepsilon k^2}{n}\le\frac{|S_{(k-1)^2}|}{(k-1)^2}+2\varepsilon$$
for $n$ large. Steps 1 and 2 show that almost surely $\limsup_n|S_n|/n\le3\varepsilon$ for every $\varepsilon>0$, hence $S_n/n\to0$ a.s., that is, $\bar X_n\to\mu$ almost surely. ∎

**Remark 29.** The fourth-moment hypothesis is a convenience, not a necessity. The general i.i.d. strong law — $\mathbb{E}|X_1|<\infty$ implies $\bar X_n\to\mathbb{E}X_1$ a.s. — is proved by truncating at level $\varepsilon n$, running the argument above on the truncated variables, and controlling the discarded tails through $\mathbb{E}[|X_1|\mathbf{1}_{\{|X_1|>\varepsilon n\}}]\to0$; without a first moment it fails, as Exercise 7 shows. The strong law is also the simplest nontrivial ergodic theorem: the shift on a product space carrying i.i.d. coordinates is ergodic, and Birkhoff's theorem (Birkhoff, 1931) applied to the first coordinate recovers it; see [Ergodic Theorems](../stationary/ergodic-theorems.md).

The example below illustrates both laws of large numbers empirically for two classical distributions.

```rust
{{#include ../../code/examples/sampling_and_limits.rs}}
```

## Characteristic functions and the central limit theorem

**Definition 30 (Characteristic function).** For a random variable $X$ with values in $\mathbb{R}^d$, the *characteristic function* of $X$ is $\varphi_X:\mathbb{R}^d\to\mathbb{C}$, $\varphi_X(t)=\mathbb{E}[e^{it\cdot X}]$ (the expectation exists since $|e^{it\cdot X}|=1$). Characteristic functions are bounded by $1$, uniformly continuous, with $\varphi_X(0)=1$ and $\varphi_{aX+b}(t)=e^{it\cdot b}\varphi_X(at)$. Most importantly, $\varphi_X$ determines the law of $X$ uniquely (Theorem 31), and for independent $X,Y$ one has $\varphi_{X+Y}=\varphi_X\varphi_Y$ — convolution of laws becomes multiplication.

**Theorem 31 (Lévy inversion formula).** Let $X$ be a random variable on $\mathbb{R}$ with characteristic function $\varphi$ and distribution function $F$. Then for all $a<b$ with $\mathbb{P}(X=a)=\mathbb{P}(X=b)=0$,
$$\mathbb{P}(a<X\le b)=\lim_{T\to\infty}\frac{1}{2\pi}\int_{-T}^{T}\frac{e^{-iua}-e^{-iub}}{iu}\,\varphi(u)\,du,$$
the integral being understood as a principal value. In particular $\varphi$ determines the law of $X$, and hence $F$ at its continuity points.

*Stated without proof; the argument is a contour computation combined with Fubini's theorem. See Billingsley (1995, §26) or Kallenberg (2021, §3).*

**Theorem 32 (Lévy continuity theorem).** Let $(X_n)$ be random variables on $\mathbb{R}^d$ with characteristic functions $\varphi_n$, and let $\varphi$ be a function on $\mathbb{R}^d$ with $\varphi(0)=1$. If $\varphi_n(t)\to\varphi(t)$ for every $t$ and $\varphi$ is continuous at $0$, then $\varphi$ is the characteristic function of some random variable $X$ and $X_n\Rightarrow X$. Conversely, if $X_n\Rightarrow X$ then $\varphi_n(t)\to\varphi_X(t)$ for every $t$.

*Proof sketch.* The converse follows from weak convergence applied to $g(x)=e^{it\cdot x}$. For the forward direction, continuity of $\varphi$ at $0$ yields tightness, ruling out escape of mass to infinity — indispensable, since $X_n=n$ has $\varphi_n(t)=e^{int}\to0$ for $t\ne0$ while $(X_n)$ is not tight. Given tightness, the inversion formula on intervals with continuity-point endpoints, dominated convergence there (integrand bounded by a constant times $\min(T,2/|u|)$), and the portmanteau theorem identify the limiting distribution function on its continuity points. ∎

**Theorem 33 (Central limit theorem).** Let $(X_n)$ be i.i.d. with $\mathbb{E}X_1=0$ and $\operatorname{Var}(X_1)=1$. Then
$$\frac{S_n}{\sqrt{n}}=\frac{1}{\sqrt{n}}\sum_{k=1}^nX_k\Rightarrow N(0,1),$$
whose characteristic function is $e^{-t^2/2}$.

*Proof.* Let $\varphi(t)=\mathbb{E}[e^{itX_1}]$ be the common characteristic function. We first establish the expansion
$$\varphi(t)=1-\frac{t^2}{2}+o(t^2)\qquad(t\to0).$$
Indeed, Taylor's theorem with remainder gives $e^{iu}=1+iu-\frac{u^2}{2}+R(u)$ with $|R(u)|\le\min(u^2,|u|^3/6)$. Since $\mathbb{E}X_1=0$ and $\mathbb{E}X_1^2=1$,
$$\Big|\varphi(t)-\Big(1-\frac{t^2}{2}\Big)\Big|\le\mathbb{E}\big[\min(t^2X_1^2,|t|^3|X_1|^3/6)\big]\le\frac{|t|^3}{6}\mathbb{E}[|X_1|^3\mathbf{1}_{\{|X_1|\le 1/|t|\}}]+t^2\mathbb{E}\big[X_1^2\mathbf{1}_{\{|X_1|>1/|t|\}}\big].$$
The second term is $o(t^2)$ by dominated convergence ($X_1^2\mathbf{1}_{\{|X_1|>1/|t|\}}\downarrow0$ a.s., dominated by $X_1^2$). For the first, split the range: on $\{|X_1|\le 1/\sqrt{|t|}\}$ the integrand is at most $(|t|^{5/2}/6)X_1^2$, and on $\{1/\sqrt{|t|}<|X_1|\le 1/|t|\}$ at most $(t^2/6)|X_1|^2$; summing, the first term is at most $(|t|^{5/2}/6)\mathbb{E}X_1^2+(t^2/6)\mathbb{E}[X_1^2\mathbf{1}_{\{|X_1|>1/\sqrt{|t|}\}}]=o(t^2)$ by dominated convergence. This proves the expansion.

Fix $t\in\mathbb{R}$ and set $s=t/\sqrt{n}$. For large $n$, $|\varphi(s)-1|\le 1/2$, and since $|\log(1+u)|\le 2|u|$ for $|u|\le 1/2$,
$$\big|n\log\varphi(s)-n\big(\varphi(s)-1\big)\big|\le 2n|\varphi(s)-1|^2\le 2n\Big(\frac{s^2}{2}+o(s^2)\Big)^2\to0.$$
On the other hand $n(\varphi(s)-1)=n\big(-t^2/(2n)+o(1/n)\big)\to-t^2/2$. Combining, $n\log\varphi(t/\sqrt{n})\to-t^2/2$, and since $\varphi(t/\sqrt{n})\to1$, exponentiating gives
$$\varphi_{S_n/\sqrt{n}}(t)=\varphi\big(t/\sqrt{n}\big)^n\longrightarrow e^{-t^2/2}\qquad\text{for every }t\in\mathbb{R},$$
where independent variables have multiplying characteristic functions. The function $t\mapsto e^{-t^2/2}$ is continuous at $0$ and is the characteristic function of $N(0,1)$, so Theorem 32 gives $S_n/\sqrt{n}\Rightarrow N(0,1)$. ∎

The correct replacement for identical distribution and finite variance is a negligibility condition on the individual summands.

**Theorem 34 (Lindeberg–Feller central limit theorem).** For each $n\ge1$ let $X_{n,1},\dots,X_{n,m_n}$ be independent (entries in a row need not be identically distributed), with $\mathbb{E}X_{n,k}=\mu_{n,k}$, $\operatorname{Var}(X_{n,k})=\sigma_{n,k}^2$, and put $S_n=\sum_{k\le m_n}(X_{n,k}-\mu_{n,k})$, $s_n^2=\sum_{k\le m_n}\sigma_{n,k}^2>0$. Assume $s_n^2\to\infty$ and the *Lindeberg condition*: for every $\varepsilon>0$,
$$\frac{1}{s_n^2}\sum_{k\le m_n}\mathbb{E}\big[(X_{n,k}-\mu_{n,k})^2\mathbf{1}_{\{|X_{n,k}-\mu_{n,k}|>\varepsilon s_n\}}\big]\longrightarrow0.$$
Then $S_n/s_n\Rightarrow N(0,1)$.

*Proof sketch.* Truncating each summand at level $\varepsilon s_n$ changes the characteristic function of $S_n/s_n$ by at most the Lindeberg sum, and the truncated summands have third moments small enough for the Taylor expansion of Theorem 33 to go through uniformly — exactly the negligibility the Lindeberg condition provides. We omit the bookkeeping; see Durrett (2019, §3.3) or Kallenberg (2021, §4). ∎

**Corollary 35 (Lyapunov's condition).** In the setting of Theorem 34, assume that for some $\delta>0$,
$$\frac{1}{s_n^{2+\delta}}\sum_{k\le m_n}\mathbb{E}\big[|X_{n,k}-\mu_{n,k}|^{2+\delta}\big]\longrightarrow0.$$
Then the Lindeberg condition holds, and $S_n/s_n\Rightarrow N(0,1)$.

*Proof.* By Markov's inequality applied with exponent $1+\delta/2$, for each $k$ and $\varepsilon>0$,
$$\mathbb{E}\big[(X_{n,k}-\mu_{n,k})^2\mathbf{1}_{\{|X_{n,k}-\mu_{n,k}|>\varepsilon s_n\}}\big]\le\frac{\mathbb{E}\big[|X_{n,k}-\mu_{n,k}|^{2+\delta}\big]}{(\varepsilon s_n)^{\delta}}.$$
Summing over $k$ and dividing by $s_n^2$ produces exactly $\varepsilon^{-\delta}$ times the Lyapunov ratio, which tends to $0$. Apply Theorem 34. ∎

For i.i.d. summands with $\mathbb{E}|X_1|^{2+\delta}<\infty$ the Lyapunov ratio equals $n\,\mathbb{E}|X_1|^{2+\delta}/(n\sigma^2)^{1+\delta/2}=O(n^{-\delta/2})\to0$, so Corollary 35 recovers Theorem 33 with $s_n^2=n\sigma^2$. The central limit theorem is the starting point of the Gaussian-process constructions of Part V, where the question becomes whether finite-dimensional Gaussian limits are consistent across times; see [Constructing Processes](./construction-of-processes.md).

## Exercises

1. Let $(X_n)$ be a sequence of real random variables. Show directly, from Definition 4 and the π-system lemma, that the following are equivalent: the family $(X_n)_{n\ge1}$ is independent; and for every $n$ and all $x_1,\dots,x_n\in\mathbb{R}$ one has $\mathbb{P}(X_1\le x_1,\dots,X_n\le x_n)=\prod_{i\le n}F_{X_i}(x_i)$. Is the same true if the factorization is required only at continuity points of each $F_{X_i}$?

2. Show that if $X$ is independent of a family $\{Y_i\}_{i\in I}$ of random elements, then $\sigma(X)$ is independent of $\sigma(Y_i: i\in I)$. Then give an example of three random variables that are pairwise independent but such that $\sigma(X_1,X_2)$ and $\sigma(X_2,X_3)$ are not independent as σ-algebras (compute the intersection $\sigma(X_1,X_2)\cap\sigma(X_2,X_3)$ explicitly for the Rademacher triple of Counterexample 7).

3. Let $(X_n)$ be i.i.d. $N(0,1)$ and consider two choices of a second sequence on the same space: $Y_n=X_n$, and $Y_n=-X_n$. In both cases $X_n\Rightarrow N(0,1)$ and $Y_n\Rightarrow N(0,1)$, yet compute the limiting laws of $X_n+Y_n$ in the two cases and show that they differ ($2N(0,1)$ versus $0$), although the marginal limits agree. Explain why this does not contradict Theorem 18, and state precisely which hypothesis of that theorem fails in each case.

4. Let $S_n=\sum_{k\le n}X_k$ for i.i.d. standard normal $X_k$, and fix $\lambda>0$. Write a short simulation (describe it in words; do not include code) that estimates $\mathbb{P}(\max_{k\le n}|S_k|\ge\lambda)$ for $n\in\{10,50,100\}$ by repeatedly generating paths and recording whether the running maximum of absolute values crosses the level. Compare the empirical frequencies with the Kolmogorov bound $n/\lambda^2$ (Theorem 26, with total variance $n$) and with the terminal probability $2(1-\Phi(\lambda))$. What does the comparison suggest about the sharpness of the maximal inequality, and about the role of the intermediate values $S_k$?

5. Show that if $X_n\Rightarrow X$ and the family $\{|X_n|^{1+\delta}\}_{n\ge1}$ is uniformly integrable for some $\delta>0$, then $\mathbb{E}|X_n|\to\mathbb{E}|X|$ and $\mathbb{E}[X_n]\to\mathbb{E}[X]$ whenever the expectations exist. Then show, by an explicit counterexample, that the conclusion can fail if uniform integrability is dropped, even when $X_n\to0$ in probability and $\mathbb{E}X_n$ exists for every $n$.

6. Let $X_k$ be i.i.d. Bernoulli$(p)$, $S_n=\sum_{k\le n}X_k$. Following the proof of Theorem 33, put $Z_k=(X_k-p)/\sqrt{p(1-p)}$ so that $\mathbb{E}Z_k=0$ and $\operatorname{Var}(Z_k)=1$. Compute the characteristic function of $Z_1$ explicitly, verify the expansion $\varphi_{Z_1}(t)=1-\frac{t^2}{2}+o(t^2)$ as $t\to0$, and deduce from the argument of Theorem 33 that $(S_n-np)/\sqrt{np(1-p)}\Rightarrow N(0,1)$.

7. Let $X$ be a symmetric random variable on $\mathbb{R}$ with $\mathbb{P}(X>x)=(1+x)^{-1}$ for $x>0$ (a symmetric Cauchy law), and let $S_n=\sum_{k\le n}X_k$ with $X_k$ i.i.d. copies of $X$. By stability of the Cauchy law, $S_n/n\stackrel{d}{=}X$ for every $n$. Show that $S_n/n$ does not converge in probability: taking $m=\lfloor n/2\rfloor$, compute the law of $S_n/n-S_m/m=(T-S_m)/n$ with $T=\sum_{k=m+1}^nX_k$ independent of $S_m$, and show that $\mathbb{P}(|S_n/n-S_m/m|>\varepsilon)$ is bounded away from $0$ uniformly in $n$. Conclude that some moment assumption is indispensable in Theorem 28, and that convergence in distribution is strictly weaker than convergence in probability even along a single sequence on one space.

8. Prove the contrapositive direction of Lemma 14 constructively: if $(X_n)$ does not converge to $X$ in probability, construct explicitly, by induction, a subsequence $(X_{n_k})$ and constants $\varepsilon,\delta>0$ with $\mathbb{P}(|X_{n_k}-X|>\varepsilon)>\delta$ for all $k$, and deduce that no subsequence of $(X_{n_k})$ converges to $X$ in probability, hence none converges almost surely.
