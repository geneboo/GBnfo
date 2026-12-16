# Aggregate Loss Modeling: From First Principles to Insurance Premiums and Operational-Risk Capital

**Gene Boo, 2016, 2023**

> **Author's Note & Disclaimer.** The author is not a research mathematician. He is a former financial-sector quantitative modeller and practitioner who builds practical mathematical models for risk measurement, capital carving, and supervisory compliance. Derivations in this book aim for operational transparency, numerical auditability, and working intuition rather than theorem-proof completeness. Regularity conditions, edge cases, and measure-theoretic subtleties are stated where they change a calculation, a grid boundary, or a governance decision; readers seeking formal proofs should consult the standard actuarial and extreme-value references listed in Appendix C. Nothing in this text constitutes legal, regulatory, actuarial sign-off, or institution-specific validation.

> **Layperson style.** Each chapter asks a practical question, explains the answer in ordinary language, derives the mathematical result, decodes the symbols, gives a worked example or computational check, and states what can go wrong. No institution-specific empirical result is claimed. The accompanying **`combo_agg_loss_modeling_lab.ipynb`** contains all runnable code, without an external engine. Synthetic examples are not production model validation.

**Concepts covered (not all legacy APIs reproduced):** compound Poisson/Weibull/Gamma, negative-binomial and empirical frequency PGFs, convolution and Panjer, first-order local moment matching, step and empirical severity, reflected KDE, EVT/GPD splicing, FFT and negative exponential damping, stop-loss insurance, VaR/ES, Euler capital carving, parameter sensitivity, ORX/IMDC-inspired risk-cell bootstrapping with **Student-t jitter (default ν=30)**, Gaussian comparisons, external proxy credibility, machine-learning covariates, historical Remetrica-style percentile-table concepts (not a reconstructed Excel exporter), and analytical/Monte Carlo validation. Corrections are documented at the end.

**Reader's map:** Part I establishes probability, moments, frequency, and severity (Chapters 1–4); Part II computes the aggregate distribution (Chapters 5–8); Part III covers empirical, reflected KDE, and body–tail splicing (Chapter 9); Part IV covers VaR/ES, insurance layers, capital carving, and sensitivity (Chapters 10–13); Part V explores sparse-data bootstrap, Student-t jitter, and multi-cell dependency (Chapters 14–16); Part VI integrates ML covariates, validation benchmarks, and the worked decision chain (Chapters 17–19); and Part VII provides symbol, correction, and bibliographic appendices (Appendices A–C). Read the chapters in order, then run the notebook sections with matching names.

**Conventions:** Losses are nonnegative; time horizon is one year unless stated. $N$ is the count; $X_i$ is event severity; $S=\sum_{i=1}^N X_i$ with $S=0$ for $N=0$. $F_Y(y)=P(Y\le y)$ is a cumulative distribution (CDF); $f_Y$ is a density when it exists; $p_j$ is probability at grid node $jh$; $E$ is expectation; $\operatorname{Var}$ is variance. $\alpha$ is a confidence level, while $\xi$ is GPD shape. Parameters called $\theta$ elsewhere are always qualified by context. **An equation is a model conditional on its assumptions, not an empirical guarantee.**


## Part I · Chapter 1. What are we trying to estimate?

**Intuition.** A bank can have no fraud incident this year, three small errors next year, and a rare technology outage the year after. An insurer faces the same calendar lottery for property or liability claims. Notice that two separate mechanisms drive the year-end bill: *how many* incidents happen during the year, and *how large* each incident turns out to be. A model that tracks only the average annual loss hides the exact bad-year spikes that wipe out earnings or breach capital buffers.

**Formal model.** Fix a one-year horizon unless stated otherwise. Let $N\in\{0,1,2,\ldots\}$ be the random annual event count, and let $X_1,X_2,\ldots\ge 0$ be the nonnegative loss amounts of individual events. Under the *baseline* compound (collective-risk) assumption, the severities $X_1,X_2,\ldots$ are independent and identically distributed (iid) with common cumulative distribution function (CDF) $F_X(x)=P(X\le x)$, and the entire sequence $(X_i)_{i\ge 1}$ is independent of $N$. The annual aggregate loss is
$$S=\sum_{i=1}^{N}X_i,\qquad S\big|_{N=0}=0.$$
The convention $S=0$ when $N=0$ (the empty sum) puts a discrete probability mass—an *atom*—of at least $P(N=0)$ at zero. Even when individual event severities are strictly positive and continuous, $F_S(s)=P(S\le s)$ is a *mixed* distribution: a jump of size $P(N=0)$ at $s=0$, plus a continuous curve on $s>0$.

That single function $F_S(s)$ feeds every downstream decision in this book:

- expected annual loss $E[S]$ for budgeting and baseline pricing,
- high quantiles $\operatorname{VaR}_\alpha(S)$ and tail averages $\operatorname{ES}_\alpha(S)$ for economic capital and internal risk limits,
- expected payouts $E[\min\{(S-d)_+,L\}]$ for aggregate stop-loss insurance, and
- cell-by-cell capital carving across business lines or risk types.

**Probability decoder.**

- $P(A)$ is the long-run fraction of hypothetical repetitions of the year in which event $A$ happens.
- $E[X]$ is the probability-weighted average of $X$, defined whenever the underlying sum or integral converges absolutely. For heavy-tailed models, $E[X]$ can be infinite even though every simulated draw is finite.
- A quantile at confidence level $\alpha\in(0,1)$ is the generalized inverse $q_\alpha=\inf\{s\in\mathbb R:F_S(s)\ge\alpha\}$—the smallest loss level at or below which at least fraction $\alpha$ of the probability sits. Using $\inf$ with $\ge$ keeps quantiles well-defined at jumps (such as $s=0$).
- "iid and independent of $N$" means knowing how big event 1 was tells you nothing about event 2, and knowing this year had 12 events instead of 2 does not shift the size distribution of each event.

**A first calculation.** If a year produces exactly two events of sizes $40$ and $70$, the total is deterministically $S=40+70=110$. Now suppose instead that every event has fixed size $50$, while $N\in\{0,1,2,3\}$ takes probabilities $(0.50, 0.30, 0.15, 0.05)$:

| Event count $n$ | Annual loss $s=50n$ | Probability $P(N=n)$ | Cumulative $F_S(s)$ |
|---:|---:|---:|---:|
| $0$ | $0$ | $0.50$ | $0.50$ |
| $1$ | $50$ | $0.30$ | $0.80$ |
| $2$ | $100$ | $0.15$ | $0.95$ |
| $3$ | $150$ | $0.05$ | $1.00$ |

The expected annual loss is $0(0.50)+50(0.30)+100(0.15)+150(0.05)=37.5$. Half of all years cost nothing ($F_S(0)=0.50$), so $q_{0.50}=0$. At $\alpha=0.95$, $F_S(100)=0.95$, giving $q_{0.95}=100$; at $\alpha=0.96$, the quantile jumps to $q_{0.96}=150$. Budgeting only $37.5$ leaves the firm short in 20% of years.

**Scope warning.** Real operational and insurance portfolios routinely break the baseline:

- *Dependence and common shocks:* one cloud outage or payment-rail failure hits multiple business lines in the same week, coupling counts and severities.
- *Reporting thresholds and deductibles:* internal operational-loss databases often drop events below a collection threshold (say $10{,}000$), creating left truncation or censoring that distorts both observed count rates and observed average size.
- *Inflation and exposure drift:* a loss from six years ago does not sit on today's balance-sheet scale.
- *Recoveries and timing:* gross loss, insurance recovery, and legal recovery can land in different accounting years.
- *Business changes:* launching a new digital channel changes $N$ and $X$ before historical averages catch up.

Later chapters relax or stress these assumptions explicitly rather than hiding them inside fitted parameters.


## Chapter 2. Expected values, conditional reasoning and random-sum moments

**Intuition.** Under the baseline independence assumptions, the average annual loss is simply the average number of events multiplied by the average event size. Variance is less obvious because two separate sources of noise stack on top of each other: even if every event were identical in size, the count would fluctuate; even if the count were fixed every year, the event sizes would fluctuate.

**Derivation of mean and variance.** Assume $E[N^2]<\infty$ and $E[X^2]<\infty$. Set $\mu=E[X]$ and $v=\operatorname{Var}(X)=E[X^2]-\mu^2$. Conditioning on $N=n$ (with the convention that the empty sum for $n=0$ has mean $0$ and variance $0$), linearity of expectation yields
$$E[S\mid N=n]=\sum_{i=1}^{n}E[X_i]=n\mu.$$
Averaging over $N$ via the *tower property* (law of iterated expectations) gives
$$\boxed{E[S]=E\big[E[S\mid N]\big]=E[N\mu]=E[N]\mu.}$$
Because $X_1,\ldots,X_n$ are independent given $N=n$, cross-covariances vanish and $\operatorname{Var}(S\mid N=n)=nv$. Applying the law of total variance yields
$$\begin{aligned}
\operatorname{Var}(S)
&=E\big[\operatorname{Var}(S\mid N)\big]+\operatorname{Var}\big(E[S\mid N]\big)\\
&=E[Nv]+\operatorname{Var}(N\mu)\\
&=\boxed{E[N]v+\operatorname{Var}(N)\mu^2.}
\end{aligned}$$

**Term decoder.** $E[N]v$ captures variation in individual event sizes around $\mu$; $\operatorname{Var}(N)\mu^2$ captures variation in how many events occur around $E[N]$. In the compound Poisson special case $N\sim\operatorname{Poisson}(\lambda)$, both $E[N]$ and $\operatorname{Var}(N)$ equal $\lambda$, so the $\lambda\mu^2$ terms cancel:
$$\operatorname{Var}(S)=\lambda(E[X^2]-\mu^2)+\lambda\mu^2=\lambda E[X^2],$$
giving the compact pair
$$\boxed{E[S]=\lambda\mu,\qquad \operatorname{Var}(S)=\lambda E[X^2].}$$
When counts are overdispersed ($\operatorname{Var}(N)>E[N]$, common in operational risk when incident rates fluctuate with macro or control regimes), the extra $(\operatorname{Var}(N)-E[N])\mu^2$ term pushes aggregate variance above $\lambda E[X^2]$.

**Worked example.** Let $N\sim\operatorname{Poisson}(3)$, $E[X]=100$, and $E[X^2]=25{,}000$. Then $v=25{,}000-100^2=15{,}000$.

- Severity component: $E[N]v=3\times 15{,}000=45{,}000$.
- Frequency component: $\operatorname{Var}(N)\mu^2=3\times 100^2=30{,}000$.
- Total: $E[S]=3\times 100=300$ and $\operatorname{Var}(S)=45{,}000+30{,}000=75{,}000=3\times 25{,}000$ (standard deviation $\approx 273.86$).

If instead $N$ has the same mean $3$ but variance $6$ (for instance, negative binomial with $r=3,q=1/2$), $E[S]$ stays $300$, while the frequency component doubles from $30{,}000$ to $60{,}000$ and $\operatorname{Var}(S)$ rises to $105{,}000$. Even with identical mean and variance, two distributions can have wildly different $99.9\%$ quantiles because moments summarize the body far more strongly than the far right tail.

**When it fails.**

- *Count-dependent severity:* during a systemic outage or surge year, backlogs and overtime can make individual events costlier when $N$ is high. Under conditional iid assumptions given $N$, the exact mean is $E[S]=E\big[N\,E[X\mid N]\big]$, which differs from $E[N]E[X]$ whenever $N$ and $E[X\mid N]$ covary.
- *Correlated severities:* if $\operatorname{Cov}(X_i,X_j\mid N=n)=c>0$ for $i\ne j$, then $\operatorname{Var}(S\mid N=n)=nv+n(n-1)c$, adding $c\,E[N(N-1)]$ to $\operatorname{Var}(S)$.
- *Infinite moments:* if $X$ follows a heavy-tailed GPD with $\xi\ge 1/2$, $E[X^2]=\infty$ and the variance identity no longer produces a finite number.


## Chapter 3. Frequency: Poisson, negative binomial and empirical counts

**Intuition.** Frequency models describe the random count of incidents inside a reporting window. Poisson is the natural first benchmark when incidents arrive independently at a steady rate. Negative binomial adds a knob for extra year-to-year clustering (overdispersion). Empirical count distributions take observed annual frequencies directly when you do not want to force a parametric shape.

**Probability generating function (PGF).** For any nonnegative integer-valued count $N$, define
$$G_N(z)=E[z^N]=\sum_{n=0}^{\infty}P(N=n)z^n,\qquad |z|\le 1.$$
Because $\sum_{n\ge 0}P(N=n)=1$, the series converges absolutely on the closed unit disk $|z|\le 1$ (including on the complex unit circle $z=e^{it}$, which is how Chapter 8 feeds frequencies straight into the FFT). Differentiating term by term and evaluating at $z=1$ (from the left if needed) recovers factorial moments:
$$G_N'(1)=E[N],\qquad G_N''(1)=E[N(N-1)],$$
so
$$\operatorname{Var}(N)=G_N''(1)+G_N'(1)-\big(G_N'(1)\big)^2.$$

**Poisson derivation.** With rate $\lambda>0$ and $P(N=n)=e^{-\lambda}\lambda^n/n!$ for $n=0,1,2,\ldots$,
$$\begin{aligned}
G_N(z)
&=\sum_{n=0}^{\infty}e^{-\lambda}\frac{(\lambda z)^n}{n!}
=e^{-\lambda}\sum_{n=0}^{\infty}\frac{(\lambda z)^n}{n!}\\
&=e^{-\lambda}e^{\lambda z}=\boxed{e^{\lambda(z-1)}.}
\end{aligned}$$
Differentiating gives $G_N'(z)=\lambda e^{\lambda(z-1)}$ and $G_N''(z)=\lambda^2 e^{\lambda(z-1)}$. At $z=1$, $E[N]=\lambda$ and $\operatorname{Var}(N)=\lambda^2+\lambda-\lambda^2=\lambda$ (equidispersion). A second practical property is *aggregation*: the sum of independent $\operatorname{Poisson}(\lambda_1)$ and $\operatorname{Poisson}(\lambda_2)$ counts has PGF $e^{\lambda_1(z-1)}e^{\lambda_2(z-1)}=e^{(\lambda_1+\lambda_2)(z-1)}$, so it is $\operatorname{Poisson}(\lambda_1+\lambda_2)$.

**Negative binomial (and Gamma–Poisson intuition).** With shape $r>0$ and parameter $q\in(0,1)$,
$$P(N=n)=\frac{\Gamma(n+r)}{n!\,\Gamma(r)}\,q^r(1-q)^n,\qquad n=0,1,2,\ldots,$$
and
$$G_N(z)=\left(\frac{q}{1-(1-q)z}\right)^r.$$
For integer $r$, a single geometric count (number of failures before the first success, $P(K=k)=q(1-q)^k$) has PGF $\sum_{k\ge 0}q[(1-q)z]^k=q/[1-(1-q)z]$, so summing $r$ independent copies raises that PGF to the $r$-th power; the generalized binomial series extends the formula to any real $r>0$. The exact same law arises when $N\mid\Lambda\sim\operatorname{Poisson}(\Lambda)$ and the unobserved annual rate $\Lambda$ varies randomly as $\operatorname{Gamma}(r,(1-q)/q)$—a clean explanation for why clustering creates overdispersion. Differentiating $G_N(z)$ yields
$$E[N]=\frac{r(1-q)}{q},\qquad \operatorname{Var}(N)=\frac{r(1-q)}{q^2}=\frac{E[N]}{q}>E[N].$$
At $r=4,q=1/2$, $E[N]=4$ and $\operatorname{Var}(N)=8$, doubling the Poisson variance at the same mean.

**Binomial and empirical counts.**

- *Binomial$(n,q)$:* $n$ independent exposures each producing at most one event with probability $q\in[0,1]$ have $G_N(z)=(1-q+qz)^n$, mean $nq$, and variance $nq(1-q)<nq$ (*underdispersion*).
- *Empirical:* given probabilities $a_0,a_1,\ldots,a_K$ summing to $1$,
$$G_N(z)=\sum_{k=0}^{K}a_k z^k=a_0+z\big(a_1+z(a_2+\cdots+z a_K)\big).$$
Evaluating via Horner's rule takes $K$ multiplications and $K$ additions, avoiding repeated powers of complex numbers inside FFT loops.

| Frequency model | PGF $G_N(z)$ | Mean $E[N]$ | Variance $\operatorname{Var}(N)$ | Variance vs. mean |
|---|---|---|---|---|
| Poisson$(\lambda)$ | $e^{\lambda(z-1)}$ | $\lambda$ | $\lambda$ | Equal |
| Negative binomial$(r,q)$ | $[q/(1-(1-q)z)]^r$ | $r(1-q)/q$ | $r(1-q)/q^2$ | Strictly larger |
| Binomial$(n,q)$ | $(1-q+qz)^n$ | $nq$ | $nq(1-q)$ | Smaller (for $q>0$) |
| Empirical $(a_0,\ldots,a_K)$ | $\sum_{k=0}^K a_k z^k$ | $\sum_{k=0}^K k a_k$ | $\sum_{k=0}^K k^2 a_k - E[N]^2$ | Unrestricted |

**Decoder and pitfalls.** $\lambda$ has units of events per year; $r>0$ governs overdispersion (smaller $r$ at fixed mean means wilder year-to-year swings); $q\in(0,1)$ is a probability parameter, never a quantile (and watch software conventions: some libraries swap $q$ and $1-q$). An observed sample mean count from a short history can badly understate $\lambda$ when rare years have not yet occurred or when reporting thresholds changed mid-window.


## Chapter 4. Severity: Weibull, Gamma, exponential, lognormal and GPD

**Intuition.** Severity models the size of *one* incident. Two distributions can match the median and interquartile range almost identically while disagreeing by an order of magnitude at the $99.9$-th percentile. Choosing a severity family is therefore a statement about how fast the right-hand survival function $P(X>x)$ decays as $x$ grows large.

**Weibull.** For shape $k>0$ and scale $\eta>0$, with $x\ge 0$,
$$F_X(x)=1-e^{-(x/\eta)^k},\qquad f_X(x)=\frac{k}{\eta}\left(\frac{x}{\eta}\right)^{k-1}e^{-(x/\eta)^k}.$$
To derive the $m$-th raw moment ($m>-k$), substitute $u=(x/\eta)^k$. Then $x=\eta u^{1/k}$, $du=\frac{k}{\eta}(x/\eta)^{k-1}dx$, so $f_X(x)\,dx=e^{-u}\,du$ and
$$E[X^m]=\int_0^{\infty}x^m f_X(x)\,dx=\eta^m\int_0^{\infty}u^{(1+m/k)-1}e^{-u}\,du=\boxed{\eta^m\Gamma(1+m/k),}$$
where $\Gamma(a)=\int_0^{\infty}u^{a-1}e^{-u}\,du$. The shape $k$ flips the tail regime sharply:

- $k<1$ (stretched exponential / subexponential): density blows up as $x\downarrow 0$ yet stays integrable because $F_X(0)=0$, while the right tail decays slower than any exponential.
- $k=1$: reduces to the exponential distribution with mean $\eta$.
- $k>1$: lighter right tail than exponential (for $k=2$, Rayleigh).

**Gamma (and exponential).** For shape $a>0$ and scale $b>0$ (note: *scale*, not rate $1/b$),
$$f_X(x)=\frac{x^{a-1}e^{-x/b}}{\Gamma(a)b^a},\qquad x>0.$$
Using $\Gamma(a+1)=a\Gamma(a)$ gives $E[X]=ab$, $E[X^2]=a(a+1)b^2$, and $\operatorname{Var}(X)=ab^2$. Exponential with mean $b$ is the special case $\operatorname{Gamma}(1,b)$. Independent Gamma variables sharing the same scale $b$ add cleanly: $\sum_{i=1}^n\operatorname{Gamma}(a_i,b)\sim\operatorname{Gamma}(\sum_{i=1}^n a_i,b)$, which powers the exact compound Poisson–Gamma series benchmark in Chapter 18.

**Lognormal.** If $\log X\sim N(m,s^2)$ with $s>0$, then for every real $p$,
$$E[X^p]=E[e^{p\log X}]=\exp\!\left(pm+\tfrac{1}{2}p^2s^2\right)<\infty.$$
In particular, $E[X]=e^{m+s^2/2}$ and $E[X^2]=e^{2m+2s^2}$. Every positive polynomial moment exists, yet the positive moment-generating function $E[e^{tX}]=\int_0^{\infty}e^{tx}f_X(x)\,dx$ diverges to $+\infty$ for every $t>0$ because $e^{tx}$ eventually beats $\exp(-(\log x-m)^2/(2s^2))$. That is why Chapter 8 uses *negative* exponential damping $e^{-\theta X}$ ($\theta>0$), where $E[e^{-\theta X}]\le 1$ always converges.

**Generalized Pareto Distribution (GPD).** Given a high threshold $u$, model the exceedance $Y=X-u\mid X>u$ with shape $\xi\in\mathbb R$ and scale $\beta>0$:
$$G(y)=\begin{cases}
1-(1+\xi y/\beta)^{-1/\xi}, & \xi\ne 0,\\
1-e^{-y/\beta}, & \xi=0.
\end{cases}$$
The support depends on the sign of $\xi$:

- $\xi>0$ (heavy power-law / Fréchet domain): $y\ge 0$; $E[Y^m]$ is finite only when $m<1/\xi$.
- $\xi=0$ (exponential / Gumbel domain): $y\ge 0$; all polynomial moments are finite.
- $\xi<0$ (bounded / Weibull domain): $0\le y\le -\beta/\xi$; setting $G(y)=1$ above $-\beta/\xi$ is mandatory so survival does not turn complex or negative.

For $\xi<1$, $E[Y]=\beta/(1-\xi)$; for $\xi<1/2$, $E[Y^2]=2\beta^2/[(1-\xi)(1-2\xi)]$.

**Proof of the GPD mean without a wrong endpoint.** For any nonnegative $Y$, $E[Y]=\int_0^{y_{\max}}P(Y>y)\,dy$, with $y_{\max}=\infty$ when $\xi\ge 0$ and $y_{\max}=-\beta/\xi$ when $\xi<0$. For $\xi\ne 0,1$,
$$\int_0^{y_{\max}}(1+\xi y/\beta)^{-1/\xi}\,dy=\left[\frac{\beta}{\xi-1}(1+\xi y/\beta)^{1-1/\xi}\right]_{0}^{y_{\max}}.$$
When $0<\xi<1$, the exponent $1-1/\xi$ is negative, so as $y\to\infty$ the upper boundary term vanishes; when $\xi<0$, the exponent $1-1/\xi$ is strictly positive, so at $y_{\max}=-\beta/\xi$ the base $1+\xi y/\beta$ hits $0$ and the upper boundary term *also* vanishes. In both cases only the lower limit $y=0$ survives, giving $-\frac{\beta}{\xi-1}=\frac{\beta}{1-\xi}$. When $\xi\ge 1$, the integral diverges at $+\infty$.

| Severity family | Tail behavior | Finite polynomial moments | Positive MGF $E[e^{tX}]$ ($t>0$) |
|---|---|---|---|
| Weibull $(k<1)$ | Subexponential (stretched) | All $m>-k$ | Infinite |
| Weibull $(k\ge 1)$ | Exponential ($k=1$) or lighter ($k>1$) | All $m>-k$ | Finite for small $t$ ($k=1$) or all $t$ ($k>1$) |
| Gamma $(a,b)$ | Exponential decay $x^{a-1}e^{-x/b}$ | All $m>-a$ | Finite for $t<1/b$ |
| Lognormal $(m,s^2)$ | Subexponential | All $p\in\mathbb R$ | Infinite for all $t>0$ |
| GPD $(\xi,\beta)$ | Power law ($\xi>0$), exp ($\xi=0$), bounded ($\xi<0$) | $m<1/\xi$ (if $\xi>0$) | Infinite for $\xi>0$ |

**Practical note.** Extreme-value theory (Pickands–Balkema–de Haan) guarantees the GPD only as an asymptotic limit as $u$ approaches the upper endpoint under regularity conditions, never as an exact finite-sample law at an arbitrary cutoff. Always inspect mean-excess plots, parameter stability across candidate thresholds $u$, exceedance counts, and confidence intervals (Chapter 9 covers splicing and truncated moments in full).



## Part II · Chapter 5. Convolution: how individual losses become annual losses

**Intuition.** Suppose a year produces two independent losses that sum to $100$. The first might be $20$ and the second $80$, or $40$ and $60$, or $0.5$ and $99.5$, or any other nonnegative pair adding to $100$. Convolution is the accounting operation that sums (or integrates) the probability of every possible split. Once you know the distribution of a $1$-event total, a $2$-event total, a $3$-event total, and so on, the annual aggregate distribution is just their frequency-weighted average.

**Two-event and $n$-event convolution.** Let $X_1,X_2\ge 0$ be independent with common CDF $F_X$ and (when continuous on $(0,\infty)$) density $f_X$. For any $s\ge 0$, conditioning on $X_1=x$ requires $X_2\le s-x$, which can happen only for $0\le x\le s$ because $X_2\ge 0$:
$$F_{X_1+X_2}(s)=P(X_1+X_2\le s)=\int_0^s F_X(s-x)\,f_X(x)\,dx.$$
Differentiating with respect to $s$ under standard regularity conditions (using $F_X(0)=0$ for the boundary term when there is no atom at zero) yields the convolution density
$$f_{X_1+X_2}(s)=\int_0^s f_X(x)\,f_X(s-x)\,dx=(f_X * f_X)(s),\qquad s>0.$$
Repeating this step defines the $n$-fold convolution recursively:
$$F_X^{*0}(s)=\mathbf 1_{s\ge 0},\qquad F_X^{*1}(s)=F_X(s),\qquad F_X^{*n}(s)=\int_0^s F_X^{*(n-1)}(s-x)\,dF_X(x)\quad (n\ge 2),$$
with corresponding densities $f_X^{*n}=f_X^{*(n-1)}*f_X$ whenever $X$ has no atoms. Writing the integral in Lebesgue–Stieltjes form $dF_X(x)$ matters in practice because insurance deductibles and policy limits create discrete point masses that an ordinary Riemann density misses.

**Compounding over random $N$.** By the law of total probability, conditioning on $N=n$ gives, for every $s\ge 0$,
$$\boxed{F_S(s)=P(N=0)+\sum_{n=1}^{\infty}P(N=n)\,F_X^{*n}(s).}$$
Two zero-loss traps show up immediately in code:

- *Do not drop the $N=0$ term.* Because $F_X^{*0}(s)=\mathbf 1_{s\ge 0}$, $P(N=0)$ sits as an atom at $s=0$ and shifts $F_S(s)$ upward at every $s\ge 0$. Dropping it makes the CDF sum to $1-P(N=0)$ instead of $1$.
- *Zero-severity events add more mass at zero.* If individual severities can themselves equal zero (for example, $p_0=P(X=0)>0$ after a per-occurrence deductible), then $S=0$ occurs whenever all $N$ events equal zero:
$$P(S=0)=\sum_{n=0}^{\infty}P(N=n)\,p_0^n=G_N(p_0).$$
For $N\sim\operatorname{Poisson}(\lambda)$, this equals $e^{\lambda(p_0-1)}=e^{-\lambda(1-p_0)}$, which matches the starting value $s_0$ of Panjer recursion in Chapter 7.

**Discrete worked example.** Let $X$ take values $\{0,10,20\}$ with probabilities $(0.2,0.5,0.3)$. For two independent events ($n=2$), list all pairs $(x_1,x_2)$ summing to each total $s$:

| Total $s$ | Contributing pairs $(x_1,x_2)$ | $P(X_1+X_2=s)$ | Cumulative $F_X^{*2}(s)$ |
|---:|---|---:|---:|
| $0$ | $(0,0)$ | $0.2\times 0.2=0.04$ | $0.04$ |
| $10$ | $(0,10),(10,0)$ | $2\times(0.2\times 0.5)=0.20$ | $0.24$ |
| $20$ | $(0,20),(20,0),(10,10)$ | $2\times 0.06+0.25=0.37$ | $0.61$ |
| $30$ | $(10,20),(20,10)$ | $2\times(0.5\times 0.3)=0.30$ | $0.91$ |
| $40$ | $(20,20)$ | $0.3\times 0.3=0.09$ | $1.00$ |

The probabilities sum to $1.00$, and the mean is $0(0.04)+10(0.20)+20(0.37)+30(0.30)+40(0.09)=22=2\times 11=2E[X]$.

**Numerical difficulty.** Evaluating $n$-fold convolutions directly up to $n_{\max}$ on an $M$-node grid costs $O(n_{\max}M^2)$ operations (or nested numerical integrals in the continuous case). Chapters 6–8 replace brute-force enumeration with moment-preserving discretization, Panjer recursion, and Fast Fourier Transform (FFT) multiplication.


## Chapter 6. From a continuous severity to a probability grid

**Intuition.** Grid algorithms—both Panjer recursion and FFT—require discrete probabilities $p_0,p_1,\ldots,p_{M-1}$ living at evenly spaced nodes $x_j=jh$ for step size $h>0$. Naively evaluating $h f_X(jh)$ fails badly: it blows up when $f_X(x)\to\infty$ near $x=0$ (as in Weibull with $k<1$ or Gamma with $a<1$), misses point masses, and drifts away from the true mean $E[X]$. First-order local moment matching fixes all three issues by splitting every grid interval's probability mass between its left and right endpoints so both the mass and the first moment on that interval are preserved exactly.

**Grid geometry: $M$ nodes mean $M-1$ intervals.** Place $M$ nodes at $x_j=jh$ for $j=0,1,\ldots,M-1$. Those $M$ nodes span **$M-1$ full intervals** $[jh,(j+1)h]$ for $j=0,1,\ldots,M-2$, reaching maximum representable loss $x_{\max}=(M-1)h$. Define the CDF $F(x)=P(X\le x)$ and the partial (truncated) first moment
$$m_1(x)=E\big[X\,\mathbf 1_{X\le x}\big]=\int_{[0,x]} t\,dF(t).$$
On interval $j$, the probability mass and first-moment contribution (excluding any point mass already counted at the left endpoint $jh$) are
$$\Delta F_j=F\big((j+1)h\big)-F(jh),\qquad \Delta m_j=m_1\big((j+1)h\big)-m_1(jh).$$
Because $X\in(jh,(j+1)h]$ on this increment, $jh\,\Delta F_j\le \Delta m_j\le (j+1)h\,\Delta F_j$. Split $\Delta F_j$ into nonnegative weights $w_{L,j}$ placed at node $jh$ and $w_{R,j}$ placed at node $(j+1)h$ by solving the two linear equations
$$w_{L,j}+w_{R,j}=\Delta F_j,\qquad jh\,w_{L,j}+(j+1)h\,w_{R,j}=\Delta m_j.$$
Subtracting $jh$ times the first equation from the second leaves $h\,w_{R,j}=\Delta m_j-jh\,\Delta F_j$, giving
$$\boxed{w_{R,j}=\frac{\Delta m_j-jh\,\Delta F_j}{h},\qquad w_{L,j}=\Delta F_j-w_{R,j}.}$$
By the bounds on $\Delta m_j$, both $w_{L,j}\ge 0$ and $w_{R,j}\ge 0$ automatically (up to tiny floating-point rounding near $0$). Accumulate the node probabilities across all $j=0,\ldots,M-2$:
$$p_0=F(0)+w_{L,0},\qquad p_j=w_{R,j-1}+w_{L,j}\;\;(1\le j\le M-2),\qquad p_{M-1}=w_{R,M-2}.$$

**Exact conservation check.** Summing $p_j$ and $jh\,p_j$ telescopes across all $M-1$ intervals:
$$\sum_{j=0}^{M-1}p_j=F\big((M-1)h\big),\qquad \sum_{j=0}^{M-1}(jh)\,p_j=m_1\big((M-1)h\big).$$
Those totals are **not** necessarily $1$ and $E[X]$. The omitted severity tail above the grid is
$$\varepsilon_{\mathrm{tail}}=1-F\big((M-1)h\big).$$
Never silently divide $p$ by $\sum_j p_j$ to hide $\varepsilon_{\mathrm{tail}}$; doing so artificially inflates the frequency of smaller losses and distorts tail quantiles. Notice also why $M$ nodes require $M-1$ intervals: an older $M$-interval/$M$-node coding pattern computed $w_{R,M-1}$ for a nonexistent node $M$ and quietly dropped that mass off the end of the array.

**Worked interval calculation.** Suppose $h=10$, interval $j=2$ covers $(20,30]$, $\Delta F_2=0.12$, and $\Delta m_2=3.18$. Then
$$w_{R,2}=\frac{3.18-20(0.12)}{10}=\frac{0.78}{10}=0.078,\qquad w_{L,2}=0.12-0.078=0.042.$$
Check: mass $0.042+0.078=0.12=\Delta F_2$, and first moment $20(0.042)+30(0.078)=0.84+2.34=3.18=\Delta m_2$.

**Discrete samples and step densities.**

- *Empirical observations $x_1,\ldots,x_n$:* for an observation $x\in[jh,(j+1)h]$ with $0\le j\le M-2$, set $t=(x-jh)/h\in[0,1]$. Add $(1-t)/n$ to $p_j$ and $t/n$ to $p_{j+1}$. The mean contribution is
$$\frac{jh(1-t)+(j+1)ht}{n}=\frac{jh+th}{n}=\frac{x}{n}.$$
Any observation with $x<0$ or $x>(M-1)h$ must raise an error or be logged explicitly as truncated/omitted.
- *Piecewise step density:* on a segment $[a,b]$ with constant density height $H\ge 0$, the exact probability and first moment are
$$\int_a^b H\,dx=H(b-a),\qquad \int_a^b xH\,dx=\frac{H(b^2-a^2)}{2}.$$
Summing complete and clipped segments inside each grid interval supplies exact $\Delta F_j$ and $\Delta m_j$ directly to the endpoint formula above.

**Insurance atom warning.** A per-occurrence deductible $d$ creates an atom $F(d)$ at $0$ (after shifting $Z=(X-d)_+$); a per-occurrence limit $L$ creates an atom $P(X\ge d+L)=1-F_X\big((d+L)^-\big)$ at $L$. Because right-continuous differences $\Delta F_j=F((j+1)h)-F(jh)$ already capture interior jumps on $(jh,(j+1)h]$, deposit the atom at $0$ via $F(0)$ once and never add interior atoms a second time on top of $\Delta F_j$.


## Chapter 7. Panjer recursion and a discrete analytical cross-check

**Intuition.** Rather than computing $F_X^{*1}, F_X^{*2}, F_X^{*3},\ldots$ separately and summing them, Panjer recursion computes the probability of an aggregate loss of $j$ grid steps directly from the probabilities of smaller aggregate losses $0,1,\ldots,j-1$. For the discretized model, it is exact up to floating-point rounding, which makes it the cleanest independent referee for FFT code.

**Derivation for compound Poisson.** Let $p_j=P(X=jh)$ for $j\ge 0$ (with $p_j=0$ for $j\ge M$) and $s_j=P(S=jh)$ for $j\ge 0$. Write the severity PGF as $P(z)=\sum_{k\ge 0}p_k z^k$ and the aggregate PGF as
$$H(z)=E[z^{S/h}]=G_N\big(P(z)\big)=\exp\!\big[\lambda\big(P(z)-1\big)\big].$$
At $z=0$, $P(0)=p_0$, giving the exact zero-loss probability $s_0=H(0)=e^{-\lambda(1-p_0)}$. Next, differentiate $H(z)$ with respect to $z$:
$$H'(z)=\lambda\,H(z)\,P'(z).$$
Expand both sides as power series in $z$:
$$\sum_{j=1}^{\infty}j s_j z^{j-1}=\lambda\left(\sum_{r=0}^{\infty}s_r z^r\right)\left(\sum_{k=1}^{\infty}k p_k z^{k-1}\right).$$
Equating the coefficient of $z^{j-1}$ on both sides (so $r+k-1=j-1$, i.e., $r=j-k$ with $1\le k\le j$) gives
$$j s_j=\lambda\sum_{k=1}^{j}k p_k s_{j-k}.$$
Dividing by $j$ produces the Poisson Panjer recursion:
$$\boxed{s_0=e^{-\lambda(1-p_0)},\qquad s_j=\frac{\lambda}{j}\sum_{k=1}^{\min(j,\,M-1)} k\,p_k\,s_{j-k}\quad (j\ge 1).}$$

**Remark on the $(a,b,0)$ class.** Panjer's theorem extends to any count law satisfying $P(N=n)=(a+b/n)P(N=n-1)$ for $n\ge 1$—namely Poisson ($a=0,b=\lambda$), binomial ($a=-q/(1-q)$, $b=(n+1)q/(1-q)$ for $q\in(0,1)$, handling the degenerate $q=1$ case directly), and negative binomial ($a=1-q$, $b=(r-1)(1-q)$)—yielding
$$s_j=\frac{1}{1-a p_0}\sum_{k=1}^{\min(j,\,M-1)}\left(a+\frac{bk}{j}\right)p_k s_{j-k}\quad (j\ge 1).$$
Setting $a=0,b=\lambda$ recovers the Poisson formula immediately.

**Worked 3-step check.** Take $\lambda=0.5$ and severity grid probabilities $p_0=0.2$, $p_1=0.5$, $p_2=0.3$ (all other $p_k=0$):

- $s_0=e^{-0.5(1-0.2)}=e^{-0.4}\approx 0.670320$.
- $s_1=\frac{0.5}{1}(1\cdot p_1\cdot s_0)=0.5(0.5)(0.670320)\approx 0.167580$.
- $s_2=\frac{0.5}{2}(1\cdot p_1\cdot s_1+2\cdot p_2\cdot s_0)=0.25\big(0.5(0.167580)+0.6(0.670320)\big)\approx 0.121496$.
- $s_3=\frac{0.5}{3}(1\cdot p_1\cdot s_2+2\cdot p_2\cdot s_1)=\frac{0.5}{3}\big(0.5(0.121496)+0.6(0.167580)\big)\approx 0.026883$.

Notice that $p_0$ enters *only* through $s_0$ (and $1-ap_0$ when $a\ne 0$); the sum starts at $k=1$.

**Computational role and underflow caveat.** Computing $s_0,\ldots,s_{M-1}$ directly takes $O(M^2)$ operations—instantaneous for $M=2{,}048$ or $4{,}096$, slow for $M=2^{20}$. When $\lambda(1-p_0)$ is very large (say $>700$ in IEEE-754 float64), $s_0=e^{-\lambda(1-p_0)}$ underflows to $0.0$ and stalls the recursion; rescaling $\lambda$ into $2^K$ smaller sub-portfolios of rate $\lambda/2^K$ and squaring via convolution avoids underflow, or you can switch straight to FFT in Chapter 8.


## Chapter 8. FFT compounding, aliasing and negative exponential damping

**Intuition.** Direct convolution multiplies and shifts arrays in loss space; Fourier transformation turns every convolution into pointwise multiplication in frequency space. For a compound random sum $S=\sum_{i=1}^N X_i$, applying the count PGF $G_N$ pointwise to the transformed severity vector computes *all* $n$-fold convolutions from $n=0$ to $\infty$ in a single $O(M\log M)$ pass.

**Characteristic function and PGF identity.** Define $\phi_X(t)=E[e^{itX}]$ for $t\in\mathbb R$. Conditioning on $N=n$ and using independence gives $E[e^{itS}\mid N=n]=\prod_{k=1}^n E[e^{itX_k}]=\phi_X(t)^n$. Averaging over $N$ yields
$$\boxed{\phi_S(t)=E\big[\phi_X(t)^N\big]=G_N\big(\phi_X(t)\big).}$$
On a length-$M$ grid $p=(p_0,\ldots,p_{M-1})$, NumPy's discrete Fourier transform computes
$$\widehat p_m=\sum_{j=0}^{M-1}p_j e^{-2\pi i m j/M},\qquad m=0,1,\ldots,M-1.$$
Notice the minus sign in the exponent: $\widehat p_m=\phi_X(-2\pi m/(Mh))$ is the *negative-sign* characteristic function evaluated on the unit circle. Because $G_N(z)$ has real coefficients, $G_N(\overline{z})=\overline{G_N(z)}$, so evaluating $\widehat s_m=G_N(\widehat p_m)$ pointwise and calling the inverse FFT recovers the real-valued aggregate vector (up to negligible imaginary rounding noise of order $10^{-15}$).

**Why aliasing happens—and why $\sum s_j=1$ does not catch it.** The discrete Fourier basis $e^{-2\pi i m j/M}$ is periodic with period $M$ in the grid index $j$. Consequently, the exact mathematical result of $\operatorname{IFFT}\big(G_N(\operatorname{FFT}(p))\big)$ is the distribution of
$$S \bmod (Mh)$$
in grid steps. Any aggregate outcome of $(M+3)h$ lands on index $3$ (loss $3h$), piling tail probability right onto the low-loss body. Because wrapped probability is still conserved inside $\{0,\ldots,M-1\}$, **the sum $\sum_{j=0}^{M-1}s_j$ still equals $1$ (whenever $\sum p_j=1$) even under severe aliasing.** Never treat a unit mass sum as proof that $M$ is large enough.

**Negative exponential damping derivation.** Choose a damping rate $\theta>0$ (units: inverse currency) and tilt the severity vector downward before transforming:
$$\widetilde p_j=p_j e^{-\theta j h},\qquad j=0,1,\ldots,M-1.$$
For any nonnegative integer sum $s=j_1+\cdots+j_n$ (without wrap-around), the exponential weights multiply cleanly:
$$\prod_{r=1}^{n}\left(p_{j_r}e^{-\theta j_r h}\right)=e^{-\theta(j_1+\cdots+j_n)h}\prod_{r=1}^{n}p_{j_r}=e^{-\theta s h}\prod_{r=1}^{n}p_{j_r}.$$
Passing the **unnormalized** vector $\widetilde p$ straight into the FFT and count PGF therefore produces the tilted aggregate transform:
$$\widehat{\widetilde s}_m=G_N\big(\widehat{\widetilde p}_m\big),\qquad s_j\approx e^{\theta j h}\,\operatorname{Re}\!\left[\operatorname{IFFT}(\widehat{\widetilde s})_j\right].$$
Three rules prevent silent bugs:

1. **Keep the minus sign ($-\theta j h$).** For every $X\ge 0$ and $\theta>0$, $0<e^{-\theta X}\le 1$, so $E[e^{-\theta X}]\le 1$ is guaranteed finite even for lognormal, Weibull ($k<1$), and heavy-tailed GPD severities whose positive MGF $E[e^{+\theta X}]$ is infinite.
2. **Do not normalize $\widetilde p$ before calling $G_N$.** Dividing $\widetilde p$ by $\sum_j\widetilde p_j$ alters the effective count intensity inside $G_N$ and breaks the identity $e^{-\theta(j_1+\cdots+j_n)h}=\prod_r e^{-\theta j_r h}$.
3. **Treat damping as a diagnostic, not magic.** A path that wraps once from $(M+j)h$ to $jh$ carries factor $e^{-\theta(M+j)h}$ before undamping and ends up multiplied by $e^{-\theta Mh}$ after undamping—shrunk by $e^{-\theta Mh}$ (for example, $\theta Mh=20$ suppresses single-wrap aliasing by $e^{-20}\approx 2\times 10^{-9}$). However, choosing $\theta$ too large makes $e^{\theta(M-1)h}$ amplify IEEE-754 rounding noise ($10^{-16}\times e^{40}\approx 23$) and wipe out accuracy near the right edge of the grid. Keep $\theta Mh$ modest (commonly $10$ to $20$ in double precision) and compare against $\theta=0$ on a larger grid.

**Five-part error budget.** Audit every FFT calculation by separating five distinct error sources:

| Error source | Mechanism | Targeted numerical test |
|---|---|---|
| 1. Missing severity tail | Mass $1-F((M-1)h)$ dropped above grid | Raise physical span $(M-1)h$ and track $1-\sum p_j$ |
| 2. Discretization step $h$ | Endpoint splitting inside intervals of width $h$ | Halve $h$ while doubling $M$ (fixed physical span) |
| 3. Cyclic wrap-around | Aggregate mass above $Mh$ aliases to small $j$ | Double $M$ at fixed $h$ and compare $\theta=0$ vs. $\theta>0$ |
| 4. Floating-point noise | Cancellation and $e^{\theta jh}$ noise amplification | Check $\min_j s_j$, $\max_j |\operatorname{Im}|$, and Panjer agreement |
| 5. Parameter uncertainty | Estimation error in frequency and severity fits | Bootstrap or stress parameters separately (Chapter 13) |

If an inverse FFT produces large negative values (say $-10^{-4}$ instead of floating-point dust around $-10^{-16}$), do not clip them to zero with `np.maximum(s, 0)` and report success—diagnose whether $\theta Mh$ is too aggressive or $M$ is too small.

## Part III · Chapter 9. Empirical distributions, reflected KDE and body–tail splicing

**Intuition.** Raw observations tell us what happened, KDE smooths the jagged staircase, and a GPD tail gives an explicitly modelled extrapolation beyond a threshold. These solve different problems; no single one is universally best. A practitioner needs all three in exact CDF and partial first-moment form so that any of them can feed straight into Chapter 6's local moment-matching grid without numerical quadrature drift.

**Raw empirical distribution.** Given $n$ nonnegative observations $x_1,\ldots,x_n\ge 0$, the right-continuous empirical CDF and its partial (truncated) first moment are
$$F_n(x)=\frac{1}{n}\sum_{i=1}^{n}\mathbf 1_{x_i\le x},\qquad m_{1,n}(x)=\frac{1}{n}\sum_{i=1}^{n}x_i\,\mathbf 1_{x_i\le x},\qquad x\ge 0.$$
Both functions are exact step functions with jumps at the observed values (if ties occur with multiplicity $c$, the jump in $F_n$ is $c/n$ and the jump in $m_{1,n}$ is $cx/n$). The strength of $F_n$ is zero parametric distortion in the body of the data. Its blind spot sits above the sample maximum $x_{(n)}=\max_i x_i$: for every $x\ge x_{(n)}$, $F_n(x)=1$ and $P(X>x)=0$. Plugging raw $F_n$ into an aggregate model implicitly asserts that no single incident can ever exceed the worst event already recorded in your sample.

**Reflected Gaussian KDE.** Placing an ordinary Gaussian kernel of bandwidth $b>0$ at each $x_i\ge 0$ leaks probability onto negative losses ($x<0$). Folding the negative half-line back onto $[0,\infty)$ adds a mirror image centered at $-x_i$:
$$\widehat f(x)=\frac{1}{nb}\sum_{i=1}^{n}\left[\varphi\!\left(\frac{x-x_i}{b}\right)+\varphi\!\left(\frac{x+x_i}{b}\right)\right],\qquad x\ge 0,$$
where $\varphi(z)=(2\pi)^{-1/2}e^{-z^2/2}$ and $\Phi(z)=\int_{-\infty}^{z}\varphi(t)\,dt$ are the standard normal density and CDF.

Integrating $\widehat f(t)$ from $0$ to $x\ge 0$ and using the symmetry identities $\Phi(-z)+\Phi(z)=1$ cancels the lower boundary term cleanly:
$$\begin{aligned}
\widehat F(x)
&=\frac{1}{n}\sum_{i=1}^{n}\left[\Phi\!\left(\frac{x-x_i}{b}\right)-\Phi\!\left(\frac{-x_i}{b}\right)+\Phi\!\left(\frac{x+x_i}{b}\right)-\Phi\!\left(\frac{x_i}{b}\right)\right]\\
&=\boxed{\frac{1}{n}\sum_{i=1}^{n}\left[\Phi\!\left(\frac{x-x_i}{b}\right)+\Phi\!\left(\frac{x+x_i}{b}\right)-1\right].}
\end{aligned}$$
Check the endpoints: at $x=0$, $\Phi(-x_i/b)+\Phi(x_i/b)-1=0$, so there is no atom at zero; as $x\to\infty$, both $\Phi$ terms tend to $1$, giving $\widehat F(\infty)=1$.

**Truncated first moment for reflected KDE.** Chapter 6 needs $\widehat m_1(x)=\int_0^x t\,\widehat f(t)\,dt$. For any Gaussian kernel centered at an arbitrary location $a\in\mathbb R$ with scale $b>0$, substitute $z=(t-a)/b$ (so $t=a+bz$ and $dt=b\,dz$) and use $\varphi'(z)=-z\varphi(z)$:
$$\begin{aligned}
J(a,x)
&=\int_0^x \frac{t}{b}\,\varphi\!\left(\frac{t-a}{b}\right)\,dt
=\int_{-a/b}^{(x-a)/b}(a+bz)\,\varphi(z)\,dz\\
&=a\left[\Phi\!\left(\frac{x-a}{b}\right)-\Phi\!\left(\frac{-a}{b}\right)\right]+b\left[\varphi\!\left(\frac{-a}{b}\right)-\varphi\!\left(\frac{x-a}{b}\right)\right].
\end{aligned}$$
Summing the direct center $a=x_i$ and the reflected center $a=-x_i$ yields
$$\boxed{\widehat m_1(x)=\frac{1}{n}\sum_{i=1}^{n}\big[J(x_i,x)+J(-x_i,x)\big].}$$
The $J(-x_i,x)$ term is essential. Dropping it leaves $\widehat m_1(x)$ inconsistent with $\widehat F(x)$, which can violate $jh\,\Delta F_j\le\Delta m_j\le(j+1)h\,\Delta F_j$ and produce negative grid weights in Chapter 6. Note also that folding negative mass onto $[0,\infty)$ pushes the mean of $\widehat f$ slightly above the sample mean whenever observations sit within a few bandwidths of zero. Always stress-test $b$: although reflected Gaussian KDE places smooth positive probability above $x_{(n)}$, its tail decays like $e^{-x^2/(2b^2)}$, which is *not* an extreme-value extrapolation.

**Empirical body + GPD tail splice.** Choose a high threshold $u\ge 0$, set $p_u=F_n(u)$, and assume $p_u<1$ (at least one exceedance above $u$). Keep $F_n(x)$ for $x\le u$, and attach a Generalized Pareto tail $G_{\xi,\beta}(x-u)$ for $x>u$:
$$F(x)=\begin{cases}
F_n(x), & 0\le x\le u,\\
p_u+(1-p_u)\,G_{\xi,\beta}(x-u), & x>u.
\end{cases}$$
Because $G_{\xi,\beta}(0)=0$, $\lim_{x\downarrow u}F(x)=p_u=F_n(u)$, so the splice is continuous from the right at $u$ (even when $F_n$ itself has a jump at $u$ due to observations equal to $u$).

For $x>u$, write $y=x-u>0$ and let $Y=X-u\mid X>u\sim\operatorname{GPD}(\xi,\beta)$. Decomposing $X=u+Y$ on $\{X>u\}$ gives
$$\boxed{m_1(x)=m_{1,\mathrm{body}}(u)+(1-p_u)\big[u\,G_{\xi,\beta}(y)+H(y)\big],\qquad x>u,}$$
where $m_{1,\mathrm{body}}(u)=m_{1,n}(u)$ and $H(y)=E\big[Y\,\mathbf 1_{Y\le y}\big]=\int_0^y t\,g(t)\,dt$. Integrating by parts with $g(t)=-\frac{d}{dt}P(Y>t)$ gives
$$H(y)=\Big[-t\,P(Y>t)\Big]_0^y+\int_0^y P(Y>t)\,dt=\int_0^y P(Y>t)\,dt-y\,P(Y>y).$$
Evaluating the integral explicitly separates three shape regimes:

| GPD shape regime | Truncated exceedance moment $H(y)=E[Y\,\mathbf 1_{Y\le y}]$ | Endpoint / convergence rule |
|---|---|---|
| $\xi\ne 0,\ \xi\ne 1$ | $\dfrac{\beta}{1-\xi}\!\left[1-\left(1+\dfrac{\xi y}{\beta}\right)^{1-1/\xi}\right]-y\left(1+\dfrac{\xi y}{\beta}\right)^{-1/\xi}$ | If $\xi<0$, clamp $y$ to $-\beta/\xi$ and set $P(Y>y)=0$ above it |
| $\xi=0$ | $\beta\left(1-e^{-y/\beta}\right)-y\,e^{-y/\beta}$ | Valid for all $y\ge 0$; limit as $y\to\infty$ is $\beta$ |
| $\xi=1$ | $\beta\log\!\left(1+\dfrac{y}{\beta}\right)-\dfrac{y}{1+y/\beta}$ | Finite for every finite $y\ge 0$; diverges as $y\to\infty$ |

For every $\xi\ge 1$, the *untruncated* expectation $E[Y]=\lim_{y\to\infty}H(y)$ diverges, yet $H(y)$ remains strictly finite at every finite grid node $x=u+y$. That lets Chapter 6 discretize ultra-heavy tails cleanly without division-by-zero or `inf` values.

**Worked splice check.** Suppose $u=100$, $p_u=F_n(100)=0.90$, $m_{1,\mathrm{body}}(100)=42.0$, and the fitted tail has $\xi=0.25$, $\beta=40$. Evaluate at $x=140$, so $y=40$:

- $1+\xi y/\beta=1+0.25(40)/40=1.25$.
- Exceedance survival: $P(Y>40)=1.25^{-1/0.25}=1.25^{-4}=0.4096$, so $G(40)=1-0.4096=0.5904$ and $F(140)=0.90+0.10(0.5904)=0.95904$.
- Truncated exceedance moment: $1-1/\xi=-3$, giving
$$H(40)=\frac{40}{0.75}\left(1-1.25^{-3}\right)-40(0.4096)=26.026667-16.384000=9.642667.$$
- Spliced partial first moment:
$$m_1(140)=42.0+0.10\big(100\times 0.5904+9.642667\big)=42.0+6.868267=48.868267.$$

| Severity model | Behavior above $x_{(n)}$ | Smoothness in body | Exact closed-form $m_1(x)$ | Main modeling risk |
|---|---|---|---|---|
| Raw empirical $F_n$ | Zero probability mass | Step function | Yes (partial sum) | Severe understatement of unseen tail events |
| Reflected Gaussian KDE | Super-exponential decay $e^{-x^2/(2b^2)}$ | Smooth (controlled by $b$) | Yes (via $J(x_i,x)+J(-x_i,x)$) | Bandwidth sensitivity and false comfort in far tail |
| Empirical body + GPD tail | Explicit power, exponential, or bounded tail | Step body, smooth tail above $u$ | Yes (via $H(y)$ by $\xi$ case) | Threshold choice $u$ and noisy $(\hat\xi,\hat\beta)$ from few exceedances |

**Validation.** Inspect mean-excess plots alongside parameter stability plots of $(\hat\xi,\hat\beta)$ across a range of candidate thresholds $u$, record the exceedance count $n_u=n(1-p_u)$, and compute profile-likelihood or bootstrap confidence intervals. A handful of extreme observations cannot pin down a precise $99.9\%$ annual VaR—report the resulting parameter range rather than hiding behind four decimal places.



## Part IV · Chapter 10. VaR, expected shortfall and the problem of atoms

**Intuition.** Value-at-Risk ($\operatorname{VaR}_\alpha$) answers a threshold question: *how bad is a year once we step past the best $\alpha$ fraction of years?* Expected shortfall ($\operatorname{ES}_\alpha$) answers the average question that risk committees actually care about: *if a year lands in the worst $1-\alpha$ fraction of outcomes, what is the average bill?* Whenever a distribution is continuous, those two ideas behave smoothly. Whenever probability piles up at a single value—an *atom*, such as zero loss in quiet years or a policy cap—naive conditional averages break down unless you take only the exact sliver of the tied atom needed to fill the upper tail to mass $1-\alpha$.

**Formal definitions.** Fix a confidence level $\alpha\in(0,1)$ and assume $E[|S|]<\infty$. Define $\operatorname{VaR}_\alpha(S)$ via the generalized inverse CDF:
$$\operatorname{VaR}_\alpha(S)=\inf\{s\in\mathbb R : F_S(s)\ge\alpha\}.$$
Define expected shortfall by integrating the quantile function over the upper tail $[\alpha,1)$ (Acerbi–Tasche spectral form):
$$\boxed{\operatorname{ES}_\alpha(S)=\frac{1}{1-\alpha}\int_\alpha^1 \operatorname{VaR}_u(S)\,du.}$$
Defining $\operatorname{ES}_\alpha$ by quantile integration rather than $E[S\mid S\ge\operatorname{VaR}_\alpha(S)]$ guarantees coherence (including subadditivity across cells in Chapter 12) even when $F_S$ has flat segments or discrete jumps.

**Discrete grid derivation.** Suppose $S$ takes ordered grid values $x_0<x_1<\cdots<x_{M-1}$ with probabilities $s_j\ge 0$ summing to $1$ (and negligible omitted tail above $x_{M-1}$). Write cumulative probabilities $C_j=\sum_{k=0}^j s_k$ (with $C_{-1}=0$). Let $j_*$ be the smallest index satisfying $C_{j_*}\ge\alpha$. Then:

- For every $u\in(C_{j_*-1},\,C_{j_*}]$, $\operatorname{VaR}_u(S)=x_{j_*}$. The slice of that interval lying inside $[\alpha,1)$ has length $C_{j_*}-\alpha$.
- For every $j>j_*$, $\operatorname{VaR}_u(S)=x_j$ on $(C_{j-1},\,C_j]$, which has length $s_j$.

Splitting $\int_\alpha^1 \operatorname{VaR}_u(S)\,du$ into those pieces gives the exact discrete grid formula:
$$\boxed{\operatorname{ES}_\alpha(S)=\frac{(C_{j_*}-\alpha)\,x_{j_*}+\sum_{j>j_*} x_j s_j}{1-\alpha}.}$$
When the omitted upper tail $\varepsilon_{\mathrm{tail}}=1-C_{M-1}>0$ is non-negligible, $\operatorname{ES}_\alpha(S)$ cannot be bounded from the truncated grid alone because the conditional mean of $S$ above $x_{M-1}$ is unknown; expand the grid span $(M-1)h$ until $\varepsilon_{\mathrm{tail}}$ is negligible.

Notice that the weights sum to $(C_{j_*}-\alpha)+\sum_{j>j_*}s_j=(C_{j_*}-\alpha)+(1-C_{j_*})=1-\alpha$, so dividing by $1-\alpha$ produces a genuine probability-weighted average over the worst $1-\alpha$ fraction of probability mass.

**Why the naive tail conditional expectation fails.** Consider a two-point distribution with $P(S=0)=0.95$ and $P(S=100)=0.05$:

| Confidence $\alpha$ | $\operatorname{VaR}_\alpha(S)$ | Atom slice $C_{j_*}-\alpha$ | Exact $\operatorname{ES}_\alpha(S)$ | Naive $E[S\mid S\ge\operatorname{VaR}_\alpha(S)]$ |
|---:|---:|---:|---:|---:|
| $0.95$ | $0$ | $0.95-0.95=0$ | $\dfrac{0\cdot 0 + 100\cdot 0.05}{0.05}=100$ | $E[S\mid S\ge 0]=5$ (wrong) |
| $0.96$ | $100$ | $1.00-0.96=0.04$ | $\dfrac{0.04\cdot 100 + 0}{0.04}=100$ | $E[S\mid S\ge 100]=100$ |

At $\alpha=0.95$, the worst $5\%$ of years consists solely of the $S=100$ outcomes. Taking $E[S\mid S\ge 0]$ sweeps in all $95\%$ of zero-loss years and reports $5$ instead of $100$—a twenty-fold understatement.

**Finite-sample Monte Carlo algorithm.** Given $n$ simulated annual losses $S_1,\ldots,S_n$ (not necessarily distinct) and target tail mass $m=(1-\alpha)n$:

1. Set $v=\operatorname{VaR}_\alpha$ as the empirical generalized inverse (the $\lceil\alpha n\rceil$-th order statistic $S_{(\lceil\alpha n\rceil)}$).
2. Partition indices into strictly above ($U=\{r:S_r>v\}$, count $n_>$), tied ($T=\{r:S_r=v\}$, count $n_=$), and strictly below ($L=\{r:S_r<v\}$).
3. Assign scenario weights $w_r$:
   $$w_r=\begin{cases}
   1, & S_r>v,\\
   \dfrac{m-n_>}{n_=}, & S_r=v,\\
   0, & S_r<v.
   \end{cases}$$
4. Compute
   $$\operatorname{ES}_\alpha=\frac{1}{(1-\alpha)n}\sum_{r=1}^{n} w_r S_r.$$

Because $n_>\le m\le n_>+n_=$ by definition of $v$, the tied weight $w_== (m-n_>)/n_=$ always sits in $[0,1]$, and $\sum_{r=1}^n w_r = (1-\alpha)n$ exactly. Chapter 12 reuses these exact same weights $w_r$ to allocate portfolio ES across business lines without any reconciliation gap.


## Chapter 11. Insurance layers: from expected payment to technical premium

**Intuition.** An insurance deductible leaves the first layer of loss with the policyholder; a limit caps how much the insurer pays above that attachment. Pricing that transfer cleanly requires separating two things that get conflated constantly: *when* the deductible applies (once per year on the aggregate total, versus once per incident on each event), and *how* expenses and capital costs load on top of expected claims.

**Aggregate annual stop-loss layer.** An annual layer attaching at deductible $d\ge 0$ with limit $L>0$ (covering the band $(d,\,d+L]$) pays
$$Y=\min\!\big\{(S-d)_+,\,L\big\},\qquad (z)_+=\max(z,0).$$
Because $Y$ is nonnegative and bounded above by $L$, integrating its survival function $P(Y>y)$ gives the pure (expected-loss) premium:
$$\boxed{\pi_{\mathrm{pure}}=E[Y]=\int_0^L P(Y>y)\,dy=\int_0^L P(S>d+y)\,dy=\int_d^{d+L} P(S>t)\,dt.}$$
On a discrete aggregate grid $(x_j,s_j)_{j=0}^{M-1}$ (assuming negligible missing tail above $x_{M-1}$; if tail mass $\varepsilon_{\mathrm{tail}}$ sits above $d+L$, add $L\,\varepsilon_{\mathrm{tail}}$ explicitly),
$$E[Y]=\sum_{j=0}^{M-1}\min\!\big((x_j-d)_+,\,L\big)\,s_j.$$

**Aggregate stop-loss vs. per-occurrence excess layer.** Never swap the order of capping and summing. In a per-occurrence layer with event retention $d$ and event limit $L$, each individual event is transformed *first*:
$$Z_i=\min\!\big\{(X_i-d)_+,\,L\big\},\qquad S_{\mathrm{occ}}=\sum_{i=1}^{N} Z_i.$$
The two contracts produce completely different payouts even with identical numbers $(d,L)$:

| Scenario (two events in one year) | Aggregate layer ($d=100,L=100$) | Per-occurrence layer ($d=100,L=100$) |
|---|---:|---:|
| Events of $70$ and $70$ ($S=140$) | $\min((140-100)_+,100)=40$ | $0+0=0$ |
| Events of $250$ and $250$ ($S=500$) | $\min((500-100)_+,100)=100$ | $100+100=200$ |

To feed a per-occurrence layer into Chapter 6's discretization grid, record the exact endpoint atoms of $Z_i$: $P(Z_i=0)=F_X(d)$ (deposited at node $0$) and $P(Z_i=L)=P(X_i\ge d+L)=1-F_X\big((d+L)^-\big)$ (deposited at node $L$, using the left limit $F_X((d+L)^-)$ rather than $F_X(d+L)$ so any point mass of $X_i$ exactly at $d+L$ is retained).

**From pure premium to technical premium.** An illustrative technical premium adds fixed expenses $e_{\mathrm{fixed}}$, variable expenses $e_{\mathrm{variable}}$, uncertainty/risk loading $\ell_{\mathrm{risk}}$, and capital financing cost $c_{\mathrm{capital}}$:
$$\pi_{\mathrm{tech}}=E[Y]+e_{\mathrm{fixed}}+e_{\mathrm{variable}}+\ell_{\mathrm{risk}}+c_{\mathrm{capital}}.$$
When variable expenses (brokerage, commissions, premium-linked levies) equal a fraction $v\in(0,1)$ of the *charged* premium itself, $e_{\mathrm{variable}}=v\,\pi_{\mathrm{tech}}$. Substituting and solving for $\pi_{\mathrm{tech}}$ gives
$$\boxed{\pi_{\mathrm{tech}}=\frac{E[Y]+e_{\mathrm{fixed}}+\ell_{\mathrm{risk}}+c_{\mathrm{capital}}}{1-v}.}$$
*Worked check (synthetic currency units):* take $E[Y]=80$, $e_{\mathrm{fixed}}=5$, $\ell_{\mathrm{risk}}=10$, $c_{\mathrm{capital}}=5$, and variable expense ratio $v=0.20$. The numerator is $80+5+10+5=100$, so
$$\pi_{\mathrm{tech}}=\frac{100}{1-0.20}=125.$$
Variable expenses are $0.20\times 125=25$, leaving $125-25=100$ to cover claims ($80$), fixed expenses ($5$), risk load ($10$), and capital cost ($5$). Adding $20\%$ flat ($100\times 1.20=120$) would leave $120-0.20(120)=96$, underfunding the layer by $4$ units.

**Important.** A loss-distribution calculation is a technical input, never a binding quote. Real treaty and policy pricing also reflects wording exclusions, reinstatement provisions and reinstatement premiums, aggregate annual limits (AAD/AAL), taxes, salvage/subrogation recoveries, exposure growth, reinsurer credit risk, market cycle, and regulatory capital treatment.


## Chapter 12. Capital, diversification and Euler carving

**Intuition.** Expected loss is a recurring cost of doing business that belongs in pricing and provisions; economic capital is the buffer held against rare bad years above expectation. When a firm runs multiple risk cells that do not peak in the exact same years, portfolio capital sits below the sum of standalone cell capitals. Euler carving splits that diversified total back to individual cells so the pieces add up to $100\%$ of the portfolio number without arbitrary haircuts.

**Internal capital definitions.** For annual portfolio loss $S$ with expected loss $EL=E[S]$, two common internal conventions are
$$K_\alpha^{\mathrm{VaR}}=\operatorname{VaR}_\alpha(S)-EL,\qquad K_\alpha^{\mathrm{ES}}=\operatorname{ES}_\alpha(S)-EL.$$
State explicitly whether these are internal economic-capital metrics (as opposed to statutory or supervisory formulas), specify the horizon, confidence level $\alpha$, gross vs. net-of-insurance basis, and whether negative values (possible in tiny low-frequency cells where $\operatorname{VaR}_\alpha=0<EL$) are floored at zero.

**Subadditivity and diversification benefit.** Let $K$ risk cells generate annual losses $S_1,\ldots,S_K$, with portfolio total $S=\sum_{k=1}^K S_k$. Because $\operatorname{ES}_\alpha$ is coherent for integrable losses,
$$\operatorname{ES}_\alpha(S)\le\sum_{k=1}^{K}\operatorname{ES}_\alpha(S_k).$$
The nonnegative gap $D=\sum_{k=1}^K \operatorname{ES}_\alpha(S_k)-\operatorname{ES}_\alpha(S)\ge 0$ is the portfolio diversification benefit under $\operatorname{ES}_\alpha$. ($\operatorname{VaR}_\alpha$ does not satisfy this inequality in general—skewed or binary cells can produce $\operatorname{VaR}_\alpha(S_1+S_2)>\operatorname{VaR}_\alpha(S_1)+\operatorname{VaR}_\alpha(S_2)$.)

**Euler derivation.** Introduce nonnegative cell exposure multipliers $w=(w_1,\ldots,w_K)$ and set
$$R(w)=\operatorname{ES}_\alpha\!\left(\sum_{k=1}^{K}w_k S_k\right).$$
For any scalar $c>0$, $\operatorname{VaR}_u(cY)=c\,\operatorname{VaR}_u(Y)$, so $R(cw)=c\,R(w)$ (*positive homogeneity of degree $1$*). Differentiating $R(cw)=c\,R(w)$ with respect to $c$ and evaluating at $c=1$ yields Euler's theorem wherever $R$ is differentiable:
$$R(w)=\sum_{k=1}^{K}w_k\frac{\partial R(w)}{\partial w_k}.$$
At the baseline unit weights $w=(1,\ldots,1)$, when $S$ has a continuous distribution around $\operatorname{VaR}_\alpha(S)$ under mild integrability conditions, the partial derivative equals the conditional expectation of cell $k$ in portfolio tail years:
$$\frac{\partial R}{\partial w_k}\bigg|_{w=\mathbf 1}=E\!\left[S_k\,\middle|\,S\ge\operatorname{VaR}_\alpha(S)\right].$$

**Atom-consistent allocation on simulated years.** When simulated portfolio losses tie at $\operatorname{VaR}_\alpha(S)$, reuse the *exact* scenario weights $a_r=w_r\in[0,1]$ constructed for portfolio $S$ in Chapter 10 (satisfying $\sum_{r=1}^n a_r=(1-\alpha)n$) across every cell $k=1,\ldots,K$:
$$\boxed{A_k=\frac{1}{(1-\alpha)n}\sum_{r=1}^{n} a_r S_{k,r}.}$$
Summing across $k$ verifies exact additivity to machine precision:
$$\sum_{k=1}^{K}A_k=\frac{1}{(1-\alpha)n}\sum_{r=1}^{n}a_r\left(\sum_{k=1}^{K}S_{k,r}\right)=\frac{1}{(1-\alpha)n}\sum_{r=1}^{n}a_r S_r=\operatorname{ES}_\alpha(S).$$
Where $R$ fails to be differentiable (at discrete atoms), $A=(A_1,\ldots,A_K)$ is a valid subgradient allocation of $\operatorname{ES}_\alpha$ rather than a unique partial derivative—label it accurately in model documentation. Subtracting cell expected loss $EL_k=E[S_k]$ gives carved unexpected-ES capital $K_k=A_k-EL_k$, which still sums identically to $\operatorname{ES}_\alpha(S)-EL$.

**Worked 4-scenario reconciliation.** Suppose $n=4$ equally likely years and $\alpha=0.50$, so $(1-\alpha)n=2$:

| Year $r$ | Cell 1 ($S_{1,r}$) | Cell 2 ($S_{2,r}$) | Portfolio ($S_r$) | Tail weight $a_r$ |
|---:|---:|---:|---:|---:|
| $1$ | $0$ | $0$ | $0$ | $0$ |
| $2$ | $10$ | $10$ | $20$ | $0.5$ |
| $3$ | $20$ | $0$ | $20$ | $0.5$ |
| $4$ | $40$ | $60$ | $100$ | $1$ |

Here $\operatorname{VaR}_{0.50}(S)=20$ with one year strictly above ($n_>=1$, year 4) and two years tied ($n_==2$, years 2 and 3), so $a_== (2-1)/2=0.5$. Allocated total ES is $A_1=[0.5(10)+0.5(20)+1(40)]/2=27.5$ and $A_2=[0.5(10)+0.5(0)+1(60)]/2=32.5$. Check: $27.5+32.5=60.0=[0.5(20)+0.5(20)+1(100)]/2=\operatorname{ES}_{0.50}(S)$.

**Dependence warning.** Independent cells serve only as a baseline. A single vendor failure, cyber intrusion, or regulatory sweep can trigger simultaneous losses across multiple cells. Always compare independent simulation against shared-shock scenarios (Chapter 16) before banking diversification credits.


## Chapter 13. Sensitivity, uncertainty and numerical confidence

**Intuition.** A point estimate such as "99.9% ES is 42.7 million" hides how fragile that number is to small nudges in inputs and numerical settings. Decision-makers need to know which dials barely move the needle and which dials double capital when shifted within estimation error.

**Analytical vs. finite-difference sensitivities.** For compound Poisson mean $E[S]=\lambda\mu$, exact partial derivatives are immediate:
$$\frac{\partial E[S]}{\partial\lambda}=\mu,\qquad \frac{\partial E[S]}{\partial\mu}=\lambda.$$
For nonlinear outputs such as $V(\vartheta)=\operatorname{ES}_\alpha(S;\vartheta)$ with respect to a smooth parameter $\vartheta$ (for example, $\lambda$, GPD scale $\beta$, or GPD shape $\xi$), the centered five-point stencil is
$$\boxed{V'(\vartheta)\approx\frac{-V(\vartheta+2h)+8V(\vartheta+h)-8V(\vartheta-h)+V(\vartheta-2h)}{12h}.}$$
When $V$ is five times continuously differentiable near $\vartheta$, Taylor expansion cancels the $h^2$, $h^3$, and $h^4$ terms in the numerator (the $h^1$, $h^2$, and $h^3$ error terms after dividing by $12h$), leaving truncation error $O(h^4)$ (balanced against round-off error $O(\varepsilon_{\mathrm{mach}}/h)$).

**When the five-point formula misfires.** Discrete quantiles $\operatorname{VaR}_\alpha(S;\vartheta)$ are piecewise constant on grids or finite Monte Carlo samples; differentiating across a jump creates artificial spikes that blow up as $h\to 0$. Always rerun the stencil at two or three step sizes (for example $h$, $h/2$, and $2h$) and flag any parameter where the sign or magnitude jumps erratically.

**Separating four layers of uncertainty.** At $\alpha=0.999$, even $n=1{,}000{,}000$ simulated years place only $(1-\alpha)n=1{,}000$ effective years in the upper tail—and far fewer independent tail draws if a handful of extreme GPD or Student-t shocks dominate the sum. Report each uncertainty layer on its own line rather than rolling them into one opaque buffer:

| Uncertainty source | What varies | Practical diagnostic |
|---|---|---|
| Monte Carlo sampling noise | Random seed at fixed parameters | Batch means / independent replicate seeds; report standard error |
| Parameter estimation error | Fitted frequency and severity parameters | Parametric or nonparametric bootstrap across historical years |
| Threshold and structural choice | GPD threshold $u$, KDE bandwidth $b$, Student-t cap $C$ | Side-by-side sensitivity table across plausible settings |
| Scenario / regime stress | Common shocks, inflation surges, emerging risk types | Deterministic stress overlays outside historical sample |

Using *common random numbers* (reusing identical uniform draws $U$ when comparing $\vartheta+h$ against $\vartheta-h$) cancels most Monte Carlo jitter inside finite differences and makes A/B comparisons sharp—but it never cures model misspecification or an understated tail shape.



## Part V · Chapter 14. Sparse-data ORX/IMDC-inspired bootstrap and credibility

**Intuition.** An internal risk cell with two historical losses cannot reveal its worst plausible year. Even a cell with zero losses is not risk-free—it may simply have enjoyed a quiet sample window or a high collection threshold. The practical workaround is to blend sparse internal data with carefully scaled external consortium observations, draw annual event counts, bootstrap base severities, and apply an explicit uncertainty multiplier. This chapter documents the **author's ORX/IMDC-inspired adaptation**; it does not represent an officially endorsed ORX methodology.

**Bühlmann-style CDF credibility blend.** For risk cell $g\in\{1,\ldots,G\}$, let $n_g\ge 0$ be the count of comparable internal loss observations and choose a positive credibility constant $k_g>0$. Define the credibility weight
$$Z_g=\frac{n_g}{n_g+k_g}\in[0,1),$$
and form the blended severity CDF
$$\boxed{F_g(x)=Z_g F_{\mathrm{int},g}(x)+(1-Z_g)F_{\mathrm{ext},g}(x).}$$
Because $F_g$ is a convex combination of two valid CDFs, it is itself a valid right-continuous CDF with mean
$$E[X^*_g]=Z_g\mu_{\mathrm{int},g}+(1-Z_g)\mu_{\mathrm{ext},g}$$
whenever both component means exist. Notice the limiting behavior: when $n_g=0$, $Z_g=0$ and the cell relies entirely on $F_{\mathrm{ext},g}$; when $n_g=k_g$, internal and external sources share equal weight $1/2$; as $n_g\gg k_g$, $Z_g\to 1$ and internal experience dominates. The constant $k_g$ is a modeling judgment subject to sensitivity testing, never a universal law of nature.

**External scaling checklist before blending.** Raw external losses cannot be poured straight into $F_{\mathrm{ext},g}$:

- *Currency and inflation:* convert to the reporting currency on a consistent date and index historical amounts to current prices.
- *Exposure scaling:* adjust for institution size or transaction volume (for example, revenue, assets, or payment count ratios) using an explicit elasticity assumption rather than assuming zero or unit scaling blindly.
- *Reporting threshold alignment:* external consortia often collect losses only above a higher cutoff (such as 20,000 EUR). Align internal and external cutoffs or model the truncation explicitly before blending CDFs.
- *Business-line comparability:* confirm event-type mapping and exclude product lines the institution does not operate.

**Simulation mechanics.** For each simulated year and cell $g$, draw an annual count $N_g$, sample $N_g$ independent base severities $X^*_{g,1},\ldots,X^*_{g,N_g}$ from $F_g$ via inverse-CDF sampling $X^*_{gi}=F_g^{-1}(U_{gi})$ with $U_{gi}\sim\operatorname{Uniform}(0,1)$, apply an optional uncertainty multiplier $M_{gi}\ge 0$, and sum across events and cells:
$$S_g=\sum_{i=1}^{N_g}X^*_{gi}M_{gi},\qquad S=\sum_{g=1}^{G}S_g.$$
In the accompanying teaching notebook, this workflow runs as a self-contained synthetic risk-cell implementation; historical Remetrica-style percentile-curve tables and Excel export interfaces are not reconstructed or validated in this two-file package. Audit two bookkeeping details every time you touch the code:

1. *Frequency and severity index alignment:* confirm cell index $g$ maps the right rate $\lambda_g$ to the right severity pool $F_g$ (an off-by-one or unsorted dictionary key silently pairs high frequency with the wrong tail).
2. *Inclusive observation window:* if internal data span calendar years 2018 through 2022 inclusive, the exposure length is $2022-2018+1=5$ years, not $2022-2018=4$ years. Dividing counts by $4$ inflates $\lambda_g$ by $25\%$ before simulation even begins.

**Governance decoder.** Local jitter volatility $\sigma=\sigma(x)$ is an expert uncertainty allowance that may vary with the base loss size $x$; it is not a directly measured physical constant. If $\sigma$ depends on $x$, preserving the expected loss requires conditional mean calibration
$$E\big[M\mid X^*=x\big]=1\qquad\text{for every }x,$$
not merely one portfolio-wide adjustment factor. Otherwise, large losses can receive systematic upward or downward drift even while the portfolio average looks calibrated.


## Chapter 15. Student-t jitter is retained: what is finite, what is numerical?

**Intuition.** A Student-t shock with $\nu=30$ degrees of freedom looks nearly Gaussian in the middle of the distribution, yet keeps heavier power-law tails far from the center. That behavior is handy for sparse cells and stress testing. The trap is confusing *being able to draw random numbers on a computer* with *having a finite theoretical exponential mean*.

**Why uncapped log-Student-t has an infinite mean.** Let $Z_\nu\sim t_\nu$ with $\nu>2$, whose density decays as $f_{Z_\nu}(z)\sim c_\nu |z|^{-(\nu+1)}$ as $|z|\to\infty$ and whose variance is $\nu/(\nu-2)$. Rescale to unit variance:
$$T_\nu=\sqrt{\frac{\nu-2}{\nu}}\,Z_\nu,\qquad E[T_\nu]=0,\quad \operatorname{Var}(T_\nu)=1.$$
The **original uncapped log-Student-t overlay** sets
$$M_{\mathrm{raw}}=\exp(a+\sigma T_\nu),\qquad X=X^*M_{\mathrm{raw}},$$
with $\sigma>0$. You can simulate draws of $M_{\mathrm{raw}}$ easily and evaluate quantiles at any fixed $\alpha<1$. However, for *every* finite $\nu>2$ and *every* $\sigma>0$,
$$E\big[e^{\sigma T_\nu}\big]=\int_{-\infty}^{\infty}e^{\sigma t}f_{T_\nu}(t)\,dt=\infty.$$
The reason is asymptotic dominance: as $t\to+\infty$, $f_{T_\nu}(t)$ falls like a power $t^{-(\nu+1)}$, whereas $e^{\sigma t}$ grows faster than every power of $t$. Setting $\nu=30$ (or $\nu=300$) delays the divergence to larger $t$, but never eliminates it. Calling numerical quadrature on a bounded box $[-B,B]$ returns a finite *truncated* integral that grows without bound as $B$ increases. Likewise, plugging in the Gaussian drift $a=-\sigma^2/2$ calibrates only uncapped lognormal jitter—it does not calibrate uncapped log-Student-t. Because $E[M_{\mathrm{raw}}^p]=\infty$ for every $p>0$, the population expected shortfall of $M_{\mathrm{raw}}$ is also infinite, making extreme sample tail averages erratic across random seeds.

**CapCeil specification and exact mean-one calibration.** Keep the author's multiplier cap $C=1+\mathrm{CapCeil}>1$ and define
$$\boxed{M=\min\!\big\{\exp(a+\sigma T_\nu),\,C\big\}.}$$
Because $0<M\le C$ is bounded above, every moment $E[M^p]$ ($p>0$) is strictly finite. Let $b=(\log C-a)/\sigma$ be the threshold where $\exp(a+\sigma t)$ hits the ceiling $C$. Splitting the expectation at $t=b$ gives
$$\boxed{E[M]=e^a\int_{-\infty}^{b}e^{\sigma t}f_{T_\nu}(t)\,dt+C\big[1-F_{T_\nu}(b)\big].}$$
Because $M$ is strictly increasing in $a$ on the uncapped region $\{T_\nu<b\}$ (which has positive probability), $g(a)=E[M]-1$ is continuous and strictly increasing in $a$, with $\lim_{a\to-\infty}E[M]=0$ and $\lim_{a\to+\infty}E[M]=C>1$. By the intermediate value theorem, $g(a)=0$ has a unique finite root $a^*$, found reliably with a bracketed solver (such as Brent's method). Notice two essential rules:

- Apply the cap **inside** the expectation, never by solving for $a$ on an uncapped approximation and clamping draws afterward (clamping afterward pushes $E[M]$ below $1$).
- Require $C>1$ (that is, $\mathrm{CapCeil}>0$). If $C<1$, then $M\le C<1$ everywhere and $E[M]=1$ is mathematically impossible; if $C=1$, $E[M]=1$ forces the degenerate point mass $M\equiv 1$.

**Verified calibration check ($\sigma=0.25$, $C=1.50$, i.e., $\mathrm{CapCeil}=0.50$).** Solving $E[M]=1$ by 1D quadrature and bracketed root-finding across $\nu=5,10,30$ alongside the capped unit-variance Gaussian limit ($\nu=\infty$, where uncapped drift would be $-\sigma^2/2=-0.031250$) yields:

| Jitter law ($\sigma=0.25$, $C=1.50$) | Calibrated drift $a^*$ | Cap threshold $b^*=(\log C-a^*)/\sigma$ | Cap hit probability $P(T\ge b^*)$ |
|---|---:|---:|---:|
| Unit-variance $T_5$ | $-0.018666$ | $1.6965$ | $4.004\%$ |
| Unit-variance $T_{10}$ | $-0.021655$ | $1.7085$ | $4.259\%$ |
| Unit-variance $T_{30}$ | $-0.023318$ | $1.7151$ | $4.300\%$ |
| Capped Gaussian ($\nu=\infty$) | $-0.024058$ | $1.7181$ | $4.289\%$ |

At $\nu=30$, the root residual $|E[M]-1|$ is $4.05\times 10^{-13}$. Notice that capping shifts $a^*$ *upward* relative to the uncapped Gaussian drift $-0.031250$ because shaving off the upper tail above $C=1.50$ would otherwise reduce the mean below $1$.

**Other mathematically distinct choices.** Do not mix these five specifications in documentation or governance reports:

1. *Uncapped Gaussian* $M=\exp(-\sigma^2/2+\sigma Z)$: exact analytical mean $1$ and finite polynomial moments, lighter tails than Student-t.
2. *Capped Gaussian* $M=\min\{\exp(a+\sigma Z),C\}$: finite mean, requires its own numerical drift $a$ (shown in the table above).
3. *Truncated Student-t* ($T_\nu$ conditioned on $T_\nu\le b_0$): divides the density by $F_{T_\nu}(b_0)$ instead of piling upper-tail mass onto a point atom at $C$.
4. *Additive jitter* $X=\max(0,X^*+\tau T_\nu)$: avoids exponential blow-up, but flooring negative draws at $0$ shifts the mean upward unless recalibrated.
5. *Finite-range quadrature on uncapped log-Student-t*: a deliberately truncated numerical scenario whose result depends on the integration bound $B$, never an exact unconditional drift.

**Practical comparison.** Always evaluate $\nu=5,10,30$ alongside Gaussian at matching $\sigma$ and $C$, reporting $a^*$, multiplier quantiles, aggregate VaR/ES, and sensitivity to $C$. Remember that $C$ caps *jitter amplification* on a single draw, not total loss severity if the underlying base severity $X^*$ is itself unbounded. When $\sigma=\sigma(x)$ varies locally with base loss size, solve $a^*(x)$ per volatility bucket and cache the roots before running Monte Carlo.


## Chapter 16. Monte Carlo, dependency and risk-cell attribution

**Intuition.** A Monte Carlo year is one simulated annual ledger drawn from the full model. Repeating $R$ independent years builds an empirical distribution of annual cell totals and portfolio totals simultaneously. Unlike one-dimensional FFT—which assumes independent compound sums along a single loss axis—Monte Carlo handles multi-cell dependence, per-cell credibility blends, and severity-dependent jitter multipliers without changing algorithm.

**Simulation loop and common shocks.** For scenario year $r=1,\ldots,R$ and cell $g=1,\ldots,G$, draw standalone count $N_{g,r}$, draw base severities $X^*_{g,i,r}$ from $F_g$, apply calibrated multipliers $M_{g,i,r}$, and form
$$S_{g,r}=\sum_{i=1}^{N_{g,r}}X^*_{g,i,r}M_{g,i,r}.$$
When cells are independent, the portfolio loss $S_r=\sum_{g=1}^G S_{g,r}$ behaves as a sum of independent compound processes. To introduce systemic tail dependence (such as a shared cyber outage or payment-rail disruption hitting several business lines in the same week), add a common-shock count $K_r$ (for example, $K_r\sim\operatorname{Poisson}(\lambda_{\mathrm{shock}})$). Whenever $K_r>0$, each exposed cell $g$ receives an additional shock loss $Y_{g,m,r}$ ($m=1,\ldots,K_r$), so
$$S_{g,r}^{\mathrm{total}}=S_{g,r}+\sum_{m=1}^{K_r}Y_{g,m,r},\qquad S_r^{\mathrm{total}}=\sum_{g=1}^{G}S_{g,r}^{\mathrm{total}}.$$
Even if every cell's marginal distribution is calibrated to keep standalone means unchanged, simultaneous shock arrivals lift joint upper quantiles and shrink the apparent diversification benefit from Chapter 12.

**Monte Carlo diagnostics and exact ES attribution.** Before signing off on a simulation run, run four mandatory checks:

| Check | Formula / criterion | What failure signals |
|---|---|---|
| Mean reconciliation | Compare $\bar S_g=R^{-1}\sum_r S_{g,r}$ to $E[N_g]E[X^*_g]$ (when finite and $E[M\mid X^*]=1$) | Misaligned indices, uncalibrated jitter drift, or wrong exposure period |
| Effective tail count | $n_{\mathrm{tail}}=(1-\alpha)R$ (e.g., $1{,}000$ years at $\alpha=0.999$, $R=10^6$) | Noisy quantile and ES estimates when $n_{\mathrm{tail}}$ is only a few dozen |
| Multi-seed stability | Repeat across independent RNG seeds and report spread of VaR and ES | Heavy-tail draw dominance (especially if $C$ is very large or $\nu$ is small) |
| Atom-aware ES carving | Share the exact fractional weights $a_r\in[0,1]$ from Chapter 10 across all cells | Broken additivity when $\sum_g A_g \ne \operatorname{ES}_\alpha(S)$ |

With shared fractional weights $a_r\in[0,1]$ satisfying $\sum_{r=1}^R a_r=(1-\alpha)R$, each cell's ES allocation is
$$A_g=\frac{\sum_{r=1}^{R}a_r S_{g,r}}{(1-\alpha)R},$$
which reconciles to machine precision:
$$\sum_{g=1}^{G}A_g=\frac{\sum_{r=1}^{R}a_r\sum_{g=1}^{G}S_{g,r}}{(1-\alpha)R}=\frac{\sum_{r=1}^{R}a_r S_r}{(1-\alpha)R}=\operatorname{ES}_\alpha(S).$$
Notice that a cell with zero events in every tail year still participates cleanly with $A_g=0$ without special-case division by zero.



## Part VI · Chapter 17. Covariates, machine learning and where EVT still matters

**Intuition.** A bank processing twice as many wire transfers typically sees more payment errors, even when control quality stays flat. A gradient-boosted tree or random forest can learn how incident frequency shifts with transaction volume, staffing, system releases, and control scores. What a tree model *cannot* do on its own is extrapolate beyond the largest loss in its training set: every leaf prediction is a weighted average of observed training outcomes, so a tree fitted solely on losses below 10 million can never predict a 100-million tail event by itself.

**Separating frequency, body severity, and extreme tail.** Let $z$ denote covariates known before the loss window opens (transaction counts, product mix, control indicators, audit findings) and let $e(z)>0$ be a known exposure measure (such as annual payment volume or active accounts). Under a Poisson log-link specification with exposure offset,
$$\log\lambda(z)=\log e(z)+f(z),\qquad \lambda(z)=e(z)\exp\big(f(z)\big).$$
In a generalized linear model (GLM), $f(z)=\beta_0+\beta^\top z$; in a tree ensemble (random forest or gradient-boosted trees minimizing Poisson deviance), $f(z)$ captures nonlinear thresholds and interactions automatically. Keeping $\log e(z)$ as a fixed offset with coefficient $1$ ensures that doubling exposure at identical risk profile doubles expected count $\lambda(z)$ cleanly instead of forcing trees to approximate proportionality with staircase splits.

Pair the count model with a conditional body-severity model (for instance, a Gamma or lognormal regression giving $\mu_X(z)=E[X\mid z]$). Under conditional independence of count and severities given $z$, the tower property from Chapter 2 carries over directly:
$$\boxed{E[S\mid z]=\lambda(z)\,\mu_X(z).}$$
To obtain the full annual distribution $F_{S\mid z}(s)$ rather than just the mean:

1. Feed the predicted count rate $\lambda(z)$ into the count PGF $G_N$ (Chapter 3) inside Panjer recursion or FFT (Chapters 7–8).
2. Model body severities below a chosen threshold $u$ with empirical/KDE/parametric fits, and splice a separately validated GPD tail $(\xi,\beta)$ above $u$ (Chapters 4 and 9) so extreme losses above the historical maximum retain explicit probability mass.

| Model component | Role in pipeline | Extrapolates past max training loss? | Primary calibration metric |
|---|---|---|---|
| Exposure offset $\log e(z)$ | Scales rate with business volume | N/A (known structural scale) | Unit elasticity check |
| Poisson GLM / tree $f(z)$ | Learns covariate-driven $\lambda(z)$ | No (predicts count rate only) | Out-of-sample Poisson deviance & count calibration |
| Body severity model | Learns typical loss level $\mu_X(z)$ | Weakly or not at all (trees stay inside training range) | Gamma/lognormal deviance & quantile residuals |
| Spliced GPD $(\xi,\beta)$ above $u$ | Supplies tail survival $P(X>u+y\mid X>u)$ | Yes (explicit parametric tail for $\xi\ge 0$) | Mean-excess plot, threshold stability, exceedance count |

**Validation and leakage control.** Operational and insurance data arrive in calendar time across business entities; random row-level $k$-fold splits leak future control regimes, inflation, and shared outage clusters into training folds.

- *Split by time and entity:* train on earlier years (and held-in units where testing cross-unit transfer), validate on subsequent calendar years without shuffling across the cutoff.
- *Beat simple baselines first:* benchmark every tree ensemble out of sample against (i) a constant-intensity baseline $\lambda(z)=\bar\lambda\,e(z)$ and (ii) a regularized Poisson GLM. Keep the added complexity only when out-of-sample deviance and calibration improve materially.
- *Calibrate counts and severities separately:* an error that overpredicts $\lambda(z)$ by $20\%$ while underpredicting $\mu_X(z)$ by $17\%$ hides inside $E[S\mid z]$ yet misprices every deductible layer and tail quantile.
- *Never claim tree tail extrapolation:* document explicitly that tree predictions stop at the training support boundary unless coupled with an EVT tail model. The accompanying notebook supplies a dependency-light Poisson GLM example alongside an optional `scikit-learn` tree demonstration when installed.


## Chapter 18. Benchmarks and the model-validation ladder

**Intuition.** Before trusting an FFT grid, a GPD splice, or a multi-cell Monte Carlo engine on messy institutional data, test whether it reproduces simpler compound models whose exact answers can be computed independently without grids or simulation noise.

**Benchmark 1: exact compound Poisson–Gamma infinite series.** Let $N\sim\operatorname{Poisson}(\lambda)$ and $X_i\stackrel{\text{iid}}{\sim}\operatorname{Gamma}(a,b)$ with shape $a>0$ and scale $b>0$. By the Gamma scaling-addition property noted in Chapter 4, conditional on $N=n\ge 1$, the sum $S=X_1+\cdots+X_n$ follows $\operatorname{Gamma}(na,b)$, whose CDF is the regularized lower incomplete gamma function $P(na,s/b)=\gamma(na,s/b)/\Gamma(na)$. Conditioning on $N$ yields, for every $s\ge 0$,
$$\boxed{F_S(s)=e^{-\lambda}+\sum_{n=1}^{\infty}e^{-\lambda}\frac{\lambda^n}{n!}\,\frac{\gamma(na,s/b)}{\Gamma(na)}.}$$
This is an **exact infinite series**, not a single closed-form elementary expression. Two implementation rules keep it accurate across large $\lambda$ and $n$:

- Compute Poisson weights in log space as $\exp\big(-\lambda+n\log\lambda-\ln\Gamma(n+1)\big)$ so $n!$ and $\lambda^n$ never overflow float64.
- Truncate at $n_{\max}$ using the Poisson survival bound: because $0\le \gamma(na,s/b)/\Gamma(na)\le 1$ for every $n$, stopping at $n_{\max}$ omits at most
$$0\le R_{n_{\max}}(s)\le \sum_{n=n_{\max}+1}^{\infty}P(N=n)=P(N>n_{\max}).$$

For illustration at $\lambda=2.5$, $a=2.0$, $b=10.0$, and $s=60.0$ (where $E[S]=\lambda ab=50.0$), partial sums converge rapidly:

| Truncation $n_{\max}$ | Partial sum $F_S(60)$ | Upper remainder bound $P(N>n_{\max})$ |
|---:|---:|---:|
| $1$ | $0.2837367987$ | $7.127\times 10^{-1}$ |
| $3$ | $0.6199594540$ | $2.424\times 10^{-1}$ |
| $5$ | $0.6597704442$ | $4.202\times 10^{-2}$ |
| $10$ | $0.6603673796$ | $6.163\times 10^{-5}$ |
| $15$ | $0.6603673796$ | $1.069\times 10^{-8}$ |

**Benchmark 2: closed-form geometric–exponential compound law.** Suppose $N$ follows a geometric count distribution $P(N=n)=q(1-q)^n$ ($n=0,1,2,\ldots$, $q\in(0,1)$) and $X_i\stackrel{\text{iid}}{\sim}\operatorname{Exponential}(b)$ with mean $b>0$. Its PGF is $G_N(z)=q/[1-(1-q)z]$ and the exponential characteristic function is $\phi_X(t)=(1-ibt)^{-1}$. Composing them gives
$$\phi_S(t)=\frac{q}{1-(1-q)(1-ibt)^{-1}}=q+(1-q)\frac{q}{q-ibt}=q+(1-q)\frac{1}{1-i(b/q)t}.$$
Inverting term by term yields an exact atom $P(S=0)=q$ plus an exponential distribution with stretched mean $b/q$ weighted by $(1-q)$, so for every $s\ge 0$,
$$\boxed{F_S(s)=1-(1-q)e^{-qs/b}.}$$
For example, at $q=0.4$ and $b=25.0$ (so $E[N]=(1-q)/q=1.5$ and $E[S]=37.50$), $F_S(50)=1-0.6\,e^{-0.8}=0.73040262$ exactly.

**Ten-step model-validation ladder.** Treat validation as an ordered gate list rather than a single chart:

| Step | Check | Status in teaching notebook |
|---:|---|---|
| 1 | Distribution and moment identities ($E[S]$, $\operatorname{Var}(S)$, PGF derivatives) | Checked on synthetic examples |
| 2 | Discretization mass $F((M-1)h)$ and partial mean $m_1((M-1)h)$ conservation | Checked on synthetic examples |
| 3 | Panjer recursion vs. FFT on an identical bounded grid | Checked on synthetic examples |
| 4 | Exact compound Poisson–Gamma series (and geometric–exponential) benchmark | Checked on synthetic examples |
| 5 | Monte Carlo mean and quantile confidence intervals across seeds | Checked on synthetic examples |
| 6 | Full grid-spacing ($h\to h/2$) and damping ($\theta$) convergence sweep | Outstanding for full institutional runs |
| 7 | Capped Student-t drift root residual $|E[M]-1|$ | Checked on synthetic examples |
| 8 | Atom-aware ES and Euler/subgradient allocation reconciliation | Checked on synthetic examples |
| 9 | GPD CDF, survival, and truncated moment checks for $\xi<0$, $\xi=0$, $\xi>0$ | Checked on synthetic examples |
| 10 | Out-of-sample backtests, threshold sensitivity, and institutional stress tests | Separate institutional obligation |


## Chapter 19. A worked decision chain: premium and capital carving

**Intuition.** In real risk governance, pricing an aggregate insurance policy and carving economic capital across business units must come from the *same* annual loss distribution $F_S$. Building one spreadsheet for insurance and a separate model for capital guarantees numbers that refuse to reconcile in committee.

1. **Exposure and frequency.** Consider two independent synthetic risk cells over a one-year horizon: cell A has $N_A\sim\operatorname{Poisson}(0.8)$ and cell B has $N_B\sim\operatorname{Poisson}(1.2)$. By Poisson additivity (Chapter 3), the combined event count is $N=N_A+N_B\sim\operatorname{Poisson}(2.0)$.
2. **Severity and baseline expected loss.** Cell A events take values $10$ or $20$ with probability $0.5$ each ($\mu_A=15$). Cell B events take values $50$ or $100$ with probability $0.5$ each ($\mu_B=75$). Standalone annual expected losses are
$$EL_A=0.8\times 15=12,\qquad EL_B=1.2\times 75=90,\qquad EL=12+90=102.$$
3. **Annual aggregate distribution.** Place both cells on a common grid with step $h=10$ and $M=120$ nodes ($x_j=10j$, spanning $0$ to $1{,}190$). Because the cells are independent compound Poisson processes, the exact portfolio characteristic function on the grid is $\exp\big(\lambda_A(\widehat p_A-1)+\lambda_B(\widehat p_B-1)\big)$. Evaluating via FFT yields total grid mass $1.000000000000$ and portfolio mean $102.000000$, matching the analytical total $102$ to machine precision. Per Chapter 8, a unit mass sum alone does not rule out circular aliasing; verify against Panjer recursion on the same grid (or expand $M$ past $Mh=1{,}200$ and check $P(S\ge 1{,}200)$) before relying on upper quantiles.
4. **Aggregate vs. per-occurrence insurance ($100$ excess of $100$).**
   - *Aggregate annual layer:* $Y_{\mathrm{agg}}=\min\big((S-100)_+,100\big)$ applies once to the annual total $S$. Integrating over the exact grid distribution gives pure premium
   $$E[Y_{\mathrm{agg}}]=\sum_{j=0}^{M-1}\min\big((x_j-100)_+,100\big)\,s_j\approx 26.6129.$$
   - *Per-occurrence layer:* $Z_i=\min\big((X_i-100)_+,100\big)$ applies to each single event *before* summing. Because the maximum event size across both cells is $100$, every single event satisfies $(X_i-100)_+=0$, so $Z_i\equiv 0$ and the per-occurrence pure premium is exactly $0.0000$. Confusing annual aggregate cover with per-occurrence cover changes the pure premium from $26.6129$ to zero on the exact same portfolio.
5. **Capital and atom-aware carving ($\alpha=0.99$).** The teaching notebook uses $\alpha=0.99$ for stable demonstration. On this discrete grid, the first node with cumulative probability $C_{j_*}\ge 0.99$ is $x_{j_*}=360$ (where $C_{j_*}=0.990630$), so $\operatorname{VaR}_{0.99}(S)=360$. Applying the atom-aware discrete ES formula from Chapter 10 gives
$$\operatorname{ES}_{0.99}(S)=\frac{(C_{j_*}-0.99)x_{j_*}+\sum_{j>j_*}x_j s_j}{1-0.99}\approx 414.7859.$$
Under the internal unexpected-ES capital convention, total economic capital is $K_{0.99}^{\mathrm{ES}}=\operatorname{ES}_{0.99}(S)-EL\approx 312.7859$. In Monte Carlo simulation (Chapter 16), apply the shared fractional tail weights $a_r\in[0,1]$ to both cells to obtain $A_A$ and $A_B$ with $A_A+A_B=\operatorname{ES}_{0.99}(S)$, then subtract $EL_A=12$ and $EL_B=90$ so unexpected capital allocations $(A_A-12)$ and $(A_B-90)$ reconcile exactly to $K_{0.99}^{\mathrm{ES}}$.
6. **Capital financing cost without double counting.** If allocated capital $K_g$ carries an annual financing charge $c\cdot K_g$ (for hurdle rate $c$ above the risk-free funding rate), state explicitly whether $c\cdot K_g$ represents the *entire* risk margin or only the cost of holding residual capital net of insurance. Adding both a standalone risk load $\ell_{\mathrm{risk}}$ and an unadjusted charge $c\cdot K_g$ for the same tail uncertainty double-counts risk inside the technical premium from Chapter 11.
7. **Structured stress disclosure.** Before calling any estimate conservative, report one-at-a-time and combined stresses on (i) count intensities $\lambda_A,\lambda_B$, (ii) spliced GPD shape $\xi$ and threshold $u$, (iii) common-shock arrival rate $\lambda_{\mathrm{shock}}$ across cells, and (iv) Student-t degrees of freedom $\nu$ and multiplier cap $C=1+\mathrm{CapCeil}$.

**What is not claimed.** No numerical figure in this chapter comes from the author's unnamed institution. Synthetic demonstrations verify mathematical wiring and reconciliation; they do not establish capital adequacy, market insurance pricing, or regulatory compliance.


## Part VII · Appendix A. Symbol-by-symbol reference

Symbols are grouped by role across Chapters 1–19. Where the same letter appears in two local contexts (for example, $b$ as Gamma scale versus reflected KDE bandwidth, or $a$ as Gamma shape versus calibrated log-jitter drift), the chapter column and caveat note disambiguate the meaning.

| Symbol | Meaning | Units / caveat | Chapters |
|---|---|---|---|
| $N$ | Annual number of loss events | count/year | 1–3, 5, 7–8, 13–14, 16–18 |
| $X_i, X$ | Individual event severity ($X_i \ge 0$) | currency/event | 1–2, 4–6, 9, 11, 14–18 |
| $S, S_g$ | Annual aggregate loss (portfolio or cell $g$) | currency/year; $S=0$ when $N=0$ | 1–2, 5, 7–8, 10–12, 14, 16–19 |
| $F_Y, f_Y$ | CDF $P(Y\le y)$ and density (when it exists) | CDF dimensionless; density inverse currency | 1, 4–6, 9, 14, 18 |
| $\mu, v$ | Single-event mean $E[X]$ and variance $\operatorname{Var}(X)$ | currency; currency$^2$ (distinct from expense ratio $v$ in Ch. 11, 19) | 2, 13, 17 |
| $m_1(x)$ | Partial (truncated) first moment $E[X\mathbf 1_{X\le x}]$ | currency | 6, 9, 18 |
| $\Delta F_j, \Delta m_j$ | Interval probability and first-moment increments on $(jh,(j+1)h]$ | dimensionless; currency | 6 |
| $w_{L,j}, w_{R,j}$ | Left and right endpoint probability weights on interval $j$ | dimensionless; nonnegative | 6 |
| $G_N(z)$ | Count probability generating function $E[z^N]$ | dimensionless; defined on $|z|\le 1$ | 3, 7–8, 17–18 |
| $\lambda, \lambda_g$ | Poisson event intensity | events/year | 2–3, 7, 13–14, 16–19 |
| $r, q$ | Negative-binomial shape ($r>0$) and probability ($q\in(0,1)$) | dimensionless; verify library convention for $q$ vs. $1-q$ | 3, 7, 18 |
| $k, \eta$ | Weibull shape ($k>0$) and scale ($\eta>0$) | dimensionless; currency | 4 |
| $a, b$ | Gamma shape ($a>0$) and scale ($b>0$) | dimensionless; currency (scale, not rate $1/b$) | 4, 18 |
| $m, s^2$ | Mean and variance of $\log X$ for lognormal severity | log-currency; (log-currency)$^2$ | 4 |
| $u, \xi, \beta$ | GPD threshold, shape, and scale ($\beta>0$) | currency; dimensionless; currency ($y\le-\beta/\xi$ if $\xi<0$) | 4, 9, 13, 17–19 |
| $Y, H(y)$ | GPD exceedance $X-u\mid X>u$ and truncated moment $E[Y\mathbf 1_{Y\le y}]$ | currency | 4, 9 |
| $b, \varphi, \Phi, J(a,x)$ | Reflected KDE bandwidth, standard normal PDF/CDF, moment helper | $b$ in currency; $\varphi,\Phi$ dimensionless; $J$ in currency | 9 |
| $h, M$ | Grid spacing and node count ($M-1$ intervals, span $(M-1)h$) | currency; positive integer | 6–8, 10, 18–19 |
| $x_j, p_j, s_j$ | Grid node $jh$, severity node mass, aggregate node mass | currency; dimensionless; dimensionless | 6–8, 10, 19 |
| $\phi_X(t), \widehat p_m$ | Characteristic function $E[e^{itX}]$ and negative-sign DFT entry | dimensionless; NumPy FFT uses $e^{-2\pi imj/M}$ | 8, 18–19 |
| $\theta$ | Negative exponential damping rate ($\widetilde p_j = p_j e^{-\theta jh}$) | inverse currency ($\theta>0$; do not normalize $\widetilde p$) | 8, 18 |
| $\alpha, q_\alpha$ | Confidence level and generalized quantile $\inf\{s:F_S(s)\ge\alpha\}$ (written $\operatorname{VaR}_\alpha$ from Ch. 10 onward) | $\alpha\in(0,1)$; $q_\alpha$ in currency | 1, 10, 12–13, 16, 19 |
| $C_j, C_{j_*}, w_r, a_r$ | Cumulative grid mass at node $j$ or VaR node $j_*$ (distinct from ceiling $C$ in Ch. 15); shared tail weight in $[0,1]$ (written $w_r$ in Ch. 10, $a_r$ in Ch. 12–19) | dimensionless; preserves atoms in ES and carving | 10, 12, 16, 19 |
| $d, L, v$ | Insurance attachment, limit, and variable expense ratio | currency; currency; fraction of premium ($v\in[0,1)$; distinct from $\operatorname{Var}(X)$) | 11, 19 |
| $EL, K_\alpha^{\mathrm{VaR}}, K_\alpha^{\mathrm{ES}}, A_k$ | Expected loss, unexpected VaR/ES capital, cell ES allocation | currency/year (internal definitions, not regulatory formulas) | 12, 16, 19 |
| $n_g, k_g, Z_g$ | Cell internal count, credibility constant ($k_g>0$), weight $n_g/(n_g+k_g)$ | count; count; $Z_g\in[0,1)$ | 14 |
| $\nu, T_\nu, \sigma$ | Student-t degrees of freedom ($\nu>2$), unit-variance t, log-jitter scale | dimensionless | 15, 19 |
| $a, C, b^*$ | Calibrated log-jitter drift, ceiling $1+\mathrm{CapCeil}>1$, cutoff $(\log C-a)/\sigma$ | dimensionless; distinct from Gamma $(a,b)$ and cumulative grid mass $C_j$ | 15, 18–19 |
| $K_r, R$ | Common-shock count in year $r$; total Monte Carlo simulation years | count/year; positive integer | 13, 16 |
| $e(z), f(z)$ | Known exposure offset and covariate log-rate score for $\lambda(z)=e(z)e^{f(z)}$ | exposure units; dimensionless | 17 |
| $\gamma(na, s/b), \Gamma(na)$ | Lower incomplete gamma function and complete gamma function | dimensionless | 4, 18 |


## Appendix B. Documented corrections and implementation notes

The opening note promises a record of corrections made between earlier drafts and this revised edition. Each item below fixes a silent numerical or mathematical bug that appears frequently in legacy scripts:

1. **$M$ nodes span $M-1$ intervals, not $M$ intervals (Chapter 6).** Earlier $M$-interval/$M$-node loops computed an upper right-endpoint weight $w_{R,M-1}$ targeting a nonexistent node $M$ and dropped that probability off the array. Using $j=0,\ldots,M-2$ keeps the uppermost node $x_{M-1}=(M-1)h$ inside the grid so grid mass equals $F((M-1)h)$ and partial mean equals $m_1((M-1)h)$ exactly.
2. **Missing tail mass $1-F((M-1)h)$ is reported, never silently renormalized (Chapter 6).** Rescaling $p_j$ to sum to $1$ redistributes truncated extreme probability onto smaller nodes and understates high quantiles.
3. **Negative exponential damping uses $-\theta jh$ without pre-normalization (Chapter 8).** Positive exponential tilting diverges for heavy tails (including lognormal, Weibull with $k<1$, and GPD with $\xi>0$). Pre-normalizing $\widetilde p_j = p_j e^{-\theta jh}$ before evaluating $G_N$ alters effective frequency and breaks the multiplicative weight identity across $n$-fold convolutions.
4. **Unit aggregate mass $\sum s_j=1$ does not rule out FFT wrap-around aliasing (Chapter 8).** Circular convolution wraps probability modulo $Mh$ while conserving total mass, so aliasing must be tested by expanding $M$ at fixed $h$ and comparing $\theta=0$ against conservative $\theta>0$.
5. **Reflected Gaussian KDE partial moments include $J(-x_i,x)$ (Chapter 9).** Omitting the reflected image term violates $\Delta m_j \in [jh\,\Delta F_j,(j+1)h\,\Delta F_j]$ near zero and produces negative interval weights during discretization.
6. **GPD survival and truncated moments clamp at $-\beta/\xi$ when $\xi<0$ (Chapters 4 and 9).** Evaluating $(1+\xi y/\beta)^{-1/\xi}$ past the finite upper endpoint $-\beta/\xi$ yields invalid or complex numbers; clamping $y$ and setting survival to $0$ preserves exact moments.
7. **Atom-aware ES and cell carving slice tied VaR scenarios fractionally (Chapters 10, 12, 16, and 19).** Taking naive $E[S\mid S\ge\operatorname{VaR}_\alpha]$ over-includes tied mass at jumps (such as $S=0$ or discrete grid nodes), breaking both $\operatorname{ES}_\alpha$ and portfolio reconciliation $\sum_g A_g=\operatorname{ES}_\alpha(S)$.
8. **Uncapped log-Student-t jitter has infinite exponential mean for every finite $\nu>2$ and $\sigma>0$ (Chapter 15).** Applying Gaussian drift $a=-\sigma^2/2$ or bounded quadrature $[-B,B]$ does not calibrate an uncapped log-Student-t overlay. Keeping $C=1+\mathrm{CapCeil}>1$ *inside* $E[\min\{\exp(a+\sigma T_\nu),C\}]=1$ makes the expectation finite and uniquely solvable.
9. **Inclusive calendar exposure windows and variable-expense ratios (Chapters 11 and 14).** Inclusive calendar spans $y_{\mathrm{end}}-y_{\mathrm{start}}+1$ avoid overstating annual rates, and variable expenses set as fraction $v$ of premium divide by $(1-v)$ rather than adding $v$ flat.


## Appendix C. Bibliography and provenance

- Boo, Gene. *Aggregate Loss Modeling — Unified Reference* (original manuscript attributed to 2015). Primary source of concepts and historical code.
- Panjer, H. H. (1981). “Recursive Evaluation of a Family of Compound Distributions.” *ASTIN Bulletin*, 12(1), 22–26.
- Klugman, S. A., Panjer, H. H., and Willmot, G. E. *Loss Models: From Data to Decisions*. Wiley. Standard actuarial loss-model reference; edition should be checked against the reader's copy.
- Embrechts, P., Klüppelberg, C., and Mikosch, T. (1997). *Modelling Extremal Events for Insurance and Finance*. Springer.
- McNeil, A. J., Frey, R., and Embrechts, P. (2015). *Quantitative Risk Management: Concepts, Techniques and Tools*, revised edition. Princeton University Press.
- Acerbi, C., and Tasche, D. (2002). “On the Coherence of Expected Shortfall.” *Journal of Banking & Finance*, 26(7), 1487–1503.
- Operational Riskdata eXchange (ORX), named for institutional context only. This book does not attribute its specific jitter/credibility formula to an official ORX publication.

**Reproducibility and governance boundary.** The accompanying notebook **`combo_agg_loss_modeling_lab.ipynb`** runs on NumPy and SciPy; `sympy` is needed only for the optional Symbolic laboratory section, and `pandas`, `matplotlib`, and `scikit-learn` are optional for tabular display, plotting, and tree-based covariate examples. Every numerical demonstration in this book is synthetic and self-contained. Model validation on institutional data, code lineage, audit sign-off, insurance quotations, and supervisory approvals remain separate obligations.

