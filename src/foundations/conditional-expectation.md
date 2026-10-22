# Conditional Expectation and Regular Conditionals

Probabilistic conditioning is the cornerstone of stochastic processes: how to update information when we learn something, and how to form best predictors. In elementary probability, `$\mathbb{E}[X\mid Y=y]$` is defined when `$Y$` takes finitely or countably many values. With continuous variables, the event `$Y=y$` can have probability zero. Conditioning on a single value is then ambiguous. This chapter builds the measure-theoretic theory that resolves this ambiguity, first defining `$\mathbb{E}[X\mid\mathcal{G}]$` as a random variable via the Radon–Nikodym theorem, then developing its properties, and finally constructing regular conditional distributions that restore a conditional density/kernel view. The perspective is foundational: `$\mathbb{E}[X\mid\mathcal{F}_t]$` is the germ of Doob martingales and of prediction in general processes.

## The problem of conditioning on zero-probability events

**Definition 1 (Regular conditional form attempt).** Given an integrable random variable `$X$` and a random variable `$Y$` on `$(\Omega,\mathcal{F},\mathbb{P})$` with values in some measurable space `$(E,\mathcal{E})$` and distribution `$\mu_Y(B)=\mathbb{P}(Y\in B)$`, a regular version of `$\mathbb{E}[X\mid Y=y]$` is a measurable function `$f:(E,\mathcal{E})\to(\mathbb{R},\mathcal{B}(\mathbb{R}))$` with
$$
\mathbb{P}(X\in A,\ Y\in B)=\int_B f(y)\,\mu_Y(dy),\quad A\in\mathcal{B}(\mathbb{R}),\ B\in\mathcal{E}.
$$
(analogously for conditional probability `$\mathbb{P}(X\in A\mid Y=y)=f_A(y)$).

**Example 2 (Ambiguity without structure).** Let `$(U,V)$` be uniform on the square `$[0,1]^2$` and let `$Y=U$.` Any function `$g(V)$` with `$\mathbb{E}[g(V)]=0$` gives an alternative candidate `$f(U)+g(V)$` for `$\mathbb{E}[f(U)\mid Y]$`? More directly, conditional on `$Y=y\in(0,1)$` (a null event), one might describe the conditional law of `$V$` as still `$U(0,1)$` or as any other measure depending on an unmeasurable choice; the conditional expectation `$\mathbb{E}[h(U,V)\mid Y=y]$` is not uniquely determined by the joint law on that null fiber unless we fix a version. 

The key point: null sets matter. A sensible definition must specify the random variable up to almost sure equality, not the value on every fiber.

## The Radon–Nikodym definition of conditional expectation

**Definition 3 (Conditional expectation given a sub-σ-algebra).** Let `$X\in L^1(\Omega,\mathcal{F},\mathbb{P})$` and let `$\mathcal{G}\subseteq\mathcal{F}$` be a σ-algebra. The conditional expectation of `$X$` given `$\mathcal{G}$` is a random variable `$Z$` such that
1. `$Z$` is `$\mathcal{G}$`-measurable;
2. `$Z\in L^1(\Omega,\mathcal{G},\mathbb{P})$` (in particular integrable);
3. For every `$G\in\mathcal{G}$`, `$$\int_G X\,d\mathbb{P}=\int_G Z\,d\mathbb{P}.$$`

We write `$Z=\mathbb{E}[X\mid\mathcal{G}]$` (a.s. equality is understood).

**Theorem 4 (Existence and uniqueness of conditional expectation).** For any `$X\in L^1(\mathcal{F})$` and any sub-σ-algebra `$\mathcal{G}\subseteq\mathcal{F}$`, `$\mathbb{E}[X\mid\mathcal{G}]$` exists and is unique `$\mathbb{P}$`-almost surely.

*Proof.* (Existence) Define finite signed measures on `$(\Omega,\mathcal{G})$` by
$$
\nu^+(G)=\int_G X^+\,d\mathbb{P},\quad \nu^-(G)=\int_G X^-\,d\mathbb{P},\qquad G\in\mathcal{G}.
$$
Both are finite (since `$X^\pm\in L^1$`) and absolutely continuous with respect to `$\mathbb{P}|_\mathcal{G}$` (the restriction). By the Radon–Nikodym theorem (for σ-finite, in particular finite, measures), there exist `$\mathcal{G}$`-measurable nonnegative integrable functions `$Z^+,Z^-$ with `$\nu^\pm(G)=\int_G Z^\pm d\mathbb{P}|_\mathcal{G}$.` Set `$Z=Z^+-Z^-$.` Then `$Z\in L^1(\mathcal{G})$, `$Z is `$\mathcal{G}$`-measurable, and for all `$G\in\mathcal{G}$`,
`$$\int_G X\,d\mathbb{P}=\nu^+(G)-\nu^-(G)=\int_G Z^+\,d\mathbb{P}-\int_G Z^-\,d\mathbb{P}=\int_G Z\,d\mathbb{P}.$$`
(Uniqueness) If `$Z,Z'$ are two versions, then `$W=Z-Z'$ is `$\mathcal{G}$`-measurable and `$\int_G W d\mathbb{P}=0$ for all `$G\in\mathcal{G}$.` Take `$G_n=\{W\ge 1/n\}\in\mathcal{G}$`: `$\frac1n \mathbb{P}(G_n)\le \int_{G_n}W\le 0$` so `$\mathbb{P}(G_n)=0$`, union over n gives `$W\le 0$ a.s.; symmetric for `$W\ge 0$.` Thus `$Z=Z'$ a.s. ∎

**Remark 1.** The theorem rests on Radon–Nikodym for σ-finite measures (Billingsley, 1995; Rudin, 1987). The signed case uses Jordan decomposition.

## Special cases and notation

**Definition 5 (Conditional expectation given a random variable).** For `$X\in L^1$` and a random variable `$Y:(\Omega,\mathcal{F})\to(E,\mathcal{E})$,` define `$$\mathbb{E}[X\mid Y]=\mathbb{E}[X\mid \sigma(Y)],$$` where `$\sigma(Y)=\{Y^{-1}(B): B\in\mathcal{E}\}\subseteq\mathcal{F}$.` Also write `$\mathbb{E}[X\mid Y_1,\ldots,Y_n]=\mathbb{E}[X\mid \sigma(Y_1,\ldots,Y_n)]$.`

**Example 6 (Discrete partition).** Let `$\{B_n\}_{n\ge1}\subset\mathcal{F}$` be a partition with `$\mathbb{P}(B_n)>0$`, `$\mathcal{G}=\sigma(\{B_n\})$.` For `$X\in L^1$`, the `$\mathcal{G}$`-measurable functions are exactly those constant on each `$B_n$.` The identity `$\int_{B_n} X=\int_{B_n} Z = Z(\omega)\mathbb{P}(B_n)$`, `$\omega\in B_n$, gives the elementary version
`$$\mathbb{E}[X\mid\mathcal{G}](\omega)=\sum_{n\ge1}\frac{\mathbb{E}[X\mathbf{1}_{B_n}]}{\mathbb{P}(B_n)}\mathbf{1}_{B_n}(\omega),\quad \text{a.s.}$$`
(When some `$\mathbb{P}(B_n)=0$`, the value on `$B_n$` is irrelevant.)

**Example 7 (Joint density case).** Let `$(X,Y)$` have joint density `$f_{X,Y}(x,y)$` on `$\mathbb{R}^2$` with respect to Lebesgue, `$f_Y(y)=\int f(x,y)dx>0$` on a set. Define `$g(y)=\int x \frac{f_{X,Y}(x,y)}{f_Y(y)}dx$` (Bayesian regression). Then `$Z=g(Y)$` is `$\sigma(Y)$`-measurable, and for bounded measurable `$h$, `$\mathbb{E}[X h(Y)]=\iint x h(y) f=\int g(y) h(y) f_Y(y)dy=\mathbb{E}[g(Y)h(Y)]$,` which matches the integral identity for all indicators of `$\sigma(Y)$.` Thus `$\mathbb{E}[X\mid Y]=g(Y)$` a.s. (Durrett, 2019).

**Example 8 (Exponential race and memorylessness).** Let `$T_1,T_2$` be i.i.d. exponential(λ), `$S=T_1+T_2$, `$M=\min(T_1,T_2)$.` Elementary conditioning gives the well-known "inspection paradox" facts; in the measure-theoretic form, `$\mathbb{E}[h(T_1,T_2)\mid S]$` is well-defined a.s. by Definition 3 and coincides with the uniform-size-bias kernel on the simplex (Feller, 1971).

## Basic properties of conditional expectation

All equalities and inequalities below hold `$\mathbb{P}$-almost surely (on the set where both sides are defined).

**Theorem 9 (Linearity, monotonicity, positivity).** Let `$X,Y\in L^1$, a,b\in\mathbb{R}, \mathcal{G}\subseteq\mathcal{F}$. Then
- `$\mathbb{E}[aX+bY\mid\mathcal{G}]=a\mathbb{E}[X\mid\mathcal{G}]+b\mathbb{E}[Y\mid\mathcal{G}]$` a.s.
- If `$X\ge 0$` a.s., then `$\mathbb{E}[X\mid\mathcal{G}]\ge 0$` a.s.
- (Monotonicity) `$X\le Y$ a.s. ⇒ `$\mathbb{E}[X\mid\mathcal{G}]\le \mathbb{E}[Y\mid\mathcal{G}]$` a.s.

*Proof.* Linearity: check integral identity on any `$G\in\mathcal{G}$.` Positivity: let `$G_n=\{\mathbb{E}[X\mid\mathcal{G}]< -1/n\}\in\mathcal{G}$`; then `$0\le \int_{G_n}X=\int_{G_n}\mathbb{E}[X\mid\mathcal{G}]\le -\frac1n\mathbb{P}(G_n)$, so `$\mathbb{P}(G_n)=0$, union gives nonnegative a.s. Monotonicity follows from linearity+positivity. ∎

**Theorem 10 (Extraction of measurable factors).** Let `$X\in L^1$, `$Z$ be bounded and `$\mathcal{G}$`-measurable. Then `$$\mathbb{E}[Z X\mid\mathcal{G}]=Z\,\mathbb{E}[X\mid\mathcal{G}],\quad \text{a.s.}$$` If `$Z\ge 0$` and `$Z X\in L^1$, the same holds.

*Proof.* (bounded case) For indicator `$Z=\mathbf{1}_H$, `$H\in\mathcal{G}$, and any `$G\in\mathcal{G}$, `$\int_G \mathbf{1}_H X=\int_{G\cap H}X=\int_{G\cap H}\mathbb{E}[X\mid\mathcal{G}]=\int_G \mathbf{1}_H \mathbb{E}[X\mid\mathcal{G}]$`; extend by linearity to simple, then by MCT/DCT to bounded measurable. Nonnegative case: take bounded approximants `$Z_n=Z\wedge n\uparrow Z$` and apply MCT on both sides via the integral identity (Williams, 1991). ∎

**Theorem 11 (Tower property).** Let `$\mathcal{H}\subseteq\mathcal{G}\subseteq\mathcal{F}$` be σ-algebras, `$X\in L^1$.` Then
`$$\mathbb{E}\!\left[\mathbb{E}[X\mid\mathcal{G}]\mid\mathcal{H}\right]=\mathbb{E}[X\mid\mathcal{H}]=\mathbb{E}\!\left[\mathbb{E}[X\mid\mathcal{H}]\mid\mathcal{G}\right],\quad \text{a.s.}$$`
*Proof.* All three are `$\mathcal{H}$`-measurable (middle trivial, first by definition, third because `$\mathcal{H}$-measurable ⇒ conditioning on larger `$\mathcal{G}$` gives same). For any `$H\in\mathcal{H}\subseteq\mathcal{G}$, `$\int_H \mathbb{E}[X\mid\mathcal{G}]=\int_H X=\int_H \mathbb{E}[X\mid\mathcal{H}]$` and `$\int_H \mathbb{E}[\mathbb{E}[X\mid\mathcal{H}]\mid\mathcal{G}]=\int_H \mathbb{E}[X\mid\mathcal{H}]$`; uniqueness completes. ∎

**Theorem 12 (Independence criterion).** Suppose `$X\in L^1$` is independent of the σ-algebra `$\mathcal{G}\subseteq\mathcal{F}$.` Then `$$\mathbb{E}[X\mid\mathcal{G}]=\mathbb{E}[X],\quad \text{a.s.}$$`
*Proof.* The constant `$c=\mathbb{E}[X]$` is `$\mathcal{G}$`-measurable. For any `$G\in\mathcal{G}$, independence of `$X,\mathbf{1}_G$` gives `$\int_G X=\mathbb{E}[X\mathbf{1}_G]=\mathbb{E}[X]\mathbb{E}[\mathbf{1}_G]=\int_G c$.` By uniqueness the result follows. ∎

**Theorem 13 (Conditional Jensen's inequality).** Let `$\phi:\mathbb{R}\to\mathbb{R}$` be convex and let `$X\in L^1$` with `$\phi(X)\in L^1$.` Then for any `$\mathcal{G}\subseteq\mathcal{F}$`,
`$$\phi\!\left(\mathbb{E}[X\mid\mathcal{G}]\right)\le \mathbb{E}[\phi(X)\mid\mathcal{G}],\quad \text{a.s.}$$`
*Proof.* For convex `$\phi$, `$\phi(x)=\sup_{i\in I}(a_i x + b_i)$` over countably many affine minorants (or just use the standard subdifferential form); then `$\mathbb{E}[\phi(X)\mid\mathcal{G}]\ge \mathbb{E}[a_i X + b_i\mid\mathcal{G}]=a_i \mathbb{E}[X\mid\mathcal{G}]+b_i$ a.s. for all i, and taking sup (over a countable dense set) gives the inequality a.s. (Durrett, 2019; Williams, 1991). ∎

**Corollary 14 (Conditional triangle inequalities).** If `$X\in L^p$, `$p\ge1$, then `$\left|\mathbb{E}[X\mid\mathcal{G}]\right|\le \mathbb{E}[|X|\mid\mathcal{G}]$` a.s. and `$\|\mathbb{E}[X\mid\mathcal{G}]\|_{L^p}\le \|X\|_{L^p}$.` (latter: raise to p, take expectation, tower.)

## `$L^2$` projection and conditional variance

**Theorem 15 (`$L^2$` projection property).** Let `$X\in L^2(\Omega,\mathcal{F},\mathbb{P})$, `$\mathcal{G}\subseteq\mathcal{F}$.` Then `$Y^*=\mathbb{E}[X\mid\mathcal{G}]$` is the unique (a.s.) `$\mathcal{G}$`-measurable element of `$L^2(\mathcal{G})$` minimizing `$$\mathbb{E}\!\left[(X-Y)^2\right]$$` over `$Y\in L^2(\mathcal{G})$,` and it is the orthogonal projection: for every `$Y\in L^2(\mathcal{G})$,`
`$$\mathbb{E}\!\left[(X-Y^*)Y\right]=0,\qquad \mathbb{E}\!\left[(X-Y)^2\right]=\mathbb{E}\!\left[(X-Y^*)^2\right]+\mathbb{E}\!\left[(Y^*-Y)^2\right].$$`

*Proof.* Take any `$Y\in L^2(\mathcal{G})$` bounded (dense). Then `$Y^* Y\in L^1$` (Cauchy–Schwarz) and `$\mathbb{E}[(X-Y^*)Y]=\mathbb{E}\!\left[\mathbb{E}[(X-Y^*)Y\mid\mathcal{G}]\right]=\mathbb{E}\!\left[Y\,\mathbb{E}[(X-Y^*)\mid\mathcal{G}]\right]=\mathbb{E}[Y (Y^*-Y^*)]=0$`. Orthogonality and the Pythagorean identity follow. Uniqueness of minimizer in a Hilbert space is standard. Conversely, if `$Y^*\in L^2(\mathcal{G})$` is orthogonal to all indicators in `$\mathcal{G}$`, it satisfies the integral identity, hence equals conditional expectation a.s. (Billingsley, 1995). ∎

**Definition 16 (Conditional variance).** For `$X\in L^2$, `$$\operatorname{Var}(X\mid\mathcal{G})=\mathbb{E}\!\left[(X-\mathbb{E}[X\mid\mathcal{G}])^2\mid\mathcal{G}\right]=\mathbb{E}[X^2\mid\mathcal{G}]-\left(\mathbb{E}[X\mid\mathcal{G}]\right)^2,\quad \text{a.s.}$$`

**Theorem 17 (Law of total variance).** For `$X\in L^2$, `$$\operatorname{Var}(X)=\mathbb{E}\!\left[\operatorname{Var}(X\mid\mathcal{G})\right]+\operatorname{Var}\!\left(\mathbb{E}[X\mid\mathcal{G}]\right).$$`
*Proof.* Decompose `$X-\mathbb{E}X = (X-\mathbb{E}[X\mid\mathcal{G}]) + (\mathbb{E}[X\mid\mathcal{G}]-\mathbb{E}X)$. The cross term has conditional expectation zero given `$\mathcal{G}$`, so unconditional expectation zero; take second moment and apply tower to the first part: `$\mathbb{E}[(X-\mathbb{E}[X\mid\mathcal{G}])^2]=\mathbb{E}[\operatorname{Var}(X\mid\mathcal{G})]$. The second is variance of the `$\mathcal{G}$`-measurable conditional mean. ∎

## Doob–Dynkin lemma and the form `$\mathbb{E}[X\mid Y]$

**Lemma 18 (Doob–Dynkin).** Let `$(\Omega,\mathcal{F})$`, `$(E,\mathcal{E})$` be measurable spaces, `$Y:\Omega\to E$` `$\mathcal{F}/\mathcal{E}$`-measurable, and let `$Z:\Omega\to\mathbb{R}$` be `$\sigma(Y)$`-measurable and real-valued. Then there exists a measurable function `$f:(E,\mathcal{E})\to(\mathbb{R},\mathcal{B}(\mathbb{R}))$` such that `$$Z(\omega)=f(Y(\omega))\quad \text{for all }\omega\in\Omega.$$` (If `$Z\ge 0$, `$f\ge 0$` measurable; if bounded, bounded.)

*Proof.* For indicators `$Z=\mathbf{1}_{Y^{-1}(B)}=\mathbf{1}_B\circ Y$, take `$f=\mathbf{1}_B$.` For simple functions linear combination. For nonnegative `$\sigma(Y)$`-measurable, there are simple `$Z_n\uparrow Z$, $Z_n=f_n\circ Y$, $f_n$ simple nondecreasing; set `$f(y)=\sup_n f_n(y)\in [0,\infty]$, measurable; then `$f(Y)=Z$.` For real-valued, decompose into positive/negative. (This holds for general measurable spaces without extra conditions; for standard Borel targets the same form is standard; see Williams, 1991; Kallenberg, 2021.) ∎

**Definition 19 (Conditional expectation as a function of the conditioning variable).** By Definition 5 and Lemma 18, if `$Y:(\Omega,\mathcal{F})\to(E,\mathcal{E})$, there is a measurable `$f:(E,\mathcal{E})\to\mathbb{R}$` with `$$\mathbb{E}[X\mid Y](\omega)=f(Y(\omega)),\quad \mathbb{P}\text{-a.s.}$$` We write `$f(y)=\mathbb{E}[X\mid Y=y]$` (a kernel notation, defined up to `$\mu_Y$`-null sets in `$E$`).

## Regular conditional distributions

**Definition 20 (Regular conditional distribution).** Let `$Y:(\Omega,\mathcal{F})\to(E,\mathcal{E})$` and `$X:(\Omega,\mathcal{F})\to(F,\mathcal{F}')$` be random variables. A regular conditional distribution of `$X$` given `$Y$` is a map `$\kappa: E\times \mathcal{F}' \to [0,1]$` such that
1. For each fixed `$y\in E$, $B\mapsto \kappa(y,B)$` is a probability measure on `$(F,\mathcal{F}')$`.
2. For each fixed `$B\in\mathcal{F}'$, $y\mapsto \kappa(y,B)$` is `$\mathcal{E}$`-measurable.
3. For all `$B\in\mathcal{F}', A\in\mathcal{E}$, `$$\mathbb{P}(X\in B,\ Y\in A)=\int_A \kappa(y,B)\,\mu_Y(dy),\qquad \mu_Y=\mathbb{P}\circ Y^{-1}.$$`

When `$X$ is real-valued, `$\kappa(y,\cdot)$` is a conditional distribution function family.

**Theorem 21 (Existence for standard Borel spaces).** If `$(F,\mathcal{F}')$` is a standard Borel space (e.g. Polish, or a Borel subset of a Polish space with Borel σ-algebra), then for any `$(E,\mathcal{E})$` and any random variables `$X:(\Omega,\mathcal{F})\to F$, Y:(\Omega,\mathcal{F})\to E$`, there exists a regular conditional distribution `$\kappa$` of `$X$` given `$Y$.` Moreover it is unique `$\mu_Y$-almost everywhere in `$y$`.

*Proof idea.* (Construction sketch, following Billingsley, 1995; Kallenberg, 2021) Since `$F$` is standard Borel, there is a Borel isomorphism to a subset of `$\mathbb{R}$` (or directly use the rationals/cumulative distribution functions). Define for rationals `$q$`, `$G_q(y)=\mathbb{P}(X\le q \mid Y=y)=f_q(y)$ via Doob–Dynkin (a version of the conditional CDF). For fixed `$y$`, modify `$G_\cdot(y)$` on countably many rationals to form a proper CDF (nondecreasing, right-continuous limits, between 0 and 1) on a `$\mu_Y$`-full set by removing a countable union of null sets (from countable rational checks). This CDF induces a probability measure `$\kappa(y,\cdot)$` on `$(\mathbb{R},\mathcal{B}(\mathbb{R}))$` (Kolmogorov extension on intervals). Check measurability for intervals, extend by monotone class to all Borel sets; verify the integral identity (3) for intervals, extend to rectangles and to the product algebra. Uniqueness `$\mu_Y$-a.e. follows from uniqueness of measures on a π-system (intervals/rationals) and of the conditional versions. Transport back to `$F$.` ∎

**Remark 2 (Pathological spaces).** Regular conditional distributions do not always exist on arbitrary measurable spaces; the standard Borel (Polish) assumption is sufficient in most probabilistic settings (Durrett, 2019; Kallenberg, 2021).

**Theorem 22 (Disintegration formula).** Let `$\kappa(y,\cdot)$` be a regular conditional distribution of `$X\in F$` given `$Y\in E$` (standard Borel `$F$`), and let `$h:F\times E \to \mathbb{R}$` be bounded measurable (or nonnegative measurable). Then
`$$\mathbb{E}[h(X,Y)]=\iint_{E\times F} h(x,y)\,\kappa(y,dx)\,\mu_Y(dy),$$`
and in particular for `$h(x)=g(x)$`, `$$\mathbb{E}[g(X)]=\int_E \left(\int_F g(x)\,\kappa(y,dx)\right)\mu_Y(dy),$$`
with `$$\mathbb{E}[g(X)\mid Y=y]=\int_F g(x)\,\kappa(y,dx),\quad \mu_Y\text{-a.s. in }y.$$`

*Proof.* For `$h(x,y)=g(x)\mathbf{1}_A(y)$, `$g$ bounded measurable on `$F$, $A\in\mathcal{E}$, (3) gives `$\mathbb{E}[g(X)\mathbf{1}_A(Y)]=\int_A \left(\int_F g(x)\kappa(y,dx)\right)\mu_Y(dy)$; the inner integral is measurable in `$y$` by monotone class on `$g$.` The right side is exactly `$\int_A f(y)\mu_Y(dy)$` with `$f(y)=\int g\,d\kappa(y,\cdot)$`, and left side `$\int_A \mathbb{E}[g(X)\mid Y]d\mu_Y\circ ?$` but more directly `$\mathbb{E}[g(X)\mathbf{1}_A(Y)]=\int_A \mathbb{E}[g(X)\mid \sigma(Y)]d\mathbb{P}=\int_A f_g(Y)d\mathbb{P}=\int_A f_g(y)\mu_Y(dy)$ with `$f_g(Y)=\mathbb{E}[g(X)\mid Y]$`; uniqueness a.s. in `$y$` gives the formula for `$f_g$.` Extend to bounded measurable `$h$` on product by the usual π–λ (or approximation by simple functions on rectangles), and to nonnegative by MCT. ∎

## Conditional independence

**Definition 23 (Conditional independence).** Let `$\mathcal{G},\mathcal{A},\mathcal{B}\subseteq\mathcal{F}$` be σ-algebras. We say `$\mathcal{A},\mathcal{B}$` are conditionally independent given `$\mathcal{G}$` if for all `$A\in\mathcal{A}, B\in\mathcal{B}$`,
`$$\mathbb{P}(A\cap B\mid\mathcal{G})=\mathbb{P}(A\mid\mathcal{G})\,\mathbb{P}(B\mid\mathcal{G}),\quad \text{a.s.}$$`
Equivalently (for bounded or integrable random variables), for all bounded `$\mathcal{A}$-measurable `$U$`, bounded `$\mathcal{B}$`-measurable `$V$, `$\mathbb{E}[U V\mid\mathcal{G}]=\mathbb{E}[U\mid\mathcal{G}]\mathbb{E}[V\mid\mathcal{G}]$ a.s. (and equivalently `$\mathbb{E}[V\mid\mathcal{G}\vee\mathcal{A}]=\mathbb{E}[V\mid\mathcal{G}]$ a.s. under some integrability).

The chain rule / Markov property in later chapters is exactly this form with `$\mathcal{G}=\mathcal{F}_t$`.

## Worked examples (with proofs of the identity)

**Example 24 (Conditioning on a σ(Y)-measurable event gives the kernel).** Let `$X$` have regular conditional distribution `$\kappa(y,\cdot)$` given `$Y=y$.` Then for bounded `$g$, `$\mathbb{E}[g(X)\mid Y]=\int g(x)\kappa(Y,dx)$ a.s., which matches the disintegration.

**Example 25 (Binomial/mixture view).** If `$N\mid P\sim \operatorname{Binomial}(n,P)$`, `$P$` with some law on (0,1), then `$\mathbb{E}[N\mid P]=nP$, `$\operatorname{Var}(N\mid P)=nP(1-P)$, and total variance follows by Theorem 17.

## Conditional expectation inequalities (completing the toolkit)

**Theorem 26 (Conditional Cauchy–Schwarz).** For `$X,Y\in L^2$,`
`$$\left|\mathbb{E}[X Y\mid\mathcal{G}]\right|\le \left(\mathbb{E}[X^2\mid\mathcal{G}]\right)^{1/2}\left(\mathbb{E}[Y^2\mid\mathcal{G}]\right)^{1/2},\quad \text{a.s.}$$`
*Proof.* Apply conditional Jensen to `$(tX+Y)^2\ge0$ in `$t$` (quadratic form nonnegative a.s.), same algebra as unconditional. ∎

**Theorem 27 (Contraction in `$L^p$`, and monotone convergence/ Fatou for conditional).** For `$X\in L^p$, $p\ge1$, `$\|\mathbb{E}[X\mid\mathcal{G}]\|_{L^p}\le \|X\|_{L^p}$.` If `$0\le X_n\uparrow X$ a.s. and `$X\in L^1$, then `$\mathbb{E}[X_n\mid\mathcal{G}]\uparrow \mathbb{E}[X\mid\mathcal{G}]$ a.s. If `$X_n\ge 0$, `$\mathbb{E}[\liminf_n X_n\mid\mathcal{G}]\le \liminf_n \mathbb{E}[X_n\mid\mathcal{G}]$ a.s. (conditional Fatou), and conditional DCT holds under `$|X_n|\le Y\in L^1$.

*Proof sketches.* `$L^p$ contraction: `$|\mathbb{E}[X\mid\mathcal{G}]|^p \le (\mathbb{E}[|X|\mid\mathcal{G}])^p \le \mathbb{E}[|X|^p\mid\mathcal{G}]$ by conditional Jensen with `$\phi(z)=|z|^p$, then take expectation (tower). Conditional MCT: monotonicity from Theorem 9 gives limit `$Z=\sup_n \mathbb{E}[X_n\mid\mathcal{G}] \le \mathbb{E}[X\mid\mathcal{G}]$ a.s.; for any `$G\in\mathcal{G}$, `$\int_G Z = \sup_n \int_G \mathbb{E}[X_n\mid\mathcal{G}]=\sup_n \int_G X_n = \int_G X = \int_G \mathbb{E}[X\mid\mathcal{G}]$ by unconditional MCT, hence `$Z=\mathbb{E}[X\mid\mathcal{G}]$ a.s. Conditional Fatou: apply conditional MCT to `$Y_{n,k}=\inf_{j\ge n, j\le k}X_j \uparrow \inf_{j\ge n}X_j$ as $k\to\infty$, then let $n\to\infty$. Conditional DCT follows from Fatou on `$Y-X_n\ge0$` and `$Y+X_n\ge0$.` (Williams, 1991; Durrett, 2019.) ∎

## Closing: toward processes

Conditional expectation provides the filtration-driven update rule. For a stochastic process adapted to a filtration `$(\mathcal{F}_t)_{t\ge0}$`, the process `$M_t=\mathbb{E}[X\mid\mathcal{F}_t]$` is a Doob martingale (whenever defined in `$L^1$`). Regular conditionals allow writing `$\mathbb{E}[g(X_{t+s})\mid \mathcal{F}_t]=\int g(x)\,P_t(s, X_t, dx)$` in Markov settings, connecting directly to transition kernels. These are the seeds developed in Part II (martingales) and beyond.

## Exercises

1. **Uniqueness refinement.** Show that if `$Z,Z'$ satisfy (1)-(3) of Definition 3, then `$Z=Z'$ on a `$\mathbb{P}$`-full set in `$\mathcal{G}$` (not just in `$\mathcal{F}$).` Why does this matter?

2. **Tower and extraction.** Let `$X\in L^2$, $\mathcal{H}\subseteq\mathcal{G}$. Prove `$\mathbb{E}[(X-\mathbb{E}[X\mid\mathcal{G}])(\mathbb{E}[X\mid\mathcal{G}]-\mathbb{E}[X\mid\mathcal{H}])]=0$` directly using tower and extraction.

3. **Conditional Jensen equality case.** Let `$\phi$ be strictly convex, `$X\in L^1$, $\phi(X)\in L^1$.` Show that `$\phi(\mathbb{E}[X\mid\mathcal{G}])=\mathbb{E}[\phi(X)\mid\mathcal{G}]$` a.s. implies that `$X$` is `$\mathcal{G}$`-measurable a.s. (on the set where the conditional mean is finite).

4. **Doob–Dynkin construction detail.** For `$Z\ge 0$` `$\sigma(Y)$`-measurable, let `$f_n\uparrow f$ be the simple-function approximants from the proof of Lemma 18. Show `$f(Y(\omega))=Z(\omega)$` for all `$\omega$`.

5. **Disintegration for product measures.** Let `$(X,Y)$` be independent with values in standard Borel spaces. Find the regular conditional distribution `$\kappa(y,dx)$` of `$X$` given `$Y=y$, and verify the disintegration formula for a product function.

6. **Conditional variance decomposition.** Give a second proof of Theorem 17 by writing `$\operatorname{Var}(X)=\mathbb{E}[X^2]-(\mathbb{E}X)^2$` and expanding `$\mathbb{E}[X^2]=\mathbb{E}[\operatorname{Var}(X\mid\mathcal{G})+(\mathbb{E}[X\mid\mathcal{G}])^2]$`.

7. **Counterexample intuition (regular conditionals).** Describe briefly (in words) why a space of all bounded functions with product σ-algebra can fail to admit regular conditional distributions for certain projections; why standard Borel avoids this. (No citation to a specific theorem number; state the structural point.)

```rust
{{#include ../../code/examples/conditional_expectation.rs}}
```
This example demonstrates empirical conditional means on a discrete partition, verification of the tower property, and orthogonality of the residual to indicator functions; numerical output is printed in tables for fixed seeds so the identities hold approximately in the simulated sample.