## Appendix J. The Brownian Rabbit Meets the Symbolic Alchemist: A Complete Calculus, Probability and Option-Formula Workshop

> **Companion:** `Appendix_J_SymPy_NumPy_Option_Formula_Laboratory_EXECUTED.ipynb`  
> **Reader:** A-level mathematician, hobbyist coder, junior quant, model validator or anyone suspicious of unexplained minus signs.  
> **Scope:** An original teaching treatment informed by the formula-dictionary tradition of Espen Gaarder Haug, *The Complete Guide to Option Pricing Formulas*, 2nd ed. (McGraw-Hill, 2007). This appendix does not reproduce Haug's book.  
> **Evidence:** Exact symbolic identities are distinguished from numerical checks, model assumptions and proposed research extensions. All pricing examples use explicit cashflows, measures and monitoring conventions.

### J.1 Why this appendix exists: formulas are discoveries, not spells

A derivative is a slope; a second derivative is the rate at which the slope bends. An integral adds infinitely many small contributions. A probability density tells us how heavily to weight those contributions. If we understand these three operations, a surprising fraction of option pricing becomes accessible. The computer can carry out algebra, but **we** must still decide what the contract pays, which paths survive, what measure is appropriate, and whether a symbolic answer applies to the model.

**Our research workflow:** (1) state the payoff; (2) state the process and measure; (3) reduce the expectation to a mathematical object; (4) use SymPy to derive or simplify; (5) check domains, branches and boundary conditions; (6) implement with NumPy; (7) compare against an independent benchmark; (8) label the result as an identity, exact model formula, numerical approximation or unverified conjecture. The notebook demonstrates all eight steps.

**Symbol decoder.** $S$ is spot; $K$ strike; $H$ lower barrier; $T$ years to expiry; $r$ domestic risk-free rate; $q$ continuous dividend yield (or foreign rate for domestic-paid FX under the standard model); $\sigma>0$ annualized log volatility; $N$ standard normal CDF; $\phi$ standard normal density; $\mathbb Q$ the stated pricing measure; $\tau_H$ first barrier hit. A derivative with respect to $S$ holds other *independent* inputs fixed, unless we explicitly define a smile-aware total derivative.

### J.2 The mathematical grammar: algebra before calculus

For $a,b>0$, $\ln(ab)=\ln a+\ln b$, $\ln(a/b)=\ln a-\ln b$, and $e^{\ln a}=a$. A price ratio $S/K$ is dimensionless, so its logarithm is meaningful. Completing the square is our first major option-pricing trick:

$$
-\frac{x^2}{2}+tx=-\frac{(x-t)^2}{2}+\frac{t^2}{2}.
$$

**Why?** Expand $(x-t)^2=x^2-2tx+t^2$ and rearrange. This elementary identity shifts a Gaussian bell and explains the exponential moment $e^{t^2/2}$. A useful stability trick is $1-e^{-u}=-\operatorname{expm1}(-u)$ for small $u\ge0$; ordinary subtraction loses precision when the two terms are almost equal.

### J.3 A complete ordinary-calculus card

For differentiable functions $f,g$ and $g\ne0$ where divided:

$$
\begin{aligned}
\frac{d}{dx}x^n&=nx^{n-1},&
\frac{d}{dx}e^{f(x)}&=e^{f(x)}f'(x),\\
\frac{d}{dx}\ln|f(x)|&=\frac{f'(x)}{f(x)},&
\frac{d}{dx}(fg)&=f'g+fg',\\
\frac{d}{dx}\frac fg&=\frac{f'g-fg'}{g^2},&
\frac{d}{dx}f(g(x))&=f'(g(x))g'(x).
\end{aligned}
$$

**Plain English.** The chain rule says: differentiate the outside function, then multiply by how quickly the inside changes. It is not enough to know $dN(z)/dz$ when $z=d_1(S,\sigma,T)$; we must also differentiate $d_1$.

For a twice differentiable composition:

$$
\boxed{\frac{d^2}{dx^2}f(g(x))=f''(g)(g')^2+f'(g)g''.}
$$

For a mixed partial, provided the required smoothness holds:

$$
\boxed{\partial_{xy}f(g)=f''(g)g_xg_y+f'(g)g_{xy}.}
$$

For a third derivative:

$$
\frac{d^3}{dx^3}f(g)=f'''(g)(g')^3+3f''(g)g'g''+f'(g)g'''.
$$

**Decoder:** $g_x$ means partial derivative of $g$ with respect to $x$; $g_{xy}$ is the mixed partial; $f'''$ is the third ordinary derivative. SymPy's `diff`, `simplify`, `factor`, `cancel`, `collect`, and `series` let us examine these expressions without skipping algebra. But `simplify` returning a nonzero expression does not by itself disprove an identity: assumptions and alternative forms matter.

### J.4 Gaussian CDF and density: the little identities that run the desk

Define

$$
\phi(z)=\frac{1}{\sqrt{2\pi}}e^{-z^2/2},\qquad
N(z)=\int_{-\infty}^{z}\phi(u)\,du=\frac12\left[1+\operatorname{erf}\left(\frac z{\sqrt2}\right)\right].
$$

Then

$$
\boxed{\frac{dN(z)}{dz}=\phi(z)},\quad
\boxed{\phi'(z)=-z\phi(z)},\quad
N(-z)=1-N(z),\quad\phi(-z)=\phi(z).
$$

Higher derivatives are

$$
N''(z)=-z\phi(z),\qquad \phi''(z)=(z^2-1)\phi(z),\qquad
\phi'''(z)=-(z^3-3z)\phi(z).
$$

With **probabilists'** Hermite polynomials $He_n$,

$$
\phi^{(n)}(z)=(-1)^n He_n(z)\phi(z),\qquad
He_n(z)=(-1)^ne^{z^2/2}\frac{d^n}{dz^n}e^{-z^2/2}.
$$

**The requested $dN(d_1)/dd_1$ demonstration:**

$$
\frac{dN(d_1)}{dd_1}=\phi(d_1),\qquad
\frac{\partial N(d_1)}{\partial S}=\phi(d_1)\frac{\partial d_1}{\partial S}.
$$

Do not confuse the derivative with respect to the **argument** $d_1$ with the derivative with respect to the **spot** $S$. The notebook differentiates both and asserts their relationship symbolically.

### J.5 Gaussian integrals: derive the pricing engine from one square

Let $Z\sim N(0,1)$. Complete the square inside $e^{tZ}\phi(Z)$:

$$
e^{tz}\phi(z)=e^{t^2/2}\phi(z-t).
$$

Integrating gives the fundamental identities

$$
\boxed{\mathbb E[e^{tZ}]=e^{t^2/2}},\qquad
\boxed{\mathbb E[e^{tZ}\mathbf1_{\{Z>a\}}]=e^{t^2/2}N(t-a)}.
$$

And, for the lower tail,

$$
\mathbb E[e^{tZ}\mathbf1_{\{Z\le a\}}]=e^{t^2/2}N(a-t).
$$

Differentiate the moment-generating function in $t$ to generate moments:

$$
\mathbb E[Ze^{tZ}]=te^{t^2/2},\qquad
\mathbb E[Z^2e^{tZ}]=(1+t^2)e^{t^2/2}.
$$

For $X\sim N(\mu,v)$ with $v>0$,

$$
\boxed{\mathbb E[e^{tX}\mathbf1_{\{X>a\}}]=e^{t\mu+t^2v/2}N\left(\frac{\mu+tv-a}{\sqrt v}\right).}
$$

**Plain English.** Weighting a normal density by an exponential does not destroy its Gaussian shape. It shifts its center and multiplies its total weight. That is why many seemingly exotic terminal-payoff integrals collapse to normal CDFs.

**Special cases:** $\int_a^\infty z\phi(z)dz=\phi(a)$ and $\int_a^\infty z^2\phi(z)dz=a\phi(a)+N(-a)$. The notebook verifies these by symbolic differentiation or independent numerical quadrature.

### J.6 Black–Scholes: every $d_1,d_2$ derivative exposed

Under the domestic risk-neutral measure with constant deterministic $r,q,\sigma$,

$$
dS_t=(r-q)S_tdt+\sigma S_tdW_t^{\mathbb Q},\qquad
S_T=S\exp\left[(r-q-\tfrac12\sigma^2)T+\sigma\sqrt T Z\right].
$$

Set

$$
d_1=\frac{\ln(S/K)+(r-q+\sigma^2/2)T}{\sigma\sqrt T},\qquad
d_2=d_1-\sigma\sqrt T.
$$

Their exact partial derivatives are

$$
\begin{aligned}
\partial_Sd_1=\partial_Sd_2&=\frac1{S\sigma\sqrt T},\\
\partial_Kd_1=\partial_Kd_2&=-\frac1{K\sigma\sqrt T},\\
\partial_\sigma d_1&=-\frac{d_2}{\sigma},&\partial_\sigma d_2&=-\frac{d_1}{\sigma},\\
\partial_rd_1=\partial_rd_2&=\frac{\sqrt T}{\sigma},&
\partial_qd_1=\partial_qd_2&=-\frac{\sqrt T}{\sigma},\\
\partial_Td_1&=-\frac{d_2}{2T}+\frac{r-q}{\sigma\sqrt T},&
\partial_Td_2&=-\frac{d_1}{2T}+\frac{r-q}{\sigma\sqrt T}.
\end{aligned}
$$

**Check the time variable.** Here $T$ is **remaining maturity**. Calendar-time Theta at a fixed expiry is $\Theta=\partial_tV=-\partial_TV$ when the remaining independent inputs are fixed. An evolving smile or curve needs a separately specified total time derivative.

The Gaussian density cancellation identity is

$$
\boxed{Se^{-qT}\phi(d_1)=Ke^{-rT}\phi(d_2).}
$$

To prove it, use $d_1^2-d_2^2=2\ln(S/K)+2(r-q)T$, then divide the two densities. The notebook checks the ratio exactly and uses the identity to reduce long derivatives to short Greeks.

### J.7 From the price to the Greeks, not the other way around

For European options with matching inputs,

$$
C=Se^{-qT}N(d_1)-Ke^{-rT}N(d_2),\qquad
P=Ke^{-rT}N(-d_2)-Se^{-qT}N(-d_1).
$$

Product rule and the density cancellation identity yield

$$
\begin{aligned}
\Delta_C&=e^{-qT}N(d_1),&\Delta_P&=e^{-qT}(N(d_1)-1),\\
\Gamma&=\frac{e^{-qT}\phi(d_1)}{S\sigma\sqrt T},&
\mathcal V&=Se^{-qT}\phi(d_1)\sqrt T,\\
\mathrm{Vanna}&=-e^{-qT}\phi(d_1)\frac{d_2}{\sigma},&
\mathrm{Vomma}&=\mathcal V\frac{d_1d_2}{\sigma},\\
\mathrm{Speed}&=-\frac\Gamma S\left(1+\frac{d_1}{\sigma\sqrt T}\right),&
\mathrm{Zomma}&=\frac\Gamma\sigma(d_1d_2-1).
\end{aligned}
$$

**Vega–Gamma checksum:** $\boxed{\mathcal V=S^2\sigma T\Gamma}$. **Vanna checksum:** $\partial_\sigma\Delta=\partial_S\mathcal V$ for smooth prices. The notebook checks both routes independently.

For deterministic rates, the call's **calendar-time** Theta is

$$
\Theta_C=-\frac{Se^{-qT}\phi(d_1)\sigma}{2\sqrt T}+qSe^{-qT}N(d_1)-rKe^{-rT}N(d_2).
$$

The put has

$$
\Theta_P=-\frac{Se^{-qT}\phi(d_1)\sigma}{2\sqrt T}-qSe^{-qT}N(-d_1)+rKe^{-rT}N(-d_2).
$$

The domestic-rate Rho and dividend-yield sensitivity of the call are

$$
\rho_C=KT e^{-rT}N(d_2),\qquad \partial_q C=-STe^{-qT}N(d_1).
$$

**Units:** Vega above is per $1.00$ change in decimal volatility; a one-percentage-point volatility bump is $0.01\mathcal V$ to first order. A Greek is a local derivative, not a guarantee for a large shock.

### J.8 Strike derivatives reveal digital payoffs and terminal probabilities

For a smooth arbitrage-free call surface under deterministic discounting,

$$
C(K,T)=e^{-rT}\int_K^\infty(s-K)p_T(s)ds.
$$

Differentiate under the integral, noting that the lower-bound term vanishes because $s-K=0$ at $s=K$:

$$
\boxed{\partial_KC=-e^{-rT}\mathbb Q(S_T>K)},\qquad
\boxed{\partial_{KK}C=e^{-rT}p_T(K)}.
$$

**Financial meaning.** A negative strike slope is the price of a cash digital with a minus sign; positive strike curvature reveals the discounted terminal density (Breeden–Litzenberger). The market implied-volatility smile must be included when differentiating a fitted market call surface; holding implied volatility fixed produces only the flat-vol model density. The notebook derives a digital from a symbolic call and compares it with a direct terminal probability.

### J.9 A symbolic payoff factory: create exact formulas from finite exponential sums

Here is our genuinely useful formula-construction engine. Suppose log terminal price $X=\ln S_T\sim N(\mu,v)$ and a terminal payoff on a finite union of intervals is

$$
g(e^X)=\sum_{j=1}^m\sum_{n=0}^{n_j}a_{jn}e^{nX}\mathbf1_{\{\ell_j<X\le u_j\}}.
$$

The endpoints may be infinite. Define

$$
M_n(\ell,u)=e^{n\mu+n^2v/2}\left[
N\left(\frac{u-\mu-nv}{\sqrt v}\right)-
N\left(\frac{\ell-\mu-nv}{\sqrt v}\right)
\right].
$$

Then, with deterministic discounting,

$$
\boxed{V=e^{-rT}\sum_{j,n}a_{jn}M_n(\ell_j,u_j).}
$$

**Why this is powerful:** every term is a shifted Gaussian integral. You can assemble cash digitals, asset digitals, calls, puts, call spreads, capped calls, power payoffs and polynomial-in-spot payoffs on chosen price bands. This is an **exact formula for the stated lognormal terminal model**, not a universal formula for arbitrary contracts. Piecewise payoffs need carefully specified endpoint conventions; continuous lognormal laws assign zero probability to any fixed threshold.

**Worked new contract, an original classroom design:** A *capped, bonus-bearing call* pays

$$
g(S_T)=\min((S_T-K)^+,L)+B\mathbf1_{\{S_T>U\}},\quad L>0,\ U>0.
$$

Because $\min((s-K)^+,L)=(s-K)^+-(s-K-L)^+$,

$$
\boxed{V=C(S,K)-C(S,K+L)+Be^{-rT}N(d_2(U)).}
$$

The last term uses $d_2$ computed with strike $U$. This is a **newly assembled payoff formula**, not a claim that the building blocks are historically new. The notebook independently integrates the original payoff against the lognormal density and compares it with the decomposed formula.

**A second construction:** a *power-call above threshold* $g(S_T)=S_T^p\mathbf1_{\{S_T>K\}}$ has

$$
\boxed{V_p=e^{-rT}e^{p\mu+p^2v/2}N\left(\frac{\mu+pv-\ln K}{\sqrt v}\right),}
$$

for any real $p$ for which the payoff is defined and the expectation is finite (all real $p$ under the lognormal model with $K>0$). Setting $p=0$ recovers a digital, $p=1$ an asset-or-nothing claim. This is a family of exact lognormal formulas that readers can explore symbolically.

### J.10 Upgrade the payoff factory: continuous barriers require killed, not terminal, densities

Let $H<S$ be a **continuously monitored** lower knock-out, with zero rebate. In log-distance coordinates,

$$
x=\ln(S/H)>0,\qquad Y_T=\ln(S_T/H),\qquad
\mu_B=r-q-\sigma^2/2.
$$

The killed density for $y>0$ is

$$
\boxed{p^H(T,x,y)=\frac1{\sigma\sqrt{2\pi T}}\left[
 e^{-(y-x-\mu_BT)^2/(2\sigma^2T)}-
 e^{-2\mu_Bx/\sigma^2}e^{-(y+x-\mu_BT)^2/(2\sigma^2T)}\right].}
$$

This density is a **subprobability** density. Integrating it over $y>0$ gives survival, not one. Define $v=\sigma^2T$, $m_+=x+\mu_BT$, $m_-=-x+\mu_BT$, and $w=e^{-2\mu_Bx/\sigma^2}$. For any real $p$ and $a\ge0$, define

$$
Q_p(m,a)=e^{pm+p^2v/2}N\left(\frac{m+pv-a}{\sqrt v}\right).
$$

Then the exact **surviving power moment** is

$$
\boxed{\mathbb E[S_T^p\mathbf1_{\{\tau_H>T,\,Y_T>a\}}]
=H^p\left[Q_p(m_+,a)-wQ_p(m_-,a)\right].}
$$

For a continuously monitored down-and-out call, take $a=\max(0,\ln(K/H))$ and subtract the strike-weighted surviving probability:

$$
\boxed{C_{DO}=e^{-rT}\left\{H[Q_1(m_+,a)-wQ_1(m_-,a)]-K[Q_0(m_+,a)-wQ_0(m_-,a)]\right\}.}
$$

**Important regime:** if $K<H$, every surviving terminal price exceeds $K$, so the lower integration boundary is $H$, not $K$. This formula handles both cases via $a=\max(0,\ln(K/H))$. If $S\le H$ at inception, the continuously monitored zero-rebate knock-out is already dead and its value is zero. The notebook checks the exact formula against independent numerical integration of the killed density.

**New barrier-payoff family:** replace the $H Q_1$ term by $H^pQ_p$ to price a continuously monitored down-and-out power digital, and combine such moments to build capped or band-limited barrier payoffs. This extension is **exact only under constant-coefficient GBM and continuous lower monitoring**. A payoff at first hit needs the first-passage density, not merely this terminal killed kernel.

### J.11 First passage and Brownian bridges: symbolic probability meets the path

For $X_t=x+\mu t+\sigma W_t$, $x>0$, with $\tau_0=\inf\{t:X_t\le0\}$,

$$
\mathbb Q(\tau_0\le T)=N\left(\frac{-x-\mu T}{\sigma\sqrt T}\right)+e^{-2\mu x/\sigma^2}N\left(\frac{-x+\mu T}{\sigma\sqrt T}\right).
$$

Its first-hit density is

$$
\boxed{f_{\tau_0}(t)=\frac{x}{\sigma\sqrt{2\pi t^3}}\exp\left[-\frac{(x+\mu t)^2}{2\sigma^2t}\right],\quad t>0.}
$$

The density may integrate to less than one when drift points away from the wall. The notebook checks $-\partial_T\Pr(\tau_0>T)=f_{\tau_0}(T)$ numerically and integrates the killed density to match survival.

Conditional on two positive log-distances $x,y$ over interval $\Delta t$, the **constant-coefficient Brownian** survival probability is

$$
\boxed{\Pr(\text{no hit}\mid x,y)=1-\exp\left(-\frac{2xy}{\sigma^2\Delta t}\right).}
$$

For small exponent, evaluate it with `-numpy.expm1(-2*x*y/(sigma*sigma*dt))`. This is exact for the stated Brownian bridge, not for a generic SABR, local-volatility or jump model. The notebook verifies the killed/free density ratio against the bridge formula.

### J.12 Itô calculus: why a second derivative appears in pricing

For $dX_t=b(t,X_t)dt+a(t,X_t)dW_t$ and smooth $f(t,x)$,

$$
df=(f_t+bf_x+\tfrac12a^2f_{xx})dt+af_xdW_t.
$$

The informal multiplication table $(dW)^2=dt$, $dt\,dW=0$, $(dt)^2=0$ encodes **quadratic variation**, not ordinary infinitesimal arithmetic. For $f(S)=\ln S$, $f_S=1/S$ and $f_{SS}=-1/S^2$ give

$$
d\ln S_t=(r-q-\tfrac12\sigma^2)dt+\sigma dW_t^{\mathbb Q}.
$$

The associated zero-rebate barrier pricing PDE in the alive region $S>H$ is

$$
V_t+(r-q)SV_S+\tfrac12\sigma^2S^2V_{SS}-rV=0,
\quad V(t,H)=0,\quad V(T,S)=g(S)\ (S>H).
$$

**Decoder:** $V_t$ is calendar-time derivative, $V_S$ Delta, $V_{SS}$ Gamma. The boundary kills the **contract**, not the underlying. The notebook uses SymPy to verify the log-price derivative and the vanilla Black–Scholes PDE residual, numerically at multiple parameter sets.

### J.13 Symbolic differentiation is not a universal closed-form solver

SymPy can differentiate, integrate certain expressions, simplify, solve algebraic equations, expand series and manipulate symbolic matrices. It cannot automatically supply a missing first-passage law, justify an interchange of infinite sums, establish a unique risk-neutral measure, prove an unverified market model or turn an arbitrary two-factor absorbing PDE into a closed form. An unevaluated `Integral`, `Derivative` or `RootOf` is a **representation**, not necessarily an explicit analytical price.

**Safe workflow for proposed formulas:** (i) inspect domains ($S,K,H,T,\sigma>0$); (ii) write all piecewise branches; (iii) check payoff at maturity; (iv) check barrier boundary; (v) check $H\downarrow0$ or other justified limiting cases; (vi) compare a separate integral/solver; (vii) test Greeks against finite differences away from kinks; (viii) state where the formula is exact. New algebraic combinations of known payoffs are not automatically new discoveries in the research literature.

### J.14 Taylor, asymptotics, sensitivity and numerical error

For smooth $f$,

$$
f(x+h)=f(x)+hf'(x)+\frac{h^2}{2}f''(x)+\frac{h^3}{6}f'''(x)+O(h^4).
$$

Central first and second differences are

$$
f'(x)=\frac{f(x+h)-f(x-h)}{2h}+O(h^2),\qquad
f''(x)=\frac{f(x+h)-2f(x)+f(x-h)}{h^2}+O(h^2).
$$

Fourth-order five-point stencils are

$$
f'(x)=\frac{-f(x+2h)+8f(x+h)-8f(x-h)+f(x-2h)}{12h}+O(h^4),
$$

$$
f''(x)=\frac{-f(x+2h)+16f(x+h)-30f(x)+16f(x-h)-f(x-2h)}{12h^2}+O(h^4).
$$

**Caution:** the stated orders require enough smooth derivatives and controlled numerical evaluation. Smaller $h$ can magnify roundoff and solver noise. A spot bump crossing a knockout wall mixes the alive and dead branches; use boundary-aware one-sided differences and check convergence. The notebook demonstrates a bump-size sweep against analytic Delta/Gamma.

### J.15 The formula laboratory as a model-validation instrument

Each symbolic claim should have at least one of these checks: **exact simplification to zero; independent numerical quadrature; independent finite-difference derivative; limiting case; payoff decomposition; boundary test; put–call/in–out parity; dimensional consistency.** No single check is sufficient for all products. Keep the notebook outputs and failure trace if a test fails.

**The notebook's teaching experiments:**

1. Differentiate $N(d_1)$ with respect to its argument, spot and volatility.
2. Derive higher Gaussian derivatives and Hermite identities.
3. Generate Gaussian moments by differentiation and completing the square.
4. Derive and independently test $d_1,d_2$ partial derivatives.
5. Derive Delta, Gamma, Vega, Vanna, Vomma, Speed, Zomma and Theta.
6. Prove density cancellation and Vega–Gamma identities.
7. Recover digital prices and the strike-density relation.
8. Build a capped bonus call from simpler claims and integrate the raw payoff independently.
9. Construct a power-digital family from truncated lognormal moments.
10. Build continuously monitored down-and-out calls and power digitals from killed Gaussian moments.
11. Verify reflection, first passage, bridge survival and absorbing-boundary conditions.
12. Test the Black–Scholes PDE residual and finite-difference Greek convergence.
13. Explore symbolic series and demonstrate why a new payoff formula needs model-specific validation.

### J.16 A reader's research challenge: invent responsibly

Design a payoff with **three cashflow rules**: (i) a capped call, (ii) a cash bonus above a second threshold, and (iii) a lower continuously monitored knock-out. Translate the first two into lognormal truncated moments. For the third, **replace every unrestricted Gaussian moment with the corresponding killed moment**, then independently integrate the full killed density times the original piecewise payoff. If both routes agree and the boundary/limits hold, you have derived an exact analytical formula for your specified GBM contract. Whether the contract or formula is genuinely novel requires a separate literature search; the notebook does not claim priority.

**Optional research beyond this appendix:** stochastic discounting under Hull–White, curved boundaries, double barriers, SABR/Heston mixed derivatives, Parisian occupation transforms, Laplace-resolvent inversions, and symbolic asymptotic corrections. These are excellent next experiments, but their existence is not a promise that SymPy can solve their absorbing boundary problems in closed form.

### J.17 Bibliography and cross-reading

- Haug, E. G. (2007). *The Complete Guide to Option Pricing Formulas*, 2nd ed. McGraw-Hill. ISBN 9780071389976. Formula-dictionary reference and inspiration, not reproduced text.
- Black, F., and Scholes, M. (1973). *The Pricing of Options and Corporate Liabilities*. *Journal of Political Economy* 81(3), 637–654. DOI: 10.1086/260062.
- Merton, R. C. (1973). *Theory of Rational Option Pricing*. *Bell Journal of Economics and Management Science* 4(1), 141–183. DOI: 10.2307/3003143.
- Breeden, D. T., and Litzenberger, R. H. (1978). *Prices of State-Contingent Claims Implicit in Option Prices*. *Journal of Business* 51(4), 621–651. DOI: 10.1086/296025.
- Reiner, E., and Rubinstein, M. (1991). *Breaking Down the Barriers*. *Risk* 4(8), 28–35.
- Karatzas, I., and Shreve, S. E. (1991). *Brownian Motion and Stochastic Calculus*, 2nd ed. Springer.
- Shreve, S. E. (2004). *Stochastic Calculus for Finance II: Continuous-Time Models*. Springer.
- Glasserman, P. (2004). *Monte Carlo Methods in Financial Engineering*. Springer.
- SymPy Development Team. *SymPy documentation*: https://docs.sympy.org/latest/index.html (software documentation; version-specific behaviour must be checked).
- NumPy Developers. *NumPy documentation*: https://numpy.org/doc/stable/ (numerical implementation reference).

**Cross-references:** Appendix F for the broader mathematical toolbox, Appendix G for the glossary, Appendix H for guided reading, Appendix I for Laplace/contour methods, Chapters 3–9 for barrier survival, Chapter 13 for Dupire, Chapters 14 and 20 for SABR, Chapter 25 for rates, and Chapter 26 for numerical Greeks.

> **Final lesson:** SymPy is a tireless algebra assistant, not a risk-neutral measure, a theorem prover for every assumption, or a substitute for independent pricing verification. We can use it to invent combinations, uncover identities and expose mistakes. The Brownian rabbit still insists that we check the wall.
