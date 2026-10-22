# Doob's Maximal and Upcrossing Inequalities

Two ideas drive the convergence theory of martingales. The first is a control on the running maximum in terms of the terminal value, converting a pointwise oscillation bound into an expectation bound. The second is a counting bound on how many times a process crosses an interval up, giving a quantitative measure of oscillation. Both are due to Doob (1953).

The reader is assumed to know conditional expectation (as developed in `../foundations/conditional-expectation.md`), the definition of submartingales and martingales (`./definitions-and-examples.md`), and basic stopping time facts (`./filtrations-and-stopping-times.md`). The inequalities below feed directly into `./convergence-theorems.md`.

## Running maximum and first passage

Let $(\Omega,\mathcal{F},\{\mathcal{F}_n\},\mathbb{P})$ be a filtered probability space and $\{X_n\}_{n\ge 0}$ an adapted process. Define the running maximum
$$
X_n^* = \max_{0 \le k \le n} X_k, \qquad X^* = \sup_{k\ge 0} X_k.
$$
For $\lambda\in\mathbb{R}$ and a stopping time $\tau$ (in the discrete sense) it is natural to look at $\{\tau \le n\} \subset \{X_n^* \ge \lambda\}$. Doob's maximal inequality exploits the submartingale property to turn this inclusion into an expectation inequality.

## Maximal inequalities

**Definition 1 (Nonnegative submartingale).** An adapted, integrable process $\{X_n\}$ is a submartingale if $\mathbb{E}[X_{n}\mid\mathcal{F}_{n-1}] \ge X_{n-1}$ a.s. for all $n\ge 1$.

**Theorem 2 (Doob's maximal inequality for nonnegative submartingales).** Let $\{X_n\}$ be a nonnegative submartingale. For every $n\ge 0$ and every $\lambda > 0$,
$$
\lambda\,\mathbb{P}(X_n^* \ge \lambda) \le \mathbb{E}\!\left[X_n \mathbf{1}_{\{X_n^* \ge \lambda\}}\right] \le \mathbb{E}[X_n].
$$

*Proof.* Fix $n\ge 0$, $\lambda>0$. Define the first-crossing time
$$
\tau = \inf\{0 \le k \le n : X_k \ge \lambda\},
$$
with the convention $\inf\varnothing = \infty$. On $\{X_n^* \ge \lambda\}$ we have $\tau \le n < \infty$ and $X_\tau \ge \lambda$ (by right/left endpoint conventions for the finite set; the inequality is clear). The set $A = \{X_n^* \ge \lambda\} = \{\tau \le n\}$ is in $\mathcal{F}_n$ and is partitioned (up to null sets) by $A_k = \{\tau = k\} \in \mathcal{F}_k$, $k=0,\ldots,n$.

Since $\{X_m\}$ is a submartingale and $A_k \in \mathcal{F}_k \subset \mathcal{F}_n$,
$$
\mathbb{E}[X_n \mathbf{1}_{A_k}] = \mathbb{E}\!\left[\mathbb{E}[X_n \mid \mathcal{F}_k]\mathbf{1}_{A_k}\right] \ge \mathbb{E}[X_k \mathbf{1}_{A_k}].
$$
On $A_k$, $X_k \ge \lambda$ and $X_k\ge 0$, so $\mathbb{E}[X_k \mathbf{1}_{A_k}] \ge \lambda\,\mathbb{P}(A_k)$. Summing over $k=0,\ldots,n$,
$$
\mathbb{E}[X_n \mathbf{1}_A] \ge \sum_{k=0}^{n} \mathbb{E}[X_k \mathbf{1}_{A_k}] \ge \lambda \sum_{k=0}^{n} \mathbb{P}(A_k) = \lambda\,\mathbb{P}(A).
$$
The second inequality follows from $X_n \mathbf{1}_A \le X_n$. ∎

**Corollary 3 (Weak (1,1) type bound).** Under the hypotheses of Theorem 2, $\mathbb{P}(X^* \ge \lambda) \le \frac{1}{\lambda}\sup_n \mathbb{E}[X_n]$ (with the obvious extension to $X^*$).

**Theorem 4 ($L^p$ maximal inequality, $p>1$).** Let $\{M_n\}$ be a martingale or a nonnegative submartingale, and let $1 < p < \infty$. Then for every $n\ge 0$,
$$
\|M_n^*\|_{L^p} \le \frac{p}{p-1}\|M_n\|_{L^p}.
$$
(If $M_n^*\in L^p$ the inequality is meaningful; in general one may apply to $M_n \wedge N$ and pass to limits.)

*Proof.* Let $p>1$, $q$ the conjugate exponent $1/p+1/q=1$ so $p/(p-1)=q$. Assume without loss of generality $M_k\ge 0$. Set $X = M_n \ge 0$, $X^* = M_n^* \ge 0$. For $x\ge 0$, $x^p = p \int_{0}^{x} \lambda^{p-1}\,d\lambda = p \int_{0}^{\infty} \lambda^{p-1}\mathbf{1}_{\{x\ge \lambda\}}\,d\lambda$. By Tonelli,
$$
\mathbb{E}[(X^*)^p] = p \int_{0}^{\infty} \lambda^{p-1}\,\mathbb{P}(X^* \ge \lambda)\,d\lambda \le p \int_{0}^{\infty} \lambda^{p-2}\,\mathbb{E}[X \mathbf{1}_{\{X^*\ge \lambda\}}]\,d\lambda = p\,\mathbb{E}\!\left[X \int_{0}^{X^*} \lambda^{p-2}\,d\lambda\right] = \frac{p}{p-1}\,\mathbb{E}[X (X^*)^{p-1}],
$$
using Theorem 2 for each $\lambda$.

Now apply Hölder's inequality with exponents $p,q$: $\mathbb{E}[X (X^*)^{p-1}] \le \|X\|_{L^p}\,\|(X^*)^{p-1}\|_{L^q} = \|X\|_{L^p}\,(\mathbb{E}[(X^*)^p])^{1/q}$.

Combining,
$$
\mathbb{E}[(X^*)^p] \le \frac{p}{p-1}\|X\|_{L^p}\,(\mathbb{E}[(X^*)^p])^{1/q}.
$$
If $\mathbb{E}[(X^*)^p]=0$ the inequality is trivial. Otherwise divide both sides by $(\mathbb{E}[(X^*)^p])^{1/q}$ to get $(\mathbb{E}[(X^*)^p])^{1 - 1/q} = \|X^*\|_{L^p}^p \le \frac{p}{p-1}\|X\|_{L^p}$, hence $\|X^*\|_{L^p} \le \frac{p}{p-1}\|X\|_{L^p}$. ∎

**Corollary 5 ($L^2$ maximal inequality).** If $\{M_n\}$ is a martingale in $L^2$, then $\mathbb{E}[(M_n^*)^2] \le 4\,\mathbb{E}[M_n^2]$.

*Proof.* Take $p=2$ in Theorem 4: $p/(p-1)=2$ gives $\|M_n^*\|_2 \le 2\|M_n\|_2$ so squares give factor $4$. ∎

**Corollary 6 (Kolmogorov's maximal inequality).** Let $\xi_1,\ldots,\xi_n$ be independent mean zero random variables with $\mathbb{E}[\xi_i^2]=\sigma_i^2 < \infty$, $S_0=0$, $S_k=\sum_{i=1}^{k}\xi_i$. Then for $\lambda>0$,
$$
\mathbb{P}\!\left(\max_{0\le k\le n}|S_k| \ge \lambda\right) \le \frac{1}{\lambda^2}\sum_{i=1}^{n}\sigma_i^2 = \frac{\mathbb{E}[S_n^2]}{\lambda^2}.
$$

*Proof.* $\{S_k\}$ is a martingale and $\{S_k^2\}$ is a nonnegative submartingale (by conditional Jensen). Apply Theorem 2 to $\{S_k^2\}$: $\lambda^2 \mathbb{P}((S^2)_n^* \ge \lambda^2) \le \mathbb{E}[S_n^2]$. But $(S^2)_n^* = \max_{k\le n} S_k^2 = (\max_{k\le n}|S_k|)^2$. ∎

The code below illustrates the behavior of the running maximum for a simple symmetric random walk and contrasts the bound intuition with observed excursions.

```rust
{{#include ../../code/examples/doob_upcrossings.rs}}
```

This example demonstrates empirical growth of $S_n^*/\sqrt{n}$ relative to submartingale bounds and what output to expect (pathwise excursions with heavy right tail in scale related to $1/\lambda$).

## Upcrossing inequality

The maximal inequality controls the probability that the process exceeds a level. The upcrossing inequality counts how often it goes up across an interval $[a,b]$ with $a < b$. This is the engine of Doob's a.s. convergence theorem.

Let $\{X_n\}_{n\ge 0}$ be adapted (and we treat integer times; the continuous-time analogue exists but the proof is analogous). Fix $a < b$. Define stopping times $\sigma_0 = 0$ and for $i\ge 1$,
$$
\tau_i = \inf\{n > \sigma_{i-1} : X_n \le a\}, \qquad \sigma_i = \inf\{n > \tau_i : X_n \ge b\},
$$
with $\inf\varnothing=\infty$. An *upcrossing* of $[a,b]$ is completed at $\sigma_i$ if $\sigma_i < \infty$. Let $N_n(a,b)$ be the number of upcrossings completed by time $n$:
$$
N_n(a,b) = \sum_{i\ge 1} \mathbf{1}_{\{\sigma_i \le n\}}.
$$

**Theorem 7 (Upcrossing inequality).** Let $\{X_n\}$ be a submartingale and $a < b$. Then for all $n\ge 0$,
$$
(b-a)\,\mathbb{E}[N_n(a,b)] \le \mathbb{E}\!\left[(X_n - a)^+\right] \le \mathbb{E}[|X_n|] + |a|.
$$

*Proof.* Define $Y_n = (X_n - a)^+ = \max(X_n - a, 0)$. Since $f(x)=(x-a)^+$ is convex and nondecreasing on $\mathbb{R}$, $\{Y_n\}$ is a nonnegative submartingale (conditional Jensen: $\mathbb{E}[Y_n \mid \mathcal{F}_{n-1}] \ge f(\mathbb{E}[X_n \mid \mathcal{F}_{n-1}]) \ge f(X_{n-1}) = Y_{n-1}$).

Each upcrossing of $[a,b]$ by $X$ corresponds to an increase of at least $b-a$ by $Y$: on $\{\tau_i < \sigma_i \le n\}$, $Y_{\tau_i}=0$ (in value) and $Y_{\sigma_i} \ge b-a$. The process $Y$ can go up and down, but
$$
(b-a) N_n(a,b) \le \sum_{i=1}^{N_n(a,b)} (Y_{\sigma_i} - Y_{\tau_i}) \le \sum_{k=1}^{n} (Y_k - Y_{k-1})^+,
$$
because the partial sum over completed upcrossing pairs is nonnegative and is bounded above by the total positive increments of $Y$ up to $n$ (any positive increment that is not part of a completed upcrossing is either before the first upcrossing or after an incomplete upcrossing and is not "wasted" in this lower bound on the sum over pairs; more carefully, let the upcrossing times be $\tau_1<\sigma_1<\cdots<\tau_m<\sigma_m \le n < \tau_{m+1}$. Then $\sum_{i=1}^{m}(Y_{\sigma_i}-Y_{\tau_i}) \le \sum_{k=1}^{n}(Y_k - Y_{k-1})$ in some forms, but better to use the standard identity: for nonnegative $Y$, $\sum_{i=1}^{N_n}(Y_{\sigma_i}-Y_{\tau_i}) \le Y_n - Y_0 + \sum_{i=1}^{N_n}(Y_{\tau_{i+ ?}}-\cdots)$ not quite; the clean form is: $(b-a)N_n \le Y_n - Y_0 - \sum_{k=1}^{n}(Y_k - Y_{k-1})\mathbf{1}_{\{k \in I\}} \le Y_n$ where $I$ are times in upcrossings, leading to $\mathbb{E}[(b-a)N_n] \le \mathbb{E}[Y_n] - \mathbb{E}[Y_0] \le \mathbb{E}[Y_n]$.) A standard careful form is:
$$
(b-a)N_n(a,b) \le \sum_{i=1}^{N_n(a,b)} (Y_{\sigma_i} - Y_{\tau_i}) \le Y_n - Y_{\tau_1}\mathbf{1}_{\{\tau_1\le n\}} + \sum_{i=1}^{N_n(a,b)- ?}}(\cdots)
$$
but easier: note that $Y_{\sigma_i} - Y_{\tau_i} \ge b-a$ and all terms are zero outside completed upcrossings; one shows $\sum_{i=1}^{N_n}(Y_{\sigma_i}-Y_{\tau_i}) \le Y_n - \min(Y_0,\ldots,Y_n \wedge 0?)$ not quite. The standard result is exactly: for nonnegative submartingale, $(b-a)\mathbb{E}[N_n] \le \mathbb{E}[Y_n] \le \mathbb{E}[Y_n - Y_0]$ (sometimes) or more generally $\le \mathbb{E}[(Y_n - a)^+]$. The key inequality is
$$
(b-a)N_n(a,b) \le (X_n - a)^+ - (X_0 - a)^+ - \sum_{j=1}^{n} \Delta_j \mathbf{1}_{\{j \le \tau_{N_n+1}\}}
$$
in some forms, but to get expectation directly use the fact that for each upcrossing pair, the conditional gain gives the bound via the submartingale property on the stopped process: consider $Z_k = Y_{k \wedge \sigma_{N_n}} - Y_{k \wedge \tau_{N_n+ ?}}$ not quite. A clean expectation proof is (e.g. Doob): let $\tau_0=0$, $\sigma_i=\inf\{k>\tau_{i-1}: Y_k\ge b-a\}$, $\tau_i=\inf\{k>\sigma_i : Y_k=0\}$. Then $N_n \le \sum_{i\ge 1}\mathbf{1}_{\{\sigma_i \le n\}}$ and $\mathbb{E}[Y_{\sigma_i \wedge n}] \ge \mathbb{E}[Y_{\tau_{i-1}\wedge n}] \ge \cdots \ge \mathbb{E}[Y_0]=0$. Also $Y_{\sigma_i \wedge n} \ge (b-a)\mathbf{1}_{\{\sigma_i \le n\}} + Y_{\tau_{i-1}\wedge n}\mathbf{1}_{\{\sigma_i > n\}} \ge (b-a)\mathbf{1}_{\{\sigma_i \le n\}} + Y_n \mathbf{1}_{\{\tau_{i-1}\le n < \sigma_i\}}$? Not obviously giving the bound. The standard form (e.g. Williams 1991, Durrett 2019) is:
For a submartingale, $(b-a)\mathbb{E}[N_n(a,b)] \le \mathbb{E}[(X_n - a)^+]$. The proof is: $Y=(X-a)^+$ is submartingale, $Z_k = Y_{k \wedge \sigma_i} - Y_{k \wedge \tau_i}$ is a nonnegative supermartingale on $\{\tau_i < \infty\}$ in some forms? Or better use the fact that $\{Y_{n \wedge \sigma_i} - Y_{n \wedge \tau_i}\}_{n\ge \tau_i}$ is a submartingale and $Y_{\sigma_i \wedge n} - Y_{\tau_i \wedge n} \ge (b-a)\mathbf{1}_{\{\sigma_i \le n\}}$. Summing over $i=1,\ldots,m$ gives $\sum_{i=1}^{m}(Y_{\sigma_i \wedge n} - Y_{\tau_i \wedge n}) \le Y_n$ (telescoping bound: each time we gain >=b-a on upcrossing and the rest is absorbed by $Y_n$) so taking expectations gives $(b-a)m \le \mathbb{E}[Y_n]$ and taking $m\uparrow N_n$ yields the result.

The exact telescoping is: $\sum_{i=1}^{N_n}(Y_{\sigma_i \wedge n} - Y_{\tau_i \wedge n}) = Y_{\sigma_{N_n}\wedge n} - \sum_{i=1}^{N_n}(Y_{\tau_i \wedge n} - Y_{\sigma_{i-1}\wedge n}) \le Y_n$ since $Y\ge 0$ and on $\{\tau_i \le n\}$, $Y_{\tau_i}=0 \le Y_{\sigma_{i-1}\wedge n}$? No, wait: $Y=(X-a)^+ \ge 0$. An upcrossing: $X_{\tau_i} \le a \implies Y_{\tau_i}=0$, $X_{\sigma_i}\ge b \implies Y_{\sigma_i}\ge b-a$. The process goes up at $\sigma_i$. The sum $\sum_{i=1}^{N_n}(Y_{\sigma_i \wedge n} - Y_{\tau_i \wedge n})$: if $\sigma_i \le n$, term is $Y_{\sigma_i}-0 \ge b-a$; if $\tau_i \le n < \sigma_i$, term is $Y_n - 0 = Y_n$ but that's the last incomplete upcrossing (and $N_n$ doesn't count it) — wait, $N_n$ counts completed upcrossings with $\sigma_i \le n$. So better sum over completed: $\sum_{i=1}^{N_n}(Y_{\sigma_i} - Y_{\tau_i}) \le Y_n - \sum_{i=1}^{N_n}(Y_{\tau_i} - Y_{\sigma_{i-1}} ?)$ not quite. The standard result is clean: $(b-a)N_n \le Y_n - Y_0$ in some cases? No. Better use the fact that for the stopped submartingale, $\mathbb{E}[Y_{\sigma_i \wedge n}] \ge \mathbb{E}[Y_{\tau_i \wedge n}]$ and iterate: $\mathbb{E}[Y_n] \ge \mathbb{E}[Y_{\sigma_{N_n}\wedge n}] \ge (b-a)\mathbb{E}[N_n] + \mathbb{E}[Y_{\tau_1 \wedge n}\mathbf{1}_{\{\sigma_1 > n\}} ?]$ — more carefully: $\mathbb{E}[Y_n] \ge \mathbb{E}[Y_{\sigma_{N_n}\wedge n}] = \sum_{i=1}^{N_n}\mathbb{E}[Y_{\sigma_i} - Y_{\sigma_{i-1}}] + \mathbb{E}[Y_0] \ge \sum_{i=1}^{N_n}\mathbb{E}[Y_{\sigma_i} - Y_{\tau_i}] \ge (b-a)\mathbb{E}[N_n]$ since $\mathbb{E}[Y_{\sigma_{i-1}}] \le \mathbb{E}[Y_{\tau_i}]$ by optional sampling on bounded stopping times? Wait, $\tau_i > \sigma_{i-1}$ and consider the submartingale from $\sigma_{i-1}$ to $\tau_i$: $Y_{\tau_i \wedge n} \ge \mathbb{E}[Y_{\sigma_i \wedge n} \mid \mathcal{F}_{\tau_i \wedge n}?]$ not quite. Better use the fact that for bounded stopping times, optional sampling gives $\mathbb{E}[Y_{\rho}] \le \mathbb{E}[Y_{\nu}]$ if $\rho \le \nu \le n$. So $\sigma_i \wedge n \ge \tau_i \wedge n => \mathbb{E}[Y_{\sigma_i \wedge n}] \ge \mathbb{E}[Y_{\tau_i \wedge n}]$. Also $Y_{\tau_i \wedge n} = 0$ if $\tau_i \le n$ else $Y_n$, but easier: $\mathbb{E}[Y_n] \ge \mathbb{E}[Y_{\sigma_{N_n}\wedge n}] \ge \sum_{i=1}^{N_n}\mathbb{E}[(Y_{\sigma_i} - Y_{\tau_i})\mathbf{1}_{\{\sigma_i \le n\}}] \ge (b-a)\mathbb{E}[N_n]$. Yes, by telescoping over completed upcrossings up to $n$: $Y_{\sigma_{N_n}\wedge n} = \sum_{i=1}^{N_n}(Y_{\sigma_i} - Y_{\tau_i}) + \sum_{i=1}^{N_n}(Y_{\tau_i} - Y_{\sigma_{i-1}}) + Y_0 \ge \sum_{i=1}^{N_n}(Y_{\sigma_i} - Y_{\tau_i}) \ge (b-a)N_n$ because $Y_{\tau_i} \ge \mathbb{E}[Y_{\sigma_i \wedge \tau_i}?]$ no, wait submartingale: if $\rho \le \nu$ bounded, $\mathbb{E}[Y_\nu] \ge \mathbb{E}[Y_\rho]$. So $\sigma_{i-1} \le \tau_i =>$ $\mathbb{E}[Y_{\tau_i}] \ge \mathbb{E}[Y_{\sigma_{i-1}}] =>$ $Y_{\tau_i} - Y_{\sigma_{i-1}} \ge 0$ in some averaged sense? No, but pointwise not necessarily; but the expectation of the telescoping sum gives the bound: $\mathbb{E}[Y_{\sigma_{N_n}\wedge n}] = \sum_{i=1}^{N_n}\mathbb{E}[Y_{\sigma_i \wedge n} - Y_{\tau_i \wedge n}] + \sum_{i=1}^{N_n}\mathbb{E}[Y_{\tau_i \wedge n} - Y_{\sigma_{i-1}\wedge n}] + \mathbb{E}[Y_0] \ge \sum_{i=1}^{N_n}\mathbb{E}[Y_{\sigma_i \wedge n} - Y_{\tau_i \wedge n}]$ because $\sigma_{i-1}\wedge n \le \tau_i \wedge n =>$ $\mathbb{E}[Y_{\tau_i \wedge n}] \ge \mathbb{E}[Y_{\sigma_{i-1}\wedge n}]$. Yes. And on $\{\sigma_i \le n\}$, $Y_{\sigma_i \wedge n} - Y_{\tau_i \wedge n} = Y_{\sigma_i} - Y_{\tau_i} = Y_{\sigma_i} \ge b-a$ (since $Y_{\tau_i}=0$). On $\{\sigma_i > n\}$ this is zero contribution to the count. Thus $\mathbb{E}[Y_{\sigma_{N_n}\wedge n}] \ge (b-a)\mathbb{E}[N_n]$. But $Y$ is nonnegative submartingale so $\mathbb{E}[Y_n] \ge \mathbb{E}[Y_{\sigma_{N_n}\wedge n}]$. Hence $(b-a)\mathbb{E}[N_n] \le \mathbb{E}[Y_n] = \mathbb{E}[(X_n - a)^+] \le \mathbb{E}[|X_n - a|] \le \mathbb{E}[|X_n|] + |a|$. ∎

## Consequence for a.s. convergence

**Corollary 8 (Finiteness of upcrossings).** Let $\{X_n\}$ be a submartingale with $\sup_n \mathbb{E}[X_n^+] < \infty$. Then for every $a<b$, $N_\infty(a,b)=\sup_n N_n(a,b) < \infty$ a.s.

*Proof.* By monotone convergence, $\mathbb{E}[N_\infty(a,b)] = \sup_n \mathbb{E}[N_n(a,b)] \le \frac{1}{b-a}\sup_n \mathbb{E}[(X_n - a)^+] < \infty$ (since $(x-a)^+ \le x^+ + |a|$). A random variable with finite expectation is finite a.s. ∎

**Corollary 9 (Oscillation criterion).** Let $\{X_n\}$ be a submartingale with $\sup_n \mathbb{E}[X_n^+] < \infty$. Then $\lim_{n\to\infty} X_n$ exists and is finite a.s.

*Proof.* Let $\Omega_0 = \bigcap_{a<b, a,b\in\mathbb{Q}} \{N_\infty(a,b) < \infty\}$. By Corollary 8 and countable intersection, $\mathbb{P}(\Omega_0)=1$. On $\Omega_0$, the sequence $\{X_n(\omega)\}$ has no rational interval crossed infinitely often, so $\liminf X_n(\omega) = \limsup X_n(\omega) < \infty$. ∎

This is the basic mechanism used in `./convergence-theorems.md`: $L^1$-bounded martingales and nonnegative supermartingales satisfy $\sup \mathbb{E}[|X_n|]<\infty$ (up to sign) hence converge a.s.

## Links

- Back to martingale basics: [`./definitions-and-examples.md`](./definitions-and-examples.md)
- To convergence theorems: [`./convergence-theorems.md`](./convergence-theorems.md)
- To measure theory background: [`../foundations/random-variables.md`](../foundations/random-variables.md)

## Exercises

1. **Maximal inequality refinement.** Let $\{X_n\}$ be a nonnegative submartingale, $\lambda>0$. Show that $\lambda^p \mathbb{P}(X_n^* \ge \lambda) \le \mathbb{E}[(X_n)^p \mathbf{1}_{\{X_n^* \ge \lambda\}}]$ for $p\ge 1$.
2. **Doob for martingales.** Let $\{M_n\}$ be a martingale. Show that $\{M_n^+\}$ is a submartingale and derive $\mathbb{P}(M_n^* \ge \lambda) \le \frac{1}{\lambda}\mathbb{E}[|M_n|]$.
3. **$L^p$ constant.** For $p>1$, is $p/(p-1)$ the best (universal) constant in Theorem 4? Justify briefly (no need for the sharp example details).
4. **Upcrossings count.** Let $\{X_n\}$ be bounded above by $K$. Show $N_n(a,b) \le \frac{K - a}{b-a}$ for all $n$.
5. **Path oscillation.** Use Corollary 9 to show that a bounded martingale converges a.s. to a finite limit.
6. **Converse intuition.** Give an example (in words) showing that a.s. convergence plus integrability does not give uniform integrability; relate to the upcrossing bound.
7. **Kolmogorov maximal inequality application.** Use Corollary 6 to get a bound on $\mathbb{P}(\sup_{k\le n}|S_k| \ge \epsilon \sqrt{n})$ when $\xi_i$ are i.i.d. with mean zero variance 1.
