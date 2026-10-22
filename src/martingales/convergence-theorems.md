# Martingale Convergence Theorems

Martingale convergence theory is the analytic consequence of the maximal and upcrossing inequalities developed in [Doob's maximal and upcrossing inequalities](./doob-inequalities.md). The central principle is that integrability constraints control oscillation: when the number of upcrossings of every rational interval is a.s. finite, a process must converge a.s. to a finite limit on the set where it is "tame". Doob's program (Doob, 1953) made conditional expectation the unifying tool, and the theorems that follow are exactly what make martingales useful for passing to limits in stochastic processes, for proving strong laws, and for justifying interchange of limit and expectation in nontrivial forms.

The theory splits naturally by the mode of convergence and by the structure of the index set in a reverse direction. We begin with a.s. convergence of $L^1$-bounded (and nonnegative supermartingale) sequences, proceed to uniform integrability giving $L^1$ convergence and closure, treat $L^2$ convergence via orthogonality, state and prove the Lévy upward theorem, derive Kolmogorov's 0–1 law as a corollary, and conclude with reverse martingales. A short closing table summarizes the hypotheses.

## 1. Class $\mathcal{D}$ and upcrossings as the engine

**Definition 1 (Class $\mathcal{D}$).** Let $\{X_n\}_{n\ge 0}$ be a process adapted to a filtration $\{\mathcal{F}_n\}$. The process is said to be in class $\mathcal{D}$ if
$$
\left\{ X_\tau : \tau \text{ is a stopping time}, \tau < \infty \right\}
$$
is uniformly integrable.

Upcrossings remain the basic mechanism. For $a<b$ and $n\ge 0$, let $N_n(a,b)$ be the number of times $\{X_k\}_{k\le n}$ upcrosses the interval $(a,b)$ (the number of indices $0 \le \sigma_1 < \tau_1 < \cdots < \sigma_m < \tau_m \le n$ with $X_{\sigma_i} \le a$ and $X_{\tau_i} \ge b$). The upcrossing inequality (see [Doob's maximal and upcrossing inequalities](./doob-inequalities.md), Theorem relating to $N_n(a,b)$) is
$$
\mathbb{E}[N_n(a,b)] \le \frac{\mathbb{E}[(X_n - a)^+]}{b-a}.
$$
Since $N_n(a,b)$ is nondecreasing in $n$, $N_\infty(a,b)=\lim_n N_n(a,b)\le \infty$ exists and by monotone convergence $\mathbb{E}[N_\infty(a,b)] \le \frac{1}{b-a}\sup_n \mathbb{E}[(X_n-a)^+]$.

## 2. Doob's a.s. convergence theorem

**Theorem 2 (Doob's a.s. convergence).** Let $\{\mathcal{F}_n\}$ be a filtration and let $\{M_n\}_{n\ge 0}$ be a martingale (or a supermartingale) with respect to $\{\mathcal{F}_n\}$.
(i) If $\{M_n\}$ is a nonnegative supermartingale, then $\lim_{n\to\infty} M_n = M_\infty$ exists a.s. and $M_\infty \in L^1$.
(ii) If $\{M_n\}$ is a martingale and $\sup_n \mathbb{E}[|M_n|] < \infty$ ($L^1$-bounded), then $\lim_{n\to\infty} M_n = M_\infty$ exists a.s. and $M_\infty \in L^1$.

*Proof.* We prove (ii); (i) is analogous (up to the sign/convention for supermartingales). Let $\{M_n\}$ be a martingale with $C=\sup_n \mathbb{E}[|M_n|]<\infty$. Fix rationals $a<b$. Let $N_\infty(a,b)=\lim_n N_n(a,b)$. From the upcrossing inequality and $|x|\ge x-a$,
$$
\mathbb{E}[N_n(a,b)] \le \frac{\mathbb{E}[(M_n - a)^+]}{b-a} \le \frac{\mathbb{E}[|M_n| + |a|]}{b-a} \le \frac{C + |a|}{b-a}.
$$
Monotone convergence gives $\mathbb{E}[N_\infty(a,b)] < \infty$, so $N_\infty(a,b) < \infty$ a.s. Let $\Omega_0 = \bigcap_{a,b\in\mathbb{Q}, a<b}\{N_\infty(a,b)<\infty\}$. Then $\mathbb{P}(\Omega_0)=1$.

On $\Omega_0$, for every rational interval the number of upcrossings is finite, which implies $\liminf_{n\to\infty} M_n > -\infty$ and $\limsup_{n\to\infty} M_n < \infty$ and in fact the limits along all subsequences agree; more directly, if $\liminf M_n < \limsup M_n$ there would be rationals $a<b$ between them with infinitely many upcrossings. Thus on $\Omega_0$, $M_\infty=\lim_{n\to\infty} M_n$ exists and is finite.

It remains that $M_\infty \in L^1$. By Fatou's lemma, $\mathbb{E}[|M_\infty|] = \mathbb{E}[\liminf_n |M_n|] \le \liminf_n \mathbb{E}[|M_n|] \le C < \infty$. ∎

## 3. Uniform integrability, closure, and $L^1$ convergence

Uniform integrability (UI) is the condition that prevents mass from escaping to infinity. For a martingale, UI is equivalent to being "closed" by a final random variable in $L^1$.

**Definition 3 (Uniform integrability).** A family $\{Y_i : i\in I\}\subset L^1$ is uniformly integrable if
$$
\lim_{K\to\infty}\sup_{i\in I}\mathbb{E}[|Y_i|\mathbf{1}_{\{|Y_i|>K\}}]=0.
$$

**Theorem 4 (UI martingales converge in $L^1$ and are closed).** Let $\{M_n\}_{n\ge 0}$ be a martingale with respect to $\{\mathcal{F}_n\}$. The following are equivalent:
(i) $\{M_n : n\ge 0\}$ is uniformly integrable.
(ii) There exists $M_\infty \in L^1(\Omega,\mathcal{F}_\infty,\mathbb{P})$ with $\mathcal{F}_\infty=\sigma(\bigcup_n \mathcal{F}_n)$ such that $M_n \to M_\infty$ a.s. and in $L^1$ as $n\to\infty$.
(iii) There exists $M_\infty \in L^1(\Omega,\mathcal{F}_\infty,\mathbb{P})$ such that $M_n = \mathbb{E}[M_\infty \mid \mathcal{F}_n]$ for all $n\ge 0$ (the martingale is closed by $M_\infty$).

*Proof.* We prove key steps.

Assume (i). A UI family in $L^1$ is bounded in $L^1$, so Theorem 2 gives $M_n \to M_\infty$ a.s. for some finite $M_\infty$. UI plus a.s. convergence implies convergence in $L^1$ (Vitali's convergence theorem), hence (ii).

Assume (ii). Let $n\ge 0$ be fixed and let $A\in\mathcal{F}_n$. For any $m\ge n$, $A\in\mathcal{F}_n\subset \mathcal{F}_m$ and by martingale property $\mathbb{E}[M_m \mathbf{1}_A]=\mathbb{E}[M_n \mathbf{1}_A]$. Convergence in $L^1$ means $\mathbb{E}[M_m \mathbf{1}_A]\to \mathbb{E}[M_\infty \mathbf{1}_A]$ as $m\to\infty$ (since $|\mathbf{1}_A|\le 1$). Thus $\mathbb{E}[M_n \mathbf{1}_A]=\mathbb{E}[M_\infty \mathbf{1}_A]$ for all $A\in\mathcal{F}_n$ and $M_n \in L^1$, so $M_n = \mathbb{E}[M_\infty \mid \mathcal{F}_n]$ a.s.; hence (iii).

Assume (iii), so $M_n=\mathbb{E}[M_\infty \mid \mathcal{F}_n]$ with $M_\infty \in L^1$. Conditional expectation of a fixed integrable random variable with respect to any family of $\sigma$-algebras is uniformly integrable (a standard fact: use $\mathbb{E}[|\mathbb{E}[M_\infty \mid \mathcal{G}]|\mathbf{1}_A] \le \mathbb{E}[|M_\infty|\mathbf{1}_A]$ and absolute continuity of the integral of $|M_\infty|$). Thus (i) holds. ∎

A useful intermediate fact is the optional stopping / bounded stopping consequence used in the chain above: if $M_n=\mathbb{E}[M_\infty \mid \mathcal{F}_n]$ is closed and $\tau$ is a bounded stopping time, then $M_\tau = \mathbb{E}[M_\infty \mid \mathcal{F}_\tau]$ a.s. (this follows by decomposing over $\{\tau=k\}\in\mathcal{F}_k$ and using the tower property). For UI martingales with $\tau<\infty$ a.s. the same identity holds and gives the optional sampling equality $\mathbb{E}[M_\tau]=\mathbb{E}[M_0]$ (see [Optional stopping and optional sampling](./optional-stopping.md)).

## 4. $L^2$ convergence

For $L^2$-bounded martingales, orthogonality of martingale differences gives $L^2$ convergence without going through upcrossings directly.

**Theorem 5 ($L^2$ martingale convergence).** Let $\{M_n\}_{n\ge 0}$ be a martingale in $L^2$ (i.e. $M_n \in L^2$ for all $n$). Then $\sup_n \mathbb{E}[M_n^2] < \infty$ if and only if $\sum_{n\ge 1}\mathbb{E}[(M_n - M_{n-1})^2] < \infty$ if and only if there exists $M_\infty \in L^2$ with $M_n \to M_\infty$ in $L^2$ and a.s. as $n\to\infty$.

*Proof.* Let $\Delta M_0 = M_0$, $\Delta M_n = M_n - M_{n-1}$, $n\ge 1$. For $n\neq m$, $\mathbb{E}[\Delta M_n \Delta M_m]=0$ by the martingale property (orthogonality of differences). Hence
$$
\mathbb{E}[M_n^2] = \sum_{k=0}^{n} \mathbb{E}[(\Delta M_k)^2].
$$
Thus $\sup_n \mathbb{E}[M_n^2]<\infty \iff \sum_{k\ge 0}\mathbb{E}[(\Delta M_k)^2]<\infty$.

If the sum is finite, $\{M_n\}$ is a Cauchy sequence in $L^2$: for $n>m$, $\mathbb{E}[(M_n-M_m)^2]=\sum_{k=m+1}^{n}\mathbb{E}[(\Delta M_k)^2]\to 0$ as $m\to\infty$. Since $L^2$ is complete, there is $M_\infty \in L^2$ with $M_n \to M_\infty$ in $L^2$. Convergence in $L^2$ implies $L^1$-boundedness so $M_n \to M'_\infty$ a.s. by Theorem 2, and limits a.s. and in probability coincide hence $M'_\infty = M_\infty$ a.s. ∎

## 5. Lévy's upward theorem

Lévy's upward theorem shows that conditional expectations with respect to an increasing family converge to the conditional expectation with respect to the tail limit $\sigma$-algebra, and it is the martingale form of the martingale convergence argument.

**Theorem 6 (Lévy's upward theorem).** Let $(\Omega,\mathcal{F},\mathbb{P})$ be a probability space, $\{\mathcal{F}_n\}_{n\ge 0}$ a filtration, $\mathcal{F}_\infty=\sigma(\bigcup_n \mathcal{F}_n)$. Let $X \in L^1(\Omega,\mathcal{F},\mathbb{P})$. Define $M_n = \mathbb{E}[X \mid \mathcal{F}_n]$, $n\ge 0$.
(i) $\{M_n\}$ is a uniformly integrable martingale and $M_n = \mathbb{E}[X \mid \mathcal{F}_n] = \mathbb{E}[\mathbb{E}[X \mid \mathcal{F}_\infty] \mid \mathcal{F}_n]$ a.s. (in particular closed by some $\mathcal{F}_\infty$-measurable $L^1$ random variable).
(ii) $M_n \to M_\infty = \mathbb{E}[X \mid \mathcal{F}_\infty]$ a.s. and in $L^1$ as $n\to\infty$.

*Proof.* (i) $\{M_n\}$ is a closed martingale (by $X'=\mathbb{E}[X \mid \mathcal{F}_\infty] \in L^1$) hence uniformly integrable by Theorem 4.

(ii) By Theorem 4, since $\{M_n\}$ is UI, $M_n \to M_\infty$ a.s. and in $L^1$ for some $M_\infty \in L^1(\mathcal{F}_\infty)$. It remains to identify $M_\infty = \mathbb{E}[X \mid \mathcal{F}_\infty]$ a.s. To do this, it suffices to show that for every $A \in \bigcup_{n\ge 0}\mathcal{F}_n$ (a $\pi$-system generating $\mathcal{F}_\infty$), $\mathbb{E}[M_\infty \mathbf{1}_A]=\mathbb{E}[X \mathbf{1}_A]$ (and both are finite). Let $A \in \mathcal{F}_n$. For all $m\ge n$, $A\in\mathcal{F}_m$ and $M_m=\mathbb{E}[X \mid \mathcal{F}_m]$ gives $\mathbb{E}[M_m \mathbf{1}_A]=\mathbb{E}[X \mathbf{1}_A]$. Now take $m\to\infty$: $M_m \to M_\infty$ in $L^1$ implies $\mathbb{E}[M_m \mathbf{1}_A]\to \mathbb{E}[M_\infty \mathbf{1}_A]$. Thus $\mathbb{E}[M_\infty \mathbf{1}_A]=\mathbb{E}[X \mathbf{1}_A]$ for all $A$ in the $\pi$-system; by uniqueness of conditional expectation, $M_\infty = \mathbb{E}[X \mid \mathcal{F}_\infty]$ a.s. ∎

**Corollary 7 (Kolmogorov's 0–1 law, martingale form).** Let $\{Y_i\}_{i\ge 1}$ be independent random variables, $\mathcal{T}_n=\sigma(Y_{n+1}, Y_{n+2}, \ldots)$, $\mathcal{T}=\bigcap_{n\ge 1}\mathcal{T}_n$ the tail $\sigma$-algebra. If $A \in \mathcal{T}$, then $\mathbb{P}(A)\in\{0,1\}$.

*Proof.* Let $A\in\mathcal{T}\subset \mathcal{F}_\infty$ where $\mathcal{F}_n=\sigma(Y_1,\ldots,Y_n)$, and let $X=\mathbf{1}_A \in L^1$. By Theorem 6, $M_n=\mathbb{E}[\mathbf{1}_A \mid \mathcal{F}_n]\to \mathbb{E}[\mathbf{1}_A \mid \mathcal{F}_\infty]=\mathbf{1}_A$ a.s. and in $L^1$. On the other hand, for fixed $n$, $A\in\mathcal{T}_n$ is independent of $\mathcal{F}_n$ so $\mathbb{E}[\mathbf{1}_A \mid \mathcal{F}_n]=\mathbb{E}[\mathbf{1}_A]=\mathbb{P}(A)$ a.s. Taking $n\to\infty$ gives $\mathbf{1}_A = \mathbb{P}(A)$ a.s., hence $\mathbb{P}(A)$ is 0 or 1. ∎

## 6. Reverse martingales

A reverse (backward) martingale reverses the time direction and uses a decreasing family of $\sigma$-algebras; the same upcrossing/monotonicity ideas yield convergence.

**Definition 8 (Reverse martingale).** Let $\{\mathcal{G}_n\}_{n\ge 1}$ be a decreasing family of $\sigma$-algebras ($\mathcal{G}_{n+1}\subset \mathcal{G}_n$) and let $\{R_n\}_{n\ge 1}$ be adapted to $\{\mathcal{G}_n\}$ (each $R_n$ is $\mathcal{G}_n$-measurable) with $R_n \in L^1$. The process $\{R_n\}$ is a reverse martingale if
$$
R_n = \mathbb{E}[R_{n-1} \mid \mathcal{G}_n], \qquad n\ge 2
$$
(equivalently $\mathbb{E}[R_{n-1}\mathbf{1}_G]=\mathbb{E}[R_n \mathbf{1}_G]$ for all $G\in\mathcal{G}_n$).

A canonical example is $R_n = \mathbb{E}[X \mid \mathcal{G}_n]$ with $X\in L^1$ fixed and $\{\mathcal{G}_n\}$ decreasing; this is uniformly integrable. Another is the sample mean $R_n = \frac{1}{n}\sum_{i=1}^{n} Y_i$ for exchangeable (or i.i.d.) integrable $\{Y_i\}$ with $\mathcal{G}_n=\sigma(\{\text{sums/products invariant under permutations of first }n\}, Y_{n+1},Y_{n+2},\ldots)$ or more directly the exchangeable $\sigma$-algebra gives the de Finetti/strong law viewpoint.

**Theorem 9 (Reverse martingale convergence).** Let $\{R_n\}_{n\ge 1}$ be a reverse martingale with respect to $\{\mathcal{G}_n\}$. Then $\{R_n : n\ge 1\}$ is uniformly integrable and there exists $R_\infty \in L^1(\mathcal{G}_\infty)$, $\mathcal{G}_\infty=\bigcap_{n\ge 1}\mathcal{G}_n$, such that $R_n \to R_\infty$ a.s. and in $L^1$ as $n\to\infty$. Moreover, if $R_n = \mathbb{E}[X \mid \mathcal{G}_n]$ for some $X\in L^1$, then $R_\infty = \mathbb{E}[X \mid \mathcal{G}_\infty]$ a.s.

*Proof sketch.* Set $M_{-k} = R_{k}$ for $k\ge 1$ and extend to a martingale on the reversed index set (or directly apply the upcrossing inequality to the reversed sequence): for any $a<b$, $\mathbb{E}[N_{n,m}(a,b)] \le \frac{1}{b-a}\mathbb{E}[(R_m - a)^+]$ where $N_{n,m}$ counts upcrossings from $n$ down to $m<n$, and boundedness of $\sup_m \mathbb{E}[|R_m|]=\sup_m \mathbb{E}[|R_1|]<\infty$ gives finiteness of total upcrossings in the reverse direction hence a.s. convergence of $R_n$ to some finite $R_\infty$. Uniform integrability follows as in the closed forward case (or from the $X$-representation), and identification of the limit comes from $\mathbb{E}[R_\infty \mathbf{1}_G]=\lim \mathbb{E}[R_n \mathbf{1}_G]=\mathbb{E}[X \mathbf{1}_G]$ for $G\in\mathcal{G}_\infty \subset \mathcal{G}_n$. ∎

**Application (strong law via reverse martingales).** Let $\{Y_i\}$ be i.i.d. with $Y_1 \in L^1$, $S_n=\sum_{i=1}^{n}Y_i$, $\bar Y_n = S_n/n$. Let $\mathcal{G}_n = \sigma(S_n, S_{n+1}, \ldots)$ (or equivalently $\sigma(\bar Y_n, Y_{n+1},\ldots)$) and note $\mathcal{G}_n = \sigma(\bar Y_n, \mathcal{G}_{n+1})$ with $\bar Y_n$ $\mathcal{G}_n$-measurable and conditionally constant given the exchangeable structure; more directly set $R_n = \mathbb{E}[Y_1 \mid \mathcal{G}_n]$. Exchangeability gives $R_n = \mathbb{E}[Y_i \mid \mathcal{G}_n]$ for $i\le n$ hence $R_n = \frac{1}{n}\sum_{i=1}^{n}\mathbb{E}[Y_i \mid \mathcal{G}_n] = \mathbb{E}[\bar Y_n \mid \mathcal{G}_n]=\bar Y_n$ (since $\bar Y_n$ is $\mathcal{G}_n$-measurable). Also $R_n = \mathbb{E}[Y_1 \mid \mathcal{G}_n] \to \mathbb{E}[Y_1 \mid \mathcal{G}_\infty]$ a.s. and in $L^1$ by Theorem 9. Kolmogorov's 0–1 law shows $\mathcal{G}_\infty$ is trivial, hence $\mathbb{E}[Y_1 \mid \mathcal{G}_\infty]=\mathbb{E}[Y_1]$ a.s., giving the strong law of large numbers: $\bar Y_n \to \mathbb{E}[Y_1]$ a.s. and in $L^1$.

## 7. Summary table

| Hypothesis on martingale $\{M_n\}$ | Convergence (a.s.) | Convergence ($L^1$) | Convergence ($L^2$) | Notes |
| :-- | :--- | :--- | :--- | :--- |
| Nonnegative supermartingale | Yes, to finite $M_\infty\in L^1$ | Not automatic | No | Theorem 2(i) |
| $L^1$-bounded martingale ($\sup_n \mathbb{E}[|M_n|]<\infty$) | Yes, to finite $M_\infty\in L^1$ | No in general | No | Theorem 2(ii); may not be closed |
| Uniformly integrable (UI) martingale | Yes | Yes | No in general | Equivalent to closed by $M_\infty\in L^1$: $M_n=\mathbb{E}[M_\infty\mid\mathcal{F}_n]$ (Theorem 4) |
| Closed by $M_\infty\in L^1$: $M_n=\mathbb{E}[M_\infty\mid\mathcal{F}_n]$ | Yes | Yes | No in general | Special case of UI (Theorem 6) |
| $L^2$-bounded martingale ($\sup_n \mathbb{E}[M_n^2]<\infty$) | Yes | Yes | Yes | Orthogonality of differences (Theorem 5) |
| Reverse martingale | Yes | Yes | No in general | UI always; limit is conditional expectation given $\mathcal{G}_\infty$ (Theorem 9) |

## Historical note

The martingale convergence theory is Doob's creation. Building on the theory of sums of independent random variables and on ideas from potential theory, Doob introduced martingales in a systematic form and proved the upcrossing inequality and the maximal inequalities in the 1930s; the full convergence theory appears in Doob (1953), *Stochastic Processes*. The $L^2$ theory is especially transparent via orthogonality, and the Lévy theorems connect martingales to conditional expectation limits. Meyer's work in continuous time extended much of this machinery (the theory of stopping times, upcrossings in continuous time, and ultimately the Doob–Meyer decomposition); see also the foundational treatments of Dellacherie and Meyer and later texts such as Williams (1991), Durrett (2019), and Kallenberg (2021).

## Exercises

1. Let $\{M_n\}$ be a nonnegative supermartingale. Show that $M_n \to M_\infty$ a.s. and $\mathbb{E}[M_\infty]\le \mathbb{E}[M_0]$. (Use Theorem 2 and Fatou.)
2. Give an example of a martingale that is $L^1$-bounded but not uniformly integrable, and explain why convergence in $L^1$ fails (without writing full code).
3. Prove that if $M_n=\mathbb{E}[X \mid \mathcal{F}_n]$ with $X\in L^p$, $p>1$, then $\{M_n\}$ is uniformly integrable and convergent in $L^p$ (hint: use the fact that $\{|Y|^p\}$ is uniformly integrable when $\{Y\}$ is bounded in $L^p$ and UI, or directly $L^p$ maximal inequality).
4. Let $\{Y_i\}$ be i.i.d. with $\mathbb{P}(Y_1=1)=p$, $\mathbb{P}(Y_1=0)=1-p$, and let $S_n=\sum_{i=1}^{n}Y_i$. Let $\mathcal{G}_n=\sigma(S_n, S_{n+1},\ldots)$. Show $\bar Y_n = S_n/n \to p$ a.s. by identifying $S_n/n = \mathbb{E}[Y_1 \mid \mathcal{G}_n]$ and using Theorem 9 (state the triviality step briefly).
5. Suppose $\{M_n\}$ is a martingale and $M_n \to M_\infty$ in $L^1$. Prove $\{M_n\}$ is uniformly integrable and closed by $M_\infty$.
6. For a martingale in $L^2$, show that $\mathbb{E}[\sup_n |M_n|^2] \le 4 \sup_n \mathbb{E}[M_n^2]$ using the $L^2$ maximal inequality (state the inequality and the conclusion). How does this follow from Theorem 5?
7. Let $X\in L^1$ and $\mathcal{F}_n \uparrow \mathcal{F}_\infty$. Let $M_n=\mathbb{E}[X \mid \mathcal{F}_n]$. Show that for every bounded stopping time $\tau$, $M_\tau=\mathbb{E}[X \mid \mathcal{F}_\tau]$ a.s. (use boundedness of $\tau$ and the tower property on the partition $\{\tau=k\}$).
