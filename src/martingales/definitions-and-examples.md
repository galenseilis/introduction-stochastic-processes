# Martingales: Definitions and Examples

A *martingale* is an adapted integrable process whose present value is, in the exact sense of conditional expectation, the best prediction of its next value: $\mathbb{E}[M_{n+1}\mid\mathcal{F}_n]=M_n$. The two inequality variants, supermartingales and submartingales, describe processes that drift systematically downward or upward. Doob's theory treats conditional expectation not merely as a device for computing averages but as an analytic tool with a geometry of its own: maximal inequalities control the running maximum, convergence theorems produce limits, and decompositions split a submartingale into a martingale plus a predictable increasing process. Part II is an elaboration of the single definition below, and this chapter assembles the vocabulary and the stock of examples on which every later result is exercised.

Two earlier chapters are presupposed. [Conditional Expectation](../foundations/conditional-expectation.md) supplies the definition itself, the tower property, conditional Jensen, and the $L^2$ projection characterization; [Filtrations, Adapted Processes, and Stopping Times](./filtrations-and-stopping-times.md) supplies the information structure, in which $\mathcal{F}_n$ records what is known at time $n$, and the class of times at which a process may be sampled without destroying its martingale property.

Unless a section says otherwise, time is discrete, the filtration $(\mathcal{F}_n)_{n\ge0}$ is fixed once and for all, and all conditional equalities and inequalities hold almost surely on a single full-probability set — possible because the index set is countable, whereas in continuous time the càdlàg assumption plays this role.

The chapter runs in four steps: definitions and elementary stability properties; stopping and predictable transforms, the two operations that manufacture new martingales from old; a catalogue of the fundamental examples, each verified from the definition; and closing remarks on what these examples foreshadow — projections, likelihood ratios, and the maximal inequalities developed in [Doob's Maximal and Upcrossing Inequalities](./doob-inequalities.md).

## Definitions

**Definition 1 (Martingale, supermartingale, submartingale; discrete time).** Let $(\Omega,\mathcal{F},\mathbb{P})$ be a probability space equipped with a filtration $(\mathcal{F}_n)_{n\ge0}$, and let $(M_n)_{n\ge0}$ be adapted with $\mathbb{E}|M_n|<\infty$ for every $n\ge0$. Then $(M_n)$ is a

- *martingale* if $\mathbb{E}[M_{n+1}\mid\mathcal{F}_n]=M_n$ a.s. for every $n\ge0$;
- *supermartingale* if $\mathbb{E}[M_{n+1}\mid\mathcal{F}_n]\le M_n$ a.s. for every $n\ge0$;
- *submartingale* if $\mathbb{E}[M_{n+1}\mid\mathcal{F}_n]\ge M_n$ a.s. for every $n\ge0$.

Equivalently, a martingale satisfies $\mathbb{E}[\Delta M_{n+1}\mid\mathcal{F}_n]=0$ a.s. for every $n$, where $\Delta M_{n+1}=M_{n+1}-M_n$; the sequence $(\Delta M_{n+1})_{n\ge0}$ is then a *martingale difference sequence*. Since $M_n$ and $M_{n+1}$ are integrable, so is $\Delta M_{n+1}$. A process is a martingale if and only if it is both a supermartingale and a submartingale: two almost-sure inequalities between the same pair of integrable variables force equality. Adaptedness is indispensable and not implied by the conditional identity alone, and integrability cannot be dropped: conditional expectation is only defined for integrable variables.

**Definition 2 (Continuous time).** Let $(\mathcal{F}_t)_{t\ge0}$ be a filtration on $(\Omega,\mathcal{F},\mathbb{P})$ and $(X_t)_{t\ge0}$ an adapted process with $\mathbb{E}|X_t|<\infty$ for every $t\ge0$ and with almost surely càdlàg paths (right-continuous with left limits). Then $(X_t)$ is a *martingale* if $\mathbb{E}[X_t\mid\mathcal{F}_s]=X_s$ a.s. for all $0\le s\le t$, a *supermartingale* if $\mathbb{E}[X_t\mid\mathcal{F}_s]\le X_s$ a.s. for all $s\le t$, and a *submartingale* if the inequality is reversed. The three requirements — adaptedness, càdlàg paths, integrability — are the standing hypotheses of continuous-time martingale theory. Càdlàg paths are what allow almost-sure statements to hold simultaneously for all $t$: one proves them on the rationals and passes to arbitrary $t$ by right-continuity, and they guarantee that evaluations at stopping times behave. The filtration conventions (right-continuous, completed filtrations) under which hitting times become stopping times were reviewed in the preceding chapter.

The two definitions are linked by time discretization: if $(X_t)$ is a continuous-time martingale and $0=t_0<t_1<\dots<t_n$, then $(X_{t_k})_{k\le n}$ is a discrete-time martingale for the restricted filtration, so every theorem below has a continuous-time counterpart once the corresponding sampling statement is justified.

## Stability: linear operations and stopping

**Proposition 3 (Linear operations).** Let $M$ and $N$ be processes on a common filtered probability space, all of whose values are integrable.

1. If $M$ and $N$ are martingales and $a,b\in\mathbb{R}$, then $aM+bN$ is a martingale.
2. If $M$ is a martingale and $N$ a supermartingale, then $M+N$ is a supermartingale; a sum of supermartingales is a supermartingale, and a sum of submartingales is a submartingale.
3. If $N$ is a supermartingale and $c\ge0$, then $cN$ is a supermartingale and $-cN$ is a submartingale; for $c<0$ the conclusions interchange. In particular $N$ is a supermartingale if and only if $-N$ is a submartingale.
4. If $M$ is a martingale and $c$ a constant, then $M+c$ is a martingale.

*Proof.* All cases follow from linearity of conditional expectation for integrable random variables, $\mathbb{E}[aY+bZ\mid\mathcal{G}]=a\mathbb{E}[Y\mid\mathcal{G}]+b\mathbb{E}[Z\mid\mathcal{G}]$, together with the fact that multiplying an almost-sure inequality by a nonnegative constant preserves it. For instance, with $M$ a martingale and $N$ a supermartingale,
$$\mathbb{E}[M_{n+1}+N_{n+1}\mid\mathcal{F}_n]=M_n+\mathbb{E}[N_{n+1}\mid\mathcal{F}_n]\le M_n+N_n,$$
and integrability of $M_n+N_n$ is immediate. The remaining statements are proved the same way. ∎

Note what Proposition 3 does *not* say: a product of martingales need not be a martingale (under an independence hypothesis it is, Exercise 6), and a martingale passed through a nonlinear function need not be one. The operations that always work are the trivial ones above and the two substantive ones below.

**Theorem 4 (The stopped process).** Let $(M_n)_{n\ge0}$ be a martingale with respect to $(\mathcal{F}_n)_{n\ge0}$ and let $\tau$ be a stopping time with respect to the same filtration. Then the stopped process $(M_{\tau\wedge n})_{n\ge0}$ is a martingale. The same conclusion holds with "martingale" replaced throughout by "supermartingale" or by "submartingale". No finiteness assumption on $\tau$ is needed.

*Proof.* Fix $n\ge0$ and write $A_k=\{\tau=k\}\in\mathcal{F}_k$ for $0\le k\le n$ and $A_{>n}=\{\tau>n\}\in\mathcal{F}_n$. Pointwise,
$$M_{\tau\wedge n}=\sum_{k=0}^{n}M_k\mathbf{1}_{A_k}+M_n\mathbf{1}_{A_{>n}},$$
the convention being that on $\{\tau=\infty\}$ we still have $\tau\wedge n=n$, so the formula covers that case too. Each indicator is $\mathcal{F}_n$-measurable because $A_k\in\mathcal{F}_k\subseteq\mathcal{F}_n$ for $k\le n$; hence $M_{\tau\wedge n}$ is $\mathcal{F}_n$-measurable and the stopped process is adapted. Moreover $|M_{\tau\wedge n}|\le\sum_{k\le n}|M_k|+|M_n|$, an integrable variable, so $M_{\tau\wedge n}$ is integrable.

For the martingale property, decompose according to whether $\tau\le n$:
$$M_{\tau\wedge(n+1)}=\sum_{k=0}^{n}M_k\mathbf{1}_{A_k}+M_{n+1}\mathbf{1}_{A_{>n}},$$
since on $A_k$ with $k\le n$ we have $\tau\wedge(n+1)=k$, while on $A_{>n}$ we have $\tau\ge n+1$ and therefore $\tau\wedge(n+1)=n+1$. Conditional expectation is linear on finite sums of integrable variables, it pulls out bounded $\mathcal{F}_n$-measurable factors, and $M_k$ is $\mathcal{F}_n$-measurable for $k\le n$, whence $\mathbb{E}[M_k\mid\mathcal{F}_n]=M_k$. Therefore
$$\mathbb{E}[M_{\tau\wedge(n+1)}\mid\mathcal{F}_n]=\sum_{k=0}^{n}M_k\mathbf{1}_{A_k}+\mathbf{1}_{A_{>n}}\,\mathbb{E}[M_{n+1}\mid\mathcal{F}_n]=\sum_{k=0}^{n}M_k\mathbf{1}_{A_k}+M_n\mathbf{1}_{A_{>n}}=M_{\tau\wedge n}.$$
The identical computation with $\le$ or $\ge$ in place of equality proves the super- and submartingale cases. ∎

Stopping is what makes the martingale property robust: a position may be abandoned at any time without turning a fair game into an unfair one. The converse direction — sampling a martingale *at* a stopping time rather than freezing it before one — needs extra hypotheses and belongs to the chapter on optional stopping later in this part.

## Predictable transforms

**Definition 5 (Predictable process; martingale transform).** A process $(H_n)_{n\ge1}$ on the filtered space is *predictable* if $H_n$ is $\mathcal{F}_{n-1}$-measurable for every $n\ge1$: the stake at time $n$ is fixed from the past, before the next observation. Let $(M_n)$ be adapted with increments $\Delta M_k=M_k-M_{k-1}$ for $k\ge1$ (set $\Delta M_0=M_0$), and let $(H_n)$ be predictable. The *martingale transform* of $M$ by $H$ is
$$(H\cdot M)_n=\sum_{k=1}^{n}H_k\,\Delta M_k,\qquad n\ge0.$$

**Theorem 6 (Transforms preserve the martingale property).** Let $(M_n)$ be a martingale with respect to $(\mathcal{F}_n)$ and let $(H_n)$ be predictable and satisfy
$$\mathbb{E}\Big[\sum_{k=1}^{n}|H_k|\,|\Delta M_k|\Big]<\infty\qquad\text{for every }n\ge0$$
(in particular this holds if $|H_k|\le C$ a.s. for all $k$). Then $(H\cdot M)$ is an adapted martingale with $\mathbb{E}|(H\cdot M)_n|<\infty$ for every $n$. The same holds with "martingale" replaced by "supermartingale"; for submartingales, the transform by a *nonnegative* predictable $H$ again yields a submartingale.

*Proof.* Adaptedness: $H_k$ is $\mathcal{F}_{k-1}$-measurable and $\Delta M_k$ is $\mathcal{F}_k$-measurable, so each term $H_k\Delta M_k$ is $\mathcal{F}_n$-measurable for $k\le n$, hence so is the finite sum $(H\cdot M)_n$. Integrability is the hypothesis plus the triangle inequality, $\mathbb{E}|(H\cdot M)_n|\le\mathbb{E}\sum_{k\le n}|H_k||\Delta M_k|<\infty$.

For the defining identity, note that $\mathbb{E}|H_n\Delta M_n|<\infty$ by hypothesis, so the pull-out rule for $\mathcal{F}_{n-1}$-measurable factors applies and gives
$$\mathbb{E}[H_n\Delta M_n\mid\mathcal{F}_{n-1}]=H_n\,\mathbb{E}[\Delta M_n\mid\mathcal{F}_{n-1}]=H_n\big(\mathbb{E}[M_n\mid\mathcal{F}_{n-1}]-M_{n-1}\big)=0.$$
For $k\le n-1$ the term $H_k\Delta M_k$ is already $\mathcal{F}_{n-1}$-measurable, so its conditional expectation given $\mathcal{F}_{n-1}$ is itself. Hence
$$\mathbb{E}[(H\cdot M)_n\mid\mathcal{F}_{n-1}]=\sum_{k=1}^{n-1}H_k\Delta M_k+\mathbb{E}[H_n\Delta M_n\mid\mathcal{F}_{n-1}]=(H\cdot M)_{n-1}.$$
For a supermartingale the same computation yields $\mathbb{E}[H_n\Delta M_n\mid\mathcal{F}_{n-1}]\le0$ when $H_n\ge0$, which gives the last claim. ∎

**Remark 7 (The fair-game reading; Doob, 1953, *Stochastic Processes*).** The variables carry a gambling interpretation that was Doob's original motivation. At round $n$ the player stakes $H_n$ on the next outcome; because $H_n$ is $\mathcal{F}_{n-1}$-measurable, the stake is fixed using only information available *before* the draw — predictability is exactly the prohibition against peeking. The gain in round $n$ is $H_n\Delta M_n$, and $(H\cdot M)_n$ is cumulative winnings from the initial stake $M_0$. Theorem 6 then says that in a fair game every strategy chosen without foresight is itself fair, while in a submartingale every such strategy wins in expectation and in a supermartingale it loses. That adaptedness without predictability is strictly too weak is Exercise 3. In continuous time the same doctrine requires the integrand to be left-continuous and adapted, which is the notion of predictability used for the Doob–Meyer decomposition and the Itô integral later in the book.

## Examples

Each example is checked against Definition 1 in full: adaptedness, integrability, and the conditional identity.

**Example 8 (Centered random walk).** Let $\xi_1,\xi_2,\dots$ be i.i.d. random variables with $\mathbb{E}|\xi_1|<\infty$ and $\mathbb{E}\xi_1=\mu$, put $S_n=\sum_{k\le n}\xi_k$ and $\mathcal{F}_n=\sigma(\xi_1,\dots,\xi_n)$. Then $(M_n)$ with $M_n=S_n-n\mu$ is a martingale.

*Verification.* $M_n$ is $\mathcal{F}_n$-measurable and $\mathbb{E}|M_n|\le n\,\mathbb{E}|\xi_1|+n|\mu|<\infty$. By independence $\mathbb{E}[\xi_{n+1}\mid\mathcal{F}_n]=\mu$, and $S_n-n\mu$ is $\mathcal{F}_n$-measurable, so
$$\mathbb{E}[M_{n+1}\mid\mathcal{F}_n]=S_n-n\mu+\mathbb{E}[\xi_{n+1}\mid\mathcal{F}_n]-\mu=S_n-n\mu=M_n.$$
Independence of the increment from the past was used only through $\mathbb{E}[\xi_{n+1}\mid\mathcal{F}_n]=\mu$: any adapted process whose increments are conditionally mean zero is a martingale difference sequence, and $M_n=\sum_{k\le n}\Delta M_k$ with $M_0=0$. Note also that $(M_n)=(\mathbf{1}\cdot S)_n$, an instance of Theorem 6. The centered walk is the prototype; everything in this part is proved for $S_n-n\mu$ first. ∎

**Example 9 (Doob martingale: conditional-expectation projections).** Let $Z$ be an integrable random variable on the filtered space and set $M_n=\mathbb{E}[Z\mid\mathcal{F}_n]$. Then $(M_n)$ is a martingale; if moreover $Z\in L^2$, then $M_n$ is the orthogonal projection of $Z$ onto $L^2(\mathcal{F}_n)$.

*Verification.* $M_n$ is $\mathcal{F}_n$-measurable and $\mathbb{E}|M_n|\le\mathbb{E}|Z|<\infty$. The tower property gives, for every $n$,
$$\mathbb{E}[M_{n+1}\mid\mathcal{F}_n]=\mathbb{E}\big[\mathbb{E}[Z\mid\mathcal{F}_{n+1}]\mid\mathcal{F}_n\big]=\mathbb{E}[Z\mid\mathcal{F}_n]=M_n.$$
For the projection claim, let $H$ be bounded and $\mathcal{F}_n$-measurable. By the defining property of conditional expectation,
$$\mathbb{E}[(Z-M_n)H]=\mathbb{E}[ZH]-\mathbb{E}\big[\mathbb{E}[Z\mid\mathcal{F}_n]H\big]=\mathbb{E}[ZH]-\mathbb{E}[ZH]=0.$$
When $Z\in L^2$, both $Z-M_n$ and elements of $L^2(\mathcal{F}_n)$ are square integrable, and bounded $\mathcal{F}_n$-measurable functions are dense in $L^2(\mathcal{F}_n)$, so orthogonality extends by Cauchy–Schwarz to every $H\in L^2(\mathcal{F}_n)$; uniqueness of the projection is the uniqueness in the conditional-expectation lemma. Thus $M_n$ is the part of $Z$ visible at time $n$, the difference $M_n-M_{n-1}$ is orthogonal to everything visible at time $n-1$, and $M_n\to\mathbb{E}[Z\mid\mathcal{F}_\infty]$ almost surely and in $L^1$ by the upward limit theorem of the convergence chapter. ∎

**Example 10 (Likelihood-ratio product martingale).** Let $(\xi_k)$ be i.i.d. with common law $\mu$ on $(E,\mathcal{E})$ under $\mathbb{P}$, let $\nu\ll\mu$ be a probability measure with density $\ell=d\nu/d\mu$ (so $\ell\ge0$ and $\int\ell\,d\mu=1$), and let $Q$ be the law under which $(\xi_k)$ is i.i.d. with common law $\nu$. With $\mathcal{F}_n=\sigma(\xi_1,\dots,\xi_n)$, the likelihood-ratio process
$$L_n=\frac{dQ}{d\mathbb{P}}\Big|_{\mathcal{F}_n}=\prod_{k=1}^{n}\ell(\xi_k)$$
is a nonnegative martingale with $\mathbb{E}[L_n]=1$ for all $n$.

*Verification.* That the density of $Q$ restricted to $\mathcal{F}_n$ is the stated product is the computation of densities on a finite product: $\mathcal{F}_n$ is generated by the rectangles $B_1\times\dots\times B_n$, on which $\nu^{\otimes n}$ and $\mu^{\otimes n}$ have density $\prod_k\ell\mathbf{1}_{B_k}$ by independence, so the two measures and the candidate density agree on a π-system generating $\mathcal{F}_n$. Thus $L_n$ is $\mathcal{F}_n$-measurable, nonnegative, and by independence
$$\mathbb{E}[L_n]=\prod_{k=1}^{n}\mathbb{E}[\ell(\xi_k)]=\prod_{k=1}^{n}\int\ell\,d\mu=1.$$
Finally $\xi_{n+1}$ is independent of $\mathcal{F}_n$, and $\ell(\xi_{n+1})\ge0$ is integrable with mean $1$; pulling the integrable $\mathcal{F}_n$-measurable factor $L_n$ out against an independent nonnegative factor (a standard property of conditional expectation under independence, see [Conditional Expectation](../foundations/conditional-expectation.md)) gives
$$\mathbb{E}[L_{n+1}\mid\mathcal{F}_n]=L_n\,\mathbb{E}[\ell(\xi_{n+1})]=L_n.$$
Equivalently, $\mathbb{E}[L_n\mathbf{1}_A]=Q(A)$ for every $A\in\mathcal{F}_n$: on the information available at time $n$ the density process converts $Q$-expectations into $\mathbb{P}$-expectations, which is exactly what a change of measure must do. ∎

**Example 11 (Exponential martingale of Brownian motion).** Let $(W_t)_{t\ge0}$ be standard Brownian motion with filtration $\mathcal{F}_t=\sigma(W_s:s\le t)$ and fix $\theta\in\mathbb{R}$. Then
$$M_t=\exp\Big(\theta W_t-\tfrac{\theta^2}{2}t\Big)$$
is a positive martingale with $\mathbb{E}[M_t]=1$ for every $t$.

*Verification.* $M_t$ is adapted and positive, and the Gaussian moment-generating function $\mathbb{E}[e^{\lambda W_t}]=e^{\lambda^2t/2}$ for $W_t\sim N(0,t)$ gives $\mathbb{E}[M_t]=e^{-\theta^2t/2}e^{\theta^2t/2}=1$. For $0\le s\le t$ write $W_t=W_s+(W_t-W_s)$, where $W_t-W_s\sim N(0,t-s)$ is independent of $\mathcal{F}_s$ by the independent-increments property. Pulling the $\mathcal{F}_s$-measurable factor $e^{\theta W_s}$ out against the independent integrable factor (all the moments involved are finite),
$$\mathbb{E}[M_t\mid\mathcal{F}_s]=e^{\theta W_s-\frac{\theta^2}{2}t}\,\mathbb{E}\big[e^{\theta(W_t-W_s)}\big]=e^{\theta W_s-\frac{\theta^2}{2}t}e^{\frac{\theta^2}{2}(t-s)}=e^{\theta W_s-\frac{\theta^2}{2}s}=M_s.$$
The compensation $-\theta^2t/2$ is exactly what cancels the growth of the Gaussian moment; without it the process would be a submartingale. Since $\mathbb{E}[M_t^2]=e^{\theta^2t}$ grows without bound while $\mathbb{E}[M_t]=1$, the family $\{M_t\}$ is not bounded in $L^2$, and it is not uniformly integrable either: $M_t\to0$ almost surely as $t\to\infty$ while every mean equals $1$. Both facts obstruct optional stopping, as the later chapters on stopping and uniform integrability show. ∎

**Example 12 (Compensated Poisson process).** Let $(N_t)_{t\ge0}$ be a Poisson process of rate $\lambda$ with filtration $\mathcal{F}_t=\sigma(N_s:s\le t)$. Then $M_t=N_t-\lambda t$ is a martingale.

*Verification.* $N_t$ is adapted and càdlàg with $\mathbb{E}[N_t]=\lambda t$, so $\mathbb{E}|N_t-\lambda t|\le \mathbb{E}N_t+\lambda t=2\lambda t<\infty$. For $s\le t$ the increment $N_t-N_s$ is independent of $\mathcal{F}_s$ with $\mathbb{E}[N_t-N_s]=\lambda(t-s)$, hence
$$\mathbb{E}[M_t\mid\mathcal{F}_s]=M_s+\mathbb{E}[N_t-N_s\mid\mathcal{F}_s]-\lambda(t-s)=M_s+\lambda(t-s)-\lambda(t-s)=M_s.$$
The deterministic process $\lambda t$ is the *compensator* of $N$: the unique deterministic increasing drift whose subtraction leaves a martingale. Example 12 is the continuous-time analogue of Example 8 with Poisson increments, and Example 11 is its Gaussian counterpart. ∎

**Theorem 13 (Martingale criterion for Markov chains).** Let $(X_n)_{n\ge0}$ be a Markov chain with state space $(S,\mathcal{S})$ and transition kernel $P$, written $Pg(x)=\int_S g(y)\,P(x,dy)$ for measurable $g:S\to\mathbb{R}$, and let $\mathcal{F}_n=\sigma(X_0,\dots,X_n)$ be its natural filtration. Let $f:S\to\mathbb{R}$ satisfy $\mathbb{E}|f(X_n)|<\infty$ for every $n\ge0$.

1. If $Pf=f$ at every point of $S$, then $(f(X_n))_{n\ge0}$ is a martingale.
2. If $(f(X_n))_{n\ge0}$ is a martingale, then $Pf(X_n)=f(X_n)$ a.s. for every $n\ge0$. If $S$ is countable, this means $Pf(x)=f(x)$ for every state $x$ occupied by the chain with positive probability at some time $n\ge0$.

*Proof.* We use the one-step form of the Markov property: for every bounded measurable $g:S\to\mathbb{R}$ and every $n\ge0$,
$$\mathbb{E}[g(X_{n+1})\mid\mathcal{F}_n]=Pg(X_n)\quad\text{a.s.}$$
Indeed, for $g=\mathbf{1}_B$ this says $\mathbb{E}[\mathbf{1}_{\{X_{n+1}\in B\}}\mid\mathcal{F}_n]=P(X_n,B)$ a.s., which is the statement that $P(\cdot,B)$ is a regular conditional distribution of $X_{n+1}$ given $\mathcal{F}_n$ — the defining Markov property, that $X_{n+1}$ given the whole past behaves as it does given $X_n$ alone. As functions of $B$, both sides are probability measures, so for countable $S$ they agree almost surely simultaneously on a generating π-system (in general state spaces one imposes this as the usual separability convention), and the identity extends from indicators to bounded $g$ by linearity and a monotone-class argument.

(1) Suppose $Pf=f$ everywhere. Apply the identity to the bounded truncations $g_K=f\mathbf{1}_{\{|f|\le K\}}$ and let $K\to\infty$: conditional expectation is continuous in $L^1$, and $\mathbb{E}|f(X_{n+1})|<\infty$ dominates the truncations, so the conditional expectations converge almost surely along a subsequence to $\mathbb{E}[f(X_{n+1})\mid\mathcal{F}_n]$, while the right-hand sides $Pg_K(X_n)$ converge to $Pf(X_n)$ by dominated convergence, since $|Pg_K(x)|\le P|f|(x)$ for all $x$. Hence
$$\mathbb{E}[f(X_{n+1})\mid\mathcal{F}_n]=Pf(X_n)=f(X_n)\quad\text{a.s.}$$
The process $(f(X_n))$ is adapted and integrable by hypothesis, so it is a martingale.

(2) The truncation argument just given used nothing about $f$ except $\mathbb{E}|f(X_n)|<\infty$ for all $n$, so for integrable $f$ the identity $\mathbb{E}[f(X_{n+1})\mid\mathcal{F}_n]=Pf(X_n)$ holds a.s. regardless of the martingale property. If $(f(X_n))$ is a martingale, the left side also equals $f(X_n)$ a.s., whence $Pf(X_n)=f(X_n)$ a.s. for every $n$. For countable $S$ and fixed $n$, almost-sure equality means the exceptional set $B_n=\{x:Pf(x)\ne f(x)\}$ satisfies $\mathbb{P}(X_n\in B_n)=0$; but $\mathbb{P}(X_n\in B_n)=\sum_{x\in B_n}\mathbb{P}(X_n=x)$, so no state with $\mathbb{P}(X_n=x)>0$ lies in $B_n$. A union over the countably many $n$ gives the claim. ∎

**Remark 14 (Harmonic functions produce martingales).** Theorem 13 converts the analytic condition $Pf=f$ — harmonicity for the chain, from [Discrete-Time Markov Chains](../markov/discrete-time-chains.md) — into a probabilistic object. For the simple random walk on $\mathbb{Z}$, $f(x)=x$ is harmonic, recovering Example 8 with $\mu=0$; and $Pg(x)=\tfrac12[(x+1)^2+(x-1)^2]=x^2+1$ for $g(x)=x^2$, so $\mathbb{E}[g(X_{n+1})\mid\mathcal{F}_n]=g(X_n)+1$ and $(g(X_n)-n)$ is a martingale by direct verification, the discrepancy $Pf-f$ being the one-step drift of $f(X_n)$. For the gambler's-ruin chain on $\{0,1,\dots,N\}$ with $\mathbb{P}(x,x+1)=p$, $\mathbb{P}(x,x-1)=q=1-p$ in the interior and both endpoints absorbing, $f(x)=(q/p)^x$ is harmonic, so $((q/p)^{X_n})$ is a bounded martingale; with the constants these span all harmonic $f$, as Exercise 5 asks the reader to show. Bounded harmonic functions therefore generate bounded martingales, which converge almost surely — the probabilistic entry point to the Dirichlet problem and to potential theory in Part III.

**Example 15 (Products of independent mean-one factors).** Let $\xi_1,\xi_2,\dots$ be independent random variables with $\mathbb{E}[\xi_k]=1$ and $\mathbb{E}|\xi_k|<\infty$ for all $k$, and set $M_n=\prod_{k\le n}\xi_k$ with $\mathcal{F}_n=\sigma(\xi_1,\dots,\xi_n)$ and $M_0=1$. Then $(M_n)$ is a martingale with $\mathbb{E}[M_n]=1$ for all $n$.

*Verification.* $M_n$ is $\mathcal{F}_n$-measurable, and independence of the absolute values gives $\mathbb{E}|M_n|=\prod_{k\le n}\mathbb{E}|\xi_k|<\infty$, a finite product of finite numbers. Since $\xi_{n+1}$ is independent of $\mathcal{F}_n$ and $\mathbb{E}|M_n\xi_{n+1}|=\mathbb{E}|M_n|\,\mathbb{E}|\xi_{n+1}|<\infty$, the factor $M_n$ may be pulled out:
$$\mathbb{E}[M_{n+1}\mid\mathcal{F}_n]=M_n\,\mathbb{E}[\xi_{n+1}]=M_n,$$
and $\mathbb{E}[M_n]=\prod_{k\le n}\mathbb{E}[\xi_k]=1$ by independence. Writing $\xi_k=e^{Y_k}$ with $\mathbb{E}[e^{Y_k}]=1$ turns $M_n$ into $e^{\sum_{k\le n}Y_k}$, so Example 15 contains Example 11 in discrete dress (take the $Y_k$ i.i.d. Gaussian with mean $-\theta^2/2$ and variance $\theta^2$), while Example 10 is the case in which the mean-one property holds in the form of a density. Products of this shape are the discrete likelihood processes behind renewal and branching arguments, and their logarithms are random walks to which the strong law applies. ∎

The program below simulates three of the examples — the centered walk of Example 8, the exponential martingale of Example 11, and the compensated Poisson process of Example 12 — along many independent paths, and reports their empirical means on a grid of times together with the Monte Carlo error of each estimate; for a martingale the sample mean should stay within a few standard errors of its theoretical constant value at every grid point.

```rust
{{#include ../../code/examples/martingale_examples.rs}}
```

## Projections, likelihood ratios, and the road ahead

**Remark 16 (Conditional expectation as projection; a preview of Wold).** Example 9 shows the Doob martingale as a chain of orthogonal projections: $\mathbb{E}[Z\mid\mathcal{F}_n]$ is the shadow of $Z$ in $L^2(\mathcal{F}_n)$, and successive shadows differ by increments orthogonal to the earlier subspaces. Any process admitting such a decomposition into increments orthogonal to its own past is determined by its increments alone; for stationary second-order processes the canonical decomposition of this shape is Wold's decomposition (Wold, 1938), treated in the spectral chapter of Part VI. What distinguishes martingales from arbitrary orthogonal decompositions is that the projection maps are given by conditional expectation, hence survive a change of ambient norm and admit the almost-sure convergence theory of this part.

**Remark 17 (Density martingales; a preview of change of measure).** Example 10 is the i.i.d. instance of a general fact: for any two probability measures $Q\ll\mathbb{P}$ on a filtered space, the restricted densities $L_n=(dQ/d\mathbb{P})|_{\mathcal{F}_n}$ always form a nonnegative $\mathbb{P}$-martingale with mean $1$ (Doob, 1953). This *density process* is what makes a change of measure computational: $\mathbb{E}_{\mathbb{P}}[L_n f]=\mathbb{E}_Q[f]$ for $\mathcal{F}_n$-measurable $f$, so expectations under $Q$ are reweighted averages under $\mathbb{P}$. By the convergence theorems of the next chapter $L_n$ converges almost surely; the limit recovers $dQ/d\mathbb{P}$ on $\mathcal{F}_\infty$ when $\{L_n\}$ is uniformly integrable, and a shortfall $\mathbb{E}[L_\infty]<1$ measures the loss of absolute continuity at time infinity. Girsanov's theorem, in the change-of-measure chapter, states that under $Q$ the compensator of a drifted process shifts by exactly the amount dictated by $L$.

**Remark 18 (What the maximal inequalities are for).** A martingale identity controls conditional means, not paths. Almost every application needs bounds on the *extremes* of the process, $\mathbb{P}(\max_{k\le n}|M_k|\ge\lambda)$, and on its *oscillation*, which decides whether a limit exists. Both are the business of Doob's inequalities: the maximal inequality for nonnegative submartingales controls the running maximum of $|M_n|$ through its terminal mean, the $L^p$ version converts $L^p$ bounds on $M_n$ into bounds on $\max_{k\le n}|M_k|$, and upcrossing counts convert bounded mean oscillation into convergence. Without them the definition above says nothing about the almost-sure behavior of $M_n$; with them the whole of Doob's convergence theory follows, and optional stopping then becomes a question of uniform integrability rather than of prediction.

## Exercises

1. Let $(M_n)$ be a martingale with $\mathbb{E}[M_n^2]<\infty$ for every $n$. Expanding $\mathbb{E}[M_{n+1}^2\mid\mathcal{F}_n]=\mathbb{E}[(M_n+\Delta M_{n+1})^2\mid\mathcal{F}_n]$ and using the martingale property on the cross term, show that $(M_n^2)$ is a submartingale and that $\mathbb{E}[M_{n+1}^2]-\mathbb{E}[M_n^2]=\mathbb{E}[(\Delta M_{n+1})^2]$; deduce that $n\mapsto\mathbb{E}[M_n^2]$ is nondecreasing. Identify exactly which step fails when only $\mathbb{E}|M_n|<\infty$ is assumed, and give a martingale for which $\mathbb{E}[M_n^2]=\infty$ for some $n$.

2. Prove the supermartingale and submartingale cases of Theorem 4 in full, and verify directly from the definition of a stopping time that $\{M_{\tau\wedge n}\le c\}\in\mathcal{F}_n$ for every real $c$, using only $\{\tau\le n\}\in\mathcal{F}_n$. Then show that if $\tau<\infty$ almost surely, then $M_{\tau\wedge n}\to M_\tau$ a.s. as $n\to\infty$, and give an explicit martingale and an a.s. finite stopping time for which $\mathbb{E}[M_\tau]\ne\mathbb{E}[M_0]$, identifying which hypothesis of the optional sampling theorem fails.

3. Let $\xi_1,\xi_2,\dots$ be i.i.d. Rademacher variables with $\mathbb{P}(\xi_k=1)=\mathbb{P}(\xi_k=-1)=1/2$, $\mathcal{F}_n=\sigma(\xi_1,\dots,\xi_n)$, and $S_n=\sum_{k\le n}\xi_k$. Put $H_k=\xi_k$ and compute $(H\cdot S)_n$ explicitly. Show that $(H_n)$ is adapted but not predictable, that $(H\cdot S)$ is not a martingale, and identify which hypothesis of Theorem 6 fails. Interpret the resulting drift as the gain of an observer who may read the current outcome before staking.

4. Let $(\xi_k)$ be i.i.d. Bernoulli$(p)$ under $\mathbb{P}$ and let $Q$ be the law of the i.i.d. Bernoulli$(q)$ sequence, where $0<q<p<1$. Write the single-observation density $\ell=d\nu/d\mu$ explicitly, verify the martingale property of $L_n=\prod_{k\le n}\ell(\xi_k)$ by direct computation, and show that $\mathbb{E}[L_n]=1$ and $\mathbb{E}[L_n^2]=\big(1+(q-p)^2/(p(1-p))\big)^n$. What does the growth of the second moment say about $L^2$-boundedness, and why does it not contradict $L_n\to L_\infty$ almost surely?

5. Consider the gambler's-ruin chain on $\{0,1,\dots,N\}$ with $\mathbb{P}(x,x+1)=p$, $\mathbb{P}(x,x-1)=q=1-p$ for $1\le x\le N-1$ ($0<p<1$) and absorbing endpoints. Show that the space of functions $f:\{0,\dots,N\}\to\mathbb{R}$ with $Pf=f$ is exactly two-dimensional, spanned by the constant function and $x\mapsto(q/p)^x$ (use the second-order recurrence in the interior and the endpoint conditions). Deduce from Theorem 13 that both $(X_n)$ and $((q/p)^{X_n})$ are bounded martingales, and verify the martingale property of the second one by direct conditioning.

6. Let $(M_n)$ be a martingale with respect to $(\mathcal{G}_n)$ and $(N_n)$ a martingale with respect to $(\mathcal{H}_n)$ on the same probability space, and suppose $\sigma(\bigcup_m\mathcal{G}_m)$ and $\sigma(\bigcup_m\mathcal{H}_m)$ are independent. Put $\mathcal{F}_n=\mathcal{G}_n\vee\mathcal{H}_n$. Prove that $(M_nN_n)$ is an $\mathcal{F}_n$-martingale: first derive, for bounded $\mathcal{G}_n$-measurable $G$ and bounded $\mathcal{H}_n$-measurable $H$, the factorization $\mathbb{E}[M_{n+1}N_{n+1}\mid\mathcal{F}_n]=(\mathbb{E}[M_{n+1}\mid\mathcal{G}_n])(\mathbb{E}[N_{n+1}\mid\mathcal{H}_n])$, then extend to general integrable factors using truncation. State precisely where independence of the two families is used.

7. Write a simulation plan (in words; include no code) that checks Examples 11 and 12 simultaneously: generate a large number of independent paths of a standard Brownian motion and of a rate-$\lambda$ Poisson process on $[0,1]$, evaluated on a grid of $50$ times; at each grid point compute the sample mean of $\exp(\theta W_t-\theta^2t/2)$ for $\theta=1$ and $\theta=3$ and of $N_t-\lambda t$. Specify which theoretical values you expect, how you would estimate the Monte Carlo standard error at each grid point, and why you predict visibly larger relative fluctuations for $\theta=3$ at late times despite the exact identity of the means.

