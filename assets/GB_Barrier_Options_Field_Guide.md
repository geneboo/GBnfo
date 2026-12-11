**First Edition | Mathematical Integrity & Research Transparency**

This independently developed work brings together established analytical results, original mathematical explorations, and advanced computational approaches to barrier-option pricing. Foundational GBM identities have undergone independent verification, while more advanced implementations, including SABR, Hull–White one-factor (HW1F) Volterra methods, and numerical PDE/Fourier engines, are presented with their underlying assumptions, numerical limitations, and outstanding validation considerations explicitly documented.

Computational experiments and accompanying notebooks provide reproducible evidence for the cases examined, rather than universal guarantees of accuracy across every model or market condition. Readers are encouraged to question assumptions, reproduce results, investigate numerical discrepancies, and explore alternative approaches.

Mathematical integrity is an ongoing discipline, not a declaration of perfection. Detailed verification records, known limitations, and areas for further investigation are documented in `FIRST_EDITION_QA_REPORT.md`.

# Through the Looking-Glass: A Barrier Options Field Guide

#### by Gene Boo

### From Brownian reflection, first-passage densities and double barriers to Brownian bridges, killed-kernel quadrature, Leisen–Reimer lattices, Hull–White, Dupire local vol, SABR/LSV, FFT/COS methods, LMM/G2++/HJM/Cheyette models, Greeks/static replication, and structured-product validation.

### We start with an innocent little barrier option, follow a Brownian rabbit down the mathematical rabbit black-hole, and suddenly we're having tea with Itô, arguing with Girsanov, and asking the Cheshire Cat to explain Wiener–Hopf factorization.

And somehow, by the end, the madness makes mathematical sense. That's the spirit we should preserve throughout the book: rigorous mathematics, whimsical curiosity, and absolutely no tolerance for unexplained magic.

**The rabbit hole is much deeper than barrier survival.** We begin with an innocent down-and-out call, but a single question, *what is the probability-weighted value of the cashflows promised by this contract?*, soon leads us through school algebra, completing the square, Gaussian expectations, Brownian motion, Itô calculus, Girsanov, Radon–Nikodym derivatives and changes of numeraire. Following that question takes us through Merton's reflection principle, Rubinstein–Reiner formulas, first passage and occupation times, killed densities, Feynman–Kac, Green functions, Laplace transforms, Bromwich contours, branch cuts and Wiener–Hopf factorisation. It then opens into Dupire local volatility, SABR and stochastic-local volatility, Heston, Bates and rough volatility, multi-asset correlation, Parisian excursions, and the full numerical workshop of quadrature, Monte Carlo, finite differences, FFT and COS methods. The barrier is our recurring example, **not the boundary of the reader's education**. Each tunnel introduces tools that belong to a much larger world of stochastic finance.

**And the rabbit keeps going into the interest-rate universe.** Hull–White, LGM and LGM2F, G2++, the LIBOR Market Model and modern RFR market models lead naturally into HJM, generalized Cheyette, bond reconstruction, forward measures, swaption calibration and barriers written on rates, bonds and swaps. From there we encounter autocallables, lizard features, KIKO structures, coupon memory, market conduct and model risk. The same humble expectation sits beneath all of them: specify the cashflow, choose the appropriate pricing measure and numeraire, understand the stochastic journey, then calculate and verify its value. Along the way, the companion notebook shows why modelling is both an art and a science. A theorem may be exact while its first numerical implementation is disastrously wrong; positivity may not imply convergence, and a beautiful-looking answer may fail the simplest independent benchmark. We keep those failures, the hair-pulling and the changes of approach in the story because that is how quantitative research really works. Our aim is not to memorise a catalogue of formulas, but to follow the Brownian rabbit through every tunnel until the mathematics, the implementation and the evidence begin to make sense together.

### The Great Quant Unmasking: A Big Box of Mathematical LEGO

Let's take the mystique out of quantitative finance, one Greek letter at a time. The impressive names are real, the research deserves proper credit, and the difficult theorems deserve respect. But intimidating vocabulary should never be mistaken for an explanation. Most of our journey begins with a small set of mathematical LEGO bricks: **states** (what matters now), **rates of change** (how those states evolve), **probability-weighted expectations** (what might happen and how much it counts), **cashflows** (what the contract pays), **discounting and numeraires** (how we compare money at different times), and **boundaries or decisions** (when the rules change). The sophistication comes from assembling these bricks carefully, proving that they fit, and checking whether our numerical construction actually stands up.

Here is our cheeky, deliberately simplified translation guide. Each one is an invitation to learn the real derivation, **not a substitute for its assumptions or proof**:

#### A Little Taste of the Mathematical Wonderland Ahead

Before we begin, let's meet a few of the mathematical creatures lurking further down the rabbit hole. Some are friendly, some are mischievous, and a few have been known to frighten perfectly respectable mathematicians.

Don't worry if their names mean absolutely nothing to you yet. That's precisely why we're here. Every one of these ideas began with somebody trying to solve a problem that the mathematics they already knew couldn't quite handle.

- **Delta?** A slope! Just ordinary differentiation wearing a financial hat. If an option's value is $V$ and the underlying price is $S$, then $\Delta=\partial V/\partial S$ tells us approximately how much the option's value changes when the underlying moves by one unit. It's the speedometer of option pricing.

- **Gamma?** The acceleration of that slope. Differentiate Delta again: $\Gamma=\partial^2V/\partial S^2$. If Delta tells us how fast the option price changes, Gamma tells us how quickly that sensitivity itself changes. Yes, even slopes have slopes!

- **Vega?** How much the option price responds when volatility changes: $\mathrm{Vega}=\partial V/\partial\sigma$. A measure of how much our option cares about the market becoming more or less turbulent.

- **Vanna?** How Delta changes when volatility changes, or how Vega changes when spot changes:

  $$
  \mathrm{Vanna}
  =
  \frac{\partial^2V}{\partial S\,\partial\sigma}
  $$

  When the relevant mixed derivatives are continuous, $\partial_\sigma\Delta=\partial_S\mathrm{Vega}$. Another chain-rule adventure!

- **Volga (Vomma)?** How Vega itself changes as volatility changes:

  $$
  \mathrm{Volga}
  =
  \frac{\partial^2V}{\partial\sigma^2}
  $$

  Apparently, even volatility sensitivity needs its own sensitivity.

- **Charm?** How Delta changes as time passes. A reminder that an option's hedge can move even when the underlying price doesn't. Watch the sign convention: some practitioners differentiate with respect to calendar time, others with respect to time remaining.

- **Itô's lemma?** The familiar chain rule, with an extra curvature correction because Brownian motion has quadratic variation. The missing LEGO brick is $(dW)^2=dt$ in Itô shorthand. Ordinary calculus meets a rather extraordinary random walk.

- **Black–Scholes?** Random price movements combined with replication and no-arbitrage valuation, under specific market and model assumptions. Not a magical formula that prices every contract, but an extraordinarily useful starting point.

- **Risk-neutral pricing?** A clever change of probability weights that lets us value suitably discounted future cashflows consistently with no-arbitrage. It does **not** mean investors suddenly become indifferent to risk in real life.

- **Martingales?** Mathematical fair games. Given everything we know today, the expected future value of a martingale equals its present value, provided the necessary integrability conditions hold. In finance, the appropriately discounted price of a traded asset is a martingale under a suitable pricing measure.

- **Markov processes?** Processes whose future conditional behaviour depends on their present state rather than the entire route taken to get there. But beware: a Markov underlying can support a path-dependent option. The stock may forget its history even when the contract remembers every barrier it touched!

- **First-passage time?** The first moment our wandering price touches a forbidden boundary:

  $$
  \tau_H
  =
  \inf\{t\geq0:S_t\leq H\}
  $$

  This is where the journey becomes just as important as the destination.

- **Brownian reflection?** A wonderfully clever mirror trick for counting continuous paths that touch a boundary, exact under its stated Brownian assumptions. Sometimes the easiest way to count surviving paths is to subtract the paths that shouldn't have survived.

- **Brownian bridges?** What might have happened between two observed prices? Just because the price was above the barrier on Monday and Tuesday doesn't mean it stayed above the barrier on Monday night. Brownian bridges help us account for those invisible crossings.

- **Feynman–Kac?** Two connected ways of solving a problem: average appropriately discounted future payoffs, or solve the associated backward differential equation with the correct terminal and boundary conditions. Probability and calculus turn out to be speaking different dialects of the same language.

- **Partial Differential Equations (PDEs)?** Equations describing how a quantity changes across several directions, such as price and time. Instead of simulating thousands of possible futures, we can sometimes solve for the option's value everywhere at once.

- **Green functions?** Mathematical impulse responses. Imagine dropping one tiny pebble into a pond and studying how its ripples spread. A Green function tells us how a mathematical system responds to a concentrated disturbance.

- **Killed transition densities?** Ordinary probability distributions with all paths that have touched a forbidden boundary removed. Nobody is actually being killed, thankfully. Only the mathematical paths are!

- **Volterra integral equations?** Equations in which the unknown quantity appears inside an integral over earlier times. They look as though the mathematics has suddenly developed a memory:

  $$
  f(t)
  =
  g(t)
  +
  \int_0^t K(t,s)f(s)\,ds
  $$

  Here, $f(t)$ is the unknown quantity, $g(t)$ is a known contribution, and $K(t,s)$ describes how an earlier contribution at time $s$ enters the equation at time $t$.

  **But wait! Doesn't that contradict the Markov property?**

  Not at all! A Volterra equation can reconstruct today's first-passage probabilities by adding contributions from all possible *earlier first-hitting times*. The equation remembers earlier contributions to the calculation, even when the underlying stochastic process itself remains perfectly Markovian.

  Mathematical memory and physical memory are not necessarily the same thing. We'll discover why.

- **Laplace transforms?** A way of converting a difficult problem involving time into another problem involving a new variable, often making derivatives and convolutions easier to handle:

  $$
  \mathcal L\{f\}(s)
  =
  \int_0^\infty e^{-st}f(t)\,dt
  $$

  Think of it as translating a difficult mathematical sentence into a language where the answer is easier to find.

- **Bromwich inversion?** The journey back from Laplace-transform space to ordinary time. Unfortunately, our return ticket sometimes takes us through the complex-number plane!

- **Contour integration?** Integration along a path through the complex plane. Instead of travelling along the ordinary number line, we wander through a two-dimensional landscape of real and imaginary numbers.

- **Residues?** Special contributions associated with isolated singularities of complex functions. The residue theorem can turn certain intimidating contour integrals into sums of surprisingly manageable terms.

- **Branch cuts?** Mathematical seams introduced when multi-valued complex functions, such as logarithms and square roots, need a consistent branch. Ignore these seams during contour deformation and the answer may be spectacularly wrong.

- **Fourier transforms?** Another mathematical translator. They decompose functions into oscillatory components, turning some difficult operations into simple multiplication.

- **FFT?** The Fast Fourier Transform, an algorithm for computing discrete Fourier transforms efficiently. Very fast indeed, but speed doesn't automatically make an incorrect barrier model correct!

- **Wiener–Hopf?** Factorise suitable random-process transforms to understand maxima, minima and first-passage events. The factorisation theorem and inversion conditions matter. A powerful tool for understanding what happens when random paths encounter boundaries.

- **Local volatility?** What if volatility isn't one fixed number? Suppose we observe option prices across many strikes and maturities. By studying how those prices change across strikes and time, Dupire's framework lets us infer an instantaneous volatility function:

  $$
  \sigma_{\mathrm{loc}}(S,t)
  $$

  It's like giving every location on the price-and-time map its own weather forecast.

  The map might be represented by tables, interpolation, splines or parameterised functions. But remember

And the LEGO box doesn't stop there: **Breeden–Litzenberger** turns strike derivatives into risk-neutral terminal probabilities; **Dupire** connects strike curvature and forward probability flow to a local-volatility diffusion; **LGM/LGM2F and G2++** use Gaussian rate factors to build bond prices; **LMM and RFR market models** express rates through appropriate forward-looking states and numeraires; **Laplace, contour integration, COS and FFT** change the mathematical representation to make otherwise awkward expectations computable. The barrier remains our recurring example, not the boundary of our education.

**Our teaching promise:** everyday intuition first, then the school-level algebra, then every intermediate mathematical step, then the financial meaning, then executable code, then an independent benchmark. No unexplained “it can easily be shown.” No treating a good-looking numerical output as proof. And no villainous PhDs: we credit the researchers who built these tools. **The villain is unnecessary obscurity.** A failed numerical experiment is not shameful; silently hiding the failure is. No PhD required to begin, just curiosity, calculus, probability, and a bloody big box of Math LEGO. The hair-pulling begins when the LEGO castle meets floating-point arithmetic, boundary conditions and model risk. That's part of the adventure too.

**Author: Gene Boo | 2012, 2017, 2018, 2023, 2024, 2025, 2026**

**Expanded, derivation-led edition.** This little math-venture began rather innocently. I originally hand-wrote my re-derivations of Merton's down-and-out (D-O) barrier option formula and the Rubinstein–Reiner formulae for various barrier options, hoping they might be useful to some of my juniors at work. Unfortunately, my handwriting is rather spectacularly awful. So, I transcribed the stuff into LaTeX and one thing led to another. A few equations became a few explanations (mainly to remind myself), which became more derivations, more numerical examples - and advanced approaches, and eventually... **tada! Here we are.** I ain't no mathematician - just a hobbyist coder who knows a purty thing or 2 on stoch finance, derivatives, econometrics and optimization - so everything here's just for my personal learning and souvenir. Any losses due to implementations of stuff in this otherwise shady paper - that's on you. 😁 Yes I won't be held liable for anything.

**A hobbyist coder's rigorous, occasionally cheeky mathematical compendium.**

**Audience:** Curious minds and adventurous laypersons; hobbyist coders and self-taught enthusiasts like yours truly; budding quantitative analysts, aspiring quants, and fresh-faced model validators finding their feet in the industry; university students and ambitious 17-year-old A-Levelers eager to venture into the fascinating world of quantitative finance; and anyone armed with a little calculus, a healthy dose of curiosity, and the determination to understand not just what the formulae say, but **why they work, where they come from, and how to derive them from first principles**. No PhD required, just patience, healthy curiosity, and a delirious affection for mathematics.

## Contents

1. Contract language and a symbol decoder
2. Black–Scholes, Itô's lemma and the log-price trick
3. Reflection and the absorbing density
4. Gaussian payoff integrals and the complete single-barrier family
5. Double barriers: the hall of infinite mirrors
6. First-passage distributions, flux and rebates
7. Moving barriers and when reflection survives
8. Brownian bridges: exact conditional crossing probabilities
9. Bridge Monte Carlo, variance reduction and double-barrier bridges
10. Binomial trees, CRR, Leisen–Reimer and hybrid bridge weights
11. Killed-transition quadrature, spectral solutions and error control
12. Hull–White one-factor interest-rate barriers
13. Dupire local volatility and its absorbing PDE
14. SABR stochastic volatility and semi-analytical routes
15. FX, equity, commodity and rates market conventions
16. Fourier/FFT, quadrature, cubature and computational strategy
17. Model validation, traps, numerical tests and limitations
18. References and further reading
19. Hull–White: implemented 1D PDE, MC and first-passage prototype
20. SABR: implemented 2D PDE and bridge-corrected MC
21. Benchmark interpretation and accuracy boundaries
22. Gaussian and product-integration quadrature
23. FFT, COS and moving-boundary propagation
24. LMM and compounded overnight-rate models
25. G2++, HJM, Cheyette and other rate models
26. Accuracy and speed validation
   - *Extended sections:* Analytical & Cross-Greeks (Vanna/Volga) & Static Replication (Sec 4.5); Local Stochastic Volatility (LSV) and Modern SLV Frameworks (Sec 14.5); Numerical 5-Point & AD Greeks (Sec 26.4)
   - *Appendices:*
     - Appendix A: Step-by-Step Symbolic Derivation of Down-and-Out Call Vanna — Eq. (26e)
     - Appendix B: Structured Products, Desk Playbooks, and Real-World Barrier Use Cases
     - Appendix C: A Friendly Mathematical Notation Dictionary
     - Appendix D: Guided Equation-Reading Map and Additional Validation Notes
     - Appendix E: Structured Products — Contract-First Payoff Mathematics, Worked Paths, Model Risk and Control Failures
     - Advanced Validation and Derivation Addendum
  - Appendix F: Mathematical toolbox, formula reference, and backward propagation
  - Appendix G: A–Z options, stochastic mathematics and numerical glossary
  - Appendix H: Guided reading, bibliography and self-study programme
  - Appendix I: Laplace, contour integration, Fourier/DFT/FFT and a complete three-method barrier benchmark
  - Appendix J: The Symbolic Alchemist, calculus identities, SymPy formula construction and independent validation


---

### How the chapters agree: a cross-reading contract

Each chapter uses the same valuation sequence: **legal payoff and event time (Ch. 1, App. E) → pricing measure and stochastic state (Ch. 2, 12, 14, 15, 24–25) → survival/first-passage law (Ch. 3, 5–8, 22–23) → numerical expectation (Ch. 9–11, 16, 19–20) → independent validation (Ch. 17, 21, 26)**. A reference to a later chapter is a signpost, not permission to import its assumptions without checking them. Where models disagree on path distributions despite matching vanillas, Chapter 13.2 and Appendix E explain why. For table-driven rebates and hybrid methods, use Section 16.10. For misconduct, read Appendix E.8A before interpreting the abbreviated controls in B.4 and E.8.

**Equation-reading rule:** any displayed identity must be interpreted with its local symbol definitions, measure, time variable, domain and boundary conditions. The appendices are secondary decoders, not substitutes for definitions in the derivation. Historical revision labels in the advanced modules are retained as research provenance, not claims of theorem certification.

## Learning Options from Basic till Advanced Industry Standards - Using Barrier Options

This guide is written for anyone curious enough to ask a deceptively simple question: **How do we calculate the value of a financial option when its payoff depends not only on where the market finishes, but also on what happens along the way, when those events occur, and what decisions can be made before expiry?**

You do not need to be a mathematician, a quantitative analyst, or a derivatives trader to begin. If you are around seventeen years old, have studied some advanced A-level mathematics, and are comfortable with algebra, differentiation, integration, logarithms, and basic probability, you already possess much of the foundation needed to start this journey.

The central idea behind this book is that **barrier options provide a remarkably powerful framework for learning almost the entire mathematical machinery of derivatives pricing**. What begins as a simple question about whether an asset price touches a particular level gradually opens the door to probability theory, stochastic calculus, partial differential equations, numerical analysis, complex integration, optimal stopping, and advanced financial modeling.

In other words, we are going to use barrier options as our mathematical laboratory.

### From Ordinary Options to Path-Dependent Derivatives

We begin with ordinary European calls and puts, the simplest building blocks of options pricing. From there, we introduce probability distributions, expected values, discounting, Brownian motion, and the celebrated Black–Scholes framework.

Each concept is developed progressively, explaining what the mathematics means, why it is necessary, and how it connects to a real financial contract.

We then introduce barrier options, where a seemingly small contractual condition, such as an asset price touching a specified level, transforms an ordinary terminal-payoff problem into something considerably more interesting.

A vanilla European option primarily asks:

**Where will the asset price be at expiry?**

A barrier option introduces another question:

**What happened to the asset price before expiry?**

That distinction changes almost everything.

Two price paths can begin and end at exactly the same values, yet produce entirely different barrier-option payoffs because one path touched the barrier while the other did not.

Suddenly, knowing the final price is no longer sufficient. We must understand the entire journey.

### Why Barrier Options Connect So Many Branches of Mathematics

Barrier options are particularly useful for learning quantitative finance because they force us to connect mathematical ideas that might otherwise appear unrelated.

The **reflection principle** introduces pathwise probability and explains how Brownian trajectories can be paired to calculate barrier-crossing probabilities.

**First-passage distributions** teach us about stopping times and the probability that a random process reaches a specified level for the first time.

**Brownian bridges** reveal why knowing the beginning and ending of a journey does not tell us everything that happened between them.

**Partial differential equations** describe how option values evolve across time and market states, while absorbing boundary conditions represent the termination of a contract when its barrier is triggered.

**Green's functions, resolvents, Fourier transforms, Laplace transforms, complex contour integration, and Wiener–Hopf factorization** provide alternative mathematical routes to understanding and solving these problems.

What initially looks like a collection of unrelated mathematical techniques gradually becomes a connected system of ideas.

### Time Dependency, Early Exercise, and Optimal Stopping

An equally important dimension of derivatives pricing is **time**.

Not every option waits patiently until expiry.

Some contracts can be exercised early. Others terminate automatically when particular conditions are satisfied. Some pay coupons periodically, while others accumulate missed payments or depend on how long the underlying remains above or below a specified level.

These features introduce an entirely new collection of questions:

- When can the option be exercised?
- Who has the right to exercise it?
- Is early exercise financially advantageous?
- What happens if a barrier is triggered before an exercise date?
- Does a coupon become payable before or after an autocall event?
- Does the contract remember previous observations?
- How does the value of waiting compare with the value of exercising immediately?

We therefore progress from **European options**, which have a fixed exercise date, to **American options**, which may be exercised throughout an eligible period, and **Bermudan options**, which allow exercise on specified dates.

These contracts introduce **optimal stopping**, the mathematical problem of deciding when to exercise a right to obtain the greatest possible value under the model.

Barrier options make the problem particularly interesting because exercise decisions and barrier events can interact.

For example, a Bermudan knock-out option may be exercisable on several dates, but it can disappear before the next exercise opportunity if its barrier is breached.

The pricing model must therefore account for both the probability of surviving until an exercise date and the value of exercising versus continuing.

Importantly, **early exercise and barrier termination are not the same thing**.

Early exercise generally involves a contractual decision. A knock-out event occurs automatically when its contractual conditions are met.

An autocallable introduces yet another mechanism: automatic early redemption when a specified observation condition is satisfied.

Understanding these distinctions is essential when moving from textbook options to real structured products.

### Backward Propagation: Working from the Future to the Present

One of the most powerful ideas in derivatives pricing is **backward propagation**, also called backward induction.

At first, this may seem rather strange.

How can we calculate today's option price by starting at a future date?

The answer is that the payoff at expiry is usually known as a mathematical function of the final market state, even though the actual future state is unknown.

We begin with that payoff function and work backwards through the possible market states, calculating the discounted expected continuation value at each earlier date.

For a European option, this means propagating the terminal payoff backwards until we reach today.

For an American or Bermudan option, we must also compare the value of exercising immediately with the value of continuing to hold the option.

For a barrier option, we must remove paths that have already breached the barrier.

For an autocallable, we must apply the contractual coupon, observation, and redemption rules in their correct order.

This same fundamental principle appears in several different mathematical and numerical forms:

- Binomial and trinomial trees
- Dynamic programming
- Backward Kolmogorov equations
- Feynman–Kac representations
- Finite-difference PDE solvers
- Killed transition matrices
- Quadrature and numerical integration
- Bermudan exercise algorithms
- Structured-product state machines

These are not entirely separate ideas. They are different ways of implementing closely related valuation principles.

Once we understand backward propagation, many seemingly complicated pricing algorithms become considerably easier to interpret.

### Moving Beyond Constant Volatility

As the journey progresses, we move beyond the constant-volatility assumptions of Black–Scholes into the mathematical frameworks used in professional derivatives markets.

These include:

- Dupire local volatility
- SABR and general-beta stochastic volatility
- Stochastic-local volatility (SLV/LSV)
- Heston stochastic volatility
- Bates jump-diffusion models
- Rough-volatility models
- Multi-asset and correlation-dependent models

Each model introduces additional mathematical structure to represent market behavior that a simple constant-volatility model cannot adequately describe.

However, we must also understand an important distinction:

**A model that reproduces observed vanilla-option prices does not necessarily reproduce the correct prices of path-dependent options.**

Two models may fit the same implied-volatility surface yet produce different probabilities of touching a barrier.

This is one reason barrier options are particularly valuable for understanding model risk.

They reveal differences between models that may remain hidden when examining ordinary European options alone.

### Interest Rates, Yield Curves, and More Advanced Derivatives

We also extend the discussion beyond equities and foreign exchange into interest-rate derivatives.

The guide develops frameworks such as:

- Hull–White one-factor models
- Gaussian two-factor models
- LGM and LGM2F
- Heath–Jarrow–Morton (HJM)
- Generalized Cheyette models
- Libor Market Models and related market-model frameworks

These models introduce stochastic interest rates, yield-curve dynamics, bond pricing, measure changes, numeraires, and more sophisticated forms of discounting.

They also demonstrate how barrier concepts extend beyond asset prices.

A barrier may be defined on a bond price, short rate, swap rate, CMS rate, interest-rate spread, or another financial observable.

The mathematics becomes more demanding because the monitored quantity may depend on several underlying state variables.

Nevertheless, the fundamental questions remain familiar:

**What is the contract monitoring? What causes it to terminate? What is the probability of that event? And how do we value the surviving cashflows?**

### From Mathematical Formulae to Numerical Pricing Engines

Analytical solutions are wonderful when they exist.

Unfortunately, real financial contracts are not obliged to make our mathematics convenient.

Many derivatives cannot be priced using a simple closed-form expression.

We therefore develop numerical methods including:

- Binomial and trinomial lattices
- Finite-difference methods
- Killed-kernel quadrature
- Numerical integration
- Monte Carlo simulation
- Brownian-bridge corrections
- Fourier and FFT methods
- Laplace-transform inversion
- Complex contour integration
- Volterra integral equations
- Multi-dimensional PDE methods

The objective is not merely to learn how to run these algorithms.

We want to understand **why they work, what assumptions they require, where their errors originate, and how to verify their results independently**.

A numerical answer containing twelve decimal places is not necessarily accurate.

Sometimes it is simply a very precise calculation of the wrong model.

### From Academic Mathematics to Professional Quantitative Finance

Professional quantitative finance is not simply about obtaining a number from a pricing model.

A responsible practitioner must understand:

- The precise contractual payoff
- Exercise and termination rights
- Barrier observation and fixing conventions
- Payment timing and settlement currency
- Market data and quotation conventions
- Probability measures and numeraires
- Discounting and collateral assumptions
- Model calibration and parameter stability
- Numerical convergence and implementation errors
- Hedging sensitivities and model risk
- Independent pricing verification
- Model validation and reproducibility

Accordingly, this guide introduces the disciplines needed to move from mathematical derivation towards professional quantitative analysis.

We distinguish exact mathematical identities from asymptotic approximations, numerical discretizations, empirical calibration results, and assumptions that may fail under stressed market conditions.

Our objective is to develop the mathematical understanding and validation discipline expected in professional practice, **not to suggest that reading one book automatically qualifies someone to deploy production trading models**.

### Every Formula Must Tell Its Story

Throughout the book, **we will not treat a final formula as an explanation**.

Whenever a mathematical result is introduced, our objective is to show how it is constructed, beginning with the necessary assumptions and proceeding through the intermediate algebra, calculus, probability, and stochastic reasoning.

Each important equation should be accompanied by:

1. **The problem being solved:** What question are we answering?
2. **The mathematical prerequisites:** What concepts must we understand first?
3. **The complete derivation:** How do we obtain the result, step by step?
4. **The everyday explanation:** What does the mathematics actually mean?
5. **The mathematical decoder:** What does every symbol and operation represent?
6. **A worked example:** How do we calculate something using the result?
7. **Independent verification:** How can we check whether the result is correct?
8. **Limitations and common mistakes:** Under what conditions might the result fail?

Where a theorem requires mathematics beyond the reader's current background, we introduce the necessary ideas progressively and distinguish an intuitive explanation from a rigorous proof.

A difficult equation should never become an excuse to abandon the reader.

### The Appendices: Your Mathematical Survival Kit

To support readers encountering these subjects for the first time, the appendices provide:

- Mathematical foundations and worked derivations
- Formula and symbol references
- An A–Z glossary of financial and stochastic-mathematical terminology
- Numerical examples and exercises
- Guided learning programmes
- Further reading and foundational research references

These resources are intended to be used alongside the chapters rather than read only after finishing the book.

When an unfamiliar symbol, theorem, or financial term appears, the reader should be able to find an accessible explanation and return to the derivation with a clearer understanding.

### What Should You Be Able to Do by the End?

The ultimate objective is not to memorize hundreds of formulas.

It is to develop the ability to:

- Understand and translate financial contracts into mathematical payoffs.
- Derive fundamental option-pricing relationships.
- Explain the role of probability, stochastic processes, and discounting.
- Understand how barriers introduce path dependence.
- Apply backward propagation and optimal stopping.
- Recognize how different pricing models represent market behavior.
- Implement basic numerical pricing methods.
- Validate mathematical and numerical results independently.
- Identify model assumptions, limitations, and potential sources of error.
- Approach advanced quantitative-finance research with a sound mathematical foundation.

A determined reader should eventually be able to progress from calculating the payoff of a simple European call to understanding the mathematical principles behind sophisticated path-dependent derivatives and professional pricing methodologies.

### A Final Word Before We Begin

**There is no expectation that every reader will understand every chapter on the first attempt.**

Some ideas that initially appear almost magical become surprisingly natural once their underlying principles are understood.

A reader may begin by calculating a simple call-option payoff, progress to deriving Merton's down-and-out barrier formula, and eventually understand how stochastic-volatility models, complex transforms, and numerical PDE solvers approach the same fundamental pricing problem from different directions.

And perhaps the most important lesson of all is this:

**Mathematics is not magic, even when it looks like it.**

Every formidable equation is built from smaller ideas.

Learn those ideas, understand how they fit together, and what initially resembles an impossible mathematical spell gradually becomes something you can derive with a pencil, a little patience, and a healthy suspicion of unexplained minus signs.

After all, if a simple barrier can open the door to this much mathematics, imagine what else we might discover along the way.

Welcome to the looking-glass.



# 1. What exactly are we pricing?

### 🔍 Chapter Decoder: Jargon, Intuition & Mathematical Anatomy

#### Before the Jargon: Why Does This Idea Exist?

**Meet the idea in everyday life.** Start with a cinema ticket. A normal ticket pays off if you arrive at the final screening; a barrier ticket is cancelled if you ever pass through a forbidden gate on the way. The final location cannot tell us whether that gate was crossed. This is why we need both a terminal payoff and a record of the journey.

**Build it from what we already know.** Write a vanilla call payoff as $(S_T-K)^+$. Next introduce the first-touch clock $\tau_H=\inf\{t\geq0:S_t\leq H\}$. Finally attach the survival switch $\mathbf1_{\{\tau_H>T\}}$. These are three different ideas: money at expiry, the time of an event, and whether the event occurred.

**How it fits the earlier mathematics, and what changes.** If a rebate is paid when the gate is crossed, it is a separate cashflow at $\tau_H$. A continuously watched gate and a gate inspected once a day are different contracts. Nothing about European exercise specifies how often the gate is inspected.


**The Big Picture (Plain-English Summary):**
A vanilla option only cares where the stock finishes; a barrier option adds a tripwire that cancels or activates the contract the instant it is touched. This opening chapter establishes the contract before any stochastic model is chosen. The goal is to connect the contractual question to a precise mathematical object without mistaking an approximation for an identity.

#### 1. New Jargon & Mathematical Dictionary
| Jargon / Symbol | Layman Intuition | Mathematical Definition & Role in This Chapter |
| :--- | :--- | :--- |
| **Knock-Out / Knock-In** | Knock-out removes a payoff at the first qualifying touch | Knock-out removes a payoff at the first qualifying touch; knock-in activates it. |
| **First-Passage Time (τH​)** | The first-passage stopping time is the earliest qualifying touch, not a maturity snapshot. | The first-passage stopping time is the earliest qualifying touch, not a maturity snapshot. |
| **Alive Region (D)** | The alive region is the set of admissible states before a hit. | The alive region is the set of admissible states before a hit. |
| **Rebate (R)** | A rebate is a separate cashflow with its own payment date. | A rebate is a separate cashflow with its own payment date. |
| **Monitoring Frequency** | Monitoring frequency specifies which times can trigger the event. | Monitoring frequency specifies which times can trigger the event. |

#### 2. Step-by-Step Mathematical Demystification
- **Physical / Probabilistic Intuition:** A vanilla option only cares where the stock finishes; a barrier option adds a tripwire that cancels or activates the contract the instant it is touched.
- **Reading the Core Formula Left-to-Right:** The first expression finds the first time spot touches the lower wall. The second multiplies the positive call payoff by a switch that is one only for a surviving path.
- **The #1 Practitioner & Numerical Trap:** Do not confuse European exercise at maturity with observation of the barrier only at maturity; check monitoring, touch convention, payment date, and rebate currency.

**Core mathematical anatomy (notation consistent with this chapter):**

$$
\tau_H=\inf\{t\ge0:S_t\le H\},\qquad \Pi_T=(S_T-K)^+\mathbf1_{\{\tau_H>T\}}
$$

**Symbol-by-symbol checkpoint:** Read every variable using the definitions in the dictionary above and the chapter below. Check the pricing measure, units, survival event, maturity and boundary conditions before reusing this equation in a different model.


### Reader's route through the mathematics and reproducibility labels

**Start with Appendix F.2–F.3** if algebra, probability, derivatives or stochastic calculus are unfamiliar. For every advanced chapter, use this reading loop: **(1)** identify the contract and payment date, **(2)** name the probability measure and numeraire, **(3)** derive the governing equation, **(4)** specify terminal and absorbing boundaries, **(5)** work the limiting case, and **(6)** compare with an independent numerical method. A formula that prices a terminal payoff need not price a path-dependent payoff.

**Evidence labels used in this edition:** *Identity* means an algebraic relation under stated hypotheses; *Analytical model formula* means exact for the named model and monitoring convention; *Numerical approximation* means subject to truncation/grid/Monte Carlo error; *Research demonstration* means the notebook has not established full convergence and production reliability. None of these labels replaces a complete proof or model-validation report.

**Notebook execution evidence:** the supplementary smoke-test register accompanies this edition. Twelve selected executable cells passed in one ordered Python namespace. This is **not** a clean-kernel run of all notebook cells, and 2D SABR boundary/mesh convergence remains unverified.



![A terminal payoff alone cannot reveal whether a barrier was touched earlier.](figures/payoff_terminal_vs_path.png)

*Figure: A terminal payoff alone cannot reveal whether a barrier was touched earlier.*

A European call pays $g(S_T)=(S_T-K)^+=\max(S_T-K,0)$ at maturity $T$. Here $S_T$ means the underlying price at expiry, $K$ the strike, and the superscript $+$ means “keep the positive part; otherwise pay zero.” European refers to exercise timing, **not** to how frequently the barrier is monitored.

A continuously monitored down-and-out call pays

$$\Pi_T=(S_T-K)^+\mathbf 1_{\{\tau_H>T\}},\qquad \tau_H=\inf\{t\ge0:S_t\le H\}. \tag{1}$$

**Plain English:** the call survives only if the asset never touches the lower level $H$ before or at maturity. The indicator $\mathbf1$ is a switch, equal to one when the condition holds and zero otherwise. The infimum $\inf$ is the earliest time the boundary is reached. For continuous diffusions, “touching” and “crossing” differ only in terminology for the first hit.

For upper barriers replace $S_t\le H$ with $S_t\ge H$. A double-knock-out survives only when $L<S_t<U$ throughout. A knock-in instead activates upon hitting. A zero-rebate knock-in and matching knock-out partition the vanilla payoff, giving $V_{KI}+V_{KO}=V_{vanilla}$.

### Symbol decoder

| Symbol | Meaning in ordinary English |
|---|---|
| $S_0,S_t,S_T$ | asset price now, at an intermediate time, and at expiry |
| $K,H,L,U$ | strike, single barrier, lower and upper barriers |
| $T,t,\Delta t$ | maturity, calendar time, and time-step length |
| $r,q$ | continuously compounded risk-free rate and dividend yield / foreign FX rate |
| $\sigma,\eta,\nu$ | asset volatility, Hull–White short-rate volatility, SABR vol-of-vol |
| $W_t$ | standard Brownian motion, a continuously evolving random shock |
| $\Phi,\phi$ | standard-normal cumulative distribution and density |
| $\mathbb E^{\mathbb Q}$ | expected value under the risk-neutral pricing measure |
| $\tau$ | first time a boundary is hit |
| $p^A$ | *absorbing* or *killed* density, counting only surviving paths |
| $\partial_x$ | derivative with respect to $x$; $\partial_{xx}$ means the second derivative |
| $\int$ | continuous sum (integration); $\sum$ means discrete sum |



### Notation disambiguation across chapters

Several standard letters reappear with distinct domain meanings across asset classes. Use the table below to keep symbols separate when moving between chapters:

| Symbol | Meaning in Black–Scholes / Lattices | Meaning in Double Barriers / Rates / Numerics |
|---|---|---|
| $a$ | Unified barrier drift $a = \varepsilon\mu$ (Sec 4.2) | Log-corridor width $a = \ln(U/L)$ (Ch 5); HW1F mean reversion $a$ (Ch 12, 19); COS lower bound (Ch 23) |
| $D$ | Alive price domain $D_t = (L(t), U(t))$ (Sec 1.1) | Discount factor $D(0,T)$ (Sec 1.1); HW1F diffusion coefficient $D = \eta^2/2$ (Sec 19.3) |
| $p$ | Transition density $p_\mu, p^A_\mu$ (Ch 3–7) | Risk-neutral binomial up probability $p = (A-d)/(u-d)$ (Ch 10); convergence order (Sec 21.1) |
| $w$ | Drift-reflection image weight $w = e^{-2\mu x/\sigma^2}$ (Ch 3–4) | Quadrature weights $w_j$ (Ch 22); tree/cell transition weights $w_k$ (Ch 11, 22) |
| $k$ | Spatial wavenumber $k_n = n\pi/a$ (Sec 5.1) | Transition convolution kernel $k_{\Delta t}(z)$ (Ch 23); time-slice index $t_k$ |

### 1.1 Contract specification as a mathematical object

A contract must specify **what** is observed, **when** it is observed, and **what happens** at the first hit. Write the alive region as $D_t=(L(t),U(t))$ and define

$$\tau_D=\inf\{t\ge0:S_t\notin D_t\}.\tag{2}$$

**Reading the symbols:** $D_t$ is the interval in which the trade remains alive; $\notin$ means “is not inside”; and $\inf$ picks the earliest exit time. If there is only a lower barrier, take $U(t)=+\infty$. If there is only an upper barrier, take $L(t)=0$ for a positive-price diffusion.

The zero-rebate knock-out value at time zero is

$$V_0=\mathbb E^{\mathbb Q}\!\left[D(0,T)g(S_T)\mathbf1_{\{\tau_D>T\}}\right],\qquad D(0,T)=\exp\left(-\int_0^Tr_sds\right).\tag{3}$$

**Reading the symbols:** $D(0,T)$ is the random or deterministic discount factor; $g$ is the payoff function; the indicator turns the payoff off if a boundary was touched. In constant-rate Black–Scholes, $D(0,T)=e^{-rT}$; in Hull–White it is random.

For a cash rebate $R$ paid **on first touch**, the additional term is

$$V_{reb}=\mathbb E^{\mathbb Q}[D(0,\tau_D)R\mathbf1_{\{\tau_D\le T\}}].\tag{4}$$

**Reading the symbols:** the rebate is discounted only until its actual payment date. Replacing $\tau_D$ with $T$ would describe a different product. A barrier observed only at discrete fixing times is yet another product, even if its stated level is identical.

**Worked convention example.** An FX down-and-out call may have spot quoted in domestic currency per foreign unit, premium paid in the foreign currency, a New York cut-off time, and a cash rebate settled two business days after touch. The basic formula must be augmented for settlement, currency conversion, calendar and monitoring rules before it becomes a trade pricer.

# 2. From Black–Scholes to a straight-line barrier

### 🔍 Chapter Decoder: Jargon, Intuition & Mathematical Anatomy

#### Before the Jargon: Why Does This Idea Exist?

**Meet the idea in everyday life.** A 10% price movement is a different number of dollars when the share is at 50 than when it is at 200. GBM models percentage shocks, so its random steps scale with price. Taking a logarithm converts multiplying percentage growth factors into adding increments, like replacing a stretching ruler with a fixed ruler.

**Build it from what we already know.** Under a risk-neutral pricing measure, $dS_t=(r-q)S_tdt+\sigma S_tdW_t$. Ordinary calculus would suggest that $d\log S_t=dS_t/S_t$, but Brownian steps have squared size of order $dt$. Itô adds the curvature correction $-\sigma^2dt/2$, giving $d\log S_t=(r-q-\sigma^2/2)dt+\sigma dW_t$. Subtracting $\log H$ makes a fixed barrier the horizontal level zero.

**How it fits the earlier mathematics, and what changes.** This is still a Markov process: given today’s log price, future probabilities do not need the earlier path. The option can nevertheless be path-dependent because its payoff remembers whether a barrier was hit. The model and the contract need not have the same state variables.


**The Big Picture (Plain-English Summary):**
Percentage stock moves have messy curved boundaries; taking logarithms turns multiplicative swings into an ordinary random walk against a flat wall. Building on Chapter 1, this chapter adds the next layer of mathematical or practical machinery. The goal is to connect the contractual question to a precise mathematical object without mistaking an approximation for an identity.

#### 1. New Jargon & Mathematical Dictionary
| Jargon / Symbol | Layman Intuition | Mathematical Definition & Role in This Chapter |
| :--- | :--- | :--- |
| **Geometric Brownian Motion (GBM)** | GBM makes instantaneous percentage changes Gaussian-driven. | GBM makes instantaneous percentage changes Gaussian-driven. |
| **Itô's Lemma** | Itô calculus adds a quadratic-variation correction to ordinary chain rules. | Itô calculus adds a quadratic-variation correction to ordinary chain rules. |
| **Log-Space Transformation** | The logarithm maps a positive multiplicative price process into additive motion. | The logarithm maps a positive multiplicative price process into additive motion. |
| **Risk-Neutral Measure (Q)** | The pricing measure Q fixes no-arbitrage weights, not subjective forecasts. | The pricing measure Q fixes no-arbitrage weights, not subjective forecasts. |

#### 2. Step-by-Step Mathematical Demystification
- **Physical / Probabilistic Intuition:** Percentage stock moves have messy curved boundaries; taking logarithms turns multiplicative swings into an ordinary random walk against a flat wall.
- **Reading the Core Formula Left-to-Right:** The percentage drift is the risk-free rate minus yield; sigma multiplies Brownian noise. The log transformation subtracts half the variance rate and converts the lower wall into x=0.
- **The #1 Practitioner & Numerical Trap:** Never omit the Itô half-variance term or apply a logarithm to a normal model that permits nonpositive prices.

**Core mathematical anatomy (notation consistent with this chapter):**

$$
\begin{aligned}dS_t&=(r-q)S_t\,dt+\sigma S_t\,dW_t^{\mathbb Q},\\d\log S_t&=(r-q-\tfrac12\sigma^2)dt+\sigma\,dW_t^{\mathbb Q},\\x_t&=\log(S_t/H).\end{aligned}
$$

**Symbol-by-symbol checkpoint:** Read every variable using the definitions in the dictionary above and the chapter below. Check the pricing measure, units, survival event, maturity and boundary conditions before reusing this equation in a different model.


Assume deterministic constant $r,q,\sigma>0$, continuous paths and no jumps. Under the domestic risk-neutral measure,

$$dS_t=(r-q)S_t\,dt+\sigma S_t\,dW_t. \tag{5}$$

**Plain English:** the expected percentage drift per year is $r-q$; the random shock has annualized scale $\sigma$. The $d$ symbols mean infinitesimal changes, not ordinary finite differences.

Apply Itô's formula to $f(S)=\ln S$: $f'(S)=1/S$ and $f''(S)=-1/S^2$. Since $(dS_t)^2=\sigma^2S_t^2dt$,

$$d\ln S_t=\frac{dS_t}{S_t}-\frac12\frac{(dS_t)^2}{S_t^2}=(r-q-\tfrac12\sigma^2)dt+\sigma dW_t. \tag{6}$$

**Plain English:** taking logarithms converts multiplicative price movements into additive Gaussian movements. The $-\sigma^2/2$ term is the Itô correction, not a discretionary risk premium.

Let $\mu=r-q-\sigma^2/2$. Integrating (6) gives

$$S_t=S_0\exp(\mu t+\sigma W_t). \tag{7}$$

**Plain English:** a Black–Scholes asset is the exponential of a Brownian motion with drift; it stays strictly positive.

For a down barrier $H<S_0$, define $X_t=\ln(S_t/H)$ and $x=\ln(S_0/H)>0$. Then

$$X_t=x+\mu t+\sigma W_t,\qquad S_t\le H\iff X_t\le0. \tag{8}$$

**Plain English:** divide by the barrier, take logs, and the wall is now at zero. This is the key trick that makes reflection possible.



### 2.1 Itô's lemma without skipped algebra

For a twice differentiable function $f(S,t)$, Itô's rule states

$$df=f_tdt+f_SdS+\tfrac12 f_{SS}(dS)^2.\tag{9}$$

**Reading the symbols:** $f_S$ is the first derivative with respect to price and $f_{SS}$ the second; the final term exists because Brownian increments have nonzero quadratic variation. For $f=\ln S$, substitute $f_S=1/S$ and $f_{SS}=-1/S^2$ and use $(dW)^2=dt$.

The result is $d\ln S=(r-q-\sigma^2/2)dt+\sigma dW$. Integrate both sides from $0$ to $t$:

$$\ln S_t-\ln S_0=\int_0^t(r-q-\sigma^2/2)ds+\sigma\int_0^tdW_s.\tag{10}$$

**Reading the symbols:** the first integral is deterministic, equal to $(r-q-\sigma^2/2)t$; the second is $\sigma W_t$ because $W_0=0$. Exponentiating produces the lognormal solution.

### 2.2 Why log space is the natural geometry

A 10% fall followed by a 10% rise is not zero net change: $0.9\times1.1=0.99$. Log returns add instead: $\ln(0.9)+\ln(1.1)=\ln(0.99)$. Multiplicative price barriers become additive levels in log space, which is exactly the geometry required by Gaussian reflection. Under a normal/Bachelier model, however, the **price itself** already has additive Gaussian increments; do not log a process that may cross zero.

# 3. Reflection: the first mirror

### 🔍 Chapter Decoder: Jargon, Intuition & Mathematical Anatomy

#### Before the Jargon: Why Does This Idea Exist?

**Meet the idea in everyday life.** A photograph of a walker standing above a trapdoor includes two kinds of journeys: those that stayed above and those that fell through but climbed back. An unrestricted Gaussian density counts both. The reflection principle pairs the second kind with imaginary mirrored journeys, allowing us to subtract them.

**Build it from what we already know.** Begin with the Gaussian transition density for log-distance $x>0$ and terminal distance $y>0$. For zero drift, reflect the portion of a path after its first contact with zero. The forbidden-path density becomes the Gaussian image from $-x$. Subtract it. With constant nonzero drift, multiply the reflected contribution by the correct endpoint likelihood factor. This is a consequence of probability reweighting, not a new random force.

**How it fits the earlier mathematics, and what changes.** The underlying process is still Markov. The absorbing or killed transition law is simply the transition law of that Markov process with paths removed at the first hit. Test that the killed density vanishes at the wall and integrates to a survival probability between zero and one.


**The Big Picture (Plain-English Summary):**
Every random walk that touches a mirror wall and ends above it has an equally likely twin that passes through the mirror; subtracting the twin kills all wall-touchers. Building on Chapter 2, this chapter adds the next layer of mathematical or practical machinery. The goal is to connect the contractual question to a precise mathematical object without mistaking an approximation for an identity.

#### 1. New Jargon & Mathematical Dictionary
| Jargon / Symbol | Layman Intuition | Mathematical Definition & Role in This Chapter |
| :--- | :--- | :--- |
| **Reflection Principle** | Reflection pairs a hit-and-recover path with a mirrored Brownian path. | Reflection pairs a hit-and-recover path with a mirrored Brownian path. |
| **Image Charge / Mirror Path** | An image source is a subtraction device enforcing an absorbing wall. | An image source is a subtraction device enforcing an absorbing wall. |
| **Girsanov Drift Tilt** | Girsanov changes the drift representation through probability reweighting. | Girsanov changes the drift representation through probability reweighting. |
| **Radon–Nikodym Likelihood Ratio** | A Radon–Nikodym likelihood ratio weights one measure relative to another. | A Radon–Nikodym likelihood ratio weights one measure relative to another. |

#### 2. Step-by-Step Mathematical Demystification
- **Physical / Probabilistic Intuition:** Every random walk that touches a mirror wall and ends above it has an equally likely twin that passes through the mirror; subtracting the twin kills all wall-touchers.
- **Reading the Core Formula Left-to-Right:** The first Gaussian counts every destination y; the weighted image subtracts paths that have touched zero. Here x and y are positive log-distances, mu is their constant drift, and sigma their Brownian scale.
- **The #1 Practitioner & Numerical Trap:** The image coefficient is a likelihood weight, not a probability; its sign and exponent must be checked by enforcing p^A(T,x,0)=0.

**Core mathematical anatomy (notation consistent with this chapter):**

$$
\begin{aligned}p^A(T,x,y)&=p_0(T,x,y)\\&\quad-e^{-2\mu x/\sigma^2}p_0(T,-x,y),\\p_0(T,x,y)&=\frac{e^{-(y-x-\mu T)^2/(2\sigma^2T)}}{\sigma\sqrt{2\pi T}}.\end{aligned}
$$

**Symbol-by-symbol checkpoint:** Read every variable using the definitions in the dictionary above and the chapter below. Check the pricing measure, units, survival event, maturity and boundary conditions before reusing this equation in a different model.


![The killed density excludes paths that have already touched the barrier.](figures/killed_vs_unrestricted_density.png)

*Figure: The killed density excludes paths that have already touched the barrier.*

First set $\mu=0$. The unrestricted Gaussian transition density is

$$p_0(t,y\mid x)=\frac{1}{\sigma\sqrt{2\pi t}}\exp\left[-\frac{(y-x)^2}{2\sigma^2t}\right]. \tag{11}$$

**Plain English:** this is the likelihood density of ending at log-distance $y$ after starting at $x$, ignoring whether the path hit the wall. The vertical bar means “conditional on the starting point.”

A path that touches zero and later finishes at $y>0$ can be reflected after its first touch. Under driftless Brownian symmetry, those paths correspond one-to-one to paths ending at $-y$. Gaussian symmetry converts that count to a fictitious starting point $-x$. Thus

$$p^A_0(t,y\mid x)=p_0(t,y\mid x)-p_0(t,y\mid -x),\quad y>0. \tag{12}$$

**Plain English:** subtract the mirror image to delete paths that have touched the barrier. At $y=0$ the two terms cancel, giving the absorbing boundary condition.

## 3.1 Drift is not free: derive the image weight

Expand the drifted Gaussian square:

$$(y-x-\mu t)^2=(y-x)^2-2\mu t(y-x)+\mu^2t^2. \tag{13}$$

**Plain English:** we isolate the drift contribution so we can compare drifted and driftless path likelihoods.

Therefore,

$$p_\mu(t,y\mid x)=e^{\mu(y-x)/\sigma^2-\mu^2t/(2\sigma^2)}p_0(t,y\mid x). \tag{14}$$

**Plain English:** the exponential is the likelihood-ratio adjustment for a constant drift. Crucially, for fixed endpoints it depends only on the endpoints, so the reflection argument still works.

Apply the same factor to the driftless killed density and rearrange the image term:

$$\boxed{p^A_\mu(t,y\mid x)=p_\mu(t,y\mid x)-e^{-2\mu x/\sigma^2}p_\mu(t,y\mid -x),\quad y>0.} \tag{15}$$

**Plain English:** the reflected Gaussian is weighted by $w=e^{-2\mu x/\sigma^2}$. This *weight* is not itself a probability and may exceed one. The entire difference is a nonnegative density.

Check the wall directly: $p_\mu(t,0\mid x)/p_\mu(t,0\mid -x)=e^{-2\mu x/\sigma^2}$, so $p^A_\mu(t,0\mid x)=0$. This is a boundary-condition check, not a numerical approximation.



### 3.2 Why the reflection argument is legitimate

Let $\tau_0$ be the first time a driftless path starting at $x>0$ reaches zero. On the event $\tau_0\le T$, define the reflected path by leaving the trajectory unchanged up to $\tau_0$ and changing the sign of every subsequent increment. The strong Markov property says that Brownian increments after $\tau_0$ are independent of the past and symmetric. Hence this mapping preserves path probability.

For any $y>0$, the event “end near $y$ after having hit zero” maps to “end near $-y$.” Thus the hitting-path contribution to the terminal density is the Gaussian density evaluated at the reflected endpoint. Gaussian symmetry rewrites it as a source at $-x$. Subtracting it from the unrestricted density yields (12).

### 3.3 Drift change by an endpoint likelihood ratio

The ratio of two Gaussian transition densities is

$$\frac{p_\mu(T,y\mid x)}{p_0(T,y\mid x)}=\exp\left[\frac{\mu(y-x)}{\sigma^2}-\frac{\mu^2T}{2\sigma^2}\right].\tag{16}$$

**Reading the symbols:** the numerator is the density with drift $\mu$, and the denominator without drift. For constant drift this likelihood factor depends only on the endpoints, so the same factor multiplies both the surviving and hitting contributions. Re-expressing the reflected driftless term as a drifted Gaussian started at $-x$ produces the weight $e^{-2\mu x/\sigma^2}$.

**Three checks:** (i) at $y=0$ the two terms cancel; (ii) for $\mu=0$ the image weight equals one; (iii) integrating the killed density over $y>0$ gives a probability between zero and one. The individual image term is not itself a probability distribution on the alive domain.

# 4. Integrating the payoff: single-barrier closed forms

### 🔍 Chapter Decoder: Jargon, Intuition & Mathematical Anatomy

#### Before the Jargon: Why Does This Idea Exist?

**Meet the idea in everyday life.** Chapter 3 gave us a probability density for journeys that remain alive. But a probability is not yet an option price. We must multiply the probability of each possible destination by the money paid at that destination, then add all those contributions. This is integration.

**Build it from what we already know.** A call pays $(S_T-K)^+$, so destinations below the strike pay nothing. A down-and-out call additionally requires $S_T>H$ and survival throughout the journey. In log-distance $y=\log(S_T/H)$, start the integral at $\max(0,\log(K/H))$. Multiply $(He^y-K)$ by the killed density, integrate, and discount. Completing the Gaussian square produces normal CDFs.

**How it fits the earlier mathematics, and what changes.** The mirrored starting price is a mathematical accounting device, not an extra underlying asset. When later differentiating the price for Delta, Vanna or Volga, both the mirror location and its weight may change. The static hedge in this chapter has explicit model and carry restrictions.


**The Big Picture (Plain-English Summary):**
Integrating the payoff against the mirror-adjusted bell curve turns a messy path integral into four standard Black–Scholes-style terms. Building on Chapter 3, this chapter adds the next layer of mathematical or practical machinery. The goal is to connect the contractual question to a precise mathematical object without mistaking an approximation for an identity.

#### 1. New Jargon & Mathematical Dictionary
| Jargon / Symbol | Layman Intuition | Mathematical Definition & Role in This Chapter |
| :--- | :--- | :--- |
| **Standard Normal CDF (Φ)** | The normal CDF accumulates Gaussian probability up to a threshold. | The normal CDF accumulates Gaussian probability up to a threshold. |
| **Mirror Strike (H2/K)** | The mirror strike or mirrored spot is a geometric consequence of reflection, not a second trade. | The mirror strike or mirrored spot is a geometric consequence of reflection, not a second trade. |
| **Analytical Greeks (Vanna, Volga, Charm)** | Greeks differentiate price with respect to spot, volatility or time | Greeks differentiate price with respect to spot, volatility or time; Vanna is mixed, Volga is second-volatility, Charm is delta-time. |
| **Static Replication** | Static replication matches the barrier payoff using other traded claims only under explicit assumptions. | Static replication matches the barrier payoff using other traded claims only under explicit assumptions. |

#### 2. Step-by-Step Mathematical Demystification
- **Physical / Probabilistic Intuition:** Integrating the payoff against the mirror-adjusted bell curve turns a messy path integral into four standard Black–Scholes-style terms.
- **Reading the Core Formula Left-to-Right:** Discount the call payoff He^y-K, integrate only positive-payoff surviving destinations, and subtract the image contribution through p^A. The mixed derivative measures how spot sensitivity changes with volatility.
- **The #1 Practitioner & Numerical Trap:** Do not apply a four-CDF formula outside its strike/barrier regime, or differentiate only the reflected spot while ignoring the image weight. A two-vanilla static hedge requires its stated carry assumptions.

**Core mathematical anatomy (notation consistent with this chapter):**

$$
\begin{aligned}C_{DO}&=e^{-rT}\int_{a}^{\infty}(He^y-K)\,p^A(T,x,y)\,dy,\\a&=\max\{0,\log(K/H)\},\\\mathrm{Vanna}&=\frac{\partial^2 V}{\partial S\,\partial\sigma}.\end{aligned}
$$

**Symbol-by-symbol checkpoint:** Read every variable using the definitions in the dictionary above and the chapter below. Check the pricing measure, units, survival event, maturity and boundary conditions before reusing this equation in a different model.


With $S_T=He^{X_T}$, a down-and-out call costs

$$C_{DO}=e^{-rT}\int_b^\infty(He^y-K)p^A_\mu(T,y\mid x)dy,\qquad b=\max(0,\ln(K/H)). \tag{17}$$

**Plain English:** integrate only terminal prices above both the barrier and the strike. The exponential outside discounts the payoff from maturity to today.

Set $v=\sigma\sqrt T$, $m_+=x+\mu T$, $m_-=-x+\mu T$, and $w=e^{-2\mu x/\sigma^2}$. Define a general truncated Gaussian moment:

$$M_j(m;\ell,u)=\int_\ell^u e^{jy}\frac{e^{-(y-m)^2/(2v^2)}}{v\sqrt{2\pi}}dy. \tag{18}$$

**Plain English:** $j=0$ integrates probability; $j=1$ integrates an exponential asset-price factor; $j=-1$ handles the up-barrier coordinate. The limits $\ell,u$ specify the surviving in-the-money region.

Complete the square:

$$jy-\frac{(y-m)^2}{2v^2}=-\frac{(y-m-jv^2)^2}{2v^2}+jm+\frac12j^2v^2. \tag{19}$$

**Plain English:** multiplying a Gaussian by $e^{jy}$ simply shifts its mean by $jv^2$ and adds an exponential prefactor. That is why normal CDFs appear in the final option price.

Integrating gives

$$\boxed{M_j(m;\ell,u)=e^{jm+j^2v^2/2}\left[\Phi\left(\frac{u-m-jv^2}{v}\right)-\Phi\left(\frac{\ell-m-jv^2}{v}\right)\right].} \tag{20}$$

**Plain English:** every Gaussian payoff integral is now a difference of two standard-normal probabilities. At $u=\infty$, the first $\Phi$ equals one.

For the down-and-out call, let $G(m)=HM_1(m;b,\infty)-KM_0(m;b,\infty)$. Then

$$\boxed{C_{DO}=e^{-rT}[G(m_+)-wG(m_-)].} \tag{21}$$

**Plain English:** original Gaussian call expectation minus the reflected Gaussian call expectation. This formula works whether $K$ lies above or below the lower barrier.

## 4.1 Familiar four-normal-CDF formula for $K\ge H$

Define $\lambda=(r-q+\sigma^2/2)/\sigma^2$ and

$$d_1=\frac{\ln(S_0/K)+(r-q+\sigma^2/2)T}{\sigma\sqrt T},\quad d_2=d_1-\sigma\sqrt T. \tag{22}$$

**Plain English:** $d_1$ and $d_2$ are standardized log-moneyness distances, one with the asset-weighting shift and one without.

Define the reflected counterparts

$$\widetilde d_1=\frac{\ln(H^2/(S_0K))+(r-q+\sigma^2/2)T}{\sigma\sqrt T},\quad\widetilde d_2=\widetilde d_1-\sigma\sqrt T. \tag{23}$$

**Plain English:** reflection replaces the original spot by its mirror $H^2/S_0$ in the normal-CDF arguments.

Substitution of (20) into (21) yields

$$\boxed{\begin{aligned}C_{DO}={}&S_0e^{-qT}\Phi(d_1)-Ke^{-rT}\Phi(d_2)\\&-S_0e^{-qT}(H/S_0)^{2\lambda}\Phi(\widetilde d_1)\\&+Ke^{-rT}(H/S_0)^{2\lambda-2}\Phi(\widetilde d_2).\end{aligned}} \tag{24}$$

**Plain English:** the first line is the vanilla call. The remaining two lines are the reflected-path correction and remove the value of paths that touched the lower barrier. The powers of $H/S_0$ come from the drift-adjusted image weight, not from guesswork.

## 4.2 One unified formula for all four knock-outs

Let $\varepsilon=+1$ for a down barrier and $-1$ for an up barrier. Put $Y_t=\varepsilon\ln(S_t/H)$, $x=\varepsilon\ln(S_0/H)>0$, $a=\varepsilon\mu$, and $m_\pm=\pm x+aT$. The alive region is always $Y>0$. The image weight is $w=e^{-2ax/\sigma^2}$. The terminal asset is $S_T=He^{\varepsilon Y_T}$.

Define $M_j^{(\varepsilon)}(m;\ell,u)=M_{j\varepsilon}(m;\ell,u)$ and $\mathcal M_j(\ell,u)=M_j^{(\varepsilon)}(m_+;\ell,u)-wM_j^{(\varepsilon)}(m_-;\ell,u)$. **Plain English:** the superscript $\varepsilon$ tells us whether terminal spot is $He^y$ (down) or $He^{-y}$ (up). This is the common building block for all four knock-outs.

- **Down-and-out call:** $b=\max(0,\ln(K/H))$ and $C_{DO}=e^{-rT}[H\mathcal M_1(b,\infty)-K\mathcal M_0(b,\infty)]$.
- **Down-and-out put:** if $K\le H$, price is zero; otherwise $b=\ln(K/H)$ and $P_{DO}=e^{-rT}[K\mathcal M_0(0,b)-H\mathcal M_1(0,b)]$.
- **Up-and-out call:** if $K\ge H$, price is zero; otherwise $b=\ln(H/K)$ and $C_{UO}=e^{-rT}[H\mathcal M_1(0,b)-K\mathcal M_0(0,b)]$.
- **Up-and-out put:** $b=\max(0,\ln(H/K))$ and $P_{UO}=e^{-rT}[K\mathcal M_0(b,\infty)-H\mathcal M_1(b,\infty)]$.

**Plain English:** the only differences are whether the barrier is above or below spot, which payoff is positive, and which portion of the Gaussian density must be integrated. The included `single_ko` function implements these cases with a sign-aware Gaussian moment.

In–out parity follows path by path: $\mathbf1_{\{\tau\le T\}}+\mathbf1_{\{\tau>T\}}=1$. Hence $V_{KI}=V_{vanilla}-V_{KO}$ for a matching European payoff and zero rebate. This remains valid for a double barrier, where “in” means either boundary was touched.



### 4.3 A complete integration worked example

Suppose $S_0=100$, $K=100$, $H=80$, $r=3\%$, $q=1\%$, $\sigma=20\%$ and $T=1$. Then $x=\ln(100/80)$, $\mu=0$ and $v=0.2$. Because $K>H$, the lower integration limit is $b=\ln(100/80)=x$. The two Gaussian means are $m_+=x$ and $m_-=-x$ and the image weight is exactly one.

Start with the asset-weighted integral

$$I_1(m)=\int_b^\infty He^y\frac{e^{-(y-m)^2/(2v^2)}}{v\sqrt{2\pi}}dy.\tag{25}$$

**Reading the symbols:** the Gaussian is the terminal log-price density and $He^y$ converts log-price back to spot. Completing the square in the exponent yields $I_1(m)=He^{m+v^2/2}\Phi((m+v^2-b)/v)$. The strike-weighted integral similarly gives $I_0(m)=K\Phi((m-b)/v)$.

Therefore

$$C_{DO}=e^{-rT}\{[I_1(m_+)-I_0(m_+)]-[I_1(m_-)-I_0(m_-)]\}.\tag{26}$$

**Reading the symbols:** the first bracket prices all terminal in-the-money paths; the second removes the paths that touched the barrier. In the companion code this evaluates to approximately **8.73472240**; independent killed-density quadrature reproduces the same value.

### 4.4 Edge cases that change the integration domain

If a down-and-out **put** has $K\le H$, no surviving terminal price can be below strike: its value is exactly zero. If an up-and-out **call** has $K\ge H$, the same reasoning makes its value zero. Conversely, when $K<H$ for a down-and-out call, every surviving terminal price is already above strike, so the payoff integration starts at the barrier, not at the strike. This is why blindly copying a four-CDF formula from one strike regime into another is dangerous.

## 4.5 Analytical Barrier Greeks, Cross-Greeks, and Static Replication

Pricing a barrier option gets you on the desk; computing its Greeks keeps you from blowing up. Because a knock-out option experiences sudden death at $S_t = H$, its sensitivities behave differently from vanilla options—particularly near the barrier, where the alive-side delta may differ from the knocked-out-side delta and short-maturity Greeks can become very large. For a fixed positive time to maturity, do not infer that gamma literally diverges merely because spot approaches the wall.

### Exact Down-and-Out Call Delta, Gamma, and Barrier Sensitivity ($K \ge H$)

Rewrite Equation (24) in compact vanilla-plus-image form:

$$C_{DO}(S_0) = C_{BS}(S_0, K) - w(S_0)\,C_{BS}(S_0^*, K), \qquad w(S_0) = \left(\frac{H}{S_0}\right)^{2\lambda - 2}, \quad S_0^* = \frac{H^2}{S_0}, \tag{26a}$$

where $\lambda = (r - q + \sigma^2/2)/\sigma^2$ and $C_{BS}(S, K) = S e^{-qT}\Phi(d_1(S,K)) - K e^{-rT}\Phi(d_2(S,K))$. Because $S_0$ enters both the power weight $w(S_0)$ and the reflected spot $S_0^*$, apply the product and chain rules using $\partial_{S_0} w = -\frac{2\lambda-2}{S_0}w$ and $\partial_{S_0} S_0^* = -\frac{S_0^*}{S_0}$:

$$\boxed{\begin{aligned}
\Delta_{DO} = \frac{\partial C_{DO}}{\partial S_0} &= e^{-qT}\Phi(d_1) \\
&\quad + \frac{2\lambda - 2}{S_0}\left(\frac{H}{S_0}\right)^{2\lambda-2} C_{BS}\!\left(\frac{H^2}{S_0}, K\right) \\
&\quad + \left(\frac{H}{S_0}\right)^{2\lambda} e^{-qT}\Phi(\widetilde{d}_1).
\end{aligned}} \tag{26b}$$

**Reading the symbols:** $\widetilde d_1$ is the reflected moneyness from Equation (23). Notice that subtracting the reflected call *adds* positive delta when $\lambda \ge 1$ because $\partial_{S_0}(H^2/S_0) < 0$.

Differentiating (26b) again gives **Gamma** ($\Gamma_{DO} = \partial_{S_0 S_0} C_{DO}$) and **Speed** ($\text{Speed}_{DO} = \partial_{S_0} \Gamma_{DO}$):

$$\begin{aligned}
\Gamma_{DO} &= \Gamma_{BS}(S_0, K) \\
&\quad - \frac{(2\lambda-2)(2\lambda-1)}{S_0^2}w(S_0)C_{BS}(S_0^*, K) \\
&\quad - \frac{4\lambda - 2}{S_0}\left(\frac{H}{S_0}\right)^{2\lambda}e^{-qT}\Phi(\widetilde{d}_1) \\
&\quad - \left(\frac{H}{S_0}\right)^{2\lambda+2}\Gamma_{BS}(S_0^*, K).
\end{aligned} \tag{26c}$$

**Barrier-level sensitivity ($\partial_H C_{DO}$):** Differentiating (26a) with respect to $H$ measures the effect of changing the contractual wall, **not** spot Delta. They are distinct partial derivatives. Along the knock-out boundary $S_0 = H$, $C_{DO}(H, H) \equiv 0$ identically, so the directional derivative from the alive side ($S_0 > H$) vanishes ($\Delta_{DO}(H^+) + \partial_H C_{DO}(H^+) = 0$), yielding the one-sided limit $\partial_H C_{DO}(H^+) = -\Delta_{DO}(H^+)$.

### Volatility and Higher-Order Cross-Greeks: Vega, Vanna, Volga, and Charm

Volatility $\sigma$ enters both the vanilla Black–Scholes terms *and* the drift-reflection exponent $\lambda = (r-q)/\sigma^2 + 1/2$. Let $\mathcal V_{BS}(S, K) = S e^{-qT}\phi(d_1)\sqrt{T}$ denote vanilla vega. By the chain rule:

$$\boxed{\begin{aligned}
\mathcal{V}_{DO} = \frac{\partial C_{DO}}{\partial \sigma} &= \mathcal{V}_{BS}(S_0, K) \\
&\quad - w(S_0)\mathcal{V}_{BS}(S_0^*, K) \\
&\quad - C_{BS}(S_0^*, K)\,\frac{\partial w}{\partial \lambda}\frac{\partial \lambda}{\partial \sigma}.
\end{aligned}} \tag{26d}$$

where $\partial_\lambda w = 2\ln(H/S_0)w(S_0)$ and $\partial_\sigma \lambda = -2(r-q)/\sigma^3$. **Trap:** omitting the $\partial_\sigma \lambda$ term produces wrong vegas whenever $r \ne q$.

Cross-Greeks govern how delta and vega shift under joint spot–volatility–time moves—and directly explain why constant-volatility barrier prices break under skew and stochastic volatility:

* **Vanna ($\partial_{S_0\sigma} C_{DO} = \partial_\sigma \Delta_{DO} = \partial_{S_0}\mathcal{V}_{DO}$):** Differentiating (26b) with respect to $\sigma$ yields vanilla vanna $\text{Vanna}_{BS}(S_0,K) = -e^{-qT}\phi(d_1)\frac{d_2}{\sigma}$ plus image vanna terms and mixed $\partial_\sigma \lambda$ derivatives:
  $$\begin{aligned}
  \text{Vanna}_{DO} &= \text{Vanna}_{BS}(S_0, K) + \left(\frac{H}{S_0}\right)^{2\lambda}\text{Vanna}_{BS}(S_0^*, K) \\
  &\quad + \frac{\partial \lambda}{\partial \sigma}\Bigg[\frac{2}{S_0}w(S_0)C_{BS}(S_0^*, K) + \frac{2\lambda-2}{S_0}\frac{\partial w}{\partial \lambda}C_{BS}(S_0^*, K) \\
  &\qquad\quad + 2\ln\!\left(\frac{H}{S_0}\right)\left(\frac{H}{S_0}\right)^{2\lambda}e^{-qT}\Phi(\widetilde{d}_1)\Bigg] \\
  &\quad + \frac{2\lambda-2}{S_0}w(S_0)\mathcal{V}_{BS}(S_0^*, K).
  \end{aligned} \tag{26e}$$
  *Desk intuition:* Vanna measures how much your barrier delta changes when implied volatility moves. Near the wall, barrier vanna can flip sign relative to a vanilla call, causing severe delta-hedging slippage during volatility spikes.
* **Volga / Vomma ($\frac{\partial^2 C_{DO}}{\partial \sigma^2} = \frac{\partial \mathcal V_{DO}}{\partial \sigma}$):** Differentiating (26d) with respect to $\sigma$ combines vanilla volga $\text{Volga}_{BS}(S,K) = \mathcal V_{BS}(S,K)\frac{d_1 d_2}{\sigma}$ with image volga and $\partial_{\sigma\sigma}\lambda = 6(r-q)/\sigma^4$. In smile models, the static Vanna–Volga pricing adjustment approximates smile impact via $\approx \text{Vanna}_{DO}\Delta\sigma_{\text{RR}} + \frac{1}{2}\text{Volga}_{DO}\Delta\sigma_{\text{BF}}$, though continuous barrier monitoring makes this only an approximation.
* **Charm ($\frac{\partial \Delta_{DO}}{\partial t} = -\frac{\partial \Delta_{DO}}{\partial T}$):** Measures overnight delta bleed as maturity shortens. Near the barrier, charm spikes sharply because survival probability decays rapidly as $T \downarrow 0$ when $S_0$ hovers just above $H$.

### What the Derived Greeks Reveal: Static Replication (Constant Vol & Zero Carry Only)

Under **zero net carry** ($r = q$, where $\lambda = 1/2$ and $2\lambda - 2 = -1$), Black–Scholes put–call symmetry relates a call at reflected spot $H^2/S_0$ with strike $K$ directly to a **put** at spot $S_0$ with reflected strike $H^2/K$:

$$\frac{S_0}{H}\,C_{BS}\!\left(\frac{H^2}{S_0}, K\right) = \frac{K}{H}\,P_{BS}\!\left(S_0, \frac{H^2}{K}\right) \qquad (r = q). \tag{26f}$$

Substituting (26f) into (26a) decomposes the down-and-out call into **two static vanilla options**:

$$\boxed{C_{DO}(S_0) = C_{BS}(S_0, K) - \frac{K}{H}\,P_{BS}\!\left(S_0, \frac{H^2}{K}\right) \qquad (r = q,\; K \ge H).} \tag{26g}$$

> **Assumptions Box — Eq. (26g):** Exact static replication via a single put requires **(i)** constant volatility $\sigma$, **(ii)** zero net carry ($r = q$, so $\lambda = 1/2$), **(iii)** $K \ge H$, and **(iv)** continuous monitoring with immediate unwind at $\tau_H$.

**Why this matters for Greeks and hedging:**
1. **Exact boundary cancellation:** At $S_0 = H$ with $r = q$, put–call symmetry guarantees $C_{BS}(H, K) = \frac{K}{H}P_{BS}(H, H^2/K)$. The two vanilla legs cancel identically to zero the instant the barrier is touched.
2. **Model-conditional Greek matching before touch:** Differentiating (26g) with respect to $S_0$, $\sigma$, or $t$ shows that $\Delta_{DO}$, $\Gamma_{DO}$, $\mathcal V_{DO}$, $\text{Vanna}_{DO}$, and $\text{Volga}_{DO}$ are *identically matched* at all times $t \le T$ before knock-out by holding $+1$ call at strike $K$ and $-\frac{K}{H}$ puts at strike $H^2/K$, then unwinding both legs upon hitting $H$.
3. **Strict model & carry boundary:** This **particular** two-option static decomposition is derived for constant volatility $\sigma$ and zero net carry ($r=q$). For nonzero carry or more general dynamics, the formula must not be reused without a separate replication proof. More general static or semi-static hedges may require portfolios of vanillas, dynamic unwinding and model-dependent conditions; no universal continuum construction is guaranteed (Andersen–Andreasen–Eliezer [R3]).

# 5. Double barriers: the infinite hall of mirrors

### 🔍 Chapter Decoder: Jargon, Intuition & Mathematical Anatomy

#### Before the Jargon: Why Does This Idea Exist?

**Meet the idea in everyday life.** With one forbidden wall, a single mirror removes journeys that touch it. Add a second wall, and reflecting to satisfy the first can break the zero condition at the second. We must reflect again, and again. This creates an infinite series, but each distant image usually matters less.

**Build it from what we already know.** Take logarithms of the lower and upper barriers. Their difference $L=\log(U/H)$ is the corridor width. Repeated reflections produce image sources spaced by $2L$. Alternatively solve the heat equation between two absorbing walls using sine waves: each sine is zero at both ends, and its amplitude fades exponentially over time.

**How it fits the earlier mathematics, and what changes.** This is not an infinite amount of computer work: we truncate a convergent series with an error check. Short-time images and long-time sine modes can have very different numerical behavior. Compare both, and do not confuse the symbol $L$ here with a rate-model loading later.


**The Big Picture (Plain-English Summary):**
Two parallel mirrors reflect a path back and forth forever; short maturities sum fast via images, while long maturities converge fast via standing sine waves. Building on Chapter 4, this chapter adds the next layer of mathematical or practical machinery. The goal is to connect the contractual question to a precise mathematical object without mistaking an approximation for an identity.

#### 1. New Jargon & Mathematical Dictionary
| Jargon / Symbol | Layman Intuition | Mathematical Definition & Role in This Chapter |
| :--- | :--- | :--- |
| **Infinite Image Series** | Infinite image sources enforce two absorbing walls by repeated reflections. | Infinite image sources enforce two absorbing walls by repeated reflections. |
| **Dihedral Reflection Group** | The reflection group records the transformations generated by the two walls. | The reflection group records the transformations generated by the two walls. |
| **Sturm–Liouville Eigenfunctions** | Sturm–Liouville eigenfunctions solve the spatial absorbing boundary problem. | Sturm–Liouville eigenfunctions solve the spatial absorbing boundary problem. |
| **Spectral Sine Series** | Sine-series modes decay exponentially with maturity and vanish at both walls. | Sine-series modes decay exponentially with maturity and vanish at both walls. |

#### 2. Step-by-Step Mathematical Demystification
- **Physical / Probabilistic Intuition:** Two parallel mirrors reflect a path back and forth forever; short maturities sum fast via images, while long maturities converge fast via standing sine waves.
- **Reading the Core Formula Left-to-Right:** For zero drift, x and y are log-distances from the lower barrier H and L is the log-width up to U. Each sine mode vanishes at both walls; higher modes decay faster.
- **The #1 Practitioner & Numerical Trap:** An image sum truncated too early can cancel badly. Compare image and spectral representations, especially for narrow corridors and long maturities; add the drift gauge when drift is nonzero.

**Core mathematical anatomy (notation consistent with this chapter):**

$$
\begin{aligned}p^A_0(T,x,y)&=\frac2L\sum_{n=1}^{\infty}\sin\!\left(\frac{n\pi x}{L}\right)\\&\quad\times\sin\!\left(\frac{n\pi y}{L}\right)e^{-n^2\pi^2\sigma^2T/(2L^2)},\\L&=\log(U/H).\end{aligned}
$$

**Symbol-by-symbol checkpoint:** Read every variable using the definitions in the dictionary above and the chapter below. Check the pricing measure, units, survival event, maturity and boundary conditions before reusing this equation in a different model.


Let $L<S_0<U$. Put $X_t=\ln(S_t/L)$, $x=\ln(S_0/L)$ and $a=\ln(U/L)$. The alive interval is $0<X_t<a$.

A reflection across zero maps $z\mapsto-z$. Reflection across $a$ maps $z\mapsto2a-z$. Composing them gives $z\mapsto z+2a$. Repeating creates the image families $x+2na$ and $-x+2na$ for every integer $n$.

![An infinite ladder of positive and negative reflected image sources](figures/double_reflections.png)

**Text-only image fallback:** imagine two mirrors at $0$ and $a$. The original source is $x$; a negative image is at $-x$; reflecting both repeatedly produces positive sources at $x+2na$ and negative sources at $-x+2na$ for every integer $n$.

**Plain English:** each correction for one wall spoils the other wall, requiring another correction, forever. The resulting *infinite* image series converges, so we can compute it using finitely many terms to a chosen tolerance.

The driftless killed density is

$$\boxed{\begin{aligned}
p^A_0(T,y\mid x) &= \sum_{n\in\mathbb Z}\left[\phi_v(y - x + 2na) - \phi_v(y + x + 2na)\right], \\
&\quad 0 < y < a,
\end{aligned}} \tag{27}$$

where $\phi_v(z)=e^{-z^2/(2v^2)}/(v\sqrt{2\pi})$ and $v=\sigma\sqrt T$.

**Plain English:** sum a repeating set of positive Gaussian images and subtract the negative ones. By symmetry, the density cancels at *both* walls.

The constant-drift density is obtained by multiplying the entire driftless kernel by the same endpoint likelihood factor:

$$\boxed{p^A_\mu(T,y\mid x)=e^{\mu(y-x)/\sigma^2-\mu^2T/(2\sigma^2)}p^A_0(T,y\mid x).} \tag{28}$$

**Plain English:** the drift adjustment does not alter the image lattice. It reweights the complete surviving density.

An equivalent drifted image expansion, used in the code, is

$$\boxed{\begin{aligned}
p^A_\mu(T, y \mid x) &= \sum_{n\in\mathbb Z}\Big[e^{-2na\mu/\sigma^2}p_\mu(T, y \mid x - 2na) \\
&\qquad\quad - e^{-2(x+na)\mu/\sigma^2}p_\mu(T, y \mid -x - 2na)\Big].
\end{aligned}} \tag{29}$$

**Plain English:** this form packages each image as an ordinary drifted Gaussian multiplied by its exact coefficient. It is convenient for integrating each term with normal CDFs.

For a double-knock-out call, $b=\max(0,\ln(K/L))$. If $K\ge U$ the price is zero. Otherwise define $G(z)=LM_1(z+\mu T;b,a)-KM_0(z+\mu T;b,a)$ and obtain

$$\boxed{\begin{aligned}
C_{DKO} &= e^{-rT}\sum_{n\in\mathbb Z}\Big[e^{-2na\mu/\sigma^2}G(x - 2na) \\
&\qquad\qquad\quad - e^{-2(x+na)\mu/\sigma^2}G(-x - 2na)\Big].
\end{aligned}} \tag{30}$$

**Plain English:** every term is a Gaussian CDF calculation. The infinite sum, not an expensive path simulation, enforces continuous monitoring of both walls.

![Killed transition density between two absorbing barriers](figures/double_density.png)

## 5.1 Spectral alternative

### 5.0A From one wall to two: deriving the sine-series kernel without magic

**Question.** A Brownian log-distance starts at $x\in(0,L)$ and is removed at either end of the corridor. What density describes its *surviving* destination $y$ after time $t$?

**Step 1, write the model and its boundaries.** Set $dX_t=\sigma\,dW_t$ and $D=\sigma^2/2$. The forward density satisfies

$$\partial_t p=D\partial_{yy}p,\qquad p(t,0\mid x)=p(t,L\mid x)=0,\qquad p(0,y\mid x)=\delta(y-x).$$

**Step 2, separate variables.** Try $p(t,y)=T(t)Y(y)$. Division by $DTY$ gives $T'/(DT)=Y''/Y=-k^2$. Thus $T(t)=e^{-Dk^2t}$ and $Y(y)=A\sin(ky)+B\cos(ky)$. The first absorbing wall forces $B=0$; the second forces $\sin(kL)=0$, hence $k_n=n\pi/L$ for integers $n\ge1$.

**Step 3, recover the point-source coefficients.** The orthogonality integral is

$$\int_0^L\sin(n\pi y/L)\sin(m\pi y/L)\,dy=\frac L2\,\mathbf1_{\{m=n\}}.$$

Expand the initial delta mass in these modes and multiply by the $m$th sine. Integration gives $a_m(x)=2\sin(m\pi x/L)/L$. Therefore

$$\boxed{p^A(t,y\mid x)=\frac2L\sum_{n=1}^\infty\sin\!\left(\frac{n\pi x}{L}\right)\sin\!\left(\frac{n\pi y}{L}\right)e^{-D(n\pi/L)^2t}.}$$

**Step 4, check the probability that survives.** Integrate over $0<y<L$. Even $n$ vanish because $\int_0^L\sin(n\pi y/L)dy=L[1-(-1)^n]/(n\pi)$. Hence

$$\boxed{\Pr_x(\tau_{\{0,L\}}>t)=\frac4\pi\sum_{j=0}^\infty\frac{\sin((2j+1)\pi x/L)}{2j+1}e^{-D((2j+1)\pi/L)^2t}.}$$

**School-level intuition.** A guitar string fixed at both ends can vibrate only in certain standing-wave shapes. A probability density trapped between absorbing walls uses the same shapes, except each fades exponentially instead of oscillating. The surviving probability is the total area under those fading shapes.

**Decoder.** $L$ is log-corridor width; $D$ is half the variance rate; $n$ counts modes; $\delta$ is a point mass; $\tau_{\{0,L\}}$ is the first exit time. **Independent tests:** verify both zero boundaries, integrate the density to obtain the survival series, and compare with the Chapter 5 image series at both short and long maturities. This derivation assumes *zero drift*; for nonzero constant drift use the endpoint likelihood-ratio transformation, not the same unweighted sine series.



Solve the driftless heat equation $p_t=(\sigma^2/2)p_{yy}$ with $p(t,0)=p(t,a)=0$. Separation $p(t,y)=F(t)G(y)$ yields $G''+k^2G=0$. Both zero boundaries require $k_n=n\pi/a$ and $G_n(y)=\sin(n\pi y/a)$. The time factor is $e^{-\sigma^2k_n^2t/2}$. Orthogonality fixes the coefficients, giving

$$p^A_0(T,y\mid x)=\frac2a\sum_{n=1}^\infty\sin\left(\frac{n\pi x}{a}\right)\sin\left(\frac{n\pi y}{a}\right)e^{-n^2\pi^2\sigma^2T/(2a^2)}. \tag{31}$$

**Plain English:** the same killed density is a sum of standing-wave modes. At long times, higher modes decay extremely quickly. Image series often win at short time; sine series often win at long time.



### 5.2 Reflection is a group of transformations

Let $R_0(z)=-z$ and $R_a(z)=2a-z$. Then $R_a\circ R_0(z)=z+2a$. The set of all compositions generates two orbits, $x+2na$ and $-x+2na$ for integers $n$. This is the algebraic reason there are **two image families**, not merely a handful of manually reflected points.

For the driftless kernel, pair terms under the substitutions $n\mapsto-n$ at $y=0$ and $n\mapsto-n-1$ at $y=a$. Each positive contribution is canceled by a negative image. The heat equation is linear, so the sum of Gaussian solutions is itself a solution, and the initial condition converges to a point mass at $x$ as $T\downarrow0$.

### 5.3 Derive the spectral coefficients, not just the eigenvalues

Orthogonality of the sine basis gives

$$\int_0^a\sin(n\pi y/a)\sin(m\pi y/a)dy=\frac a2\mathbf1_{\{n=m\}}.\tag{32}$$

**Reading the symbols:** distinct sine modes are orthogonal; each mode has squared norm $a/2$. Expand the initial delta mass $\delta(y-x)$ in this basis, multiply by the $m$th sine, integrate, and divide by $a/2$. The coefficient is $2\sin(m\pi x/a)/a$, producing (31).

The survival probability is the integral of the kernel over $(0,a)$. Integrating the sine in $y$ gives $a[1-(-1)^n]/(n\pi)$, so only odd modes contribute in the driftless case. This provides an independent numerical check against the image representation.

### 5.4 Which series should a programmer choose?

The image terms contain factors resembling $e^{-2n^2a^2/(\sigma^2T)}$: when $T$ is small, distant images die quickly. Spectral terms contain $e^{-n^2\pi^2\sigma^2T/(2a^2)}$: when $T$ is large, higher modes die quickly. A robust engine can switch representations based on the dimensionless ratio $\sigma^2T/a^2$. For extremely narrow corridors or long maturities, alternating image terms may cancel numerically, so use a spectral representation or higher precision rather than trusting a tiny negative price.

# 6. First passage: *when* does the wall get hit?

### 🔍 Chapter Decoder: Jargon, Intuition & Mathematical Anatomy

#### Before the Jargon: Why Does This Idea Exist?

**Meet the idea in everyday life.** Knowing that 30% of journeys touch a wall by year-end does not tell us whether they touched in January or December. That matters enormously when the contract pays a rebate immediately upon touch. The first-hit time is itself random, and its density describes when probability leaks out.

**Build it from what we already know.** Let $Q(t)=\mathbb P(\tau_H>t)$ be survival probability. The first-hit density is $f_\tau(t)=-Q\prime(t)$ when the derivative exists. In a diffusion PDE, the same quantity is the outward probability current at the absorbing wall. Integrating $f_\tau$ from zero to maturity gives the probability of a hit by then; weighting it by $e^{-rt}$ prices an at-hit cash payment.

**How it fits the earlier mathematics, and what changes.** Do not integrate the probability of being below the wall at each time and call it first passage. That integral measures expected time spent below, with units of years. A process drifting away from a single wall can also have a first-hit density integrating to less than one.


**The Big Picture (Plain-English Summary):**
Knowing the probability of being below the wall at time T is not the same as knowing when you first crossed it—because paths can cross and bounce back. Building on Chapter 5, this chapter adds the next layer of mathematical or practical machinery. The goal is to connect the contractual question to a precise mathematical object without mistaking an approximation for an identity.

#### 1. New Jargon & Mathematical Dictionary
| Jargon / Symbol | Layman Intuition | Mathematical Definition & Role in This Chapter |
| :--- | :--- | :--- |
| **First-Passage CDF / PDF** | The first-passage CDF integrates the first-hit PDF, which has inverse-time units. | The first-passage CDF integrates the first-hit PDF, which has inverse-time units. |
| **Inverse-Gaussian Distribution** | The inverse-Gaussian law describes hitting times when drift points toward the wall. | The inverse-Gaussian law describes hitting times when drift points toward the wall. |
| **Probability Flux (J)** | Probability flux measures the outward flow of surviving density at the boundary. | Probability flux measures the outward flow of surviving density at the boundary. |
| **At-Hit vs. At-Expiry Rebate** | At-hit and at-expiry rebates differ because payment times differ. | At-hit and at-expiry rebates differ because payment times differ. |

#### 2. Step-by-Step Mathematical Demystification
- **Physical / Probabilistic Intuition:** Knowing the probability of being below the wall at time T is not the same as knowing when you first crossed it—because paths can cross and bounce back.
- **Reading the Core Formula Left-to-Right:** The numerator x is starting log-distance above the lower wall; mu is drift away from the wall. Integrating the first-hit density over time yields a dimensionless hitting probability.
- **The #1 Practitioner & Numerical Trap:** Integrating the ordinary probability of being below the wall over time gives occupation time, not first-hit probability. At-hit rebates must be discounted at the random hit time.

**Core mathematical anatomy (notation consistent with this chapter):**

$$
\begin{aligned}f_{\tau}(t)&=\frac{x}{\sigma\sqrt{2\pi t^3}}\exp\!\left[-\frac{(x+\mu t)^2}{2\sigma^2t}\right],\\\mathbb P(\tau\le T)&=\int_0^T f_{\tau}(t)\,dt.\end{aligned}
$$

**Symbol-by-symbol checkpoint:** Read every variable using the definitions in the dictionary above and the chapter below. Check the pricing measure, units, survival event, maturity and boundary conditions before reusing this equation in a different model.


![A closer lower barrier reduces the probability of surviving to maturity.](figures/survival_by_maturity_and_barrier.png)

*Figure: A closer lower barrier reduces the probability of surviving to maturity.*

![First-hit time density changes with drift; upward drift can make total hitting probability less than one.](figures/inverse_gaussian_first_hit.png)

*Figure: First-hit time density changes with drift; upward drift can make total hitting probability less than one.*

Chapters 3 and 4 answered *whether* a path survives until maturity $T$ so we could pay a terminal option. Many real contracts, however, depend on **when** the barrier is touched:
* **American digital / one-touch options** pay a fixed cash amount $R$ the instant spot touches $H$ (or at maturity if touched at any point prior to $T$).
* **Knock-out options with rebates** pay a consolation rebate $R$ upon early termination at $\tau_H$, compensating the holder for losing the option.
* **Credit / structural default models (Merton / Black–Cox)** model default as the first passage of firm value below a debt threshold, requiring the term structure of default probabilities $\Pr(\tau \le T)$ across maturities.

To price any of these, we need the probability distribution of the **first-passage time** $\tau_0 = \inf\{t \ge 0 : X_t \le 0\}$ for $X_t = x + \mu t + \sigma W_t$, starting at $x = \ln(S_0/H) > 0$.

### Why Time-Integrating the Marginal Lognormal Density Is *Not* First Passage

A tempting beginner mistake is to compute $\int_0^T \Pr(S_s \le H)\,ds$—integrating the ordinary marginal normal/lognormal cumulative probability across time slices $s \in [0, T]$—thinking that adding up "the chance of being below $H$ at each instant" gives the hitting probability. **It does not.**

1. **Multiple-counting (lack of absorption):** The marginal lognormal density $p(s, y)$ is a snapshot at time $s$ that is completely blind to past history. If a path drops below $H$ at $s_1$ and stays below $H$ through $s_2$ and $s_3$, integrating $\Pr(S_s \le H)$ over time counts that same path over and over again—so the integral has units of **time** (years), not probability, and can easily exceed $1$.
2. **Missing quick hit-and-rebound paths:** A path that touches $H$ for an instant and bounces right back above $H$ contributes zero area to $\int_0^T \Pr(S_s \le H)\,ds$, even though it triggered knock-out with $100\%$ certainty.

| Time Integral Over $[t_1, t_2]$ | Integrand | Units & Meaning | When Practitioners Actually Use It |
| :--- | :--- | :--- | :--- |
| **$\int_{t_1}^{t_2} \Pr(S_s \le H)\,ds$** | Marginal terminal CDF $\Phi\!\left(\frac{-x - \mu s}{\sigma\sqrt{s}}\right)$ | **Years** (Expected *occupation time* spent below $H$) | Pricing **corridor / range-accrual notes** (which accrue a daily coupon for every day $S_s$ spends inside or outside a range) |
| **$\int_{t_1}^{t_2} f_\tau(s)\,ds$** | **First-passage density** $f_\tau(s)$ (absorbing wall flux) | **Dimensionless Probability** $\Pr(t_1 < \tau_0 \le t_2)$ | Pricing **one-touch options, knock-out rebates, and default timing** (where paths are killed on first touch) |

**Plain English:** Integrating the marginal lognormal probability over time measures **how long** the asset is expected to sit below the wall (used for range accruals). Integrating the first-passage density $f_\tau(s)$ measures **the chance of crossing the wall for the very first time** during $[t_1, t_2]$.

---

### Deriving the First-Passage CDF and Inverse-Gaussian Density

Start with the killed transition density $p^A_\mu(T, y \mid x)$ from Equation (15). Integrating $p^A_\mu(T, y \mid x)$ over the alive domain $y \in (0, \infty)$ gives the survival probability $\Pr(\tau_0 > T)$. Subtracting survival from $1$ yields the **first-passage cumulative distribution function (CDF)**:

$$F_\tau(T) = \Pr(\tau_0 \le T) = 1 - \int_0^\infty p^A_\mu(T, y \mid x)\,dy = \Phi\!\left(\frac{-x-\mu T}{\sigma\sqrt T}\right) + e^{-2\mu x/\sigma^2}\Phi\!\left(\frac{-x+\mu T}{\sigma\sqrt T}\right). \tag{33}$$

**Plain English:** The first term $\Phi((-x-\mu T)/(\sigma\sqrt{T}))$ counts paths that finish below the barrier at maturity $T$. The second term $e^{-2\mu x/\sigma^2}\Phi((-x+\mu T)/(\sigma\sqrt{T}))$ is the drift-weighted mirror contribution: it counts paths that touched $H$ earlier and bounced back above $H$ by maturity. Notice that when $\mu = 0$, both terms are equal, so $\Pr(\tau_0 \le T) = 2\,\Pr(X_T \le 0)$—hitting probability is exactly double the terminal below-barrier probability.

Differentiating $F_\tau(t)$ with respect to $t$ (derived step-by-step in Section 6.2) yields the **first-passage time density**:

$$\boxed{f_\tau(t) = \frac{x}{\sigma\sqrt{2\pi t^3}}\exp\!\left[-\frac{(x+\mu t)^2}{2\sigma^2t}\right], \qquad t > 0.} \tag{34}$$

**Plain English:** This is the probability density of the *first* hit time—not the density of the asset at the barrier at a random later time. Notice the $t^{-3/2}$ prefactor: for $t \downarrow 0$, the exponential $\exp(-x^2/(2\sigma^2 t))$ crushes the density to $0$ (a continuous Brownian path cannot teleport across distance $x > 0$ in zero time), while for large $t$, $f_\tau(t)$ decays like $t^{-3/2}$ when $\mu = 0$ and exponentially when $\mu \ne 0$.

#### Connection to the Inverse-Gaussian Distribution
When the process drifts *toward* the lower barrier ($\mu < 0$, write $\delta = -\mu > 0$), hitting is certain ($F_\tau(\infty) = 1$), and Equation (34) is the exact probability density of an **Inverse-Gaussian distribution** $\tau_0 \sim \mathrm{IG}(\mu_{\text{hit}}, \lambda_{\text{shape}})$ with:

$$\mu_{\text{hit}} = \mathbb E[\tau_0] = \frac{x}{|\mu|}, \qquad \lambda_{\text{shape}} = \frac{x^2}{\sigma^2}, \qquad \operatorname{Var}(\tau_0) = \frac{x\sigma^2}{|\mu|^3}.$$

**Reading the symbols:** The expected hitting time $\mathbb E[\tau_0] = x / |\mu|$ is simply distance divided by drift speed—the exact same arrival time a deterministic particle moving at speed $|\mu|$ would take, even though individual Brownian paths arrive randomly around that mean with variance $x\sigma^2/|\mu|^3$. When $\mu > 0$ (drifting *away* from the wall), $f_\tau(t)$ is a **defective** inverse-Gaussian density whose total integral over $(0, \infty)$ is $e^{-2\mu x/\sigma^2} < 1$.

![First passage density for different drifts](figures/first_passage.png)

---

### Pricing Rebates and One-Touch Options: At-Hit vs. At-Expiry

With $f_\tau(t)$ and $F_\tau(T)$ in hand, we can value both major rebate conventions under deterministic interest rate $r$:

1. **Rebate Paid *At Expiry* ($T$):**
   If a fixed cash amount $R$ is paid at maturity $T$ whenever the barrier was touched at any time $\tau_0 \le T$, the payment date is fixed at $T$, so discounting pulls outside the expectation:
   $$V_{\text{reb, expiry}} = R\,e^{-rT}\,\Pr(\tau_0 \le T) = R\,e^{-rT}\,F_\tau(T).$$
2. **Rebate Paid *Immediately On First Touch* ($\tau_0$):**
   If $R$ is paid at the random hitting instant $\tau_0 \le T$, each possible hitting date $t \in (0, T]$ is discounted by $e^{-rt}$:
   $$V_{\text{rebate}} = R\int_0^T e^{-rt}\,f_\tau(t)\,dt. \tag{35}$$
   **Closed-form shortcut (Reiner–Rubinstein):** Notice that $e^{-rt} f_\tau(t)$ simply shifts the exponent inside (34) by adding $2r\sigma^2 t^2$ to $(x + \mu t)^2$. Completing the square inside the exponent defines an effective rate-adjusted drift $\tilde{\mu} = \sqrt{\mu^2 + 2r\sigma^2}$, turning (35) into a closed-form two-CDF formula:
$$\begin{aligned}
V_{\text{reb, hit}} &= R\Bigg[\left(\frac{H}{S_0}\right)^{(\mu + \tilde{\mu})/\sigma^2}\Phi\!\left(\frac{-x + \tilde{\mu}T}{\sigma\sqrt{T}}\right) \\
&\qquad + \left(\frac{H}{S_0}\right)^{(\mu - \tilde{\mu})/\sigma^2}\Phi\!\left(\frac{-x - \tilde{\mu}T}{\sigma\sqrt{T}}\right)\Bigg].
\end{aligned}$$

**Worked numerical example:** Take our Chapter 4 benchmark ($S_0 = 100$, $H = 80$, $r = 3\%$, $q = 1\%$, $\sigma = 20\%$, $T = 1$, so $x = \ln(100/80) \approx 0.22314$ and $\mu = 0$) with a $R = 10$ cash rebate upon touching $H = 80$:
* Since $\mu = 0$, the hitting probability by $T = 1$ is $F_\tau(1) = 2\,\Phi(-0.22314 / 0.20) = 2\,\Phi(-1.11572) \approx 0.26454$ ($26.45\%$).
* **Rebate paid at expiry ($T=1$):** $V_{\text{reb, expiry}} = 10 \times e^{-0.03} \times 0.26454 \approx \mathbf{2.5672}$.
* **Rebate paid immediately at hit ($\tau_0$):** With $\tilde{\mu} = \sqrt{0 + 2(0.03)(0.04)} \approx 0.04899$, evaluating the closed-form integral (35) gives $V_{\text{reb, hit}} \approx \mathbf{2.6024}$—worth about $0.0352$ ($1.37\%$) more because receiving cash earlier earns $r = 3\%$ interest until maturity.

---

### 6.1A Derive first-hit density from the probability leaving the alive region

Take a log-distance $X_t=x+\mu t+\sigma W_t$, starting at $x>0$, killed at zero. Its alive density $p^A(t,y\mid x)$ satisfies $p_t=-\mu p_y+(\sigma^2/2)p_{yy}$ on $y>0$, with $p(t,0)=0$. Define survival $M(t)=\int_0^\infty p^A(t,y\mid x)dy$. Integrate the PDE in $y$:

$$M'(t)=\left[-\mu p^A+\frac{\sigma^2}{2}p_y^A\right]_{0}^{\infty}=-\frac{\sigma^2}{2}p_y^A(t,0\mid x),$$

assuming vanishing flux at infinity. Thus the *positive* first-hit density is $f_\tau(t)=-M'(t)=(\sigma^2/2)p_y^A(t,0\mid x)$. Insert the drifted image kernel and differentiate at $y=0$:

$$\boxed{f_\tau(t)=\frac{x}{\sigma\sqrt{2\pi t^3}}\exp\left[-\frac{(x+\mu t)^2}{2\sigma^2t}\right].}$$

**What happened in plain English?** Imagine 1,000 possible price journeys, all initially above the barrier. As time passes, some journeys touch the wall and are removed. The survival probability is the fraction still alive. The negative rate at which that fraction decreases is the first-hit-time density. The derivative at the wall measures how quickly probability is flowing out.

**Decoder:** $x$ is initial log-distance to the wall, $\mu$ log drift, $\sigma$ log volatility, $y$ destination distance, $p^A$ surviving density, and $M$ surviving probability. **Checks:** $f_\tau$ has units inverse time; for $\mu>0$, total hitting probability is $e^{-2\mu x/\sigma^2}<1$, so the density need not integrate to one. This is a *defective* time density, not a numerical error. See F.3.5 and Chapter 22 for independent integration.

## 6.1 The probability-flux viewpoint

Reflection only works when the drift and diffusion coefficients are constant (or exponential-linear). How do we define the first-passage density $f_\tau(t)$ in general diffusions like Dupire local volatility or Hull–White? By viewing probability as a conserved fluid flowing out of the absorbing boundary.

For a general one-dimensional diffusion $dX_t = b(X_t, t)\,dt + a(X_t, t)\,dW_t$, the forward transition density $p(t, x)$ satisfies the **Fokker–Planck (forward Kolmogorov) conservation equation**:

$$\frac{\partial p}{\partial t} = -\frac{\partial}{\partial x}\big[b(x, t)\,p\big] + \frac{1}{2}\frac{\partial^2}{\partial x^2}\big[a(x, t)^2\,p\big] = -\frac{\partial J}{\partial x},$$

where $J(t, x) = b(x, t)\,p(t, x) - \frac{1}{2}\frac{\partial}{\partial x}\big[a(x, t)^2\,p(t, x)\big]$ is the **probability current (flux)**—the net rate at which probability mass crosses point $x$ from left to right.

For a lower absorbing wall $H(t)$, the total surviving probability mass at time $t$ is $Q(t) = \int_{H(t)}^\infty p^A(t, x)\,dx$. Differentiate $Q(t)$ with respect to $t$ using Leibniz's rule:

$$Q'(t) = -H'(t)\,p^A(t, H(t)) + \int_{H(t)}^\infty \frac{\partial p^A}{\partial t}(t, x)\,dx = 0 - \int_{H(t)}^\infty \frac{\partial J}{\partial x}(t, x)\,dx = J(t, H(t)^+),$$

because $p^A(t, H(t)) = 0$ at the absorbing wall and $J(t, \infty) = 0$. Since hitting probability $F_\tau(t) = 1 - Q(t)$ increases at rate $f_\tau(t) = -Q'(t)$, we obtain the general **probability-flux identity** for a lower absorbing boundary:

$$\boxed{f_\tau(t) = -J(t, H(t)^+).} \tag{36}$$

Conversely, for an **upper** absorbing wall $U(t)$ (or at the upper edge $x = a$ of a double-barrier corridor), probability leaks out from left to right across the boundary, so the exit flux carries a plus sign: $f_{\tau, U}(t) = +J(t, U(t)^-)$.

**Plain English:** Hitting probability is literally the probability fluid leaking *out* through the absorbing wall. Because $p^A = 0$ on the boundary, the convective drift part $b\,p^A$ vanishes right at the wall, leaving purely diffusive leakage: for constant diffusion coefficient $a = \sigma$, this reduces to $f_\tau(t) = +\frac{\sigma^2}{2}\left.\frac{\partial p^A}{\partial x}\right|_{x = H^+}$ at a lower wall and $f_{\tau, U}(t) = -\frac{\sigma^2}{2}\left.\frac{\partial p^A}{\partial x}\right|_{x = U^-}$ at an upper wall (both positive, since $p^A > 0$ inside the alive region). That spatial slope at the wall survives in general local-volatility and interest-rate PDEs even when simple mirror reflection fails.


---

### 6.2 Derive the first-passage density by differentiating survival

Let $X_t=x+\mu t+\sigma W_t$ start at $x>0$, with $\sigma>0$, and let $\tau=\inf\{t\ge0:X_t\le0\}$. The exact cumulative probability of a first hit by time $t>0$ is

$$F_\tau(t)=\Phi(A(t))+e^{-2\mu x/\sigma^2}\Phi(B(t)),\qquad A(t)=\frac{-x-\mu t}{\sigma\sqrt t},\quad B(t)=\frac{-x+\mu t}{\sigma\sqrt t}.$$

**Everyday explanation.** The first normal probability counts trajectories ending beyond the wall; the weighted mirror term restores trajectories that hit the wall and subsequently recovered. The exponential is a likelihood weight, not an independent probability.

**Decoder.** $x$ is initial distance above the wall, $\mu$ is drift per unit time, $\sigma$ is Brownian scale per square-root time, $\Phi$ is the standard-normal CDF, and $\phi=\Phi'$ its density.

Differentiate the two standardized arguments using $d(t^{-1/2})/dt=-\tfrac12t^{-3/2}$ and $d(t^{1/2})/dt=\tfrac12t^{-1/2}$:

$$\begin{aligned}A'(t)&=\frac{x-\mu t}{2\sigma t^{3/2}},\\B'(t)&=\frac{x+\mu t}{2\sigma t^{3/2}}.\end{aligned}$$

To simplify the CDF derivative, verify the Gaussian mirror identity directly:

$$\begin{aligned}\log\frac{e^{-2\mu x/\sigma^2}\phi(B(t))}{\phi(A(t))}&=-\frac{2\mu x}{\sigma^2}-\frac{B(t)^2-A(t)^2}{2}\\&=-\frac{2\mu x}{\sigma^2}+\frac{2\mu x}{\sigma^2}=0.\end{aligned}$$

Thus $e^{-2\mu x/\sigma^2}\phi(B)=\phi(A)$, and the chain rule gives

$$\begin{aligned}f_\tau(t)=F_\tau'(t)&=\phi(A)A'+e^{-2\mu x/\sigma^2}\phi(B)B'\\&=\phi(A)\frac{2x}{2\sigma t^{3/2}}\\&=\frac{x}{\sigma\sqrt{2\pi t^3}}\exp\!\left[-\frac{(x+\mu t)^2}{2\sigma^2t}\right].\end{aligned}$$

**Sanity checks.** At $\mu=0$, $F_\tau(t)=2\Phi(-x/(\sigma\sqrt t))$. As $t\to\infty$, the total hitting probability is $1$ for $\mu\le0$ and $e^{-2\mu x/\sigma^2}$ for $\mu>0$. Consequently the latter density integrates to less than one. Units of $f_\tau$ are inverse time, as required for a time density.

### 6.3 Eventual hitting is not always certain

What happens if we wait forever ($T \to \infty$)? Examine the asymptotic limits of $A(T) = (-x - \mu T)/(\sigma\sqrt{T})$ and $B(T) = (-x + \mu T)/(\sigma\sqrt{T})$ in Equation (33):

* **Zero or downward drift ($\mu \le 0$):** As $T \to \infty$, $A(T) \to +\infty$ (when $\mu < 0$) or $0$ (when $\mu = 0$), while $B(T) \to -\infty$ (when $\mu < 0$) or $0$ (when $\mu = 0$). In both cases, $\Phi(A(T)) + e^{-2\mu x/\sigma^2}\Phi(B(T)) \to 1$. Even if $\mu = 0$ (a fair coin flip at every step), a one-dimensional Brownian motion is **recurrent**—given infinite time, it hits any barrier with probability $1$, even though its expected waiting time $\mathbb E[\tau_0] = \infty$ is infinite!
* **Upward drift away from the lower wall ($\mu > 0$):** As $T \to \infty$, $A(T) \to -\infty$ so $\Phi(A(T)) \to 0$, while $B(T) \to +\infty$ so $\Phi(B(T)) \to 1$. Consequently,
  $$\lim_{T \to \infty} \Pr(\tau_0 \le T) = e^{-2\mu x/\sigma^2} = \left(\frac{H}{S_0}\right)^{2\mu/\sigma^2} < 1.$$
  Because positive drift carries the asset away faster than diffusion can pull it back, a positive fraction $1 - e^{-2\mu x/\sigma^2}$ of paths **never** touch the lower barrier, even over an infinite horizon. This is the **defective inverse-Gaussian** regime: $f_\tau(t)$ integrates over $(0, \infty)$ to strictly less than $1$.

**Double barriers (two-sided exit):** For a **double** barrier $L < S_0 < U$, the process is trapped inside a finite corridor $(0, a)$ of width $a = \ln(U/L)$. Under any nondegenerate Brownian volatility ($\sigma > 0$), eventual exit from a finite interval is **certain** ($\Pr(\tau_{L,U} < \infty) = 1$) regardless of drift $\mu$. The total exit-time density splits cleanly into two directional probability fluxes—lower-wall exit $f_{\tau, L}(t) = -J(t, 0^+)$ and upper-wall exit $f_{\tau, U}(t) = +J(t, a^-)$—whose sum equals the derivative of the total exit probability. Separating those two fluxes is essential whenever a double-no-touch or double-knock-out contract pays **different rebates** depending on whether the lower wall $L$ or upper wall $U$ was breached first.

# 7. Time-dependent barriers: bend the wall, or straighten it

### 🔍 Chapter Decoder: Jargon, Intuition & Mathematical Anatomy

#### Before the Jargon: Why Does This Idea Exist?

**Meet the idea in everyday life.** Imagine recording the first person to enter a room at each minute. To explain how many people are in the room at 3 p.m., you can add the contributions from people who first entered at 1 p.m., 2 p.m., and every time in between. The equation must sum over earlier entry times. That looks like memory, but it is bookkeeping of first arrivals, not a claim that each person’s motion remembers their past.

**Build it from what we already know.** For a moving boundary $h(t)$, any unrestricted path found on that boundary at time $t$ must have first touched it at some earlier time $s\leq t$. Condition on that *first* hit and use the Markov property to propagate freely from $h(s)$ to $h(t)$:

$$
\begin{aligned}
p(t,h(t)\mid0,x_0) &= \int_0^t f_\tau(s)\,\\
&\quad p(t,h(t)\mid s,h(s))\,ds.
\end{aligned}
$$

This is a Volterra integral equation: the unknown $f_\tau(s)$ appears inside an integral whose upper limit is the current time. It is **causal** because tomorrow’s first hits cannot contribute to today’s density.

**How it fits the earlier mathematics, and what changes.** GBM can remain Markov, and its discounted traded price can remain a martingale under the appropriate numeraire. Neither statement says that a *first-passage distribution* cannot be reconstructed by integrating over earlier hit times. A Parisian contract genuinely adds a stopwatch state: cumulative time adds spells; consecutive time resets. Once that clock is included, the enlarged state can be Markov even though spot alone cannot describe the contract.


**The Big Picture (Plain-English Summary):**
A slanted wall can be straightened by tilting the drift; a curved wall forces us to add up all earlier first-hit moments via a Volterra memory integral; Parisian options add a stopwatch below the wall. Building on Chapter 6, this chapter adds the next layer of mathematical or practical machinery. The goal is to connect the contractual question to a precise mathematical object without mistaking an approximation for an identity.

#### 1. New Jargon & Mathematical Dictionary
| Jargon / Symbol | Layman Intuition | Mathematical Definition & Role in This Chapter |
| :--- | :--- | :--- |
| **Exponential Barrier** | An exponential barrier has constant log-wall velocity and a constant relative drift. | An exponential barrier has constant log-wall velocity and a constant relative drift. |
| **Window / Step Barrier** | Windows and steps switch monitoring on or change the wall at contractual dates. | Windows and steps switch monitoring on or change the wall at contractual dates. |
| **Volterra Integral Equation** | A Volterra equation determines first-hit contributions from earlier times. | A Volterra equation determines first-hit contributions from earlier times. |
| **Parisian Clocks (Cumulative vs. Consecutive)** | Cumulative Parisian time adds spells | Cumulative Parisian time adds spells; consecutive time resets after recovery. |
| **Arcsine Law** | The arcsine law is a special driftless Brownian occupation-time benchmark. | The arcsine law is a special driftless Brownian occupation-time benchmark. |

#### 2. Step-by-Step Mathematical Demystification
- **Physical / Probabilistic Intuition:** A slanted wall can be straightened by tilting the drift; a curved wall forces us to add up all earlier first-hit moments via a Volterra memory integral; Parisian options add a stopwatch below the wall.
- **Reading the Core Formula Left-to-Right:** The moving barrier is subtracted in log coordinates, so its relative speed enters the drift. A_t is a stopwatch that accumulates time below the wall.
- **The #1 Practitioner & Numerical Trap:** A curved wall generally invalidates one-image reflection. Do not confuse cumulative Parisian time with a consecutive excursion clock that resets on recovery.

**Core mathematical anatomy (notation consistent with this chapter):**

$$
\begin{aligned}X_t&=\log\!\left(\frac{S_t}{H(t)}\right),\\dX_t&=\left(r-q-\frac{\sigma^2}{2}-\frac{H^{\prime}(t)}{H(t)}\right)dt\\&\quad+\sigma\,dW_t,\\A_t&=\int_0^t\mathbf1_{\{S_s<H(s)\}}\,ds.\end{aligned}
$$

**Symbol-by-symbol checkpoint:** Read every variable using the definitions in the dictionary above and the chapter below. Check the pricing measure, units, survival event, maturity and boundary conditions before reusing this equation in a different model.


![A moving barrier changes the stopping rule even if the underlying dynamics are unchanged.](figures/moving_barrier_stochastic_paths.png)

*Figure: A moving barrier changes the stopping rule even if the underlying dynamics are unchanged.*

Real structured products rarely keep a barrier fixed at one level from issue to expiry:
* **Step-down / step-up barriers:** Autocallables and callable notes routinely lower the redemption trigger every quarter (e.g., $100\% \to 95\% \to 90\%$) so the issuer can call the note even in a flat or mildly declining market.
* **Window / partial-time barriers:** Many FX and equity barriers are active only during an initial "front-end" window $[0, T_1]$ or a "rear-end" window $[T_1, T]$ (where the barrier jumps to $0$ or $+\infty$ outside the active window).
* **Exponential / growth-adjusted barriers:** Growth-linked notes or forward-starting triggers sometimes index the barrier to risk-free carry, $H(t) = H_0 e^{\beta t}$.

How do we price a diffusion hitting a moving wall $H(t)$? The first instinct is a coordinate change that **straightens the wall back to zero**.

### Straightening the Wall via Relative Log-Distance

For a positive, piecewise-differentiable lower barrier $H(t) > 0$, define the relative log-distance above the moving wall:

$$X_t = \ln\!\left(\frac{S_t}{H(t)}\right) = \ln S_t - \ln H(t), \qquad x = \ln\!\left(\frac{S_0}{H(0)}\right) > 0.$$

Because $\ln H(t)$ is a smooth deterministic function of time (zero quadratic variation), applying Itô's lemma to $\ln S_t$ and ordinary differentiation to $-\ln H(t)$ yields:

$$dX_t = \left[\mu - \frac{d}{dt}\ln H(t)\right]dt + \sigma\,dW_t, \qquad S_t \le H(t) \iff X_t \le 0. \tag{39}$$

**Plain English:** By measuring spot relative to the moving barrier, the wall is pinned cleanly back at $X_t = 0$—but the barrier's velocity $\frac{d}{dt}\ln H(t) = H'(t)/H(t)$ is transferred directly into the drift of $X_t$. If the barrier rises faster than the asset's log-drift ($\beta > \mu$), the relative drift $\widehat{\mu} = \mu - \beta$ turns negative, pulling $X_t$ toward the wall at zero.

### Taxonomy of Moving Barriers: When Does Reflection Survive?

Whether Equation (39) admits a closed-form mirror formula depends entirely on the shape of $\ln H(t)$:

| Barrier Geometry $H(t)$ | Log-Wall Velocity $\frac{d}{dt}\ln H(t)$ | Relative Drift $\widehat{\mu}(t)$ | Exact Pricing Route |
| :--- | :--- | :--- | :--- |
| **Exponential:** $H(t) = H_0 e^{\beta t}$ | Constant: $\beta$ | **Constant:** $\widehat{\mu} = \mu - \beta$ | **Exact 1-image reflection** (Section 7.1) using $\widehat{\mu}$ and terminal barrier $H(T)$ |
| **Double Exponential (Parallel):** $L(t)=L_0 e^{\beta t},\; U(t)=U_0 e^{\beta t}$ | Constant: $\beta$ on both walls | **Constant:** $\widehat{\mu} = \mu - \beta$, constant log-width $a = \ln(U_0/L_0)$ | **Exact infinite image / sine series** (Chapter 5) with drift $\widehat{\mu} = \mu - \beta$ |
| **Piecewise-Constant / Window:** $H(t) = H_k$ on $(t_{k-1}, t_k]$ | Zero inside each window; jumps at $t_k$ | Constant $\mu$ inside each window | **Chapman–Kolmogorov chaining** of killed kernels $p^A_\mu$ or killed-cell matrices (Chapter 11) |
| **Quadratic / General Curved:** $H(t) = H_0 e^{\beta t + \gamma t^2}$ | Time-varying: $\beta + 2\gamma t$ | **Time-dependent:** $\mu - \beta - 2\gamma t$ | Single image fails; solve **Volterra integral equation** (40) or **time-sliced FFT / PDE** (Ch. 13, 23) |

**Double barriers with *different* growth rates:** If $L(t) = L_0 e^{\beta_L t}$ and $U(t) = U_0 e^{\beta_U t}$ with $\beta_L \ne \beta_U$, the log-corridor width $a(t) = \ln(U_0/L_0) + (\beta_U - \beta_L)t$ expands or shrinks linearly in time. Even after straightening one wall, the second wall moves linearly in log-space, breaking the periodic reflection lattice of Chapter 5 and requiring a Volterra system, moving-grid PDE, or time-sliced FFT/quadrature.

---

### 7.1 Exponential barriers: derive the adjusted payoff carefully

Take an exponentially growing or decaying barrier $H(t) = H_0 e^{\beta t}$. Then $\frac{d}{dt}\ln H(t) = \beta$ is constant, so $X_t = \ln(S_t/H(t))$ has constant effective drift

$$\widehat{\mu} = \mu - \beta = r - q - \frac{1}{2}\sigma^2 - \beta.$$

Because $\widehat{\mu}$ is constant, Merton's constant-drift reflection kernel $p^A_{\widehat{\mu}}(T, y \mid x)$ from Equation (15) holds **identically** with $x = \ln(S_0/H_0)$, Gaussian means $m_\pm = \pm x + \widehat{\mu}T$, and drift-reflection image weight $w = e^{-2\widehat{\mu}x/\sigma^2}$.

**The terminal-level trap:** At maturity $T$, a surviving path at log-distance $y = X_T > 0$ has terminal asset price $S_T = H(T)e^y = H_0 e^{\beta T} e^y$—**not** $H_0 e^y$. Consequently, the in-the-money threshold above both the strike $K$ and the terminal barrier $H(T)$ is $b = \max(0, \ln[K/H(T)])$, and the down-and-out call price is:

$$V = e^{-rT}\int_{\max(0,\ln[K/H(T)])}^\infty \big[H(T)e^y - K\big]\,p^A_{\widehat{\mu}}(T, y \mid x)\,dy. \tag{41}$$

**Reading the symbols:** Two distinct adjustments occur simultaneously:
1. Inside the killed density $p^A_{\widehat{\mu}}$, $\mu$ is replaced by $\widehat{\mu} = \mu - \beta$ (changing both the Gaussian means $m_\pm$ and the mirror weight $w$).
2. Inside the terminal payoff and lower integration limit $b$, $H_0$ is replaced by $H(T) = H_0 e^{\beta T}$.
Missing either change produces a wrong price even though the reflected density itself is exact. (This exact formula serves as our ground-truth benchmark in Chapter 23 when measuring the time-slicing monitoring bias of `moving_barrier_fft`.)

#### How Window & Step Barriers Chain Exact Killed Kernels
What if a barrier is piecewise constant—for instance, a **front-end window barrier** where $H(t) = H_1$ for $t \in [0, T_1]$ and $H(t) = 0$ (no barrier) for $t \in (T_1, T]$? We do **not** need a PDE or Monte Carlo: by the Markov (Chapman–Kolmogorov) property, we simply propagate the killed density $p^A_\mu(T_1, y \mid x)$ across the active window $[0, T_1]$, and then integrate each surviving state $y > 0$ against the unrestricted Black–Scholes call price $C_{BS}(H_1 e^y, K, T - T_1)$ over the remaining window:

$$V_{\text{front-window}} = e^{-r T_1}\int_0^\infty C_{BS}\!\left(H_1 e^y, K, T - T_1\right) p^A_\mu(T_1, y \mid x)\,dy.$$

Because $C_{BS}$ is known in closed form, this is a smooth **one-dimensional integral** (computable to a separately verified quadrature tolerance using Gauss–Legendre quadrature, Chapter 22) that enforces continuous monitoring during $[0, T_1]$ with zero discretization error. Multi-step barriers generalize the same idea via the sub-stochastic killed-cell matrices $Q^{(i)}$ of Section 11.1.

---

### 7.2 Curved boundaries and the Volterra equation

Why does a quadratic exponential barrier $H(t) = H_0 e^{\beta t + \gamma t^2}$ (where $\widehat{\mu}(t) = \mu - \beta - 2\gamma t$) destroy the single-image reflection formula?

Look back at Section 3.3: Girsanov's likelihood ratio between a drifted Brownian path and a driftless Brownian path over $[0, T]$ is

$$\frac{d\mathbb P_{\widehat{\mu}}}{d\mathbb P_0} = \exp\!\left(\frac{1}{\sigma^2}\int_0^T \widehat{\mu}(s)\,dX_s - \frac{1}{2\sigma^2}\int_0^T \widehat{\mu}(s)^2\,ds\right).$$

When $\widehat{\mu}$ is constant, $\int_0^T \widehat{\mu}\,dX_s = \widehat{\mu}(X_T - X_0)$ depends **only on the endpoints**, so every path starting at $x$ and ending at $y$ shares the exact same likelihood factor regardless of *when* it hit zero. When $\widehat{\mu}(s)$ varies with time, integration by parts leaves a path-dependent integral $-\frac{1}{\sigma^2}\int_0^T \widehat{\mu}'(s) X_s\,ds$: paths that touch the wall early spend their post-hit journey in a different drift regime than paths that touch late, so a single mirror image at $-x$ can no longer match all hitting trajectories simultaneously.

#### Deriving the First-Passage Volterra Integral Equation
Instead of reflection, we decompose all unrestricted paths in log-price space $Z_t = \ln S_t$ (with smooth log-boundary $h(t) = \ln H(t)$) into two mutually exclusive sets: paths that never touched $h(\cdot)$ up to time $t$, and paths whose **first hit** occurred at some unique instant $s \in (0, t]$:

$$p(t, y \mid 0, z_0) = p^A(t, y) + \int_0^t f_\tau(s)\,p(t, y \mid s, h(s))\,ds. \tag{40}$$

Rearranging for the killed density gives Equation (42):

$$p^A(t, y) = p(t, y \mid 0, z_0) - \int_0^t f_\tau(s)\,p(t, y \mid s, h(s))\,ds, \qquad h(s) = \ln H(s). \tag{42}$$

**Reading the symbols:** $p(t, y \mid s, z) = \frac{1}{\sigma\sqrt{2\pi(t-s)}}\exp\!\left[-\frac{(y - z - \mu(t-s))^2}{2\sigma^2(t-s)}\right]$ is the unrestricted Gaussian transition density from $(s, z)$ to $(t, y)$, and $f_\tau(s)$ is the unknown first-passage density at time $s$. By the strong Markov property, once a path hits $h(s)$ for the first time at $s$, it evolves freely afterward with transition density $p(t, y \mid s, h(s))$.

Now evaluate (40) right on the absorbing boundary $y = h(t)$, where $p^A(t, h(t)) = 0$ identically:

$$p(t, h(t) \mid 0, z_0) = \int_0^t f_\tau(s)\,p(t, h(t) \mid s, h(s))\,ds.$$

**Plain English:** Every unrestricted path that happens to sit on the boundary $h(t)$ at time $t$ *must* have had a first hit at some earlier or equal time $s \le t$. Because the Gaussian kernel $p(t, h(t) \mid s, h(s)) \sim \frac{1}{\sigma\sqrt{2\pi(t-s)}}$ blows up like $(t - s)^{-1/2}$ as $s \uparrow t$, this is a **weakly singular Volterra integral equation of the first kind**. Naive endpoint quadrature fails at $s = t$; instead, we integrate the $(t - s)^{-1/2}$ singularity analytically across each time cell using **product integration** (derived in Section 22.4 and Equation 111) to recover $f_\tau(s)$, and then substitute $f_\tau(s)$ back into (40) to integrate the terminal option payoff. **Reflection remains a conceptual guide, but for curved boundaries it is not an automatic algebraic shortcut.**




<!-- BEGIN REBUILT MANUSCRIPT 10 -->
#### First, let us understand what we are doing

A cumulative Parisian stopwatch pauses when price recovers. A consecutive stopwatch resets to zero. These are genuinely different contracts.

**A worked calculation with ordinary numbers.** Two below-barrier spells of 0.4 and 0.7 day knock out a cumulative one-day contract (1.1 days total), but not a consecutive one-day contract (longest spell 0.7 day).

**What can fool us?** A discrete grid can miss tiny excursions. Continuous excursion theory and local time are needed for exact continuous-monitoring statements.


### Parisian barriers: two stopwatches and their PDE states

Let $X_t$ be a continuous diffusion and $h$ the lower level. The cumulative occupation clock is $A_t=\int_0^t\mathbf1_{\{X_s<h\}}ds$. A cumulative Parisian knockout occurs when $A_t\ge d$. The **consecutive** clock $E_t$ instead measures the age of the current uninterrupted below-wall excursion and resets to zero when $X$ returns to $h$ from below. The two events are not interchangeable.

For a cumulative contract, augment the state by $a$. In time-to-maturity $\tau$, with diffusion generator $\mathcal L_x$, the alive continuation satisfies

$$\partial_\tau V=\mathcal L_xV+\mathbf1_{\{x<h\}}\partial_aV-rV,\qquad 0\le a<d.$$

The terminal condition is $V(0,x,a)=g(x)$ for untriggered states; the absorbing duration boundary is $V(\tau,x,d)=0$ for a zero-rebate knockout. **Why the new derivative?** During a tiny interval $dt$ below the wall, the clock advances by $dt$, so Taylor expansion adds $V_a dt$. For the consecutive contract, use excursion age $e$ with the same age drift below $h$ but reset $e\mapsto0$ upon recovery; the reset/interface condition is essential and cannot be obtained merely by changing $a$ to $e$ in the cumulative PDE.

**Worked path:** below-wall spells of $0.4$ and $0.7$ day trigger a cumulative one-day contract ($1.1$ total) but not a consecutive one-day contract (maximum uninterrupted $0.7$). For a driftless Brownian motion started at the wall, the occupation fraction $A_T^+/T$ obeys the arcsine law with density $1/[\pi\sqrt{u(1-u)}]$ for $0<u<1$; this is a **special benchmark**, not a general Parisian price. Numerically use an augmented-state PDE, occupation-time transform with inversion, or path simulation with monitoring refinement; endpoint-only time counting misses short excursions.

### Parisian, occupation-time and excursion-based options


## Reader contract and assumptions

Every displayed equation below has an everyday-language explanation and a mathematical decoder. The derivation paragraphs give intermediate reasoning, but some deep theorem proofs and specialized production implementations remain outstanding. Symbols are locally defined, not silently imported from other chapters.

The key distinction throughout is between an exact model identity, an approximation requiring convergence analysis, a market convention, and an empirical calibration claim. These must never be confused.

## Core derivations

### 1. First hit versus time below

$$\tau_H=\inf\{t:S_t\le H\},\qquad A_t=\int_0^t\mathbf1_{\{S_u<H\}}du \tag{DEV-10-01}$$

**Everyday explanation:** A standard down-and-out barrier at $80 cancels the option the first time the share price touches or crosses $80, even for an instant. An occupation-time rule is different: it measures how long the price remains below $80. If it stays there for 10 minutes, recovers for an hour, then falls below again for 15 minutes, the total time below is 25 minutes. Whether that cancels the option depends on the contract’s specified time limit.

**Math decoder:** τ_H is first hit, A_t is cumulative time below H, 1 is an indicator.

**Derivation, with the intermediate logic exposed:** The indicator is one below the barrier and zero otherwise. Integrating it over time gives total violation duration.


### 2. Cumulative Parisian trigger

$$\tau_d^{cum}=\inf\{t:A_t\ge d\} \tag{DEV-10-02}$$

**Everyday explanation:** Suppose a contract is cancelled after the share price has spent a total of one hour below $80. It stays below $80 for 20 minutes in the morning, recovers above $80, and later falls below for another 45 minutes. The contract is cancelled during the second spell, after another 40 minutes, because 20 + 40 = 60 minutes below the threshold in total. Recovery pauses this cumulative clock; it does not erase earlier minutes.

**Math decoder:** d is allowed total time below barrier; cum means cumulative.

**Derivation, with the intermediate logic exposed:** The occupation clock never resets. It is different from a consecutive-excursion contract, even if both use the same grace-period length.


### 3. Consecutive excursion clock

$$E_t=(t-g_t)\mathbf1_{\{S_t<H\}},\quad g_t=\sup\{u\le t:S_u=H\} \tag{DEV-10-03}$$

**Everyday explanation:** Imagine a share price must stay below $80 for a full 60 minutes before the option is cancelled. It falls to $79 for 40 minutes, then rises back to $81. Because the price recovered, those first 40 minutes no longer count. Later it falls below $80 again for 35 minutes. That is a new 35-minute period, not 75 minutes added together. The option has **not** been cancelled: it has never stayed below $80 for 60 minutes in one continuous stretch. This is a *consecutive Parisian barrier*. A *cumulative* Parisian barrier would add 40 and 35 minutes and would have triggered after 60 minutes in total.

**Math decoder:** g_t is last barrier contact; E_t is age of the current below-wall excursion.

**Derivation, with the intermediate logic exposed:** For continuous paths, last contact defines the start of the current excursion. Specify initial-condition conventions if the contract begins already below the wall.


### 4. Occupation-time Feynman–Kac

$$\partial_tu=\mathcal Au-\lambda\mathbf1_{\{x<H\}}u,\quad u(0,x)=g(x) \tag{DEV-10-04}$$

**Everyday explanation:** For this calculation, imagine charging a tiny mathematical penalty for each minute the share price spends below $80. A path spending 30 minutes below receives twice the accumulated penalty of a path spending 15 minutes below, before applying the exponential weighting. The differential equation tracks the average of those penalties across possible price paths. This is a device for calculating the distribution of time spent below the level, not necessarily an actual fee charged to the investor.

**Math decoder:** λ is transform parameter for occupation time, A is diffusion generator.

**Derivation, with the intermediate logic exposed:** Define u(t,x)=E_x[exp(-λ∫_0^t1_{X_s<H}ds)g(X_t)]. Apply Feynman–Kac with state-dependent killing λ1_{x<H}. Invert in λ for the hard occupation threshold.


### 5. Brownian arcsine law

$$\Pr(A_T^+/T\in du)=\frac{du}{\pi\sqrt{u(1-u)}},\quad0<u<1 \tag{DEV-10-05}$$

**Everyday explanation:** Picture a randomly wandering line that starts at zero. Over one hour, it does not necessarily spend about 30 minutes above and 30 minutes below zero. The arcsine law says that very uneven splits, such as spending almost the whole hour above zero, are more common than a near-perfect 50–50 split. This result applies to standard Brownian motion started at zero; it does not automatically apply to a stock price with drift.

**Math decoder:** A_T^+ is time positive, u is fraction of total time, π is the circle constant.

**Derivation, with the intermediate logic exposed:** This is the classical arcsine law for driftless Brownian motion started at zero. It is a benchmark only; drift, displaced barrier and stochastic volatility change the law.



## Worked example: cumulative versus consecutive Parisian clocks

Suppose the price spends 0.4 day below the wall, recovers, then spends another 0.7 day below it. For a one-day grace period, cumulative occupation time is

$$A=0.4+0.7=1.1\text{ days}>1\text{ day}.\tag{V2-10-01}$$

**Everyday explanation:** The share price was below the threshold for 0.4 day, recovered, and then spent another 0.7 day below it. This contract adds the two periods: 0.4 + 0.7 = 1.1 days. Since the permitted total is one day, it cancels the option during the second period, once the combined total reaches one day.

**Math decoder:** $A$ is the total time below the wall; addition counts separate excursions; the inequality compares the total with the grace period.

For a consecutive-time Parisian contract, the longest uninterrupted spell is

$$E_{\max}=\max(0.4,0.7)=0.7\text{ day}<1\text{ day}.\tag{V2-10-02}$$

**Everyday explanation:** This contract requires one **continuous** day below the threshold. The first period lasted only 0.4 day before recovery; the second lasted only 0.7 day. Neither reached one full day on its own, so the option survives. Adding them would describe a different contract.

**Math decoder:** $\max$ chooses the longer excursion; $E_{\max}$ is not total occupation time; the reset rule is essential to the contract.

**Model warning:** Continuous Brownian paths touch the wall infinitely often in arbitrarily short intervals. Excursion theory and local time supply the rigorous framework for defining and pricing the consecutive clock; a naive grid counter introduces monitoring bias.


### Occupation time as a transform parameter

#### Step 1: why the next equation follows

$$A_t=\int_0^t\mathbf1_{\{X_s<h\}}ds \tag{V3-10-01}$$

**Everyday explanation:** A stopwatch runs whenever the process is below the wall, even across separate visits.

**Math decoder:** A_t is cumulative occupation time; h is barrier; indicator is one below h.

**Intermediate mathematical steps:** The integral sums lengths of below-wall time intervals. For a nondegenerate continuous diffusion, the set of times spent exactly at a fixed level has zero Lebesgue measure almost surely, so < versus ≤ does not change occupation time; this statement need not hold for sticky processes.

#### Step 2: why the next equation follows

$$u(t,x;\lambda)=\mathbb E_x[e^{-\lambda A_t}g(X_t)] \tag{V3-10-02}$$

**Everyday explanation:** We replace the hard time threshold with a smooth exponential penalty, which is easier to analyze.

**Math decoder:** lambda is the occupation-time transform rate, g terminal payoff.

**Intermediate mathematical steps:** Apply Feynman-Kac with state-dependent potential lambda 1_{x<h}. The generator becomes A-lambda 1_{x<h}.

#### Step 3: why the next equation follows

$$\partial_tu=\mathcal Au-\lambda\mathbf1_{\{x<h\}}u \tag{V3-10-03}$$

**Everyday explanation:** The pricing PDE loses value only when the state is below the wall.

**Math decoder:** A is the diffusion generator, partial_t is maturity derivative.

**Intermediate mathematical steps:** Use the Markov property over a short interval dt and expand exp(-lambda indicator dt)=1-lambda indicator dt+o(dt). Subtract u and divide by dt.

**Cross-check and scope:** The identities in this sequence are model-specific. Before pricing a new contract, verify the measure, initial and boundary conditions, existence of the required expectations, and the payoff currency. Where a theorem is invoked, its full hypotheses and proof remain a separate completion requirement.


## The two Parisian stopwatches

**A picture before the algebra.** A cumulative Parisian contract uses a stopwatch that pauses during recovery. A consecutive Parisian contract uses one that resets. They can produce opposite outcomes on the same path.

### Derivation, line by line in words

Define $A_t=\int_0^t\mathbf1_{\{X_s<h\}}ds$ and cumulative trigger $\tau_d^{cum}=\inf\{t:A_t\ge d\}$. For consecutive excursions, define the last barrier contact $g_t$ and current below-wall age $E_t=(t-g_t)\mathbf1_{\{X_t<h\}}$, with a contract-specific initial convention. Then $\tau_d^{exc}=\inf\{t:E_t\ge d\}$. For cumulative occupation, $u(t,x;\lambda)=\mathbb E_x[e^{-\lambda A_t}g(X_t)]$ satisfies $u_t=\mathcal Au-\lambda\mathbf1_{x<h}u$ under regularity. The consecutive clock requires augmenting the state by age and imposing a reset condition at the barrier.

**Math decoder and intuition checkpoint.** The model state is the quantity whose future we track. A generator describes the local average change of functions of that state. A transform trades time or space for an algebraic parameter. An absorbing boundary removes paths on their first forbidden crossing. A conditional expectation averages only over paths consistent with stated information. In every case, read the equation together with its domain, probability measure and initial or terminal condition.

**What would invalidate the shortcut?** Do not use the occupation-time PDE as if it directly priced the consecutive-clock contract. Discrete fixings and equality conventions require separate treatment.

**Self-test for the reader:** (1) identify the state and its units; (2) explain why the payoff depends on the full path; (3) identify the exact boundary or stopping rule; (4) reproduce the derivation on paper; (5) recover a known simpler limit; (6) explain what additional data or theorem would be required for a market calibration.


## A finite-state approximation of the occupation clock

### Step 1. Derive and interpret

$$A_{t+\Delta t}\approx A_t+\Delta t\,\mathbf1_{\{X_t<h\}} \tag{V5-10-01}$$

**Everyday explanation:** A computer can estimate occupation time by adding the lengths of time steps spent below the wall.

**Math decoder:** Delta t is a time step; A is cumulative occupation; the indicator selects below-wall steps.

**Every intermediate step:** Step 1: replace the integral of the indicator on each time interval by a left-endpoint rectangle. Step 2: sum across intervals. Step 3: note that crossing within a step is missed, so convergence is not exact at finite resolution.

### Step 2. Derive and interpret

$$E_{t+\Delta t}\approx\begin{cases}E_t+\Delta t,&X_t<h\text{ and no reset},\\0,&\text{after a confirmed return to }h.\end{cases} \tag{V5-10-02}$$

**Everyday explanation:** The consecutive clock behaves differently: it adds time during one bad spell and resets when the price recovers.

**Math decoder:** E is excursion age; h is the barrier; the cases distinguish continuation and reset.

**Every intermediate step:** Step 1: augment the Markov state with excursion age. Step 2: advance age only while below the wall. Step 3: detect a return crossing, including between observations via bridge treatment. Step 4: kill the option when age reaches the contractual grace period.

## Worked application: converting mathematics into a barrier price

1. **Write the contractual event first.** Specify the monitored observable, currency, knock-in/knock-out direction, equality convention, fixing schedule, rebate timing and settlement unit.

2. **Write the state process and measure.** Record drift, diffusion, correlations, jumps, discount factor, numeraire and the state variables needed to remember path history.

3. **Derive the alive domain.** Translate the barrier from the contractual observable to the state coordinates; do not assume it becomes a flat wall.

4. **Apply the exact mathematical object above.** Use a killed semigroup, first-hit transform, PDE with absorption, or a path simulation with continuous-monitoring correction as appropriate.

5. **Integrate the actual payoff.** For a terminal cashflow $g(X_T)$, **only when** the modeled state is Markov, the rate $r$ is deterministic and the killed transition density exists, the general template is:

$$V_0=e^{-rT}\int_D g(y)p^A(T,y\mid x)\,dy. \tag{DEV-10-06}$$

**Everyday explanation:** Add every surviving destination, multiply by the reward there, then discount the total back to today.

**Math decoder:** $V_0$ is today’s price; $r$ is deterministic continuously compounded interest; $D$ is the alive state domain; $p^A$ is the killed transition density; $g(y)$ is terminal payoff. With stochastic discounting or a path-dependent state, this formula must be replaced by the corresponding discounted joint-state expectation.

6. **Cross-check against a simpler model.** Remove one factor, set a correlation to zero, shrink vol-of-vol, or reduce a barrier to a known Brownian reflection case.

7. **Stress difficult parameter corners.** Test near-wall starts, small maturity, large maturity, very narrow corridors, almost singular correlation and boundary degeneracy.

## Independent validation and failure-mode checklist

- **Analytical:** prove boundary values, terminal limits, positivity for nonnegative claims and monotonicity only when contractual payoff ordering justifies it.
- **Numerical:** run at least three grid/step resolutions and compare independent methods, not just two settings of the same implementation.
- **Stochastic:** report confidence intervals, seeds, discretization bias and bridge treatment; simulation is not exact continuous monitoring merely because time steps are small.
- **Calibration:** identify the quote conventions, objective, weights, regularization, data date and whether parameters are identifiable.
- **Implementation:** test zero/negative rates, degenerate volatilities, barrier-at-spot, overflow/underflow and invalid correlation matrices.
- **Model risk:** explain what the chosen model does not imply about path distributions even if all vanilla prices fit.

## Secondary-school recap

A financial barrier is a rule about an entire journey. A formula that describes only the final destination cannot usually tell us whether the journey crossed a forbidden line. The methods in this chapter add the missing path information in different ways. The equations may look intimidating, but each is built from a small set of operations: adding, multiplying, taking a slope, measuring uncertainty and averaging many possible outcomes.

## Selected literature and attribution

- Chesney Jeanblanc-Picque Yor 1997 DOI 10.2307/1427865

### A concrete contract comparison

A share starts at $100 and has a lower monitoring level of $80. On Monday it remains below $80 for 20 minutes; on Tuesday it remains below $80 for another 45 minutes. With a 60-minute **cumulative** trigger, cancellation occurs 40 minutes into Tuesday’s spell. With a 60-minute **consecutive** trigger, neither spell is long enough, so the option remains alive. This difference is encoded by two different state variables: total occupation $A_t=\int_0^t\mathbf1_{\{S_u<80\}}du$ versus current excursion age $E_t$. A numerical solver must store the appropriate state and must not replace one clock with the other.

# 8. Brownian bridge: the missing path between two observations

### 🔍 Chapter Decoder: Jargon, Intuition & Mathematical Anatomy

#### Before the Jargon: Why Does This Idea Exist?

**Meet the idea in everyday life.** A runner is photographed above a tripwire at 9 a.m. and 10 a.m. The two photographs do not prove the runner stayed above the wire. A Brownian bridge is the set of random journeys consistent with both photographs.

**Build it from what we already know.** Condition the ordinary Brownian transition on its two endpoints. Divide the killed endpoint density by the unrestricted endpoint density to find the fraction that never touched the wall. The complementary crossing probability is $\exp[-2xy/(\sigma^2\Delta t)]$, where $x,y$ are the endpoint log-distances above the wall. The constant drift cancels after conditioning.

**How it fits the earlier mathematics, and what changes.** This is conditional probability, not a forecast made from only the first endpoint. A bridge is exact for constant-coefficient Brownian log motion and the specified barrier geometry; freezing stochastic volatility creates an approximation.


**The Big Picture (Plain-English Summary):**
Even if yesterday's close and today's close were both safely above the barrier, the price could have dipped through the wall intraday and bounced back. Building on Chapter 7, this chapter adds the next layer of mathematical or practical machinery. The goal is to connect the contractual question to a precise mathematical object without mistaking an approximation for an identity.

#### 1. New Jargon & Mathematical Dictionary
| Jargon / Symbol | Layman Intuition | Mathematical Definition & Role in This Chapter |
| :--- | :--- | :--- |
| **Brownian Bridge** | A Brownian bridge is a Brownian path conditioned on both endpoints. | A Brownian bridge is a Brownian path conditioned on both endpoints. |
| **Endpoint-Conditioned Crossing Probability** | Endpoint-conditioned crossing counts unseen intrastep touches. | Endpoint-conditioned crossing counts unseen intrastep touches. |
| **Gaussian Conditioning** | Gaussian conditioning determines the bridge mean and covariance. | Gaussian conditioning determines the bridge mean and covariance. |
| **Conditional Density Ratio** | The killed/free density ratio is conditional survival probability. | The killed/free density ratio is conditional survival probability. |

#### 2. Step-by-Step Mathematical Demystification
- **Physical / Probabilistic Intuition:** Even if yesterday's close and today's close were both safely above the barrier, the price could have dipped through the wall intraday and bounced back.
- **Reading the Core Formula Left-to-Right:** Here x and y are log-distances of the two observed endpoints above a fixed lower barrier. The ratio of killed to unrestricted endpoint densities gives conditional survival; constant drift cancels.
- **The #1 Practitioner & Numerical Trap:** Two safe endpoints do not prove a safe path. This exponential bridge formula is exact for constant-coefficient Brownian log dynamics, not automatically for SABR or local volatility.

**Core mathematical anatomy (notation consistent with this chapter):**

$$
\begin{aligned}P_{\mathrm{cross}}&=\exp\!\left(-\frac{2xy}{\sigma^2\Delta t}\right),\\P_{\mathrm{survive}}&=1-P_{\mathrm{cross}},\qquad x,y>0.\end{aligned}
$$

**Symbol-by-symbol checkpoint:** Read every variable using the definitions in the dictionary above and the chapter below. Check the pricing measure, units, survival event, maturity and boundary conditions before reusing this equation in a different model.


### 8.0A Derive the bridge survival probability by cancellation of drift

**Question.** If a continuous Brownian log-price begins at distance $x>0$ and ends at $y>0$ above a lower wall over $\Delta>0$, what fraction of paths stayed above it throughout?

**Step 1, write both densities.** With constant log drift $\mu$ and volatility $\sigma$, the unrestricted density is

$$p_\mu(\Delta,y\mid x)=\frac{1}{\sigma\sqrt{2\pi\Delta}}\exp\!\left[-\frac{(y-x-\mu\Delta)^2}{2\sigma^2\Delta}\right].$$

The killed density from Chapter 3 is $p^A=p_\mu(\Delta,y\mid x)-e^{-2\mu x/\sigma^2}p_\mu(\Delta,y\mid-x)$.

**Step 2, condition on the endpoint.** The desired conditional survival is $p^A/p_\mu$. Expand the difference of Gaussian squares:

$$\frac{p_\mu(\Delta,y\mid-x)}{p_\mu(\Delta,y\mid x)}=\exp\!\left[-\frac{(y+x-\mu\Delta)^2-(y-x-\mu\Delta)^2}{2\sigma^2\Delta}\right] =\exp\!\left[-\frac{2x(y-\mu\Delta)}{\sigma^2\Delta}\right].$$

**Step 3, cancel the drift.** Multiply this ratio by $e^{-2\mu x/\sigma^2}$ to obtain $e^{-2xy/(\sigma^2\Delta)}$. Thus

$$\boxed{\Pr(\min_{0\le u\le\Delta}X_u>0\mid X_0=x,X_\Delta=y)=1-e^{-2xy/(\sigma^2\Delta)}.}$$

**Numerical illustration.** At $x=y=0.02$, $\sigma=0.20$, and $\Delta=0.25$ year, the crossing probability is $e^{-0.08}=0.92311635$, despite both observed endpoints being above the barrier. This is a *conditional* probability, not a forecast for an unconditioned contract.

**School-level intuition.** You see a walker above a trapdoor at 9 a.m. and 10 a.m. The two photos do not reveal whether the walker fell through the trapdoor and climbed out in between. The Gaussian mirror counts those invisible journeys. Knowing the destination removes constant drift from the conditional wiggle.

**Decoder.** $x,y$ are dimensionless log-distances, $\Delta$ is elapsed years, and $\sigma^2\Delta$ is the variance of the log movement. **Checks:** survival is between zero and one, vanishes if either endpoint reaches zero, approaches one as $\Delta\downarrow0$ for fixed positive endpoints, and is exact only for constant-coefficient Brownian log dynamics with the specified flat wall.



![Conditional survival depends on distance from the wall and interval length.](figures/bridge_survival_heatmap.png)

*Figure: Conditional survival depends on distance from the wall and interval length.*

![Different paths with the same endpoints may have different barrier outcomes.](figures/bridge_paths_same_endpoints.png)

*Figure: Different paths with the same endpoints may have different barrier outcomes.*

Suppose $X_0=x$ and $X_T=y$ are known. For constant-drift Brownian motion,

$$X_t\mid(X_0=x,X_T=y)\overset d= x+\frac tT(y-x)+\sigma\left(W_t-\frac tT W_T\right). \tag{43}$$

**Plain English:** the expected conditioned path is the straight line between endpoints, plus a random wiggle that is pinned to zero at both ends. The constant drift cancels once the endpoints are fixed.

The bridge covariance is $\sigma^2[\min(s,t)-st/T]$, and its variance at time $t$ is $\sigma^2t(1-t/T)$. The wiggle is strongest near the middle and zero at both ends.

Condition the killed density on the endpoint:

$$\Pr(\tau_0>T\mid X_T=y,X_0=x)=\frac{p^A_\mu(T,y\mid x)}{p_\mu(T,y\mid x)}. \tag{44}$$

**Plain English:** among all paths arriving at the chosen endpoint, the fraction that survived is killed density divided by unrestricted density.

Insert (15) and divide the two Gaussian densities. Their ratio is $\exp[-2x(y-\mu T)/(\sigma^2T)]$. Multiplying by the image weight $e^{-2\mu x/\sigma^2}$ cancels the drift:

$$\boxed{\Pr(\tau_0\le T\mid x,y)=e^{-2xy/(\sigma^2T)},\qquad\Pr(\tau_0>T\mid x,y)=1-e^{-2xy/(\sigma^2T)}.} \tag{45}$$

**Plain English:** even if both endpoints are safely above the wall, the unseen path may have touched it. The crossing probability is an exact exponential function of the two endpoint distances, the variance and the time interval.

![Brownian bridge conditional crossing probability](figures/bridge_crossing.png)

For a down barrier, replace $x,y$ by $\ln(S_a/H),\ln(S_b/H)$. For an up barrier use $\ln(H/S_a),\ln(H/S_b)$. If either endpoint has breached the barrier, survival is zero. For exponential moving barriers, use endpoint log-distances relative to $H(t_a),H(t_b)$, because the relative drift is constant.

For two barriers, the exact conditional survival is $p^A_0(T,y\mid x)/p_0(T,y\mid x)$ using (27). It is **not** the product of independent upper and lower survival probabilities: crossing the two walls is dependent.



### 8.0B From endpoint checks to an unbiased continuous-barrier estimator

**The valuation distinction.** Suppose $X_t=\log(S_t/H)$ under constant-coefficient Black--Scholes dynamics, with a down-and-out contract and no rebate. On a grid $0=t_0<\cdots<t_n=T$, a simulation that merely checks $X_{t_i}>0$ misses crossings between observations. For a *fixed simulated vector of endpoints* $x_0,\ldots,x_n$, the Brownian bridges on disjoint intervals are conditionally independent. Consequently the conditional probability of **continuous survival** is

$$\boxed{W(x_0,\ldots,x_n)=\prod_{i=0}^{n-1}\mathbf1_{\{x_i>0,x_{i+1}>0\}}\left[1-\exp\left(-\frac{2x_ix_{i+1}}{\sigma^2(t_{i+1}-t_i)}\right)\right].}$$

**Derivation.** First condition on every simulated grid endpoint. Brownian increments on disjoint intervals are independent; after conditioning on their individual endpoint increments, the remaining bridge fluctuations are still independent. The probability that *all* bridges survive is therefore the product of their separate survival probabilities derived above. Next apply the tower property of conditional expectation to a nonnegative terminal payoff $g(S_T)$:

$$\boxed{V_0=e^{-rT}\mathbb E^{\mathbb Q}\!\left[g(S_T)W(X_{t_0},\ldots,X_{t_n})\right].}$$

Here $r$ is a constant domestic discount rate and $\mathbb Q$ the corresponding pricing measure. **This equality is exact for the stated continuous GBM model for any finite grid**, apart from Monte Carlo sampling error. It is not an assertion that a coarse grid accurately simulates a local-volatility, stochastic-volatility, jump, or curved moving-barrier model. For a constant-slope log barrier $H(t)=H_0e^{kt}$, replace $X_t$ with $\log(S_t/H(t))$: its volatility remains constant and its drift is shifted by $-k$, which cancels under bridge conditioning.

**Why this is a variance reduction, not an ad hoc barrier shift.** The usual naive estimator uses $\mathbf1_{\{x_i>0\ \forall i\}}$ and is biased *upward* for a nonnegative down-and-out payoff. The bridge-weighted estimator integrates over the missing intrastep paths conditionally. This is Rao--Blackwellization of the ideal continuously monitored hit/no-hit indicator: its variance cannot exceed that of the ideal indicator-based estimator using the same terminal payoff, provided both are constructed on the same probability space. It does **not** guarantee smaller variance than the biased naive grid estimator, and it does not correct model misspecification.

**Numerical decoder and implementation.** $x_i$ is the dimensionless log distance above the lower barrier at observation $i$; $\sigma$ is annualized log volatility; $t_i$ is in years; $W\in[0,1]$ is conditional survival probability; $g$ is the terminal payoff in currency units. Evaluate each factor as `-expm1(-a)` with $a=2x_ix_{i+1}/(\sigma^2\Delta_i)$, rather than `1-exp(-a)`, to avoid cancellation when the barrier is close. Multiply factors in log space for very long grids if underflow matters. If any endpoint touches or crosses the wall, set $W=0$. For knock-ins with zero rebate and complementary path events, use the same pathwise terminal payoff times $(1-W)$; do not apply this shortcut to differing rebates, settlement dates, or exercise rights.

**School-level intuition.** A camera takes snapshots of a runner every minute. The runner can pass through a gate and return between snapshots. Instead of pretending every unobserved minute was safe, calculate the chance each missing minute was safe, then multiply those chances. This removes the monitoring blind spot under the Brownian assumptions.

**Validation gates.** (1) $0\le W\le1$; (2) $W=0$ on an observed breach; (3) for a nonnegative payoff, the bridge estimate cannot exceed the naive endpoint-only estimate *path by path*; (4) a one-step bridge Monte Carlo estimate should agree within sampling uncertainty with the closed-form continuous down-and-out benchmark; (5) up/down and in/out parity is tested only for identical contractual conventions. See the companion notebook's bridge-weighted Monte Carlo test.

### 8.1 Derive the bridge covariance from Gaussian conditioning

For Brownian motion, $\operatorname{Cov}(W_s,W_t)=\min(s,t)$ and $\operatorname{Cov}(W_t,W_T)=t$. Conditioning a jointly Gaussian vector on $W_T$ gives

$$\operatorname{Cov}(W_s,W_t\mid W_T)=\min(s,t)-\frac{st}{T}.\tag{46}$$

**Reading the symbols:** the conditional covariance equals the original covariance minus the part explained by knowing the terminal endpoint. At $s=t=T$ it vanishes, because the endpoint is fixed; at the midpoint it is maximal.

The conditional mean of $W_t$ is $(t/T)W_T$, so subtracting it leaves a zero-mean bridge. This derivation explains why constant drift cancels: conditioning on $X_T$ already fixes the total drift-plus-noise displacement.

### 8.2 Conditional density ratio is the general principle

For any Markov diffusion with an unrestricted transition density $p$ and a killed density $p^A$, the conditional survival probability is

$$\Pr(\tau>T\mid X_0=x,X_T=y)=\frac{p^A(T,y\mid x)}{p(T,y\mid x)}.\tag{47}$$

**Reading the symbols:** the numerator counts surviving paths that reach $y$; the denominator counts *all* paths that reach $y$. The ratio is therefore a conditional probability. This identity remains true under local volatility or SABR when the appropriate **full-state** densities exist, even though the simple exponential formula no longer holds.

For a double barrier, substitute the double-image killed kernel into (47). Numerically, when survival is extremely small, a spectral representation may be more stable than subtracting nearly equal image terms.

# 9. Monte Carlo without missing the wall

### 🔍 Chapter Decoder: Jargon, Intuition & Mathematical Anatomy

#### Before the Jargon: Why Does This Idea Exist?

**Meet the idea in everyday life.** A naive simulation looks at a few snapshots and calls a path safe if every snapshot is above the wall. A better simulation asks: given those snapshots, what fraction of all unseen Brownian bridges were safe? We can use that fraction directly instead of drawing an extra random yes/no crossing outcome.

**Build it from what we already know.** Simulate exact GBM endpoints, calculate the survival factor for each interval, and multiply those factors. Multiply the terminal payoff by this conditional survival weight, discount, and average across independent simulated skeletons. The tower property of conditional expectation says this reproduces the continuously monitored price under the stated model.

**How it fits the earlier mathematics, and what changes.** This is Rao–Blackwellization: conditioning removes some unnecessary sampling noise. It does not make an approximate SABR path exact, nor does a narrow Monte Carlo confidence interval bound time discretization error.


**The Big Picture (Plain-English Summary):**
Standard Monte Carlo checks prices only at discrete steps and systematically overprices knock-outs; multiplying each step by its bridge survival probability removes both bias and jitter. Building on Chapter 8, this chapter adds the next layer of mathematical or practical machinery. The goal is to connect the contractual question to a precise mathematical object without mistaking an approximation for an identity.

#### 1. New Jargon & Mathematical Dictionary
| Jargon / Symbol | Layman Intuition | Mathematical Definition & Role in This Chapter |
| :--- | :--- | :--- |
| **Discrete Monitoring Bias** | Discrete-monitoring bias comes from missing crossings between simulated observations. | Discrete-monitoring bias comes from missing crossings between simulated observations. |
| **Unbiased Bridge Estimator** | An unbiased bridge estimator integrates out intrastep hit randomness under exact GBM. | An unbiased bridge estimator integrates out intrastep hit randomness under exact GBM. |
| **Survival Weighting** | Survival weighting replaces binary hit decisions with conditional probabilities. | Survival weighting replaces binary hit decisions with conditional probabilities. |
| **Variance Reduction** | Variance reduction removes sampling noise, not model or discretization error. | Variance reduction removes sampling noise, not model or discretization error. |

#### 2. Step-by-Step Mathematical Demystification
- **Physical / Probabilistic Intuition:** Standard Monte Carlo checks prices only at discrete steps and systematically overprices knock-outs; multiplying each step by its bridge survival probability removes both bias and jitter.
- **Reading the Core Formula Left-to-Right:** For each simulated price skeleton, multiply the terminal payoff by the conditional survival probability of every bridge segment, then average over M paths and discount.
- **The #1 Practitioner & Numerical Trap:** Set the weight to zero if an endpoint breaches the wall. Exact unbiased continuous-monitoring correction requires exact GBM endpoints and the matching Brownian bridge; Monte Carlo standard error does not include model bias.

**Core mathematical anatomy (notation consistent with this chapter):**

$$
\begin{aligned}\widehat V&=\frac{e^{-rT}}{M}\sum_{m=1}^{M}g(S_T^{(m)})w^{(m)},\\w^{(m)}&=\prod_{i=0}^{N-1}\left[1-e^{-2x_i^{(m)}x_{i+1}^{(m)}/(\sigma^2\Delta t_i)}\right].\end{aligned}
$$

**Symbol-by-symbol checkpoint:** Read every variable using the definitions in the dictionary above and the chapter below. Check the pricing measure, units, survival event, maturity and boundary conditions before reusing this equation in a different model.


Exact Black–Scholes terminal simulation uses $S_T=S_0\exp(\mu T+\sigma\sqrt T Z)$ for $Z\sim N(0,1)$. A naive endpoint-only barrier test misses intraperiod hits. Replace the indicator with the exact conditional survival weight $B(S_0,S_T)$:

$$\widehat V_{BB}=\frac{e^{-rT}}M\sum_{j=1}^M g(S_T^{(j)})B(S_0,S_T^{(j)}). \tag{48}$$

**Plain English:** rather than randomly deciding whether each unseen bridge crossed, multiply the payoff by the exact chance that it survived. Under exact Black–Scholes endpoint sampling, this estimator is unbiased for the continuously monitored European barrier value.

For many observation intervals, condition on the simulated skeleton and multiply segment survival probabilities $\prod_iB(S_{t_i},S_{t_{i+1}})$. Bridge segments are conditionally independent given all endpoints under constant-coefficient Brownian motion. Rao–Blackwell's variance decomposition, $\operatorname{Var}(Y)=\operatorname{Var}(\mathbb E[Y\mid\mathcal G])+\mathbb E[\operatorname{Var}(Y\mid\mathcal G)]$, shows that conditional survival weighting cannot increase variance relative to explicitly sampling bridge-hit indicators for the *same skeleton*.

**Important nuance:** this is exact monitoring correction for a Black–Scholes diffusion, not an exact correction for a generic local-volatility or SABR path. Conditioning on stochastic volatility paths may help, but the boundary and conditional drift must be handled correctly.



### 9.1 Why the bridge estimator is unbiased in the Black–Scholes setting

Let $Y=e^{-rT}g(S_T)\mathbf1_{\{\tau>T\}}$ and let $\mathcal G=\sigma(S_T)$ be the information supplied by the terminal price. The tower property states

$$\mathbb E[Y]=\mathbb E[\mathbb E(Y\mid\mathcal G)].\tag{49}$$

**Reading the symbols:** averaging the conditional expectation gives the same answer as averaging the original random payoff. Because $g(S_T)$ is known once $S_T$ is known, the inner expectation equals $e^{-rT}g(S_T)B(S_0,S_T)$, giving the bridge-weighted estimator.

### 9.2 Why it reduces variance

The law of total variance gives

$$\operatorname{Var}(Y)=\operatorname{Var}(\mathbb E[Y\mid\mathcal G])+\mathbb E[\operatorname{Var}(Y\mid\mathcal G)].\tag{50}$$

**Reading the symbols:** total randomness consists of the randomness left after conditioning plus the randomness explained by the conditioning information. The last term is nonnegative, so using the conditional expectation cannot increase variance relative to sampling an extra hit/no-hit Bernoulli variable for the same endpoints.

**Practical algorithm:** draw $Z\sim N(0,1)$; compute exact terminal $S_T$; compute $x=\ln(S_0/H)$ and $y=\ln(S_T/H)$; set survival to zero if $y\le0$, otherwise use $-\operatorname{expm1}[-2xy/(\sigma^2T)]$; multiply by payoff and discount; average; report a standard error. The `expm1` function avoids subtracting two nearly equal numbers when the exponent is small.

# 10. Binomial trees and Leisen–Reimer: two approximations, one wall

### 🔍 Chapter Decoder: Jargon, Intuition & Mathematical Anatomy

#### Before the Jargon: Why Does This Idea Exist?

**Meet the idea in everyday life.** Instead of infinitely many Brownian destinations, a binomial tree lets a price move up or down at each turn. We can calculate the final prizes and work backward. But the real contractual wall may lie between two rows of the board game, so refining the board can move the wall awkwardly relative to the nodes.

**Build it from what we already know.** Choose up and down multipliers $u,d$ and risk-neutral branch weight $p=(e^{(r-q)\Delta t}-d)/(u-d)$. Backward value is the discounted weighted average of successor values. Leisen–Reimer changes the lattice parameters to align vanilla strike-tail probabilities; a bridge hybrid adds conditional survival factors on branches.

**How it fits the earlier mathematics, and what changes.** The bridge factor describes a continuous Brownian path between chosen endpoints, whereas the tree’s endpoint distribution is approximate. Do not transfer a vanilla convergence theorem to a barrier option without measuring the barrier error.


**The Big Picture (Plain-English Summary):**
Lattice grids rarely land exactly on the strike and barrier simultaneously, causing sawtooth pricing oscillations as grid steps change. Building on Chapter 9, this chapter adds the next layer of mathematical or practical machinery. The goal is to connect the contractual question to a precise mathematical object without mistaking an approximation for an identity.

#### 1. New Jargon & Mathematical Dictionary
| Jargon / Symbol | Layman Intuition | Mathematical Definition & Role in This Chapter |
| :--- | :--- | :--- |
| **CRR Tree** | CRR uses a two-branch recombining approximation with risk-neutral probabilities. | CRR uses a two-branch recombining approximation with risk-neutral probabilities. |
| **Leisen–Reimer (LR) Peizer–Pratt Inversion** | Leisen–Reimer uses a Peizer–Pratt inversion to improve vanilla strike alignment. | Leisen–Reimer uses a Peizer–Pratt inversion to improve vanilla strike alignment. |
| **Quantization / Barrier Alignment Error** | Quantization error occurs when strike or wall falls between grid nodes. | Quantization error occurs when strike or wall falls between grid nodes. |
| **Diffusion-Bridge Hybrid Tree** | A diffusion-bridge hybrid attaches exact conditional Brownian survival to approximate lattice endpoints. | A diffusion-bridge hybrid attaches exact conditional Brownian survival to approximate lattice endpoints. |

#### 2. Step-by-Step Mathematical Demystification
- **Physical / Probabilistic Intuition:** Lattice grids rarely land exactly on the strike and barrier simultaneously, causing sawtooth pricing oscillations as grid steps change.
- **Reading the Core Formula Left-to-Right:** The up probability p forces the risk-neutral forward mean; u and d are tree multipliers. The factors s are bridge survival weights for each branch, while V at successors is continuation value.
- **The #1 Practitioner & Numerical Trap:** Leisen-Reimer strike centering improves vanilla behavior, not automatically barrier convergence. Test barrier-grid alignment, odd step counts, and bridge hybrid errors separately.

**Core mathematical anatomy (notation consistent with this chapter):**

$$
\begin{aligned}p&=\frac{e^{(r-q)\Delta t}-d}{u-d},\\V_i&=e^{-r\Delta t}\left[p\,s_{iu}V_{iu}+(1-p)s_{id}V_{id}\right].\end{aligned}
$$

**Symbol-by-symbol checkpoint:** Read every variable using the definitions in the dictionary above and the chapter below. Check the pricing measure, units, survival event, maturity and boundary conditions before reusing this equation in a different model.


In Monte Carlo (Chapter 9), we simulated individual random paths and weighted each segment by its Brownian-bridge survival probability. What if we replace random sampling with a deterministic recombining **lattice** (binomial tree)? A tree gives us dynamic programming—essential if the option also has American or Bermudan early-exercise features—but introduces a fundamental geometric clash: **a recombining grid wants to place nodes on its own rigid spacing, while the barrier wall sits wherever the contract puts it.**

Let $\Delta t = T/N$, $S_u = uS$, $S_d = dS$, and $A = e^{(r-q)\Delta t}$ be the one-step forward growth factor. Risk-neutral expected growth requires $p u + (1-p)d = A$, giving the standard risk-neutral up probability:

$$p = \frac{A - d}{u - d}. \tag{51}$$

**Plain English:** The up probability $p$ is chosen so the tree's expected asset growth matches the risk-neutral forward growth $e^{(r-q)\Delta t}$. In the classic Cox–Ross–Rubinstein (CRR) parameterization, $u = e^{\sigma\sqrt{\Delta t}}$ and $d = 1/u = e^{-\sigma\sqrt{\Delta t}}$, creating a symmetric log-space grid around $\ln S_0$.

### Naive Endpoint Knock-Out vs. Diffusion-Bridge Hybrid Trees

If you price a barrier option on a naive binomial tree by simply zeroing out nodes where $S_{i,j} \le H$, the price oscillates wildly as $N$ increases—converging at a sluggish $O(N^{-1/2})$ rate with huge sawtooth error—because the barrier $H$ moves erratically between discrete horizontal rows of tree nodes.

To fix intrastep barrier crossings on a European knock-out, we insert exact *diffusion bridge* survival probabilities $B(S_{\text{start}}, S_{\text{end}})$ (from Chapter 8) onto every surviving branch:

$$\boxed{V_{i,j} = e^{-r\Delta t}\big[p\,B(S_{i,j}, S_u)\,V_u + (1-p)\,B(S_{i,j}, S_d)\,V_d\big].} \qquad \text{(hybrid approximation)} \tag{52}$$

**Plain English:** Each successor value is multiplied by the exact Black–Scholes chance that a continuous Brownian path would have survived between those two endpoints without touching $H$. Notice why this is labeled a **hybrid approximation**: while $B(S_{i,j}, S_u)$ is exact for continuous geometric Brownian motion endpoints, the binomial tree's two-point transition distribution is only a discrete approximation to the continuous lognormal transition.

---

## 10.1 Leisen–Reimer construction: centering the tree on the strike

Why does a standard CRR tree oscillate even for a *vanilla* European option? Because the strike $K$ lands at a different relative fraction between two adjacent terminal nodes as $N$ changes. **Leisen and Reimer (1996)** [R4] solved this for vanillas by choosing $(u, d, p)$ via an asymptotic inversion of the binomial tail, centering the middle of the terminal distribution right on the strike $K$ and forcing the discrete binomial tail probabilities to match $\Phi(d_1)$ and $\Phi(d_2)$.

Use an **odd** number of steps $N$ (so a central node lands directly on the target). One common Peizer–Pratt inversion formula is:

$$h_N(z) = \frac{1}{2} + \frac{\operatorname{sgn}(z)}{2}\sqrt{1 - \exp\!\left[-\frac{z^2(N + 1/6)}{\big(N + 1/3 + 0.1/(N+1)\big)^2}\right]}. \tag{53}$$

**Plain English:** This formula maps a standard-normal $z$-score ($d_1$ or $d_2$) into a calibrated binomial up probability $p^*$ or $p$. It is a clever asymptotic tail approximation, not a direct consequence of Itô calculus. (Several Peizer–Pratt inversion variants exist in the literature; the companion code implements the displayed variant.)

Set the ordinary risk-neutral up probability to $p = h_N(d_2)$ and the stock-weighted up probability to $p^* = h_N(d_1)$. Under stock-weighting, the up probability satisfies $p^* = pu/A$. Solving this alongside the martingale condition $pu + (1-p)d = A$ yields the Leisen–Reimer step multipliers:

$$\boxed{u = A\frac{p^*}{p}, \qquad d = A\frac{1 - p^*}{1 - p}.} \tag{54}$$

**Plain English:** Unlike CRR (where $u$ and $d$ depend only on $\sigma\sqrt{\Delta t}$), Leisen–Reimer tilts $u$ and $d$ using $d_1$ and $d_2$ so that the ordinary up probability approximates $\Phi(d_2)$ and the stock-weighted up probability approximates $\Phi(d_1)$.

To see why this works so cleanly for a vanilla call, let $J \sim \mathrm{Binomial}(N, p)$ be the number of up moves and $j_K$ be the smallest integer up-move count where $S_0 u^j d^{N-j} > K$. Separating the terminal call expectation into stock and strike sums gives:

$$C_N = S_0 e^{-qT}\Pr_{p^*}(J \ge j_K) - K e^{-rT}\Pr_p(J \ge j_K). \tag{55}$$

**Plain English:** Equation (55) has the exact algebraic skeleton of the Black–Scholes formula $C_{BS} = S_0 e^{-qT}\Phi(d_1) - K e^{-rT}\Phi(d_2)$. By forcing $\Pr_{p^*}(J \ge j_K) \approx \Phi(d_1)$ and $\Pr_p(J \ge j_K) \approx \Phi(d_2)$, Leisen–Reimer eliminates the strike-quantization sawtooth and achieves smooth $O(N^{-2})$ convergence for vanilla options.

**Critical barrier warning:** Replacing CRR's $(u, d, p)$ in (52) with Leisen–Reimer's values produces the **LR+bridge** lattice. **Do not claim LR's vanilla second-order convergence transfers automatically to barrier payoffs.** LR centers the lattice on the *strike* $K$, not on the *barrier* $H$; barrier/grid alignment and near-wall errors can still dominate, so you must benchmark actual convergence across step counts (see Appendix Addendum Section C).

---

### 10.2 Derive the CRR probability from the martingale condition

Why is $p = (A - d)/(u - d)$? Under the risk-neutral measure $\mathbb Q$, the discounted asset price $e^{-(r-q)t} S_t$ must be a martingale—meaning the expected future spot over one step $\Delta t$ equals the forward price $S e^{(r-q)\Delta t} = S A$:

$$p S u + (1 - p) S d = S e^{(r-q)\Delta t} = S A. \tag{56}$$

**Reading the symbols:** The left side is the probability-weighted average of the up-state price $Su$ and down-state price $Sd$; the right side is the risk-neutral forward price implied by carry $r - q$. Divide both sides by $S > 0$ to get $pu + d - pd = A$, and rearrange $p(u - d) = A - d$ to obtain (51). Notice that for $0 < p < 1$, we require $d < A < u$, which holds for sufficiently small $\Delta t$ whenever $\sigma > 0$.

---

### 10.3 Derive the LR stock-weighted probability

In an $N$-step binomial tree, a path with $j$ up moves and $N - j$ down moves ends at $S_T(j) = S_0 u^j d^{N-j}$ with risk-neutral probability $\binom{N}{j} p^j (1-p)^{N-j}$. Expanding the discounted expected call payoff for all in-the-money nodes $j \ge j_K$:

$$C_N = e^{-rT}\sum_{j=j_K}^N \binom{N}{j} p^j (1-p)^{N-j} \big(S_0 u^j d^{N-j} - K\big).$$

Split this into two sums and pull $S_0 e^{-qT} = S_0 e^{-rT} A^N$ out of the first sum:

$$C_N = S_0 e^{-qT}\sum_{j=j_K}^N \binom{N}{j} \left(\frac{pu}{A}\right)^j \left(\frac{(1-p)d}{A}\right)^{N-j} - K e^{-rT}\sum_{j=j_K}^N \binom{N}{j} p^j (1-p)^{N-j}.$$

Because $pu + (1-p)d = A$, the two rescaled branch weights are positive and sum identically to $1$, defining a valid stock-weighted binomial distribution:

$$p^* = \frac{pu}{A}, \qquad 1 - p^* = \frac{(1-p)d}{A}. \tag{57}$$

**Reading the symbols:** $p^*$ is the discrete analogue of changing numeraire from the money-market account to the risky asset itself. Now solve (57) together with $p + (1-p) = 1$ for $u$ and $d$: multiplying $p^* = pu/A$ by $A/p$ gives $u = A(p^*/p)$, and multiplying $1 - p^* = (1-p)d/A$ by $A/(1-p)$ gives $d = A(1 - p^*)/(1 - p)$, reproducing (54). Substituting $p = h_N(d_2)$ and $p^* = h_N(d_1)$ anchors both binomial tails directly to Black–Scholes.

---

### 10.4 Why barrier alignment remains a problem (and how desks patch it)

Why can't even LR+bridge guarantee smooth monotonic convergence for a barrier option? Look closely at the geometry right next to the wall.

Suppose a tree node at step $i$ sits at log-distance $x = c\,\sigma\sqrt{\Delta t}$ above the lower log-barrier $\ln H$, where $c \in (0, 1)$ is the fractional grid offset. In a CRR lattice, its up-successor jumps by $+\sigma\sqrt{\Delta t}$ to log-distance $y = (c + 1)\sigma\sqrt{\Delta t}$. Plugging $x$ and $y$ into the exact Black–Scholes Brownian-bridge survival formula (45) gives:

$$B_{\text{up}} = 1 - \exp\!\left(-\frac{2\big(c\,\sigma\sqrt{\Delta t}\big)\big((c+1)\sigma\sqrt{\Delta t}\big)}{\sigma^2 \Delta t}\right) = 1 - e^{-2c(c+1)}.$$

**Plain English:** Notice that $\sigma^2 \Delta t$ cancels completely! The near-wall survival probability $1 - e^{-2c(c+1)}$ depends *only* on the fractional grid alignment $c$, **not** on how tiny $\Delta t$ is. Even if you refine the tree to $N = 10{,}000$ steps, nodes hovering just above the barrier retain massive absorption probability, and slight shifts in $c$ as $N$ changes still inject subtle alignment noise into the price.

| Lattice Architecture | Strike Alignment ($K$) | Barrier Alignment ($H$) | Practical Verdict for Barrier Pricing |
| :--- | :--- | :--- | :--- |
| **Naive CRR (Endpoint Mask)** | Unaligned ($O(N^{-1/2})$ oscillation) | Unaligned (severe sawtooth error) | **Avoid** — convergence is far too slow and noisy |
| **CRR + Brownian Bridge** | Unaligned | Bridge-smoothed intrastep survival | Much smoother than naive CRR, though strike quantization remains |
| **Leisen–Reimer + Bridge** | Centered on $K$ ($O(N^{-2})$ vanilla) | Unaligned ($H$ still falls between rows) | Strong hybrid lattice, but requires odd-$N$ convergence checks |
| **Barrier-Aligned / Trinomial Lattice** *(Derman–Kani / Figlewski–Gao)* | Secondary | Stretches or shifts grid so a row lies **on** $H$ ($c = 0$) | Eliminates boundary-offset jitter, or use **killed-cell quadrature** (Ch. 11) |


> **New reader companion:** Appendix F.4 derives backward propagation from a one-step binomial example through killed transition matrices and the backward PDE. Read it before this chapter if dynamic programming is unfamiliar.

# 11. Better deterministic pricing: integrate the killed kernel

### 🔍 Chapter Decoder: Jargon, Intuition & Mathematical Anatomy

#### Before the Jargon: Why Does This Idea Exist?

**Meet the idea in everyday life.** A tree offers just two future shelves on which the price can land. Quadrature divides the possible future prices into many narrow shelves and calculates the probability of landing on each *without ever crossing the wall*. The more faithfully we integrate, the less we depend on awkward tree alignment.

**Build it from what we already know.** For each starting state $x_i$ and destination cell $C_j$, integrate the killed density: $P_{ij}=\int_{C_j}p^A(\Delta t,x_i,y)dy$. Then compute each earlier option value by multiplying next-step values by these weights and discounting. The matrix is sub-stochastic: some probability is missing because journeys were killed.

**How it fits the earlier mathematics, and what changes.** The missing probability can also include an artificially truncated far tail. Cell midpoint continuation values still introduce spatial error, even when the cell probabilities are analytically exact. Distinguish the exact continuous operator from its finite matrix approximation.


**The Big Picture (Plain-English Summary):**
Instead of jumping to just two tree nodes per step, integrate the exact killed Gaussian transition density across a grid of quadrature cells. Building on Chapter 10, this chapter adds the next layer of mathematical or practical machinery. The goal is to connect the contractual question to a precise mathematical object without mistaking an approximation for an identity.

#### 1. New Jargon & Mathematical Dictionary
| Jargon / Symbol | Layman Intuition | Mathematical Definition & Role in This Chapter |
| :--- | :--- | :--- |
| **Sub-Stochastic Transition Matrix** | A sub-stochastic matrix has nonnegative transition weights and row sums at most one. | A sub-stochastic matrix has nonnegative transition weights and row sums at most one. |
| **Killed-Kernel Quadrature** | Killed-kernel quadrature integrates only surviving transition probability. | Killed-kernel quadrature integrates only surviving transition probability. |
| **Chapman–Kolmogorov Semigroup** | Chapman–Kolmogorov composes transitions across time intervals. | Chapman–Kolmogorov composes transitions across time intervals. |
| **Conditioning & Error Decomposition** | Conditioning and error decomposition separate spatial, temporal, domain and kernel approximations. | Conditioning and error decomposition separate spatial, temporal, domain and kernel approximations. |

#### 2. Step-by-Step Mathematical Demystification
- **Physical / Probabilistic Intuition:** Instead of jumping to just two tree nodes per step, integrate the exact killed Gaussian transition density across a grid of quadrature cells.
- **Reading the Core Formula Left-to-Right:** P_ij is the probability of surviving and landing in destination cell j from state i. Its missing row mass represents absorption and possibly finite-domain truncation.
- **The #1 Practitioner & Numerical Trap:** Do not call an unrestricted Gaussian cell integral with an endpoint mask an exact killed kernel. Check row sums, upper-tail truncation, strike kinks and spatial convergence.

**Core mathematical anatomy (notation consistent with this chapter):**

$$
\begin{aligned}P_{ij}^A&=\int_{C_j}p^A(\Delta t,x_i,y)\,dy,\\V_i(t_k)&=e^{-r\Delta t}\sum_j P_{ij}^A V_j(t_{k+1}),\\\sum_jP_{ij}^A&\le1.\end{aligned}
$$

**Symbol-by-symbol checkpoint:** Read every variable using the definitions in the dictionary above and the chapter below. Check the pricing measure, units, survival event, maturity and boundary conditions before reusing this equation in a different model.


Binomial trees (Chapter 10) force a continuous diffusion onto just two destination nodes per step, while finite-difference PDEs (Chapters 13, 19, 20) approximate derivatives with local 3-point or 9-point stencils that require tiny time steps $\Delta t$ to stay accurate. **Quadrature takes a completely different philosophy:** instead of discretizing the differential operator, we integrate directly against the **exact transition density** over larger, flexible time steps.

Under the risk-neutral measure $\mathbb Q$, the exact one-step killed pricing operator $\mathcal K_{\Delta t}$ maps tomorrow's continuation value $f(S')$ back to today's price:

$$\mathcal K_{\Delta t}f(S) = e^{-r\Delta t}\int_{D} f(S')\,p_{BS}(S' \mid S)\,B(S, S')\,dS'. \tag{58}$$

**Plain English:** Integrate tomorrow's option value over all surviving destination prices $S' \in D$, weighting each endpoint by the unrestricted transition density $p_{BS}(S' \mid S)$ multiplied by the exact conditional chance $B(S, S')$ that the continuous path never touched the wall along the way. Notice that $p_{BS}(S' \mid S)\,B(S, S') = p^A(\Delta t, S' \mid S)$ is simply the **killed transition density** from Chapter 3. Under constant-coefficient Black–Scholes assumptions, Equation (58) is **exact at the continuous operator level** under constant coefficients; its finite-cell numerical implementation still has spatial and truncation errors, regardless of how large $\Delta t$ is.

### From Two-Point Trees to Multi-Cell Quadrature Lattices

A binomial tree approximates the integral in (58) with just two endpoints ($S_u$ and $S_d$). A far more faithful deterministic architecture partitions the alive log-price domain into $M$ destination **cells** $I_k = [y_k, y_{k+1}]$ (with cell midpoints or quadrature nodes $S'_k$) and integrates the killed kernel exactly over each cell:

$$w_k(S) = \int_{I_k} p_{BS}(S' \mid S)\,B(S, S')\,dS' = \int_{y_k}^{y_{k+1}} p^A(\Delta t, y \mid x)\,dy, \qquad V_i(S) = e^{-r\Delta t}\sum_{k=1}^M w_k(S)\,V_{i+1}(S'_k). \tag{59}$$

**Plain English:** Each weight $w_k(S)$ is the exact probability of starting at $S$ and landing inside bucket $I_k$ *without having been knocked out*. Because probability mass that hits the barrier is absorbed and disappears, these $w_k(S)$ are **subprobabilities**: they sum to strictly less than one ($\sum_k w_k(S) < 1$), and the missing mass $1 - \sum_k w_k(S)$ is the exact one-step knock-out probability!

* **Why this beats trees on barrier alignment:** Unlike a CRR or Leisen–Reimer tree—where the barrier $H$ cuts awkwardly between fixed tree nodes (Section 10.4)—we align the bottom cell edge $y_0 = \ln H$ **directly on the barrier wall**. Every cell $I_k$ lies cleanly inside the alive domain, eliminating sawtooth alignment oscillations.
* **Exact closed-form cell weights in Black–Scholes:** For a flat single barrier in log-space ($x = \ln(S/H) > 0$), substitute the drifted reflection formula (15) into (59). Since the integral of a Gaussian density over $[y_k, y_{k+1}]$ is a difference of standard-normal CDFs, every single cell weight $w_k(x)$ evaluates in closed form without numerical quadrature:
  $$w_k(x) = \left[\Phi\!\left(\frac{y_{k+1} - m_+}{v}\right) - \Phi\!\left(\frac{y_k - m_+}{v}\right)\right] - e^{-2\mu x/\sigma^2}\left[\Phi\!\left(\frac{y_{k+1} - m_-}{v}\right) - \Phi\!\left(\frac{y_k - m_-}{v}\right)\right],$$
  where $m_\pm = \pm x + \mu\Delta t$ and $v = \sigma\sqrt{\Delta t}$. (For a double barrier, sum the finite image series (29) or the spectral sine series (31) over $[y_k, y_{k+1}]$.)
* **Full-horizon single-step quadrature:** For a continuously monitored European barrier option with no intermediate Bermudan exercise dates or discrete fixings, we do not even need multiple time steps: set $\Delta t = T$ and integrate the terminal payoff directly against the full-horizon killed density via adaptive quadrature (`killed_quadrature_ko` in the companion module, which agrees with the closed-form reflection formula to near floating-point precision in the tested benchmark only).

---

### 11.1 From the killed density to a sub-stochastic matrix

When an option has **discrete monitoring dates**, **moving barriers**, **stepping coupons** (like autocallables), or **Bermudan early-exercise dates** $0 = t_0 < t_1 < \dots < t_N = T$, we chain the one-step operator (59) backward across time slices.

Partition the alive log-price region at step $i+1$ into $M$ cells $I_j = [y_j, y_{j+1}]$ with representative state nodes $x_j$ (e.g., cell midpoints or Gauss–Legendre nodes). Define the $M \times M$ **killed transition matrix** $Q^{(i)}$ whose $(r, j)$ entry is the exact one-step probability of moving from state $x_r$ at time $t_i$ into cell $I_j$ at time $t_{i+1}$ while surviving the barrier throughout $(t_i, t_{i+1})$:

$$Q_{rj}^{(i)} = \int_{I_j} p^A(\Delta t_i, y \mid x_r)\,dy. \tag{60}$$

**Reading the symbols:** $Q_{rj}^{(i)}$ is not the probability of merely ending in cell $j$; it is the probability of **ending there without having touched the wall**. In a conservative Markov chain, rows of a stochastic transition matrix sum to $1$. Here, because paths that touch the boundary are absorbed, each row sums to at most $1$:
$$\sum_{j=1}^M Q_{rj}^{(i)} = \Pr(\tau > t_{i+1} \mid X_{t_i} = x_r) \le 1.$$
Mathematically, $Q^{(i)}$ is a **sub-stochastic matrix** (its spectral radius is at most $1$; strict inequality requires suitable eventual absorption from all retained states).

Collecting the option values across all grid states into a column vector $\mathbf{V}_i = [V_i(x_1), \dots, V_i(x_M)]^\top$, backward pricing reduces to a clean matrix-vector recursion:

$$\mathbf{V}_i = e^{-r\Delta t_i}\,Q^{(i)}\,\mathbf{V}_{i+1}. \tag{61}$$

**Reading the symbols:** Matrix multiplication averages tomorrow's continuation values $\mathbf{V}_{i+1}$ using survival-aware transition weights $Q^{(i)}$, automatically enforcing $V = 0$ on knocked-out paths.

| Contract Structure | How $Q^{(i)}$ Behaves Across Time | Computational Advantage |
| :--- | :--- | :--- |
| **Flat Barrier & Uniform Time Steps** | $Q^{(i)} \equiv Q$ is **constant** across all steps | Build $Q$ once before the loop; backward stepping is just $N$ fast dense/banded matrix-vector products (`BLAS dgemv`) |
| **Piecewise-Flat / Step Barrier** | $Q^{(i)}$ changes only when the barrier steps | Reuse $Q$ within each flat segment; swap matrices only at step dates |
| **Continuously Moving Barrier $H(t)$** | Alive cells $I_j(t_{i+1})$ and kernel $p^A$ shift at each slice | Recompute active rows/columns at each slice, or transform to constant-width log coordinates (Sec 7.1) |
| **Bermudan / Autocallable Hybrid** | Apply exercise/redemption projection after each matrix step | $\mathbf{V}_i = \max\!\big(\mathbf{g}_{\text{ex}}(t_i),\; e^{-r\Delta t_i} Q^{(i)}\mathbf{V}_{i+1}\big)$ inside $D_{t_i}$ |

**Important contrast with Chapter 22 (`moving_barrier_quad`):** Notice the difference between Equation (60) here and the simpler Gaussian-cell approximation in Section 22.3 (`moving_barrier_quad`). In Section 22.3, we integrated the *unrestricted* Gaussian density over cells and merely applied an endpoint mask $\mathbf{1}_{\{x_j > h(t_{i+1})\}}$, which misses intrastep barrier crossings. Here in Equation (60), we integrate the **killed density** $p^A$ directly—capturing continuous intrastep absorption exactly.

---

### 11.2 Numerical conditioning and error decomposition

Even when an exact killed kernel $p^A$ is available, turning the continuous integral operator (58) into a finite matrix recursion (61) introduces five distinct sources of numerical error. Understanding how they interact prevents false confidence from naive grid tests:

$$\text{Total Error} = \underbrace{E_{\text{trunc}}}_{\text{far domain } y_{\max}} + \underbrace{E_{\text{quad/interp}}}_{\text{cell representation}} + \underbrace{E_{\text{time}}}_{\text{non-constant coeff.}} + \underbrace{E_{\text{kernel}}}_{\text{approx. } p^A} + \underbrace{E_{\text{cancel}}}_{\text{floating-point loss}}.$$

1. **Domain Truncation Error ($E_{\text{trunc}}$):** For a single lower barrier $H$, the alive domain $[0, \infty)$ is semi-infinite and must be capped at an upper cutoff $y_{\max}$ (typically $5$ to $7$ standard deviations above $\max(\ln S_0, \ln K)$). If $y_{\max}$ is too close, high-spot probability mass leaks out the top of the grid as if there were a phantom upper knock-out barrier—underpricing calls.
2. **Spatial Cell / Piecewise-Constant Continuation Error ($E_{\text{quad/interp}}$):** In Equation (59), replacing the smooth continuation function $V_{i+1}(y)$ inside cell $I_k$ by a single midpoint value $V_{i+1}(y_k^{\text{mid}})$ is a **midpoint quadrature rule**, which converges at $O(\Delta y^2)$ provided no strike kink falls inside a cell.
   * **Practical fixes:** Place a cell boundary **explicitly at the strike** $\ln K$ (eliminating kink smoothing error) and use higher-order **piecewise Gauss–Legendre quadrature** (e.g., 2 or 3 Legendre nodes per cell) instead of a single midpoint to jump from $O(\Delta y^2)$ to $O(\Delta y^4)$ or $O(\Delta y^6)$ spatial accuracy.
3. **Temporal Stepping Error ($E_{\text{time}}$):** Under constant-parameter Black–Scholes, $E_{\text{time}} = 0$ identically because the Chapman–Kolmogorov semigroup property makes $N$ steps of $\Delta t$ mathematically identical to one step of $N\Delta t$. However, if $r(t), q(t), \sigma(t)$ or a curved barrier $H(t)$ varies with time, freezing coefficients over $\Delta t_i$ introduces $O(\Delta t)$ or $O(\Delta t^2)$ splitting error.
4. **Kernel Approximation Error ($E_{\text{kernel}}$):** Under Dupire local volatility (Chapter 13) or SABR (Chapter 14), no closed-form $p^A$ exists. Approximating $p^A$ with a locally frozen Black–Scholes killed kernel only removes intrastep crossings to leading order; refining $\Delta t_i$ is still required to control state-dependent drift/volatility error.
5. **Catastrophic Floating-Point Cancellation ($E_{\text{cancel}}$):** Look closely at the reflection formula $p^A = p_\mu(y \mid x) - w\,p_\mu(y \mid -x)$ when spot $x$ is very close to the barrier ($x \downarrow 0$) or when $\Delta t$ is tiny ($v = \sigma\sqrt{\Delta t} \ll x$). Both Gaussian terms become nearly identical, so subtracting two 16-digit IEEE-754 floats that agree to 14 digits leaves only 2 digits of noisy precision—or even tiny negative weights $w_k < 0$!
   * **Practical fixes:** Clamp tiny numerical negative weights to zero ($w_k = \max(w_k, 0)$), switch to the **spectral sine series** (Section 5.1) when $\sigma^2 \Delta t / a^2$ is large in double barriers, or rewrite differences of close $\Phi(\cdot)$ values using complementary error functions (`scipy.special.erfcx`) in extreme near-wall regimes.

**Validation discipline:** Never trust a single grid comparison (e.g., comparing $M = 100$ against $M = 110$ cells): both grids may share the exact same upper truncation $y_{\max}$ or floating-point cancellation regime. Always double $M$, widen $y_{\max}$ independently, and verify that row sums $\sum_j Q_{rj}$ match the analytical survival probability $1 - F_\tau(\Delta t)$ from Equation (33).


# 12. Hull–White one-factor: rates do not behave like stocks

### 🔍 Chapter Decoder: Jargon, Intuition & Mathematical Anatomy

#### Before the Jargon: Why Does This Idea Exist?

**Meet the idea in everyday life.** A share’s percentage movement is often modeled with GBM. A short rate is different: it can be negative and is commonly modeled as a noisy spring that pulls back toward a time-dependent target. More importantly, the rate is both the thing we may bet on and the thing that discounts the payoff.

**Build it from what we already know.** Hull–White writes $dr_t=[\theta(t)-ar_t]dt+\sigma_r dW_t$. Solve this linear equation with an integrating factor to see how old shocks decay. The discount factor is $\exp[-\int_0^T r_sds]$, so it depends on the whole path. A change to a $T$-bond numeraire moves that discounting into the probability weights and changes the rate drift consistently.

**How it fits the earlier mathematics, and what changes.** This is no contradiction of Markov: $r_t$ can determine future conditional rate dynamics, while the accumulated discount factor is a path functional. The PDE handles it through a killing/discount term; a measure change handles it through a new numeraire. A bond-price barrier can reverse direction when mapped to a rate barrier.


**The Big Picture (Plain-English Summary):**
Interest rates pull back toward a long-run mean, and the discount factor itself is random—so an upper barrier on a bond price is actually a lower barrier on the short rate. Building on Chapter 11, this chapter adds the next layer of mathematical or practical machinery. The goal is to connect the contractual question to a precise mathematical object without mistaking an approximation for an identity.

#### 1. New Jargon & Mathematical Dictionary
| Jargon / Symbol | Layman Intuition | Mathematical Definition & Role in This Chapter |
| :--- | :--- | :--- |
| **Ornstein–Uhlenbeck (OU) Mean Reversion** | An OU process is a Gaussian spring with mean-reverting drift. | An OU process is a Gaussian spring with mean-reverting drift. |
| **Brownian Time Change** | Brownian time change measures elapsed quadratic variation rather than calendar time. | Brownian time change measures elapsed quadratic variation rather than calendar time. |
| **Money-Market (Q) vs. T-Forward Measure (QT)** | Money-market and T-forward measures use different numeraires and drifts. | Money-market and T-forward measures use different numeraires and drifts. |
| **Direction Reversal** | Direction reversal arises because a bond price decreases as its discount-rate state rises. | Direction reversal arises because a bond price decreases as its discount-rate state rises. |

#### 2. Step-by-Step Mathematical Demystification
- **Physical / Probabilistic Intuition:** Interest rates pull back toward a long-run mean, and the discount factor itself is random—so an upper barrier on a bond price is actually a lower barrier on the short rate.
- **Reading the Core Formula Left-to-Right:** The short rate is pulled toward a time-dependent target theta at speed a while Gaussian shocks of scale sigma_r arrive. Its own path determines the discount factor.
- **The #1 Practitioner & Numerical Trap:** Never pull stochastic discounting outside the expectation or mix money-market drift with T-forward-measure discounting. Bond-price barriers may reverse direction in short-rate coordinates.

**Core mathematical anatomy (notation consistent with this chapter):**

$$
\begin{aligned}dr_t&=[\theta(t)-ar_t]dt+\sigma_r\,dW_t^{\mathbb Q},\\V_0&=\mathbb E^{\mathbb Q}\!\left[e^{-\int_0^T r_sds}\,g(r_T)\mathbf1_{\{\tau>T\}}\right].\end{aligned}
$$

**Symbol-by-symbol checkpoint:** Read every variable using the definitions in the dictionary above and the chapter below. Check the pricing measure, units, survival event, maturity and boundary conditions before reusing this equation in a different model.


In equity and FX markets (Chapters 2–11), we modeled prices as geometric Brownian motions with constant interest rates. Interest rates break both assumptions at once:
1. **Mean reversion & negative values:** Rates do not wander off to infinity like stock prices; central banks and macro forces pull them toward long-run equilibrium levels, and nominal rates can dip below zero. Taking $\ln r_t$ is illegal when $r_t \le 0$, so we model the **short rate $r_t$ itself** as a Gaussian Ornstein–Uhlenbeck process.
2. **Stochastic discounting:** The underlying rate you are betting on *is also the discount rate* that determines the present value of your payoff. You cannot pull $e^{-\int_0^T r_s\,ds}$ outside the expectation.

Under the money-market risk-neutral measure $\mathbb Q$, the Hull–White one-factor (HW1F) short-rate SDE is [R9]:

$$dr_t = [\theta(t) - a r_t]\,dt + \eta\,dW_t, \qquad a > 0,\ \eta > 0. \tag{62}$$

**Plain English:** When $r_t$ rises above the time-dependent target $\theta(t)/a$, mean reversion pulls it down at speed $a$; when it drops below, mean reversion pulls it up. Meanwhile, $\eta$ injects normal (basis-point) random shocks. Unlike Black–Scholes $\sigma$ (which scales with spot), $\eta$ is an *absolute* volatility in rate units per $\sqrt{\text{year}}$.

### Integrating the SDE and Transforming to Brownian Time

Multiply (62) by the integrating factor $e^{at}$, apply Itô's product rule $d(e^{at}r_t) = a e^{at}r_t\,dt + e^{at}\,dr_t = e^{at}\theta(t)\,dt + \eta e^{at}\,dW_t$, and integrate from $0$ to $t$:

$$r_t = \underbrace{r_0 e^{-at} + \int_0^t e^{-a(t-s)}\theta(s)\,ds}_{m(t) \text{ (deterministic mean curve)}} + \eta\int_0^t e^{-a(t-s)}\,dW_s. \tag{63}$$

**Plain English:** Today's starting rate $r_0$ decays exponentially at rate $a$, blending into a weighted average of the future drift curve $\theta(s)$, while past Brownian shocks fade away exponentially as they age.

Because the stochastic integral is a deterministic integrand against Brownian motion, $r_t$ is **Gaussian** at every date $t$, with mean $m(t)$ and variance given by Itô isometry:

$$\operatorname{Var}(r_t) = \eta^2 \int_0^t e^{-2a(t-s)}\,ds = \frac{\eta^2}{2a}(1 - e^{-2at}). \tag{64}$$

**Plain English:** Mean reversion caps how uncertain distant interest rates can become: as $t \to \infty$, variance plateaus at $\eta^2/(2a)$ rather than growing linearly forever. Taking the zero-mean-reversion limit $a \to 0$ (via $1 - e^{-2at} \approx 2at$) recovers the familiar Brownian variance $\eta^2 t$.

To connect HW1F to our barrier machinery, strip away the mean $m(t)$ and undo the exponential damping by defining $Z_t = e^{at}[r_t - m(t)]$. Differentiating gives $dZ_t = \eta e^{at}\,dW_t$, which is a driftless martingale with deterministic quadratic variation (new clock):

$$v(t) = \eta^2 \int_0^t e^{2as}\,ds = \frac{\eta^2}{2a}(e^{2at} - 1). \tag{65}$$

**Plain English:** By the Dambis–Dubins–Schwarz theorem, $Z_t \overset{d}{=} B_{v(t)}$ is simply a standard Brownian motion running on the stretched clock $u = v(t)$. However, watch what happens to a flat rate barrier $r_t \le H$:
$$r_t \le H \iff Z_t \le b(u), \qquad \text{where} \quad b(u) = e^{at(u)}\big[H - m(t(u))\big].$$
Even for a constant rate barrier $H$, the transformed boundary $b(u)$ is **curved** in Brownian time $u$ because $e^{at}$ grows exponentially and $m(t)$ varies with the yield curve. Thus, Merton's single-image reflection formula (Chapter 3) does not apply directly; we must solve a curved-boundary Volterra equation (Section 19.5, [R5]) or a PDE (Section 19.3).

### Bond-Price and Swap-Rate Barriers: Beware Direction Reversals

In practice, rate barriers are often written on a **zero-coupon bond price** or a **par swap rate** rather than the overnight short rate $r_t$:
* **Zero-coupon bond barrier:** In HW1F, a bond maturing at $T_b \ge t$ is exponential-affine in the short rate:
  $$P(t, T_b) = A(t, T_b)e^{-B(t, T_b)r_t}, \qquad B(t, T_b) = \frac{1 - e^{-a(T_b - t)}}{a}.$$
  Because $B(t, T_b) > 0$, bond prices move **inversely** to interest rates. A *lower* bond-price knock-out $P(t, T_b) \le H_P$ translates into an *upper* time-dependent short-rate barrier:
  $$r_t \ge H_r(t) = \frac{1}{B(t, T_b)}\ln\!\left(\frac{A(t, T_b)}{H_P}\right).$$
* **Swap-rate barrier:** A forward-starting swap rate $S_{\text{swap}}(t)$ is a nonlinear ratio of zero-coupon bonds. A par swap rate is a ratio of bond-price combinations. Its monotonicity in a chosen state factor is not guaranteed merely because each discount bond is monotone. Verify the derivative for the actual payment schedule, curve and model before inverting a swap-rate barrier into a one-dimensional state boundary. (In multi-factor models like G2++ in Chapter 25, this inversion is no longer 1D and becomes a moving curve in a 2D state plane.)

---

### 12.1 The Hull–White discounting trap

In Black–Scholes, discounting by $e^{-rT}$ is trivial because $r$ is a constant number. In Hull–White, the discount factor $D(0,T) = \exp\!\left(-\int_0^T r_s\,ds\right)$ is a **random variable** correlated with the terminal rate $r_T$ and the path minimum $\min_{s \le T} r_s$.

**Three common discounting mistakes to avoid:**
1. **Pulling expectation inside the exponential:** Writing $\mathbb E^{\mathbb Q}[e^{-I_T}] \approx e^{-\mathbb E^{\mathbb Q}[I_T]}$ (where $I_T = \int_0^T r_s\,ds$) ignores Jensen's inequality. Because $I_T$ is Gaussian, $\mathbb E^{\mathbb Q}[e^{-I_T}] = \exp\!\left(-\mathbb E^{\mathbb Q}[I_T] + \frac{1}{2}\operatorname{Var}(I_T)\right) = P(0, T)$, which differs from $e^{-\mathbb E^{\mathbb Q}[I_T]}$ by the convexity factor $\exp(\frac{1}{2}\operatorname{Var}(I_T))$.
2. **Decoupling discounting from the payoff:** Writing $\mathbb E^{\mathbb Q}[e^{-I_T} g(r_T)] \approx P(0, T)\,\mathbb E^{\mathbb Q}[g(r_T)]$ ignores the covariance $\operatorname{Cov}(I_T, r_T) > 0$. When rates rise ($r_T$ is high), the integrated rate $I_T$ also tends to be high, making the discount factor $e^{-I_T}$ *smaller* right when a call payoff $(r_T - K)^+$ is largest!
3. **Using unrestricted conditional discounting on a barrier:** For a **vanilla** option (no barrier), $(r_T, I_T)$ is jointly Gaussian, so one can condition on $r_T = y$ analytically:
   $$\mathbb E^{\mathbb Q}[e^{-I_T}g(r_T)] = \int_{-\infty}^{\infty} g(y)\,\mathbb E^{\mathbb Q}[e^{-I_T} \mid r_T = y]\,p_{r_T}(y)\,dy. \tag{66}$$
   **Reading the symbols:** Inside the integral, $\mathbb E^{\mathbb Q}[e^{-I_T} \mid r_T = y] = \exp\!\left(-\mu_{I \mid r}(y) + \frac{1}{2}\sigma_{I \mid r}^2\right)$ adjusts the discount factor for the terminal rate level $y$. **Trap:** For a **barrier option**, paths that touched the wall $H$ are killed! Conditioning on survival $\{\tau > T\}$ changes the distribution of the path integral $I_T$ (for instance, surviving a lower barrier $h$ forces $r_s > h$ along the entire path, raising the average integrated rate $I_T$ and lowering the true discount factor). Plugging the *unrestricted* Gaussian formula for $\mathbb E[e^{-I_T} \mid r_T = y]$ into a killed density $p^A(T, y)$ silently misprices stochastic discounting.

---

### 12.2 The correct choice of measure: money-market vs. $T$-forward

How do we eliminate the stochastic discounting trap cleanly? We have two exact, mathematically equivalent choices—provided we never mix their drifts:

#### Route A: Stay in the Money-Market Measure $\mathbb Q$ (PDE / Path-Discounted MC)
Keep the money-market numeraire $M_t = \exp(\int_0^t r_s\,ds)$ and original drift $\theta(t) - a r_t$.
* **In a PDE (Section 19.3):** Include the $-rV$ discounting term directly in the backward generator:
  $$V_t + [\theta(t) - ar]V_r + \tfrac{1}{2}\eta^2 V_{rr} - rV = 0, \qquad V(t, h) = 0.$$
  The PDE automatically weights every surviving path by its exact pathwise discount factor $e^{-\int_0^T r_s\,ds}$ without needing any Gaussian conditioning trick.
* **In Monte Carlo (Section 19.4):** Accumulate $I_T^{(m)} = \int_0^T r_s^{(m)}\,ds$ along each simulated path and discount path-by-path via $\exp(-I_T^{(m)})$.

#### Route B: Switch to the $T$-Forward Measure $\mathbb Q^T$ (Semi-Analytical Volterra / Heat Potential)
To remove stochastic discounting from the expectation altogether, choose the zero-coupon bond $P(t, T)$ maturing at payment date $T$ as the numeraire. Under $\mathbb Q^T$, today's bond price $P(0, T)$ pulls cleanly outside the expectation:

$$V_0 = P(0, T)\,\mathbb E^{\mathbb Q^T}\!\left[g(r_T)\,\mathbf{1}_{\{\tau > T\}}\right].$$

**Deriving the $T$-forward drift change (Girsanov's theorem):** Because $P(t, T) = A(t, T)e^{-B(t, T)r_t}$, Itô's lemma shows that the percentage volatility of the numeraire bond is $-B(t, T)\eta$. By Girsanov's theorem, changing numeraire from the money-market account $M_t$ to $P(t, T)$ shifts the Brownian motion via

$$dW_t^{\mathbb Q^T} = dW_t^{\mathbb Q} + \eta B(t, T)\,dt.$$

Substituting $dW_t^{\mathbb Q} = dW_t^{\mathbb Q^T} - \eta B(t, T)\,dt$ into (62) reveals the **exact $T$-forward short-rate SDE**:

$$dr_t = \Big[\theta(t) - \eta^2 B(t, T) - a r_t\Big]\,dt + \eta\,dW_t^{\mathbb Q^T}, \qquad B(t, T) = \frac{1 - e^{-a(T - t)}}{a}.$$

**Plain English:** Under the $T$-forward measure, the short rate drifts *lower* by $-\eta^2 B(t, T)$ because states where rates are high are heavily discounted by $P(t, T)$ and therefore receive less probability weight.

| Choice of Numeraire | Discounting Factor | Short-Rate Drift Coefficient | Best Numerical Engine |
| :--- | :--- | :--- | :--- |
| **Money-Market Measure ($\mathbb Q$)** | Path-dependent: $e^{-\int_0^T r_s\,ds}$ | $\theta(t) - a r_t$ | 1D Backward Absorbing PDE (with $-rV$ term) or path-discounted MC |
| **$T$-Forward Measure ($\mathbb Q^T$)** | Deterministic upfront: $P(0, T)$ | $\theta(t) - \eta^2 B(t, T) - a r_t$ | Semi-analytical Volterra / heat-potential method [R5] or $\mathbb Q^T$-bridge MC |

**Golden Rule of Rate Barriers:** Derive the drift under your chosen numeraire **before** transforming the barrier $H$ into the Brownian clock $u = v(t)$. Using the money-market drift $\theta(t) - ar_t$ while multiplying by $P(0, T)$ outside the expectation mixes two incompatible probability measures—omitting the $-\eta^2 B(t, T)$ convexity adjustment and systematically biasing barrier hit probabilities.


# 13. Dupire local volatility: keep the PDE, lose the easy mirror

### 🔍 Chapter Decoder: Jargon, Intuition & Mathematical Anatomy

#### Before the Jargon: Why Does This Idea Exist?

**Meet the idea in everyday life.** A Black–Scholes model uses one volatility number everywhere. Market calls are quoted across **many strikes and expiries**, often via implied volatilities or delta-based FX conventions. Imagine a table whose rows are maturities and columns are strikes. The shape across strikes tells us how terminal probability is distributed; the changes between maturities tell us how that distribution spreads. Dupire asks: what instantaneous local diffusion speed at each spot and date would reproduce those vanilla call prices?

**Build it from what we already know.** First convert market delta quotes to consistent strikes under the correct FX convention and build an arbitrage-controlled call-price surface $C(K,T)$. The first strike derivative describes discounted tail probability; the second strike derivative describes discounted terminal density. Differentiate the surface in maturity to measure its evolution. Dupire combines these derivatives to infer $\sigma_{\mathrm{loc}}(K,T)$; when used in the diffusion, the strike argument becomes the *current spot state* $S_t$, so volatility is read from a map $\sigma_{\mathrm{loc}}(S_t,t)$. A table lookup with interpolation, a spline, or a parametric representation are implementation choices, not different proofs of Dupire.

**How it fits the earlier mathematics, and what changes.** **Crucial separation:** an implied-volatility surface is not itself an instantaneous local-volatility surface; Dupire transforms one into the other under smoothness, no-arbitrage and deterministic-rate assumptions. A parametric stochastic-local-volatility design such as the manuscript’s discussion of Murex Tremor is a **different model architecture**, not merely a different way of tabulating Dupire. Its local component and stochastic variance must be specified and calibrated, and matching vanillas does not guarantee matching first-passage probabilities.


**The Big Picture (Plain-English Summary):**
When volatility changes with both stock price and time to match the market smile, symmetry breaks—so the mirror trick fails and you must solve a PDE or adjust discrete barriers. Building on Chapter 12, this chapter adds the next layer of mathematical or practical machinery. The goal is to connect the contractual question to a precise mathematical object without mistaking an approximation for an identity.

#### 1. New Jargon & Mathematical Dictionary
| Jargon / Symbol | Layman Intuition | Mathematical Definition & Role in This Chapter |
| :--- | :--- | :--- |
| **Local Volatility σloc​(K,T)** | Local volatility is a spot-and-time diffusion speed inferred from vanilla prices. | Local volatility is a spot-and-time diffusion speed inferred from vanilla prices. |
| **Dupire Forward Equation** | The Dupire equation links maturity slope and strike curvature to local variance. | The Dupire equation links maturity slope and strike curvature to local variance. |
| **Lamperti Transform** | Lamperti stretches the coordinate to normalize diffusion but changes drift. | Lamperti stretches the coordinate to normalize diffusion but changes drift. |
| **Vanna–Volga** | Vanna–Volga overlays approximate smile effects through sensitivities. | Vanna–Volga overlays approximate smile effects through sensitivities. |
| **BGK Continuity Shift** | BGK shifts a continuous barrier asymptotically to approximate discrete monitoring. | BGK shifts a continuous barrier asymptotically to approximate discrete monitoring. |

#### 2. Step-by-Step Mathematical Demystification
- **Physical / Probabilistic Intuition:** When volatility changes with both stock price and time to match the market smile, symmetry breaks—so the mirror trick fails and you must solve a PDE or adjust discrete barriers.
- **Reading the Core Formula Left-to-Right:** The numerator measures how a call surface changes with maturity after carry adjustments; the denominator measures its strike curvature, which encodes terminal density. The second formula is an asymptotic discrete-monitoring barrier shift.
- **The #1 Practitioner & Numerical Trap:** Check positive strike curvature and arbitrage-free smoothing. A vanilla fit does not determine every barrier law, and BGK must not be applied on top of an already discrete-monitoring engine.

**Core mathematical anatomy (notation consistent with this chapter):**

$$
\begin{aligned}\sigma_{\mathrm{loc}}^2(K,T)&=\frac{\partial_T C+(r-q)K\partial_K C+qC}{\tfrac12K^2\partial_{KK}C},\\H_{\mathrm{adj}}&=H\exp(\pm\beta\sigma\sqrt{\Delta t}).\end{aligned}
$$

**Symbol-by-symbol checkpoint:** Read every variable using the definitions in the dictionary above and the chapter below. Check the pricing measure, units, survival event, maturity and boundary conditions before reusing this equation in a different model.


### 13.0B Verification conditions for Dupire and local-volatility barrier calculations

The formula $\sigma_{\mathrm{loc}}^2(T,K)=2[C_T+qC+(r-q)KC_K]/(K^2C_{KK})$ is derived for deterministic constant $r,q$, smooth arbitrage-free call prices and a positive spot diffusion. The density identity is $C_{KK}=e^{-rT}p(T,K)$, so $C_{KK}$ must be positive where division occurs. For a constant Black–Scholes volatility surface the formula must return that constant volatility for a range of strikes and maturities, not merely at the money. At small $C_{KK}$, numerical differentiation is ill-conditioned; smoothing is not optional in noisy data, but smoothing must preserve static no-arbitrage.

**Decoder:** $C_T$ is the maturity slope of call value; $C_K$ its strike slope; $C_{KK}$ its strike curvature; $p$ the terminal risk-neutral *probability density*; $K$ the strike, $T$ maturity. **Why a teenager can follow it:** we infer how fast the probability cloud spreads by measuring how call prices bend across strikes and change across time. **Important distinction:** reproducing all vanilla marginals does not uniquely determine first-hitting probabilities. A local-volatility barrier value is model-dependent, not a theorem extracted from vanilla prices alone. Source: Dupire, *Pricing with a Smile*, Risk (1994; 2007 reprint).



### 13.0A Dupire's equation in five explicit algebraic moves

**Contract and assumptions.** Let $C(T,K)=e^{-rT}\mathbb E[(S_T-K)^+]$, with deterministic constant $r,q$, positive diffusion $dS=(r-q)Sdt+\sigma_{\rm loc}(t,S)S\,dW$, and a smooth arbitrage-free call surface. Here $T$ is maturity, $K$ is strike, and $p(T,s)$ is the *undiscounted* terminal risk-neutral density.

**Move 1: write the call as an integral.**

$$C(T,K)=e^{-rT}\int_K^\infty(s-K)p(T,s)ds.$$

**Move 2: differentiate in strike.** Leibniz's lower-endpoint term is zero because $(K-K)=0$. Therefore $C_K=-e^{-rT}\int_K^\infty p(T,s)ds$ and $C_{KK}=e^{-rT}p(T,K)$.

**Move 3: evolve the density.** The forward equation is

$$p_T=-\partial_s[(r-q)sp]+\frac12\partial_{ss}[\sigma_{\rm loc}^2(T,s)s^2p].$$

**Move 4: differentiate the call in maturity and integrate by parts.** The $-rC$ comes from discounting. The drift integral becomes $(r-q)e^{-rT}\int_K^\infty sp(T,s)ds=(r-q)(C-KC_K)$ because $e^{-rT}\int_K^\infty sp=C-KC_K$. The diffusion integral, after *two* integrations by parts with vanishing tail terms, is $\tfrac12K^2\sigma_{\rm loc}^2(T,K)C_{KK}$.

**Move 5: isolate local variance.** Combine $-rC+(r-q)(C-KC_K)$ to obtain

$$\boxed{\sigma_{\rm loc}^2(T,K)=\frac{2[C_T+qC+(r-q)KC_K]}{K^2C_{KK}}.}$$

**School-level intuition.** Strike curvature measures how many possible destinations are concentrated near the strike. Maturity slope measures how the option's value changes as those destinations spread over time. Dupire divides the observed spreading by the local density to infer the diffusion speed needed to reproduce the call surface.

**Decoder.** $C_T$ is the maturity derivative, $C_K$ the strike slope, $C_{KK}$ strike curvature, and $\sigma_{\rm loc}$ the instantaneous percentage volatility. **Independent checks:** insert an exact constant-volatility Black–Scholes call surface and recover $\sigma_{\rm loc}=\sigma$; require $C_{KK}>0$ where division is performed; verify dimensions. This formula does *not* extend unchanged to stochastic rates, discrete dividends or jumps, and a vanilla fit does not prove barrier-price accuracy.



Real markets do not live in a flat-volatility Black–Scholes world. If you look at an option chain on any equity index or currency pair, out-of-the-money puts trade at markedly higher implied volatilities than at-the-money options (skew), and extreme wings trade higher still (smile), while the entire curve shifts across maturities (term structure). Because a barrier option's survival depends on where the underlying wanders across *both* strike/delta levels and calendar time, pretending volatility is a single constant number $\sigma$ breaks down the moment spot moves toward the barrier.

### The Modeling Ladder: From Flat Reflection to Local and Stochastic-Local Volatility

To price barriers consistently with a non-flat volatility surface, desks climb a four-rung modeling ladder:

1. **Flat-Vol Reflection (Chapters 3–4):** Quotes the option using a single $\sigma_{\text{ATM}}$ as a fast baseline pricing model (not a numeraire), ignoring the smile entirely.
2. **Vanna–Volga Overlays (Section 13.2):** Bolts first- and second-order smile adjustments ($\text{Vanna}$ and $\text{Volga}$ hedged with $25\Delta$ risk reversals and butterflies) onto the flat-vol reflection price—fast, intuitive, but only an approximate static patch.
3. **Dupire Local Volatility (This Chapter):** Replaces constant $\sigma$ with a deterministic function $\sigma_{loc}(S_t, t)$ across every spot level $S$ and time $t$ so that a single self-consistent diffusion reproduces *every* European vanilla call and put price simultaneously.
4. **Local Stochastic Volatility / SLV (Section 14.5):** Because pure Dupire local volatility fixes future conditional smiles deterministically (and tends to flatten them over time), desks ultimately layer stochastic volatility on top of a Dupire leverage surface—or add desk "overhedge" adjustments—to capture realistic forward skew and barrier Vanna/Volga.

---

### The Local-Volatility SDE and Absorbing Backward PDE

Under Dupire's framework [R6], the asset evolves as a one-factor diffusion whose instantaneous percentage volatility depends on current spot $S_t$ and time $t$:

$$dS_t = (r - q)S_t\,dt + \sigma_{loc}(S_t, t)S_t\,dW_t. \tag{67}$$

**Plain English:** Volatility is no longer a single constant, nor is it a second independent random variable. Instead, it is a known "speed map" painted across the $(S, t)$ plane: wherever the price goes, it picks up the local speed assigned to that spot level and date. Because the step size depends on where the asset is, log-price increments are no longer Gaussian.

Given a smooth, arbitrage-free European call price surface $C(K, T)$ across all strikes $K$ and maturities $T$ (with constant $r, q$), Dupire's forward formula recovers the unique local variance map:

$$\boxed{\sigma_{loc}^2(K,T) = \frac{\partial_T C + (r - q)K\partial_K C + qC}{\tfrac{1}{2}K^2\partial_{KK}C}.} \tag{68}$$

**Plain English:** Comparing vanilla call prices across slightly different maturities ($\partial_T C$) and slightly different strikes ($\partial_K C, \partial_{KK} C$) reveals the exact instantaneous variance required at spot $K$ and time $T$. Notice the denominator: $\partial_{KK} C = e^{-rT} p(T, K)$ is the discounted risk-neutral probability density of finishing at strike $K$. In deep out-of-the-money wings where the density becomes tiny—or if raw market quotes contain butterfly or calendar arbitrage—the denominator approaches zero or turns negative, causing $\sigma_{loc}^2$ to explode or become complex.

Once $\sigma_{loc}(S, t)$ is calibrated, any continuously monitored knock-out option $V(t, S)$ satisfies the **backward absorbing PDE** inside the alive domain:

$$V_t + (r - q)S V_S + \tfrac{1}{2}\sigma_{loc}^2(S, t)S^2 V_{SS} - rV = 0, \qquad V(t, H(t)) = 0. \tag{69}$$

**Plain English:** The option's value flows backward from its terminal payoff at $T$, diffusing at the local speed $\sigma_{loc}(S,t)$, while the absorbing wall forces $V = 0$ the instant spot touches $H(t)$.

### Why Reflection and Lamperti Transforms Fail to Rescue Closed Forms

In log-spot coordinates $x = \ln S$, Itô's lemma converts (69) into

$$V_t + \left[r - q - \tfrac{1}{2}\sigma_{loc}^2(e^x, t)\right]V_x + \tfrac{1}{2}\sigma_{loc}^2(e^x, t)V_{xx} - rV = 0.$$

Why can't we just use the mirror-image trick from Chapter 3?
* **State-dependent speed breaks mirror symmetry:** Reflection requires that a path reflected across the wall $\ln H$ has the exact same diffusion variance and constant drift as the original path. Under Dupire, volatility above the barrier $\sigma_{loc}(H e^{+y}, t)$ differs from volatility below the barrier $\sigma_{loc}(H e^{-y}, t)$, destroying mirror symmetry.
* **The Lamperti transform trap:** One might try stretching space via the Lamperti transform $Y(S, t) = \int^S \frac{dz}{z\,\sigma_{loc}(z, t)}$ so that $dY_t = \mu_Y(Y_t, t)\,dt + dW_t$ has unit diffusion coefficient. However, the transformed drift $\mu_Y(Y_t, t)$ still depends nonlinearly on both state $Y_t$ and time $t$, and the barrier $Y(H(t), t)$ generally curves in time—leaving us right back at a moving-boundary problem where constant-drift reflection fails (Section 7.2). Replacing $\sigma$ in the Brownian bridge (45) by a locally frozen value $\sigma_{loc}(S_0, 0)$ is therefore only a short-step numerical approximation, not an exact formula.

**Companion solver note:** The notebook implements a tridiagonal implicit-Euler finite-difference solver in log space for (69). It assumes a fixed lower barrier and uses an approximate upper-domain boundary; the scheme is first-order in time and should be checked for positivity and grid refinement. With a *constant* local-vol function ($\sigma_{loc} \equiv \sigma_0$), it converges to the exact reflection price from Chapter 4. With a nonconstant local-vol surface, it supplies a clean deterministic benchmark, though **not** a full production calibration engine.

---

### 13.1 Derive the Dupire forward equation from call payoffs

Assume deterministic continuously compounded rates $r$ and dividend yield $q$, no jumps or discrete dividends, a sufficiently smooth call surface, and

$$dS_t=(r-q)S_t\,dt+\sigma_{\mathrm{loc}}(t,S_t)S_t\,dW_t.$$

Let $p(T,s)$ be the risk-neutral density of $S_T$. A European call has value

$$C(T,K)=e^{-rT}\int_K^\infty(s-K)p(T,s)\,ds.$$

**Decoder.** $K$ is strike, $T$ expiry, $s$ a possible terminal price, $p$ its density, and $C$ the discounted call value. The integral sums positive terminal payoffs, weighted by their probabilities.

Differentiate with respect to strike using Leibniz's rule. The lower-limit term vanishes because $s-K=0$ at $s=K$:

$$C_K=-e^{-rT}\int_K^\infty p(T,s)\,ds,\qquad C_{KK}=e^{-rT}p(T,K).$$

The forward Fokker–Planck equation is

$$p_T=-\partial_s[(r-q)sp]+\frac12\partial_{ss}[a(T,s)p],\qquad a(T,s)=\sigma_{\mathrm{loc}}^2(T,s)s^2.$$

Differentiate the call with respect to maturity:

$$C_T=-rC+e^{-rT}\int_K^\infty(s-K)p_T(T,s)\,ds.$$

For the drift contribution, integrate by parts once, assuming the upper-tail boundary term vanishes:

$$-\int_K^\infty(s-K)\partial_s[(r-q)sp]ds=(r-q)\int_K^\infty sp\,ds.$$

Since $\int_K^\infty sp\,ds=e^{rT}(C-KC_K)$, the discounted drift contribution equals $(r-q)(C-KC_K)$. For diffusion, integrate twice:

$$\begin{aligned}\frac12\int_K^\infty(s-K)\partial_{ss}(ap)ds&=\frac12\left[(s-K)\partial_s(ap)\right]_K^\infty-\frac12\left[ap\right]_K^\infty\\&=\frac12a(T,K)p(T,K).\end{aligned}$$

Combine the terms and substitute $e^{-rT}p(T,K)=C_{KK}$:

$$\boxed{C_T=\frac12\sigma_{\mathrm{loc}}^2(T,K)K^2C_{KK}-(r-q)KC_K-qC.}$$

Where $K>0$ and $C_{KK}>0$, solve for local variance:

$$\boxed{\sigma_{\mathrm{loc}}^2(T,K)=\frac{2[C_T+(r-q)KC_K+qC]}{K^2C_{KK}}.}$$

**Everyday explanation.** Maturity changes the call because discounting, expected carry and diffusion all change its distribution. Strike curvature reveals the density, letting us infer the local diffusion coefficient. **Validation:** constant $\sigma_{\mathrm{loc}}$ must reproduce the Black–Scholes surface. Noisy or arbitrage-inconsistent quotes can make the inferred variance unstable or negative. Stochastic rates, jumps and discrete dividends require modified equations.

### 13.2 Barrier pricing is not vanilla calibration: market quoting, smile integration, and model arbitrage

Two models can reproduce the exact same European vanilla call surface $C(K,T)$ yet imply completely different path distributions. Dupire local volatility specifies the unique one-factor Markovian diffusion consistent with marginal terminal densities; stochastic volatility models (like SABR or Heston) can match those exact same terminal marginals while generating radically different joint laws across intermediate times. Because barrier options depend on the running minimum or maximum ($\inf_{t \le T} S_t$ or $\sup_{t \le T} S_t$), **matching vanilla prices does not determine barrier prices**.

#### 1. Why the Reflection Formula Remains the Quoting "Lingua Franca" on Bloomberg

With dozens of competing local-vol, stochastic-vol, and SLV models across banks, interdealer brokers and trading terminals (such as Bloomberg's `OVML` FX option pricer) need a standardized translation layer so two desks can agree on a price without arguing over PDE grids.

* **TV (Theoretical Value) in Black–Scholes Reflection:** On FX exotic desks, dealers first compute the constant-volatility reflection price (Chapter 4) using the ATM implied volatility $\sigma_{\text{ATM}}$. Just as implied volatility is a quoting convention for vanillas rather than a belief that volatility is constant, **reflection-based theoretical value may be used as a model benchmark or quotation reference on particular desks; it is not a numeraire and is not a universal market convention** on Bloomberg screens.
* **Three Liquid Smile Pillars:** To move from flat-vol TV to a market-clearing price, FX desks anchor the smile to three liquid benchmark quotes per tenor:
  1. **ATM ($\sigma_{\text{ATM}}$):** At-the-money delta-neutral straddle volatility (level).
  2. **25-Delta Risk Reversal ($\text{RR}_{25} = \sigma_{25\Delta C} - \sigma_{25\Delta P}$):** Skewness / spot–vol correlation asymmetry.
  3. **25-Delta Butterfly ($\text{BF}_{25} = \tfrac{1}{2}(\sigma_{25\Delta C} + \sigma_{25\Delta P}) - \sigma_{\text{ATM}}$):** Kurtosis / tail thickness (vol-of-vol).
  *(In heavily skewed or long-dated pairs, 10-delta $\text{RR}_{10}$ and $\text{BF}_{10}$ pillars are added to pin down the wings.)*

#### 2. Integrating the Smile: Vanna–Volga First, Then Dupire Local Volatility

Desks bridge the gap from flat-vol reflection to full smile dynamics in two distinct stages:

1. **Stage 1 — Vanna–Volga Adjustment (Fast Analytic Overlay):**
   Before running a 2D PDE, FX desks adjust the constant-vol reflection price $V_{\text{BS}}(\sigma_{\text{ATM}})$ by matching first- and second-order barrier volatility sensitivities ($\text{Vega}_{DO}, \text{Vanna}_{DO}, \text{Volga}_{DO}$ from Section 4.5) with a static hedging portfolio of three liquid vanillas ($25\Delta$ put, ATM, $25\Delta$ call):
   $$V_{\text{VV}} \approx V_{\text{BS}}(\sigma_{\text{ATM}}) + \text{Vanna}_{DO} \cdot \Delta\sigma_{\text{RR}} + \tfrac{1}{2}\text{Volga}_{DO} \cdot \Delta\sigma_{\text{BF}}.$$
   Because $\text{Vanna}_{DO}$ and $\text{Volga}_{DO}$ already incorporate barrier reflection and knock-out sensitivity, do **not** multiply them by an extra survival probability. *(Note: some pricing screens replace the analytical barrier Greeks with a rough survival-attenuated vanilla heuristic, $p_{\text{surv}}\!\left[\text{Vanna}_{\text{BS}} \cdot \Delta\sigma_{\text{RR}} + \tfrac{1}{2}\text{Volga}_{\text{BS}} \cdot \Delta\sigma_{\text{BF}}\right]$, since raw vanilla Vanna–Volga without touch attenuation systematically overprices one-touch and knock-out options.)*
2. **Stage 2 — Dupire Local Volatility (Full Surface PDE):**
   To enforce no-arbitrage across every strike and tenor simultaneously, the desk interpolates the three pillars into a smooth implied volatility surface $\sigma_{\text{imp}}(K, T)$ (e.g., via SABR or SVI parameterization), converts it to call prices $C(K, T)$, applies Dupire's formula (68) to extract $\sigma_{loc}(S, t)$, and solves the absorbing PDE (69).


#### 3. A Market of Its Own: Why Barrier Vols Diverge from Vanilla Vols

Even though a barrier option and a vanilla call/put reference the **exact same underlying spot price**, the exotic barrier market operates as a separate supply-and-demand ecosystem:

* **One-Sided Structural Flows:** Retail structured-note issuance (autocallables and reverse convertibles, Appendix B) floods dealers with long down-and-in put exposure, while corporate hedging programs systematically sell knock-out wings. Because dealers must dynamically delta- and vega-hedge these concentrated barrier cliffs, **market-clearing barrier quotes trade at a spread ("overhedge" or "model reserve")** relative to pure Dupire LV.
* **The Pure LV Forward-Smile Bias:** Pure Dupire local volatility predicts that future implied volatility smiles flatten out over time. Consequently, Dupire tends to **underprice** forward-starting skew risk and misprice double no-touch / reverse knock-out options relative to SLV models (Section 14.5). Market makers therefore calibrate an SLV mixing parameter (such as Tremor's cursor $\eta$ in Section 14.5) directly to **liquid interdealer barrier quotes** (e.g., 1-year one-touch or reverse knock-out benchmarks), turning the barrier market into an independent calibration instrument rather than a passive derivative of vanillas.

#### 4. How Model Selection Is Used to Confuse or Mislead Counterparties

Because models calibrated to the same vanilla surface may disagree on barriers, unexplained model changes can create valuation disputes. The following are **hypothetical control scenarios**, not findings of wrongdoing against any particular desk:

| Misleading Practice | Mechanism | How Practitioners Detect & Block It |
| :--- | :--- | :--- |
| **"Model Shopping" on Day-1 Margin** | Quoting a client structure using **pure Dupire LV** when LV gives a higher upfront yield/coupon (because flat forward smiles underprice knock-in risk), while the desk internally risk-manages and marks the book on **SLV / Stochastic Vol**. | Require **consistent model governance**: the pricing model used for client mark-to-market disclosures must match the desk's official risk-management engine, with explicit model-reserve attribution. |
| **Unattenuated Vanna–Volga Overpricing** | Applying raw vanilla Vanna–Volga weights without attenuating for barrier knock-out probability ($p_{\text{surv}} = 1$), inflating theoretical value on near-the-wall digitals and touch options during mark-to-market disputes. | Benchmark Bloomberg `OVML` Vanna–Volga quotes against an absorbing Dupire PDE (69) and an SLV PDE (Section 14.5) at identical vanilla pillar inputs. |
| **Cherry-Picking Pillar Interpolation** | Altering extrapolation outside the $10\Delta\text{–}25\Delta$ wings when computing $\partial_{KK} C$ in Dupire's formula (68), causing local variance $\sigma_{loc}^2(K,T)$ to spike or collapse near a deep out-of-the-money barrier $H$. | Enforce **butterfly and calendar arbitrage checks** ($\partial_{KK} C > 0$, $\partial_T C + \dots > 0$) across the entire grid and cap extreme wing local-vol ratios. |
| **Discrete vs. Continuous Substitution** | Quoting a **continuously monitored** reflection formula on Bloomberg for a contract whose legal confirmation specifies **daily fixing observations** (or vice versa) without applying the Broadie–Glasserman–Kou continuity adjustment (Section 13.3, [R8]). | Always cross-check the ISDA/confirmation observation schedule against the pricer's monitoring flag and apply $H \mapsto H_{\text{eff}}$ before accepting a screen quote. |


**Validation rule:** Always test your local-vol PDE against a constant-volatility limit ($\sigma_{loc}(S,t) \equiv \sigma_0 \implies$ exact reflection price from Chapter 4), verify smile consistency against the $25\Delta$ RR/BF pillars, and—when pricing live exotic books—calibrate your SLV mixing weight against observable liquid barrier benchmarks rather than trusting vanilla calibration alone.

### 13.3 The Broadie–Glasserman–Kou Continuity Adjustment: Bridging Discrete Fixings and Continuous Screens

In practice, many equity and FX barrier confirmations specify **discrete monitoring**—checking the barrier only at $m$ scheduled fixing instants $t_1, t_2, \dots, t_m = T$ (such as daily market closes or the 4:00 PM WM/Reuters fix) spaced by $\Delta t = T/m$. Because a discrete observer misses intradaily excursions that cross $H$ and bounce back before the fixing bell, a discretely monitored zero-rebate knock-out with the same underlying path model and payoff is **at least as valuable** (higher survival probability) than its continuously monitored counterpart, while its matching zero-rebate discretely monitored knock-in is **no more valuable**.

To price discrete barriers rapidly using continuous closed-form reflection formulas (Chapter 4)—or to audit Bloomberg screen quotes that default to continuous monitoring—**Broadie, Glasserman, and Kou (1997)** [R8] showed that shifting the contractual barrier *away* from the current spot price $S_0$ reproduces the discrete price to $o(1/\sqrt{m})$ accuracy. Specifically, use the **$+$** sign for an upper barrier ($H > S_0$) and the **$-$** sign for a lower barrier ($H < S_0$):

$$\boxed{H_{\text{eff}} = H \exp\!\left(\operatorname{sgn}(H - S_0)\,\beta_{\text{BGK}}\,\sigma\sqrt{\Delta t}\right) = \begin{cases} H \exp\!\left(+\beta_{\text{BGK}}\,\sigma\sqrt{\Delta t}\right), & H > S_0 \text{ (up barrier)}, \\ H \exp\!\left(-\beta_{\text{BGK}}\,\sigma\sqrt{\Delta t}\right), & H < S_0 \text{ (down barrier)}, \end{cases}} \tag{71a}$$

where $\beta_{\text{BGK}} = -\frac{\zeta(1/2)}{\sqrt{2\pi}} \approx 0.582597$, $\zeta(\cdot)$ is the Riemann zeta function ($\zeta(1/2) \approx -1.4603545$), and $\sigma$ is the underlying volatility:

* **Up barriers ($H > S_0$, Up-and-Out / Up-and-In):** Use the **$+$** sign ($H_{\text{eff}} = H e^{+\beta_{\text{BGK}}\sigma\sqrt{\Delta t}} > H$). The barrier is shifted *higher* because discrete monitoring makes an upward breach harder to trigger.
* **Down barriers ($H < S_0$, Down-and-Out / Down-and-In):** Use the **$-$** sign ($H_{\text{eff}} = H e^{-\beta_{\text{BGK}}\sigma\sqrt{\Delta t}} < H$). The barrier is shifted *lower* because discrete monitoring gives spot extra room to dip intraday without triggering a fixing breach.

**Plain English:** Because discrete monitoring is "blind" between fixings, the true barrier behaves like a continuous wall placed roughly $0.5826$ daily standard deviations ($\sigma\sqrt{\Delta t}$) further out of reach. For example, with $H = 80$, $\sigma = 20\%$, and daily monitoring ($\Delta t = 1/252$), $\beta_{\text{BGK}}\sigma\sqrt{\Delta t} \approx 0.5826 \times 0.20 \times 0.06299 \approx 0.00734$, shifting a down barrier to $H_{\text{eff}} \approx 80 \times e^{-0.00734} \approx 79.415$. Plugging $H_{\text{eff}} = 79.415$ into Merton's continuous reflection formula (24) removes the first-order $O(1/\sqrt{m})$ discrete-monitoring gap.


#### Three Practitioner Traps with the BGK Shift

1. **Double-counting discrete monitoring:** Never apply the BGK barrier shift (71a) inside a discrete time-stepped lattice, time-sliced FFT (Chapter 23), or discrete Monte Carlo loop whose time step already matches $\Delta t$—doing so shifts the barrier twice. Use $H_{\text{eff}}$ **only** inside *continuously monitored* analytical or quadrature engines.
2. **Near-the-barrier breakdown ($|S_0 - H| \lesssim \sigma\sqrt{\Delta t}$):** The asymptotic expansion assumes spot is not sitting right on top of the wall. If $S_0$ hovers within one fixing standard deviation of $H$, the shifted continuous wall $H_{\text{eff}}$ can distort near-wall Delta and Gamma; switch to an explicit discrete-monitoring quadrature or PDE reset at each fixing date $t_k$.
3. **Smile and stochastic-volatility interaction:** In Dupire local volatility (69) or SLV (Section 14.5), $\sigma$ varies with spot and time. Evaluating (71a) with a single ATM volatility ignores local skew near the barrier; in a PDE solver, discrete monitoring is handled **exactly** without any BGK approximation simply by evolving the free PDE between fixing dates and applying the projection mask $V(t_k^-, S) = \mathbf{1}_{\{S \in D_{t_k}\}} V(t_k^+, S)$ at each observation time $t_k$.


# 14. SABR: a second random engine enters the room

### 🔍 Chapter Decoder: Jargon, Intuition & Mathematical Anatomy

#### Before the Jargon: Why Does This Idea Exist?

**Meet the idea in everyday life.** In GBM, the price wanders while its volatility is fixed. SABR lets volatility wander too, sometimes in step with the price. A market selloff can coincide with rising volatility, so the frequency of touching a lower barrier changes even when a vanilla smile looks similar.

**Build it from what we already know.** Write a forward SDE and a second SDE for volatility. Their Brownian shocks have correlation $\rho$. Applying two-variable Itô gives one curvature term for each state and one mixed derivative for their covariance. The CEV exponent $\beta$ controls how price level scales the forward shock; $\nu$ controls how volatile volatility itself is. SLV adds a leverage map whose conditional variance is calibrated to vanilla marginals.

**How it fits the earlier mathematics, and what changes.** The new two-state process can still be Markov in the **joint** state $(F,\alpha)$, though forward alone is generally insufficient. Heston, Bates and rough models change variance, jumps or memory in distinct ways. A vanilla smile fit is not a barrier fit, and the chapter’s research solvers retain documented convergence limitations.


**The Big Picture (Plain-English Summary):**
Volatility now has its own random coin flip correlated with the stock; calibration to vanilla smiles alone doesn't pin down barrier prices because different mixes of local vs. stochastic vol hit walls differently. Building on Chapter 13, this chapter adds the next layer of mathematical or practical machinery. The goal is to connect the contractual question to a precise mathematical object without mistaking an approximation for an identity.

#### 1. New Jargon & Mathematical Dictionary
| Jargon / Symbol | Layman Intuition | Mathematical Definition & Role in This Chapter |
| :--- | :--- | :--- |
| **Stochastic Volatility (αt​)** | Stochastic alpha is a random instantaneous volatility factor. | Stochastic alpha is a random instantaneous volatility factor. |
| **Spot-Vol Correlation (ρ)** | Rho measures correlation between forward and volatility shocks. | Rho measures correlation between forward and volatility shocks. |
| **CEV (β)** | Beta controls the constant-elasticity-of-variance backbone. | Beta controls the constant-elasticity-of-variance backbone. |
| **Mixed Derivative (∂xy​V)** | The mixed derivative captures covariance in a two-state pricing PDE. | The mixed derivative captures covariance in a two-state pricing PDE. |
| **Gyöngy's Theorem** | Gyöngy projection matches one-time marginals under theorem hypotheses. | Gyöngy projection matches one-time marginals under theorem hypotheses. |
| **SLV Leverage Function L(S,t)** | The SLV leverage function scales stochastic variance to target local variance. | The SLV leverage function scales stochastic variance to target local variance. |
| **Heston / Bates / Rough-Heston** | Heston models stochastic variance, Bates adds jumps, and rough Heston adds memory. | Heston models stochastic variance, Bates adds jumps, and rough Heston adds memory. |

#### 2. Step-by-Step Mathematical Demystification
- **Physical / Probabilistic Intuition:** Volatility now has its own random coin flip correlated with the stock; calibration to vanilla smiles alone doesn't pin down barrier prices because different mixes of local vs. stochastic vol hit walls differently.
- **Reading the Core Formula Left-to-Right:** Forward F and volatility alpha each receive a random shock; beta controls the forward backbone, nu volatility-of-volatility, and rho their correlation. The final term is the mixed curvature induced by shared shocks.
- **The #1 Practitioner & Numerical Trap:** Hagan vanilla implied volatility is not a barrier first-passage law. Positivity of a discretized transition does not prove convergence; check Black limit, correlated mixed stencil and volatility boundaries.

**Core mathematical anatomy (notation consistent with this chapter):**

$$
\begin{aligned}dF_t&=\alpha_tF_t^{\beta}\,dW_t^1,\\d\alpha_t&=\nu\alpha_t\,dW_t^2,\\d\langle W^1,W^2\rangle_t&=\rho\,dt,\\\mathcal L_{F\alpha}V&=\rho\nu\alpha^2F^{\beta}V_{F\alpha}.\end{aligned}
$$

**Symbol-by-symbol checkpoint:** Read every variable using the definitions in the dictionary above and the chapter below. Check the pricing measure, units, survival event, maturity and boundary conditions before reusing this equation in a different model.


### 14.0L The craft of quantitative modelling: where the hair-pulling begins

> **A mathematical proof tells us what must be true under its assumptions. It does not promise that our first numerical implementation will reproduce it.**

Quantitative modelling is both a science and a craft. The science supplies probability measures, stochastic calculus, boundary conditions, existence arguments, and exact limiting identities. The craft is choosing representations, grids, quadratures, transformations, tolerances, and diagnostics that make those identities numerically accessible. Neither substitutes for the other. A beautiful equation can be implemented badly; a stable-looking price can solve the wrong problem.

This chapter deliberately preserves our real development history. We began with a two-dimensional SABR PDE. Its mixed-derivative stencil lacked a straightforward positivity guarantee, and the artificial boundaries needed more justification. We tried a positive Markov transition matrix. Its entries were nonnegative, yet its Black-limit prices **did not converge** under fixed-grid time refinement: at 96 steps it returned about 8.37322 against a benchmark near 7.87659. We added bridge survival weights, but these corrected a different issue: crossings between endpoints. We used an exact Black-limit fallback, which restored the known special case **without repairing** the general solver. Monte Carlo with paired paths gave more stable comparisons, but sampling compatibility was not a proof of unbiased continuous-SABR pricing. We therefore changed the decomposition itself, conditioning on volatility paths and integrating the remaining one-dimensional killed Gaussian transition. Spatial refinement was encouraging, but still imperfect. Finally, a near-wall cancellation risk led us to factor the reflection kernel and use `expm1`, passing local survival-integral tests. This last result verifies the local kernel, **not** the entire hybrid pricing engine.

#### What readers should learn from this sequence

1. **State the theorem and its assumptions.** Exactness belongs to a particular model, monitoring convention, payoff currency, and measure.
2. **Build the simplest independent benchmark first.** The $\nu=0$ Black barrier case was more revealing than attractive stochastic-volatility outputs.
3. **Separate errors.** Model error, barrier-monitoring bias, time stepping, quadrature, boundary truncation, and Monte Carlo noise are not interchangeable.
4. **Change one numerical axis at a time.** A coupled refinement can conceal the source of an error; positivity alone cannot establish convergence.
5. **Do not cosmetically fix failed mathematics.** Clipping a negative probability or forcing a price into bounds can hide the symptom rather than cure the scheme.
6. **Preserve failed experiments.** Keep parameters, random seeds, reference values, errors, and the exact version of the code. A failure is evidence, not embarrassment.
7. **Be willing to change representation.** Conditional expectation and killed-kernel quadrature changed the problem's numerical structure instead of adding more patches to a fragile two-dimensional stencil.
8. **Use explicit release gates.** A passed unit test is not a production model approval. Independent implementation, stress testing, model-risk review, and governance remain separate obligations.

#### A practical research notebook contract

For each experiment, record: **hypothesis; mathematical identity or limiting case; implementation; parameter set; numerical resolution; expected result; observed result; uncertainty; pass/fail; diagnosis; next experiment.** Never replace an earlier failed output with a later successful one without retaining the historical record. When an error source remains unknown, say *unknown* rather than manufacturing an explanation.

**For a younger reader:** solving a differential equation on paper is like designing a bridge. Writing a numerical solver is like building that bridge out of real materials, with finite measurements and imperfect tools. The design equations matter enormously, but the structure still needs load tests. Some of the most useful learning begins when the first test fails.

**For the practicing quant:** the hair-pulling usually starts after the theorem. That is not evidence that mathematical rigor is unimportant. It is precisely why proofs, independent benchmarks, numerical analysis, and engineering discipline must work together. The art is choosing the right approximation; the science is showing what it actually computes and how far its answer can be trusted.

**Decoder:** $\nu$ is SABR volatility of volatility; *Black limit* means constant volatility when $\nu=0$ in lognormal SABR; *killed kernel* is a transition density that excludes barrier-hit paths; *convergence* means the approximation approaches a specified target as numerical errors are controlled. A near-zero change between two numerical prices is not, by itself, convergence.



### 14.0K Stable killed-kernel evaluation near the barrier

The reflected Gaussian formula in Section 14.0J subtracts two nearly equal exponentials near the absorbing wall. That is mathematically correct but can lose significant floating-point digits. Instead, factor out the unrestricted Gaussian. For log-distances $x,y>0$, conditional mean increment $m$ and variance $v>0$,

$$p^A(y\mid x)=\frac{e^{-(y-x-m)^2/(2v)}}{\sqrt{2\pi v}}\left[1-e^{-2xy/v}\right].$$

**Derive the factor:** divide the weighted reflected term by the unrestricted Gaussian. The exponent difference is $-2xy/v$; the conditional drift $m$ cancels. Evaluate the bracket as `-np.expm1(-2*x*y/v)` rather than subtracting `1-np.exp(...)`. This avoids catastrophic cancellation when $2xy/v$ is tiny. The resulting expression is nonnegative without clipping; it is zero at either absorbing boundary. **Everyday intuition:** rather than subtracting two almost identical large numbers, compute their small difference directly using a numerical function designed for that purpose.

The new self-contained notebook function `killed_gaussian_stable` has been independently checked by integrating its density against the closed-form survival probability for nine starting-distance/drift combinations, and by testing positive finite values very near the wall. The tests passed at absolute tolerance $10^{-10}$ for the nine integrals. **Scope:** this establishes a stable kernel calculation for a single constant-coefficient conditional interval. It does not prove convergence of the outer SABR volatility-path approximation, the finite-domain quadrature, or the complete continuously monitored barrier price.

**Decoder:** $x,y$ are distances above the log barrier, $m$ is conditional mean log increment, $v$ its variance, and $p^A$ is the absorbing transition density. When $v\to0$, the limiting deterministic transition needs separate treatment; the function intentionally rejects nonpositive variance.



### 14.0J Why we changed numerical strategy: conditional Monte Carlo and killed Gaussian quadrature

**The development record, not a retrospective success story.** We first used a two-dimensional SABR finite-difference PDE. Its centred mixed-derivative stencil had negative off-diagonal coefficients, and its volatility and distant-forward boundaries were not independently justified. We then tried a nonnegative Gaussian-transition matrix: although the discrete transition weights were positive, the $\nu=0$ Black-limit time-refinement test failed, with the 96-step value 8.37322 against the exact 7.87659. A frozen-volatility Brownian-bridge weighting fixed an important *monitoring approximation* but not the grid-convergence failure. A guarded exact Black fallback restored the known limit without repairing the stochastic-volatility solver. Finally, ordinary and paired Monte Carlo showed statistically compatible prices in selected cases, but neither gave an independently certified continuous SABR first-passage value. These are distinct failures and successes; none should be erased by the new method.

**The change of strategy.** Rather than discretise the entire correlated two-dimensional PDE, condition on the volatility-driving Brownian path. Under beta-one SABR and the chosen forward measure,

$$\frac{dF_t}{F_t}=\alpha_t\,dW_t^F,\qquad d\alpha_t=\nu\alpha_t\,dW_t^\alpha,\qquad dW_t^F=\rho\,dW_t^\alpha+\sqrt{1-\rho^2}\,dW_t^\perp.$$

The last Brownian motion is independent of the volatility driver. Itô's lemma and integration give

$$X_T=X_0-\tfrac12I_T+\rho J_T+\sqrt{1-\rho^2}\int_0^T\alpha_t\,dW_t^\perp,$$

where $X_t=\log F_t$, $I_T=\int_0^T\alpha_t^2dt$, and $J_T=\int_0^T\alpha_t\,dW_t^\alpha$. Conditional on the **full volatility-driving path**, the final stochastic integral is Gaussian with mean zero and variance $(1-\rho^2)I_T$. Thus a source of randomness can be integrated out rather than simulated. For $\nu>0$, the volatility SDE also yields $J_T=(\alpha_T-\alpha_0)/\nu$, because $d\alpha_t=\nu\alpha_t dW_t^\alpha$; no extra drift term belongs in this identity. At $\nu=0$, $\alpha$ is constant but $J_T=\alpha_0W_T^\alpha$ is still random when conditioning on the driving Brownian path. These statements concern the terminal conditional law; a barrier additionally depends on the conditional **entire path**.

**Stepwise conditional approximation.** On an interval of length $h$, freeze volatility at $a_i$, simulate the volatility-driver increment $\Delta W_i^\alpha$, and approximate the conditional log-forward increment by

$$m_i=-\tfrac12a_i^2h+\rho a_i\Delta W_i^\alpha,\qquad v_i=(1-\rho^2)a_i^2h.$$

Conditional on the sampled increments, approximate the residual log-forward movement as Brownian with constant drift $m_i/h$ and variance rate $v_i/h$. Its exact **within-that-approximating-model** killed transition density above a lower log barrier $b$ is

$$k_i^A(y\mid x)=\frac{1}{\sqrt{2\pi v_i}}\left[\exp\left(-\frac{(y-x-m_i)^2}{2v_i}\right)-\exp\left(-\frac{2m_i(x-b)}{v_i}\right)\exp\left(-\frac{(y+x-2b-m_i)^2}{2v_i}\right)\right],\quad x,y>b.$$

The second term is the weighted reflection image. It removes paths that touch and recover *inside the frozen conditional interval*. Define the one-dimensional backward operator

$$({\cal K}_if)(x)=\int_b^\infty f(y)k_i^A(y\mid x)dy.$$

Compose the operators for all intervals, apply the terminal payoff, and average over outer volatility-driver paths. This is a **Monte Carlo outer loop + one-dimensional killed-kernel quadrature inner loop**. The prototype `sabr_conditional_killed` uses uniform midpoint quadrature on a finite log-price interval. It does **not** implement the full heat-potential/Volterra solver of Lipton and Sepp, and the sampled increment approximation does not reproduce the exact conditional drift trajectory within each interval. Therefore its continuously monitored SABR result is still approximate.

**Why this helps.** The original PDE had to move a probability cloud across a two-dimensional grid while enforcing a barrier. The new method simulates one stochastic driver and integrates the remaining Gaussian probability on a one-dimensional alive domain. The killed kernel embeds within-step absorption, so there is no need to invent a negative-probability mixed-derivative stencil. But a positive kernel and a plausible price still do not prove convergence.

**Independent Black-limit evidence.** With $F_0=K=100$, $H=80$, $T=1$, $\alpha_0=0.2$, $\nu=\rho=0$, and an undiscounted forward-measure payoff, the exact killed-Gaussian benchmark is 7.876586685724. The new midpoint quadrature returned **7.88929667**, **7.87843404**, and **7.87573405** at 80, 160, and 320 log-grid cells, respectively. Absolute errors were about **0.0127100**, **0.00184735**, and **0.000852635**. With constant coefficients, results were nearly unchanged across 4, 8, and 16 time slices for each grid size. This is useful spatial-refinement evidence but **not a demonstrated asymptotic convergence order**, and the remaining error is too large for production pricing. The full nine-case record is supplied in `CONDITIONAL_HYBRID_TESTS.json`.

**Math decoder:** $F$ forward price, $\alpha$ stochastic volatility, $\nu$ volatility-of-volatility, $\rho$ shock correlation, $W^\perp$ independent Brownian driver, $I_T$ integrated variance, $J_T$ correlated stochastic integral, $m_i$ conditional log increment, $v_i$ residual conditional variance, $b$ lower log barrier, $k_i^A$ killed transition density, and $\mathcal K_i$ the surviving continuation-value operator. **School-level intuition:** instead of throwing dice for two kinds of uncertainty, throw dice for volatility and calculate the remaining range of price outcomes by weighted integration. The mirror term removes paths that hit the wall during each simplified step.

**Remaining gates:** separately refine volatility-path time steps, quadrature cell count, quadrature order, upper domain, and outer Monte Carlo paths; compare the $\rho=0$ time-change solution, the $\nu=0$ exact Black result, and an independent correlated-volatility solver; control kernel cancellation near the wall; test near-wall/high-$\nu$/high-$|\rho|$ cases. Until these are met, the hybrid is a **research implementation**, not a production model.

**Primary research connection:** Lipton, A. and Sepp, A. (2022), *Toward an efficient hybrid method for pricing barrier options on assets with stochastic volatility*, arXiv:2202.07849, https://arxiv.org/abs/2202.07849. Their conditional heat-potential approach motivates this architecture; the present finite-grid midpoint implementation is a different, simpler numerical approximation and must not be described as their verified algorithm.



### 14.0I Paired time refinement with common Brownian paths

To distinguish **time-step bias** from ordinary Monte Carlo noise, simulate one fine Brownian path and construct its coarser increments by summing adjacent fine increments. This ensures the 32-, 64-, and 128-step calculations experience the **same underlying Brownian shocks**, rather than unrelated simulations. For each path, subtract the coarse weighted payoff from the fine weighted payoff, then compute the mean and standard error of those *paired differences*. This is usually much more informative than subtracting two independently noisy sample means.

The companion `sabr_coupled_refinement.py` performed 80,000 common-path comparisons for beta-one SABR, $F_0=K=100$, lower wall $80$, $T=1$, $\alpha_0=0.2$, $\rho=-0.3$. For $\nu=0.35$, the 32-, 64-, and 128-step estimates were **7.80262635**, **7.80019293**, and **7.80193025**. The paired 32-to-64 change was **-0.00243341** with standard error **0.00236380**; the 64-to-128 change was **+0.00173732** with standard error **0.00168109**. Neither change is distinguishable from zero at a conventional two-standard-error threshold. At $\nu=0$, the paired changes were **-0.00031940 ± 0.00082246** and **-0.00086420 ± 0.00073346**, respectively, where the ± quantities are one standard error.

**What this establishes:** the sampled time-step changes are small relative to their paired sampling uncertainty in this parameter case. **What it does not establish:** a proven convergence rate, absence of common bias across all time steps, exact stochastic-volatility intrastep survival, or correctness of the separate grid PDE. The frozen-volatility bridge and Euler log-forward approximations still need independent error analysis. **Decoder:** $\nu$ is vol-of-vol; *paired standard error* measures uncertainty in the difference between two approximations on the same random paths. **Intuition:** compare two maps using the same journey rather than comparing two different journeys and blaming the maps for the difference.



### 14.0H Independent path simulation with statistical error bars (research-only)

The companion `sabr_mc_validation.py` provides a separately constructed path simulation of beta-one SABR. It simulates the log-volatility process with its exact per-step increment and the log-forward process with frozen starting volatility; it applies the conditional Brownian-bridge survival factor to each simulated interval. The resulting estimator is a **continuous-barrier approximation**, not an exact stochastic-volatility first-passage simulator. The sample standard deviation of weighted payoffs divided by the square root of the number of paths estimates **sampling error only**, not discretisation bias.

At $F_0=K=100$, lower wall $80$, $T=1$, initial volatility $0.2$, correlation $-0.3$, and 120,000 paths, the $\nu=0$ runs with 16, 32, 64, and 128 steps yielded prices **7.88884, 7.84352, 7.90799, and 7.93518**; their respective standard errors were approximately **0.03793, 0.03777, 0.03794, and 0.03799**. All four are within two estimated standard errors of the independently integrated continuous Black reference **7.876586685724**. This supports the *sampled Black-limit statistical compatibility*, not strict convergence. The $\nu=0.35$ results are in `MASTER11_SABR_MC_RESULTS.json`; they lack an independent exact SABR reference. One seed and fixed path count cannot isolate temporal bias. Domain convergence is inapplicable to this unbounded path simulation, but remains outstanding for the existing grid solvers.

**Operational gate:** do not label either grid solver or this Monte Carlo estimator production-certified. Required further evidence includes a stable time-refinement extrapolation with statistical confidence intervals, a second independent SABR method, strong-vol-of-vol and near-barrier stress tests, variance controls, discount/numeraire reconciliation, independent code review, and formal model-risk approval. **Intuition:** an estimate with an error bar can agree with the right answer without proving its algorithm becomes exact when refined. **Decoder:** $\nu$ is vol-of-vol; standard error quantifies finite-sample uncertainty, not mathematical approximation error.



### 14.0G Correct the Black-limit numerical branch without disguising the failed SABR solver

The original positive bridge transition approximation **failed** the $\nu=0$ refinement gate (Section 14.0F). We therefore preserve that failure as evidence and introduce a separately named **guarded research entry point**, `sabr_ko_guarded`. For the exact constant-volatility case $\nu=0$, it evaluates the GBM killed transition density by adaptive quadrature with an explicitly split strike kink. For $\nu>0$ it delegates to the existing experimental frozen-volatility bridge scheme, which remains *uncertified*. This is a model-consistent analytical fallback, **not a repair of the SABR time-stepping algorithm**.

For a lower wall in log-distance coordinates $x=\log(F_0/H)>0$, $y>0$, and zero-drift forward price, the log drift is $\mu=-\alpha^2/2$. The exact killed density is

$$p^A(T,y\mid x)=\frac{e^{-(y-x-\mu T)^2/(2\alpha^2T)}-e^{-2\mu x/\alpha^2}e^{-(y+x-\mu T)^2/(2\alpha^2T)}}{\alpha\sqrt{2\pi T}}.$$

Integrating $\max(He^y-K,0)$ (or the put payoff) against this density gives the **undiscounted** continuously monitored barrier value in the $T$-forward measure. The upper-wall version uses the reflected coordinate $-\log(F/H)$ and opposite log drift. The code integrates over a conservative finite Gaussian tail rather than passing an exponentially growing payoff to an infinite-range quadrature, which can otherwise encounter floating-point overflow. Tail cutoff, quadrature tolerance, payment currency and numeraire remain explicit limitations.

**Verified example:** $F_0=K=100$, $H=80$, $\alpha=20\%$, $T=1$, $\nu=0$ gives an undiscounted down-and-out call value approximately **7.876586685724**, agreeing with the independent killed-density benchmark to within $5\times10^{-12}$ in this case. The original failed 12/24/48/96-step prices are retained in Section 14.0F. **No production-level SABR validation is claimed.**

**Intuition:** When volatility stops moving, we already know the exact Brownian survival mathematics. Use it instead of forcing an inaccurate numerical approximation to pretend it has converged. **Decoder:** $\nu$ is volatility of volatility, $\alpha$ constant volatility in the limit, $p^A$ surviving probability density, $H$ barrier and $K$ strike.



### 14.0F Independent Black-limit regression: failed convergence gate

The bridge-weighted SABR comparator has now been tested at $\nu=0$ against an independently integrated killed Black log-forward density. The analytical down-and-out call reference is **7.876586685728359** for $F_0=K=100$, $H=80$, $\alpha=0.2$, $T=1$, with zero forward drift and no discount factor. With 80 forward intervals, 8 volatility intervals, five Gaussian quadrature nodes per dimension, and a fixed artificial domain, time steps 12, 24, 48, and 96 returned respectively **7.92644448, 8.00020872, 7.95865728, and 8.37322102**. Errors are not monotone; the 96-step error is about **0.49663**.

**This fails the Black-limit time-refinement acceptance gate.** The numerical comparator remains an educational research prototype, not a validated continuous SABR barrier pricer. The positive transition matrix and bridge/end-point ordering are true structural properties of the discrete construction, but do not imply consistency or convergence. Fixed Gaussian quadrature order and fixed spatial grid can interact strongly with shrinking transition variance; artificial boundary clamping and interpolation can also bias results. Before any production claim, independently refine quadrature order, spatial dimensions, time steps and domains, and demonstrate stable convergence to Black at $\nu=0$ and independent stochastic-volatility benchmarks at $\nu>0$.

**Decoder:** $\nu$ is volatility-of-volatility; setting it to zero freezes the volatility factor. *Nonmonotone* means that more time steps do not consistently bring the estimate closer to the reference. **Intuition:** taking smaller steps does not guarantee a better journey if the map grid and how we approximate each step are too coarse.



### 14.0E Brownian-bridge monitoring correction: a tested approximation, not certification

For frozen log-forward volatility $a=e^z$ during one time step $h$, conditional on two surviving log-forward endpoints $x,x'$, the probability of no crossing of a constant log barrier $b$ is $1-\exp[-2(x-b)(x'-b)/(a^2h)]$ for a lower barrier (replace distances by $b-x,b-x'$ for an upper barrier). Multiplying each positive quadrature transition weight by this factor accounts for intrastep crossings **exactly for the frozen-coefficient Brownian bridge**, not for the original stochastic-volatility SABR diffusion. Since the factor lies in $[0,1]$, the transition operator remains nonnegative and sub-stochastic. This also gives a pathwise ordering of bridge-weighted and endpoint-only discrete approximations for nonnegative payoffs.

The companion `sabr_ko_bridge_positive` implements the correction. Nine illustrative comparisons over three correlations and three coupled grids showed bridge prices below endpoint-only prices in every case. These runs are **not a grid-convergence proof**: all three discretization axes changed simultaneously, the far-field domain remained fixed, and Gaussian order was fixed at three. Under stochastic volatility, the within-step bridge is only a local frozen-volatility approximation; a consistent continuous-monitoring error analysis must be established separately.

**Intuition:** looking only at the beginning and end of a journey misses a detour through a forbidden zone. A bridge correction estimates that missing detour, but the estimate is exact only if the randomness follows the assumed Brownian rule during the interval. **Decoder:** $a$ is instantaneous log-forward volatility, $h$ the interval length in years, $x-b$ log-distance from a lower wall, and $Q$ the numerical transition operator. The full nine-case register is `MASTER11_SABR_BRIDGE_SWEEP.json`.



### 14.0D A positive-transition alternative, and exactly what it proves

A safer educational comparator is to discretise the **transition expectation**, rather than the correlated mixed derivative. For a state $(x,z)=(\log F,\log\alpha)$, over a small step $h$, use two independent standard-normal variables $U,V$:

$$x'=x-\tfrac12e^{2z}h+e^z\sqrt h(\rho U+\sqrt{1-\rho^2}V),\qquad z'=z-\tfrac12\nu^2h+\nu\sqrt hU.$$

Apply positive Gauss–Hermite quadrature weights to these Gaussian shocks. At each destination, use **bilinear interpolation with nonnegative weights** to the four adjacent nodes. Discard transitions ending across the absorbing wall. The resulting finite-state transition matrix $Q$ has $Q_{ij}\ge0$ and row sums at most one. Backward propagation $v^{(k+1)}=Qv^{(k)}$ therefore preserves nonnegative values for nonnegative payoffs. The companion notebook now contains `sabr_ko_positive_markov`, which implements this construction separately from the existing PDE.

**What this proves:** positivity of the finite-state *endpoint-killed approximation*, conditional on nonnegative quadrature and interpolation weights. **What it does not prove:** convergence to the exact continuously monitored SABR barrier price. Paths can cross and return inside a time step; volatility and forward coordinates are clamped at artificial far-field boundaries; Gaussian quadrature, time stepping and interpolation introduce separate biases. The scheme must be refined in time, both state coordinates, Gaussian order and domain extent before its prices can be used as independent convergence evidence. At $\nu=0$, the reference continuous barrier price is still the analytical Black single-barrier formula, not the finite-step endpoint-killed value.

**Decoder:** $U,V$ are independent unit-normal shocks, $h$ the time step, $Q$ a nonnegative matrix of approximate transition probabilities. **Intuition:** instead of giving a square on the grid a negative probability of moving diagonally, distribute its probability among possible destinations using only nonnegative fractions. This fixes a structural numerical defect, but it does not restore the missing paths between snapshots.



### 14.0C Discrete SABR operator: a positivity counterexample and boundary audit

In log coordinates $x=\log F$ and $z=\log\alpha$, the cross term is $\rho\nu e^z u_{xz}$. A centred nine-point stencil assigns diagonal coefficients $+c,+c,-c,-c$ where $c=\rho\nu e^z/(4\Delta x\Delta z)$. For any nonzero correlation, two coefficients are negative. Thus the spatial generator is not generally a Metzler matrix (a matrix with nonnegative off-diagonal entries), and the backward-Euler inverse need not be entrywise nonnegative. **An implicit time step is not, by itself, a proof of a positivity-preserving option-pricing scheme.**

The companion implementation also omits cross terms on the two volatility-grid edges rather than deriving a consistent correlated reflecting-boundary stencil. At the distant forward edge, the imposed terminal intrinsic payoff is held fixed at every earlier time. That is an artificial Dirichlet approximation, not an exact far-field option boundary. Because a barrier payoff is path-dependent, a zero or terminal intrinsic value on the distant boundary must be tested by expanding the domain. For $\nu=0$, the volatility state is frozen; the PDE must reduce to the Black log-forward equation, with an exact continuously monitored single-barrier benchmark at the same forward, discounting and payoff conventions.

**What must be reported:** minimum computed value across the entire grid, not just the interpolated price; a full matrix off-diagonal sign audit; forward/volatility/time refinement separately; far-forward and both volatility-boundary expansions; at least $\rho=-0.5,0,+0.5$; and a $\nu\to0$ Black limit across several barriers. If negative weights or nonconvergent boundary effects remain, label the solver **research-only**. **Decoder:** $u_{xz}$ is the mixed partial derivative, $\rho$ correlation, $\nu$ volatility of volatility, $\Delta x,\Delta z$ grid spacings. **Intuition:** an exact diffusion never assigns negative probability to a diagonal move; a convenient finite-difference stencil can do so.



### 14.0B SABR PDE boundary and convergence checklist, with a model limit

For the forward-measure SABR diffusion $dF=\alpha F^\beta dW_1$, $d\alpha=\nu\alpha dW_2$, $d\langle W_1,W_2\rangle=\rho dt$, the undiscounted forward-measure continuation $u(\tau,F,\alpha)$ satisfies

$$u_\tau=\frac12\alpha^2F^{2\beta}u_{FF}+\rho\nu\alpha^2F^\beta u_{F\alpha}+\frac12\nu^2\alpha^2u_{\alpha\alpha}.$$

This is a *two-state* equation. A lower zero-rebate knockout has $u(\tau,H,\alpha)=0$ for every admissible $\alpha$; at $\tau=0$, $u(0,F,\alpha)=(F-K)^+$ on the surviving region. If the payoff is paid at $T$ and the numeraire is $P(t,T)$, the currency price is $P(t,T)u(T-t,F_t,\alpha_t)$. Never insert a second deterministic discount factor. For $0<\beta<1$, the boundary at $F=0$ requires a stated model convention; $\alpha=0$, $\alpha=\alpha_{\max}$ and $F=F_{\max}$ require justified natural, asymptotic or artificial boundary treatments, not arbitrary zero values. The mixed derivative must use $\rho\nu\alpha^2F^\beta$, without an extra half.

**Convergence protocol:** hold $F_{\max},\alpha_{\max}$ fixed and refine $N_F,N_\alpha,N_t$ independently; then expand both far-field boundaries; repeat for $\rho\in\{-0.5,0,0.5\}$ and $\beta\in\{0,0.5,1\}$ where the boundary conventions permit. Record signed changes and compare with independent Monte Carlo including intrastep crossing treatment. A grid sequence alone is *not* proof of convergence. In the $\nu\to0$, $\beta=1$ limit, constant $\alpha$ yields lognormal Black pricing with the matching forward numeraire; for $\beta\ne1$, the limit is CEV, **not** Black–Scholes. A finite numerical tolerance must be specified before calling the limit passed.

**Decoder:** $\tau$ is remaining time, $F$ forward, $\alpha$ instantaneous volatility level, $\nu$ volatility of volatility, $\beta$ CEV exponent, $\rho$ Brownian correlation. **School-level intuition:** a two-dimensional grid is like a chessboard whose squares track both price and how wildly price moves; checking only the number of price squares cannot establish that the board is fine enough. Hagan et al. (2002) provide an *asymptotic vanilla implied-volatility approximation*, not an exact continuous-barrier pricing formula.



Under an appropriate forward measure, standard SABR has

$$dF_t=\alpha_tF_t^\beta dW_t^{(1)},\qquad d\alpha_t=\nu\alpha_tdW_t^{(2)},\qquad d\langle W^{(1)},W^{(2)}\rangle_t=\rho dt. \tag{72}$$

**Plain English:** the forward $F$ moves randomly; its volatility level $\alpha$ also moves randomly; $\nu$ controls volatility-of-volatility and $\rho$ ties their shocks together. We now have two state dimensions.

For a payoff priced under a compatible forward numeraire, the undiscounted generator is

$$\mathcal LV=\tfrac12\alpha^2F^{2\beta}V_{FF}+\rho\nu\alpha^2F^\beta V_{F\alpha}+\tfrac12\nu^2\alpha^2V_{\alpha\alpha}. \tag{73}$$

**Plain English:** the first term captures forward randomness, the last volatility randomness, and the middle cross derivative captures correlation. A barrier $F=H$ adds an absorbing boundary $V(t,H,\alpha)=0$ for every volatility state.

The backward equation is $V_t+\mathcal LV=0$ under this numeraire for the appropriately normalized terminal payoff. With a different numeraire or stochastic discounting, drift and discount terms must be restored. For $\nu=0,\beta=1$ the forward becomes lognormal and reflection returns; for $\nu=0,\beta=0$ it is arithmetic Brownian motion and reflection works in price space.

### 14.1A From correlated shocks to a two-state barrier PDE

Suppose a forward $F$ and its stochastic volatility factor $\alpha$ obey $dF=\alpha F^\beta dW_1$ and $d\alpha=\nu\alpha dW_2$, with $d\langle W_1,W_2\rangle=\rho dt$. For a value function $V(t,F,\alpha)$, second-order multivariate Itô gives

$$dV=V_tdt+V_FdF+V_\alpha d\alpha+\tfrac12V_{FF}(dF)^2+V_{F\alpha}dFd\alpha+\tfrac12V_{\alpha\alpha}(d\alpha)^2.$$

Compute the products one by one: $(dF)^2=\alpha^2F^{2\beta}dt$, $(d\alpha)^2=\nu^2\alpha^2dt$, and $dFd\alpha=\rho\nu\alpha^2F^\beta dt$. Therefore the generator is

$$\boxed{\mathcal LV=\tfrac12\alpha^2F^{2\beta}V_{FF}+\rho\nu\alpha^2F^\beta V_{F\alpha}+\tfrac12\nu^2\alpha^2V_{\alpha\alpha}.}$$

**Why no half on the cross term?** In a two-variable Taylor expansion there are two equal mixed contributions, each with half weight, so together they give one. **Everyday example:** Two shares may both react to the same market news. Ignoring the correlated shock misses how their joint movement changes the chance of crossing a wall. In SABR the same principle couples forward and volatility shocks. **Decoder:** $\beta$ is the forward exponent, $\nu$ volatility-of-volatility, $\rho$ correlation. A knockout boundary $V(t,H,\alpha)=0$ must hold for all admissible volatility states; a vanilla implied-volatility smile alone does not impose this boundary. A chosen numeraire, admissible state domain and volatility-boundary behavior remain model-specific.

## 14.1 Semi-analytical perturbation: expanding around a constant-vol world

When volatility-of-volatility $\nu$ is small relative to the time horizon ($\nu\sqrt{T} \ll 1$), we can treat stochastic volatility as a gentle ripple layered on top of a solvable baseline model. Rescale $\nu \mapsto \epsilon\nu$ in the SABR generator (73) and split it by powers of the small bookkeeping parameter $\epsilon$:

$$\mathcal L = \underbrace{\tfrac{1}{2}\alpha^2 F^{2\beta}\partial_{FF}}_{\mathcal L_0 \text{ (frozen-vol CEV/BS)}} + \epsilon \underbrace{\rho\nu\alpha^2 F^\beta \partial_{F\alpha}}_{\mathcal L_1 \text{ (spot–vol skew)}} + \epsilon^2 \underbrace{\tfrac{1}{2}\nu^2\alpha^2 \partial_{\alpha\alpha}}_{\mathcal L_2 \text{ (vol-of-vol smile)}}.$$

Expand the barrier option price as a power series $V = V_0 + \epsilon V_1 + \epsilon^2 V_2 + \cdots$, substitute into $V_t + \mathcal L V = 0$, and match like powers of $\epsilon$:

$$\begin{aligned}(\partial_t+\mathcal L_0)V_0&=0,\\(\partial_t+\mathcal L_0)V_1&=-\mathcal L_1V_0,\\(\partial_t+\mathcal L_0)V_2&=-\mathcal L_1V_1-\mathcal L_2V_0,\end{aligned} \tag{74}$$

with homogeneous terminal and boundary conditions $V_k(T, F, \alpha) = 0$ and $V_k(t, H, \alpha) = 0$ for every correction order $k \ge 1$ (since $V_0$ already satisfies the exact payoff and barrier conditions).

**Plain English:** Start with $V_0$, the exact barrier option price assuming volatility stays frozen at today's $\alpha_0$ (which for $\beta=1$ is just the Black–Scholes reflection formula from Chapter 4). Because $\alpha$ actually wiggles and correlates with spot, $V_0$ leaves behind a "residual error" $-\mathcal L_1 V_0$ inside the alive region. Solving the forced PDE for $V_1$ sweeps up that first-order skew error, and $V_2$ sweeps up the second-order smile curvature error.

### Reading the Green's function integral & why boundary layers bite

For a source term $f(s, F, \alpha) = \mathcal L_1 V_0(s, F, \alpha)$, the Feynman–Kac theorem expresses the first-order correction as the expected accumulated source prior to expiry or knock-out:

$$V_1(t, F, \alpha) = \mathbb E_{t,F,\alpha}\!\left[\int_t^{T \wedge \tau_H} f(s, F_s, \alpha_s)\,ds\right] = \int_t^T \int_D G_0^A(t, F; s, y)\,f(s, y, \alpha)\,dy\,ds,$$

where $G_0^A$ is the **absorbing Green's function** (killed transition density) of the baseline operator $\mathcal L_0$. Notice the sign: in $(\partial_t + \mathcal L_0)V_1 = -f$, a positive right-hand source $f$ produces a **positive** correction $V_1$ (because $-\partial_t V_1$ integrates forward from $t$ to $T$).

* **Intuition for $\mathcal L_1 V_0$:** Notice that $\mathcal L_1 V_0 = \rho\nu\alpha^2 F^\beta \frac{\partial^2 V_0}{\partial F \partial \alpha} = \rho\nu\alpha^2 F^\beta \cdot \text{Vanna}_0$. Thus, the first-order SABR barrier adjustment is literally the discounted expected path integral of **baseline Vanna** weighted by spot–vol covariance!
* **Where perturbation fails (boundary layers & large $\nu\sqrt{T}$):** Unlike vanilla options—where Hagan's asymptotic expansion works smoothly across strikes—a barrier option has a sharp absorbing wall at $F = H$. Near the wall ($F \downarrow H$) or as $t \uparrow T$, higher derivatives of $V_0$ inside $\mathcal L_1 V_0$ and $\mathcal L_2 V_0$ develop steep **boundary layers**. When $\nu\sqrt{T}$ is large or spot hovers close to $H$, truncating at $V_2$ can overshoot or lose accuracy, requiring a full 2D PDE or conditional path method.

---

## 14.2 Conditioning on volatility paths: splitting the randomness in two

Instead of expanding in small $\nu$, we can isolate the two Brownian drivers directly. For lognormal SABR ($\beta = 1$), decompose the forward's Brownian shock $dW_{1,t}$ into a piece parallel to the volatility shock $dW_{2,t}$ and an orthogonal shock $dW_{\perp,t}$ ($d\langle W_2, W_\perp\rangle_t = 0$):

$$dW_{1,t} = \rho\,dW_{2,t} + \sqrt{1-\rho^2}\,dW_{\perp,t}.$$

Substituting this into Itô's formula for $\ln F_t$ yields

$$d\ln F_t = -\tfrac{1}{2}\alpha_t^2\,dt + \rho\alpha_t\,dW_{2,t} + \sqrt{1-\rho^2}\alpha_t\,dW_{\perp,t}. \tag{75}$$

**Plain English:** Think of SABR as a two-stage coin flip. First, nature draws the entire volatility path $\{\alpha_t\}_{0 \le t \le T}$ and its shock path $\{W_{2,t}\}_{0 \le t \le T}$. Once that volatility story is locked in, the first two terms on the right-hand side of (75) become completely known numbers at every instant $t$, while the last term $\sqrt{1-\rho^2}\alpha_t\,dW_{\perp,t}$ is pure, uncorrupted Gaussian noise with known time-varying variance.

### Practical numerical routes for SABR barriers

Because the conditional drift path $-\frac{1}{2}\alpha_t^2\,dt + \rho\alpha_t\,dW_{2,t}$ pushes the log-forward around deterministically once $(\alpha_t, W_{2,t})$ is fixed, a plain flat-wall Black–Scholes bridge formula is **not exact** (as proven in Section 14.4). Practitioners therefore rely on three main routes:

1. **Two-dimensional absorbing PDE (gold standard for 1-asset SABR):** Solve $V_t + \mathcal L V = 0$ directly on a $(F, \alpha)$ grid with $V(t, H, \alpha) = 0$ across all volatility levels (implemented in Chapter 20).
2. **Conditional Gaussian / heat-potential methods:** Simulate or quadrature-sample $(\alpha_t, W_{2,t})$ paths, then solve the resulting 1D curved-boundary first-passage problem analytically or via Volterra integral equations before averaging (Lipton and Sepp [R13]).
3. **Controlled Monte Carlo with bridge approximations:** Simulate discrete steps $(F_{t_i}, \alpha_{t_i})$ and weight each interval by a local Brownian-bridge survival factor.

**Critical warning on Hagan's formula:** Hagan's famous SABR implied-volatility approximation [R7] matches *European vanilla terminal distributions*—it knows nothing about continuous barrier absorption. Plugging Hagan's implied volatility $\sigma_{\text{SABR}}(K, T)$ into Merton's Black–Scholes barrier formula (24) is a notorious desk error that ignores forward-smile dynamics and spot–vol correlation along the path. Likewise, the companion SABR Monte Carlo comparator (`sabr_bridge_mc`, detailed in Chapter 20) uses a frozen-volatility Brownian-bridge approximation rather than an exact continuous-SABR bridge, and is explicitly labeled a **bridge-corrected approximation**, not a validated continuous-barrier benchmark.

---

### 14.3 Derive the cross derivative in SABR

Under the forward measure used for this model, write

$$dF_t=\alpha_tF_t^\beta dW_t^{(1)},\qquad d\alpha_t=\nu\alpha_t dW_t^{(2)},\qquad d\langle W^{(1)},W^{(2)}\rangle_t=\rho\,dt.$$

For a smooth $V(t,F,\alpha)$, the two-dimensional Itô expansion is

$$dV=V_tdt+V_FdF+V_\alpha d\alpha+\frac12V_{FF}d\langle F\rangle+V_{F\alpha}d\langle F,\alpha\rangle+\frac12V_{\alpha\alpha}d\langle\alpha\rangle.$$

Multiply the stochastic coefficients and use the Brownian covariance rule:

$$\begin{aligned}d\langle F\rangle_t&=\alpha_t^2F_t^{2\beta}dt,\\d\langle\alpha\rangle_t&=\nu^2\alpha_t^2dt,\\d\langle F,\alpha\rangle_t&=\rho\nu\alpha_t^2F_t^\beta dt.\end{aligned}$$

The undiscounted generator is therefore

$$\boxed{\mathcal LV=\frac12\alpha^2F^{2\beta}V_{FF}+\rho\nu\alpha^2F^\beta V_{F\alpha}+\frac12\nu^2\alpha^2V_{\alpha\alpha}.}$$

**Why no one-half on the mixed derivative?** The Hessian has both $V_{F\alpha}$ and $V_{\alpha F}$, equal under smoothness, and their two half-contributions add to one full covariance term.

**Decoder.** $F$ is the forward, $\alpha$ its stochastic volatility factor, $\beta$ the backbone exponent, $\nu$ volatility-of-volatility, $\rho$ shock correlation, and $V_{F\alpha}$ the cross sensitivity. **Check:** at $\rho=0$ the cross term vanishes; at $\nu=0$ volatility is frozen. Barrier conditions must still be imposed across the complete volatility-state boundary.

### 14.4 Conditional Gaussianity is not an exact flat-barrier shortcut

At first glance, conditioning on the volatility path in lognormal SABR ($\beta = 1$) looks like a golden ticket back to Black–Scholes closed forms. It is not—and understanding *why* reveals the core mathematical difficulty of pricing barriers under stochastic volatility.

Start from Equation (75) for $X_t = \ln F_t$ when $\beta = 1$, decomposing $dW_{1,t} = \rho\,dW_{2,t} + \sqrt{1-\rho^2}\,dW_{\perp,t}$:

$$X_t = X_0 \underbrace{-\frac{1}{2}\int_0^t \alpha_s^2\,ds + \rho\int_0^t \alpha_s\,dW_{2,s}}_{D_t \text{ (known once }(\alpha_s, W_{2,s})\text{ is fixed)}} + \underbrace{\sqrt{1-\rho^2}\int_0^t \alpha_s\,dW_{\perp,s}}_{M_t \text{ (conditionally Gaussian)}}.$$

**Reading the symbols:** Suppose an oracle hands us the entire realized path of volatility $\{\alpha_s\}_{0 \le s \le T}$ and its driving shock $\{W_{2,s}\}_{0 \le s \le T}$. Then $D_t$ is no longer random—it is a known, deterministic curve in time. Meanwhile, because $W_\perp$ is completely independent of $W_2$, the remaining piece $M_t$ is a zero-mean Gaussian martingale with deterministic variance clock

$$A_t = (1-\rho^2)\int_0^t \alpha_s^2\,ds.$$

By the Dambis–Dubins–Schwarz time-change theorem, $M_t$ behaves just like a standard Brownian motion $B_{A_t}$ running on the new clock $u = A_t$.

Now rewrite the lower barrier condition $F_t \le H \iff X_t \le \ln H$ in terms of this conditional Brownian motion $B_u$:

$$B_{A_t} \le b(A_t), \qquad \text{where} \quad b(A_t) = \ln(H/F_0) - D_t = \ln(H/F_0) + \frac{1}{2}\int_0^t \alpha_s^2\,ds - \rho\int_0^t \alpha_s\,dW_{2,s}.$$

**Plain English:** Even after freezing the entire volatility path, the barrier does **not** stay flat! Because spot and volatility are correlated ($\rho \ne 0$) and the Itô convexity term $-\frac{1}{2}\alpha_s^2$ varies over time, the effective barrier $b(u)$ bends and wiggles along the path. Using a single "root-mean-square" volatility $\bar{\sigma} = \sqrt{\frac{1}{T}\int_0^T \alpha_s^2\,ds}$ inside the standard Black–Scholes flat-barrier formula (24) replaces that jagged, moving wall with a straight horizontal line—throwing away the exact spot–vol correlation feedback that makes barriers touch early during market sell-offs.

#### When does the flat-wall reflection shortcut actually survive?

| Regime | Effective Boundary $b(u)$ in Brownian Clock $u = A_t$ | Is Flat-Wall Reflection Exact? |
| :--- | :--- | :--- |
| **Zero correlation ($\rho = 0$) & deterministic $\alpha_s$** | $b(u) = \ln(H/F_0) + \frac{u}{2}$ (a straight line with constant slope $\frac{1}{2}$) | **Yes** — linear boundaries map to constant-drift reflection (Section 7.1) |
| **Zero correlation ($\rho = 0$) & stochastic $\alpha_s$** | $b(u) = \ln(H/F_0) + \frac{u}{2}$ (still linear in the clock $u = \int_0^t \alpha_s^2\,ds$!) | **Yes (Hull–White 1987 mixing theorem)** — conditional on total integrated variance $A_T$, the barrier is linear in clock $u$, so Black–Scholes mixing holds |
| **Nonzero correlation ($\rho \ne 0$) & stochastic $\alpha_s$** | $b(u) = \ln(H/F_0) + \frac{u}{2(1-\rho^2)} - \rho\int_0^{t(u)} \alpha_s\,dW_{2,s}$ (random, jagged curve) | **No** — the stochastic integral $\rho\int \alpha_s\,dW_{2,s}$ curves the boundary nonlinearly; requires a 1D Volterra/heat-potential solve per path or a 2D PDE |

**Why this matters for pricing and hedging:**
1. **The $\rho = 0$ surprise:** Notice that when $\rho = 0$, $D_t = -\frac{1}{2}A_t$, so $b(u) = \ln(H/F_0) + \frac{1}{2}u$ is a *straight line* in the variance clock $u$. In that special uncorrelated case, averaging the Black–Scholes barrier formula over the distribution of integrated variance $A_T$ is genuinely exact (the Romano–Touzi / Hull–White mixing theorem).
2. **Why $\rho \ne 0$ breaks mixing:** As soon as $\rho \ne 0$ (such as negative equity/FX skew $\rho < 0$), a downward spike in forward $F_t$ tends to occur simultaneously with an upward spike in $\alpha_t$ ($\Delta W_2 > 0$). That correlated shock pushes the effective barrier $b(u)$ sharply upward right when spot is falling, increasing early knock-out probability far beyond what an average-volatility Black–Scholes formula predicts.
3. **Practical takeaway:** Treating $\bar{\sigma}_{\text{RMS}}$ as an input to a flat-barrier formula is at best a rough zero-correlation benchmark—never a valid continuous-monitoring pricer for skewed markets.


## 14.5 Local Stochastic Volatility (LSV) and Modern SLV Frameworks

Pure Dupire local volatility (Chapter 13) fits the entire vanilla implied volatility surface $C(K,T)$ exactly, yet produces unrealistic forward-smile dynamics and systematically misprices barrier options whose survival depends on future conditional skew. Pure stochastic volatility models like SABR (Section 14.1) or Heston generate realistic forward smiles, but lack enough free parameters to match every market vanilla strike and maturity exactly.

**Local Stochastic Volatility (LSV)** marries both worlds by multiplying a stochastic volatility driver by a deterministic local-volatility component $L(S_t, t)$:

$$dS_t = (r - q)S_t\,dt + L(S_t, t)\,\sigma(V_t)\,S_t\,dW_t^{(1)}, \tag{76a}$$

where $V_t$ is a correlated stochastic variance or volatility factor ($d\langle W^{(1)}, W^{(2)}\rangle_t = \rho\,dt$).

### Gyöngy's Theorem and Non-Parametric Leverage

In standard non-parametric LSV (Lipton; Guyon and Henry-Labordère [R22]), $L(S_t, t)$ is a general **leverage surface** calibrated to match the market Dupire local-volatility surface $\sigma_{loc}(S, t)$. By Gyöngy's Markovian projection theorem, the LSV diffusion (76a) reproduces the exact marginal distributions—and therefore every European vanilla option price—of $\sigma_{loc}(S, t)$ under the existence and regularity hypotheses of Markovian projection, when the conditional-variance identity holds:

$$\sigma_{loc}^2(K, t) = \mathbb E^{\mathbb Q}\!\left[L^2(S_t, t)\,\sigma^2(V_t) \;\middle|\; S_t = K\right] = L^2(K, t)\,\mathbb E^{\mathbb Q}\!\left[\sigma^2(V_t) \;\middle|\; S_t = K\right]. \tag{76b}$$

Solving for the leverage surface yields the fundamental non-parametric LSV calibration identity:

$$\boxed{L(K, t) = \frac{\sigma_{loc}(K, t)}{\sqrt{\mathbb E^{\mathbb Q}\!\left[\sigma^2(V_t) \;\middle|\; S_t = K\right]}}.} \tag{76c}$$

**Plain English:** $L(K, t)$ divides the market Dupire local volatility by the conditional root-mean-square stochastic volatility at spot $K$ and time $t$. When the stochastic vol backbone already explains the smile, $L(K,t) \approx 1$; wherever market skew deviates, $L(K,t)$ bends the local diffusion to restore exact vanilla calibration while preserving stochastic vol-of-vol dynamics for barrier survival.

### Three Distinct SLV Architectures in Practice

Exotic FX and equity desks choose among three primary SLV architectures depending on how they model the stochastic driver $V_t$ and whether they enforce vanilla fit via a non-parametric Fokker–Planck surface or a parametric curve:

| Architecture | Stochastic Driver $V_t$ | Local Component $L(S_t, t)$ | Calibration & Numerical Engine | Primary Desk Trade-Off |
| :--- | :--- | :--- | :--- | :--- |
| **Heston-SLV** *(Lipton / Guyon–Henry-Labordère)* | **CIR square-root variance:** $dv_t = \kappa(\theta - v_t)dt + \xi\sqrt{v_t}\,dW_t^{(2)}$ | Non-parametric Dupire leverage surface $L(S_t, t)$ via (76c) | Forward Fokker–Planck 2D PDE or Particle Monte Carlo [R22] | Exact vanilla surface fit; requires careful wing regularization where conditional particle density is sparse |
| **OU-SLV** *(Stein–Stein / Schöbel–Zhu + Dupire)* | **Gaussian OU volatility** *(HW1F-style SDE)*: $d\sigma_t = \kappa(\theta - \sigma_t)dt + \xi\,dW_t^{(2)}$ | Non-parametric Dupire leverage surface $L(S_t, t)$ via (76c) | Forward Fokker–Planck PDE / Particle MC; Gaussian vol transitions | Analytic Gaussian transition for $\sigma_t$, though $\sigma_t$ can cross zero (requiring $\sigma_t^2$ variance mapping) |
| **Murex Tremor** *(Pascal Tremoureux, 2008)* | **CIR square-root variance** ($v_t$) with an explicit **mixing cursor** $\eta \in [0, 1]$ scaling vol-of-vol $\xi$ | **Parametric capped parabola:** $g(f) = \min(a + bf + cf^2, \text{cap}_f)$ | Fast curve-fitting (Levenberg–Marquardt) to vanilla quotes + 2D PDE / GPU MC | Avoids noisy non-parametric Dupire division; cursor $\eta$ smoothly dials between pure LV ($\eta=0$) and pure SV ($\eta=1$) |

**Reading the table:**

1. **Why Tremor differs from Dupire-over-OU:** Pascal Tremoureux's **Tremor model** (developed at Murex and independently validated by Wystup, 2011) is *not* an Ornstein–Uhlenbeck volatility process over a non-parametric Dupire surface. Rather, it pairs a **Heston/CIR square-root variance process** with a **parametric capped quadratic local-volatility function** $g(f)$ and an explicit **mixing cursor** $\eta \in [0, 1]$. Setting $\eta = 0$ collapses the model to pure local volatility; raising $\eta \to 1$ shifts forward-smile dynamics toward pure stochastic volatility without destabilizing calibration during liquidity crunches. The design motivation is to capture short-dated tail risk and sudden spot–volatility shocks ("tremors" in instantaneous variance) alongside long-dated smile dynamics, so that both short-maturity wings and forward-starting barrier hit probabilities reflect realistic spot–vol feedback. In the broader literature, "Tremor-style" LSV is sometimes used more loosely to describe multi-timescale or regime/jump-modulated volatility shocks layered on a continuous leverage surface; the Murex Tremor specification above is the concrete, parametrically calibrated member of that family.

2. **Non-parametric Particle / Fokker–Planck Calibration (Heston-SLV & OU-SLV):** When using a full non-parametric Dupire leverage surface $L(S_t, t)$ instead of Tremor's parabola, computing $\mathbb E^{\mathbb Q}[\sigma^2(V_t) \mid S_t = K]$ in (76c) is circular because the joint transition density $p(t, S, V)$ depends on $L(S, t)$. Following **Guyon and Henry-Labordère's particle method** [R22]:
   * **Step 1 (Forward Sweep):** Evolve $M$ correlated paths $(S_t^{(m)}, V_t^{(m)})$ from $t_k$ to $t_{k+1}$ using the known leverage slice $L(\cdot, t_k)$ (or advance the 2D forward Kolmogorov PDE).
   * **Step 2 (Conditional Variance Regression):** Estimate $\mathbb E[\sigma^2(V_{t_{k+1}}) \mid S_{t_{k+1}} = K]$ across spot buckets via kernel smoothing or cubic-spline regression, clamping wing ratios where particle density is sparse.
   * **Step 3 (Leverage Update):** Update $L(K, t_{k+1}) = \sigma_{loc}(K, t_{k+1}) / \sqrt{\widehat{\mathbb E}[\sigma^2(V_{t_{k+1}}) \mid S_{t_{k+1}} = K]}$ and advance to the next time slice.
   * **Step 4 (Barrier Pricing & Greeks):** Once $L(S, t)$ (or Tremor's parametric $g(f)$) is calibrated, price continuously monitored barriers either via a **2D absorbing ADI PDE** with absorbing boundary $V(t, H, v) = 0$ or via **Brownian-bridge-corrected SLV Monte Carlo** using local step volatility $\sigma_{\text{eff}, i} = L(S_{t_i}, t_i)\sigma(V_{t_i})$.

3. **The "Pascal SLV" calibration scheme:** The same forward-sweep / conditional-regression / leverage-update loop above is often labelled a **Pascal SLV calibration scheme** when it is combined with the forward Fokker–Planck equation (solved on the joint $(S,V)$ grid via ADI finite differences coupled with non-parametric kernel regression or binning across Monte Carlo particles). The name should *not* be read as a uniquely verified "Pascal method"—it is a descriptive label for the family of forward-Kolmogorov plus conditional-expectation calibration algorithms popularised by Guyon–Henry-Labordère and subsequently implemented in various desk frameworks.

### Why LSV/SLV is Decisive for Barrier Greeks

Under pure Dupire LV, spot moves slide along a static local-vol curve, often predicting the *wrong sign* for barrier Vanna ($\partial_{S_0 \sigma} V$) compared to market risk reversals. Under SLV (whether non-parametric Heston/OU-SLV or Murex Tremor), spot moves simultaneously trigger correlated volatility shocks ($\rho\,dW_t^{(2)}$) *and* traverse the local volatility component, aligning barrier Delta, Vanna, and Volga with traded exotic desks.

**Implementation status note:** These LSV / Tremor / particle-calibration workflows are presented as **architectural and modeling guidance**; they are **not** implemented in the companion `advanced_pricers.py` module (which implements pure 2D lognormal SABR PDE and frozen-volatility MC only).



<!-- BEGIN REBUILT MANUSCRIPT 06 -->
#### First, let us understand what we are doing

SABR uses two noisy engines: one moves the forward, the other changes the strength of its moves. SLV adds a leverage map so vanilla prices can be matched.

**A worked calculation with ordinary numbers.** Set $\nu=0$ and $\beta=1$: volatility stops moving and the forward obeys the lognormal Black model. This is a necessary limiting test of a general-beta solver.

**What can fool us?** A local-volatility fit matches terminal marginals, not the probability of visiting a barrier during the journey.


### General SABR and SLV: the extra state cannot be ignored

Under a compatible forward measure, standard SABR is $dF=\alpha F^\beta dW_1$, $d\alpha=\nu\alpha dW_2$, with $d\langle W_1,W_2\rangle=\rho dt$. Apply multivariate Itô to a smooth continuation value: $d\langle F\rangle=\alpha^2F^{2\beta}dt$, $d\langle\alpha\rangle=\nu^2\alpha^2dt$, and $d\langle F,\alpha\rangle=\rho\nu\alpha^2F^\beta dt$. Therefore

$$\mathcal LV=\tfrac12\alpha^2F^{2\beta}V_{FF}+\rho\nu\alpha^2F^\beta V_{F\alpha}+\tfrac12\nu^2\alpha^2V_{\alpha\alpha}.$$

The mixed term has no extra half because the two symmetric Itô cross terms add. For $\beta\ne1$, the CEV coordinate $Y=F^{1-\beta}/(1-\beta)$ has $dY=\alpha dW_1-\beta\alpha^2F^{\beta-1}dt/2$; the second term is the Itô curvature correction and warns of zero-boundary complications. For SLV $dS=(r-q)Sdt+L(t,S)\sqrt v S\,dW$, Markovian projection targets $L^2(t,s)\mathbb E[v_t\mid S_t=s]=\sigma_{loc}^2(t,s)$ under theorem hypotheses. This is a nonlinear **fixed point** because the conditional expectation depends on $L$. Vanilla marginal matching does not establish barrier-price matching. **Numerical route:** 2D absorbing PDE with cross derivative or carefully refined MC; separately test $\nu=0,\beta=1$ against Black's lognormal barrier and examine zero-boundary behavior.

### General SABR, Dupire and stochastic-local volatility


## Reader contract and assumptions

Every displayed equation below has an everyday-language explanation and a mathematical decoder. The derivation paragraphs give intermediate reasoning, but some deep theorem proofs and specialized production implementations remain outstanding. Symbols are locally defined, not silently imported from other chapters.

The key distinction throughout is between an exact model identity, an approximation requiring convergence analysis, a market convention, and an empirical calibration claim. These must never be confused.

## Core derivations

### 1. General-beta SABR

$$dF_t=\alpha_t F_t^\beta dW_t^1,\quad d\alpha_t=\nu\alpha_t dW_t^2,\quad d\langle W^1,W^2\rangle_t=\rho dt \tag{DEV-06-01}$$

**Everyday explanation:** The forward moves randomly, and the strength of its randomness also moves. Correlation links the two shocks.

**Math decoder:** F is forward, α volatility level, β backbone exponent, ν vol-of-vol, ρ correlation.

**Derivation, with the intermediate logic exposed:** Apply Itô to V(F,α): dF²=α²F^{2β}dt, dα²=ν²α²dt, dF dα=ρνα²F^βdt. The generator follows.


### 2. SABR backward generator

$$\mathcal LV=\tfrac12\alpha^2F^{2\beta}V_{FF}+\rho\nu\alpha^2F^\beta V_{F\alpha}+\tfrac12\nu^2\alpha^2V_{\alpha\alpha} \tag{DEV-06-02}$$

**Everyday explanation:** The option has curvature in forward and volatility, plus a mixed effect when both move together.

**Math decoder:** V_FF and V_αα are second derivatives, V_Fα is mixed derivative.

**Derivation, with the intermediate logic exposed:** Use the multivariate Itô formula and combine two symmetric cross terms into the single coefficient ρνα²F^β.


### 3. CEV coordinate transform

$$d\left(\frac{F^{1-\beta}}{1-\beta}\right)=\alpha dW^1-\tfrac12\beta\alpha^2F^{\beta-1}dt \tag{DEV-06-03}$$

**Everyday explanation:** Stretch the price ruler so the random step has constant coefficient α; the curvature of that ruler creates an Itô correction.

**Math decoder:** β≠1, F>0; at β=1 use log F.

**Derivation, with the intermediate logic exposed:** Differentiate Y(F)=F^{1-β}/(1-β): Y_F=F^{-β}, Y_FF=-βF^{-β-1}. Substitute dF and (dF)² in Itô.


### 4. SLV conditional variance identity

$$\sigma_{loc}^2(t,s)=L(t,s)^2\mathbb E[v_t\mid S_t=s] \tag{DEV-06-04}$$

**Everyday explanation:** For paths ending at the same spot, average their hidden variance; the leverage function scales it to the vanilla market.

**Math decoder:** L is leverage, v is stochastic variance, σ_loc is local volatility.

**Derivation, with the intermediate logic exposed:** The instantaneous variance of log spot is L²v. Gyöngy projection equates its conditional expectation with the local variance, under appropriate existence and regularity assumptions.


### 5. Leverage fixed point

$$L(t,s)=\sigma_{loc}(t,s)/\sqrt{\mathbb E[v_t\mid S_t=s]} \tag{DEV-06-05}$$

**Everyday explanation:** The correction is the target volatility divided by the average strength of stochastic volatility at that spot.

**Math decoder:** The conditional expectation depends on L itself, so this is not an explicit calibration formula.

**Derivation, with the intermediate logic exposed:** Rearrange the preceding squared identity, choose positive L, and require a positive conditional variance. Iterate particle or forward-PDE calibration and test convergence; matching vanilla marginals does not imply matching barrier prices.



## Worked example: the SABR coordinate transformation

Set $\beta=1/2$, so $Y=2\sqrt F$. Differentiating yields $Y_F=F^{-1/2}$ and $Y_{FF}=-F^{-3/2}/2$. With $dF=\alpha\sqrt FdW$, Itô gives

$$d(2\sqrt F)=\alpha dW-\frac{\alpha^2}{4\sqrt F}dt.\tag{V2-06-01}$$

**Everyday explanation:** By measuring price on a square-root ruler, we remove the price-dependent size of the random jump. But bending the ruler introduces an extra predictable correction.

**Math decoder:** $F$ is the positive forward; $\alpha$ is the stochastic volatility level; $dW$ is a Brownian shock; the negative drift is the Itô curvature adjustment.

**Derivation:** $dY=Y_FdF+\frac12Y_{FF}(dF)^2=F^{-1/2}(\alpha\sqrt FdW)-\frac14F^{-3/2}(\alpha^2Fdt)$. Simplify to the displayed formula. At $F=0$ the transformed drift coefficient becomes singular for this coordinate: specify the SABR zero-boundary convention before using this coordinate numerically.

**Everyday explanation:** The transformed ruler is helpful away from zero, but it becomes infinitely sensitive near zero. That is a genuine model boundary issue, not a plotting bug.


### The mixed SABR term and the leverage fixed point

#### Step 1: why the next equation follows

$$dF_t\,d\alpha_t=\rho\nu\alpha_t^2F_t^\beta dt \tag{V3-06-01}$$

**Everyday explanation:** The two random shocks overlap when correlated; that overlap creates a mixed derivative in the pricing PDE.

**Math decoder:** F is forward, alpha is volatility, nu vol-of-vol, beta backbone, rho correlation.

**Intermediate mathematical steps:** Multiply diffusion terms alpha F^beta dW1 and nu alpha dW2; use dW1 dW2=rho dt.

#### Step 2: why the next equation follows

$$\mathcal LV=\frac12\alpha^2F^{2\beta}V_{FF}+\rho\nu\alpha^2F^\beta V_{F\alpha}+\frac12\nu^2\alpha^2V_{\alpha\alpha} \tag{V3-06-02}$$

**Everyday explanation:** The generator has curvature in each state and one joint-curvature term.

**Math decoder:** V_FF, V_Falpha, V_alphaalpha are second partial derivatives.

**Intermediate mathematical steps:** Apply multivariate Itô. The cross derivative enters with coefficient one, because the symmetric second-order terms combine.

#### Step 3: why the next equation follows

$$L_{n+1}(t,s)=\frac{\sigma_{loc}(t,s)}{\sqrt{\mathbb E_{L_n}[v_t\mid S_t=s]}} \tag{V3-06-03}$$

**Everyday explanation:** Calibration is iterative: the average hidden variance changes when the leverage function changes.

**Math decoder:** L_n is the current guess, L_{n+1} the next guess; the conditional expectation is under the model using L_n.

**Intermediate mathematical steps:** Start from sigma_loc²=L²E[v|S=s], solve for positive L, and recompute the conditional expectation under each candidate. Convergence is not guaranteed without further assumptions.

**Cross-check and scope:** The identities in this sequence are model-specific. Before pricing a new contract, verify the measure, initial and boundary conditions, existence of the required expectations, and the payoff currency. Where a theorem is invoked, its full hypotheses and proof remain a separate completion requirement.


## Why vanilla smile calibration does not fix barrier prices

**A picture before the algebra.** Two different random journeys can have exactly the same distribution of final destinations while crossing a wall with different frequencies. A smile fit is therefore not a barrier fit.

### Derivation, line by line in words

Let $dS_t=(r-q)S_tdt+L(t,S_t)\sqrt{v_t}S_tdW_t$. Its instantaneous conditional log-variance at $S_t=s$ is $L(t,s)^2\mathbb E[v_t\mid S_t=s]$. Gyöngy-type Markovian projection identifies this with $\sigma_{loc}(t,s)^2$ under the theorem’s assumptions. Solving algebraically yields $L=\sigma_{loc}/\sqrt{\mathbb E[v\mid S=s]}$. The conditional expectation depends on the full joint law produced by $L$; numerical calibration is a fixed point. The equality controls one-time marginals under the projection theorem’s hypotheses, not joint path laws or first-passage events.

**Math decoder and intuition checkpoint.** The model state is the quantity whose future we track. A generator describes the local average change of functions of that state. A transform trades time or space for an algebraic parameter. An absorbing boundary removes paths on their first forbidden crossing. A conditional expectation averages only over paths consistent with stated information. In every case, read the equation together with its domain, probability measure and initial or terminal condition.

**What would invalidate the shortcut?** The formula does not prove existence, uniqueness, stability, or a universal match of all barrier instruments. State the SABR zero boundary and SLV variance boundary separately.

**Self-test for the reader:** (1) identify the state and its units; (2) explain why the payoff depends on the full path; (3) identify the exact boundary or stopping rule; (4) reproduce the derivation on paper; (5) recover a known simpler limit; (6) explain what additional data or theorem would be required for a market calibration.


## A model-reduction check for general SABR

### Step 1. Derive and interpret

$$\lim_{\nu\to0,\,\beta\to1}dF_t=\alpha_0F_t\,dW_t \tag{V5-06-01}$$

**Everyday explanation:** When volatility-of-volatility disappears and the backbone becomes proportional to price, SABR becomes ordinary lognormal forward dynamics.

**Math decoder:** nu is volatility-of-volatility; beta is the backbone exponent; alpha_0 is fixed initial volatility.

**Every intermediate step:** Step 1: d alpha=nu alpha dW2. Step 2: at nu=0, alpha remains alpha_0. Step 3: at beta=1, F^beta=F. Step 4: integrate d log F=-alpha_0²dt/2+alpha_0dW. This is the Black lognormal forward model.

### Step 2. Derive and interpret

$$\log(F_T/F_0)=-\tfrac12\alpha_0^2T+\alpha_0W_T \tag{V5-06-02}$$

**Everyday explanation:** The logarithm of the forward has a normal distribution, giving a strong limit test for any general SABR solver.

**Math decoder:** F_0 and F_T are initial and terminal forwards; W_T is Brownian motion; T is maturity.

**Every intermediate step:** Step 1: apply Itô to log F. Step 2: use (dF/F)²=alpha_0²dt. Step 3: integrate both sides. Step 4: compare simulated terminal log returns against mean -alpha_0²T/2 and variance alpha_0²T.

## Worked application: converting mathematics into a barrier price

1. **Write the contractual event first.** Specify the monitored observable, currency, knock-in/knock-out direction, equality convention, fixing schedule, rebate timing and settlement unit.

2. **Write the state process and measure.** Record drift, diffusion, correlations, jumps, discount factor, numeraire and the state variables needed to remember path history.

3. **Derive the alive domain.** Translate the barrier from the contractual observable to the state coordinates; do not assume it becomes a flat wall.

4. **Apply the exact mathematical object above.** Use a killed semigroup, first-hit transform, PDE with absorption, or a path simulation with continuous-monitoring correction as appropriate.

5. **Integrate the actual payoff.** For a terminal cashflow $g(X_T)$, **only when** the modeled state is Markov, the rate $r$ is deterministic and the killed transition density exists, the general template is:

$$V_0=e^{-rT}\int_D g(y)p^A(T,y\mid x)\,dy. \tag{DEV-06-06}$$

**Everyday explanation:** Add every surviving destination, multiply by the reward there, then discount the total back to today.

**Math decoder:** $V_0$ is today’s price; $r$ is deterministic continuously compounded interest; $D$ is the alive state domain; $p^A$ is the killed transition density; $g(y)$ is terminal payoff. With stochastic discounting or a path-dependent state, this formula must be replaced by the corresponding discounted joint-state expectation.

6. **Cross-check against a simpler model.** Remove one factor, set a correlation to zero, shrink vol-of-vol, or reduce a barrier to a known Brownian reflection case.

7. **Stress difficult parameter corners.** Test near-wall starts, small maturity, large maturity, very narrow corridors, almost singular correlation and boundary degeneracy.

## Independent validation and failure-mode checklist

- **Analytical:** prove boundary values, terminal limits, positivity for nonnegative claims and monotonicity only when contractual payoff ordering justifies it.
- **Numerical:** run at least three grid/step resolutions and compare independent methods, not just two settings of the same implementation.
- **Stochastic:** report confidence intervals, seeds, discretization bias and bridge treatment; simulation is not exact continuous monitoring merely because time steps are small.
- **Calibration:** identify the quote conventions, objective, weights, regularization, data date and whether parameters are identifiable.
- **Implementation:** test zero/negative rates, degenerate volatilities, barrier-at-spot, overflow/underflow and invalid correlation matrices.
- **Model risk:** explain what the chosen model does not imply about path distributions even if all vanilla prices fit.

## Secondary-school recap

A financial barrier is a rule about an entire journey. A formula that describes only the final destination cannot usually tell us whether the journey crossed a forbidden line. The methods in this chapter add the missing path information in different ways. The equations may look intimidating, but each is built from a small set of operations: adding, multiplying, taking a slope, measuring uncertainty and averaging many possible outcomes.

## Selected literature and attribution

- Hagan et al Managing Smile Risk 2002
- Gyongy 1986 DOI 10.1007/BF00699039

### Heston, Bates and rough volatility: path absorption beyond vanilla Fourier

Heston specifies $dS/S=(r-q)dt+\sqrt v\,dW_S$ and $dv=\kappa(\theta-v)dt+\xi\sqrt v\,dW_v$, with correlation $\rho$. Applying Itô to $X=\log S$ gives $dX=(r-q-v/2)dt+\sqrt v\,dW_S$. The generator contains $\rho\xi v\partial_{Xv}$. For a vanilla characteristic function, try $\varphi=e^{iuX+C(\tau,u)+D(\tau,u)v}$; substitution yields

$$D'=\tfrac12\xi^2D^2+(\rho\xi iu-\kappa)D-\tfrac12(u^2+iu),\qquad C'=iu(r-q)+\kappa\theta D.$$

Initial values are $C(0)=D(0)=0$. With $\xi=0$ and $v_0=\theta$, the characteristic exponent reduces to the Gaussian log-return case. **But** an absorbing spot barrier requires $V(t,H,v)=0$ for every variance state, destroying the unrestricted affine shortcut.

Bates adds jumps $S_t=S_{t-}e^J$ at Poisson times of intensity $\lambda$. To maintain risk-neutral carry, subtract $\lambda k_J$ from proportional drift, where $k_J=\mathbb E[e^J-1]$. A jump from above to below the wall knocks out immediately, even without a continuous touch; extend continuation value by zero outside the alive region in the jump integral. Rough volatility uses a memory kernel, often $K(t)=t^{H_r-1/2}/\Gamma(H_r+1/2)$ with $0<H_r<1/2$; variance alone is not generally a finite-dimensional Markov state. A multi-exponential kernel approximation creates a high-dimensional Markovian lift, whose barrier error must be tested. **Numerical routes:** 2D PDE for Heston, PIDE or jump-aware MC for Bates, and lifted-state or path simulation for rough models. None is automatically exact.

### Heston, Bates jumps and rough volatility


## Reader contract and assumptions

Every displayed equation below has an everyday-language explanation and a mathematical decoder. The derivation paragraphs give intermediate reasoning, but some deep theorem proofs and specialized production implementations remain outstanding. Symbols are locally defined, not silently imported from other chapters.

The key distinction throughout is between an exact model identity, an approximation requiring convergence analysis, a market convention, and an empirical calibration claim. These must never be confused.

## Core derivations

### 1. Heston stochastic variance

$$dv_t=\kappa(\theta-v_t)dt+\xi\sqrt{v_t}dW_t^v \tag{DEV-07-01}$$

**Everyday explanation:** Variance is pulled toward a long-run level but receives random kicks whose size depends on current variance.

**Math decoder:** κ is reversion, θ long-run variance, ξ vol-of-vol.

**Derivation, with the intermediate logic exposed:** The drift is positive below θ and negative above. For strictly positive initial variance, the zero boundary is unattainable under the standard CIR Feller condition 2κθ≥ξ². When this condition fails, the numerical boundary treatment must reflect the attainable CIR boundary classification.


### 2. Joint spot-variance generator

$$\mathcal LV=(r-q)SV_S+\kappa(\theta-v)V_v+\tfrac12vS^2V_{SS}+\rho\xi vSV_{Sv}+\tfrac12\xi^2vV_{vv} \tag{DEV-07-02}$$

**Everyday explanation:** The price is affected by spot risk, variance risk and the interaction of the two.

**Math decoder:** S is spot, v variance, ρ correlation, subscripts denote partial derivatives.

**Derivation, with the intermediate logic exposed:** Apply two-dimensional Itô using dS=S[(r-q)dt+sqrt(v)dW^S] and dv above. The cross variation dS dv=ρ ξ v S dt.


### 3. Heston characteristic-function Riccati system

$$D'= \tfrac12\xi^2D^2+(\rho\xi iu-\kappa)D-\tfrac12(u^2+iu) \tag{DEV-07-03}$$

**Everyday explanation:** The Fourier transform of log-price can be calculated by solving a quadratic differential equation instead of the full PDE.

**Math decoder:** D is a complex coefficient, u Fourier frequency, i imaginary unit; prime means maturity derivative.

**Derivation, with the intermediate logic exposed:** Set E[e^{iuX_T}|X_t=x,v_t=v]=exp[iux+C(τ,u)+D(τ,u)v]. Substitute into the backward PDE and equate coefficients of v; C′=iu(r-q)+κθD with zero initial conditions.


### 4. Bates jump compensator

$$\frac{dS_t}{S_{t-}}=(r-q-\lambda k_J)dt+\sqrt{v_t}dW_t+(e^J-1)dN_t \tag{DEV-07-04}$$

**Everyday explanation:** Occasional price teleports are offset by a drift adjustment so the risk-neutral average growth stays correct.

**Math decoder:** N is a Poisson count with rate λ, J is log jump, k_J=E[e^J-1].

**Derivation, with the intermediate logic exposed:** Taking conditional expectation of the jump term gives λk_Jdt; subtract it from the drift. For normal J with mean m and variance δ², k_J=exp(m+δ²/2)-1.


### 5. Rough-Heston Volterra variance

$$v_t=v_0+\int_0^tK(t-s)\kappa(\theta-v_s)ds+\int_0^tK(t-s)\xi\sqrt{v_s}dW_s \tag{DEV-07-05}$$

**Everyday explanation:** Rough volatility remembers past shocks with a sharply weighted memory kernel.

**Math decoder:** K(u)=u^{H-1/2}/Γ(H+1/2), 0<H<1/2; H is roughness, not a barrier.

**Derivation, with the intermediate logic exposed:** Unlike ordinary Heston, variance alone is generally not Markov. Fractional Riccati methods handle vanilla transforms; barriers require path-state augmentation or approximation with controlled error.



## Worked example: Heston Riccati equation at zero volatility-of-volatility

Take $\xi=0$ and $v_0=\theta$. Then $v_t=\theta$ deterministically. The Riccati equation reduces to $D'=-\kappa D-(u^2+iu)/2$ with $D(0)=0$, hence

$$D(\tau,u)=-\frac{u^2+iu}{2\kappa}(1-e^{-\kappa\tau}).\tag{V2-07-01}$$

**Everyday explanation:** When volatility itself stops receiving random shocks, Heston must collapse toward an ordinary deterministic-variance model.

**Math decoder:** $D$ is the Fourier coefficient multiplying variance; $u$ is complex Fourier frequency; $\tau$ is remaining maturity; $\kappa$ is variance reversion speed.

Now $C'=iu(r-q)+\kappa\theta D$. Add $D\theta$ to $C$ and differentiate: $(C+\theta D)'=iu(r-q)-\theta(u^2+iu)/2$. Thus

$$C(\tau,u)+\theta D(\tau,u)=iu(r-q)\tau-\tfrac12\theta(u^2+iu)\tau.\tag{V2-07-02}$$

**Everyday explanation:** All the complicated Heston terms cancel, leaving the familiar Gaussian log-return characteristic exponent.

**Math decoder:** $C$ is the constant affine coefficient; $\theta$ is fixed variance; the right side is exactly the lognormal characteristic exponent over time $\tau$.

This is a powerful implementation test: if the Heston characteristic function fails this limit, its drift, branch selection or Riccati signs are wrong.


### Derive Heston characteristic-function coefficients

#### Step 1: why the next equation follows

$$\log S_T=\log S_t+\int_t^T(r-q-v_u/2)du+\int_t^T\sqrt{v_u}\,dW_u^S \tag{V3-07-01}$$

**Everyday explanation:** Log price accumulates deterministic carry, a variance correction and random shocks.

**Math decoder:** v is stochastic variance; r-q is carry; the stochastic integral sums Brownian shocks.

**Intermediate mathematical steps:** Apply Itô to log S, using (dS/S)^2=v dt.

#### Step 2: why the next equation follows

$$\varphi(u,\tau)=e^{iu\log S_t+C(\tau,u)+D(\tau,u)v_t} \tag{V3-07-02}$$

**Everyday explanation:** An exponential-affine guess converts the two-state PDE into two ordinary equations.

**Math decoder:** u is Fourier frequency, tau remaining maturity, C and D complex functions.

**Intermediate mathematical steps:** Insert the ansatz into the backward PDE and divide by the nonzero exponential. Group terms constant in v and linear in v.

#### Step 3: why the next equation follows

$$C^\prime=iu(r-q)+\kappa\theta D,\quad D^\prime=\tfrac12\xi^2D^2+(\rho\xi iu-\kappa)D-\tfrac12(u^2+iu) \tag{V3-07-03}$$

**Everyday explanation:** The constant coefficient and the variance coefficient must separately balance.

**Math decoder:** kappa is reversion, theta long-run variance, xi vol-of-vol, rho correlation.

**Intermediate mathematical steps:** Differentiate the ansatz: phi_x=iu phi, phi_xx=-u²phi, phi_v=Dphi, phi_vv=D²phi, phi_xv=iuDphi. Match powers of v. Initial conditions C(0)=D(0)=0.

**Cross-check and scope:** The identities in this sequence are model-specific. Before pricing a new contract, verify the measure, initial and boundary conditions, existence of the required expectations, and the payoff currency. Where a theorem is invoked, its full hypotheses and proof remain a separate completion requirement.


## The difference between Heston vanilla transforms and a killed barrier

**A picture before the algebra.** The Fourier transform of the final price is a photograph of the finish line. A barrier needs the whole movie. A beautifully calibrated vanilla characteristic function is not enough.

### Derivation, line by line in words

In Heston, the affine ansatz $\varphi(u,\tau)=\exp[iux+C(\tau,u)+D(\tau,u)v]$ reduces the unrestricted joint generator to Riccati equations. An absorbing spot barrier instead requires a boundary $V(t,H,v)=0$ for every admissible $v$, which destroys the simple exponential-affine spatial ansatz. Under Bates jumps, the generator additionally contains $\lambda\int[V(t,Se^j,v)-V(t,S,v)]\,\nu_J(dj)$ together with a compensated drift. If a jump crosses the wall, the post-jump continuation is killed; the integral must use the killed extension of $V$.

**Math decoder and intuition checkpoint.** The model state is the quantity whose future we track. A generator describes the local average change of functions of that state. A transform trades time or space for an algebraic parameter. An absorbing boundary removes paths on their first forbidden crossing. A conditional expectation averages only over paths consistent with stated information. In every case, read the equation together with its domain, probability measure and initial or terminal condition.

**What would invalidate the shortcut?** Do not price a continuously monitored Heston or Bates barrier by merely inserting its vanilla characteristic function into a Black–Scholes reflection identity.

**Self-test for the reader:** (1) identify the state and its units; (2) explain why the payoff depends on the full path; (3) identify the exact boundary or stopping rule; (4) reproduce the derivation on paper; (5) recover a known simpler limit; (6) explain what additional data or theorem would be required for a market calibration.


## Jump compensation and a barrier overshoot

### Step 1. Derive and interpret

$$k_J=\mathbb E[e^J-1]=e^{m_J+s_J^2/2}-1 \tag{V5-07-01}$$

**Everyday explanation:** The average proportional jump is not the exponential of the average log jump, because exponentiation is curved.

**Math decoder:** J is normally distributed log jump, m_J its mean, s_J² its variance.

**Every intermediate step:** Step 1: write the normal moment-generating function E[e^{uJ}]=exp(um_J+u²s_J²/2). Step 2: set u=1. Step 3: subtract one. Step 4: subtract lambda k_J from risk-neutral spot drift to offset average jumps.

### Step 2. Derive and interpret

$$\tau_H=\inf\{t\ge0:S_t\le H\} \tag{V5-07-02}$$

**Everyday explanation:** A jump can leap across a barrier without landing exactly on it, so the knockout rule must use crossing.

**Math decoder:** tau_H is first crossing time; H is lower barrier; S_t includes jumps.

**Every intermediate step:** Step 1: distinguish continuous hitting from jump crossing. Step 2: if S_{t-}>H but S_t<H, the trade knocks out at t. Step 3: in the jump integral, continuation value after a crossing is zero for a zero-rebate knock-out. Step 4: a rebate requires a separate jump-at-hit cashflow term.

## Worked application: converting mathematics into a barrier price

1. **Write the contractual event first.** Specify the monitored observable, currency, knock-in/knock-out direction, equality convention, fixing schedule, rebate timing and settlement unit.

2. **Write the state process and measure.** Record drift, diffusion, correlations, jumps, discount factor, numeraire and the state variables needed to remember path history.

3. **Derive the alive domain.** Translate the barrier from the contractual observable to the state coordinates; do not assume it becomes a flat wall.

4. **Apply the exact mathematical object above.** Use a killed semigroup, first-hit transform, PDE with absorption, or a path simulation with continuous-monitoring correction as appropriate.

5. **Integrate the actual payoff.** For a terminal cashflow $g(X_T)$, **only when** the modeled state is Markov, the rate $r$ is deterministic and the killed transition density exists, the general template is:

$$V_0=e^{-rT}\int_D g(y)p^A(T,y\mid x)\,dy. \tag{DEV-07-06}$$

**Everyday explanation:** Add every surviving destination, multiply by the reward there, then discount the total back to today.

**Math decoder:** $V_0$ is today’s price; $r$ is deterministic continuously compounded interest; $D$ is the alive state domain; $p^A$ is the killed transition density; $g(y)$ is terminal payoff. With stochastic discounting or a path-dependent state, this formula must be replaced by the corresponding discounted joint-state expectation.

6. **Cross-check against a simpler model.** Remove one factor, set a correlation to zero, shrink vol-of-vol, or reduce a barrier to a known Brownian reflection case.

7. **Stress difficult parameter corners.** Test near-wall starts, small maturity, large maturity, very narrow corridors, almost singular correlation and boundary degeneracy.

## Independent validation and failure-mode checklist

- **Analytical:** prove boundary values, terminal limits, positivity for nonnegative claims and monotonicity only when contractual payoff ordering justifies it.
- **Numerical:** run at least three grid/step resolutions and compare independent methods, not just two settings of the same implementation.
- **Stochastic:** report confidence intervals, seeds, discretization bias and bridge treatment; simulation is not exact continuous monitoring merely because time steps are small.
- **Calibration:** identify the quote conventions, objective, weights, regularization, data date and whether parameters are identifiable.
- **Implementation:** test zero/negative rates, degenerate volatilities, barrier-at-spot, overflow/underflow and invalid correlation matrices.
- **Model risk:** explain what the chosen model does not imply about path distributions even if all vanilla prices fit.

## Secondary-school recap

A financial barrier is a rule about an entire journey. A formula that describes only the final destination cannot usually tell us whether the journey crossed a forbidden line. The methods in this chapter add the missing path information in different ways. The equations may look intimidating, but each is built from a small set of operations: adding, multiplying, taking a slope, measuring uncertainty and averaging many possible outcomes.

## Selected literature and attribution

- Heston 1993 DOI 10.1093/rfs/6.2.327
- Bates 1996 DOI 10.1093/rfs/9.1.69
- El Euch and Rosenbaum 2019 DOI 10.1111/mafi.12173

### Why one vanilla surface is insufficient

Imagine two calibrated models that both assign a 10% chance of finishing below $80 after a year. One generates relatively smooth paths; the other produces sharp falls followed by recoveries. The same final-price probability does **not** imply the same chance of touching $80 at any time. A knock-out pays differently on those paths. In SABR the volatility factor $\alpha_t$ changes the path dynamics; in SLV the leverage surface $L(t,S)$ is calibrated to vanilla marginals. Neither fact removes the need to compute a first-passage event under the **joint** state model.

### A jump can trigger without a touch

Suppose a lower knock-out barrier is $80. At 2:00 pm a share is $83, and at 2:01 pm a market announcement causes a jump to $76. A jump model records a barrier breach even though there was no observed intermediate price of exactly $80. A continuous-path reflection formula cannot represent this event. In a Bates PIDE, the jump integral must assign the contractual post-jump value (zero for a zero-rebate knockout) to jumps landing outside the alive domain.

**Numerical certification boundary.** The two-dimensional SABR PDE demonstration uses a mixed derivative. Central differences can have negative off-diagonal coefficients and therefore do not automatically preserve nonnegative prices. A valid convergence report must include independent refinement in forward, volatility, and time; artificial-domain expansion; at least three correlations; checks of boundary forcing and positivity; and the $
u\to0,\beta=1$ Black barrier limit. Until these tests pass, results are *illustrative*, not independently verified barrier prices.

# 15. Asset classes and product conventions

### 🔍 Chapter Decoder: Jargon, Intuition & Mathematical Anatomy

#### Before the Jargon: Why Does This Idea Exist?

**Meet the idea in everyday life.** An FX rate is a ratio: flipping EUR/USD to USD/EUR turns an upper level into a lower one. An equity can jump down mechanically on its ex-dividend date. A worst-of basket can fail if any member hits its floor. These are not cosmetic details; they change which paths trigger cashflows.

**Build it from what we already know.** Before choosing a model, identify the observed quantity, quote units, settlement date, payout currency and exact fixing schedule. A quanto payoff introduces covariance with the conversion FX rate. For two assets, write the survival event as the intersection of their individual survival events and include their correlation in the joint dynamics.

**How it fits the earlier mathematics, and what changes.** Never change the FX drift without also transforming a foreign-paid payoff. Nor should one multiply individual survival probabilities without independence of the full path events. The legal confirmation defines the product more reliably than its marketing name.


**The Big Picture (Plain-English Summary):**
Real trading desks fail on conventions before math: FX pairs flip upside down, stocks drop on ex-dividend dates, quanto payoffs add FX covariance drift, and multi-asset barriers depend on joint survival. Building on Chapter 14, this chapter adds the next layer of mathematical or practical machinery. The goal is to connect the contractual question to a precise mathematical object without mistaking an approximation for an identity.

#### 1. New Jargon & Mathematical Dictionary
| Jargon / Symbol | Layman Intuition | Mathematical Definition & Role in This Chapter |
| :--- | :--- | :--- |
| **FX Quote Inversion & Spot Lag** | FX inversion reverses the quoted pair and changes barrier direction. Spot lag separates fixing/expiry from settlement and premium dates. | FX inversion reverses the quoted pair and changes barrier direction. Spot lag separates fixing/expiry from settlement and premium dates. |
| **Discrete Cash Dividend Jump** | A discrete cash dividend causes a price jump at ex-dividend time. | A discrete cash dividend causes a price jump at ex-dividend time. |
| **Quanto Drift Adjustment (ρS,X​σS​σX​)** | Quanto covariance changes the drift under the payout-currency measure. | Quanto covariance changes the drift under the payout-currency measure. |
| **Worst-Of Correlation & Cholesky Factorization** | Worst-of survival requires all constituent paths to survive. Cholesky or eigen factors generate valid correlated Brownian shocks. | Worst-of survival requires all constituent paths to survive. Cholesky or eigen factors generate valid correlated Brownian shocks. |

#### 2. Step-by-Step Mathematical Demystification
- **Physical / Probabilistic Intuition:** Real trading desks fail on conventions before math: FX pairs flip upside down, stocks drop on ex-dividend dates, quanto payoffs add FX covariance drift, and multi-asset barriers depend on joint survival.
- **Reading the Core Formula Left-to-Right:** The first line triggers a worst-of knockout as soon as any asset hits its own wall. The bounds constrain joint survival from the individual survival probabilities p_1 and p_2 without assuming independence.
- **The #1 Practitioner & Numerical Trap:** Check FX quote and payoff-currency conversion, ex-dividend jumps, quanto covariance and valid correlation matrices. Do not multiply marginal bridge survival factors for correlated assets.

**Core mathematical anatomy (notation consistent with this chapter):**

$$
\begin{aligned}\tau&=\inf\{t:\exists i,\ S_i(t)\le H_i\},\\\mathbb P(A_1\cap A_2)&\in[\max(0,p_1+p_2-1),\min(p_1,p_2)].\end{aligned}
$$

**Symbol-by-symbol checkpoint:** Read every variable using the definitions in the dictionary above and the chapter below. Check the pricing measure, units, survival event, maturity and boundary conditions before reusing this equation in a different model.


A barrier formula is only as meaningful as its payoff convention. In academic textbooks, $S_t$ is an abstract geometric Brownian motion and "touch" happens the mathematical instant $S_t = H$. On an actual trading desk, **"touch" must specify the observable source, monitoring calendar, quotation direction, corporate-action or dividend adjustments, and settlement timing.** Plugging clean market inputs into the wrong convention produces a technically exact price for the wrong contract.

| Asset Class | Baseline Risk-Neutral Dynamics | Contractual & Market Conventions the Practitioner Must Not Forget |
| :--- | :--- | :--- |
| **Foreign Exchange (FX)** | $dS_t = (r_d - r_f)S_t\,dt + \sigma S_t\,dW_t$ *(DOM/FOR quote)* | Quote direction (DOM/FOR vs. FOR/DOM), domestic vs. foreign numeraire, premium currency, $T+2$ spot-lag settlement, continuous 24h vs. cut-off window monitoring (Tokyo/NY/London), smile pillars ($\text{RR}_{25}, \text{BF}_{25}$) |
| **Equities & Equity Indices** | $dS_t = (r - q)S_t\,dt + \sigma S_t\,dW_t$ | Discrete cash dividends ($S_{t^+} = S_{t^-} - D$), ex-dividend jump knock-outs, exchange official close vs. intraday tape, stock splits/mergers, overnight gap risk, downward skew |
| **Commodities** | $dF(t, T_m) = \sigma F(t, T_m)\,dW_t$ *(futures)* or convenience-yield spot | Futures contract roll schedules, whether barrier references spot index or front-month futures, seasonal vol/convenience yield, physical vs. cash settlement |
| **Interest Rates** | Normal / shifted-lognormal / SABR / HW1F | Negative rates, annuity vs. $T$-forward numeraire, inverse bond-price vs. rate barrier direction, nonlinear swap-rate mapping, RFR compounding lags/lookbacks (Ch. 24) |
| **Credit & Hybrids** | Intensity / hazard-rate $\lambda_t$ or jump-diffusion | Barrier observable (CDS spread, equity price, or rating), credit default stopping time $\tau_{\text{def}}$ before barrier touch, jump overshoot across $H$, recovery conventions |

**Plain English:** Two contracts with identical strike $K = 100$, barrier $H = 80$, and maturity $T = 1$ can have materially different prices depending on whether $H$ is checked on official exchange closes, 24-hour interbank FX feeds, or futures contracts—and whether a cash dividend drops spot mechanically across $H$ on the ex-dividend morning.

---

### 15.1 Three superficially similar products, three different measures

#### 1. Foreign Exchange (FX): Quote Inversion, Spot Lag, and Monitoring Windows
In FX, every exchange rate is a ratio of two currencies: **FOR/DOM** (how many units of domestic/quote currency buy $1$ unit of foreign/base currency, e.g., EUR/USD = $1.10$ means $1\text{ EUR} = 1.10\text{ USD}$).
* **Risk-neutral drift:** Under the domestic (USD) risk-neutral measure, the foreign currency acts like a stock paying a continuous dividend yield equal to the foreign risk-free rate $r_f$, so $dS_t = (r_d - r_f)S_t\,dt + \sigma S_t\,dW_t$.
* **Reciprocal quote symmetry:** Reversing the quote to $Y_t = 1/S_t$ (DOM/FOR) transforms a **down-and-out** barrier $S_t \le H$ into an **up-and-out** barrier $Y_t \ge 1/H$. By Itô's lemma, $dY_t = (r_f - r_d + \sigma^2)Y_t\,dt - \sigma Y_t\,dW_t$ under $\mathbb Q_d$, and changing numeraire to the foreign measure $\mathbb Q_f$ removes the $+\sigma^2$ term to give $dY_t = (r_f - r_d)Y_t\,dt - \sigma Y_t\,dW_t^{\mathbb Q_f}$.
* **Spot-lag & delivery dates:** FX spot settles $T_{\text{spot}}$ business days after trade/expiry (typically $T+2$, or $T+1$ for USD/CAD and USD/TRY). Discounting runs from **premium payment date to payoff settlement date**, whereas volatility time $\sigma\sqrt{T_{\text{exp}}}$ runs from **pricing timestamp to expiry cut-off** (e.g., 10:00 AM New York cut or 3:00 PM Tokyo cut). Confusing $T_{\text{exp}}$ with $T_{\text{settle}}$ introduces subtle forward-drift and discounting errors.
* **Monitoring windows:** Unlike equities, global FX trades continuously from Monday 5:00 AM Sydney time to Friday 5:00 PM New York time. However, many exotic confirmations define **window barriers** (active only during London/NY overlap) or **fixing-only barriers** (checked solely at the 4:00 PM WM/Reuters benchmark).

#### 2. Equities: Discrete Cash Dividends and Ex-Dividend Jumps
Modeling an equity with a continuous dividend yield $q$ smooths cash payouts into a gentle downward drift. In reality, single stocks pay **discrete cash dividends** $D_k$ on known ex-dividend dates $t_k$:
* **Mechanical ex-dividend jump:** At the instant $t_k$ a stock goes ex-dividend, its price drops mechanically by $S_{t_k^+} = S_{t_k^-} - D_k$ (ignoring tax effects). If $S_{t_k^-} > H$ sits just above a lower barrier and $S_{t_k^-} - D_k \le H$, **that predictable dividend drop triggers a knock-out with $100\%$ certainty**, even with zero Brownian volatility!
* **Why continuous reflection fails:** Merton's reflection principle (Chapter 3) assumes continuous sample paths and cannot handle a deterministic jump across $H$. In a PDE or lattice, handle discrete dividends cleanly by solving backward on the cum-dividend grid up to $t_k^+$, and then applying the jump-shift boundary condition at the ex-dividend instant:
  $$V(t_k^-, S) = \mathbf{1}_{\{S - D_k > H\}}\,V(t_k^+, S - D_k).$$
* **Overnight gaps & official tape:** Equity barriers must specify whether knock-out can occur only during primary exchange continuous trading hours (ignoring pre-market/after-hours prints) or only at the official closing auction.

#### 3. Interest Rates: Observable Inversion and Numeraire Selection
As derived in Chapter 12, interest rates lack a unique spot asset: a barrier may reference an overnight compounded RFR (SOFR/ESTR), a forward term rate, a zero-coupon bond price, or a par swap rate. Because bond prices decrease with rates ($P(t,T) = A e^{-B r_t}$), a lower bond barrier maps to an upper short-rate barrier, and pricing requires matching the drift to the payoff's payment numeraire ($\mathbb Q$ vs. $\mathbb Q^T$ vs. swap annuity measure $\mathbb Q^A$).

---

### 15.2 Payoff currency, numeraire shifts, and quanto barriers

In FX and cross-asset structures, the **payoff currency** often differs from the **domestic quote currency** of the underlying pair. Changing the payout currency changes the pricing measure—and therefore alters the risk-neutral drift inside the barrier survival probability:

| Contract Currency Setup | Example (Underlying = EUR/USD) | Pricing Measure & Discount Rate | Risk-Neutral Drift $\mu_{\text{asset}}$ of $S_t$ |
| :--- | :--- | :--- | :--- |
| **Domestic-Paid (Standard)** | EUR/USD call paid in **USD** | Domestic measure $\mathbb Q_d$ (discount at $r_d$) | $r_d - r_f - \frac{1}{2}\sigma_S^2$ |
| **Foreign-Paid (Self-Quanto / Composite)** | EUR/USD call paid in **EUR** | Foreign measure $\mathbb Q_f$ (discount at $r_f$, convert spot via $1/S_0$) | $r_d - r_f + \frac{1}{2}\sigma_S^2$ *(drift shifts by $+\sigma_S^2$!)* |
| **Third-Currency Quanto** | Nikkei 225 (JPY) or EUR/USD paid in **SGD / MYR** | Quanto measure $\mathbb Q_{\text{pay}}$ (discount at $r_{\text{pay}}$) | $r_d - r_f - \rho_{S, X}\sigma_S\sigma_X - \frac{1}{2}\sigma_S^2$ |

**Plain English:**
1. **Foreign-currency payout ($+\sigma_S^2$ drift shift):** If an FX option on EUR/USD pays in EUR instead of USD, every USD of payoff is worth $1/S_T$ EUR at maturity. Changing numeraire from USD to EUR adds $+\sigma_S^2$ to the drift of $S_t$ (so $\mu$ changes from $r_d - r_f - \tfrac{1}{2}\sigma_S^2$ to $r_d - r_f + \tfrac{1}{2}\sigma_S^2$). That drift change alone does **not** price the original domestic-denominated call paid in foreign currency. First convert the actual payoff: a domestic-currency call cashflow $(S_T-K)^+$ becomes $(S_T-K)^+/S_T$ foreign units if converted at the expiry spot. Then value that transformed payoff under the foreign numeraire with foreign discounting and the corresponding drift. A barrier condition on $S$ remains a barrier on $S$, but the terminal payoff integral changes. Merely substituting the new drift into the old domestic-call formula is wrong.
2. **Quanto payout ($-\rho_{S,X}\sigma_S\sigma_X$ drift shift):** When an equity or FX barrier pays in a third currency at a fixed exchange rate (a **quanto barrier**), correlation $\rho_{S,X}$ between the underlying $S_t$ and the FX conversion rate $X_t$ injects a covariance drift adjustment $-\rho_{S,X}\sigma_S\sigma_X$ into $\ln S_t$. Even though the barrier $H$ itself is observed in the native currency, the risk-neutral probability of touching $H$ shifts because the payoff currency numeraire correlates with the underlying path.

### Summary Desk Checklist Before Pricing Any Barrier Ticket

1. **Quote & Units:** Is $S$ quoted DOM/FOR or FOR/DOM? Are $K$ and $H$ in the same units?
2. **Payout & Rebate Currency:** Is the option payoff (and any rebate $R$) paid in domestic, foreign, or a quanto third currency?
3. **Monitoring Schedule:** Continuous 24h, exchange-hours only, window $[T_1, T_2]$, or discrete fixings (requiring BGK shift `(71a)` or discrete PDE slices)?
4. **Dates & Day-Count:** Separate **fixing expiry** $T_{\text{exp}}$ (for $\sigma\sqrt{T}$) from **settlement date** $T_{\text{settle}}$ (for $e^{-rT}$).
5. **Corporate Actions / Dividends:** Are discrete cash dividends modeled explicitly via ex-dividend jumps $S_{t_k^+} = S_{t_k^-} - D_k$ rather than smoothed into a continuous yield $q$?




<!-- BEGIN REBUILT MANUSCRIPT 09 -->
#### First, let us understand what we are doing

A worst-of knockout is a race: if any constituent touches its floor, the whole product may die. Individual survival probabilities do not determine joint survival.

**A worked calculation with ordinary numbers.** If each independent asset has survival chance $0.8$, joint survival is $0.64$. If the two paths are identical, it is $0.8$. This is a large difference without changing either marginal.

**What can fool us?** Correlated Brownian bridge survival cannot generally be obtained by multiplying separate bridge factors.


### Multi-asset correlation barriers: the joint event is the price

For two GBM assets, $dS_i=(r-q_i)S_i dt+\sigma_iS_i dW_i$ with $d\langle W_1,W_2\rangle=\rho dt$. A worst-of lower knockout survives when **both** running minima exceed their respective barriers. The joint backward generator is

$$\mathcal LV=\sum_i(r-q_i)S_iV_{S_i}+\tfrac12\sum_{i,j}\rho_{ij}\sigma_i\sigma_jS_iS_jV_{S_iS_j}.$$

On the domain $S_1>H_1,S_2>H_2$, impose zero value on either absorbing face. The mixed derivative is essential: it encodes shared shocks. If the entire driving paths are independent and each event depends only on its own path, joint survival factors. If the assets and barriers are identical and the paths coincide, joint survival equals one marginal probability, **not its square**. Without independence, the rigorous Fréchet bounds are $\max(0,p_1+p_2-1)\le p_{12}\le\min(p_1,p_2)$.

**Worked check:** if each marginal survival probability is $0.8$, independent joint survival is $0.64$, identical-path survival is $0.8$, and the generic bounds are $0.6\le p_{12}\le0.8$. A two-asset Monte Carlo must reproduce both limiting regimes. Generate correlated normals with $Z_2=\rho Z_1+\sqrt{1-\rho^2}Z'_2$; for $|\rho|=1$ use the degenerate limit directly. Multiplying separate Brownian-bridge survival factors is generally **not exact** at nonzero correlation; use a joint conditional crossing method, refined simulation or 2D killed PDE. Validate payoff currency, normalized worst-of definitions, and correlation-matrix positive semidefiniteness.

### Multi-asset, worst-of and correlation barriers


## Reader contract and assumptions

Every displayed equation below has an everyday-language explanation and a mathematical decoder. The derivation paragraphs give intermediate reasoning, but some deep theorem proofs and specialized production implementations remain outstanding. Symbols are locally defined, not silently imported from other chapters.

The key distinction throughout is between an exact model identity, an approximation requiring convergence analysis, a market convention, and an empirical calibration claim. These must never be confused.

## Core derivations

### 1. Correlated asset dynamics

$$\frac{dS_i}{S_i}=(r-q_i)dt+\sigma_i dW_i,\quad d\langle W_i,W_j\rangle=\rho_{ij}dt \tag{DEV-09-01}$$

**Everyday explanation:** Each asset has its own shocks, but some shocks move together because of common market news.

**Math decoder:** ρ is a positive-semidefinite correlation matrix; i and j index assets.

**Derivation, with the intermediate logic exposed:** Apply Itô to log S_i: d log S_i=(r-q_i-σ_i²/2)dt+σ_i dW_i. Thus Cov(d log S_i,d log S_j)=σ_iσ_jρ_ij dt.


### 2. Joint survival event

$$\{\tau>T\}=\bigcap_{i=1}^n\{\inf_{0\le t\le T}S_i(t)>H_i\} \tag{DEV-09-02}$$

**Everyday explanation:** A worst-of knockout survives only if every asset stays above its own floor.

**Math decoder:** τ is first breach among all assets; H_i is asset-specific barrier; ∩ means all events.

**Derivation, with the intermediate logic exposed:** Define τ=inf{t: exists i with S_i(t)≤H_i}. De Morgan laws show survival equals the intersection of individual survival events.


### 3. Multivariate backward generator

$$\mathcal LV=\sum_i(r-q_i)S_iV_i+\tfrac12\sum_{i,j}\rho_{ij}\sigma_i\sigma_jS_iS_jV_{ij} \tag{DEV-09-03}$$

**Everyday explanation:** Cross derivatives price the effect of two assets moving together.

**Math decoder:** V_i is first derivative in S_i, V_ij is second mixed derivative.

**Derivation, with the intermediate logic exposed:** Use multivariate Itô: dS_i dS_j=ρ_ij σ_iσ_jS_iS_jdt. The double sum and 1/2 account for symmetric pairs.


### 4. Independent and perfectly correlated limits

$$\Pr(\cap_i A_i)=\prod_i\Pr(A_i)\quad\text{only if the path events }A_i\text{ are independent} \tag{DEV-09-04}$$

**Everyday explanation:** Multiplying separate survival probabilities works only for independent paths; identical paths are not two separate risks.

**Math decoder:** A_i denotes survival of asset i; product means multiplication.

**Derivation, with the intermediate logic exposed:** For independent Brownian drivers with deterministic coefficients and no shared stochastic factors, jumps, or common conditioning, path events defined separately for each asset are independent. For two identical assets driven by the same Brownian path, the joint survival is one marginal survival, not its square.


### 5. Correlation matrix factorization

$$R=LL^\top,\qquad dW=L\,dB \tag{DEV-09-05}$$

**Everyday explanation:** Build correlated random shocks by mixing independent shocks through a matrix.

**Math decoder:** R is covariance/correlation matrix, L a Cholesky or eigen factor, B independent Brownian vector.

**Derivation, with the intermediate logic exposed:** Then E[dW dWᵀ]=L E[dB dBᵀ]Lᵀ=LLᵀdt=Rdt. Singular matrices require an eigen-based factorization rather than ordinary Cholesky.



## Worked example: correlation extremes for worst-of survival

Let $A_1$ and $A_2$ be the events that two assets survive their respective barriers. If their paths are independent and each has survival probability $p$, then

$$\Pr(A_1\cap A_2)=p^2.\tag{V2-09-01}$$

**Everyday explanation:** Both independent walkers must avoid their trapdoors, so we multiply their chances.

**Math decoder:** $\cap$ means both events; $p$ is a number between zero and one; independence is an assumption about entire paths, not merely their final returns.

If the assets, starting levels, volatilities and barriers are identical and they share exactly the same Brownian shock, then $A_1=A_2$ and

$$\Pr(A_1\cap A_2)=p,\quad\text{not }p^2.\tag{V2-09-02}$$

**Everyday explanation:** Two copies of the same journey are still just one journey. Counting them as independent would double-count risk.

**Math decoder:** Equality of events means they occur together on every path. This is stronger than merely saying the instantaneous correlation is one when other model inputs differ.

**Numerical check:** With $p=0.8$, independent joint survival is $0.64$, whereas identical-path survival is $0.8$. A two-asset Monte Carlo engine should reproduce both limits.


### Correlation must define a valid stochastic model

#### Step 1: why the next equation follows

$$R=Q\Lambda Q^\top,\qquad \Lambda_{ii}\ge0 \tag{V3-09-01}$$

**Everyday explanation:** A correlation matrix must have nonnegative eigenvalues or it would imply impossible negative variances.

**Math decoder:** R is correlation matrix, Q orthogonal eigenvectors, Lambda eigenvalues.

**Intermediate mathematical steps:** For any vector a, Var(a^T dW)=a^TRa dt. This cannot be negative, so R must be positive semidefinite.

#### Step 2: why the next equation follows

$$dW=Q\Lambda^{1/2}dB \tag{V3-09-02}$$

**Everyday explanation:** Independent Brownian shocks can be mixed into correlated shocks using an eigenvalue square root.

**Math decoder:** B has independent components; Lambda^{1/2} has square roots of eigenvalues.

**Intermediate mathematical steps:** Compute E[dW dW^T]=Q Lambda^{1/2}I Lambda^{1/2}Q^Tdt=Rdt.

#### Step 3: why the next equation follows

$$\Pr(A_1\cap A_2)\in[\max(0,p_1+p_2-1),\min(p_1,p_2)] \tag{V3-09-03}$$

**Everyday explanation:** Even without knowing correlation, the joint survival chance has rigorous upper and lower limits.

**Math decoder:** p_i is marginal survival probability; A_i is survival event; the interval is the Fréchet bound.

**Intermediate mathematical steps:** Use P(A1 union A2)≤1 to get intersection≥p1+p2-1; intersection≤each marginal. This does not determine the actual path dependence.

**Cross-check and scope:** The identities in this sequence are model-specific. Before pricing a new contract, verify the measure, initial and boundary conditions, existence of the required expectations, and the payoff currency. Where a theorem is invoked, its full hypotheses and proof remain a separate completion requirement.


## What correlation does to a worst-of barrier

**A picture before the algebra.** When two walkers share the same storm, their chances of avoiding their individual trapdoors are linked. Their final correlation is not a complete description of how often either touched a wall.

### Derivation, line by line in words

For two GBM log-prices, $dX_i=\mu_i dt+\sigma_i dW_i$ with $d\langle W_1,W_2\rangle=\rho dt$. The backward generator includes $\rho\sigma_1\sigma_2\partial_{x_1x_2}$. The alive domain is $x_1>0,x_2>0$, with absorbing conditions on both axes. For independent drivers and separable survival events, joint survival factors. For identical assets with identical shocks and walls, it equals the single-asset survival. For general correlation, solve the joint killed problem or simulate correlated bridges with an appropriate conditional joint crossing method.

**Math decoder and intuition checkpoint.** The model state is the quantity whose future we track. A generator describes the local average change of functions of that state. A transform trades time or space for an algebraic parameter. An absorbing boundary removes paths on their first forbidden crossing. A conditional expectation averages only over paths consistent with stated information. In every case, read the equation together with its domain, probability measure and initial or terminal condition.

**What would invalidate the shortcut?** Multiplying marginal Brownian-bridge survival factors is not exact for correlated paths. A correlation matrix must be symmetric positive semidefinite with diagonal entries equal to one; an arbitrary symmetric matrix of pairwise-looking correlations may be invalid.

**Self-test for the reader:** (1) identify the state and its units; (2) explain why the payoff depends on the full path; (3) identify the exact boundary or stopping rule; (4) reproduce the derivation on paper; (5) recover a known simpler limit; (6) explain what additional data or theorem would be required for a market calibration.


## A rigorous probability bound before simulating correlation

### Step 1. Derive and interpret

$$\max(0,p_1+p_2-1)\le\Pr(A_1\cap A_2)\le\min(p_1,p_2) \tag{V5-09-01}$$

**Everyday explanation:** Even without knowing correlation, joint survival cannot exceed the smaller individual survival probability.

**Math decoder:** p_i=P(A_i) are marginal survival probabilities; cap means both events.

**Every intermediate step:** Step 1: A1 cap A2 is a subset of each event, giving the upper bound. Step 2: P(A1 union A2)=p1+p2-P(intersection)≤1. Step 3: rearrange for lower bound. Step 4: probabilities cannot be negative.

### Step 2. Derive and interpret

$$\Pr(A_1\cap A_2)=p_1p_2\quad\text{if the full path events are independent} \tag{V5-09-02}$$

**Everyday explanation:** Independent journeys permit multiplying survival chances, but zero terminal-return correlation alone is not a universal independence guarantee.

**Math decoder:** p_i are survival probabilities; independence concerns sigma-fields generated by entire paths.

**Every intermediate step:** Step 1: write the joint event as an intersection. Step 2: apply the definition of independence. Step 3: for correlated stochastic-volatility or common-jump models, zero instantaneous Brownian correlation may still leave shared path dependence.

## Worked application: converting mathematics into a barrier price

1. **Write the contractual event first.** Specify the monitored observable, currency, knock-in/knock-out direction, equality convention, fixing schedule, rebate timing and settlement unit.

2. **Write the state process and measure.** Record drift, diffusion, correlations, jumps, discount factor, numeraire and the state variables needed to remember path history.

3. **Derive the alive domain.** Translate the barrier from the contractual observable to the state coordinates; do not assume it becomes a flat wall.

4. **Apply the exact mathematical object above.** Use a killed semigroup, first-hit transform, PDE with absorption, or a path simulation with continuous-monitoring correction as appropriate.

5. **Integrate the actual payoff.** For a terminal cashflow $g(X_T)$, **only when** the modeled state is Markov, the rate $r$ is deterministic and the killed transition density exists, the general template is:

$$V_0=e^{-rT}\int_D g(y)p^A(T,y\mid x)\,dy. \tag{DEV-09-06}$$

**Everyday explanation:** Add every surviving destination, multiply by the reward there, then discount the total back to today.

**Math decoder:** $V_0$ is today’s price; $r$ is deterministic continuously compounded interest; $D$ is the alive state domain; $p^A$ is the killed transition density; $g(y)$ is terminal payoff. With stochastic discounting or a path-dependent state, this formula must be replaced by the corresponding discounted joint-state expectation.

6. **Cross-check against a simpler model.** Remove one factor, set a correlation to zero, shrink vol-of-vol, or reduce a barrier to a known Brownian reflection case.

7. **Stress difficult parameter corners.** Test near-wall starts, small maturity, large maturity, very narrow corridors, almost singular correlation and boundary degeneracy.

## Independent validation and failure-mode checklist

- **Analytical:** prove boundary values, terminal limits, positivity for nonnegative claims and monotonicity only when contractual payoff ordering justifies it.
- **Numerical:** run at least three grid/step resolutions and compare independent methods, not just two settings of the same implementation.
- **Stochastic:** report confidence intervals, seeds, discretization bias and bridge treatment; simulation is not exact continuous monitoring merely because time steps are small.
- **Calibration:** identify the quote conventions, objective, weights, regularization, data date and whether parameters are identifiable.
- **Implementation:** test zero/negative rates, degenerate volatilities, barrier-at-spot, overflow/underflow and invalid correlation matrices.
- **Model risk:** explain what the chosen model does not imply about path distributions even if all vanilla prices fit.

## Secondary-school recap

A financial barrier is a rule about an entire journey. A formula that describes only the final destination cannot usually tell us whether the journey crossed a forbidden line. The methods in this chapter add the missing path information in different ways. The equations may look intimidating, but each is built from a small set of operations: adding, multiplying, taking a slope, measuring uncertainty and averaging many possible outcomes.

## Selected literature and attribution

- Glasserman 2004 Monte Carlo Methods in Financial Engineering

### A joint-survival calculation with numbers

Two shares each have a 70% probability of avoiding their individual barriers. If their **entire paths** are independent, the probability both survive is $0.7\times0.7=0.49$. If they are identical paths with identical barriers, it is 0.70, not 0.49. With only the two marginal probabilities known, the joint survival can lie anywhere from $\max(0,0.7+0.7-1)=0.40$ to $0.70$. Correlation and joint path modeling determine where the actual contract falls within those bounds.

# 16. Numerical methods: trees, Monte Carlo, finite differences, quadrature, FFT and cubature

### 🔍 Chapter Decoder: Jargon, Intuition & Mathematical Anatomy

#### Before the Jargon: Why Does This Idea Exist?

**Meet the idea in everyday life.** A tree adds a few branches, quadrature adds carefully weighted destinations, Monte Carlo samples journeys, a PDE moves values backward through a grid, and FFT accelerates particular sums. None changes the underlying financial question.

**Build it from what we already know.** Begin with the stopped discounted expectation and the complete cashflow calendar. Determine whether the state must include volatility, rates, coupon memory or an occupation clock. Only then choose a solver: use bridges for hidden crossings under valid assumptions, PDEs for backward propagation, quadrature for known kernels, and event logic for contractual decisions.

**How it fits the earlier mathematics, and what changes.** A hybrid method is only as correct as the handoff between its components. A continuously monitored knockout, a Bermudan exercise right and an automatic autocall have different event rules; a fast convolution does not silently enforce them.


**The Big Picture (Plain-English Summary):**
Every numerical pricer is just a different way of approximating the same stopped discounted expectation; hybrid engines split a complex contract into sub-intervals solved by the fastest tool per leg. Building on Chapter 15, this chapter adds the next layer of mathematical or practical machinery. The goal is to connect the contractual question to a precise mathematical object without mistaking an approximation for an identity.

#### 1. New Jargon & Mathematical Dictionary
| Jargon / Symbol | Layman Intuition | Mathematical Definition & Role in This Chapter |
| :--- | :--- | :--- |
| **Finite-Difference Stencil (Crank–Nicolson / Rannacher)** | Finite-difference stencils approximate spatial derivatives | Finite-difference stencils approximate spatial derivatives; Crank–Nicolson and Rannacher control time stepping and payoff-kink oscillations. |
| **Cubature & Sparse Grids** | Cubature and sparse grids integrate multiple dimensions using selected nodes. | Cubature and sparse grids integrate multiple dimensions using selected nodes. |
| **Quasi-Monte Carlo (Sobol)** | Quasi-Monte Carlo uses low-discrepancy points rather than ordinary independent draws. | Quasi-Monte Carlo uses low-discrepancy points rather than ordinary independent draws. |
| **Event-Engine Cashflow Graph** | An event engine orders coupon, knockout, exercise, rebate and settlement cashflows. | An event engine orders coupon, knockout, exercise, rebate and settlement cashflows. |

#### 2. Step-by-Step Mathematical Demystification
- **Physical / Probabilistic Intuition:** Every numerical pricer is just a different way of approximating the same stopped discounted expectation; hybrid engines split a complex contract into sub-intervals solved by the fastest tool per leg.
- **Reading the Core Formula Left-to-Right:** The expectation prices the discounted payoff only on surviving paths. The PDE is another representation of that same value, with generator L and zero boundary on the killed domain D.
- **The #1 Practitioner & Numerical Trap:** An FFT is not a first-passage solver merely because it is fast. Align cashflow event order, model state, monitoring convention and boundary treatment across every hybrid component.

**Core mathematical anatomy (notation consistent with this chapter):**

$$
\begin{aligned}V(t,x)&=\mathbb E_{t,x}^{\mathbb Q}\!\left[e^{-\int_t^T r_sds}\,g(X_T)\mathbf1_{\{\tau>T\}}\right],\\\partial_tV+\mathcal LV-rV&=0,\quad V|_{\partial D}=0.\end{aligned}
$$

**Symbol-by-symbol checkpoint:** Read every variable using the definitions in the dictionary above and the chapter below. Check the pricing measure, units, survival event, maturity and boundary conditions before reusing this equation in a different model.


A pricing method is not defined by its fashionable acronym. It is defined by **what quantity it approximates**, **how it treats the contractual barrier between observations**, and **which errors remain**. The same payoff can be computed by six very different routes. Let us derive them from one common equation rather than recite a shopping list.

### 16.1 The common starting point: the stopped discounted expectation

For a down-and-out claim, under a constant-rate risk-neutral diffusion, write

$$V(t,x)=\mathbb E_{t,x}^{\mathbb Q}\!\left[e^{-r(T-t)}g(X_T)\mathbf1_{\{\tau_H>T\}}\right].$$

Here $X$ is the full Markov state (spot alone only in a one-factor model), $g$ is the terminal payoff, and $\tau_H$ is the first qualifying barrier hit. The indicator excludes *all* hit-and-recover paths. If rates are random, replace the simple exponential by $\exp(-\int_t^T r_u du)$ inside the expectation. If the contract remembers coupon history, occupation time, or knock-in state, enlarge $X$ accordingly.

**Six algorithms, one question:** A tree replaces the conditional expectation with a small number of branches. Monte Carlo samples complete random journeys. Finite differences solve the backward PDE for the same expectation. Quadrature integrates against a transition density. FFT accelerates particular convolutions. Cubature handles multiple integration variables. None is automatically correct if its boundary monitoring is wrong.

### 16.2 Binomial and trinomial trees: derive backward induction

Take a step $\Delta t$, up multiplier $u=e^{\sigma\sqrt{\Delta t}}$, down multiplier $d=e^{-\sigma\sqrt{\Delta t}}$, and risk-free growth $R=e^{(r-q)\Delta t}$. To reproduce the forward expectation of the underlying, solve $pu+(1-p)d=R$:

$$p=\frac{R-d}{u-d},\qquad 0\le p\le1.$$

**Why this works:** $p$ is a no-arbitrage *pricing weight*, not the probability a trader believes the stock will rise. At the final nodes put $V_N(S)=g(S)$ if the barrier has not been triggered. Work backwards:

$$V_n(S)=e^{-r\Delta t}\left[p\,b_u(S)V_{n+1}(Su)+(1-p)b_d(S)V_{n+1}(Sd)\right].$$

For a **discretely observed** knockout, $b_u,b_d$ are endpoint survival indicators at the specified fixing times. For a **continuously observed** Black–Scholes barrier, a hybrid bridge tree can use $b_u=1-\exp[-2\log(S/H)\log(Su/H)/(\sigma^2\Delta t)]$ when both endpoints exceed $H$; similarly for $b_d$. These bridge factors are exact conditional on diffusion endpoints, but the tree's two-point endpoint distribution is still approximate.

**A-level calculation:** Let $S=100$, $u=1.1$, $d=0.9$, $R=1.02$, $K=100$. Then $p=0.6$, terminal call values are $10$ and $0$, and the one-step vanilla price is $6/1.02=5.88235$. If a lower knockout level is $95$ and monitoring is only at the final fixing, the down branch is killed, which does not change this particular call's value. This illustrates why a single convenient example cannot validate barrier treatment: choose a payoff positive in the down branch to see the difference.

A trinomial tree adds a middle branch and matches the first two moments, often helping align a wall or accommodate local volatility. But probability positivity and moment matching must both be checked. At Bermudan exercise dates replace continuation by $\max(E,C)$ for a holder's exercise right; an automatic autocall uses a contractual redemption rule, **not** a maximum.

### 16.3 Monte Carlo: simulate paths, then account for invisible crossings

For constant Black–Scholes parameters the exact terminal step is

$$S_{n+1}=S_n\exp\left[(r-q-\sigma^2/2)\Delta t+\sigma\sqrt{\Delta t}Z_n\right],\quad Z_n\sim N(0,1).$$

Naively checking only the endpoints **overprices a zero-rebate knock-out**: an unobserved path may touch and recover. For a lower barrier with both endpoints above $H$, define $x=\log(S_n/H)$ and $y=\log(S_{n+1}/H)$. The exact Black–Scholes conditional survival probability is

$$w_n=1-\exp\left[-\frac{2xy}{\sigma^2\Delta t}\right].$$

The bridge-weighted estimator is $Y=e^{-rT}g(S_T)\prod_n w_n$, with $Y=0$ when an endpoint is outside the alive region. Given the sampled skeleton, the bridge intervals are conditionally independent under constant-coefficient Brownian dynamics; the product is therefore an exact conditional survival weight. This is a Rao–Blackwell estimator for continuous monitoring in that model. For SABR, Heston, OU rates or jumps, the frozen-coefficient bridge is **only an approximation**.

With $M$ independent simulated payoffs $Y_j$, estimate $\widehat V=M^{-1}\sum_jY_j$ and $\widehat{SE}=\sqrt{\sum_j(Y_j-\widehat V)^2/[M(M-1)]}$. The standard error measures **sampling variability**, not time-step bias, calibration uncertainty or model error. Variance reduction includes antithetics, vanilla control variates, conditional expectations and randomized quasi-Monte Carlo. Longstaff–Schwartz regression estimates Bermudan continuation values, but regression basis and exercise policy introduce additional bias; ordinary forward simulation does not solve optimal stopping by itself.

### 16.4 Finite differences: derive the absorbing backward PDE

For $dS=(r-q)Sdt+\sigma(t,S)S\,dW$, Itô and Feynman–Kac yield, within the alive region,

$$V_t+(r-q)SV_S+\tfrac12\sigma^2(t,S)S^2V_{SS}-rV=0.$$

For a zero-rebate down-and-out option, impose $V(t,H)=0$ and terminal condition $V(T,S)=(S-K)^+$ for $S>H$. With uniform spot spacing $h$, centered differences give $V_S\approx(V_{i+1}-V_{i-1})/(2h)$ and $V_{SS}\approx(V_{i+1}-2V_i+V_{i-1})/h^2$. These make a tridiagonal spatial matrix $A$. Writing time-to-maturity $\tau=T-t$, implicit Euler is

$$(I-\Delta\tau A)\mathbf V^{n+1}=\mathbf V^n.$$

**Why backward?** The known payoff is at $\tau=0$; each solve advances toward larger time-to-maturity, which corresponds to earlier calendar dates. Crank–Nicolson replaces $A$ by a half-implicit average and can improve smooth-solution time accuracy, but a kinked terminal payoff may create oscillations. Rannacher initial implicit steps, nonuniform wall-aligned grids, far-boundary tests, upwinding or positivity-preserving stencils are practical safeguards. In two factors, correlation introduces a mixed derivative and a nine-point stencil or ADI/other splitting; unconditional positivity is not automatic.

For American exercise solve a **linear complementarity problem** $V\ge E$ and $\partial_\tau V-AV\ge0$ with complementary product zero, or apply a consistent projected solver. A Bermudan exercise projection is applied only at contractual dates. A continuous knockout boundary and discrete exercise are different operators.

### 16.5 Quadrature and killed-transition matrices

If the killed density $p^A(t,x,y)$ is known, the pricing equation becomes an ordinary integral:

$$V(t,x)=e^{-r\Delta t}\int_D p^A(\Delta t,x,y)V(t+\Delta t,y)\,dy.$$

Gauss–Legendre is useful on a smooth finite interval, Gauss–Hermite for Gaussian expectations, adaptive Gauss–Kronrod for difficult one-dimensional tails, and product integration for weakly singular Volterra kernels. Split at payoff kinks and at the wall. A cell weight $Q_{ij}=\int_{C_j}p^A(\Delta t,x_i,y)dy$ is a *surviving* transition probability. Its row sum is at most one; missing mass also includes any artificially truncated far-domain tail. The backward recursion is $\mathbf V_n=e^{-r\Delta t}Q_n\mathbf V_{n+1}$, with contract events applied at their proper dates.

For a single continuously monitored Black–Scholes European barrier, use the **full-horizon killed density** directly: no time slicing is needed. For state-dependent volatility, an unrestricted Gaussian cell transition plus an endpoint mask is not an exact killed kernel. The distinction must appear in both code and validation reports.

### 16.6 Fourier, FFT, COS, Laplace and Wiener–Hopf

For translation-invariant free log-price dynamics, $\int k(y-x)f(y)dy$ is a convolution/correlation; FFT evaluates its *discrete grid approximation* in $O(N\log N)$ operations instead of a direct $O(N^2)$ matrix multiply. Padding prevents circular wraparound. A moving-wall mask after each free step still misses between-step hits. A method-of-images **analytic killed kernel** can be integrated by FFT over a finite grid, but its kernel is exact while the FFT quadrature, truncation and interpolation are not.

COS expands a density or payoff in cosine modes on a finite interval; it needs a killed density or boundary formulation for continuous barriers. Laplace inversion converts a killed resolvent back to a time-dependent kernel. Wiener–Hopf supplies extrema information for suitable Lévy processes, often first at an exponential stopping time, followed by fixed-maturity inversion. **A vanilla terminal characteristic function is not a first-passage oracle.**

### 16.7 Cubature, sparse grids, PCA and quasi-Monte Carlo

In $d$ dimensions, tensor Gauss quadrature with $n$ nodes per dimension requires $n^d$ evaluations. For $n=20,d=6$, that is $64,000,000$ evaluations. Sparse grids and PCA can reduce *effective* dimension when the integrand is sufficiently smooth or covariance has dominant factors. Quasi-Monte Carlo replaces random points with low-discrepancy points, often improving convergence for suitable smooth integrands. A discontinuous barrier event can undermine these advantages; conditioning on a bridge or one factor may smooth it. Cubature does not construct an unknown killed joint density.

### 16.8 One benchmark, six methods, and the error budget

Choose $S_0=100,K=100,H=80,r=0.05,q=0,\sigma=0.20,T=1$, continuous lower monitoring and zero rebate. Compare (i) exact image/CDF price, (ii) direct killed-density quadrature, (iii) bridge-weighted MC, (iv) barrier-aligned FD, (v) CRR/LR hybrid trees, and (vi) image-kernel FFT. The first two should agree to numerical tolerance under the same Black–Scholes assumptions; the remaining methods need refinement studies. Do **not** manufacture results for methods not executed.

Record for each engine: contract conventions, price units, reference price, absolute/relative error, spatial and temporal resolutions, far boundaries, random seed and standard error, wall-clock time, Greeks, and any approximation used for continuous monitoring. Compare methods at a **common error tolerance**, not merely a common run time. In this book, the exact reflection and killed-density routes are the baseline, not the prettiest chart.

### 16.9 Choosing a solver in practice

| Contract / state | Preferred starting point | Important alternative | Main trap |
|---|---|---|---|
| Constant-vol, single barrier | Exact reflection / killed quadrature | Bridge MC, FD, image FFT | Terminal mask misses hits |
| Double constant barriers | Image or spectral kernel | FD, bridge MC | Cancellation / narrow corridor |
| Discrete Bermudan barrier | Backward tree, FD or killed matrix | Regression MC | Exercise order and monitoring |
| One-factor local volatility | Absorbing FD | MC with refined bridge approximation | Smile fit does not determine all models' barriers |
| Two-factor SABR/Heston | 2D absorbing PDE | Refined MC, conditional methods | Cross derivative / volatility boundaries |
| Multi-asset worst-of | Correlated MC / QMC | Multi-D PDE, sparse grids | Multiplying marginal survivals |
| Stochastic-rate barrier | Discounted absorbing PDE | Correct-numeraire MC / Volterra | Wrong measure or stochastic discount |
| Parisian or coupon-memory | Augmented-state PDE / MC | Transform or occupation methods | Missing path-memory state |

**Reader challenge:** derive the CRR probability, explain why a bridge can cross despite two safe endpoints, and show that the FD boundary $V(t,H)=0$ removes precisely the same surviving mass as the killed transition matrix. If you can connect these three viewpoints, you understand the numerical heart of barrier pricing.

## 16.9a Choosing integration by the shape of the remaining problem

If the remaining integral is $\int_a^bf(x)dx$ on a finite smooth domain, Gauss–Legendre is a natural choice. If it is a Gaussian expectation, use Gauss–Hermite. If a kernel behaves like $(t-s)^{-1/2}$, use product integration or a change of variables that removes the singularity. If the integrand has a strike kink, split the domain at the strike.

For a generic $d$-dimensional Gaussian expectation, tensor quadrature with $n$ nodes per dimension needs $n^d$ function evaluations. Sparse grids, PCA and conditional integration may reduce the effective dimension, but none eliminates the need to identify the correct **surviving** transition law.

### 16.10 Hybrid numerical methods: the payoff is a program, not just a formula

The most useful mental model is simple: **a derivative is a conditional cashflow program**. It reads the market state, checks contract rules, changes its internal state when events occur, and produces cashflows at specified times. A pricing engine computes the discounted expectation of those cashflows under a specified pricing measure. A barrier is one particular event rule, not the whole contract.

#### 16.10.1 Start with the complete cashflow, including rebates

For a lower knock-out call with an immediate rebate $R(\tau_H,X_{\tau_H},Z_{\tau_H})$ at first hit and terminal payoff $g(S_T,Z_T)$ if it survives, the general pricing statement is

$$V_0=\mathbb E^{\mathbb Q}\!\left[D(0,T)g(S_T,Z_T)\mathbf1_{\{\tau_H>T\}}+D(0,\tau_H)R(\tau_H,X_{\tau_H},Z_{\tau_H})\mathbf1_{\{\tau_H\le T\}}\right],$$

where $D(0,t)=\exp[-\int_0^t r_u\,du]$ in a money-market-numeraire setup. **Everyday explanation:** there are two mutually exclusive outcomes. If the option survives, it pays the terminal reward. If the wall is hit, it instead pays the rebate at the contractual time. Average each properly discounted outcome. **Math decoder:** $S$ is spot, $Z$ is any additional state such as coupon memory, $X$ is the monitored observable, $\tau_H$ is first qualifying hit, $R$ is a rebate function, and $\mathbf1$ is an on/off switch. The rebate may be a fixed number, a function of spot and time, or a lookup from an approved contract table. If the rebate is payable at expiry, use $D(0,T)$ for the rebate, not $D(0,\tau_H)$.

**Crucial nuance:** $S_T-K$ by itself is a *forward-style linear payoff*, whereas a call uses $(S_T-K)^+=\max(S_T-K,0)$. The contract may specify either, along with digital, capped, leveraged or path-dependent payments. We must code the actual payoff, not silently assume every instrument is a vanilla call.

A multi-event contract is better represented as a cashflow sum:

$$V_0=\mathbb E^{\mathbb Q}\!\left[\sum_{j=1}^{N}D(0,t_j)C_j(X_{[0,t_j]},Z_{t_j};\Theta)\right].$$

**Everyday explanation:** every coupon, rebate, redemption or settlement becomes one row of a cashflow ledger. Its amount depends on the market journey and the contract's memory. **Math decoder:** $t_j$ is a payment time, $C_j$ the cashflow rule, $X_{[0,t_j]}$ the path observed so far, $Z$ the contract state, and $\Theta$ the validated termsheet parameters. Some payments occur at random stopping times rather than fixed $t_j$; the sum must then use the actual event times and their discount factors.

#### 16.10.2 Why a spreadsheet once worked, and why code matters

A spreadsheet can hold observation dates, barriers, strikes, payoff tiers, coupon-memory flags, rebate schedules and discount factors. It is excellent for inspecting a small contract and reconciling a hand calculation. But as the state space grows, hidden cell dependencies, accidental overwrites, slow nested recalculation and weak automated testing can make a workbook difficult to audit. A modern workflow should separate **contract data** from **pricing logic** and **numerical engine**.

A practical design is: (1) ingest a CSV/Parquet/JSON or controlled workbook termsheet; (2) validate units, dates, currencies and schema; (3) compile contractual rules into a deterministic event/state machine; (4) supply market curves and calibrated model parameters; (5) choose a numerical engine; (6) generate a traceable cashflow ledger and price; (7) independently reconcile benchmarks and Greeks. A table is input data, not an excuse to skip economic meaning.

| Input table field | Example | Validation |
|---|---|---|
| Observation date | 2027-03-15 | Valid business date and schedule ordering |
| Monitored asset | FX spot or equity index | Quote direction, source and fixing convention |
| Barrier | 80% of initial level | Absolute versus relative level and inclusive touch |
| Rebate tier | 0, 5, 10 by observation band | Currency, cap, interpolation versus step lookup |
| Coupon memory | Yes | Missed coupon carry-forward and reset chronology |
| Early redemption | 100% principal if condition met | Event ordering versus coupon and barrier |
| Payment lag | 5 business days | Calendar, currency and discount date |

#### 16.10.3 A small event-engine example

Suppose a contract pays a $10 coupon if a fixing is at least 90, terminates with a $5 rebate if it first crosses 80, and otherwise pays $(S_T-100)^+$ at maturity. If it crosses 80 halfway through its life, the terminal call is not paid even if it later recovers to 120. The rebate is paid at the specified rebate date. If the contract says the $5 is instead payable at expiry, the price changes solely through payment timing. If a table says the rebate is $5 for hits before month six and $8 afterward, the table must be evaluated at the **first-hit time**, not at the terminal price.

A clean reference implementation separates contract rules from the solver:

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class Terms:
    strike: float
    barrier: float
    rebate_early: float
    rebate_late: float
    tier_cutoff: float

def rebate_at_hit(hit_time: float, terms: Terms) -> float:
    return terms.rebate_early if hit_time < terms.tier_cutoff else terms.rebate_late

def terminal_cashflow(spot: float, knocked_out: bool, terms: Terms) -> float:
    return 0.0 if knocked_out else max(spot - terms.strike, 0.0)
```

**What this code does not do:** it does not simulate first hits, discount cashflows, interpolate a market curve, price the option or validate a complete termsheet. It is deliberately only a testable payoff component. The numerical solver supplies first-hit events and surviving terminal states; a cashflow engine supplies payment dates and currencies; a valuation layer discounts and averages. This separation prevents a complicated product from becoming an untestable thousand-line pricing function.

#### 16.10.4 Hybrid algorithms: use the best method for each subproblem

A **hybrid method** deliberately combines two or more techniques rather than forcing one algorithm to do everything. For example:

1. **Tree + Brownian bridge:** the tree approximates endpoint states; the exact constant-volatility bridge conditions on each pair of endpoints to account for continuous barrier crossing. Still test tree convergence.
2. **PDE + quadrature:** a finite-difference solver propagates a continuation surface backward between event dates; quadrature evaluates an analytic conditional distribution or integrates cashflows at selected dates.
3. **Monte Carlo + conditional expectation:** simulate difficult stochastic factors while analytically integrating a conditional Gaussian factor or bridge survival. This reduces dimension and sampling variance but requires the conditional law to be correct.
4. **Fourier/FFT + killed operator:** use FFT for fast free-space convolution, then impose an absorbing kernel or rigorously controlled boundary treatment; endpoint masks alone introduce monitoring bias.
5. **Sparse grid + PCA + QMC:** reduce effective dimension of a multi-asset integral, then use low-discrepancy integration; discontinuous barrier indicators may require conditional smoothing.
6. **Regression MC + exercise state machine:** estimate Bermudan continuation, compare with exercise value at allowed dates, and enforce barrier/coupon events in contractual order. Regression error and policy bias remain.
7. **Adjoint/automatic differentiation + PDE/MC:** compute Greeks from the same numerical engine while testing derivative stability near barriers, payoff kinks and event dates.
8. **Analytic baseline + numerical correction:** use an exact Black–Scholes barrier as a control variate or perturbative reference for a more complex model. A small model correction is not guaranteed merely because the baseline is accurate.

**A-level picture:** a carpenter uses a ruler, saw and drill, not one enormous multi-purpose hammer. The quant uses a tree for decisions, a bridge for hidden crossings, a PDE for smooth backward propagation, and Monte Carlo for complicated path histories. The pieces must agree on the same payoff, probability measure, monitoring and cashflow timing.

#### 16.10.5 Software architecture: Python, C++ and Rust without language tribalism

**Python** is excellent for research, calibration, numerical experimentation, data validation and orchestration, with mature array and scientific libraries. **C++** is appropriate when latency, memory control, deterministic resource use and integration with existing trading infrastructure matter. **Rust** offers strong memory-safety guarantees and can be valuable for reliable services and performant engines, subject to ecosystem and integration constraints. **Excel** remains useful for transparent small examples, desk input sheets, scenario review and independent reconciliation. The correct language depends on latency targets, auditability, library maturity, team expertise, operational controls and deployment restrictions.

High-frequency execution, algorithmic trading and complex derivative valuation are related but **not the same workload**. A microsecond execution engine may be C++ or Rust, while overnight calibration and risk runs may be better served by vectorized Python calling compiled libraries. A single pricing library can expose consistent typed inputs and outputs to Python, native services and a spreadsheet interface. Never optimize away reproducibility, model controls or independent validation in the name of speed.

#### 16.10.6 What every hybrid pricing engine must prove

- **Contract fidelity:** payment dates, event priority, observation rules, state memory, currency and rebate lookup match the executed confirmation.
- **Mathematical fidelity:** the numerical method represents the correct stopped discounted expectation under the specified measure and model.
- **Convergence:** refine each independent approximation (time, space, truncation, regression, paths, factor lift) and report a meaningful error budget.
- **Cross-engine agreement:** compare against reflection, analytic rebates, killed quadrature or a second independent solver in regimes where those benchmarks apply.
- **Software integrity:** deterministic test fixtures, schema validation, versioned market inputs, logged seeds, immutable contract terms and explainable cashflow ledgers.
- **Performance:** compare wall-clock time **at the same validated accuracy**, distinguishing pricing throughput from trading-execution latency.

**Final lesson:** the magic spell is not an equation in isolation. It is a verified chain: **contract table → event logic → stochastic model → surviving cashflows → discounting → numerical expectation → independent checks**. Every broken link can produce a very convincing wrong number.

### 16.11 Fourier is an accelerator, not a first-passage oracle

A known unrestricted characteristic function determines terminal distributions but not generally the joint law of terminal state and running extrema. A barrier requires a killed kernel, a boundary-value solution or a factorization that incorporates extrema. FFT can accelerate convolution in a translation-invariant free propagator; for moving barriers, the boundary mask breaks global translation invariance of the full killed operator. See Chapter 23 and Appendix I for a concrete time-sliced FFT scheme and its measured monitoring bias.

## 16.12 Worked example: the rebate is a cashflow, not a boundary label

Consider a one-year down-and-out call with $S_0=100$, $K=100$, $H=80$, constant $r=0.05$, and a rebate of 5 payable at first touch. Under the risk-neutral model its value is

$$V_0=\mathbb E^{\mathbb Q}\left[e^{-rT}(S_T-K)^+\mathbf 1_{\{\tau_H>T\}}+5e^{-r\tau_H}\mathbf 1_{\{\tau_H\le T\}}\right].$$

**Plain English.** A path that survives contributes the discounted call payoff. A path that touches the barrier contributes the discounted rebate instead. No path contributes both. Linear expectation allows the survival and first-passage components to be calculated separately, then added. A rebate payable at expiry would instead contribute $5e^{-rT}\mathbb Q(\tau_H\le T)$.

**Symbol decoder.** $S_T$ is expiry spot, $K$ the strike, $H$ the lower barrier, $\tau_H$ the first hitting time, $T$ expiry, $r$ the continuously compounded rate and $\mathbf1$ an indicator. For a tiered rebate schedule $R(t)$, replace 5 by $R(\tau_H)$ in the first-touch component. Check monitoring convention, cashflow currency, settlement date and discounting before comparing solvers.

# 17. Validation: make the mathematics earn its keep

### 🔍 Chapter Decoder: Jargon, Intuition & Mathematical Anatomy

#### Before the Jargon: Why Does This Idea Exist?

**Meet the idea in everyday life.** A numerical result can have ten stable decimal places while solving the wrong problem. Think of validation as testing a bridge: first check the design, then the materials, then stress it in conditions that expose weaknesses.

**Build it from what we already know.** Check boundary values, nonnegativity, knock-in/out parity for matching zero-rebate contracts, remote-barrier limits, and the Black limit of stochastic-volatility models. Compare independent implementations. Refine space, time, domains and sample size separately, and report what each test actually establishes.

**How it fits the earlier mathematics, and what changes.** Do not hide a failed test by clipping a negative probability. Sampling error, discretization bias and model error are different quantities. A claim of production readiness needs much more than a passing notebook cell.


**The Big Picture (Plain-English Summary):**
Never trust a fancy solver until it passes trivial limits (zero vol-of-vol, wide barriers, in-out parity) and converges at its theoretical mathematical rate. Building on Chapter 16, this chapter adds the next layer of mathematical or practical machinery. The goal is to connect the contractual question to a precise mathematical object without mistaking an approximation for an identity.

#### 1. New Jargon & Mathematical Dictionary
| Jargon / Symbol | Layman Intuition | Mathematical Definition & Role in This Chapter |
| :--- | :--- | :--- |
| **Validation Ladder** | A validation ladder tests algebra, limits, independent methods and convergence. | A validation ladder tests algebra, limits, independent methods and convergence. |
| **Black-Limit Regression** | Black-limit regression freezes stochastic volatility to a known constant-volatility model. | Black-limit regression freezes stochastic volatility to a known constant-volatility model. |
| **Parity Identities (KI + KO = Vanilla)** | In-out parity partitions the same terminal payoff by its hit event. | In-out parity partitions the same terminal payoff by its hit event. |
| **Convergence Order (O(Δtp))** | Convergence order describes how error scales with a shrinking numerical step. | Convergence order describes how error scales with a shrinking numerical step. |

#### 2. Step-by-Step Mathematical Demystification
- **Physical / Probabilistic Intuition:** Never trust a fancy solver until it passes trivial limits (zero vol-of-vol, wide barriers, in-out parity) and converges at its theoretical mathematical rate.
- **Reading the Core Formula Left-to-Right:** The first identity partitions matching zero-rebate knock-in and knock-out paths. The next lines estimate an observed error order p as grid spacing h halves, provided an independent reference and asymptotic regime exist.
- **The #1 Practitioner & Numerical Trap:** The ledger suggests a rebate-adjusted parity, but the simple identity applies only to matching zero-rebate contracts; rebates must be included according to their actual cashflows. Two biased solvers agreeing is not certification.

**Core mathematical anatomy (notation consistent with this chapter):**

$$
\begin{aligned}V_{KI}+V_{KO}&=V_{\mathrm{vanilla}},\\E(h)&\approx C h^p,\\p&\approx\frac{\log|E(h)/E(h/2)|}{\log2}.\end{aligned}
$$

**Symbol-by-symbol checkpoint:** Read every variable using the definitions in the dictionary above and the chapter below. Check the pricing measure, units, survival event, maturity and boundary conditions before reusing this equation in a different model.


A disciplined test plan includes:

1. **Boundary:** a knock-out at its barrier is worth zero; a double-barrier killed density vanishes at both walls.
2. **Bounds:** $0\le V_{KO}\le V_{vanilla}$ for nonnegative European payoffs and zero rebates.
3. **Parity:** matching knock-in plus knock-out equals vanilla.
4. **Remote barrier:** as a lower barrier tends to zero, a down-and-out approaches vanilla.
5. **Zero drift:** the weighted image becomes the unweighted mirror.
6. **Independent quadrature:** exact single-barrier CDF formula versus direct killed-density integration.
7. **First passage:** integrate the density and compare with its CDF.
8. **Double images:** increase truncation radius and compare with spectral or quadrature representations.
9. **Brownian bridge:** MC confidence interval should cover the exact benchmark at its stated statistical confidence, not necessarily in every finite run.
10. **Lattices:** test CRR, LR and their bridge variants over several odd step counts, near-barrier placements and strikes.
11. **Local volatility:** constant local vol must converge toward Black–Scholes barrier prices; then grid-refine nonconstant examples.
12. **Hull–White and SABR:** verify measure, discounting, state constraints, calibration and convergence independently. A toy simulator is not a benchmark.

### Corrections to tempting oversimplifications

- A Brownian bridge conditioned on *exact Black–Scholes endpoints* gives an exact monitoring correction. Applied to binomial endpoints it is a **hybrid** approximation.
- LR's improved **vanilla** convergence does not establish second-order **barrier** convergence.
- An image weight can exceed one; it is not a probability.
- The general moving-boundary first-passage Volterra equation can be numerically ill-conditioned.
- A deterministic local-volatility surface calibrated to vanillas does not determine all stochastic-volatility barrier prices.
- SABR's vanilla implied-vol approximation is not a barrier formula.
- An analytic series or semi-analytic integral still needs truncation, conditioning and error control.
- In a double-barrier bridge, upper and lower survival events are dependent.
- An upper or lower barrier defined on a **bond price** can reverse direction when mapped to a short rate.



### 17.1 A validation ladder that catches different mistakes

**Level A: algebra.** Check units, signs, drift conventions and boundary orientation. For example, $\sigma\sqrt T$ is dimensionless for a log-price, while $\eta\sqrt T$ has rate units in HW1F.

**Level B: limiting cases.** Check $H\downarrow0$ for a down barrier, $S_0\downarrow H$ for immediate knock-out, $\nu\downarrow0$ for lognormal SABR approaching Black–Scholes, and $\eta\downarrow0$ for deterministic HW1F rates.

**Level C: independent methods.** Compare reflection against killed-density quadrature, double-image series against spectral expansion, HW1F PDE against refined MC and bond calibration, and SABR PDE against its constant-volatility limit.

**Level D: convergence and uncertainty.** Report at least three grid sizes and two domain truncations. For MC, report sampling standard error **and** time-step bias separately. A 95% confidence interval describes sampling error under the implemented discretization, not uncertainty about model assumptions.

**Level E: implementation integrity.** Execute every notebook cell in a fresh kernel, compile source modules, check figure links, and verify that the documented algorithm is actually the algorithm coded. A passing test suite validates only the cases it tests.

# 18. Bibliography and suggested route through the literature

### 🔍 Chapter Decoder: Jargon, Intuition & Mathematical Anatomy

#### Before the Jargon: Why Does This Idea Exist?

**Meet the idea in everyday life.** A reader needs to know which source first derived an idea, which later paper generalized it, and which source only demonstrated a numerical technique. Otherwise a famous author’s name can make an unrelated claim look authoritative.

**Build it from what we already know.** For every important claim, record the model, measure, boundary, monitoring rule, theorem assumptions and exact source. For example, a vanilla SABR implied-volatility approximation does not prove a continuously monitored SABR barrier price; a vanilla lattice convergence result does not prove barrier convergence.

**How it fits the earlier mathematics, and what changes.** Treat a numerical experiment as evidence for its tested cases, not a universal theorem. Keep unverified editions, pages or bibliographic aliases explicitly identified rather than guessing.


**The Big Picture (Plain-English Summary):**
A curated reading map separating original derivations from secondary summaries so you know which paper introduced each trick and what assumptions it hid. Building on Chapter 17, this chapter adds the next layer of mathematical or practical machinery. The goal is to connect the contractual question to a precise mathematical object without mistaking an approximation for an identity.

#### 1. New Jargon & Mathematical Dictionary
| Jargon / Symbol | Layman Intuition | Mathematical Definition & Role in This Chapter |
| :--- | :--- | :--- |
| **Primary vs. Derivative Literature** | Primary literature states original derivations and assumptions | Primary literature states original derivations and assumptions; derivative literature explains or extends them. |
| **Foundational Papers (Merton, Reiner–Rubinstein, Broadie–Glasserman–Kou, Hagan, Dupire)** | Foundational references identify which results concern reflection, continuity correction, local volatility or SABR. | Foundational references identify which results concern reflection, continuity correction, local volatility or SABR. |

#### 2. Step-by-Step Mathematical Demystification
- **Physical / Probabilistic Intuition:** A curated reading map separating original derivations from secondary summaries so you know which paper introduced each trick and what assumptions it hid.
- **Reading the Core Formula Left-to-Right:** This is an evidence workflow, not a pricing identity: locate the original theorem, record the model and monitoring assumptions, and reproduce a boundary or numerical check before relying on it.
- **The #1 Practitioner & Numerical Trap:** Do not cite a vanilla SABR, COS or lattice paper as if it proved continuous-barrier accuracy. Keep unverified bibliographic metadata explicitly provisional.

**Core mathematical anatomy (notation consistent with this chapter):**

$$
\begin{aligned}\text{Claim}&\longrightarrow\text{assumptions}\\&\longrightarrow\text{primary source}\\&\longrightarrow\text{independent check}.\end{aligned}
$$

**Symbol-by-symbol checkpoint:** Read every variable using the definitions in the dictionary above and the chapter below. Check the pricing measure, units, survival event, maturity and boundary conditions before reusing this equation in a different model.


The references below combine the literature discussed throughout this conversation with primary references checked for this booklet. The links are reading pointers, not claims that every result in this guide is a direct quotation. Some secondary reading entries lack fully verified edition or journal metadata and are marked accordingly.

- **[R1]** Merton, R. C. (1973). *Theory of Rational Option Pricing.* Bell Journal of Economics and Management Science, 4(1), 141–183. Classic contingent-claims and barrier foundations. DOI: https://doi.org/10.2307/3003143
- **[R2]** Reiner, E. and Rubinstein, M. (1991). *Breaking Down the Barriers.* Risk, 4(8), 28–35. Single-barrier formula conventions and decomposition.
- **[R3]** Andersen, L. B. G., Andreasen, J., and Eliezer, D. (2002). *Static replication of barrier options: some general results.* Journal of Computational Finance, 5(4), 1–25. DOI: https://doi.org/10.21314/JCF.2002.082
- **[R4]** Leisen, D. and Reimer, M. (1996). *Binomial Models for Option Valuation: Examining and Improving Convergence.* Applied Mathematical Finance, 3(4), 319–346. https://doi.org/10.1080/13504869600000015
- **[R5]** Itkin, A. and Muravey, D. (2020). *Semi-closed form prices of barrier options in the Hull–White model.* https://arxiv.org/abs/2004.09591
- **[R6]** Dupire, B. (1994). *Pricing with a Smile.* Risk, 7(1), 18–20.
- **[R7]** Hagan, P. S., Kumar, D., Lesniewski, A. S. and Woodward, D. E. (2002). *Managing Smile Risk.* Wilmott, September, 84–108. https://www.deriscope.com/docs/Hagan_2002.pdf
- **[R8]** Broadie, M., Glasserman, P. and Kou, S. (1997). *A Continuity Correction for Discrete Barrier Options.* Mathematical Finance, 7(4), 325–349. https://doi.org/10.1111/1467-9965.00035
- **[R9]** Hull, J. and White, A. (1990). *Pricing Interest-Rate-Derivative Securities.* Review of Financial Studies, 3(4), 573–592. https://doi.org/10.1093/rfs/3.4.573
- **[R10]** Glasserman, P. (2004). *Monte Carlo Methods in Financial Engineering.* Springer. Brownian bridges, conditional Monte Carlo and variance reduction.
- **[R11]** Karatzas, I. and Shreve, S. E. (1991). *Brownian Motion and Stochastic Calculus*, 2nd ed. Springer. Reflection, stopping times and Gaussian processes.
- **[R12]** Gatheral, J. (2006). *The Volatility Surface: A Practitioner's Guide.* Wiley. Local volatility and smile modeling.
- **[R13]** Lipton, A. and Sepp, A. (2022). *Toward an efficient hybrid method for pricing barrier options on assets with stochastic volatility.* https://arxiv.org/abs/2202.07849
- **[R14]** Hambly, B., Mariapragassam, M. and Reisinger, C. (2016). *A forward equation for barrier options under the Brunick–Shreve Markovian projection.* Quantitative Finance, 16(6). DOI: https://doi.org/10.1080/14697688.2015.1099718
- **[R15]** Phelan, C. E. (2018). *Fourier transform methods for the pricing of barrier options and other exotic derivatives.* PhD thesis, University College London. https://discovery.ucl.ac.uk/10056432/
- **[R16]** Aimi, A., Guardasoni, C., Ortiz-Gracia, L. and Sanfelici, S. (2023). *Fast barrier option pricing by the COS BEM method in the Heston model (with Matlab code).* Computational Methods in Applied Mathematics, 23(2), 301–331. DOI: https://doi.org/10.1515/cmam-2022-0088

**Bibliography integrity:** R5 and the later R5/R17 addendum describe the same Itkin–Muravey work. Treat R17 as a historical alias, not a distinct publication. The named Tremor validation is separately documented by Uwe Wystup (2011), *The Tremor Stochastic-Local-Volatility Model: Independent Validation by MathFinance*; the source describes a specific Murex model rather than a generic jump model.

**Reading sequence:** [R11] for stochastic foundations → [R1–R3] for single barriers and static replication → [R10] for bridge MC → [R4] for lattices → [R9,R5] for rates → [R6,R12,R7] for smiles and stochastic volatility → [R13–R16] for numerical frontier methods.

---

### 18.1 How to use the references responsibly

The bibliography is organized by mathematical purpose. Reflection and first passage are grounded in Brownian-motion texts [R11]; classical barrier pricing and replication in [R1–R3]; bridge simulation and discrete-monitoring corrections in [R8,R10]; lattice construction in [R4]; rates Gaussian models and boundary-integral methods in [R5,R9]; local and stochastic volatility in [R6,R7,R12–R14]; and transform approaches in [R15,R16]. Later additions in Chapter 26 [R18–R21] cover modern rates conventions and market models.

A paper that prices vanilla options does **not** automatically justify a barrier formula under the same model. In particular, Hagan's SABR smile approximation is not a first-passage solution, and LR's vanilla convergence theorem does not prove second-order barrier convergence. These distinctions should accompany every citation in research or model validation documentation.

# 19. Hull–White one-factor: from the derivation to an actual barrier pricer

### 🔍 Chapter Decoder: Jargon, Intuition & Mathematical Anatomy

#### Before the Jargon: Why Does This Idea Exist?

**Meet the idea in everyday life.** Chapter 12 introduced a noisy interest-rate spring. This chapter must first make that spring reproduce today’s bond prices, then decide how to compute a barrier price. A model that cannot reproduce the initial discount curve is already inconsistent before adding a wall.

**Build it from what we already know.** Choose $\theta(t)$ from the initial forward curve. Solve the absorbing backward PDE with a stochastic discount term, or simulate OU steps while accumulating the rate integral. A Volterra first-hit method instead changes to a Brownian clock and reconstructs hitting probabilities from earlier first hits, as explained in Chapter 7.

**How it fits the earlier mathematics, and what changes.** A Volterra equation has a historical integral because it decomposes first arrivals, not because the OU short rate has lost the Markov property. The existing first-kind solver is a prototype; positivity obtained by clipping is not a convergence proof.


**The Big Picture (Plain-English Summary):**
Turns Chapter 12's interest-rate theory into working code by calibrating θ(t) to today's discount curve first, then comparing a PDE solver, a Monte Carlo engine, and a Volterra boundary solver. Building on Chapter 18, this chapter adds the next layer of mathematical or practical machinery. The goal is to connect the contractual question to a precise mathematical object without mistaking an approximation for an identity.

#### 1. New Jargon & Mathematical Dictionary
| Jargon / Symbol | Layman Intuition | Mathematical Definition & Role in This Chapter |
| :--- | :--- | :--- |
| **Yield-Curve Fitting (θ(t))** | Yield-curve fitting chooses theta so model bond prices match the initial discount curve. | Yield-curve fitting chooses theta so model bond prices match the initial discount curve. |
| **Zero-Mean-Reversion Limit (a→0)** | Zero mean reversion gives a calibrated Ho–Lee-type limit, not zero drift. | Zero mean reversion gives a calibrated Ho–Lee-type limit, not zero drift. |
| **ADI / Crank–Nicolson Rate Grid** | Rate grids approximate the absorbing PDE | Rate grids approximate the absorbing PDE; ADI/Crank–Nicolson are alternative schemes, not necessarily this implementation. |
| **Volterra First-Passage Rate Solver** | A Volterra rate solver reconstructs first-passage probabilities from moving-boundary kernels. | A Volterra rate solver reconstructs first-passage probabilities from moving-boundary kernels. |

#### 2. Step-by-Step Mathematical Demystification
- **Physical / Probabilistic Intuition:** Turns Chapter 12's interest-rate theory into working code by calibrating θ(t) to today's discount curve first, then comparing a PDE solver, a Monte Carlo engine, and a Volterra boundary solver.
- **Reading the Core Formula Left-to-Right:** The initial forward curve f(0,t) fixes the deterministic drift; a is mean reversion and sigma_r is rate volatility. The zero-reversion limit still contains a convexity-calibration drift.
- **The #1 Practitioner & Numerical Trap:** Fit bonds before pricing a barrier. A clipped first-kind Volterra prototype is not validated by a plausible CDF; compare independent first-hit benchmarks and PDE/MC refinements.

**Core mathematical anatomy (notation consistent with this chapter):**

$$
\begin{aligned}\theta(t)&=\partial_t f(0,t)+af(0,t)\\&\quad+\frac{\sigma_r^2}{2a}(1-e^{-2at}),\\\lim_{a\to0}\theta(t)&=\partial_t f(0,t)+\sigma_r^2t.\end{aligned}
$$

**Symbol-by-symbol checkpoint:** Read every variable using the definitions in the dictionary above and the chapter below. Check the pricing measure, units, survival event, maturity and boundary conditions before reusing this equation in a different model.


*This chapter extends Chapter 12 with executable deterministic and simulation engines. We price a European payoff on the **short rate itself**, paid at $T$, with a continuously monitored constant short-rate barrier. A swaption barrier is a different product and needs its own state mapping and cashflow convention.*

## 19.1 Fit the starting curve before touching the barrier

Take the money-market risk-neutral model

$$dr_t=[\theta(t)-ar_t]dt+\eta dW_t,\quad a>0,\ \eta>0. \tag{77}$$

**Plain English:** the rate wanders randomly, while $a$ pulls it back toward a time-dependent target. The drift function $\theta(t)$ must fit today's discount curve. Otherwise the model could price the same bond differently from the market before we even introduce a barrier.

For a flat continuously compounded initial zero curve $P(0,T)=e^{-fT}$, the calibrated drift is

$$\boxed{\theta(t)=af+\frac{\eta^2}{2a}(1-e^{-2at}).} \tag{78}$$

**Plain English:** $f$ is the flat market forward rate. The second term compensates for the convexity effect of Gaussian rate uncertainty. This equation assumes the initial short rate is $r_0=f$ for exact flat-curve consistency.

The model's mean short rate follows from the integrating factor derived in Chapter 12:

$$\boxed{m(t)=f+(r_0-f)e^{-at}+\frac{\eta^2}{2a^2}(1-e^{-at})^2.} \tag{79}$$

**Plain English:** if the initial rate equals $f$, the expected future short rate is generally slightly above $f$. This does not contradict a flat discount curve, because the exponential of the *integrated* stochastic short rate contains a convexity adjustment.

A zero-coupon bond under this flat-curve calibration has

$$P(t,T_b)=A(t,T_b)e^{-B(t,T_b)r_t},\quad B(t,T_b)=\frac{1-e^{-a(T_b-t)}}a, \tag{80}$$

$$\ln A=-f(T_b-t)+Bf-\frac{\eta^2}{4a}(1-e^{-2at})B^2. \tag{81}$$

**Plain English:** the bond price decreases exponentially with the current short rate. At $t=0$ and $r_0=f$, (80) reduces exactly to $e^{-fT_b}$, providing an immediate calibration check. A general nonflat curve requires a more general $\theta(t)$.

#### 19.1B The zero-mean-reversion limit is a calibrated model, not zero drift

For a flat initial instantaneous forward rate $f$ and constant short-rate volatility $\eta$, the Hull–White curve-fitting drift for $a>0$ is

$$\theta_a(t)=af+\frac{\eta^2}{2a}(1-e^{-2at}).$$

Expanding $e^{-2at}=1-2at+O(a^2)$ gives $\lim_{a\to0}\theta_a(t)=\eta^2t$. At $a=0$ the short rate therefore satisfies $dr_t=\eta^2t\,dt+\eta\,dW_t$, with $r_0=f$. Integration gives $r_t=f+\tfrac12\eta^2t^2+\eta W_t$. Its integrated rate has mean $fT+\eta^2T^3/6$ and variance $\eta^2T^3/3$. Hence the Gaussian discount-bond expectation is

$$\mathbb E\left[e^{-\int_0^T r_sds}\right]=\exp\left(-fT-\frac{\eta^2T^3}{6}+\frac{\eta^2T^3}{6}\right)=e^{-fT}.$$

**Intuition:** even without a spring pulling rates back, the drift must compensate for the convexity of random discounting to fit the initial yield curve. **Decoder:** $a$ is mean reversion, $f$ the continuously compounded flat forward rate, $\eta$ the short-rate volatility, and $T$ years. **Independent check:** the companion notebook evaluates the zero-reversion drift, mean and Gaussian bond identity numerically. This does not establish a general calibrated yield-curve pricer.

## 19.2 Price a continuously monitored short-rate knock-out

Consider a lower short-rate barrier $h<r_0$ and payoff $g(r_T)=(r_T-K)^+$. The correct money-market-measure value is

$$\boxed{V(0,r_0)=\mathbb E^{\mathbb Q}\left[e^{-\int_0^Tr_sds}(r_T-K)^+\mathbf1_{\{\min_{0\le s\le T}r_s>h\}}\right].} \tag{82}$$

**Plain English:** unlike Black–Scholes with fixed rates, the discount factor is random. It depends on the *whole short-rate path*, not merely the rate at maturity.

Apply the Feynman–Kac theorem. The backward PDE inside $r>h$ is

$$\boxed{V_t+[\theta(t)-ar]V_r+\frac{\eta^2}{2}V_{rr}-rV=0.} \tag{83}$$

**Plain English:** the first derivative represents drift, the second represents diffusion, and the term $-rV$ applies the instantaneous *stochastic* short-rate discount. At the absorbing barrier, $V(t,h)=0$; at maturity, $V(T,r)=(r-K)^+$.

## 19.3 Discretize the PDE, step by step

Choose a uniform rate grid $r_i=h+i\Delta r$ and time grid $t_n=n\Delta t$. For interior nodes, approximate

$$V_r\approx\frac{V_{i+1}-V_{i-1}}{2\Delta r},\qquad V_{rr}\approx\frac{V_{i+1}-2V_i+V_{i-1}}{\Delta r^2}. \tag{84}$$

**Plain English:** slopes use neighboring values, and curvature uses the difference between a node and its two neighbors. This converts a differential equation into a tridiagonal linear system.

Define $b_i(t)=\theta(t)-ar_i$ and $D=\eta^2/2$. The spatial operator has coefficients

$$\ell_i=\frac{D}{\Delta r^2}-\frac{b_i}{2\Delta r},\quad c_i=-\frac{2D}{\Delta r^2}-r_i,\quad u_i=\frac{D}{\Delta r^2}+\frac{b_i}{2\Delta r}. \tag{85}$$

**Plain English:** $\ell_i,c_i,u_i$ multiply the left, middle and right grid values. The discount rate appears on the diagonal, so the solver correctly treats stochastic discounting.

Implicit Euler solves backward with

$$\boxed{(I-\Delta t\,L_n)\mathbf V_n=\mathbf V_{n+1}+\text{boundary terms}.} \tag{86}$$

**Plain English:** at every earlier time, solve one tridiagonal system rather than simulate thousands of rate paths. The method is first-order in time and second-order in space for sufficiently smooth solutions; a payoff kink and artificial outer boundary may reduce observed convergence.

`advanced_pricers.py` implements `hw_pde_ko`, including up/down barriers and call/put payoffs. Its distant boundary is an approximation, so the user should increase both `width` and grid resolution. Centered drift differences may also require refinement if drift dominates diffusion.

## 19.4 A genuinely separate Monte Carlo benchmark

The exact conditional OU step for locally frozen deterministic $\theta$ is

$$r_{t+\Delta t}\approx r_te^{-a\Delta t}+\theta(t+\Delta t/2)\frac{1-e^{-a\Delta t}}a+\eta\sqrt{\frac{1-e^{-2a\Delta t}}{2a}}Z. \tag{87}$$

**Plain English:** mean reversion and Gaussian variance are integrated exactly over a step; only the time variation of $\theta$ is approximated at the midpoint. The same path accumulates $\int r_sds$ using trapezoidal quadrature.

The local Brownian-bridge survival approximation is

$$B_i\approx1-\exp\left[-\frac{2(r_i-h)(r_{i+1}-h)}{\eta^2\Delta t}\right], \qquad \text{(approximate OU bridge)} \tag{88}$$

**Plain English:** this corrects missed between-step crossings *approximately*. An OU bridge is not a constant-drift Brownian bridge, so (88) is not exact for finite time steps. Refining the time grid tests its bias.

`hw_mc_ko` returns a sample mean and Monte Carlo standard error. Compare the PDE price to a confidence interval only after the MC time-step bias is controlled. **The MC engine is a benchmark approximation, not an oracle.**

## 19.5 First-passage Volterra route

From Chapter 12, let $Z_t=e^{at}(r_t-m(t))$ and $u(t)=\eta^2(e^{2at}-1)/(2a)$. In Brownian time, the lower boundary is $b(u)=e^{at(u)}[h-m(t(u))]$. The Fortet equation at the boundary reads

$$\boxed{p_0(u,b(u))=\int_0^u f_\tau(s)\,p_0(u-s,b(u)-b(s))\,ds.} \tag{89}$$

**Plain English:** the unrestricted chance of ending on the wall is decomposed according to when the path *first* hit it. Here $p_0(v,z)=\phi(z/\sqrt v)/\sqrt v$ is the Brownian Gaussian density, and $f_\tau$ is the first-passage density in Brownian time.

The companion function `hw_volterra_first_passage` implements a midpoint product-integration **prototype**. Its output is a first-hit CDF, not an option price. Because this is a first-kind weakly singular equation, its numerical solution must be checked against grid refinement and a separate first-passage simulation. It is **not** represented as a validated heat-potential production solver.

![HW1F PDE convergence](figures/hw_pde_convergence.png)



### 19.6 Derive the flat-curve Hull–White drift

Write the short rate as $r_t=x_t+\varphi(t)$ with $dx_t=-ax_tdt+\eta dW_t$, $x_0=0$. The zero-coupon price is the expectation of $e^{-\int_0^Tr_sds}$. Because the integral of $x_t$ is Gaussian,

$$P(0,T)=\exp\left[-\int_0^T\varphi(s)ds+\tfrac12\operatorname{Var}\left(\int_0^Tx_sds\right)\right].\tag{90}$$

**Reading the symbols:** the expected exponential of a centered Gaussian equals the exponential of half its variance. To fit $P(0,T)=e^{-fT}$, choose $\varphi$ so its integral offsets that convexity term.

Using $x_t=\eta\int_0^te^{-a(t-s)}dW_s$, interchange the integrals:

$$\int_0^Tx_tdt=\frac\eta a\int_0^T[1-e^{-a(T-s)}]dW_s.\tag{91}$$

**Reading the symbols:** each Brownian shock affects all subsequent short rates, with exponentially decaying influence. Itô isometry gives the variance as $(\eta^2/a^2)\int_0^T[1-e^{-a(T-s)}]^2ds$. Differentiate the calibration identity with respect to $T$ to obtain $\varphi(t)=f+\eta^2(1-e^{-at})^2/(2a^2)$. Then $\theta(t)=\varphi'(t)+a\varphi(t)$, which simplifies to (78).

### 19.7 Why the PDE and Monte Carlo do not match exactly at finite grids

The PDE solves a discretized **absorbing** boundary problem and includes $-rV$ directly. The MC uses midpoint-frozen $\theta$, trapezoidal discount integration and an approximate OU bridge. Each has a different bias. For the documented one-year test, the PDE is around $0.003594$ in rate units; the MC estimate is close within sampling uncertainty and discretization allowance. A proper benchmark varies PDE grid, far boundary, MC time step and path count independently rather than treating their agreement as a proof.

**Verification boundary for the Volterra prototype.** The notebook's `hw_volterra_first_passage` is an illustrative numerical integral-equation solver, not an implementation certified against Itkin and Muravey's heat-potential or generalized-transform scheme. A genuine validation must compare its first-hit CDF against a closed-form Brownian/linear-wall reference, refine time grids and quadrature, verify nonnegative increments and total probability bounds, and separately compare against a high-resolution killed PDE. A plausible CDF curve is not sufficient evidence of convergence. See Itkin and Muravey (2020), *Semi-closed form prices of barrier options in the Hull–White model*, arXiv:2004.09591.


# 20. SABR: a real two-dimensional absorbing PDE and a bridge-MC comparator

### 🔍 Chapter Decoder: Jargon, Intuition & Mathematical Anatomy

#### Before the Jargon: Why Does This Idea Exist?

**Meet the idea in everyday life.** A one-factor PDE is like a line of squares: movement left or right is enough. SABR has two random coordinates, price and volatility, and their correlated shocks can move diagonally across a chessboard. A numerical scheme must represent those joint moves without inventing negative probabilities.

**Build it from what we already know.** Take logarithms of the forward and volatility in the beta-one submodel. Derive their drifts and covariance using Itô. The backward generator contains first derivatives, two separate curvatures and a mixed derivative. A nine-point stencil approximates that mixed derivative using diagonal neighbors; a correlated bridge-MC method provides a separate approximate comparator.

**How it fits the earlier mathematics, and what changes.** The central mixed stencil can violate positivity, and convenient far-field or volatility-edge conditions may bias the result. ADI schemes are possible alternatives, not an automatic cure. A conditional heat-potential approach is conceptually different and is not implemented by plugging an effective volatility into Black.


**The Big Picture (Plain-English Summary):**
Solves a true 2D absorbing PDE in (x,y)=(lnF,lnα) where standard 5-point stencils fail because of the diagonal cross-derivative ρν, benchmarked against bridge-corrected Monte Carlo. Building on Chapter 19, this chapter adds the next layer of mathematical or practical machinery. The goal is to connect the contractual question to a precise mathematical object without mistaking an approximation for an identity.

#### 1. New Jargon & Mathematical Dictionary
| Jargon / Symbol | Layman Intuition | Mathematical Definition & Role in This Chapter |
| :--- | :--- | :--- |
| **Log-Forward / Log-Volatility Coordinates** | Log-forward and log-volatility are positive-state coordinates for beta-one SABR. | Log-forward and log-volatility are positive-state coordinates for beta-one SABR. |
| **9-Point Mixed-Derivative Stencil** | A nine-point stencil uses diagonal neighbors to approximate a mixed derivative. | A nine-point stencil uses diagonal neighbors to approximate a mixed derivative. |
| **Craig–Sneyd / Hundsdorfer–Verwer ADI** | ADI methods split multi-dimensional operators | ADI methods split multi-dimensional operators; their stability depends on scheme and parameters. |
| **Conditional Heat Potential** | Conditional heat potentials reduce one stochastic dimension to a moving-boundary problem. | Conditional heat potentials reduce one stochastic dimension to a moving-boundary problem. |

#### 2. Step-by-Step Mathematical Demystification
- **Physical / Probabilistic Intuition:** Solves a true 2D absorbing PDE in (x,y)=(lnF,lnα) where standard 5-point stencils fail because of the diagonal cross-derivative ρν, benchmarked against bridge-corrected Monte Carlo.
- **Reading the Core Formula Left-to-Right:** Log coordinates keep forward and volatility positive. The generator combines two drift corrections, two individual curvatures and a cross derivative from correlation.
- **The #1 Practitioner & Numerical Trap:** A nine-point centered mixed stencil may have negative off-diagonal weights. ADI schemes are alternatives requiring their own stability proofs, not automatically implemented or positivity-preserving.

**Core mathematical anatomy (notation consistent with this chapter):**

$$
\begin{aligned}x&=\log F,\quad y=\log\alpha,\\\mathcal LV&=-\tfrac12\alpha^2V_x-\tfrac12\nu^2V_y\\&\quad+\tfrac12\alpha^2V_{xx}+\rho\nu\alpha V_{xy}\\&\quad+\tfrac12\nu^2V_{yy}.\end{aligned}
$$

**Symbol-by-symbol checkpoint:** Read every variable using the definitions in the dictionary above and the chapter below. Check the pricing measure, units, survival event, maturity and boundary conditions before reusing this equation in a different model.


### 20.0C Why the existing Volterra solver cannot yet be trusted as a first-passage engine

The notebook's `hw_volterra_first_passage` uses a transformed Brownian clock $u(t)=\eta^2(e^{2at}-1)/(2a)$ and a moving boundary $b(u)=e^{at}(H-m(t))$. Its triangular discretization is based on a **first-kind Fortet equation** evaluated at the boundary. The unknown `hits[j]` is intended as a probability mass per time cell. This is a plausible teaching discretization, but it is *not* automatically a convergent quadrature scheme: the diagonal kernel is weakly singular, and replacing the near-diagonal integral by a midpoint sample changes its weight. Moreover, `max(0,...)` clips negative inferred masses and `np.clip(cumsum(...),0,1)` can conceal instability rather than cure it.

**Step-by-step independent test.** For an ordinary driftless Brownian distance $X_t=x+\sigma W_t$, the exact flat-wall first-hit CDF is $F(T)=2\Phi[-x/(\sigma\sqrt T)]$. Its density is $f(t)=x e^{-x^2/(2\sigma^2t)}/(\sigma\sqrt{2\pi t^3})$. Any general first-passage numerical method must recover this identity when its transformed wall is constant, with decreasing error under grid refinement. It must also reproduce a linear Brownian wall after the correct drift change, remain between zero and one *without relying on clipping*, and yield nonnegative increments without a `max` operation. Only after these tests pass should the method be benchmarked against a Hull–White killed PDE and its domain/time-grid refinements.

**Everyday explanation:** If you calculate how many people leave a room every minute, adding the departures should never exceed the number who entered. Forcing a negative departure to zero and capping the total at 100% makes the graph look plausible, but does not prove the counting method is correct. **Decoder:** $u$ is accumulated Brownian variance (not calendar years), $b(u)$ the transformed wall, $m(t)$ mean short rate, and $F(T)$ the probability of first touch by $T$. This is a **validation requirement**, not a claim that the existing prototype passes it.



*This implementation covers the lognormal SABR submodel $\beta=1$, with $\nu>0$ and $|\rho|<1$. General $\beta$ requires a different spatial discretization and careful treatment of the zero boundary. The payoff is a European call or put on a forward, expressed in forward-numeraire units. Multiply by the appropriate deterministic numeraire/discount factor to obtain the currency price.*

## 20.1 Change variables to log forward and log volatility

Start from $dF_t=\alpha_tF_tdW_{1,t}$ and $d\alpha_t=\nu\alpha_tdW_{2,t}$, with $d\langle W_1,W_2\rangle_t=\rho dt$. Set $x=\ln F$, $z=\ln\alpha$. Itô's lemma gives

$$dx=-\frac12e^{2z}dt+e^zdW_1,\qquad dz=-\frac12\nu^2dt+\nu dW_2. \tag{92}$$

**Plain English:** logarithms keep both forward and volatility positive. The negative half-variance terms are the familiar Itô corrections.

The backward generator becomes

$$\boxed{\mathcal LV=\frac12e^{2z}(V_{xx}-V_x)+\rho\nu e^zV_{xz}+\frac12\nu^2(V_{zz}-V_z).} \tag{93}$$

**Plain English:** the mixed derivative $V_{xz}$ matters when forward and volatility shocks are correlated. Dropping it changes the model, often materially when $\rho$ is strongly negative.

For a lower forward barrier $H$, impose $V(t,\ln H,z)=0$ for every $z$, and terminal payoff $V(T,x,z)=(e^x-K)^+$. The PDE is $V_t+\mathcal LV=0$ in the alive domain.

## 20.2 Finite differences and the mixed derivative

On a rectangular $(x,z)$ grid, use centered differences for $V_x,V_{xx},V_z,V_{zz}$. For the correlation term,

$$V_{xz}\approx\frac{V_{i+1,j+1}-V_{i+1,j-1}-V_{i-1,j+1}+V_{i-1,j-1}}{4\Delta x\Delta z}. \tag{94}$$

**Plain English:** the four diagonal neighbors measure how the forward slope changes as volatility changes. This creates a nine-point stencil instead of the three-point stencil of a one-dimensional PDE.

The discrete generator is a sparse matrix $L$. Implicit time stepping again gives

$$\boxed{(I-\Delta t L)\mathbf V_n=\mathbf V_{n+1}+\text{boundary forcing}.} \tag{95}$$

**Plain English:** the PDE is solved deterministically with a sparse LU factorization. One factorization can be reused for all time steps because SABR's coefficients do not depend explicitly on time.

The function `sabr_pde_ko` implements this for $\beta=1$. It uses absorbing forward boundaries, approximate far-forward Dirichlet conditions and zero-normal-derivative volatility boundaries. These truncations must be varied to check stability. A centered mixed-derivative stencil is **not guaranteed to preserve positivity** on every grid and correlation regime; inspect negative values and refine or switch to a monotone discretization if necessary.

## 20.3 A correlated stochastic-volatility simulation

Generate independent standard normals $Z_1,Z_2$ and construct

$$\Delta W_2=\sqrt{\Delta t}Z_2,\quad\Delta W_1=\sqrt{\Delta t}(\rho Z_2+\sqrt{1-\rho^2}Z_1). \tag{96}$$

**Plain English:** the first shock drives volatility; the second combines the same shock and an independent one to produce exactly the desired instantaneous correlation.

Over each step, use the log-Euler updates

$$\begin{aligned}\ln F_{i+1}&=\ln F_i-\frac12\alpha_i^2\Delta t+\alpha_i\Delta W_1,\\\alpha_{i+1}&=\alpha_i\exp(-\frac12\nu^2\Delta t+\nu\Delta W_2).\end{aligned} \tag{97}$$

**Plain English:** the volatility update is exact conditional on the starting volatility over the step, while the forward uses the starting volatility as a frozen approximation. This produces time-discretization bias.

The bridge survival approximation on the interval is

$$B_i\approx1-\exp\left[-\frac{2\ln(F_i/H)\ln(F_{i+1}/H)}{\alpha_i^2\Delta t}\right]. \qquad \text{(frozen-volatility approximation)} \tag{98}$$

**Plain English:** this is the Black–Scholes bridge with volatility frozen at the start of the step. It is not exact for SABR, because volatility and its correlation-driven contribution evolve inside the interval. Nevertheless, its time-step convergence can be measured against the deterministic absorbing PDE.

`sabr_bridge_mc` implements this comparator and reports standard errors. It is a **bridge-corrected approximation**, not a mathematically exact continuous-SABR Monte Carlo estimator.

## 20.4 What would make it genuinely semi-analytical?

For $\beta=1$, condition on the full volatility path and its Brownian driver. Write $dW_1=\rho dW_2+\sqrt{1-\rho^2}dW_\perp$. Conditional on volatility, the remaining independent Gaussian variance is

$$A_t=(1-\rho^2)\int_0^t\alpha_s^2ds. \tag{99}$$

**Plain English:** we can analytically integrate out one Brownian source, reducing a two-factor simulation to a one-dimensional conditional boundary-crossing problem. The transformed boundary is generally curved, so solving it still requires a Volterra/heat-potential calculation.

A practical higher-accuracy research engine would: (1) simulate or quadrature-integrate volatility paths; (2) build the conditional moving boundary; (3) solve the one-dimensional killed heat kernel by Volterra methods; (4) integrate the payoff; (5) average over volatility paths using QMC or sparse cubature. This is a **proposed next numerical architecture**, not an implemented component of this edition. The implemented 2D PDE is already a genuinely deterministic alternative to MC.

![SABR PDE convergence](figures/sabr_pde_convergence.png)



### 20.5 Derive the log-SABR generator explicitly

Set $x=\ln F$ and $z=\ln\alpha$. The diffusion covariance matrix in these coordinates is

$$A(x,z)=\begin{pmatrix}e^{2z}&\rho\nu e^z\\\rho\nu e^z&\nu^2\end{pmatrix}.\tag{100}$$

**Reading the symbols:** the diagonal entries are instantaneous variances of log-forward and log-volatility; the off-diagonal entries are their covariance. The second-order generator is $\tfrac12\sum_{i,j}A_{ij}\partial_{ij}$, so the two equal off-diagonal contributions combine into a single $\rho\nu e^zV_{xz}$ term.

The drift vector is $(-e^{2z}/2,-\nu^2/2)$. Adding drift times first derivatives gives precisely (93). This derivation is a direct code audit: if the sparse PDE matrix lacks the mixed stencil or has the wrong drift sign, it does not implement lognormal SABR.

### 20.6 Boundary conditions and positivity

A lower forward knock-out has $V(t,\ln H,z)=0$ for every volatility level. At a remote high-forward boundary, a vanilla-like asymptotic value may be imposed, but this introduces truncation bias. At volatility-grid edges, zero-gradient conditions are convenient but not exact SABR boundary conditions. The centered mixed derivative may also produce negative discrete transition weights when correlation is strong. A production implementation may need a positivity-preserving scheme, ADI splitting with proven stability conditions, or a different coordinate rotation.

### 20.7 Conditional heat-potential strategy in more detail

Condition on the volatility driver $W_2$ and volatility path $\alpha_s$. The independent component of log-forward is a Brownian integral with variance clock $A_t=(1-\rho^2)\int_0^t\alpha_s^2ds$. Define $B_{A_t}=\sqrt{1-\rho^2}\int_0^t\alpha_sdW_{\perp,s}$. The remaining deterministic-under-conditioning terms form a time-dependent boundary for $B$. Solve the one-dimensional killed heat equation for that boundary, integrate the terminal payoff, and average the resulting conditional prices over volatility paths. This replaces one random dimension with a deterministic boundary problem, but requires a robust Volterra or heat-potential solver. It is not implemented by simply inserting an effective volatility into a Black–Scholes formula.

# 21. Benchmark interpretation and accuracy boundaries

### 🔍 Chapter Decoder: Jargon, Intuition & Mathematical Anatomy

#### Before the Jargon: Why Does This Idea Exist?

**Meet the idea in everyday life.** A calculator that gives the wrong answer in one millisecond is not better than one that gives the right answer in a second. Pricing speed matters only after defining acceptable error in actual trade units.

**Build it from what we already know.** Separate spatial error, time-step error, distant-boundary truncation, Monte Carlo uncertainty and calibration/model uncertainty. For a fair comparison, make each engine meet the same documented numerical tolerance before comparing runtime and Greeks.

**How it fits the earlier mathematics, and what changes.** Two algorithms can share the same bias. A Monte Carlo standard error measures random sampling around the implemented approximation, not its distance from the true model price. Distinguish research demonstration from independently validated production use.


**The Big Picture (Plain-English Summary):**
"Faster" means nothing unless measured at the exact same error tolerance; honest engineering separates verified production solvers from experimental prototypes. Building on Chapter 20, this chapter adds the next layer of mathematical or practical machinery. The goal is to connect the contractual question to a precise mathematical object without mistaking an approximation for an identity.

#### 1. New Jargon & Mathematical Dictionary
| Jargon / Symbol | Layman Intuition | Mathematical Definition & Role in This Chapter |
| :--- | :--- | :--- |
| **Pareto Accuracy-Runtime Frontier** | Accuracy-runtime frontiers compare speed only at a common error tolerance. | Accuracy-runtime frontiers compare speed only at a common error tolerance. |
| **Error Budget Decomposition** | An error budget separates truncation, domain, bias and sampling uncertainty. | An error budget separates truncation, domain, bias and sampling uncertainty. |
| **Release Gate Certification** | Release gates are explicit tests, not a claim that the prototype is production certified. | Release gates are explicit tests, not a claim that the prototype is production certified. |

#### 2. Step-by-Step Mathematical Demystification
- **Physical / Probabilistic Intuition:** "Faster" means nothing unless measured at the exact same error tolerance; honest engineering separates verified production solvers from experimental prototypes.
- **Reading the Core Formula Left-to-Right:** A total numerical discrepancy can arise from spatial grid, time steps, distant boundaries, sampling and other controlled approximations. This decomposition is a diagnostic budget, not a universal rigorous bound unless its components are bounded.
- **The #1 Practitioner & Numerical Trap:** Do not compare speed at unequal accuracy, or confuse a Monte Carlo confidence interval with a bound on discretization, calibration or model risk.

**Core mathematical anatomy (notation consistent with this chapter):**

$$
\begin{aligned}|V_{\mathrm{num}}-V_{\mathrm{ref}}|&\le\varepsilon_{\mathrm{space}}+\varepsilon_{\mathrm{time}}\\&\quad+\varepsilon_{\mathrm{domain}}+\varepsilon_{\mathrm{sampling}}\\&\quad+\varepsilon_{\mathrm{other}}.\end{aligned}
$$

**Symbol-by-symbol checkpoint:** Read every variable using the definitions in the dictionary above and the chapter below. Check the pricing measure, units, survival event, maturity and boundary conditions before reusing this equation in a different model.


The deterministic PDE engines can be substantially faster than high-path-count MC for a fixed parameter set, but a speed claim is meaningful only with an error tolerance. The included notebook records both computation times and grid sensitivity. It does not assert a universal speedup.

**HW1F test contract:** $r_0=f=3\%$, strike $3\%$, lower barrier $1.5\%$, $a=0.15$, $\eta=1\%$, maturity one year, call payoff on the terminal short rate. The value is in rate units, not a currency amount until multiplied by the contract notional and relevant accrual factors.

**SABR test contract:** $F_0=100$, $K=100$, lower barrier $H=80$, $T=1$, $\alpha_0=20\%$, $\nu=35\%$, $\rho=-0.3$, $\beta=1$. The PDE and MC return *undiscounted forward-measure payoff expectations*, not domestic-currency present values.

The code includes comparisons for multiple PDE grid sizes, Monte Carlo time steps and first-passage prototypes. **Agreement between two biased approximations is not proof of exactness.** For HW1F, check flat-curve bond calibration and PDE-vs-MC convergence; for SABR, check zero-vol-of-vol limits, far boundaries, volatility truncation, correlation and negative grid values.

## Implementation status, honestly stated

| Feature | HW1F | SABR |
|---|---|---|
| Exact model transition structure | Gaussian OU; implemented | Log-vol transition exact; forward conditional approximation |
| Deterministic continuously monitored barrier PDE | **Implemented 1D** | **Implemented 2D for $\beta=1$** |
| Simulation comparator | Implemented, approximate OU bridge | Implemented, approximate frozen-vol bridge |
| First-passage Volterra | Prototype CDF, not pricing engine | Derivation only |
| Full conditional heat-potential pricer | Not implemented | Not implemented |
| Arbitrary calibrated yield curve / general $\beta$ | Not implemented | Not implemented |
| Independent exact benchmark | Flat-curve bond calibration and PDE/MC refinement | Constant-volatility limiting case and PDE/MC refinement |

This is a substantial extension beyond a theoretical discussion, but it is not a claim of a fully market-calibrated, production-certified exotic pricing library.






### 21.1 What “faster at the same accuracy” actually means

Suppose method A returns $V_A$ in $0.02$ seconds and method B returns $V_B$ in $0.5$ seconds. Without an independent reference and error budget, A is not necessarily better. Define absolute error $E_A=|V_A-V_{ref}|$, and similarly for B. If $V_{ref}$ is a Monte Carlo estimate, account for its sampling interval and discretization bias before treating it as truth.

For deterministic schemes, measure $E(N)$ over increasing grids and estimate an observed order $p=\log[E(N_1)/E(N_2)]/\log(N_2/N_1)$ when errors are nonzero and share an asymptotic regime. A single observed order can be misleading when the error oscillates or changes sign.

For stochastic-volatility models, compare **price and Greeks**, since a numerically stable price may coexist with noisy or biased barrier deltas and vegas. Record model parameters, random seed, hardware, compiler/library versions, grid dimensions and all artificial boundaries.

# 22. Quadrature is not an afterthought: derive the integration machinery

### 🔍 Chapter Decoder: Jargon, Intuition & Mathematical Anatomy

#### Before the Jargon: Why Does This Idea Exist?

**Meet the idea in everyday life.** If a bell-shaped probability distribution is known, we need not roll a million virtual dice: a handful of well-chosen weighted points can approximate the integral. But if the unknown object is the first-hit density, quadrature alone cannot invent it. A Green function is like asking what a system does after a tiny impulse at one location.

**Build it from what we already know.** Gauss–Hermite is suited to Gaussian-weighted integrals; Gauss–Legendre to smooth finite intervals. Split at payoff kinks. For a Volterra kernel that behaves like $1/\sqrt{t-s}$, integrate its singularity over each time cell instead of evaluating at the singular endpoint. A killed Green function solves the boundary problem for a point source; its time-Laplace transform is a resolvent.

**How it fits the earlier mathematics, and what changes.** The resolvent’s integration over earlier times is an operator representation of Markov evolution, not evidence that the underlying diffusion is non-Markov. Keep absorption and discounting inside the operator and verify boundary and normalization.


**The Big Picture (Plain-English Summary):**
Smooth integrals can be evaluated to machine precision with a handful of cleverly placed nodes, while kinked payoffs and singular Volterra kernels need cell-wise or product-weight integration. Building on Chapter 21, this chapter adds the next layer of mathematical or practical machinery. The goal is to connect the contractual question to a precise mathematical object without mistaking an approximation for an identity.

#### 1. New Jargon & Mathematical Dictionary
| Jargon / Symbol | Layman Intuition | Mathematical Definition & Role in This Chapter |
| :--- | :--- | :--- |
| **Gauss–Legendre & Gauss–Hermite Quadrature** | Gauss–Legendre integrates on finite intervals and Gauss–Hermite integrates Gaussian-weighted functions. | Gauss–Legendre integrates on finite intervals and Gauss–Hermite integrates Gaussian-weighted functions. |
| **Gaussian Cell Integration** | Gaussian cell integration converts density integrals into cell probabilities. | Gaussian cell integration converts density integrals into cell probabilities. |
| **Volterra Product Integration** | Product integration integrates a singular kernel across each time cell. | Product integration integrates a singular kernel across each time cell. |
| **Green's Function & Resolvent (Rλ​)** | Green functions respond to point sources | Green functions respond to point sources; a resolvent integrates the killed evolution over time. |
| **Feynman–Kac Theorem** | Feynman–Kac equates a stopped discounted expectation with a boundary-value PDE. | Feynman–Kac equates a stopped discounted expectation with a boundary-value PDE. |

#### 2. Step-by-Step Mathematical Demystification
- **Physical / Probabilistic Intuition:** Smooth integrals can be evaluated to machine precision with a handful of cleverly placed nodes, while kinked payoffs and singular Volterra kernels need cell-wise or product-weight integration.
- **Reading the Core Formula Left-to-Right:** Quadrature replaces an integral by carefully weighted evaluations. The resolvent sums the killed semigroup P_t^D over all future times with a mathematical decay parameter lambda.
- **The #1 Practitioner & Numerical Trap:** Split at payoff kinks, integrate weak Volterra singularities over cells, and distinguish a known killed density from a free Gaussian endpoint approximation.

**Core mathematical anatomy (notation consistent with this chapter):**

$$
\begin{aligned}\int_a^b f(x)\,dx&\approx\sum_{j=1}^n w_jf(x_j),\\R_\lambda g(x)&=\int_0^\infty e^{-\lambda t}\,P_t^Dg(x)\,dt.\end{aligned}
$$

**Symbol-by-symbol checkpoint:** Read every variable using the definitions in the dictionary above and the chapter below. Check the pricing measure, units, survival event, maturity and boundary conditions before reusing this equation in a different model.


![A strike kink creates a natural point at which to split a Gaussian payoff integral.](figures/truncated_gaussian_strike.png)

*Figure: A strike kink creates a natural point at which to split a Gaussian payoff integral.*

We now make numerical integration a first-class pricing method, rather than simply mentioning it in passing. **A numerical integral can be extremely accurate and much faster than Monte Carlo when its dimension is small.** The catch is that quadrature evaluates a *known integrand*; it does not conjure an unknown first-passage density into existence.

## 22.1 From expectation to Gaussian quadrature

For $Z\sim N(0,1)$ and a function $g$, start with the definition

$$\mathbb E[g(Z)]=\frac1{\sqrt{2\pi}}\int_{-\infty}^\infty g(z)e^{-z^2/2}dz. \tag{101}$$

**Plain English:** the expectation is a weighted average over all possible standard-normal shocks. Most weight is near zero, and extreme shocks receive little weight.

Gauss–Hermite quadrature approximates this weighted integral by

$$\boxed{\mathbb E[g(Z)]\approx\frac1{\sqrt{2\pi}}\sum_{j=1}^nw_jg(z_j),} \tag{102}$$

where $(z_j,w_j)$ are the nodes and weights for the probabilists' Hermite weight $e^{-z^2/2}$.

**Plain English:** instead of drawing thousands of random shocks, evaluate the payoff at a carefully chosen collection of deterministic shocks. For smooth payoffs, this can converge rapidly. A call payoff has a kink at the strike, so convergence may be irregular unless we split the integral or use an exact truncated moment.

For a single lognormal forward under its forward measure,

$$F_T=F_0\exp(-\tfrac12\sigma^2T+\sigma\sqrt T Z), \tag{103}$$

**Plain English:** the forward has zero risk-neutral drift in this measure, but its logarithm has the usual negative half-variance adjustment. `lmm_terminal_forward_quadrature` applies (102) to its payoff, returning the *undiscounted forward-measure expectation*.

## 22.2 Integrating the exact bridge rather than sampling hits

For a lower barrier, define $x=\ln(S_0/H)$ and $y=\ln(S_T/H)$. By the bridge result,

$$B(x,y)=1-e^{-2xy/(\sigma^2T)}. \tag{104}$$

**Plain English:** $B$ is the exact probability of survival given the endpoints under Black–Scholes. Multiplying by it removes the need to simulate any intermediate path.

Insert this into the terminal expectation:

$$\boxed{V=e^{-rT}\int_0^\infty g(He^y)\,\frac{\phi((y-x-\mu T)/(\sigma\sqrt T))}{\sigma\sqrt T}\,B(x,y)dy.} \tag{105}$$

**Plain English:** this is a **one-dimensional deterministic integral**, and it prices a continuously monitored single barrier exactly up to quadrature error. `bridge_quadrature_single` evaluates it with adaptive SciPy quadrature. The implementation truncates the Gaussian tail far beyond the effective support to prevent exponential overflow; the tail must be checked when volatility or maturity is extreme.

## 22.3 Gaussian cell integration

Suppose a grid divides the destination log-price into cells $I_j=[e_j,e_{j+1}]$. Over one step, $Y\sim N(m,s^2)$, so the exact probability of landing in a cell is

$$\boxed{w_j(m,s)=\Phi\left(\frac{e_{j+1}-m}s\right)-\Phi\left(\frac{e_j-m}s\right).} \tag{106}$$

**Plain English:** a normal-CDF subtraction gives the probability mass in each cell without numerical integration. We then approximate the continuation value by its value at the cell midpoint, producing a deterministic transition matrix.

Backward propagation is

$$V_i(x_k)\approx e^{-r\Delta t}\sum_j w_j(x_k+\mu\Delta t,\sigma\sqrt{\Delta t})V_{i+1}(x_j)\mathbf1_{\{x_j>h(t_{i+1})\}}. \qquad \text{(time-sliced approximation)} \tag{107}$$

**Plain English:** move one step into the future, average over destination cells, and discard cells outside the surviving region. `moving_barrier_quad` implements this. It is **not yet exact continuous monitoring**: paths can cross and return between time slices. A killed-cell transition kernel or an interval bridge correction is needed to remove that bias.

## 22.4 Volterra equations and product integration

A first-passage equation for a transformed moving boundary can be written

$$g(t)=\int_0^tK(t,s)f(s)ds. \tag{108}$$

**Plain English:** $g$ and $K$ are known, while $f$ is the unknown first-passage density. The integration is triangular because a first hit cannot occur after the time being evaluated.

Approximate $f$ by a constant $f_j$ in each cell and **integrate the kernel over that cell**:

$$W_{ij}=\int_{t_{j-1}}^{t_j}K(t_i,s)ds,\qquad g(t_i)\approx\sum_{j=1}^iW_{ij}f_j. \tag{109}$$

**Plain English:** this is *product integration*. It is preferable to simply evaluating a singular kernel at its endpoint. If the kernel behaves like $(t-s)^{-1/2}$, its integral over the last cell is finite even though its endpoint value is infinite.

The triangular solve is

$$\boxed{f_i=\frac{g(t_i)-\sum_{j<i}W_{ij}f_j}{W_{ii}}.} \tag{110}$$

**Plain English:** calculate the first-hit density cell by cell, subtracting all earlier contributions. But a first-kind Volterra equation can amplify numerical noise. Positivity, normalization, convergence and comparison with a separate method are essential. The earlier `hw_volterra_first_passage` remains a **prototype**, not a validated heat-potential solver.

For moving HW1F barriers, quadrature is therefore entirely feasible. What is difficult is the accurate *kernel construction*, especially when stochastic discounting is part of the price.



### 22.5 Quadrature error and payoff kinks

An $n$-point Gauss–Hermite rule integrates polynomials of degree up to $2n-1$ exactly under its weight. A call payoff is not a polynomial and has a derivative discontinuity at the strike, so its error need not decrease monotonically with $n$. A better approach is to split the Gaussian integral at the standardized strike threshold $z_K=[\ln(K/F_0)+\sigma^2T/2]/(\sigma\sqrt T)$ and integrate the positive-payoff tail using the exact truncated Gaussian moment from Chapter 4.

This illustrates a broader principle: **use quadrature on the genuinely unresolved part**, not on a piece already known analytically. In the HW1F moving-boundary problem, the unresolved part is typically the first-passage density or killed kernel; once that is available, terminal Gaussian integrals may be reducible to CDFs.

### 22.6 Stable Volterra product weights

For a kernel with local form $K(t_i,s)\approx c_i(t_i-s)^{-1/2}$ on the last cell, its diagonal product weight is approximately

$$W_{ii}\approx c_i\int_{t_{i-1}}^{t_i}(t_i-s)^{-1/2}ds=2c_i\sqrt{\Delta t_i}.\tag{111}$$

**Reading the symbols:** the kernel is singular at the endpoint, but its integral is finite and proportional to the square root of the time-step length. Using $K(t_i,t_i)$ directly would be infinite; integrating the singularity analytically is the essential numerical trick.



<!-- BEGIN REBUILT MANUSCRIPT 04 -->
#### First, let us understand what we are doing

A generator is the instantaneous average-change rule. A Green function is the response to a payoff concentrated at one destination. A resolvent adds responses over all future times.

**A worked calculation with ordinary numbers.** For a driftless diffusion with $D=\sigma^2/2$, solve $DG_{xx}=sG$ away from a point source, enforce zero at the absorbing wall, then integrate through the source to determine the derivative jump.

**What can fool us?** Optional stopping requires integrability or localization. A local martingale is not automatically a true martingale.


### Green functions and stopped Feynman–Kac

For $dX=b(X)dt+a(X)dW$, define $\mathcal Lf=bf'+a^2f''/2$. Let $\tau_D$ be exit from an alive interval. For a smooth candidate $u(t,x)$ satisfying $u_t+\mathcal Lu-ru=0$, apply the Itô product rule to $e^{-r(s-t)}u(s,X_s)$ until $s\wedge\tau_D$. The predictable drift is $e^{-r(s-t)}(u_t+\mathcal Lu-ru)ds=0$; the remainder is a stochastic integral. After localization and suitable integrability, expectations eliminate that integral, yielding the stopped discounted payoff representation. The absorbing boundary is zero because a killed path contributes nothing after exit.

For driftless Brownian motion on $(0,\infty)$, the Green resolvent is the Laplace integral of the killed kernel, and satisfies $(s-D\partial_{xx})G_s(x,y)=\delta(x-y)$ with $G_s(0,y)=0$. Solve the two homogeneous exponential pieces, match continuity at $x=y$, and integrate across the delta source to obtain derivative jump $-D[G_x(y+)-G_x(y-)]=1$. This is the precise meaning of a Green function as the response to a point payoff. **Worked use:** integrate $G_s(x,y)g(y)$ to obtain the maturity-Laplace transform of a barrier price, then invert time; this is not the same as applying an unrestricted Gaussian density.

### Green functions, resolvents and Feynman–Kac


## Reader contract and assumptions

Every displayed equation below has an everyday-language explanation and a mathematical decoder. The derivation paragraphs give intermediate reasoning, but some deep theorem proofs and specialized production implementations remain outstanding. Symbols are locally defined, not silently imported from other chapters.

The key distinction throughout is between an exact model identity, an approximation requiring convergence analysis, a market convention, and an empirical calibration claim. These must never be confused.

## Core derivations

### 1. Diffusion generator from Itô

$$\mathcal Af=b(x)f_x+\tfrac12a(x)^2f_{xx} \tag{DEV-04-01}$$

**Everyday explanation:** The generator is a rulebook for the average change of a smooth function over a tiny time interval.

**Math decoder:** b is drift, a is diffusion coefficient, subscripts mean derivatives.

**Derivation, with the intermediate logic exposed:** Expand df=f_x dX+0.5 f_xx(dX)² and use (dW)²=dt. Divide conditional expectation by dt; the dW term averages to zero.


### 2. Killed discounted expectation

$$u(t,x)=\mathbb E_x\!\left[e^{-\int_t^T c(X_s)ds}g(X_T)\mathbf1_{\{\tau_D>T\}}\right] \tag{DEV-04-02}$$

**Everyday explanation:** Average the terminal reward of surviving paths, reducing each by the accumulated discount.

**Math decoder:** D is the alive region, τ_D its exit time, c is discount rate, g is terminal payoff.

**Derivation, with the intermediate logic exposed:** The indicator is zero on any path exiting before maturity. If rates are random, discounting must remain inside the expectation.


### 3. Backward Feynman–Kac PDE

$$u_t+\mathcal Au-cu=0,\quad u(T,x)=g(x),\quad u(t,\partial D)=0 \tag{DEV-04-03}$$

**Everyday explanation:** Today’s price balances time passing, drift, random curvature and discounting.

**Math decoder:** ∂D is the boundary of the alive region; u_t is time derivative; c u is the discount term.

**Derivation, with the intermediate logic exposed:** Apply Itô product rule to exp[-∫c]u(s,X_s) stopped at τ_D. The predictable drift vanishes precisely when the PDE holds. Optional stopping requires localization and integrability.


### 4. Resolvent identity

$$R_qf=\int_0^\infty e^{-qt}P_t^Df\,dt,\qquad(q-\mathcal A+c)R_qf=f \tag{DEV-04-04}$$

**Everyday explanation:** A resolvent adds up the value of every future time, rather than asking about just one maturity.

**Math decoder:** P_t^D is the killed discounted semigroup, R_q its time transform, q is Laplace rate.

**Derivation, with the intermediate logic exposed:** Differentiate P_t f with respect to t and integrate by parts against exp(-qt); the initial term contributes f and the terminal term vanishes under growth conditions.


### 5. Green kernel as point-source response

$$R_qf(x)=\int_D G_q(x,y)f(y)\,dy \tag{DEV-04-05}$$

**Everyday explanation:** A Green function tells how much one tiny payoff at a particular destination contributes to today’s value.

**Math decoder:** G_q is the resolvent density from x to y; dy adds destination states.

**Derivation, with the intermediate logic exposed:** Solve (q-A+c)G_q(x,y)=δ_y(x) with the same absorbing boundary conditions as the pricing problem. The source jump fixes normalization.



## Worked example: verifying a stopped martingale

Take a driftless Brownian state $dX=\sigma dW$, discount rate $r$, and a smooth candidate $u(t,x)$. Define $Z_s=e^{-r(s-t)}u(s,X_s)$. Product and Itô rules give

$$dZ_s=e^{-r(s-t)}\left[(u_t+\tfrac12\sigma^2u_{xx}-ru)ds+\sigma u_xdW_s\right].\tag{V2-04-01}$$

**Everyday explanation:** Discounted value changes for two reasons: predictable drift and random shocks. Correct pricing removes the predictable drift, leaving a fair game until maturity or knockout.

**Math decoder:** $Z_s$ is discounted value; $ds$ is a tiny predictable time interval; $dW_s$ is an unpredictable Brownian increment; $u_x,u_{xx}$ are slope and curvature.

If $u_t+\sigma^2u_{xx}/2-ru=0$, the drift vanishes. Stop at $T\wedge\tau_D$, take expectations, and use the terminal payoff and zero absorbing boundary. This recovers the killed Feynman–Kac expectation under suitable localization and uniform-integrability assumptions. Without those conditions, a local martingale need not be a true martingale.

**Everyday explanation:** A game can look fair for every tiny step yet behave badly over an unbounded journey. That is why the technical integrability conditions matter.

**Math decoder:** $T\wedge\tau_D$ is the earlier of maturity and barrier exit; localization means temporarily stopping extreme paths to justify the expectation.


### Derive the resolvent equation rather than quoting it

#### Step 1: why the next equation follows

$$P_t^D f(x)=\mathbb E_x[f(X_t)\mathbf1_{\{\tau_D>t\}}] \tag{V3-04-01}$$

**Everyday explanation:** The killed semigroup moves a payoff forward while discarding any path that has escaped the allowed region.

**Math decoder:** D is alive domain, tau_D is first exit, P_t^D is the killed transition operator.

**Intermediate mathematical steps:** Use the Markov property at time s and the event of survival through s+t to prove P_{s+t}^D=P_s^DP_t^D.

#### Step 2: why the next equation follows

$$R_qf=\int_0^\infty e^{-qt}P_t^Df\,dt \tag{V3-04-02}$$

**Everyday explanation:** The resolvent adds up the value of every future time, with later times weighted less.

**Math decoder:** q is transform rate; R_q is an operator; f is the payoff function.

**Intermediate mathematical steps:** Define the time transform of the killed semigroup, assuming the integral converges in the chosen function space.

#### Step 3: why the next equation follows

$$(q-\mathcal A)R_qf=f \tag{V3-04-03}$$

**Everyday explanation:** The time integral becomes a spatial equation, turning an evolution problem into an operator inversion.

**Math decoder:** A is generator; q-A is an operator; f is the source.

**Intermediate mathematical steps:** Differentiate P_t f with respect to t: dP_t f/dt=A P_t f. Integrate exp(-qt)dP_t f/dt by parts: -f+qR_qf=A R_qf. Rearrange.

**Cross-check and scope:** The identities in this sequence are model-specific. Before pricing a new contract, verify the measure, initial and boundary conditions, existence of the required expectations, and the payoff currency. Where a theorem is invoked, its full hypotheses and proof remain a separate completion requirement.


## Why the PDE and expectation tell the same story

**A picture before the algebra.** Imagine a huge spreadsheet of every possible future path. Feynman–Kac averages the surviving rows. The PDE says the average cannot have a predictable arbitrage-producing drift between adjacent moments.

### Derivation, line by line in words

For $dX=b(X)dt+a(X)dW$, assume sufficiently smooth $u$ and an appropriate stopped domain, then take $Z_s=\exp[-\int_t^s c(X_v)dv]u(s,X_s)$. Itô product expansion yields a drift coefficient $u_t+bu_x+\tfrac12a^2u_{xx}-cu$. If this is zero, the stopped process is a local martingale. Under suitable localization and uniform integrability, its expectation at $T\wedge\tau_D$ equals its starting value. At exit the absorbing payoff is zero; at maturity the payoff is $g(X_T)$. This establishes the representation. Conversely, dynamic programming plus sufficient smoothness recovers the PDE.

**Math decoder and intuition checkpoint.** The model state is the quantity whose future we track. A generator describes the local average change of functions of that state. A transform trades time or space for an algebraic parameter. An absorbing boundary removes paths on their first forbidden crossing. A conditional expectation averages only over paths consistent with stated information. In every case, read the equation together with its domain, probability measure and initial or terminal condition.

**What would invalidate the shortcut?** A local martingale need not be a true martingale. Boundary regularity, integrability, negative rates and unbounded payoffs require explicit hypotheses.

**Self-test for the reader:** (1) identify the state and its units; (2) explain why the payoff depends on the full path; (3) identify the exact boundary or stopping rule; (4) reproduce the derivation on paper; (5) recover a known simpler limit; (6) explain what additional data or theorem would be required for a market calibration.


## The resolvent identity from two different transform rates

### Step 1. Derive and interpret

$$R_q-R_p=(p-q)R_qR_p \tag{V5-04-01}$$

**Everyday explanation:** Changing the time-decay setting changes the resolvent in a tightly constrained algebraic way.

**Math decoder:** R_q and R_p are killed semigroup resolvents; p and q are positive transform rates.

**Every intermediate step:** Step 1: use R_q=(q-A)^{-1} and R_p=(p-A)^{-1} on their common operator domain. Step 2: apply the inverse difference identity B^{-1}-C^{-1}=B^{-1}(C-B)C^{-1}. Step 3: set B=q-A and C=p-A. Step 4: obtain (p-q)R_qR_p. This also follows by double integration of the semigroup and splitting the time plane.

### Step 2. Derive and interpret

$$\frac{\partial R_q}{\partial q}=-R_q^2 \tag{V5-04-02}$$

**Everyday explanation:** Increasing the decay rate lowers the total weight placed on future surviving payoffs.

**Math decoder:** The derivative is with respect to q; R_q² means operator composition, not pointwise squaring.

**Every intermediate step:** Step 1: set p=q+epsilon in the resolvent identity. Step 2: divide by epsilon. Step 3: let epsilon tend to zero where the operator derivative exists. Step 4: the result is -R_q². For nonnegative semigroups this also gives a useful monotonicity check.

## Worked application: converting mathematics into a barrier price

1. **Write the contractual event first.** Specify the monitored observable, currency, knock-in/knock-out direction, equality convention, fixing schedule, rebate timing and settlement unit.

2. **Write the state process and measure.** Record drift, diffusion, correlations, jumps, discount factor, numeraire and the state variables needed to remember path history.

3. **Derive the alive domain.** Translate the barrier from the contractual observable to the state coordinates; do not assume it becomes a flat wall.

4. **Apply the exact mathematical object above.** Use a killed semigroup, first-hit transform, PDE with absorption, or a path simulation with continuous-monitoring correction as appropriate.

5. **Integrate the actual payoff.** For a terminal cashflow $g(X_T)$, **only when** the modeled state is Markov, the rate $r$ is deterministic and the killed transition density exists, the general template is:

$$V_0=e^{-rT}\int_D g(y)p^A(T,y\mid x)\,dy. \tag{DEV-04-06}$$

**Everyday explanation:** Add every surviving destination, multiply by the reward there, then discount the total back to today.

**Math decoder:** $V_0$ is today’s price; $r$ is deterministic continuously compounded interest; $D$ is the alive state domain; $p^A$ is the killed transition density; $g(y)$ is terminal payoff. With stochastic discounting or a path-dependent state, this formula must be replaced by the corresponding discounted joint-state expectation.

6. **Cross-check against a simpler model.** Remove one factor, set a correlation to zero, shrink vol-of-vol, or reduce a barrier to a known Brownian reflection case.

7. **Stress difficult parameter corners.** Test near-wall starts, small maturity, large maturity, very narrow corridors, almost singular correlation and boundary degeneracy.

## Independent validation and failure-mode checklist

- **Analytical:** prove boundary values, terminal limits, positivity for nonnegative claims and monotonicity only when contractual payoff ordering justifies it.
- **Numerical:** run at least three grid/step resolutions and compare independent methods, not just two settings of the same implementation.
- **Stochastic:** report confidence intervals, seeds, discretization bias and bridge treatment; simulation is not exact continuous monitoring merely because time steps are small.
- **Calibration:** identify the quote conventions, objective, weights, regularization, data date and whether parameters are identifiable.
- **Implementation:** test zero/negative rates, degenerate volatilities, barrier-at-spot, overflow/underflow and invalid correlation matrices.
- **Model risk:** explain what the chosen model does not imply about path distributions even if all vanilla prices fit.

## Secondary-school recap

A financial barrier is a rule about an entire journey. A formula that describes only the final destination cannot usually tell us whether the journey crossed a forbidden line. The methods in this chapter add the missing path information in different ways. The equations may look intimidating, but each is built from a small set of operations: adding, multiplying, taking a slope, measuring uncertainty and averaging many possible outcomes.

## Selected literature and attribution

- Itkin and Muravey 2020 arXiv:2004.09591

### The killed Green function as a payment ledger

Imagine a contract that pays $10 at expiry only if the price finishes above $100 **and** has never touched $80. The unrestricted transition density counts a path that falls to $75 and later recovers to $110; the killed density excludes it. The Green function is a way to add the contributions from each permissible destination and, through its time transform, from different maturities. The absorbing boundary is therefore a contractual rule expressed mathematically, not a claim that the share itself stops trading.

### 22.7 A complete Gaussian quadrature derivation, not just a method name

Start with a standard-normal variable $Z$ and a payoff $f(Z)$. Its expected value is an integral:

$$\mathbb E[f(Z)]=\frac1{\sqrt{2\pi}}\int_{-\infty}^{\infty}f(z)e^{-z^2/2}\,dz.$$

The bell curve supplies the probabilities; $f$ supplies the money paid at each outcome. **Gauss–Hermite quadrature** replaces the infinitely many outcomes by carefully selected nodes $z_j$ and positive weights $w_j$:

$$\mathbb E[f(Z)]\approx\sum_{j=1}^n w_jf(z_j),\qquad \sum_jw_j=1.$$

These are *probabilists'*, not physicists', Hermite nodes and weights. A rule with $n$ nodes integrates polynomials of degree at most $2n-1$ exactly against the Gaussian weight. It does **not** integrate a call payoff exactly because $\max(S-K,0)$ has a corner at $S=K$. Split the integral at that strike or use the exact Gaussian truncated moment from Chapter 4.

**Hand calculation:** The one-node Gaussian rule has $z_1=0,w_1=1$, so $\mathbb E[Z^2]\approx0$, which is wrong. The two-node rule has $z_{1,2}=\mp1$ and $w_{1,2}=1/2$, giving $\mathbb E[Z^2]\approx(1+1)/2=1$, exactly correct. More nodes are not a guarantee of monotonic accuracy for a kinked payoff.

**Implementation:** Map the terminal log-price to $Y=x+\mu T+\sigma\sqrt T Z$, calculate $g(Y)=(He^Y-K)^+$, and multiply by the **conditional barrier survival** before taking the Gaussian expectation. Without that factor, Gaussian quadrature prices a vanilla payoff rather than a continuously monitored knock-out. The bridge survival factor is $1-\exp[-2xy/(\sigma^2T)]$ for $x,y>0$, and zero otherwise. See Chapters 8 and 22.2.

### 22.8 Brownian-bridge quadrature: derive the exact one-integral pricer

Let $x=\log(S_0/H)>0$, $y=\log(S_T/H)>0$, $\mu=r-q-\sigma^2/2$, and $v=\sigma^2T$. The unrestricted endpoint density is

$$p(T,y\mid x)=\frac1{\sqrt{2\pi v}}\exp\left[-\frac{(y-x-\mu T)^2}{2v}\right].$$

A Brownian bridge with these endpoints survives a continuously monitored lower wall with conditional probability

$$w(x,y)=1-\exp\left[-\frac{2xy}{v}\right].$$

Multiply *endpoint probability* by *conditional survival* to get the killed density:

$$p^A(T,y\mid x)=p(T,y\mid x)w(x,y).$$

The option is therefore a **single ordinary integral**, with no simulated paths:

$$\boxed{V_0=e^{-rT}\int_{\max(0,\log(K/H))}^{\infty}(He^y-K)p(T,y\mid x)w(x,y)\,dy.}$$

**Why this works:** Each terminal destination contributes only the fraction of paths that got there without touching $H$. For example, if the payoff is $20$ at one destination but only 30% of bridges survive, that destination contributes $6$ before probability weighting and discounting, not $20$. The bridge weight is exact for constant-coefficient Brownian log-price dynamics, not generic stochastic volatility.

**Numerical recipe:** integrate with adaptive Gauss–Kronrod (`scipy.integrate.quad`), split at the strike, use `-expm1(-2*x*y/v)` near the wall, and verify that $\int_0^\infty p^A\,dy$ matches the analytical survival probability. Integrating an unrestricted terminal density with only $y>0$ would retain paths that crossed and recovered.

### 22.9 Gaussian-cell integration: from one integral to a reusable matrix

Suppose the surviving destination region is partitioned into cells $C_j=[a_j,b_j]$. The exact *cell survival probability* from starting point $x_i$ is

$$Q_{ij}=\int_{a_j}^{b_j}p^A(\Delta t,y\mid x_i)\,dy.$$

For a constant-volatility lower barrier, insert the image kernel

$$p^A(t,y\mid x)=p_\mu(t,y\mid x)-e^{-2\mu x/\sigma^2}p_\mu(t,y\mid -x).$$

Each Gaussian cell integral is the difference of two normal CDFs. For example, with $m=x+\mu\Delta t$ and $s=\sigma\sqrt{\Delta t}$, the first cell term is $\Phi((b_j-m)/s)-\Phi((a_j-m)/s)$; subtract the corresponding reflected term with mean $-x+\mu\Delta t$ and its image weight.

For continuation values $V_{n+1}(y_j)$ at cell representatives, backward induction becomes

$$V_n(x_i)\approx e^{-r\Delta t}\sum_j Q_{ij}V_{n+1}(y_j).$$

**What is exact and what is not?** The Gaussian CDF cell weights are exact probabilities of surviving and landing in each cell under constant Black–Scholes parameters. Replacing a varying continuation function inside each cell by its midpoint value is still an approximation. At a coupon or Bermudan date, apply the contractual event rule after the appropriate transition. Do not apply an absorbing kernel between dates if the barrier is only observed at the dates.

**Two-cell check:** If a row has weights $0.3$ and $0.5$, survival represented inside the grid is $0.8$. The remaining $0.2$ is knockout probability *only if the grid includes all surviving destinations*. If the upper tail was truncated, some missing mass is simply outside the computational grid. Widen the grid and refine the cells independently.



# 23. FFT and Fourier methods: what they really accelerate

### 🔍 Chapter Decoder: Jargon, Intuition & Mathematical Anatomy

#### Before the Jargon: Why Does This Idea Exist?

**Meet the idea in everyday life.** Multiplying many numbers is easier after taking logarithms. Similarly, convolution is easier after a Fourier transform, and a time derivative becomes algebra after a Laplace transform. The price is that we must transform back, sometimes by integrating complex numbers along a contour.

**Build it from what we already know.** Start with a Gaussian transition convolution and apply the Fourier convolution theorem: the transformed integral becomes multiplication. For a killed PDE, transform in maturity, solve a spatial resolvent with the absorbing wall, and invert using the Bromwich integral. Isolated poles contribute residues; square-root branch cuts require integrating both sides of the cut. Wiener–Hopf factorizes extrema for suitable Lévy processes, often at an independent exponential time.

**How it fits the earlier mathematics, and what changes.** A terminal characteristic function describes where a process ends, not necessarily whether it touched a wall. FFT is an algorithm for sampled transforms, not a magic first-passage correction. The random exponential horizon used in Wiener–Hopf is not the contract’s fixed expiry.


**The Big Picture (Plain-English Summary):**
Fourier transforms turn slow convolutions into fast multiplications for fixed-time steps, while Laplace transforms replace time derivatives with algebra—at the cost of complex contour integration (poles and branch cuts) to invert back. Building on Chapter 22, this chapter adds the next layer of mathematical or practical machinery. The goal is to connect the contractual question to a precise mathematical object without mistaking an approximation for an identity.

#### 1. New Jargon & Mathematical Dictionary
| Jargon / Symbol | Layman Intuition | Mathematical Definition & Role in This Chapter |
| :--- | :--- | :--- |
| **Characteristic Function (ψ(u))** | A characteristic function encodes a terminal distribution in Fourier frequencies. | A characteristic function encodes a terminal distribution in Fourier frequencies. |
| **Gaussian Convolution** | Convolution averages translated kernels | Convolution averages translated kernels; FFT accelerates its sampled approximation. |
| **Fourier-COS Expansion** | COS expands functions in cosine modes on a finite interval. | COS expands functions in cosine modes on a finite interval. |
| **Laplace Transform** |  |  |
| **Bromwich Contour** | A Laplace transform weights and integrates time | A Laplace transform weights and integrates time; Bromwich inversion recovers it. |
| **Poles & Branch Cuts** | Poles and branch cuts contribute differently to complex inversion. | Poles and branch cuts contribute differently to complex inversion. |
| **Wiener–Hopf Factorization** | Wiener–Hopf factorizes extrema laws at suitable exponential horizons. | Wiener–Hopf factorizes extrema laws at suitable exponential horizons. |

#### 2. Step-by-Step Mathematical Demystification
- **Physical / Probabilistic Intuition:** Fourier transforms turn slow convolutions into fast multiplications for fixed-time steps, while Laplace transforms replace time derivatives with algebra—at the cost of complex contour integration (poles and branch cuts) to invert back.
- **Reading the Core Formula Left-to-Right:** The first identity makes spatial convolution cheap in Fourier space; the second reconstructs a time function from its Laplace transform along a vertical Bromwich contour.
- **The #1 Practitioner & Numerical Trap:** FFT padding and frequency truncation do not fix missed barrier hits. Contour deformation must include poles, branch-cut jumps and nonvanishing arcs; Wiener-Hopf exponential-time factors still require fixed-time inversion.

**Core mathematical anatomy (notation consistent with this chapter):**

$$
\begin{aligned}\widehat{p*f}(u)&=\widehat p(u)\widehat f(u),\\f(t)&=\frac{1}{2\pi i}\int_{c-i\infty}^{c+i\infty}e^{st}\widehat f(s)\,ds.\end{aligned}
$$

**Symbol-by-symbol checkpoint:** Read every variable using the definitions in the dictionary above and the chapter below. Check the pricing measure, units, survival event, maturity and boundary conditions before reusing this equation in a different model.


### 23.0B When transform and spectral manipulations are legitimate

A Laplace transform $\widehat f(s)=\int_0^\infty e^{-st}f(t)dt$ exists in a right half-plane when $f$ is suitably measurable, locally integrable and of exponential order. Bromwich inversion needs a contour to the right of singularities and the relevant inversion hypotheses (for instance piecewise regularity or a suitable distributional interpretation). For $\sqrt{s}$ choose and state the branch; a deformation across a branch cut requires its discontinuity contribution. A residue sum alone is insufficient if the deformed contour also surrounds a cut or a non-vanishing large arc.

Interchanging $\int\!\int$, expectation and integration, differentiation under an integral, and exchanging a spectral sum with an integral all require justification. Nonnegative integrands permit Tonelli; absolute integrability permits Fubini; dominated convergence or suitable uniform bounds can justify limits and differentiation. The killed heat kernel sine series on a bounded interval converges rapidly for any fixed $t>0$ but is not uniformly convergent to a delta initial condition at $t=0$. A Fourier series truncated at $N$ modes is an approximation, even when the infinite representation is exact.

**Decoder:** $s$ is the Laplace parameter; $N$ is the number of retained modes; a *branch cut* fixes a single-valued complex square root; *dominated convergence* means all approximations can be bounded by one integrable function. **Plain-language test:** before swapping two infinite sums or integrals, ask whether rearranging infinitely many tiny contributions could change the answer. For a numerical transform, report contour position, tail truncation, discretization and inversion stability separately. The COS series of Fang and Oosterlee (2009) specifically treats discrete monitoring; it is not automatically an exact continuously monitored knockout algorithm.



![The DFT converts sampled values into discrete frequency coefficients.](figures/dft_gaussian_spectrum.png)

*Figure: The DFT converts sampled values into discrete frequency coefficients.*

![The characteristic function describes terminal returns, not their running extrema.](figures/characteristic_function_gaussian.png)

*Figure: The characteristic function describes terminal returns, not their running extrema.*

![FFT accelerates a discretized Gaussian convolution; it does not by itself enforce absorption.](figures/fft_gaussian_convolution.png)

*Figure: FFT accelerates a discretized Gaussian convolution; it does not by itself enforce absorption.*

### 23.1A One integral, three numerical representations

For a lower barrier $H$, define log-distance $x=\log(S_0/H)>0$, terminal log-distance $y=\log(S_T/H)$, drift $\mu=r-q-\sigma^2/2$ and payoff $g(y)=(He^y-K)^+\mathbf1_{\{y>0\}}$. With constant coefficients, the killed Gaussian is $p^A(t,y\mid x)=p_\mu(t,y\mid x)-e^{-2\mu x/\sigma^2}p_\mu(t,y\mid-x)$. Consequently

$$V_0=e^{-rT}\int_0^\infty g(y)p^A(T,y\mid x)dy=e^{-rT}[F_T(x)-e^{-2\mu x/\sigma^2}F_T(-x)],$$

where $F_T(z)=\int_{-\infty}^\infty g(y)p_\mu(T,y\mid z)dy$.

**Direct quadrature:** evaluate the surviving integral using adaptive integration, splitting at $y=\log(K/H)$ if this lies in the alive region. **FFT:** on a uniform log grid, evaluate $F_T(z)$ for many $z$ using a discrete convolution, pad the arrays to prevent circular wraparound, then subtract the reflected result. **Laplace:** transform the absorbing heat equation in maturity, solve its spatial resolvent and invert the Bromwich integral before integrating the payoff. All three must use the *same* barrier, payoff and discounting.

**Why this is useful:** Imagine calculating the price at 1,000 starting spots. Direct `quad` repeats an integral for every spot. FFT can calculate many related Gaussian convolutions together. Contour inversion instead solves the time dimension in a transformed representation. The image identity is exact for this model, while finite grids, truncated tails and contour quadrature are numerical approximations. See Appendix I and the laboratory benchmark; no algorithm is automatically exact merely because its kernel is analytical.

## 23.1 Derive the Gaussian convolution

For Black–Scholes log price $X$, the one-step conditional expectation is

$$V_i(x)=e^{-r\Delta t}\int_{-\infty}^\infty V_{i+1}(y)\,k_{\Delta t}(y-x)dy, \tag{112}$$

with $k_{\Delta t}(z)=\phi((z-\mu\Delta t)/(\sigma\sqrt{\Delta t}))/(\sigma\sqrt{\Delta t})$.

**Plain English:** the same Gaussian shape is shifted to every starting point. This *translation invariance* is the reason a Fourier transform can help.

Define the Fourier transform $\widehat f(\omega)=\int e^{-i\omega x}f(x)dx$. For a convolution $f*k$,

$$\boxed{\widehat{f*k}(\omega)=\widehat f(\omega)\widehat k(\omega).} \tag{113}$$

**Plain English:** convolution, an expensive sum over all starting and ending grid points, becomes pointwise multiplication in frequency space. An FFT computes the discrete transform efficiently, often changing a dense $O(N^2)$ step into roughly $O(N\log N)$.

## 23.2 Moving barriers do not automatically destroy the FFT

With a moving lower log boundary $h(t)$, the time-sliced recursion becomes

$$\boxed{V_i(x)=\mathbf1_{\{x>h(t_i)\}}e^{-r\Delta t}(k_{\Delta t}*V_{i+1})(x).} \qquad \text{(time-sliced approximation)} \tag{114}$$

**Plain English:** first propagate with a Gaussian convolution, then zero out states below today's moving wall. The convolution is still FFT-friendly because the *unrestricted* Black–Scholes transition is translation invariant. However, this is a **time-sliced absorbing approximation**, not the exact killed kernel between time slices.

`moving_barrier_fft` implements this on a uniform log-price grid using zero-padded `fftconvolve`. Padding prevents the artificial wraparound that would occur with a circular FFT. Its speed advantage is a computational observation; its monitoring bias must be checked against an exact exponential-moving-barrier benchmark.

![FFT moving barrier grid refinement versus exact continuous monitoring](figures/fft_moving_barrier.png)

For general HW1F moving boundaries, the time-change gives a Gaussian Brownian kernel, so FFT may accelerate *free propagation* on a uniform Brownian-state grid. But the full boundary-integral kernel $K(t,s)$ is generally **not a convolution in time**. A naive FFT of the Volterra equation is therefore not justified. Special low-rank or block-convolution accelerations need separate derivation.

## 23.3 Fourier-COS and Wiener–Hopf are different tools

The COS method expands a density or payoff on a truncated domain using cosine coefficients. For example,

$$f(x)\approx\sum_{k=0}^{N-1}{}' A_k\cos\left(\frac{k\pi(x-a)}{b-a}\right). \tag{115}$$

**Plain English:** the prime means the first term gets half weight. A smooth function can be represented by relatively few cosine waves. But to price a continuously monitored barrier, we still need a *killed* density or a suitable boundary method; an unrestricted characteristic function alone is insufficient.

Wiener–Hopf factorization instead separates upward and downward extrema for processes with independent increments. It is useful for Lévy barrier models, but a generic time-inhomogeneous HW1F or SABR model does not inherit its simple stationary-increment structure.



### 23.3A A working COS–Gauss–Legendre hybrid for up-and-out calls

**Foundational attribution (Fang and Oosterlee).** The Fourier-cosine (COS) option-pricing framework was introduced by **Fang and Oosterlee (2008) [R23]**, and extended to **early-exercise and discretely monitored barrier options** by **Fang and Oosterlee (2009) [R24]**. The implementation below is a *pedagogical COS-basis/Gauss–Legendre transition-quadrature hybrid* motivated by this literature, not a reproduction of their fast COS recursion, their published complexity claims, or a claim of a new method. In particular, our continuous upper-barrier variant uses a GBM reflected/killed transition kernel, which must not be attributed as a specific algorithm from [R24]. See Appendix H.2, Tier 3, for reading guidance.

The original experiment proposed multiplying each payoff cosine coefficient by the **real part** of the GBM characteristic function at each time step, followed by barrier masking. That diagonal step is generally wrong. Here we repair it with the *actual transition integral*, and retain cosine projection as a reusable representation of the continuation function. This is a **COS-basis quadrature hybrid**, not the pure characteristic-function COS method or a certified fast spectral solver.

#### Step 1. Specify the contract and state

Let $X_t=\log S_t$, $h=\log B$, $S_0<B$, and $\mu=r-q-\sigma^2/2$. Under risk-neutral GBM,

$$dX_t=\mu\,dt+\sigma\,dW_t,\qquad \phi_{\Delta t}(u)=\exp\!\left(iu\mu\Delta t-\tfrac12\sigma^2u^2\Delta t\right).$$

A zero-rebate up-and-out call pays $(S_T-K)^+$ if it remains alive under the specified monitoring rule. With $M$ equal intervals, discrete monitoring checks the upper barrier at $t_1,\ldots,t_M$. Continuous monitoring checks *every instant*. **Everyday explanation:** the terminal payoff is the same for surviving paths, but a continuously watched wall kills additional paths that cross and recover between fixings. **Decoder:** $S$ is spot, $K$ strike, $B$ upper barrier, $r$ discount rate, $q$ dividend/foreign yield, $\sigma$ volatility, $W$ Brownian motion, $u$ Fourier frequency, and $i^2=-1$.

#### Step 2. Normalize the cosine expansion consistently

On the finite alive interval $[a,h]$, define $\omega_k=k\pi/(h-a)$. For a continuation function $f$,

$$c_0=\frac{1}{h-a}\int_a^h f(y)\,dy,\qquad c_k=\frac{2}{h-a}\int_a^h f(y)\cos[\omega_k(y-a)]\,dy\quad(k\ge1),$$

$$f(x)\approx c_0+\sum_{k=1}^{N-1}c_k\cos[\omega_k(x-a)].$$

**Everyday explanation:** the constant term is the average height of the function; each higher cosine captures one wiggle. Halving the zero-frequency coefficient *and* doubling every nonzero coefficient during reconstruction counts the wiggles twice. **Decoder:** $a$ is the numerical lower cutoff, $h$ the log barrier, $N$ the number of cosine modes, $c_k$ the projection coefficient, and $\omega_k$ the spatial frequency. Gauss–Legendre quadrature approximates each integral numerically.

#### Step 3. Derive why the naive characteristic-function multiplication fails

For one cosine mode, the correct conditional expectation under a *free* Gaussian step is

$$\mathbb E_x[\cos(\omega_k(X_{t+\Delta t}-a))]=\Re\!\left[e^{i\omega_k(x-a)}\phi_{\Delta t}(\omega_k)\right]$$

$$=\Re(\phi_{\Delta t})\cos[\omega_k(x-a)]-\Im(\phi_{\Delta t})\sin[\omega_k(x-a)].$$

**Everyday explanation:** drift shifts the cosine sideways, generating a sine component. Multiplying only by $\Re\phi$ loses that shift. More importantly, restricting the integral to a finite alive interval and killing paths at a wall mixes modes, so a diagonal free-space multiplier is not the correct barrier propagation operator. **Decoder:** $\Re$ and $\Im$ mean real and imaginary parts; the sine term encodes the phase shift.

#### Step 4. Propagate the correct conditional density

For discrete monitoring, use the free Gaussian transition density on alive destination nodes:

$$p_{\Delta t}(y\mid x)=\frac{1}{\sigma\sqrt{2\pi\Delta t}}\exp\left[-\frac{(y-x-\mu\Delta t)^2}{2\sigma^2\Delta t}\right].$$

For *continuous* upper-wall absorption, the exact one-step killed kernel is

$$p^A_{\Delta t}(y\mid x)=p_{\Delta t}(y\mid x)-\exp\left[\frac{2\mu(h-x)}{\sigma^2}\right]p_{\Delta t}(y\mid 2h-x),\qquad x,y<h.$$

In either case, the backward operation is

$$V_j(x)=e^{-r\Delta t}\int_{-\infty}^{h}p^{\mathrm{chosen}}_{\Delta t}(y\mid x)V_{j+1}(y)\,dy.$$

**Everyday explanation:** integrate the next date's value over all *alive destinations*, using either the ordinary transition between discrete fixings or the killed transition for a continuously monitored wall. The kernel, not the cosine representation, decides whether intrastep touches count. **Decoder:** $p$ is a probability density, $p^A$ is the absorbing density, $j$ is the observation index, and $V_j$ is continuation value at that date. The finite lower cutoff $a$ and Gauss–Legendre projection introduce numerical errors; the exact image kernel does not.

#### Step 5. Executable implementation and independent checks

The complete **self-contained** implementation is embedded in the companion `GB_Barrier_Options_Field_Guide_MASTER_11_VALIDATED.ipynb`, under **Part VI: COS–Gauss–Legendre upper barriers**. The same source is provided as `cos_barrier_corrected.py` in the accompanying package. `price_uo_call_cos(S0,K,B,r,q,T,M,sigma,N=64,L=10,quad_n=256,continuous=False)` prices an upper knockout with discrete fixing dates by default; set `continuous=True` for continuous absorption. `M` still partitions the continuous kernel numerically, but does not change the contractual monitoring rule in that mode. The initial spot must lie strictly below $B$; the implementation rejects an already knocked-out start rather than silently pricing it.

**Required validation:** compare one-step discrete monitoring against direct Gaussian payoff quadrature, continuous monitoring against an independent reflected-density integral, verify $V_{\rm continuous}\le V_{\rm discrete}$ for the same fixing schedule, and independently refine $N$, `quad_n`, the lower cutoff (`L`) and $M$. A cosine projection of a kinked payoff can oscillate; no finite-order convergence rate or production-grade Greeks are claimed. In particular, a wider interval with unchanged quadrature order can *worsen* accuracy.

**Further reading:** Chapter 11 (killed transition matrices), Section 13.3 (discrete-monitoring conventions), Section 22.3 (Gaussian quadrature), and [R16] (a distinct COS boundary-element method). Do not mistake this pedagogical hybrid for an implementation of [R16].

### 23.4 Discrete FFT indexing and padding

On a uniform log grid $x_j=x_0+j\Delta x$, the transition integral becomes a discrete convolution-like sum

$$V_i(x_j)\approx e^{-r\Delta t}\Delta x\sum_k V_{i+1}(x_k)k_{\Delta t}(x_k-x_j).\tag{116}$$

**Reading the symbols:** each destination value is weighted by the Gaussian probability density for moving from starting grid point $j$ to destination grid point $k$. The kernel depends on $k-j$, enabling FFT acceleration. The implementation must use the correct sign of the drift in the lag kernel and pad arrays to avoid circular wraparound.

### 23.5 What FFT cannot fix

If the barrier is enforced only at the time-grid points, a path may touch it between those points and return. FFT makes each free propagation fast, but it does not remove this monitoring error. For exponential moving barriers, compare against the exact relative-log reflection price. For arbitrary curved barriers, a more accurate killed-step kernel, bridge approximation or moving-boundary integral equation is required. Do not report a speedup without the corresponding error.

## 23.6 Exact Continuous-Monitoring Static Barriers via Method-of-Images FFT

Section 23.2 showed how time-sliced FFT alternates free Gaussian convolutions with discrete barrier projections—an approximation that introduces monitoring bias between time steps. However, for a **continuously monitored static barrier** under constant-parameter Black–Scholes, we do **not** need time stepping at all: the Method of Images (Chapters 3 and 5) expresses the exact killed density $p^A_\mu(T, y \mid x)$ as a linear combination of shifted and reflected Gaussians. That lets us evaluate the entire option price curve across all initial spots simultaneously using a **single-step FFT/IFFT convolution**.

Let $z_t = \ln S_t$ be log-spot on a uniform grid $z_j = z_0 + j\Delta z$ ($j = 0, \dots, N-1$), with drift $\mu = r - q - \frac{1}{2}\sigma^2$, transition density $\phi_T(u) = \frac{1}{\sigma\sqrt{2\pi T}}\exp\!\left(-\frac{(u - \mu T)^2}{2\sigma^2 T}\right)$, and discrete circular convolution $(f * g)_j = \Delta z \sum_k f_{j-k} g_k = \Delta z\,\operatorname{IFFT}\!\big(\operatorname{FFT}(f)\cdot\operatorname{FFT}(g)\big)_j$ (with zero-padding to at least $2N$ points to prevent wraparound).

> **Sign & Indexing Convention:** Because $u = z_T - z_0$ is the forward log-return, the unrestricted expectation $e^{-rT}\int g(z_T)\phi_T(z_T - z_0)\,dz_T$ is a **cross-correlation** $\phi_T(-u)$ convolved with $g(z)$. Define the reversed kernel array $\widetilde{\phi}_T[m] = \phi_T(-u_m)$ so that $\operatorname{IFFT}(\operatorname{FFT}(\widetilde{\phi}_T)\cdot\operatorname{FFT}(g))$ evaluates the forward expectation directly at every initial log-spot $z_0$.

### 1. Single-Barrier Knock-Outs: All Four Permutations

Let $h = \ln H$ be the log-barrier (aligned onto a grid index $j_H$ so $z_{j_H} = h$) and $k = \ln K$ be the log-strike. For any terminal payoff $g(z)$ restricted to the alive domain, reflection across $h$ maps terminal log-spot $z$ to $2h - z$, while the drift-reflection image weight is $w(z_0) = \exp\!\left[-\frac{2\mu}{\sigma^2}(z_0 - h)\right]$.

Because $\phi_T(2h - z - z_0) = \phi_T\big((2h - z_0) - z\big)$, the reflected integral is simply the **same** forward Gaussian convolution evaluated at the mirrored starting index $2j_H - j$ (equivalently, convolving $\widetilde{\phi}_T$ with the reflected payoff array $g_{\text{refl}}[j] = g[2j_H - j]$):

$$\boxed{V_{\text{KO}}(z_0) = e^{-rT}\left[\big(\widetilde{\phi}_T * g_{\text{alive}}\big)(z_0) - \exp\!\left(-\frac{2\mu(z_0 - h)}{\sigma^2}\right)\big(\widetilde{\phi}_T * g_{\text{refl}}\big)(z_0)\right],} \tag{116a}$$

valid for all grid nodes $z_0$ strictly inside the alive domain (and $V_{\text{KO}}(z_0) = 0$ outside).

| Barrier Permutation | Alive Domain & Payoff Array $g_{\text{alive}}(z)$ | Reflected Payoff Array $g_{\text{refl}}(z) = g_{\text{alive}}(2h - z)$ | Parity & Edge Regime Notes |
| :--- | :--- | :--- | :--- |
| **Down-and-Out Call (DOC)** | $\mathbf{1}_{\{z > h\}}\max(e^z - K, 0)$ *(nonzero for $z > \max(h, k)$)* | $\mathbf{1}_{\{z < h\}}\max(e^{2h - z} - K, 0)$ *(supported on $z < \min(h, 2h - k)$)* | $C_{DI} = C_{BS} - C_{DO}$. If $K < H$, payoff starts cleanly at $z > h$. |
| **Down-and-Out Put (DOP)** | $\mathbf{1}_{\{h < z < k\}}(K - e^z)$ *(zero identically if $K \le H$)* | $\mathbf{1}_{\{2h - k < z < h\}}(K - e^{2h - z})$ *(zero identically if $K \le H$)* | $P_{DI} = P_{BS} - P_{DO}$. Bounded support $[h, k]$ avoids exponential tail growth! |
| **Up-and-Out Call (UOC)** | $\mathbf{1}_{\{k < z < h\}}(e^z - K)$ *(zero identically if $K \ge H$)* | $\mathbf{1}_{\{h < z < 2h - k\}}(e^{2h - z} - K)$ *(zero identically if $K \ge H$)* | $C_{UI} = C_{BS} - C_{UO}$. Bounded support $[k, h]$ needs no Carr–Madan damping. |
| **Up-and-Out Put (UOP)** | $\mathbf{1}_{\{z < h\}}\max(K - e^z, 0)$ *(nonzero for $z < \min(h, k)$)* | $\mathbf{1}_{\{z > h\}}\max(K - e^{2h - z}, 0)$ *(supported on $z > \max(h, 2h - k)$)* | $P_{UI} = P_{BS} - P_{UO}$. Bounded payoff $K - e^z \le K$ as $z \to -\infty$. |

**Why single-step FFT works so cleanly here:**
1. **Only two FFT convolutions per maturity:** Notice that $g_{\text{alive}}(z)$ lives strictly on the *alive* side of $h$, while $g_{\text{refl}}(z)$ lives strictly on the *knocked-out* side of $h$. You compute $\widehat{\Phi} = \operatorname{FFT}(\widetilde{\phi}_T)$ once, run two inverse FFTs—one for $g_{\text{alive}}$ and one for $g_{\text{refl}}$—and combine them pointwise across the entire spot grid $z_0$ using the scalar weight $w(z_0) = e^{-2\mu(z_0 - h)/\sigma^2}$.
2. **Damping only needed for DOC:** For DOP, UOC, and UOP, the payoff $g_{\text{alive}}(z)$ is bounded (and compactly supported for DOP and UOC). Only the **Down-and-Out Call** has an exponentially growing tail $e^z$ as $z \to +\infty$, requiring either upper grid truncation with Carr–Madan exponential damping $e^{-\alpha z}$ ($\alpha > 0$) or pricing via put–call / in–out parity from bounded payoffs.

---

### 2. Double-Barrier Knock-Outs via Periodic Image-Lattice FFT

For a continuously monitored **double-knock-out** option with lower log-barrier $\ell = \ln L$, upper log-barrier $u = \ln U$, and corridor width $a = u - \ell = \ln(U/L)$, Chapter 5 showed that repeated reflections generate an infinite lattice of positive sources at $z_0 + 2na$ and negative sources at $2\ell - z_0 + 2na$ ($n \in \mathbb Z$).

Define the alive corridor payoff $g_{\text{box}}(z) = \mathbf{1}_{\{\ell < z < u\}} g(z)$ (e.g., $\mathbf{1}_{\{\ell < z < u\}}\max(e^z - K, 0)$ for a DKO call, or $\mathbf{1}_{\{\ell < z < u\}}\max(K - e^z, 0)$ for a DKO put). Using the drifted image series (29), shifting the starting point $z_0 \mapsto z_0 - 2na$ inside $\phi_T(z - (z_0 - 2na))$ is algebraically identical to shifting the payoff array $g_{\text{box}}(z - 2na)$. Factoring the $z_0$-dependent drift factor $\exp\!\left(-\frac{2\mu(z_0 - \ell)}{\sigma^2}\right)$ **outside** the odd-image sum leaves every remaining image weight dependent *only* on the index $n$:

$$\boxed{V_{\text{DKO}}(z_0) = e^{-rT}\left[\big(\widetilde{\phi}_T * G_{\text{even}}\big)(z_0) - \exp\!\left(-\frac{2\mu(z_0 - \ell)}{\sigma^2}\right)\big(\widetilde{\phi}_T * G_{\text{odd}}\big)(z_0)\right],} \tag{116b}$$

where the two $z_0$-independent periodic image-comb arrays are assembled once on the grid before transforming:

$$G_{\text{even}}(z) = \sum_{n = -N_{\text{img}}}^{N_{\text{img}}} e^{-2na\mu/\sigma^2}\,g_{\text{box}}(z - 2na), \qquad G_{\text{odd}}(z) = \sum_{n = -N_{\text{img}}}^{N_{\text{img}}} e^{-2na\mu/\sigma^2}\,g_{\text{box}}(2\ell - z - 2na).$$

**Plain English:** Even for a double barrier with an infinite hall of mirrors, factoring out $e^{-2\mu(z_0 - \ell)/\sigma^2}$ reduces the entire continuous-monitoring pricer across all spots $z_0$ to the **exact same two FFT convolutions** as a single barrier—you simply tile the compactly supported box payoff $g_{\text{box}}$ and its mirror image across periodic copies spaced by $2a$ (the required image count must be chosen from an explicit Gaussian-tail error bound, not assumed from a fixed 3–5 images).

---

### 3. Method-of-Images FFT vs. Quadrature on the Same Integrals

Because every convolution $(\widetilde{\phi}_T * g)(z_0) = \int_{-\infty}^{\infty} g(z)\,\phi_T(z - z_0)\,dz$ is a one-dimensional integral, **both FFT and numerical quadrature evaluate the exact same Method-of-Images representation**—the choice also changes discretization and truncation errors: an FFT evaluates a finite-grid approximation to the exact integral, while quadrature has its own integration tolerance:

| Criterion | Method-of-Images FFT (Eqs. 116a–116b) | Direct Quadrature (Gauss–Legendre / Adaptive, Ch. 22) |
| :--- | :--- | :--- |
| **Output Scope** | Entire price curve $V(z_0)$ (plus grid Delta/Gamma) across **all initial spots** in $O(N\log N)$ | High-precision price at a **single target spot** $z_0$ |
| **Strike & Barrier Alignment** | Uniform grid spacing $\Delta z$; strike kinks and barriers not aligned to nodes introduce $O(\Delta z^2)$ discretization error | Integration limits split **exactly** at $\max(h, k)$, $[h, k]$, or $[\ell, u]$—kink locations split exactly; quadrature error depends on payoff smoothness, parameters, truncation and convergence tests (16–32 nodes are not a universal guarantee) |
| **Infinite Upper Tail (DOC)** | Requires upper domain truncation $z_{\max}$ and Carr–Madan exponential damping $e^{-\alpha z}$ | Integrates semi-infinite tail $[\max(h, k), \infty)$ directly without artificial truncation |
| **Kernel Combination** | Convolves positive and reflected payoff arrays separately, then subtracts | Integrates the combined killed kernel $p^A_\mu(T, z \mid z_0)$ directly over the single alive region |

**Practical takeaway:** Use **direct quadrature** (or the exact closed-form normal CDFs of Chapter 4) when pricing a single continuous-barrier ticket to machine precision; use **Method-of-Images FFT** when generating an entire spot ladder simultaneously or embedding exact continuous-monitoring steps inside a multi-date Bermudan/discrete-fixing engine.




<!-- BEGIN REBUILT MANUSCRIPT 01 -->
#### First, let us understand what we are doing

A Laplace transform is a weighted time integral, not a financial discount rate. If you can integrate $e^{-at}$, you already know the first building block.

**A worked calculation with ordinary numbers.** Try $f(t)=e^{-2t}$: integrating $e^{-(s+2)t}$ from zero to infinity gives $1/(s+2)$. The initial value $f(0)=1$ is why the derivative transform contains a minus-one term.

**What can fool us?** A useful failure case is to transform the unrestricted heat equation and impose the barrier only at the final time: paths that touched and recovered remain counted.


### Laplace transforms: solving the killed heat equation

Take driftless $dX=\sigma dW$ on $x>0$, killed at zero, and let $D=\sigma^2/2$. The forward killed heat kernel satisfies $p_t=Dp_{yy}$, $p(t,0\mid x)=0$, $p(0,y\mid x)=\delta(y-x)$. Transform in time: $G_s(x,y)=\int_0^\infty e^{-st}p(t,y\mid x)dt$. Integration by parts gives $(s-D\partial_{yy})G_s=\delta(y-x)$. Away from $y=x$, solve $G''=(s/D)G$; write $k=\sqrt{s/D}$ with $\Re k>0$. The decaying full-line solution is $e^{-k|x-y|}/(2Dk)$. Subtract its mirror to enforce $G_s(x,0)=0$:

$$G_s(x,y)=\frac{e^{-k|x-y|}-e^{-k(x+y)}}{2Dk},\quad x,y>0.$$

**Check the normalization:** integrate the resolvent equation across $y=x$. The derivative jump obeys $-D[G_y(x+)-G_y(x-)]=1$. Each exponential term solves the homogeneous equation away from the source; the mirror term has no jump at positive $x$. Inverting $e^{-a\sqrt{s}}/\sqrt{s}$ gives the difference of two Gaussian densities. Integrate that killed density over $y>0$ and recover $2\Phi(x/(\sigma\sqrt t))-1$ survival. This links PDE, Laplace transform, reflection and first passage without skipping the boundary condition. **Numerical route:** invert the resolvent by Bromwich quadrature, then compare pointwise against the exact image Gaussian, including near-wall cancellation.

### Laplace transforms, killed kernels and contour pricing


## Reader contract and assumptions

Every displayed equation below has an everyday-language explanation and a mathematical decoder. The derivation paragraphs give intermediate reasoning, but some deep theorem proofs and specialized production implementations remain outstanding. Symbols are locally defined, not silently imported from other chapters.

The key distinction throughout is between an exact model identity, an approximation requiring convergence analysis, a market convention, and an empirical calibration claim. These must never be confused.

## Core derivations

### 1. Laplace transform and convergence

$$\widehat f(s)=\int_0^\infty e^{-st}f(t)\,dt,\quad \Re s>c_0 \tag{DEV-01-01}$$

**Everyday explanation:** A transform combines all future times while discounting later ones with a mathematical weight. It does not automatically use the market interest rate.

**Math decoder:** The hat means transformed; s is a complex decay parameter; c_0 is the convergence boundary; Re means real part.

**Derivation, with the intermediate logic exposed:** Integrate by parts to obtain L[f′]=s L[f]-f(0). The boundary term at infinity vanishes only for functions of suitable exponential order.


### 2. Absorbing resolvent on a half-line

$$G_s^A(x,y)=\frac{e^{-k|x-y|}-e^{-k(x+y)}}{2Dk},\quad k=\sqrt{s/D},\quad D=\sigma^2/2 \tag{DEV-01-02}$$

**Everyday explanation:** A mirror with opposite sign cancels all probability at the forbidden wall.

**Math decoder:** x and y are positive log distances; D is the diffusion coefficient; k is the complex inverse decay length; A means absorbing.

**Derivation, with the intermediate logic exposed:** Start with (s-D d²/dx²)G=δ(x-y). Away from y solve G″=k²G. Integrate across y: -D[G′(y+)-G′(y-)]=1. The decaying full-line coefficient is 1/(2Dk); subtract the source at -y.


### 3. Inverting the image resolvent

$$p^A(t,y\mid x)=\frac{e^{-(y-x)^2/(4Dt)}-e^{-(y+x)^2/(4Dt)}}{\sqrt{4\pi Dt}} \tag{DEV-01-03}$$

**Everyday explanation:** Two Gaussian bells appear: the ordinary endpoint density and the mirrored paths that should have been knocked out.

**Math decoder:** p is density, t is elapsed time, the denominator normalizes a Gaussian with variance 2Dt.

**Derivation, with the intermediate logic exposed:** Use L^{-1}[e^{-a sqrt(s)}/sqrt(s)]=exp[-a²/(4t)]/sqrt(πt), a≥0. Substitute a=|x-y|/sqrt(D) and a=(x+y)/sqrt(D), including the prefactor 1/(2sqrt(D)).


### 4. First-hit Laplace transform with drift

$$\mathbb E_x[e^{-q\tau_0};\tau_0<\infty]=\exp\left[-\frac{x}{\sigma^2}\left(\mu+\sqrt{\mu^2+2\sigma^2q}\right)\right] \tag{DEV-01-04}$$

**Everyday explanation:** This averages a penalty for waiting to hit the wall; paths that never hit contribute zero.

**Math decoder:** q is transform rate, μ is log drift, σ is diffusion scale, τ_0 is first hitting time.

**Derivation, with the intermediate logic exposed:** Solve (σ²/2)F″+μF′-qF=0 with F(0)=1 and boundedness at infinity. The negative quadratic root is [-μ-sqrt(μ²+2σ²q)]/σ². At q↓0 the probability of ever hitting is exp[-2μx/σ²] if μ>0 and one otherwise.


### 5. Finite-interval eigen-resolvent

$$G_s^{(0,L)}(x,y)=\frac2L\sum_{n=1}^\infty\frac{\sin(n\pi x/L)\sin(n\pi y/L)}{s+D(n\pi/L)^2} \tag{DEV-01-05}$$

**Everyday explanation:** Between two walls, only certain standing-wave shapes fit, and each fades at a different speed.

**Math decoder:** L is corridor width, n is the mode number; the denominator vanishes at negative eigenvalues, producing poles.

**Derivation, with the intermediate logic exposed:** Solve -D φ″=λφ with φ(0)=φ(L)=0. Eigenfunctions are sin(nπx/L); normalize with ∫φ_n²=L/2; time-transform exp(-λ_nt) to 1/(s+λ_n).



## A fully worked numerical example: the first-hit transform

Take a log-distance $x=0.10$, diffusion $\sigma=0.20$ per square-root year, zero log drift, and transform rate $q=1$ per year. Our first-hit transform is

$$F_q(x)=\exp\left[-x\sqrt{2q}/\sigma\right]=\exp(-0.70710678)\approx0.49306869.\tag{V2-01-01}$$

**Everyday explanation:** We are not claiming the probability of hitting by one year is 49.3%. We are averaging $e^{-\tau}$ across all possible first-hit times. Later hits count less.

**Math decoder:** $x$ is the starting log-distance from the lower barrier; $\sigma$ sets the size of random log-price moves; $q$ is the time-weighting rate; $F_q$ is an average, not a cumulative probability.

To obtain the *one-year* hitting probability, instead use the reflection result:

$$\Pr(\tau_0\le1)=2\Phi\left(-\frac{0.10}{0.20}\right)=2\Phi(-0.5)\approx0.61707508.\tag{V2-01-02}$$

**Everyday explanation:** There is a roughly 61.7% chance of touching the wall during the year, which differs from the transform's 49.3% because the questions are different.

**Math decoder:** $\Phi$ is the standard-normal cumulative distribution; $-0.5$ is the negative distance in one-year standard-deviation units. The factor two comes from Brownian reflection.

**Derivation checklist:** (1) transform the killed PDE; (2) solve its homogeneous ODE; (3) impose a zero wall; (4) determine the derivative jump at the source; (5) invert each image term; (6) integrate to get survival; (7) differentiate to get first-hit density; (8) compare the time-transform of that density with the ODE solution. None of these steps can be replaced by an unrestricted terminal Gaussian.


### Derive the drifted killed kernel by conjugation

#### Step 1: why the next equation follows

$$p_\mu(t,y\mid x)=e^{\mu(y-x)/\sigma^2-\mu^2t/(2\sigma^2)}p_0(t,y\mid x) \tag{V3-01-01}$$

**Everyday explanation:** Changing the average walking direction tilts the Gaussian distribution toward the drift.

**Math decoder:** p_mu is the density with drift mu; p_0 is driftless; sigma is the shock size.

**Intermediate mathematical steps:** Expand (y-x-mu t)^2=(y-x)^2-2mu t(y-x)+mu^2t^2 in the Gaussian exponent, then separate the three terms.

#### Step 2: why the next equation follows

$$p_\mu^A(t,y\mid x)=p_\mu(t,y\mid x)-e^{-2\mu x/\sigma^2}p_\mu(t,y\mid -x) \tag{V3-01-02}$$

**Everyday explanation:** The reflected contribution must be reweighted because a drifting walker is not symmetric about the wall.

**Math decoder:** The exponential factor corrects the mirror source for drift; x is initial positive log distance.

**Intermediate mathematical steps:** Apply the drift gauge to both terms of the driftless killed kernel. Compare the gauge factor at x with the gauge at -x; their ratio is exp(-2mu x/sigma^2).

#### Step 3: why the next equation follows

$$\Pr_x(\tau_0\le t)=\Phi\!\left(\frac{-x-\mu t}{\sigma\sqrt t}\right)+e^{-2\mu x/\sigma^2}\Phi\!\left(\frac{-x+\mu t}{\sigma\sqrt t}\right) \tag{V3-01-03}$$

**Everyday explanation:** Hitting by a date has two pieces: direct terminal positions below the wall and paths that crossed then recovered.

**Math decoder:** Phi is normal CDF, tau_0 is first hit, t is horizon.

**Intermediate mathematical steps:** Integrate the drifted killed kernel over positive y to obtain survival; subtract it from one. Check mu=0 gives 2Phi(-x/(sigma sqrt(t))).

**Cross-check and scope:** The identities in this sequence are model-specific. Before pricing a new contract, verify the measure, initial and boundary conditions, existence of the required expectations, and the payoff currency. Where a theorem is invoked, its full hypotheses and proof remain a separate completion requirement.


## The mirror trick as a conservation argument

**A picture before the algebra.** A wall is not merely a level at maturity. It is a trapdoor that removes a walker the first time it is crossed. The negative mirror density is bookkeeping for the paths that would otherwise be counted twice.

### Derivation, line by line in words

For $X_t=x+\sigma W_t$ and $x,y>0$, with zero drift and continuous monitoring, the unrestricted Gaussian density is $p_0(t,y\mid x)=\varphi_{\sigma^2t}(y-x)$. Reflection maps a path that hits zero and ends at $y$ to an unrestricted path starting at $-x$ and ending at $y$. Consequently the killed density is $p_0(t,y\mid x)-p_0(t,y\mid-x)$. Integrating the second term over $y>0$ counts precisely the forbidden trajectories. The reflected term is not an independent probability distribution of survivors; it is a subtraction that enforces absorption.

**Math decoder and intuition checkpoint.** The model state is the quantity whose future we track. A generator describes the local average change of functions of that state. A transform trades time or space for an algebraic parameter. An absorbing boundary removes paths on their first forbidden crossing. A conditional expectation averages only over paths consistent with stated information. In every case, read the equation together with its domain, probability measure and initial or terminal condition.

**What would invalidate the shortcut?** A common error is to integrate the ordinary lognormal density only over terminal states above the barrier. That excludes paths ending below the barrier, but retains paths that touched and recovered.

**Self-test for the reader:** (1) identify the state and its units; (2) explain why the payoff depends on the full path; (3) identify the exact boundary or stopping rule; (4) reproduce the derivation on paper; (5) recover a known simpler limit; (6) explain what additional data or theorem would be required for a market calibration.


## A barrier rebate priced from the hitting-time transform

### Step 1. Derive and interpret

$$R_\infty(x)=R\,\mathbb E_x[e^{-r\tau_0};\tau_0<\infty]=R\exp\!\left[-\frac{x}{\sigma^2}\left(\mu+\sqrt{\mu^2+2r\sigma^2}\right)\right] \tag{V5-01-01}$$

**Everyday explanation:** A one-touch payment at the first hit is discounted according to when the hit actually occurs, not according to the final maturity.

**Math decoder:** R is cash paid at hit, r is constant nonnegative discount rate, x is positive log distance, mu is log drift, sigma is volatility.

**Every intermediate step:** Step 1: write the cashflow as R exp(-r tau) on finite-hit paths. Step 2: define F(x)=E[exp(-r tau);tau<infinity]. Step 3: apply the diffusion generator to obtain (sigma²/2)F″+mu F′-rF=0. Step 4: impose F(0)=1 and boundedness at infinity. Step 5: solve the quadratic characteristic equation and select its negative root. Step 6: multiply by R. This is a perpetual first-hit rebate; a finite expiry requires truncating the hitting-time integral.

### Step 2. Derive and interpret

$$R_T(x)=R\int_0^T e^{-rt}\frac{x}{\sigma\sqrt{2\pi t^3}}\exp\!\left[-\frac{(x+\mu t)^2}{2\sigma^2t}\right]dt \tag{V5-01-02}$$

**Everyday explanation:** For a finite contract, sum the rebate over every possible first-hit time up to maturity.

**Math decoder:** T is expiry; t is the first-hit time; the factor after e^{-rt} is the first-hit density.

**Every intermediate step:** Step 1: the density is minus the derivative of survival. Step 2: each first hit at t pays R discounted by e^{-rt}. Step 3: integrate from zero to T. Step 4: let T grow to infinity to recover the preceding transform when r>0. Step 5: test r=0 against R times the first-hit CDF.

## Worked application: converting mathematics into a barrier price

1. **Write the contractual event first.** Specify the monitored observable, currency, knock-in/knock-out direction, equality convention, fixing schedule, rebate timing and settlement unit.

2. **Write the state process and measure.** Record drift, diffusion, correlations, jumps, discount factor, numeraire and the state variables needed to remember path history.

3. **Derive the alive domain.** Translate the barrier from the contractual observable to the state coordinates; do not assume it becomes a flat wall.

4. **Apply the exact mathematical object above.** Use a killed semigroup, first-hit transform, PDE with absorption, or a path simulation with continuous-monitoring correction as appropriate.

5. **Integrate the actual payoff.** For a terminal cashflow $g(X_T)$, **only when** the modeled state is Markov, the rate $r$ is deterministic and the killed transition density exists, the general template is:

$$V_0=e^{-rT}\int_D g(y)p^A(T,y\mid x)\,dy. \tag{DEV-01-06}$$

**Everyday explanation:** Add every surviving destination, multiply by the reward there, then discount the total back to today.

**Math decoder:** $V_0$ is today’s price; $r$ is deterministic continuously compounded interest; $D$ is the alive state domain; $p^A$ is the killed transition density; $g(y)$ is terminal payoff. With stochastic discounting or a path-dependent state, this formula must be replaced by the corresponding discounted joint-state expectation.

6. **Cross-check against a simpler model.** Remove one factor, set a correlation to zero, shrink vol-of-vol, or reduce a barrier to a known Brownian reflection case.

7. **Stress difficult parameter corners.** Test near-wall starts, small maturity, large maturity, very narrow corridors, almost singular correlation and boundary degeneracy.

## Independent validation and failure-mode checklist

- **Analytical:** prove boundary values, terminal limits, positivity for nonnegative claims and monotonicity only when contractual payoff ordering justifies it.
- **Numerical:** run at least three grid/step resolutions and compare independent methods, not just two settings of the same implementation.
- **Stochastic:** report confidence intervals, seeds, discretization bias and bridge treatment; simulation is not exact continuous monitoring merely because time steps are small.
- **Calibration:** identify the quote conventions, objective, weights, regularization, data date and whether parameters are identifiable.
- **Implementation:** test zero/negative rates, degenerate volatilities, barrier-at-spot, overflow/underflow and invalid correlation matrices.
- **Model risk:** explain what the chosen model does not imply about path distributions even if all vanilla prices fit.

## Secondary-school recap

A financial barrier is a rule about an entire journey. A formula that describes only the final destination cannot usually tell us whether the journey crossed a forbidden line. The methods in this chapter add the missing path information in different ways. The equations may look intimidating, but each is built from a small set of operations: adding, multiplying, taking a slope, measuring uncertainty and averaging many possible outcomes.

## Selected literature and attribution

- Abate and Whitt 1995 DOI 10.1287/ijoc.7.1.36
- Itkin and Muravey 2020 arXiv:2004.09591

### Bromwich inversion: poles are not branch cuts

Begin with $F(s)=1/(s+a)^2$ for $a>0$. Bromwich inversion is $f(t)=(2\pi i)^{-1}\int_{c-i\infty}^{c+i\infty}e^{st}F(s)ds$, $c>-a$. The integrand has a second-order pole at $-a$. Its residue is $[d(e^{st})/ds]_{s=-a}=te^{-at}$, so $f(t)=te^{-at}$ for $t>0$ after a justified left-contour closure. Independently integrate $\int_0^\infty te^{-(s+a)t}dt=1/(s+a)^2$ by parts: the two routes agree.

For $F(s)=s^{-1/2}$, choose the principal square root cut along the negative real axis. There is a **branch point**, not an isolated pole. Direct Gamma integration gives $\int_0^\infty e^{-st}t^{-1/2}/\sqrt\pi\,dt=s^{-1/2}$ for $\Re s>0$. On the two lips $s=-u\pm i0$, $F_+=-i/\sqrt u$ and $F_-=+i/\sqrt u$. Their jump produces a continuum integral, not a residue sum. A contour deformation must account for both lip orientations, small circle and distant arc. **Numerical route:** truncate the vertical Fourier-like integral, quantify frequency-tail error when integrable, and compare with $1/\sqrt{\pi t}$ at several $t$.

### Bromwich inversion, residues, poles and branch cuts


## Reader contract and assumptions

Every displayed equation below has an everyday-language explanation and a mathematical decoder. The derivation paragraphs give intermediate reasoning, but some deep theorem proofs and specialized production implementations remain outstanding. Symbols are locally defined, not silently imported from other chapters.

The key distinction throughout is between an exact model identity, an approximation requiring convergence analysis, a market convention, and an empirical calibration claim. These must never be confused.

## Core derivations

### 1. Complex inversion

$$f(t)=\frac1{2\pi i}\int_{c-i\infty}^{c+i\infty}e^{st}F(s)\,ds \tag{DEV-02-01}$$

**Everyday explanation:** An infinite collection of complex frequencies reconstructs the original time signal.

**Math decoder:** i²=-1, c is a vertical-line coordinate to the right of singularities, and F is the Laplace transform.

**Derivation, with the intermediate logic exposed:** Set s=c+iω, ds=i dω, giving f(t)=e^{ct}/(2π)∫_{-∞}^{∞}e^{iωt}F(c+iω)dω. This is Fourier inversion of e^{-ct}f(t).


### 2. Simple and repeated poles

$$\operatorname{Res}_{s=-a}\frac{e^{st}}{(s+a)^m}=\frac{t^{m-1}e^{-at}}{(m-1)!} \tag{DEV-02-02}$$

**Everyday explanation:** A repeated pole makes an exponential decay carry an extra power of time.

**Math decoder:** Res means residue, m is a positive integer pole order, a>0 is a decay rate.

**Derivation, with the intermediate logic exposed:** Use the order-m residue formula: derivative of order m-1 of e^{st}, divided by (m-1)!, evaluated at -a. Check m=1 gives exp(-at) and m=2 gives t exp(-at).


### 3. Branch of the square root

$$\sqrt{re^{i\theta}}=\sqrt r\,e^{i\theta/2},\quad -\pi<\theta<\pi \tag{DEV-02-03}$$

**Everyday explanation:** The square root has two possible signs; a branch cut chooses a consistent sheet.

**Math decoder:** r is modulus, θ is argument; principal branch excludes the negative real axis.

**Derivation, with the intermediate logic exposed:** On the upper side of the negative axis, sqrt(-u+i0)=i sqrt(u); below it, sqrt(-u-i0)=-i sqrt(u). Their discontinuity drives the branch-cut inversion integral.


### 4. Bromwich as real oscillatory quadrature

$$f(t)=\frac{e^{ct}}\pi\int_0^\infty\Re\{e^{i\omega t}F(c+i\omega)\}\,d\omega \tag{DEV-02-04}$$

**Everyday explanation:** The upper and lower halves of the contour pair up, leaving a real-valued oscillatory integral.

**Math decoder:** Re extracts the real part; ω is angular frequency; c controls exponential amplification.

**Derivation, with the intermediate logic exposed:** Assume F(conjugate(s))=conjugate(F(s)) for a real original f. Pair frequencies ω and -ω. Finite truncation creates ringing; too-large c magnifies roundoff.


### 5. Residues versus continuous spectrum

$$\frac1{s+\lambda_n}\xrightarrow{\mathcal L^{-1}}e^{-\lambda_n t} \tag{DEV-02-05}$$

**Everyday explanation:** Each isolated pole gives one decaying mode, whereas a branch cut generally represents a continuum of modes.

**Math decoder:** λ_n is a positive spectral decay rate; the arrow means inverse Laplace transform.

**Derivation, with the intermediate logic exposed:** For a finite interval the killed Laplacian has discrete eigenvalues λ_n. On the half-line the spectrum is continuous and the resolvent contains sqrt(s), so summing poles alone cannot reconstruct the answer.



## Worked example: an order-two pole

Take $F(s)=1/(s+2)^2$. A first-order pole would give $e^{-2t}$, but this one is second order. Expand $e^{st}$ about $s=-2$:

$$e^{st}=e^{-2t}\left[1+t(s+2)+\frac{t^2(s+2)^2}{2!}+\cdots\right].\tag{V2-02-01}$$

**Everyday explanation:** Near the pole, the exponential can be written as a constant plus a slope plus curvature and so on. The residue picks out exactly one coefficient.

**Math decoder:** $2!$ means $2\times1$; the dots mean higher powers; $s+2$ is the small distance from the pole.

Divide by $(s+2)^2$. The coefficient of $(s+2)^{-1}$ is $te^{-2t}$, so

$$\mathcal L^{-1}\left[\frac1{(s+2)^2}\right](t)=te^{-2t}.\tag{V2-02-02}$$

**Everyday explanation:** The extra factor $t$ makes the curve start at zero, rise, then decay. A repeated pole changes the *shape*, not just the decay speed.

**Math decoder:** $\mathcal L^{-1}$ is inverse Laplace transformation; $t$ is time; the exponential determines decay; the multiplying $t$ determines initial growth.

**Contour caution:** This residue calculation assumes a contour closure whose added arc vanishes. For branch points or functions growing in the wrong half-plane, the same shortcut fails. Always write down the contour, its orientation, and every singularity it crosses.


### Derive the real Bromwich quadrature and its truncation error

#### Step 1: why the next equation follows

$$f(t)=\frac{e^{ct}}{2\pi}\int_{-\infty}^{\infty}e^{i\omega t}F(c+i\omega)\,d\omega \tag{V3-02-01}$$

**Everyday explanation:** The complex vertical line is really an ordinary Fourier integral after we shift the real part.

**Math decoder:** omega is real frequency; c is the chosen vertical contour; F is the Laplace transform.

**Intermediate mathematical steps:** Set s=c+i omega and ds=i d omega in the Bromwich formula. Cancel i from numerator and denominator.

#### Step 2: why the next equation follows

$$f_\Omega(t)=\frac{e^{ct}}\pi\int_0^\Omega\Re[e^{i\omega t}F(c+i\omega)]\,d\omega \tag{V3-02-02}$$

**Everyday explanation:** A computer can only sum a finite band of frequencies; missing high frequencies create truncation error.

**Math decoder:** Omega is maximum sampled frequency; Re means real part.

**Intermediate mathematical steps:** Pair positive and negative frequencies using F(conjugate s)=conjugate F(s). Replace infinity by Omega; the omitted tail is an explicit error source.

#### Step 3: why the next equation follows

$$|f(t)-f_\Omega(t)|\le\frac{e^{ct}}\pi\int_\Omega^\infty|F(c+i\omega)|\,d\omega \tag{V3-02-03}$$

**Everyday explanation:** The remaining error cannot exceed the sum of magnitudes of the missing contributions, when that sum is finite.

**Math decoder:** Absolute bars mean magnitude; the inequality requires absolute integrability along the contour.

**Intermediate mathematical steps:** Subtract truncated from full inversion and apply the triangle inequality to the remaining integral. If the absolute integral diverges, this bound is unusable even if oscillatory inversion converges.

**Cross-check and scope:** The identities in this sequence are model-specific. Before pricing a new contract, verify the measure, initial and boundary conditions, existence of the required expectations, and the payoff currency. Where a theorem is invoked, its full hypotheses and proof remain a separate completion requirement.


## Contour orientation and the missing arc

**A picture before the algebra.** A contour integral is a journey around a region in the complex plane. The residue theorem works only if we account for the direction of travel and prove that the added distant arc contributes nothing.

### Derivation, line by line in words

Start from $F(s)=1/(s+a)$, $a>0$, and invert for $t>0$. The Bromwich line runs upward at $\Re s=c>-a$. Close to the left with a contour whose positive orientation is counterclockwise (upward Bromwich line followed by the left-hand return arc). Verify the large-arc contribution vanishes for the specified integrand and t>0. The residue at $s=-a$ of $e^{st}/(s+a)$ equals $e^{-at}$. On the distant left arc, $e^{st}$ suppresses contributions except near the imaginary endpoints; a contour-specific decay estimate controls the limit; Jordan’s lemma cannot be invoked blindly at the endpoints or for arbitrary transformed payoffs. For $t<0$ the contour cannot be closed in the same direction. The inversion statement concerns causal $t>0$.

**Math decoder and intuition checkpoint.** The model state is the quantity whose future we track. A generator describes the local average change of functions of that state. A transform trades time or space for an algebraic parameter. An absorbing boundary removes paths on their first forbidden crossing. A conditional expectation averages only over paths consistent with stated information. In every case, read the equation together with its domain, probability measure and initial or terminal condition.

**What would invalidate the shortcut?** Never close a contour simply because a diagram looks convenient. Poles, branch cuts, large-arc growth and orientation determine which deformation is legal.

**Self-test for the reader:** (1) identify the state and its units; (2) explain why the payoff depends on the full path; (3) identify the exact boundary or stopping rule; (4) reproduce the derivation on paper; (5) recover a known simpler limit; (6) explain what additional data or theorem would be required for a market calibration.


## A branch-cut inversion worked from both lips

### Step 1. Derive and interpret

$$\sqrt{-u+i0}=i\sqrt u,\qquad\sqrt{-u-i0}=-i\sqrt u\quad(u>0) \tag{V5-02-01}$$

**Everyday explanation:** Approaching the negative axis from above and below produces opposite square roots. That difference is why a branch cut contributes to contour inversion.

**Math decoder:** u is a positive distance along the negative real axis; i is the imaginary unit; +i0 and -i0 mean approach from above and below.

**Every intermediate step:** Step 1: write -u+i0 as u exp(i pi) and -u-i0 as u exp(-i pi). Step 2: halve each argument on the principal branch. Step 3: evaluate exp(±i pi/2)=±i. Step 4: when deforming a contour, keep both lip integrals and their opposite orientations.

### Step 2. Derive and interpret

$$\mathcal L^{-1}[s^{-1/2}](t)=\frac1{\sqrt{\pi t}} \tag{V5-02-02}$$

**Everyday explanation:** The simplest square-root transform already needs a branch contribution rather than an isolated pole.

**Math decoder:** s^{-1/2} means one over the principal square root; t is positive time; pi is the circle constant.

**Every intermediate step:** Step 1: for real s>0, integrate t^{-1/2}exp(-st) using z=st. Step 2: obtain s^{-1/2}Gamma(1/2). Step 3: Gamma(1/2)=sqrt(pi). Step 4: divide by sqrt(pi). Step 5: analytic continuation fixes the principal branch for complex s in the right half-plane.

## Worked application: converting mathematics into a barrier price

1. **Write the contractual event first.** Specify the monitored observable, currency, knock-in/knock-out direction, equality convention, fixing schedule, rebate timing and settlement unit.

2. **Write the state process and measure.** Record drift, diffusion, correlations, jumps, discount factor, numeraire and the state variables needed to remember path history.

3. **Derive the alive domain.** Translate the barrier from the contractual observable to the state coordinates; do not assume it becomes a flat wall.

4. **Apply the exact mathematical object above.** Use a killed semigroup, first-hit transform, PDE with absorption, or a path simulation with continuous-monitoring correction as appropriate.

5. **Integrate the actual payoff.** For a terminal cashflow $g(X_T)$, **only when** the modeled state is Markov, the rate $r$ is deterministic and the killed transition density exists, the general template is:

$$V_0=e^{-rT}\int_D g(y)p^A(T,y\mid x)\,dy. \tag{DEV-02-06}$$

**Everyday explanation:** Add every surviving destination, multiply by the reward there, then discount the total back to today.

**Math decoder:** $V_0$ is today’s price; $r$ is deterministic continuously compounded interest; $D$ is the alive state domain; $p^A$ is the killed transition density; $g(y)$ is terminal payoff. With stochastic discounting or a path-dependent state, this formula must be replaced by the corresponding discounted joint-state expectation.

6. **Cross-check against a simpler model.** Remove one factor, set a correlation to zero, shrink vol-of-vol, or reduce a barrier to a known Brownian reflection case.

7. **Stress difficult parameter corners.** Test near-wall starts, small maturity, large maturity, very narrow corridors, almost singular correlation and boundary degeneracy.

## Independent validation and failure-mode checklist

- **Analytical:** prove boundary values, terminal limits, positivity for nonnegative claims and monotonicity only when contractual payoff ordering justifies it.
- **Numerical:** run at least three grid/step resolutions and compare independent methods, not just two settings of the same implementation.
- **Stochastic:** report confidence intervals, seeds, discretization bias and bridge treatment; simulation is not exact continuous monitoring merely because time steps are small.
- **Calibration:** identify the quote conventions, objective, weights, regularization, data date and whether parameters are identifiable.
- **Implementation:** test zero/negative rates, degenerate volatilities, barrier-at-spot, overflow/underflow and invalid correlation matrices.
- **Model risk:** explain what the chosen model does not imply about path distributions even if all vanilla prices fit.

## Secondary-school recap

A financial barrier is a rule about an entire journey. A formula that describes only the final destination cannot usually tell us whether the journey crossed a forbidden line. The methods in this chapter add the missing path information in different ways. The equations may look intimidating, but each is built from a small set of operations: adding, multiplying, taking a slope, measuring uncertainty and averaging many possible outcomes.

## Selected literature and attribution

- Abate and Whitt 1995 DOI 10.1287/ijoc.7.1.36

### Wiener–Hopf: why an exponential alarm helps

Let $X_t=\sigma W_t$ and stop at an independent exponential time $e_q$ of rate $q>0$. Conditioning on the alarm time gives $\mathbb E[e^{izX_{e_q}}]=\int_0^\infty qe^{-qt}e^{-\sigma^2z^2t/2}dt=q/(q+\sigma^2z^2/2)$. Put $a=\sqrt{2q}/\sigma$ and factor:

$$\frac{q}{q+\sigma^2z^2/2}=\frac{a}{a-iz}\frac{a}{a+iz}.$$

The first factor is the characteristic function of a positive exponential random variable and the second of its negative. The Wiener–Hopf theorem identifies these with the running maximum $M_{e_q}$ and the drawdown $X_{e_q}-M_{e_q}$, **independent at the exponential time**. This independence is not generally true at fixed $T$. For a ceiling $h>0$, $\Pr(M_{e_q}\ge h)=e^{-ah}$. Conditioning on the first hitting time $\tau_h$ yields $\mathbb E[e^{-q\tau_h}]=e^{-h\sqrt{2q}/\sigma}$. Invert in $q$ to recover $\Pr(\tau_h\le T)=2\Phi[-h/(\sigma\sqrt T)]$. For a jump process, the same idea requires its Lévy exponent, valid factorization, overshoot treatment and numerical inversion; Brownian formulas cannot simply be reused.

### Wiener–Hopf factorization and extrema


## Reader contract and assumptions

Every displayed equation below has an everyday-language explanation and a mathematical decoder. The derivation paragraphs give intermediate reasoning, but some deep theorem proofs and specialized production implementations remain outstanding. Symbols are locally defined, not silently imported from other chapters.

The key distinction throughout is between an exact model identity, an approximation requiring convergence analysis, a market convention, and an empirical calibration claim. These must never be confused.

## Core derivations

### 1. Running maximum and drawdown

$$M_t=\sup_{0\le u\le t}X_u,\qquad D_t=X_t-M_t\le0 \tag{DEV-03-01}$$

**Everyday explanation:** A walker may finish below the highest place visited; a barrier cares about the highest place, not just the finish.

**Math decoder:** M is the running maximum, D is drawdown, sup means highest value.

**Derivation, with the intermediate logic exposed:** For any path X_t=M_t+(X_t-M_t). This identity is algebraic; independence of the two pieces is not generally true at fixed time.


### 2. Exponential random horizon

$$\mathbb E[e^{izX_{e_q}}]=\int_0^\infty qe^{-qt}e^{-t\Psi(z)}dt=\frac q{q+\Psi(z)} \tag{DEV-03-02}$$

**Everyday explanation:** Stopping at a random memoryless alarm makes the time integral a simple fraction.

**Math decoder:** e_q is independent exponential time with rate q, Ψ is the Lévy characteristic exponent, z is Fourier frequency.

**Derivation, with the intermediate logic exposed:** Condition on e_q=t, use its density q exp(-qt), then integrate the exponential for Re(q+Ψ)>0.


### 3. Wiener–Hopf identity

$$\frac q{q+\Psi(z)}=\Phi_q^+(z)\Phi_q^-(z) \tag{DEV-03-03}$$

**Everyday explanation:** The terminal displacement splits into an upward record and the drop from that record at the exponential alarm.

**Math decoder:** Φ+ is the characteristic function of the maximum at e_q; Φ- is that of X_{e_q}-M_{e_q}.

**Derivation, with the intermediate logic exposed:** The Lévy Wiener–Hopf theorem gives independence of the supremum and terminal-minus-supremum at an independent exponential time. The equality is a theorem with hypotheses, not a consequence of the elementary path decomposition alone.


### 4. Brownian maximum at exponential time

$$\Pr(M_{e_q}\ge h)=\exp(-h\sqrt{2q}/\sigma),\quad h\ge0 \tag{DEV-03-04}$$

**Everyday explanation:** A higher ceiling is exponentially less likely to be reached before the random alarm rings.

**Math decoder:** h is height above starting point, σ is Brownian scale, q is alarm rate.

**Derivation, with the intermediate logic exposed:** The event M_{e_q}≥h is τ_h≤e_q. Condition on τ_h to obtain E[exp(-qτ_h)]. Solve (σ²/2)F″=qF with F(h)=1 and boundedness to obtain the exponential.


### 5. Fixed-time barrier from the transformed answer

$$\int_0^\infty e^{-qt}\Pr(M_t<h)\,dt=\frac1q\left(1-e^{-h\sqrt{2q}/\sigma}\right) \tag{DEV-03-05}$$

**Everyday explanation:** The exponential-clock answer still needs time inversion before it becomes a fixed-maturity barrier probability.

**Math decoder:** q is the Laplace rate and h is the barrier height.

**Derivation, with the intermediate logic exposed:** Integrate Pr(M_{e_q}<h)=∫q exp(-qt)Pr(M_t<h)dt; divide by q. Invert in q and compare with the Brownian reflection result 2Φ(h/(σ sqrt(t)))-1.



## Worked example: Brownian Wiener–Hopf factorization

Let $X_t=\sigma W_t$ and stop at an independent exponential time of rate $q$. Its characteristic function is $q/(q+\sigma^2z^2/2)$. Put $a=\sqrt{2q}/\sigma$. Then

$$\frac{q}{q+\sigma^2z^2/2}=\frac{a^2}{a^2+z^2}=\frac{a}{a-iz}\frac{a}{a+iz}.\tag{V2-03-01}$$

**Everyday explanation:** One symmetric fraction breaks into two mirror-image fractions, one for upward records and one for downward drawdowns.

**Math decoder:** $z$ is Fourier frequency; $i^2=-1$; $a$ is the exponential rate of the maximum and of the negative drawdown.

If $Y\sim\mathrm{Exp}(a)$, direct integration yields $\mathbb E[e^{izY}]=a/(a-iz)$, while $-Y$ has characteristic function $a/(a+iz)$. Therefore the factorization is precisely the distributional decomposition of maximum and terminal drawdown at exponential time.

**Everyday explanation:** Both pieces have the same exponential size distribution, but one points upward and the other downward.

**Math decoder:** $\mathrm{Exp}(a)$ means a nonnegative random variable with density $ae^{-ay}$; its negative is nonpositive. The independence of the two factors follows from the Wiener–Hopf theorem, not from merely multiplying fractions.


### From Brownian maximum to a fixed-time barrier

#### Step 1: why the next equation follows

$$\int_0^\infty e^{-qt}\Pr(M_t\ge h)dt=\frac1q e^{-h\sqrt{2q}/\sigma} \tag{V3-03-01}$$

**Everyday explanation:** The alarm-clock probability is the Laplace transform of the chance that the ceiling has already been reached.

**Math decoder:** M_t is running maximum; h is ceiling; q is exponential-clock rate.

**Intermediate mathematical steps:** Use P(M_{e_q}>=h)=int_0^infty q exp(-qt)P(M_t>=h)dt and divide by q.

#### Step 2: why the next equation follows

$$\Pr(M_t\ge h)=2\Phi\left(-\frac{h}{\sigma\sqrt t}\right) \tag{V3-03-02}$$

**Everyday explanation:** For Brownian motion, hitting the upper wall by time t is twice the chance of ending beyond it.

**Math decoder:** Phi is normal CDF; sigma sqrt(t) is the standard deviation of Brownian displacement.

**Intermediate mathematical steps:** Invert the preceding transform using the first-hit density, or reflect every path crossing h into a path ending above h.

#### Step 3: why the next equation follows

$$\mathbb E[e^{-q\tau_h}]=e^{-h\sqrt{2q}/\sigma} \tag{V3-03-03}$$

**Everyday explanation:** Two routes, reflection and exponential-time Wiener-Hopf, give the same first-hit transform.

**Math decoder:** tau_h is first upper-wall hit; q is Laplace rate.

**Intermediate mathematical steps:** Condition on tau_h and the independent exponential clock. P(e_q>=tau_h|tau_h)=exp(-q tau_h); average over tau_h.

**Cross-check and scope:** The identities in this sequence are model-specific. Before pricing a new contract, verify the measure, initial and boundary conditions, existence of the required expectations, and the payoff currency. Where a theorem is invoked, its full hypotheses and proof remain a separate completion requirement.


## What factorization does and does not buy us

**A picture before the algebra.** A hiker’s highest altitude and the distance fallen from that record are special random quantities. Wiener–Hopf is powerful because an exponential random stopping time makes their transforms factor.

### Derivation, line by line in words

For zero-drift Brownian motion, $\Psi(z)=\sigma^2z^2/2$ and $q/(q+\Psi(z))=a^2/(a^2+z^2)$, $a=\sqrt{2q}/\sigma$. Factor the denominator as $(a-iz)(a+iz)$. The factors $a/(a-iz)$ and $a/(a+iz)$ are the characteristic functions of positive and negative exponential variables. The Wiener–Hopf theorem identifies these with the maximum and terminal-minus-maximum at an independent exponential time. The factorization is in distribution, not a pathwise decomposition into independent variables at every deterministic maturity. For fixed maturity, invert the exponential-time Laplace transform in q, with the correct normalization by q. For jumps, overshoot distributions and regularity of the boundary must be handled explicitly.

**Math decoder and intuition checkpoint.** The model state is the quantity whose future we track. A generator describes the local average change of functions of that state. A transform trades time or space for an algebraic parameter. An absorbing boundary removes paths on their first forbidden crossing. A conditional expectation averages only over paths consistent with stated information. In every case, read the equation together with its domain, probability measure and initial or terminal condition.

**What would invalidate the shortcut?** The factorization is not a closed-form fixed-maturity barrier price, and the maximum is not independent of the terminal price at an arbitrary deterministic time.

**Self-test for the reader:** (1) identify the state and its units; (2) explain why the payoff depends on the full path; (3) identify the exact boundary or stopping rule; (4) reproduce the derivation on paper; (5) recover a known simpler limit; (6) explain what additional data or theorem would be required for a market calibration.


## The exponential clock as a Laplace-transform machine

### Step 1. Derive and interpret

$$\Pr(\tau_h<e_q)=\mathbb E[e^{-q\tau_h};\tau_h<\infty] \tag{V5-03-01}$$

**Everyday explanation:** A random alarm that rings at rate q turns a first-hit time into a Laplace transform automatically.

**Math decoder:** tau_h is first upper hit, e_q is independent exponential alarm, q is alarm rate.

**Every intermediate step:** Step 1: condition on tau_h=t. Step 2: the chance the independent alarm has not rung is exp(-qt). Step 3: average over finite hitting times. Step 4: the result is the Laplace transform of the first-hit distribution.

### Step 2. Derive and interpret

$$\Phi_q^+(z)=\frac{a}{a-iz},\qquad \Phi_q^-(z)=\frac{a}{a+iz},\quad a=\frac{\sqrt{2q}}\sigma \tag{V5-03-02}$$

**Everyday explanation:** For driftless Brownian motion, the maximum and the downward drawdown at exponential time have mirror-image exponential transforms.

**Math decoder:** z is Fourier frequency; a is an exponential rate; plus and minus identify the upward maximum and nonpositive drawdown.

**Every intermediate step:** Step 1: the Brownian exponent is Psi(z)=sigma²z²/2. Step 2: q/(q+Psi)=a²/(a²+z²). Step 3: factor a²+z²=(a-iz)(a+iz). Step 4: identify the two factors as transforms of positive and negative exponential distributions. Step 5: invoke Wiener-Hopf for the independence assertion.

## Worked application: converting mathematics into a barrier price

1. **Write the contractual event first.** Specify the monitored observable, currency, knock-in/knock-out direction, equality convention, fixing schedule, rebate timing and settlement unit.

2. **Write the state process and measure.** Record drift, diffusion, correlations, jumps, discount factor, numeraire and the state variables needed to remember path history.

3. **Derive the alive domain.** Translate the barrier from the contractual observable to the state coordinates; do not assume it becomes a flat wall.

4. **Apply the exact mathematical object above.** Use a killed semigroup, first-hit transform, PDE with absorption, or a path simulation with continuous-monitoring correction as appropriate.

5. **Integrate the actual payoff.** For a terminal cashflow $g(X_T)$, **only when** the modeled state is Markov, the rate $r$ is deterministic and the killed transition density exists, the general template is:

$$V_0=e^{-rT}\int_D g(y)p^A(T,y\mid x)\,dy. \tag{DEV-03-06}$$

**Everyday explanation:** Add every surviving destination, multiply by the reward there, then discount the total back to today.

**Math decoder:** $V_0$ is today’s price; $r$ is deterministic continuously compounded interest; $D$ is the alive state domain; $p^A$ is the killed transition density; $g(y)$ is terminal payoff. With stochastic discounting or a path-dependent state, this formula must be replaced by the corresponding discounted joint-state expectation.

6. **Cross-check against a simpler model.** Remove one factor, set a correlation to zero, shrink vol-of-vol, or reduce a barrier to a known Brownian reflection case.

7. **Stress difficult parameter corners.** Test near-wall starts, small maturity, large maturity, very narrow corridors, almost singular correlation and boundary degeneracy.

## Independent validation and failure-mode checklist

- **Analytical:** prove boundary values, terminal limits, positivity for nonnegative claims and monotonicity only when contractual payoff ordering justifies it.
- **Numerical:** run at least three grid/step resolutions and compare independent methods, not just two settings of the same implementation.
- **Stochastic:** report confidence intervals, seeds, discretization bias and bridge treatment; simulation is not exact continuous monitoring merely because time steps are small.
- **Calibration:** identify the quote conventions, objective, weights, regularization, data date and whether parameters are identifiable.
- **Implementation:** test zero/negative rates, degenerate volatilities, barrier-at-spot, overflow/underflow and invalid correlation matrices.
- **Model risk:** explain what the chosen model does not imply about path distributions even if all vanilla prices fit.

## Secondary-school recap

A financial barrier is a rule about an entire journey. A formula that describes only the final destination cannot usually tell us whether the journey crossed a forbidden line. The methods in this chapter add the missing path information in different ways. The equations may look intimidating, but each is built from a small set of operations: adding, multiplying, taking a slope, measuring uncertainty and averaging many possible outcomes.

## Selected literature and attribution

- Boyarchenko and Levendorskii 2002 DOI 10.1214/aoap/1037125863
- Boyarchenko and Levendorskii 2024 DOI 10.1142/S0219024924500079

### From a time-dependent question to an easier equation

Suppose we want the chance of surviving a barrier for many maturities $t$. Rather than solve the heat equation separately at each $t$, multiply its solution by $e^{-st}$ and integrate over $t\ge0$. This converts a time derivative into $s\widehat u-u(0)$, leaving an ordinary differential equation in the price coordinate. The absorbing condition remains zero at the wall. Only **after** solving that boundary problem do we invert the transform to recover a maturity-specific result.

### Two transforms, two kinds of singularity

The transform $F(s)=1/(s+2)^2$ has a repeated pole at $s=-2$; its inverse is $t e^{-2t}$. By contrast $F(s)=s^{-1/2}$ has a branch point at zero and its inverse is $1/\sqrt{\pi t}$. A pole contributes a residue; a branch cut requires integrating the difference between its two sides. Treating the second example as a simple residue would omit the entire answer.

### Why the random alarm is not the contract expiry

Suppose a process is observed until an independent random alarm whose waiting time is exponential with rate $q$. The probability of hitting a ceiling before the alarm equals $\mathbb E[e^{-q\tau_h}\mathbf1_{\{\tau_h<\infty\}}]$. This is a transform of the hitting-time distribution, not the probability of hitting by a fixed date such as one year. To price a one-year contract we must invert the time transform and apply the actual payoff and discounting convention.

### 23.7 From Gaussian convolution to an actual FFT pricer

Let $g(y)=(He^y-K)^+$ for $y>0$ and $g(y)=0$ otherwise. Define the *unrestricted* payoff expectation for any starting log-distance $z$:

$$F_T(z)=\int_{-\infty}^{\infty}g(y)\,p_\mu(T,y\mid z)\,dy.$$

Because $p_\mu(T,y\mid z)$ depends on $y-z$, this is a convolution or cross-correlation. Define $k(u)=p_\mu(T,-u\mid0)$; then $F_T(z)=\int g(y)k(z-y)dy$. On a uniform grid $z_i=z_{\min}+ih$, approximate it by

$$F_T(z_i)\approx h\sum_j g(z_j)k(z_i-z_j).$$

The discrete convolution theorem says $\operatorname{DFT}(a*b)=\operatorname{DFT}(a)\operatorname{DFT}(b)$; thus FFT evaluates all grid values at once. **But a DFT is periodic:** pad the arrays so circular wraparound does not introduce false prices. The Gaussian kernel's sign must be checked against the drift.

Now use the exact single-barrier image identity:

$$\boxed{V_0=e^{-rT}\left[F_T(x)-e^{-2\mu x/\sigma^2}F_T(-x)\right].}$$

The reflected starting point $-x$ is a *mathematical image*, not a possible living spot state. Both unrestricted convolutions can be computed by FFT, and their weighted difference enforces continuous monitoring at the analytical-kernel level. Grid sampling, finite-domain truncation and interpolation still introduce numerical errors. Compare against direct `quad`, not against another FFT setting alone.

### 23.8 The bridge to contour integration: why transform time at all?

A barrier option needs a **killed transition density**: the probability of finishing somewhere without ever touching the forbidden wall. For Brownian log-price this density solves a heat equation on $y>0$ with a zero boundary at $y=0$. Direct Gaussian images solve it in this special case, but in more complicated problems it can be easier to solve an equation with *no time derivative*.

Let $D=\sigma^2/2$ and first remove drift. The killed kernel obeys

$$\partial_t p=D\partial_{yy}p,\quad p(t,0\mid x)=0,\quad p(0,y\mid x)=\delta(y-x).$$

Take its Laplace transform in maturity:

$$G_s(x,y)=\int_0^\infty e^{-st}p(t,y\mid x)dt.$$

Integration by parts changes $\partial_t p$ into $sG_s-\delta(y-x)$. Therefore

$$\boxed{(s-D\partial_{yy})G_s(x,y)=\delta(y-x),\quad G_s(x,0)=0.}$$

We have turned a two-variable time-evolution PDE into an ODE in $y$ for each chosen complex $s$. Solve away from the source: $G''=(s/D)G$. Write $k=\sqrt{s/D}$ with $\Re k>0$. Decay at infinity, continuity at $y=x$, and the derivative jump $-D[G_y(x+)-G_y(x-)]=1$ give

$$\boxed{G_s(x,y)=\frac{e^{-k|x-y|}-e^{-k(x+y)}}{2Dk}.}$$

The negative exponential is the image term: it makes $G_s(x,0)=0$. **That is why a barrier appears in contour mathematics:** the wall determines the boundary conditions of the resolvent that we must invert. See Appendix I for every prerequisite and the inversion steps.

### 23.9 One contract, three calculations and a contour benchmark

Use $S_0=100$, $H=80$, $K=100$, $r=0.05$, $q=0$, $\sigma=0.20$, $T=1$ and zero rebate, with continuous monitoring. Define $x=\log(100/80)$, $a=\log(100/80)$, $\mu=0.03$, and $D=0.02$. The direct integral is

$$V_0=e^{-0.05}\int_a^\infty(80e^y-100)p^A(1,y\mid x)dy.$$

For a drifted Brownian log-price, the maturity-Laplace transform of the killed density is

$$G_s^\mu(x,y)=e^{\mu(y-x)/(2D)}\frac{e^{-k|x-y|}-e^{-k(x+y)}}{2Dk},\qquad k=\sqrt{\frac{s+\mu^2/(4D)}{D}}.$$

Because this benchmark has $a=x$, all in-the-money destinations satisfy $y\ge x$, simplifying the transformed *undiscounted* payoff expectation to

$$\widehat U(s)=\frac{e^{-\mu x/(2D)}\sinh(kx)}{Dk}\left[\frac{80e^{(b+1)a}}{-b-1}-\frac{100e^{ba}}{-b}\right],\qquad b=\frac{\mu}{2D}-k.$$

This integral expression initially requires $\Re b<-1$; the inversion algorithms use its analytic continuation with consistent square-root branches. The original option price is $V_0=e^{-rT}\mathcal L^{-1}[\widehat U](T)$. The contour inversion is not a new financial payoff: it is another numerical way of evaluating **the same stopped expectation**.

**Executed numerical comparison (see companion benchmark script):** analytical reflection $10.351345201185$; adaptive direct quadrature $10.351345201185$; FFT on 32,769 points $10.351344394974$; de Hoog and Talbot numerical Laplace inversions both $10.351345201185$. The two inversion algorithms and direct quadrature agree with the analytical reference at roughly floating-point precision for this test; FFT has about $8.1\times10^{-7}$ absolute error. This is a single benchmark, not proof of universal convergence.



### 23.10 Transform connections to model-specific derivations

For full model-specific derivations, first read Chapters 14 (SABR), 15 (Heston/Bates), 19–20 (short rates), 25 (HJM/Cheyette), and 26 (Parisian clocks). The following are independent transform-focused cross-checks, not replacement primary derivations. Each worked problem begins with a familiar operation, makes every intermediate assumption explicit, and ends with a test that can be reproduced. The original research results and their attribution remain in their respective chapters and Appendix H. These are *teaching derivations*, not assertions that the companion code implements all the methods.

#### 23.10.1 Laplace inversion, repeated poles and the half-line barrier

**The school-maths starting point.** We know that $\int_0^\infty e^{-st}dt=1/s$ for $s>0$. Differentiate with respect to $s$ under the integral sign:

$$-\int_0^\infty t e^{-st}dt=-\frac1{s^2},\qquad \mathcal L\{te^{-at}\}(s)=\frac1{(s+a)^2}.$$

This already explains a repeated pole. To invert $F(s)=1/(s+a)^2$, multiply by $e^{st}$ and expand near $s=-a$: with $z=s+a$, $e^{st}/(s+a)^2=e^{-at}(1+tz+O(z^2))/z^2$. The coefficient of $1/z$ is $te^{-at}$, the residue. The inverse is therefore $te^{-at}$ when the Bromwich contour can be closed to the left and its added arc vanishes. **The derivative of an exponential and the residue calculation agree.**

Now apply the same idea to a wall. For Brownian motion $dX=\sqrt{2D}\,dW$ on $x>0$, killed at zero, the density solves

$$p_t=D p_{yy},\quad p(t,0\mid x)=0,\quad p(0,y\mid x)=\delta(y-x).$$

Transform maturity: $G_s(x,y)=\int_0^\infty e^{-st}p(t,y\mid x)dt$. Integration by parts in $t$ yields

$$(s-D\partial_{yy})G_s(x,y)=\delta(y-x).$$

Away from $y=x$, solve $G''=(s/D)G$. Put $k=\sqrt{s/D}$ with $\Re k>0$. On $0<y<x$, the wall forces $G=A\sinh(ky)$; on $y>x$, decay forces $G=Be^{-ky}$. Continuity at $x$ gives $A\sinh(kx)=Be^{-kx}$. Integrating the differential equation across $x$ gives $-D[G_y(x+)-G_y(x-)]=1$. Solving these two linear equations produces

$$\boxed{G_s(x,y)=\frac{e^{-k|x-y|}-e^{-k(x+y)}}{2Dk}.}$$

The second exponential is not decoration: at $y=0$ it cancels the first. Use the elementary Laplace pair

$$\mathcal L^{-1}\left\{\frac{e^{-a\sqrt{s}}}{\sqrt{s}}\right\}(t)=\frac{e^{-a^2/(4t)}}{\sqrt{\pi t}},\quad a\ge0,$$

to invert both terms. We recover the reflected Gaussian killed density

$$\boxed{p(t,y\mid x)=\frac{e^{-(y-x)^2/(4Dt)}-e^{-(y+x)^2/(4Dt)}}{\sqrt{4\pi Dt}}.}$$

**Everyday decoder:** $D$ is half the variance rate, $x$ today's distance above the wall, $y$ tomorrow's distance, $s$ the mathematical transform parameter, and $k$ the inverse decay length. A Green function is the answer to a point-source problem. **Check:** the density is zero at $y=0$, nonnegative for $x,y>0$, and its integral is the probability of surviving. **Scope:** the square-root branch and decay condition matter; a generic stochastic-volatility barrier does not inherit this Gaussian image.

#### 23.10.2 Wiener–Hopf: why a random alarm simplifies the maximum

Let $X_t=\sigma W_t$ and $M_t=\sup_{0\le u\le t}X_u$. Introduce an independent exponential alarm $e_q$ with rate $q>0$, so $\Pr(e_q>t)=e^{-qt}$. Conditioning on the alarm time gives

$$\mathbb E[e^{izX_{e_q}}]=\int_0^\infty q e^{-qt}\mathbb E[e^{izX_t}]dt=\int_0^\infty q e^{-(q+\sigma^2z^2/2)t}dt=\frac{q}{q+\sigma^2z^2/2}.$$

Set $a=\sqrt{2q}/\sigma$. Ordinary factorisation of a difference of squares gives

$$\boxed{\frac{a^2}{a^2+z^2}=\frac{a}{a-iz}\frac{a}{a+iz}.}$$

A positive exponential random variable $E\sim\mathrm{Exp}(a)$ has characteristic function $\mathbb E[e^{izE}]=a/(a-iz)$; its negative has $a/(a+iz)$. The Wiener–Hopf theorem identifies the two factors with $M_{e_q}$ and $X_{e_q}-M_{e_q}$, and supplies their **independence at the exponential time**. Factorisation of a fraction alone does *not* prove that independence.

The first factor gives $\Pr(M_{e_q}\ge h)=e^{-ah}$ for $h>0$. But the event $M_{e_q}\ge h$ is exactly $\tau_h\le e_q$, where $\tau_h$ is the first time Brownian motion reaches $h$. Conditioning on $\tau_h$ instead gives

$$\Pr(\tau_h\le e_q)=\mathbb E[e^{-q\tau_h};\tau_h<\infty]=e^{-h\sqrt{2q}/\sigma}.$$

**Decoder:** $q$ is the alarm rate, *not* the discount rate unless we deliberately identify them; $z$ is Fourier frequency; $h$ is the upper barrier distance. **Why useful?** A difficult fixed-time maximum becomes a simple exponential at an independent random time. To price a fixed-maturity barrier, one must still invert in $q$. For jump processes the Lévy characteristic exponent replaces $\sigma^2z^2/2$ and overshoots matter. Do not apply the Brownian factors blindly.

#### 23.10.3 Heston and Bates: derive the generator, then explain the missing barrier

Under a domestic risk-neutral measure, Heston dynamics are

$$\frac{dS_t}{S_t}=(r-q)dt+\sqrt{v_t}\,dW_t^S,\qquad dv_t=\kappa(\theta-v_t)dt+\xi\sqrt{v_t}\,dW_t^v,$$

with $d\langle W^S,W^v\rangle_t=\rho dt$. Set $X=\log S$. Itô's lemma yields $dX=(r-q-v/2)dt+\sqrt v\,dW^S$. For a smooth function $f(x,v)$, the two-dimensional generator is

$$\mathcal Af=(r-q-v/2)f_x+\kappa(\theta-v)f_v+\frac v2f_{xx}+\rho\xi v f_{xv}+\frac{\xi^2v}{2}f_{vv}.$$

**Where does the mixed derivative come from?** Multiply the random parts: $dX\,dv=(\sqrt v)(\xi\sqrt v)\rho dt=\rho\xi vdt$. The two equal mixed Taylor terms combine into one full coefficient.

For a vanilla characteristic function, try $\phi(\tau,x,v;u)=\exp[iux+C(\tau,u)+D(\tau,u)v]$. Its derivatives are $\phi_x=iu\phi$, $\phi_{xx}=-u^2\phi$, $\phi_v=D\phi$, $\phi_{vv}=D^2\phi$, and $\phi_{xv}=iuD\phi$. Substituting into $\partial_\tau\phi=\mathcal A\phi$ and matching constant and $v$ terms gives

$$\boxed{C'=iu(r-q)+\kappa\theta D,\qquad D'=\frac{\xi^2}{2}D^2+(iu\rho\xi-\kappa)D-\frac{u^2+iu}{2},\quad C(0)=D(0)=0.}$$

**Why this does not price the barrier by itself:** a down-and-out contract requires $V(t,\log H,v)=0$ *for every admissible variance state*. The exponential-affine vanilla ansatz does not satisfy that absorbing condition. A two-state killed PDE or validated path/conditional method is still needed.

**Bates adds teleports.** If a jump multiplies spot by $e^J$ at Poisson rate $\lambda$, its mean proportional jump is $\kappa_J=\mathbb E[e^J-1]$. For $J\sim N(m_J,s_J^2)$, completing the square gives $\kappa_J=e^{m_J+s_J^2/2}-1$. The continuous drift must become $r-q-\lambda\kappa_J$ to offset average jumps. The jump generator for a test value $V(S,v)$ contains

$$\lambda\mathbb E_J[V(Se^J,v)-V(S,v)].$$

For a zero-rebate knockout, extend $V$ by zero when $Se^J\le H$: a jump that leaps over the wall kills the option even if it never lands exactly on it. **Checks:** setting $\lambda=0$ returns Heston; setting $\xi=0$ with constant initial $v=\theta$ returns Black–Scholes; the characteristic-function formula alone is not a continuously monitored barrier algorithm. **Rough volatility** replaces the Markovian variance evolution with a memory kernel, so a finite-dimensional variance-state PDE is not generally available without an approximation and a separate error study.

#### 23.10.4 HJM, Cheyette and the difference between curve fit and smile fit

Let $f(t,T)$ be the instantaneous forward rate for maturity $T$, and define a bond by $P(t,T)=\exp[-\int_t^T f(t,u)du]$. Under the money-market measure suppose

$$df(t,T)=\alpha(t,T)dt+\sigma_f(t,T)dW_t.$$

Set $A(t,T)=\int_t^T f(t,u)du$. The moving lower limit gives

$$dA=\left[-r_t+\int_t^T\alpha(t,u)du\right]dt+\left[\int_t^T\sigma_f(t,u)du\right]dW_t.$$

Define $\Sigma(t,T)=\int_t^T\sigma_f(t,u)du$. Since $P=e^{-A}$, Itô's lemma gives

$$\frac{dP}{P}=\left[r_t-\int_t^T\alpha(t,u)du+\frac12\Sigma(t,T)^2\right]dt-\Sigma(t,T)dW_t.$$

A discounted tradable bond must have drift $r_t$ under this numeraire. Hence $\int_t^T\alpha(t,u)du=\Sigma^2/2$. Differentiate with respect to maturity $T$ (ordinary chain/product rule):

$$\boxed{\alpha(t,T)=\sigma_f(t,T)\int_t^T\sigma_f(t,u)du.}$$

**That is the HJM drift restriction.** The volatility curve is an input; the no-arbitrage drift is *not* a free second input.

For one separable Cheyette specification, take $\sigma_f(t,T)=\sigma_r(t,x_t,y_t)e^{-a(T-t)}$ and $B_a(t,T)=(1-e^{-a(T-t)})/a$. One consistent money-market state normalization is

$$dx_t=(y_t-a x_t)dt+\sigma_r(t,x_t,y_t)dW_t,\qquad dy_t=[\sigma_r(t,x_t,y_t)^2-2ay_t]dt.$$

The bond reconstruction is

$$\boxed{P(t,T)=\frac{P(0,T)}{P(0,t)}\exp\left[-B_a(t,T)x_t-\frac12B_a(t,T)^2y_t\right].}$$

**Verify rather than memorize:** $B_a(t,t)=0$ implies $P(t,t)=1$. Also $\partial_t B_a(t,T)=-e^{-a(T-t)}$ at fixed $T$, and $\partial_TB_a(t,T)=e^{-a(T-t)}$ at fixed $t$; confusing these signs breaks bond dynamics. Apply Itô to the log bond: the Brownian term is $-B_a\sigma_r dW$, and the drift plus its Itô correction must recover $r_t$ under the stated normalization. The deterministic initial-curve ratio guarantees *curve fit* when the state starts at zero. It does **not** guarantee a fit to swaption volatility smiles or path-dependent rate barriers.

**School-level interpretation:** first choose how the forward curve wiggles; the bond-price no-arbitrage condition tells us how it must drift. Cheyette compresses an exponentially shaped family of forward-rate shocks into a small set of states, one tracking rate displacement and another tracking accumulated convexity. A barrier on a swap rate is a boundary in those states, not necessarily a flat line. **Decoder:** $a$ is mean-reversion speed; $x$ the short-rate displacement; $y$ the variance-convexity state; $B_a$ a duration loading. The formula is normalization-specific, and generalized/multifactor versions require their own derivations.

#### 23.10.5 Parisian clocks: derive the extra PDE dimension

A standard barrier asks *whether* the process ever touches the wall. A cumulative Parisian barrier asks *how long* it spends beyond the wall. Define $A_t=\int_0^t\mathbf1_{\{X_s<H\}}ds$. For a remaining-time value $u(\tau,x,a)$, with accumulated occupation $a$, take a tiny step $h$. During that step the clock advances approximately $h\mathbf1_{\{x<H\}}$. Taylor-expand the continuation value:

$$u(\tau-h,X_h,a+h\mathbf1_{\{x<H\}})\approx u-hu_\tau+u_x\Delta X+\frac12u_{xx}(\Delta X)^2+h\mathbf1_{\{x<H\}}u_a.$$

Taking conditional expectations, subtracting $u$ and dividing by $h$ gives, in the alive region,

$$\boxed{u_\tau=\mathcal A_xu+\mathbf1_{\{x<H\}}u_a-r u,}$$

where $\mathcal A_x$ is the diffusion generator. If knockout occurs when cumulative time reaches $d$, impose $u(\tau,x,d)=0$ for a zero-rebate contract. The terminal condition at $\tau=0$ is the surviving payoff. **Everyday explanation:** the extra derivative $u_a$ appears because the contract carries a stopwatch in addition to spot. Below the wall the stopwatch runs; above it pauses.

For a **consecutive** Parisian clock, the age resets upon recovery, so its state is *not* the same $A_t$. It requires an excursion-age state and an interface/reset rule at $H$. For two spells of 40 and 35 minutes, a 60-minute cumulative trigger fires during the second spell; a 60-minute consecutive trigger does not. **Check:** setting $d=0$ in a properly specified immediate-trigger limit should recover a standard absorbing barrier, subject to initial-state and equality conventions. Endpoint counting misses short excursions and is not exact continuous monitoring.

### 23.11 What was established and what still needs proof

| Topic | Established in this laboratory | Not established |
|---|---|---|
| Half-line resolvent | ODE, boundary, derivative jump and inverse image kernel | Universal stable contour quadrature |
| Wiener–Hopf | Brownian exponential-time factorization and hit transform | Fixed-time Lévy barrier price without inversion |
| Heston/Bates | Generator, Riccati coefficients and jump compensation | Exact general continuous-barrier algorithm |
| HJM/Cheyette | Drift restriction and a normalization-specific bond reconstruction | General smile calibration and all swap-rate boundary maps |
| Parisian | Cumulative-clock PDE state and event logic | Exact excursion-interface numerical scheme |

**Reader challenge:** Derive one boxed equation in each subsection without looking, state the measure and boundary, and explain what fails if the model changes. This is a stronger test than remembering the name of a transform or model.


# 24. LMM, RFR market models and factor reduction

### 🔍 Chapter Decoder: Jargon, Intuition & Mathematical Anatomy

#### Before the Jargon: Why Does This Idea Exist?

**Meet the idea in everyday life.** A single short rate cannot describe every twist in a yield curve. A market model instead follows many forward rates, like individual instruments in an orchestra. The same market shock may affect several instruments, so the model must encode correlations and the choice of measuring stick.

**Build it from what we already know.** Define each simple forward from a ratio of zero-coupon bonds. Under its natural forward measure it has a convenient drift; under a common terminal-bond measure it acquires covariance-driven drift. Overnight RFR compounding multiplies actual daily accrual factors, making the payoff depend on a sequence of realized rates. PCA approximates correlated movements using dominant factor directions.

**How it fits the earlier mathematics, and what changes.** Do not replace a compounded backward-looking RFR with one forward rate without checking fixing lags and conventions. Reducing the number of risk factors may simplify simulation but does not remove path-dependent barrier observation.


**The Big Picture (Plain-English Summary):**
Instead of one short rate, you evolve an entire curve of correlated forward rates; backward-looking overnight RFR compounding shrinks variance as the accrual period progresses, and PCA compresses dozens of rates into 2–3 factors. Building on Chapter 23, this chapter adds the next layer of mathematical or practical machinery. The goal is to connect the contractual question to a precise mathematical object without mistaking an approximation for an identity.

#### 1. New Jargon & Mathematical Dictionary
| Jargon / Symbol | Layman Intuition | Mathematical Definition & Role in This Chapter |
| :--- | :--- | :--- |
| **LIBOR / RFR Forward Market Model (LMM/FMM)** | LMM evolves correlated tenor forward rates under specified bond measures. | LMM evolves correlated tenor forward rates under specified bond measures. |
| **Terminal Measure Drift (QTN​)** | Terminal-measure drift compensates for a change of numeraire. | Terminal-measure drift compensates for a change of numeraire. |
| **Backward-Looking RFR Compounding** | Backward-looking RFR compounding multiplies realized overnight accrual factors. | Backward-looking RFR compounding multiplies realized overnight accrual factors. |
| **PCA Factor Reduction** | PCA retains dominant covariance eigenvectors as reduced rate factors. | PCA retains dominant covariance eigenvectors as reduced rate factors. |

#### 2. Step-by-Step Mathematical Demystification
- **Physical / Probabilistic Intuition:** Instead of one short rate, you evolve an entire curve of correlated forward rates; backward-looking overnight RFR compounding shrinks variance as the accrual period progresses, and PCA compresses dozens of rates into 2–3 factors.
- **Reading the Core Formula Left-to-Right:** Daily RFR accrual multiplies successive overnight growth factors; the forward-rate drift depends on which terminal bond is used as numeraire. Each delta_i is an accrual fraction.
- **The #1 Practitioner & Numerical Trap:** Do not treat backward-looking compounded overnight rates as one simple forward or mix natural-forward and terminal-measure drifts. PCA reduction must preserve barrier event geometry.

**Core mathematical anatomy (notation consistent with this chapter):**

$$
\begin{aligned}R_{\mathrm{comp}}&=\frac{\prod_i(1+\delta_iR_i)-1}{\sum_i\delta_i},\\dF_k&=\mu_k^{\mathrm{terminal}}F_k\,dt\\&\quad+F_k\sigma_k\,dW_k^{\mathrm{terminal}}.\end{aligned}
$$

**Symbol-by-symbol checkpoint:** Read every variable using the definitions in the dictionary above and the chapter below. Check the pricing measure, units, survival event, maturity and boundary conditions before reusing this equation in a different model.


The classical LIBOR market model remains mathematically important, but modern interest-rate contracts often reference compounded overnight rates. We must distinguish the stochastic *state model* from the contractual rate definition.

## 24.1 Derive a two-forward terminal-measure model

### 24.0A Two-forward LMM: why the earlier forward acquires drift

**Setup.** Consider tenor dates $T_0<T_1<T_2$ and year fraction $\delta_1=T_2-T_1$. The forward for $[T_1,T_2]$ is $L_1(t)$, defined by $1+\delta_1L_1(t)=P(t,T_1)/P(t,T_2)$. The earlier forward $L_0$ has its own natural measure associated with $P(t,T_1)$. For clarity assume lognormal forwards with constant volatilities $\sigma_0,\sigma_1$ and correlation $\rho$.

**Step 1, identify the tradable ratio.** Under the $T_2$-forward measure, $P(t,T_1)/P(t,T_2)=1+\delta_1L_1(t)$ is a martingale, so $dL_1=\sigma_1L_1dW_1^{T_2}$.

**Step 2, derive the density process for changing the numeraire.** Up to a constant normalization, the $T_1$-measure density relative to the $T_2$-measure is $Z_t=(1+\delta_1L_1(t))/(1+\delta_1L_1(0))$. Its Brownian volatility is $\lambda_t=\delta_1\sigma_1L_1(t)/(1+\delta_1L_1(t))$.

**Step 3, use Girsanov with a sign convention stated explicitly.** If $dZ_t/Z_t=\lambda_t dW_1^{T_2}$, then $dW_0^{T_1}=dW_0^{T_2}-\rho\lambda_tdt$. Since $dL_0=\sigma_0L_0dW_0^{T_1}$ in its natural measure, substituting yields

$$\boxed{\frac{dL_0}{L_0}=-\rho\sigma_0\sigma_1\frac{\delta_1L_1}{1+\delta_1L_1}\,dt+\sigma_0dW_0^{T_2}.}$$

**School-level intuition.** A forward rate is a fair game only when measured using the right bond as the measuring stick. Changing the bond changes which outcomes receive more weight. The covariance of the earlier rate with the later bond ratio creates the drift adjustment.

**Decoder.** $P(t,T)$ is a zero-coupon bond, $\delta_1$ the accrual fraction, $\rho$ the shock correlation, and $\lambda$ the numeraire-ratio volatility. **Checks:** drift vanishes when $\rho=0$, $\sigma_1=0$, or $\delta_1=0$; require $1+\delta_1L_1>0$. The derivation is for this specific two-forward tenor structure, not an arbitrary compounded RFR payoff or all LMM conventions.



Let $F_1,F_2$ be simple forward rates for consecutive accrual periods with year fractions $\delta_1,\delta_2$. Under the final bond numeraire, the last forward is driftless:

$$\frac{dF_2}{F_2}=\sigma_2dW_2. \tag{117}$$

**Plain English:** choosing the final bond as numeraire removes drift from the last forward. This is a measure-specific statement, not a claim that interest rates have zero expected movement in every measure.

For the earlier forward, the change of numeraire introduces a drift correction:

$$\boxed{\frac{dF_1}{F_1}=-\frac{\delta_2F_2}{1+\delta_2F_2}\sigma_1\sigma_2\rho\,dt+\sigma_1dW_1,\quad d\langle W_1,W_2\rangle_t=\rho dt.} \tag{118}$$

**Plain English:** $F_1$ depends on $F_2$ because its natural pricing measure differs from the final-bond measure. The fraction $\delta_2F_2/(1+\delta_2F_2)$ measures the effect of the later forward on the numeraire.

To simulate correlated Brownian increments, let independent $Z_1,Z_2\sim N(0,1)$ and use

$$\Delta W_2=\sqrt{\Delta t}Z_2,\qquad\Delta W_1=\sqrt{\Delta t}(\rho Z_2+\sqrt{1-\rho^2}Z_1). \tag{119}$$

**Plain English:** the shared $Z_2$ component creates the required correlation. `lmm_two_forward_mc` simulates this two-forward example with a barrier on $F_1$ and a frozen-volatility bridge correction. Its output is an **undiscounted terminal-measure payoff expectation**, not a fully specified swaption price.

## 24.2 RFR compounding changes the payoff

For overnight accrual factors $\delta_j$ and realized overnight rates $R_j$, a compounded rate over the period is

$$\boxed{R_{comp}=\frac{\prod_{j=1}^m(1+\delta_jR_j)-1}{\sum_{j=1}^m\delta_j}.} \tag{120}$$

**Plain English:** each day's interest is reinvested into the next day's accrual. This is path-dependent and cannot generally be replaced by one forward rate without specifying a projection and convexity convention. In practice, observation shifts, lookbacks, lockouts and payment lags may also matter.

## 24.3 Why brute-force quadrature explodes

For $d$ Gaussian factors and $n$ quadrature nodes per factor, tensor-product quadrature needs $n^d$ evaluations. For $n=20,d=10$, that is $20^{10}$ evaluations, far too many for routine pricing.

**Plain English:** quadrature is superb in one or two dimensions, but a naive grid becomes enormous when many independent risk factors are involved.

Possible reductions: PCA of the forward covariance matrix, conditional integration of selected factors, sparse-grid quadrature, randomized quasi-Monte Carlo and low-rank tensor representations. These are *architectural directions*, not implemented multi-factor production pricers in this edition.



### 24.4 Derive the terminal-measure drift sign

The natural measure for forward $F_1$ uses the bond maturing at its payment date, whereas the common terminal measure uses a later bond. Their numeraire ratio involves $1+\delta_2F_2$. By Girsanov's theorem, the Brownian drift changes by the covariance of the forward's diffusion with the logarithm of the numeraire ratio. The resulting drift under the terminal measure is negative when $\rho>0$ and $F_2>0$, yielding (118).

The denominator $1+\delta_2F_2$ must remain positive. A shifted or normal market model requires a different SDE and may need different state constraints. The `lmm_two_forward_mc` implementation uses a toy lognormal model with positive forwards and reports a terminal-measure expectation, not a discounted swaption premium.

### 24.5 PCA and conditional quadrature step by step

For a vector of correlated forward shocks, write covariance $\Sigma=Q\Lambda Q^\top$. The columns of $Q$ are orthogonal factor directions and $\Lambda$ contains their variances. If a few eigenvalues dominate, approximate the shock vector by $Q_m\Lambda_m^{1/2}Z_m$ using only the leading $m$ factors.

**Reading the symbols:** $Q_m$ selects the most important directions of curve movement; $Z_m$ contains independent standard-normal shocks. One may integrate over one or two dominant factors by Gaussian quadrature and simulate the residual factors by QMC. This can reduce variance and computation, but a barrier on a nonlinear swap-rate function still needs correct continuous-monitoring treatment.

# 25. Other interest-rate model families: a reasoned map

### 🔍 Chapter Decoder: Jargon, Intuition & Mathematical Anatomy

#### Before the Jargon: Why Does This Idea Exist?

**Meet the idea in everyday life.** A yield curve contains infinitely many possible maturities. HJM starts by describing how every point of that curve wiggles. That sounds impossible to simulate directly, but if the volatility shapes have special separable forms, the whole curve can be reconstructed from a few evolving coordinates, much like a complicated song represented by a few repeating motifs.

**Build it from what we already know.** The no-arbitrage condition fixes HJM forward drift from forward volatility. G2++ uses two Gaussian rate factors to capture level and curve twists. A separable Cheyette specification uses a short-rate displacement state and an accumulated variance/convexity state to reconstruct bond prices. LGM/LGM2F and Markov-functional approaches use other low-dimensional representations with their own numeraires and state conventions.

**How it fits the earlier mathematics, and what changes.** A second Cheyette state that accumulates variance does not contradict a Markov realization: the **pair** of states is sufficient even if one state alone is not. Fitting the initial bond curve does not guarantee swaption smile calibration, and a swap-rate barrier may be a curved or nonmonotone boundary in state space.


**The Big Picture (Plain-English Summary):**
Rather than tracking an infinite-dimensional forward curve, HJM's volatility structure forces a unique no-arbitrage drift, and Cheyette/LGM compress that entire curve into just one or two Markov state variables for fast barrier pricing. Building on Chapter 24, this chapter adds the next layer of mathematical or practical machinery. The goal is to connect the contractual question to a precise mathematical object without mistaking an approximation for an identity.

#### 1. New Jargon & Mathematical Dictionary
| Jargon / Symbol | Layman Intuition | Mathematical Definition & Role in This Chapter |
| :--- | :--- | :--- |
| **G2++ (Two-Factor Gaussian)** | G2++ uses two correlated Gaussian rate factors. | G2++ uses two correlated Gaussian rate factors. |
| **HJM No-Arbitrage Drift Condition** | HJM fixes the forward-rate drift once its volatility structure is chosen. | HJM fixes the forward-rate drift once its volatility structure is chosen. |
| **Cheyette Quasi-Gaussian State** | Cheyette compresses separable forward dynamics into rate and convexity states. | Cheyette compresses separable forward dynamics into rate and convexity states. |
| **LGM / LGM2F (Linear Gauss–Markov)** | LGM and LGM2F are Gaussian term-structure models whose states depend on convention. | LGM and LGM2F are Gaussian term-structure models whose states depend on convention. |
| **Markov-Functional Models** | Markov-functional models map a low-dimensional state to rate observables and smiles. | Markov-functional models map a low-dimensional state to rate observables and smiles. |

#### 2. Step-by-Step Mathematical Demystification
- **Physical / Probabilistic Intuition:** Rather than tracking an infinite-dimensional forward curve, HJM's volatility structure forces a unique no-arbitrage drift, and Cheyette/LGM compress that entire curve into just one or two Markov state variables for fast barrier pricing.
- **Reading the Core Formula Left-to-Right:** The HJM drift is fixed by the chosen forward-volatility shape under the money-market measure. The second equation is a normalization-specific Cheyette bond reconstruction with rate-displacement state x and variance state y.
- **The #1 Practitioner & Numerical Trap:** Curve fit is not smile fit. Check the Cheyette state normalization and bond-maturity limit; bond and swap-rate barriers need their actual state mapping, not an assumed monotone one-dimensional threshold.

**Core mathematical anatomy (notation consistent with this chapter):**

$$
\begin{aligned}\alpha(t,T)&=\sigma_f(t,T)\int_t^T\sigma_f(t,u)\,du,\\P(t,T)&=\frac{P(0,T)}{P(0,t)}\\&\quad\times\exp\!\left[-B(t,T)x_t-\tfrac12B(t,T)^2y_t\right].\end{aligned}
$$

**Symbol-by-symbol checkpoint:** Read every variable using the definitions in the dictionary above and the chapter below. Check the pricing measure, units, survival event, maturity and boundary conditions before reusing this equation in a different model.


### 25.0B Rate-model measures and bond-price reconstruction audit

Define the money-market account $B_t=\exp(\int_0^t r_u du)$, a strictly positive tradable $T$-bond $P(t,T)$, and associated equivalent measures $\mathbb Q^B$ and $\mathbb Q^T$. Under no-arbitrage and suitable martingale conditions,

$$\left.\frac{d\mathbb Q^T}{d\mathbb Q^B}\right|_{\mathcal F_t}=\frac{P(t,T)/B_t}{P(0,T)/B_0},\qquad V_t=P(t,T)\mathbb E_t^{\mathbb Q^T}[X_T]$$

for a payoff $X_T$ **in domestic currency at the fixed date $T$**. A payoff at a random barrier-hitting time $\tau$ requires its own payment-time discounting. If a payoff is in foreign currency, domestic conversion and the FX numeraire must be handled before applying the formula. Under a deterministic short rate, $B_T/B_t=e^{r(T-t)}$; under a stochastic short rate it is random and cannot be replaced by an exponential of the expected rate.

**Decoder:** $B$ is the bank-account numeraire; $P(t,T)$ the price today of one currency unit at $T$; $\mathcal F_t$ available information; $X_T$ terminal cashflow; $d\mathbb Q^T/d\mathbb Q^B$ the Radon–Nikodym density, *not* an ordinary price derivative. **Why:** the price is the same probability-weighted cashflow measured with two different rulers. The new weights exactly compensate for changing rulers. HJM's drift restriction follows from discounted bond martingales; matching $P(0,T)$ does not establish a swaption-smile fit or barrier calibration.



In Chapters 12 and 19, we saw that Hull–White one-factor (HW1F) makes interest-rate barrier pricing tractable by compressing the entire yield curve onto a single Gaussian short rate $r_t$. That simplicity comes at two steep costs:
1. **Perfect curve correlation:** Every maturity moves up and down together in lockstep, missing yield-curve twists (steepeners and flatteners) that drive CMS-spread and curve-steepener barriers.
2. **Flat normal smile:** Because $r_t$ is purely Gaussian, HW1F has limited smile flexibility under its Gaussian assumptions—unable to fit the pronounced skew and smile observed in swaption markets.

To overcome these limits without exploding into an infinite-dimensional forward curve, fixed-income desks navigate a landscape of richer interest-rate models:

| Model Family | State Dimension | Smile & Skew Capability | Barrier Geometry & Primary Numerical Engine |
| :--- | :--- | :--- | :--- |
| **G2++ (Two-Factor Gaussian)** | 2 stochastic factors $(x_t, y_t)$ | Flat normal smile (Gaussian), but captures curve twists & imperfect correlation $\rho$ | Bond-price barrier is a moving straight line in $(x, y)$; 2D absorbing PDE or conditional Gaussian quadrature |
| **General HJM** *(Heath–Jarrow–Morton)* [R21] | Infinite-dimensional forward curve $f(t, T)$ | Arbitrary (if vol depends on forward rates) | Non-Markovian in general; requires Monte Carlo unless volatility is separable |
| **Cheyette / Quasi-Gaussian HJM** | **2 Markov states** $(x_t, y_t)$ driven by **1 Brownian shock** $W_t$ *(for 1-factor)* | **Full local / stochastic smile** $\sigma_r(t, x_t, y_t)$ calibrated to swaptions [R19] | **Potential low-dimensional framework for exotic rate barriers (calibration and numerical treatment required):** 2D degenerate PDE (or 1D local-vol slice + auxiliary variance $y_t$) or low-discrepancy MC |
| **Markov-Functional** *(Hunt–Kennedy–Pelsser)* | 1 or 2 low-dimensional Gaussian drivers $X_t$ | Exact fit to terminal swaption/caplet smiles via numerical grid mapping $R(t) = F(t, X_t)$ | Constant rate barrier $H$ inverts to a curved state boundary $X_t = F^{-1}(t, H)$ |
| **RFR Market Models** *(SOFR / ESTR)* [R18] | $N$ forward-looking / backward-looking rates | SABR / shifted-lognormal per forward | Path-dependent daily accrual (Ch. 24); PCA factor reduction + QMC |

**Plain English:** The best model depends on the actual contract. A short-rate barrier, a zero-coupon bond barrier, a CMS-spread barrier, and a compounded-overnight-rate barrier are fundamentally different stopping-time problems, even if all are casually called "interest-rate barriers."

---

#### 25.1A Derive the Gaussian bond price rather than memorising it

Let $r_u=\phi(u)+x_u+y_u$ with independent or correlated Gaussian OU factors $dx=-ax\,du+\sigma dW_1$ and $dy=-by\,du+\eta dW_2$. Under the money-market measure the zero-coupon bond price is $P(t,T)=\mathbb E_t[\exp(-\int_t^T r_u du)]$. Solve the OU equation using an integrating factor:

$$x_u=x_te^{-a(u-t)}+\sigma\int_t^u e^{-a(u-v)}dW_{1,v}.$$

Integrate in $u$ and exchange the deterministic and stochastic integrals under suitable square-integrability:

$$\int_t^T x_u du=B_a(t,T)x_t+\sigma\int_t^T B_a(v,T)dW_{1,v},\quad B_a(t,T)=\frac{1-e^{-a(T-t)}}a.$$

Use the analogous expression for $y$. The total integrated rate $I=\int_t^T r_u du$ is conditionally Gaussian with mean $m=\int_t^T\phi(u)du+B_ax_t+B_by_t$ and variance

$$v=\int_t^T[\sigma^2B_a(u,T)^2+\eta^2B_b(u,T)^2+2\rho\sigma\eta B_a(u,T)B_b(u,T)]du.$$

Completing the square in a normal integral gives $\mathbb E[e^{-I}]=e^{-m+v/2}$, hence

$$\boxed{P(t,T)=\exp[-m+v/2].}$$

**Plain English:** a bond pays one unit at maturity. Future short rates are uncertain, so we average the *discount factor*, not merely discount at the average rate. Because the exponential is curved, rate uncertainty creates the $+v/2$ correction. **Checks:** $P(t,t)=1$; as $a\to0$, $B_a\to T-t$ by L'Hôpital; $v\ge0$ when the correlation matrix is valid. A bond-price barrier $P(t,T_b)=H$ is a boundary in the $(x,y)$ plane, not generally a single fixed short-rate threshold. Fitting the initial curve does not establish a swaption-smile fit.

## 25.1 G2++: derive the bond-price barrier geometry

A standard two-factor additive Gaussian (G2++) model decomposes the short rate into two correlated Ornstein–Uhlenbeck factors plus a deterministic curve-fitting shift $\varphi(t)$:

$$r_t = x_t + y_t + \varphi(t), \qquad dx_t = -a x_t\,dt + \sigma\,dW_{1,t}, \qquad dy_t = -b y_t\,dt + \eta\,dW_{2,t},$$

with $x_0 = y_0 = 0$ and instantaneous correlation $d\langle W_1, W_2\rangle_t = \rho\,dt$. Because $x_t$ and $y_t$ are jointly Gaussian, the integrated short rate $\int_t^T r_s\,ds$ is Gaussian conditional on $(x_t, y_t)$, keeping zero-coupon bonds exponential-affine:

$$P(t, T) = A(t, T)\exp\!\big[-B_a(t, T)x_t - B_b(t, T)y_t\big], \tag{121}$$

where $B_a(t, T) = \frac{1 - e^{-a(T-t)}}{a}$ and $B_b(t, T) = \frac{1 - e^{-b(T-t)}}{b}$ are the duration sensitivities to the fast factor $x_t$ and slow factor $y_t$.

Setting $P(t, T) = H_P$ and taking natural logarithms reveals the exact barrier geometry in the two-factor state plane:

$$B_a(t, T)x + B_b(t, T)y = \ln\!\left[\frac{A(t, T)}{H_P}\right]. \tag{122}$$

**Reading the symbols:** At every instant $t$, the barrier is a **straight line** slicing diagonally across the $(x, y)$ plane, with slope $-B_a(t, T)/B_b(t, T)$ that rotates gradually as $t \to T$. The alive region is the half-plane on one side of that moving line. Because the line rotates in time and the two factors have different mean-reversion speeds ($a \ne b$), a one-dimensional HW1F reflection shortcut is invalid; desks use a 2D absorbing PDE or conditional Gaussian quadrature along the orthogonal direction.

---

### 25.2 HJM drift restriction and finite-factor reduction

Instead of modeling a single short rate and deriving bonds, the **Heath–Jarrow–Morton (HJM)** framework [R21] models the entire instantaneous forward-rate curve $f(t, T)$ simultaneously under the money-market measure $\mathbb Q$:

$$df(t, T) = \alpha(t, T)\,dt + \sum_{k=1}^d \sigma_k(t, T)\,dW_{k,t}.$$

To ensure that every discounted zero-coupon bond $P(t, T)/M_t = \exp\!\left(-\int_t^T f(t, u)\,du - \int_0^t r_s\,ds\right)$ is a $\mathbb Q$-martingale, Itô's lemma forces the forward-rate drift $\alpha(t, T)$ to satisfy the famous **HJM no-arbitrage drift condition**:

$$\alpha(t, T) = \sum_{k=1}^d \sigma_k(t, T)\int_t^T \sigma_k(t, u)\,du. \tag{123}$$

**Reading the symbols:** Forward-rate drift is completely locked in by the volatility structure $\sigma_k(t, T)$—it cannot be chosen freely. Notice the catch: if $\sigma_k(t, T)$ depends on the current forward curve itself (for example, lognormal HJM $\sigma_k(t, T) = \tilde{\sigma}_k(t, T) f(t, T)$), the integral $\int_t^T \sigma_k(t, u)\,du$ makes the drift of $f(t, T)$ depend on the entire continuum of forward rates between $t$ and $T$. That creates an **infinite-dimensional non-Markovian system** where PDEs and quadrature grids cannot be built directly.

---

### 25.3 Cheyette models: why practitioners gravitate toward quasi-Gaussian HJM

How do you get the smile-fitting power of state-dependent HJM volatility *without* an infinite-dimensional state space? **Cheyette (1991)** discovered that if the HJM volatility function separates cleanly into a time-dependent state factor and an exponential maturity decay, the entire infinite-dimensional forward curve collapses onto just **two Markovian state variables**—even when volatility is local or stochastic!

#### Step-by-Step Derivation of the 1-Factor Cheyette SDEs

Take a one-factor HJM model ($d = 1$) whose forward-rate volatility has the **separable (exponential-decay) form**:

$$\sigma(t, T) = \sigma_r(t)\,e^{-\kappa(T - t)},$$

where $\kappa > 0$ is a constant mean-reversion speed and $\sigma_r(t)$ is the instantaneous short-rate volatility (which may depend freely on time $t$ and the current Markov state!).

1. **Compute the HJM drift integral from (123):**
   $$\int_t^T \sigma(t, u)\,du = \sigma_r(t)\int_t^T e^{-\kappa(u - t)}\,du = \sigma_r(t)\,B(t, T), \qquad B(t, T) = \frac{1 - e^{-\kappa(T - t)}}{\kappa}.$$
   Multiplying by $\sigma(t, T) = \sigma_r(t)e^{-\kappa(T - t)}$ gives the HJM drift:
   $$\alpha(t, T) = \sigma_r^2(t)\,e^{-\kappa(T - t)}B(t, T).$$

2. **Integrate $f(t, T)$ from $0$ to $t$:**
   Starting from today's initial forward curve $f(0, T)$,
   $$f(t, T) = f(0, T) + \int_0^t \sigma_r^2(s)\,e^{-\kappa(T - s)}B(s, T)\,ds + \int_0^t \sigma_r(s)\,e^{-\kappa(T - s)}\,dW_s.$$

3. **Factor out the $T$-dependence into two state variables:**
   Write $e^{-\kappa(T - s)} = e^{-\kappa(T - t)} e^{-\kappa(t - s)}$, and use the algebraic identity $B(s, T) = B(s, t) + e^{-\kappa(t - s)}B(t, T)$ inside the drift integral. Every single term involving maturity $T$ pulls cleanly outside the time integrals, leaving:
   $$f(t, T) = f(0, T) + e^{-\kappa(T - t)}\Big[x_t + y_t\,B(t, T)\Big], \tag{123a}$$
   where the two Markovian state variables $(x_t, y_t)$ are defined as:
   $$x_t = \int_0^t e^{-\kappa(t - s)}\sigma_r(s)\,dW_s + \int_0^t e^{-\kappa(t - s)}y_s\,ds \quad \text{(via } y_t = \int_0^t e^{-2\kappa(t - s)}\sigma_r^2(s)\,ds\text{)}.$$

4. **Differentiate $x_t$ and $y_t$ with respect to $t$ (Leibniz's rule):**
   $$\boxed{\begin{aligned}dx_t&=(y_t-\kappa x_t)\,dt+\sigma_r(t,x_t,y_t)\,dW_t,\\dy_t&=\bigl(\sigma_r(t,x_t,y_t)^2-2\kappa y_t\bigr)\,dt,\qquad x_0=y_0=0.\end{aligned}}\tag{123b}$$

**A short derivation and decoder.** Set $B(t,T)=(1-e^{-\kappa(T-t)})/\kappa$, with its continuous limit $T-t$ when $\kappa=0$. In the normalization above, $r_t=f(0,t)+x_t$, $x$ is the short-rate displacement and $y$ accumulates the variance contribution. The associated bond reconstruction is

$$P(t,T)=\frac{P(0,T)}{P(0,t)}\exp\left[-B(t,T)x_t-\tfrac12B(t,T)^2y_t\right].$$

At $T=t$, $B=0$ and the price is exactly one. Differentiating with respect to **calendar time** $t$ while holding $T$ fixed gives $\partial_t B=-(1-\kappa B)$, not $+(1-\kappa B)$. Applying Itô to the displayed bond formula with the two state equations cancels the $y$-dependent drift terms and gives $dP/P=r_tdt-B\sigma_r dW_t$. This is a model-consistency check, not a claim that the volatility function fits every swaption quote. The derivation assumes the stated money-market-measure normalization and sufficient regularity of $\sigma_r$.


**Reading the symbols:**
* **$x_t = r_t - f(0, t)$** is the **short-rate displacement** away from today's initial forward curve—driven by the single Brownian shock $dW_t$ with state-dependent local volatility $\sigma_r(t, x_t, y_t)$ (for instance, a displaced-diffusion or CEV backbone $\sigma_r(t, x_t) = \lambda(t)[f(0,t) + x_t + \delta]$, or a full Dupire-like local volatility surface [R19]).
* **$y_t$** is the **accumulated variance (convexity) state**. Notice that $dy_t$ has **no $dW_t$ diffusion term** of its own! It is a locally deterministic (path-dependent) state variable that tracks the exponentially weighted historical variance of the short rate, feeding back into the drift of $x_t$ to keep the entire yield curve strictly arbitrage-free!
* **Exact exponential-affine bond reconstruction:** Integrating (123a) from $t$ to $T$ expresses *every* zero-coupon bond across the entire curve in closed form as an exact function of just $(x_t, y_t)$:
  $$P(t, T) = \frac{P(0, T)}{P(0, t)}\exp\!\left[-B(t, T)x_t - \frac{1}{2}B(t, T)^2 y_t\right], \qquad B(t, T) = \frac{1 - e^{-\kappa(T - t)}}{\kappa}. \tag{123c}$$

**Plain English (Why Practitioners Love Cheyette):**
Think of HW1F as a car with a rigid suspension: it only bounces straight up and down ($x_t$), and because its volatility is constant, the convexity adjustment is a fixed deterministic curve. **Cheyette gives the car dynamic suspension ($y_t$):** as rates move into high-volatility or skewed strike regions, $\sigma_r(t, x_t, y_t)$ changes with the market smile, and $y_t$ acts like a built-in odometer that records how much variance the path has experienced so far—automatically adjusting every bond price $P(t, T)$ and swap rate on the curve via (123c) so no-arbitrage is never violated. Although a one-factor Cheyette realization may use only **one Brownian driver**, it does not guarantee a full swaption smile fit; the initial curve and volatility calibration are separate targets, 1-factor (and 2-factor) Cheyette has become the model family used in selected interest-rate applications, with suitability and adoption depending on institution, market and calibration instruments on exotic rates desks for **callable range accruals, Bermudan swaptions, and CMS/swap-rate barrier notes**.

#### Mapping a Rate Barrier into Cheyette State Space (and Markov-Functional Models)

How do we price a barrier option—say, a knock-out on a par swap rate $R(t) = S_{\text{swap}}(t)$—inside Cheyette or a **Markov-functional** model?

1. **Swap-rate mapping $R(t) = F(t, x_t, y_t)$:** Using Equation (123c), a forward-starting par swap rate $R(t) = \frac{P(t, T_0) - P(t, T_M)}{\sum_{k=1}^M \delta_k P(t, T_k)}$ is an explicit, smooth function of $(x_t, y_t)$.
2. **Inverting the barrier boundary:** At any time $t$ and auxiliary variance level $y$, a contractual rate barrier $R(t) = H$ defines a moving boundary $x^*(t, y)$ where $F(t, x^*(t, y), y) = H$. Under normal positive-coupon yield curves, $F$ is strictly increasing in $x$, so 1D root-finding (Newton–Raphson) locates $x^*(t, y)$ rapidly at every grid slice.
3. **Numerical pricing & Greek Jacobian (Section 26.4):**
   * **In Cheyette:** Because $dy_t$ has zero diffusion, the backward pricing PDE is **2D degenerate** (diffusion in $x$, pure first-order advection in $y$):
     $$V_t + (y - \kappa x)V_x + \tfrac{1}{2}\sigma_r^2(t, x, y)V_{xx} + \big[\sigma_r^2(t, x, y) - 2\kappa y\big]V_y - \big[f(0,t) + x\big]V = 0,$$
     with absorbing wall $V(t, x^*(t, y), y) = 0$. Alternatively, quasi-Monte Carlo (QMC) with a local Brownian-bridge survival weight along $x_t$ handles $(x_t, y_t)$ effortlessly.
   * **In Markov-Functional Models:** Instead of evolving $(x_t, y_t)$ via an HJM SDE, a Markov-functional model evolves a simple 1D Gaussian process $dX_t = \sigma_X(t)\,dW_t$ under a terminal or annuity numeraire and constructs the non-parametric map $R(t) = F(t, X_t)$ numerically so terminal marginals match market swaption smiles exactly. A constant barrier $R(t) = H$ becomes the time-dependent state wall $X_t = F^{-1}(t, H)$—and when computing spot rate Delta $\partial V / \partial R_0$, remember to divide by the state-map Jacobian $\partial F / \partial X_0$ as warned in Equation `(124f)`.
   * **Non-monotonicity warning:** If extreme negative-rate regimes cause $F(t, x, y)$ to bend back non-monotonically, the alive region splits into multiple intervals in $x$, and a single boundary curve $x^*(t, y)$ is no longer sufficient.




<!-- BEGIN REBUILT MANUSCRIPT 05 -->
#### First, let us understand what we are doing

A Gaussian rate model is a spring attached to a noisy interest rate. Mean reversion pulls shocks back; the discount bond averages the exponential of their accumulated effect.

**A worked calculation with ordinary numbers.** For $a=0$ and rate volatility $\sigma=0.01$, the factor variance after one year is $0.0001$. With positive $a$, the exact variance is $\sigma^2(1-e^{-2at})/(2a)$.

**What can fool us?** A one-factor yield curve can fit discount bonds yet fail to fit swaption smiles; a two-factor bond barrier becomes a moving line in state space.


### LGM/LGM2F: from OU factors to bonds and barriers

Take $r_t=\phi(t)+x_t+y_t$ with $dx=-axdt+\sigma dW_1$, $dy=-bydt+\eta dW_2$, and $d\langle W_1,W_2\rangle=\rho dt$. Each OU factor has an integrating-factor solution. Conditional on current states, the future integrated short rate $I=\int_t^T r_udu$ is Gaussian with mean $m_I=\int_t^T\phi(u)du+B_a(t,T)x_t+B_b(t,T)y_t$, where $B_a=(1-e^{-a(T-t)})/a$ (use the $T-t$ limit at $a=0$). Its variance is

$$v_I=\int_t^T[\sigma^2B_a(u,T)^2+\eta^2B_b(u,T)^2+2\rho\sigma\eta B_a(u,T)B_b(u,T)]du.$$

The Gaussian moment identity gives $P(t,T)=\exp(-m_I+v_I/2)$. **Why plus variance?** The exponential is convex, so averaging discount factors exceeds discounting at the average rate. Choose $\phi$ to match $P(0,T)$; that is **curve fit**, not automatic swaption-volatility calibration. A bond-price barrier $P(t,T_b)=H$ is the moving straight line $B_ax+B_by=\log A(t,T_b)-\log H$ in factor space, with $A$ the deterministic bond prefactor. A swap-rate barrier is generally nonlinear because its observable is a ratio of bond combinations. **Numerical route:** 2D absorbing PDE, correlated path-discounted MC, or conditional Gaussian quadrature. Check $P(t,t)=1$ and the $a,b\to0$ limits.

### LGM and LGM2F Gaussian term-structure models


## Reader contract and assumptions

Every displayed equation below has an everyday-language explanation and a mathematical decoder. The derivation paragraphs give intermediate reasoning, but some deep theorem proofs and specialized production implementations remain outstanding. Symbols are locally defined, not silently imported from other chapters.

The key distinction throughout is between an exact model identity, an approximation requiring convergence analysis, a market convention, and an empirical calibration claim. These must never be confused.

## Core derivations

### 1. One-factor Gaussian OU state

$$dx_t=-a(t)x_tdt+\sigma(t)dW_t,\quad r_t=\phi(t)+x_t \tag{DEV-05-01}$$

**Everyday explanation:** A rate shock fades gradually while fresh shocks arrive; a deterministic curve component fits today’s market.

**Math decoder:** a is mean-reversion speed, σ is rate-volatility, φ is deterministic shift, r is short rate.

**Derivation, with the intermediate logic exposed:** Multiply by integrating factor exp(∫a) and integrate. Obtain x_t=E(t,s)x_s+∫_s^t E(t,u)σ(u)dW_u with E(t,u)=exp[-∫_u^t a(v)dv].


### 2. Conditional OU variance

$$\operatorname{Var}(x_t\mid\mathcal F_s)=\int_s^t E(t,u)^2\sigma(u)^2du \tag{DEV-05-02}$$

**Everyday explanation:** Each independent surprise adds squared uncertainty, with older surprises weakened by mean reversion.

**Math decoder:** F_s is information at s; Var is conditional variance; E(t,u) is exponential decay.

**Derivation, with the intermediate logic exposed:** Use Itô isometry on the stochastic integral in the exact OU solution. For constants a>0, σ, obtain σ²(1-exp[-2a(t-s)])/(2a).


### 3. Gaussian bond pricing

$$P(t,T)=\exp[-m_I(t,T)+\tfrac12v_I(t,T)] \tag{DEV-05-03}$$

**Everyday explanation:** A bond price depends on average accumulated future rates and a convexity adjustment for uncertainty.

**Math decoder:** m_I and v_I are conditional mean and variance of I=∫_t^T r_u du.

**Derivation, with the intermediate logic exposed:** Condition on F_t; I is Gaussian under deterministic coefficients. For a Gaussian Z, E[exp(-Z)]=exp[-E Z+Var(Z)/2]. The sign of the convexity correction is positive, while the mean integrated-rate term has a negative sign. Calibrate φ so the t=0 result matches P(0,T).


### 4. Two-factor cross covariance

$$\operatorname{Cov}(x_t,y_t)=\rho\sigma\eta\frac{1-e^{-(a+b)t}}{a+b} \tag{DEV-05-04}$$

**Everyday explanation:** Two rate factors can move together; covariance records the shared portion of their movement.

**Math decoder:** ρ is correlation, σ and η are factor volatilities, a and b their mean-reversion rates.

**Derivation, with the intermediate logic exposed:** Express both factors as stochastic convolutions and use d⟨W¹,W²⟩=ρdt; integrate exp[-(a+b)(t-u)] from zero to t.


### 5. Bond-barrier geometry

$$B_a(t,T)x+B_b(t,T)y=C(t,T,H) \tag{DEV-05-05}$$

**Everyday explanation:** Taking logarithms of a two-factor bond-price barrier turns it into a moving straight line in the two random coordinates.

**Math decoder:** B_a=(1-exp[-a(T-t)])/a and similarly B_b; C is the deterministic level obtained from the bond formula and H.

**Derivation, with the intermediate logic exposed:** Take log of P(t,T)=A(t,T)exp[-B_ax-B_by] and set P=H. A swap-rate barrier is generally nonlinear because swap rates are ratios of sums of bonds.



## Worked example: OU covariance and zero-mean-reversion limit

For constant $a>0$ and $\sigma$, an OU factor started at zero is $x_t=\sigma\int_0^te^{-a(t-u)}dW_u$. Itô isometry gives

$$\mathrm{Var}(x_t)=\sigma^2\int_0^te^{-2a(t-u)}du=\frac{\sigma^2}{2a}(1-e^{-2at}).\tag{V2-05-01}$$

**Everyday explanation:** Every shock fades as it ages. Squaring those fading weights and adding them gives today's uncertainty.

**Math decoder:** $a$ is the fading speed, $\sigma$ is the size of shocks, $t$ is elapsed time, and variance measures squared uncertainty.

Use $e^{-2at}=1-2at+O(a^2)$ as $a\downarrow0$. Therefore

$$\lim_{a\downarrow0}\mathrm{Var}(x_t)=\sigma^2t.\tag{V2-05-02}$$

**Everyday explanation:** If the spring stops pulling shocks back, the factor becomes ordinary Brownian motion, whose variance grows linearly with time.

**Math decoder:** $\lim$ means approach a value; $O(a^2)$ collects terms shrinking at least quadratically; $\sigma^2t$ is Brownian variance.

**Validation warning:** Any implementation that divides by $a$ must use a stable limiting branch near zero, rather than returning zero or generating a divide-by-zero error.


### Two-factor bond convexity with correlation

#### Step 1: why the next equation follows

$$I_{t,T}=\int_t^T\phi(u)du+B_a(t,T)x_t+B_b(t,T)y_t+Z_{t,T} \tag{V3-05-01}$$

**Everyday explanation:** The future accumulated short rate has a predictable piece plus two current-state effects and one future random shock.

**Math decoder:** I is integrated rate, phi curve shift, B_a and B_b factor loadings, Z is zero-mean Gaussian future noise.

**Intermediate mathematical steps:** Insert the OU solutions for x_u and y_u into the integral of r_u. Exchange ordinary and stochastic integrals under square-integrability.

#### Step 2: why the next equation follows

$$\operatorname{Var}(Z_{t,T})=\int_t^T\left[\sigma^2B_a(u,T)^2+\eta^2B_b(u,T)^2+2\rho\sigma\eta B_a(u,T)B_b(u,T)\right]du \tag{V3-05-02}$$

**Everyday explanation:** Each factor contributes uncertainty, and their shared shocks add or subtract uncertainty depending on correlation.

**Math decoder:** rho is Brownian correlation; sigma and eta are volatilities; B are integrated OU loadings.

**Intermediate mathematical steps:** Apply Itô isometry and the cross-isometry to the two correlated stochastic integrals; the cross term appears twice.

#### Step 3: why the next equation follows

$$P(t,T)=e^{-\int_t^T\phi(u)du-B_a x_t-B_b y_t+\operatorname{Var}(Z_{t,T})/2} \tag{V3-05-03}$$

**Everyday explanation:** The bond price is the exponential of minus expected integrated rates plus half their variance.

**Math decoder:** P is discount bond price; x and y are Gaussian states.

**Intermediate mathematical steps:** Condition on current states. Since Z is centered Gaussian, E[exp(-Z)]=exp(Var(Z)/2). At T=t, all B and variance terms vanish, giving P(t,t)=1.

**Cross-check and scope:** The identities in this sequence are model-specific. Before pricing a new contract, verify the measure, initial and boundary conditions, existence of the required expectations, and the payoff currency. Where a theorem is invoked, its full hypotheses and proof remain a separate completion requirement.


## Why Gaussian bond convexity has a plus sign

**A picture before the algebra.** A bond discounts by the exponential of accumulated interest. Even when interest is Gaussian, the average of an exponential differs from the exponential of the average. The difference is convexity.

### Derivation, line by line in words

Write $I=\int_t^T r_sds=m+Z$ with $Z\sim N(0,v)$. Complete the square in $\mathbb E[e^{-Z}]$: $-z-z^2/(2v)=-(z+v)^2/(2v)+v/2$. Integrating the shifted normal density gives $\mathbb E[e^{-Z}]=e^{v/2}$. Hence $P(t,T)=e^{-m+v/2}$. In two factors, the variance $v$ contains both marginal integrated variances and twice the integrated covariance. Choose the deterministic shift $\phi(t)$ so that the model reproduces the supplied initial discount curve $P(0,T)$ for all fitted maturities. This fit does not imply that swaption volatility quotes are matched.

**Math decoder and intuition checkpoint.** The model state is the quantity whose future we track. A generator describes the local average change of functions of that state. A transform trades time or space for an algebraic parameter. An absorbing boundary removes paths on their first forbidden crossing. A conditional expectation averages only over paths consistent with stated information. In every case, read the equation together with its domain, probability measure and initial or terminal condition.

**What would invalidate the shortcut?** This is a short-rate money-market-measure representation. LGM conventions under terminal or annuity numeraires may use different states and drifts.

**Self-test for the reader:** (1) identify the state and its units; (2) explain why the payoff depends on the full path; (3) identify the exact boundary or stopping rule; (4) reproduce the derivation on paper; (5) recover a known simpler limit; (6) explain what additional data or theorem would be required for a market calibration.


## Deriving the integrated OU shock variance

### Step 1. Derive and interpret

$$Z_{t,T}=\sigma\int_t^T B_a(u,T)\,dW_u,\quad B_a(u,T)=\frac{1-e^{-a(T-u)}}a \tag{V5-05-01}$$

**Everyday explanation:** The future short-rate integral collects every shock and weights it by how long that shock affects rates before the bond matures.

**Math decoder:** Z is random accumulated-rate noise; B_a is the time-integrated mean-reversion weight; a is reversion speed.

**Every intermediate step:** Step 1: write x_s=e^{-a(s-t)}x_t+sigma int_t^s e^{-a(s-u)}dW_u. Step 2: integrate x_s over s from t to T. Step 3: interchange integrals over t≤u≤s≤T. Step 4: the inner integral over s equals B_a(u,T).

### Step 2. Derive and interpret

$$\operatorname{Var}(Z_{t,T})=\sigma^2\int_t^T B_a(u,T)^2du \tag{V5-05-02}$$

**Everyday explanation:** Long-lived shocks affect the bond for more time, so their squared duration weights determine convexity.

**Math decoder:** Var is variance; sigma is rate volatility; the integral sums independent shock contributions.

**Every intermediate step:** Step 1: apply Itô isometry to the preceding stochastic integral. Step 2: for a→0, B_a(u,T)→T-u. Step 3: integrate sigma²(T-u)² to obtain sigma²(T-t)³/3, a stable zero-reversion benchmark.

## Worked application: converting mathematics into a barrier price

1. **Write the contractual event first.** Specify the monitored observable, currency, knock-in/knock-out direction, equality convention, fixing schedule, rebate timing and settlement unit.

2. **Write the state process and measure.** Record drift, diffusion, correlations, jumps, discount factor, numeraire and the state variables needed to remember path history.

3. **Derive the alive domain.** Translate the barrier from the contractual observable to the state coordinates; do not assume it becomes a flat wall.

4. **Apply the exact mathematical object above.** Use a killed semigroup, first-hit transform, PDE with absorption, or a path simulation with continuous-monitoring correction as appropriate.

5. **Integrate the actual payoff.** For a terminal cashflow $g(X_T)$, **only when** the modeled state is Markov, the rate $r$ is deterministic and the killed transition density exists, the general template is:

$$V_0=e^{-rT}\int_D g(y)p^A(T,y\mid x)\,dy. \tag{DEV-05-06}$$

**Everyday explanation:** Add every surviving destination, multiply by the reward there, then discount the total back to today.

**Math decoder:** $V_0$ is today’s price; $r$ is deterministic continuously compounded interest; $D$ is the alive state domain; $p^A$ is the killed transition density; $g(y)$ is terminal payoff. With stochastic discounting or a path-dependent state, this formula must be replaced by the corresponding discounted joint-state expectation.

6. **Cross-check against a simpler model.** Remove one factor, set a correlation to zero, shrink vol-of-vol, or reduce a barrier to a known Brownian reflection case.

7. **Stress difficult parameter corners.** Test near-wall starts, small maturity, large maturity, very narrow corridors, almost singular correlation and boundary degeneracy.

## Independent validation and failure-mode checklist

- **Analytical:** prove boundary values, terminal limits, positivity for nonnegative claims and monotonicity only when contractual payoff ordering justifies it.
- **Numerical:** run at least three grid/step resolutions and compare independent methods, not just two settings of the same implementation.
- **Stochastic:** report confidence intervals, seeds, discretization bias and bridge treatment; simulation is not exact continuous monitoring merely because time steps are small.
- **Calibration:** identify the quote conventions, objective, weights, regularization, data date and whether parameters are identifiable.
- **Implementation:** test zero/negative rates, degenerate volatilities, barrier-at-spot, overflow/underflow and invalid correlation matrices.
- **Model risk:** explain what the chosen model does not imply about path distributions even if all vanilla prices fit.

## Secondary-school recap

A financial barrier is a rule about an entire journey. A formula that describes only the final destination cannot usually tell us whether the journey crossed a forbidden line. The methods in this chapter add the missing path information in different ways. The equations may look intimidating, but each is built from a small set of operations: adding, multiplying, taking a slope, measuring uncertainty and averaging many possible outcomes.

## Selected literature and attribution

- Andersen and Piterbarg Interest Rate Modeling Vol II
- Itkin and Muravey 2020 arXiv:2004.09591

### HJM and Cheyette: derive the drift before the state reduction

Under the money-market measure, let $df(t,T)=\alpha(t,T)dt+\sum_i\sigma_i(t,T)dW_i$. A bond is $P(t,T)=\exp[-\int_t^Tf(t,u)du]$. Put $\Sigma_i(t,T)=\int_t^T\sigma_i(t,u)du$. Stochastic Leibniz gives $d\log P=[r_t-\int_t^T\alpha(t,u)du]dt-\sum_i\Sigma_i dW_i$. Itô adds $\tfrac12\sum_{ij}\rho_{ij}\Sigma_i\Sigma_jdt$ to the **bond** drift. Setting it equal to $r_t$ and differentiating in maturity yields

$$\alpha(t,T)=\sum_{ij}\sigma_i(t,T)\rho_{ij}\int_t^T\sigma_j(t,u)du.$$

This is a no-arbitrage restriction, not a free choice of drift. For one separable volatility $\sigma_f(t,T)=\sigma_r(t,x_t,y_t)e^{-\kappa(T-t)}$, one consistent Cheyette normalization is $dx=(y-\kappa x)dt+\sigma_r dW$, $dy=(\sigma_r^2-2\kappa y)dt$, with $r_t=f(0,t)+x_t$. To check the representation, let $B(t,T)=(1-e^{-\kappa(T-t)})/\kappa$ and use

$$P(t,T)=\frac{P(0,T)}{P(0,t)}\exp\left[-B(t,T)x_t-\tfrac12B(t,T)^2y_t\right].$$

Differentiate the log bond using the stated $x,y$ SDEs: the stochastic bond volatility is $-B\sigma_r$, and the drift must be $r_t$ after the Itô correction. **This formula is tied to this normalization.** At $T=t$, $B=0$ and $P(t,t)=1$. Curve consistency does not guarantee swaption smile calibration. A swap-rate barrier maps to $R(t,x,y)=H$ and may be nonmonotone; solve the 2D degenerate PDE or MC with a validated state-boundary map, not an assumed universal one-dimensional threshold.

### Generalized Cheyette and HJM


## Reader contract and assumptions

Every displayed equation below has an everyday-language explanation and a mathematical decoder. The derivation paragraphs give intermediate reasoning, but some deep theorem proofs and specialized production implementations remain outstanding. Symbols are locally defined, not silently imported from other chapters.

The key distinction throughout is between an exact model identity, an approximation requiring convergence analysis, a market convention, and an empirical calibration claim. These must never be confused.

## Core derivations

### 1. HJM no-arbitrage drift

$$\alpha(t,T)=\sum_i\sigma_i(t,T)\int_t^T\sigma_i(t,u)du \tag{DEV-08-01}$$

**Everyday explanation:** Once forward-rate volatilities are chosen, no-arbitrage determines the drift of the entire forward curve.

**Math decoder:** t is observation time, T maturity, α forward drift, σ_i factor volatility.

**Derivation, with the intermediate logic exposed:** Write P(t,T)=exp[-∫_t^T f(t,u)du], apply Itô to log P and then P. Match risk-neutral bond drift r_t P; with correlated factors insert ρ_ij in the double sum.


### 2. Separable forward volatility

$$\sigma_f(t,T)=\sigma_r(t,x_t,y_t)e^{-\kappa(T-t)} \tag{DEV-08-02}$$

**Everyday explanation:** A shock affects nearby maturities more than distant maturities, in a predictable exponential shape.

**Math decoder:** σ_r is state-dependent short-rate volatility, κ maturity-decay rate.

**Derivation, with the intermediate logic exposed:** Integrate σ_f(t,u) from t to T to get σ_r[1-exp(-κ(T-t))]/κ; multiply by σ_f(t,T) for the HJM drift.


### 3. Cheyette two-state realization

$$dx_t=(y_t-\kappa x_t)dt+\sigma_r dW_t,\quad dy_t=(\sigma_r^2-2\kappa y_t)dt \tag{DEV-08-03}$$

**Everyday explanation:** One random driver can require two state variables: a rate displacement and a variance memory.

**Math decoder:** x is stochastic rate displacement, y variance-convexity state; only x has a direct Brownian increment.

**Derivation, with the intermediate logic exposed:** Differentiate the separable HJM forward representation with respect to maturity and collect terms proportional to 1 and exp[-κ(T-t)]. This normalization has r_t=f(0,t)+x_t.


### 4. Cheyette bond reconstruction

$$P(t,T)=\frac{P(0,T)}{P(0,t)}\exp[-B(t,T)x_t-\tfrac12B(t,T)^2y_t] \tag{DEV-08-04}$$

**Everyday explanation:** Today’s curve is the baseline; two evolving states adjust every future discount bond consistently.

**Math decoder:** B=(1-exp[-κ(T-t)])/κ; P is zero-coupon bond price.

**Derivation, with the intermediate logic exposed:** Integrate the forward-curve representation over maturity. The exponential affine-in-(x,y) form follows under this exact Cheyette normalization; changing the definition of y changes the signs and coefficients.


### 5. Cheyette PDE generator

$$\mathcal LV=(y-\kappa x)V_x+(\sigma_r^2-2\kappa y)V_y+\tfrac12\sigma_r^2V_{xx} \tag{DEV-08-05}$$

**Everyday explanation:** The second state moves without its own direct Brownian shock, so the two-dimensional PDE has only one second-derivative direction.

**Math decoder:** V_x,V_y are first derivatives, V_xx is x curvature.

**Derivation, with the intermediate logic exposed:** Apply Itô to V(t,x_t,y_t). There is no V_yy term because dy has no dW; this is a degenerate parabolic PDE. A swap-rate barrier R(t,x,y)=H is usually curved.



## Worked example: deriving the HJM drift from bond prices

Let $I_t(T)=\int_t^Tf(t,u)du$ and $P(t,T)=e^{-I_t(T)}$. By the moving-lower-limit rule, the stochastic differential of $I$ is

$$dI_t(T)=\left[-r_t+\int_t^T\alpha(t,u)du\right]dt+\sum_i\left[\int_t^T\sigma_i(t,u)du\right]dW_t^i.\tag{V2-08-01}$$

**Everyday explanation:** A bond's accumulated forward-rate area changes because one tiny slice disappears at the near end, and because the remaining curve shifts.

**Math decoder:** $I$ is area under the forward curve; $r_t=f(t,t)$ is the short rate; $\alpha$ is forward drift; $\sigma_i$ is volatility of factor $i$.

Apply Itô to $P=e^{-I}$: $dP/P=-dI+\frac12(dI)^2$. Under independent Brownian factors, risk-neutral bond drift must be $r_t$, so

$$\int_t^T\alpha(t,u)du=\frac12\sum_i\left[\int_t^T\sigma_i(t,u)du\right]^2.\tag{V2-08-02}$$

**Everyday explanation:** No-arbitrage balances the average forward-curve movement against the extra convexity created by its random fluctuations.

**Math decoder:** The squared integrals are integrated volatility exposures; the half is Itô's second-order correction.

Differentiate both sides with respect to $T$ to obtain $\alpha(t,T)=\sum_i\sigma_i(t,T)\int_t^T\sigma_i(t,u)du$. With correlated drivers, insert the correlation matrix into the quadratic form.


### The HJM drift restriction with correlated factors

#### Step 1: why the next equation follows

$$\Sigma_i(t,T)=\int_t^T\sigma_i(t,u)du \tag{V3-08-01}$$

**Everyday explanation:** A bond responds to all the forward-rate shocks between now and its maturity.

**Math decoder:** Sigma_i is integrated forward volatility for factor i.

**Intermediate mathematical steps:** Since log P=-int_t^T f(t,u)du, its diffusion coefficient is -Sigma_i.

#### Step 2: why the next equation follows

$$\frac{dP(t,T)}{P(t,T)}=\left[r_t-\int_t^T\alpha(t,u)du+\frac12\sum_{i,j}\rho_{ij}\Sigma_i\Sigma_j\right]dt-\sum_i\Sigma_i dW_i \tag{V3-08-02}$$

**Everyday explanation:** Bond-price drift contains the short rate, forward drift and the Itô covariance correction.

**Math decoder:** rho_ij is factor correlation; P is bond price; r_t is short rate.

**Intermediate mathematical steps:** Apply stochastic Leibniz rule to the integral of forward rates, then Itô to the exponential. Keep every covariance cross term.

#### Step 3: why the next equation follows

$$\alpha(t,T)=\sum_{i,j}\sigma_i(t,T)\rho_{ij}\int_t^T\sigma_j(t,u)du \tag{V3-08-03}$$

**Everyday explanation:** No-arbitrage fixes the drift from the volatility structure, including correlated factors.

**Math decoder:** alpha is HJM forward drift; rho_ij is instantaneous correlation.

**Intermediate mathematical steps:** Set bond drift equal to r_t under the money-market measure. Integrate alpha over maturity and differentiate the resulting quadratic covariance identity with respect to T.

**Cross-check and scope:** The identities in this sequence are model-specific. Before pricing a new contract, verify the measure, initial and boundary conditions, existence of the required expectations, and the payoff currency. Where a theorem is invoked, its full hypotheses and proof remain a separate completion requirement.


## How HJM volatility forces its own drift

**A picture before the algebra.** You can choose how the yield curve wiggles, but not independently how it drifts. If the drift is inconsistent, two ways of financing the same bond would disagree.

### Derivation, line by line in words

Let $P(t,T)=\exp[-\int_t^Tf(t,u)du]$. With $df(t,T)=\alpha(t,T)dt+\sum_i\sigma_i(t,T)dW_i$, define $\Sigma_i(t,T)=\int_t^T\sigma_i(t,u)du$. Stochastic Leibniz gives $d\log P=[r_t-\int_t^T\alpha(t,u)du]dt-\sum_i\Sigma_i dW_i$. Itô adds $\tfrac12\sum_{i,j}\rho_{ij}\Sigma_i\Sigma_jdt$ to $dP/P$. Setting the bond drift equal to $r_t$ under the money-market measure, then differentiating in $T$, yields the HJM drift restriction. A Cheyette realization is a particular finite-dimensional representation satisfying that restriction under its stated volatility separability and state conventions, not a license to choose an arbitrary drift.

**Math decoder and intuition checkpoint.** The model state is the quantity whose future we track. A generator describes the local average change of functions of that state. A transform trades time or space for an algebraic parameter. An absorbing boundary removes paths on their first forbidden crossing. A conditional expectation averages only over paths consistent with stated information. In every case, read the equation together with its domain, probability measure and initial or terminal condition.

**What would invalidate the shortcut?** Curve fitting is not the same as matching an entire swaption smile; the Cheyette bond identity is tied to its particular state normalization and dynamics. Different Cheyette state normalizations change bond reconstruction formulas.

**Self-test for the reader:** (1) identify the state and its units; (2) explain why the payoff depends on the full path; (3) identify the exact boundary or stopping rule; (4) reproduce the derivation on paper; (5) recover a known simpler limit; (6) explain what additional data or theorem would be required for a market calibration.


## Cheyette bond maturity and curve consistency

### Step 1. Derive and interpret

$$B(t,T)=\frac{1-e^{-\kappa(T-t)}}\kappa,\qquad\lim_{T\downarrow t}B(t,T)=0 \tag{V5-08-01}$$

**Everyday explanation:** As maturity approaches today, there is no time for rate uncertainty to affect the bond.

**Math decoder:** B is the duration loading; kappa is mean-reversion; T-t is time remaining.

**Every intermediate step:** Step 1: expand exp[-kappa(T-t)]=1-kappa(T-t)+O((T-t)²). Step 2: divide by kappa. Step 3: B tends to zero as T tends to t.

### Step 2. Derive and interpret

$$P(t,t)=\frac{P(0,t)}{P(0,t)}e^0=1 \tag{V5-08-02}$$

**Everyday explanation:** A bond paying one unit immediately must be worth one unit, whatever the state of the yield curve.

**Math decoder:** P(t,t) is the maturity-date discount factor; the ratio of identical initial-curve terms is one.

**Every intermediate step:** Step 1: insert T=t into the Cheyette bond representation. Step 2: B=0 makes the x and y terms vanish. Step 3: the initial-curve ratio is one. Step 4: test this identity across random states and near-zero kappa.

## Worked application: converting mathematics into a barrier price

1. **Write the contractual event first.** Specify the monitored observable, currency, knock-in/knock-out direction, equality convention, fixing schedule, rebate timing and settlement unit.

2. **Write the state process and measure.** Record drift, diffusion, correlations, jumps, discount factor, numeraire and the state variables needed to remember path history.

3. **Derive the alive domain.** Translate the barrier from the contractual observable to the state coordinates; do not assume it becomes a flat wall.

4. **Apply the exact mathematical object above.** Use a killed semigroup, first-hit transform, PDE with absorption, or a path simulation with continuous-monitoring correction as appropriate.

5. **Integrate the actual payoff.** For a terminal cashflow $g(X_T)$, **only when** the modeled state is Markov, the rate $r$ is deterministic and the killed transition density exists, the general template is:

$$V_0=e^{-rT}\int_D g(y)p^A(T,y\mid x)\,dy. \tag{DEV-08-06}$$

**Everyday explanation:** Add every surviving destination, multiply by the reward there, then discount the total back to today.

**Math decoder:** $V_0$ is today’s price; $r$ is deterministic continuously compounded interest; $D$ is the alive state domain; $p^A$ is the killed transition density; $g(y)$ is terminal payoff. With stochastic discounting or a path-dependent state, this formula must be replaced by the corresponding discounted joint-state expectation.

6. **Cross-check against a simpler model.** Remove one factor, set a correlation to zero, shrink vol-of-vol, or reduce a barrier to a known Brownian reflection case.

7. **Stress difficult parameter corners.** Test near-wall starts, small maturity, large maturity, very narrow corridors, almost singular correlation and boundary degeneracy.

## Independent validation and failure-mode checklist

- **Analytical:** prove boundary values, terminal limits, positivity for nonnegative claims and monotonicity only when contractual payoff ordering justifies it.
- **Numerical:** run at least three grid/step resolutions and compare independent methods, not just two settings of the same implementation.
- **Stochastic:** report confidence intervals, seeds, discretization bias and bridge treatment; simulation is not exact continuous monitoring merely because time steps are small.
- **Calibration:** identify the quote conventions, objective, weights, regularization, data date and whether parameters are identifiable.
- **Implementation:** test zero/negative rates, degenerate volatilities, barrier-at-spot, overflow/underflow and invalid correlation matrices.
- **Model risk:** explain what the chosen model does not imply about path distributions even if all vanilla prices fit.

## Secondary-school recap

A financial barrier is a rule about an entire journey. A formula that describes only the final destination cannot usually tell us whether the journey crossed a forbidden line. The methods in this chapter add the missing path information in different ways. The equations may look intimidating, but each is built from a small set of operations: adding, multiplying, taking a slope, measuring uncertainty and averaging many possible outcomes.

## Selected literature and attribution

- Heath Jarrow Morton 1992 Econometrica
- Pirjol and Zhu 2018 DOI 10.1007/s00780-018-0367-5
- TensorFlow Quant Finance quasi-Gaussian HJM documentation

### Why bond prices and rate barriers move oppositely

Suppose a bond promises $100 in two years. If market discount rates rise while everything else stays equal, the amount investors pay today for that fixed $100 generally falls. Therefore a bond-price **lower** barrier can correspond to an interest-rate **upper** barrier. In a two-factor model the bond price depends on both rate factors, so the boundary is a line or curve in a two-dimensional state space, not simply one fixed short-rate number.

### One random shock, two states, and a bond

In the stated Cheyette normalization, $x_t$ records the current short-rate displacement and $y_t$ records accumulated variance effects. Even though only $x_t$ receives a direct Brownian shock, the bond price depends on **both**. At maturity $T=t$, the bond must pay exactly one unit, so $P(t,t)=1$; this follows because its duration loading $B(t,t)=0$. That is a useful check, but fitting the starting yield curve alone does not prove that the model matches swaption prices or barrier probabilities.

# 26. Practical validation: compare the right quantities

### 🔍 Chapter Decoder: Jargon, Intuition & Mathematical Anatomy

#### Before the Jargon: Why Does This Idea Exist?

**Meet the idea in everyday life.** A price may look smooth while tiny changes in spot make a grid node jump from alive to knocked out. Differentiating such numerical noise can produce enormous false Delta or Gamma. A derivative formula is only as trustworthy as the smoothness and accuracy of the function being differentiated.

**Build it from what we already know.** Five-point finite differences combine several nearby prices to cancel leading Taylor errors for sufficiently smooth functions. Complex-step differentiation can avoid subtraction when the pricing implementation is holomorphic and preserves complex values. Automatic differentiation propagates derivatives through the actual computational graph.

**How it fits the earlier mathematics, and what changes.** A central bump crossing a knockout wall invalidates the smoothness assumption; use alive-side derivatives and independent convergence checks. Automatic differentiation does not correct a wrong payoff or model, and complex-step cannot pass unchanged through max, abs, clipping or real-only quadrature.


**The Big Picture (Plain-English Summary):**
Bumping spot by a tiny amount across a discontinuous barrier produces garbage Greeks; 5-point stencils, complex-step perturbations, and AD keep sensitivity calculations smooth and auditable. Building on Chapter 25, this chapter adds the next layer of mathematical or practical machinery. The goal is to connect the contractual question to a precise mathematical object without mistaking an approximation for an identity.

#### 1. New Jargon & Mathematical Dictionary
| Jargon / Symbol | Layman Intuition | Mathematical Definition & Role in This Chapter |
| :--- | :--- | :--- |
| **5-Point Central Stencil (O(h4))** | Five-point central differences cancel lower Taylor error terms for smooth prices. | Five-point central differences cancel lower Taylor error terms for smooth prices. |
| **Algorithmic Differentiation (AD)** | Algorithmic differentiation propagates derivatives through an implemented computational graph. | Algorithmic differentiation propagates derivatives through an implemented computational graph. |
| **Complex-Step Differentiation** | Complex-step differentiation uses imaginary perturbations when the pricer is analytic. | Complex-step differentiation uses imaginary perturbations when the pricer is analytic. |
| **Pin-Risk / Barrier Discontinuity** | Pin risk and barrier discontinuities make derivatives unstable near contractual walls. | Pin risk and barrier discontinuities make derivatives unstable near contractual walls. |

#### 2. Step-by-Step Mathematical Demystification
- **Physical / Probabilistic Intuition:** Bumping spot by a tiny amount across a discontinuous barrier produces garbage Greeks; 5-point stencils, complex-step perturbations, and AD keep sensitivity calculations smooth and auditable.
- **Reading the Core Formula Left-to-Right:** The five-point stencil cancels leading Taylor errors for a smooth function; complex-step reads the imaginary response of a holomorphic numerical function without subtracting two close real prices.
- **The #1 Practitioner & Numerical Trap:** Do not cross the knocked-out boundary with symmetric bumps. Complex-step fails through nonanalytic max/abs/branching or real-only solvers, and AD differentiates the implemented approximation rather than proving its model correct.

**Core mathematical anatomy (notation consistent with this chapter):**

$$
\begin{aligned}f^{\prime}(x)&\approx\frac{-f(x+2h)+8f(x+h)}{12h}\\&\quad+\frac{-8f(x-h)+f(x-2h)}{12h},\\f^{\prime}(x)&\approx\frac{\Im f(x+ih)}{h}.\end{aligned}
$$

**Symbol-by-symbol checkpoint:** Read every variable using the definitions in the dictionary above and the chapter below. Check the pricing measure, units, survival event, maturity and boundary conditions before reusing this equation in a different model.


The notebook includes three additional numerical comparisons:

1. **Exact single-barrier bridge quadrature vs reflection:** same continuously monitored Black–Scholes payoff, two independent numerical routes. These should agree closely.
2. **Moving exponential barrier, FFT vs cell quadrature vs exact reflection:** the exact formula is the benchmark. Both time-sliced numerical methods have monitoring bias, and increasing spatial resolution without increasing time steps will not remove it.
3. **One-forward Gauss–Hermite vs lognormal vanilla formula, and two-forward LMM toy simulation:** the first is an accurate one-dimensional expectation check; the second is an illustrative multi-factor path calculation, not a complete market pricer.

### A non-negotiable rule

**Never interpret FFT speed as evidence of pricing accuracy.** Always record grid spacing, time step, boundary truncation, numerical integration tolerance, error against a known limiting case, and wall-clock time. A fast answer to the wrong stopping-time problem is still wrong.

## Additional references

- **[R18]** CME Group (2025), *Pricing and Hedging USD SOFR Interest Rate Swaps with SOFR Futures*. Reference for contemporary SOFR futures and compounding conventions.
- **[R19]** Gairat, A., Gorovoy, V. and Shcherbakov, V. (2025/2026), *Explicit local volatility formula for Cheyette-type interest rate models*, arXiv:2506.23876. Research on fixed-income local volatility and calibration.
- **[R20]** Brace, A., Gatarek, D. and Musiela, M. (1997), *The Market Model of Interest Rate Dynamics*. Mathematical Finance, 7(2), 127–155. Foundational BGM/LMM reference.
- **[R21]** Heath, D., Jarrow, R. and Morton, A. (1992), *Bond Pricing and the Term Structure of Interest Rates: A New Methodology for Contingent Claims Valuation*. Econometrica, 60(1), 77–105. HJM foundations.
- **[R22]** Guyon, J. and Henry-Labordère, P. (2012), *Being Particular About Calibration*. Risk, January, 92–97. Particle method for Local Stochastic Volatility (LSV) leverage calibration.




### 26.1 A reproducible benchmark matrix

For each model, fix a contract and then vary one numerical dimension at a time. **Black–Scholes:** compare exact reflection, exact bridge quadrature, image series, CRR/LR and MC. **Moving Black–Scholes barrier:** compare exponential-barrier exact price against FFT and cell quadrature at several time and space resolutions. **HW1F:** first verify bond calibration, then refine PDE rate grid, time grid and remote boundary separately, and finally compare against MC with several step counts. **SABR:** check $\nu\to0$ against Black–Scholes, then refine the two spatial dimensions, time steps and volatility truncation before comparing against bridge-corrected MC.

### 26.2 Acceptance criteria are model-dependent

A price tolerance such as $10^{-6}$ is meaningful only after specifying price units and notional. For a rate payoff measured in decimal-rate units, $10^{-4}$ represents one basis point of the underlying rate payoff before notional/accrual scaling. For an FX option priced in domestic currency per unit notional, the same numerical tolerance has a different economic meaning. Always translate numerical error into a trade-relevant metric.

### 26.3 Integrity checklist for this manuscript

- Every numbered chapter must contain an actual derivation, not merely a list of methods.
- Every equation must define its variables and state the measure, boundary and payoff assumptions.
- Every advanced numerical technique must distinguish implemented code from proposed architecture.
- Every figure must have a working link or an explanatory fallback.
- Every numerical result must state whether it is exact, deterministic-discretized or Monte Carlo estimated.
- Bibliographic details not verified from a primary source must remain marked as provisional.

## 26.4 Numerical Barrier Greeks: 5-Point Stencils, AD, and Edge Cases

When closed-form reflection is unavailable—such as for moving barriers via FFT (Chapter 23), Volterra/quadrature schemes (Chapter 22), Cheyette/G2++ rate models (Chapter 25), or 2D SABR/SLV PDEs (Chapters 14 & 20)—Greeks must be computed numerically without amplifying discretization noise or tripping over the barrier discontinuity.

### 1. 5-Point Central Finite Differencing (Fourth-Order Accuracy)

For a smooth pricing output $V(\theta)$ with respect to parameter $\theta$ (e.g., $S_0, \sigma, r$, or an initial curve node), standard 2-point central differencing leaves an $O(h^2)$ truncation error. A **5-point central stencil** eliminates the $O(h^2)$ error term, achieving $O(h^4)$ accuracy:

$$\boxed{\frac{\partial V}{\partial \theta} \approx \frac{-V(\theta + 2h) + 8V(\theta + h) - 8V(\theta - h) + V(\theta - 2h)}{12h}.} \tag{124a}$$

The matching $O(h^4)$ second derivative (Gamma / Volga) is:

$$\boxed{\frac{\partial^2 V}{\partial \theta^2} \approx \frac{-V(\theta + 2h) + 16V(\theta + h) - 30V(\theta) + 16V(\theta - h) - V(\theta - 2h)}{12h^2}.} \tag{124b}$$

For mixed cross-Greeks such as **Vanna** ($\partial_{S\sigma} V$), apply a 2D tensor central difference or differentiate grid-native $\Delta(S_0; \sigma \pm h_\sigma)$ with respect to $\sigma$:

$$\frac{\partial^2 V}{\partial S_0 \partial \sigma} \approx \frac{-\Delta(S_0; \sigma + 2h_\sigma) + 8\Delta(S_0; \sigma + h_\sigma) - 8\Delta(S_0; \sigma - h_\sigma) + \Delta(S_0; \sigma - 2h_\sigma)}{12h_\sigma}. \tag{124c}$$

**Bump-size selection rule:**
* For machine-precision analytic or dense quadrature pricers ($\epsilon_{\text{mach}} \approx 10^{-16}$), balance truncation error $O(h^4)$ against roundoff $O(\epsilon_{\text{mach}}/h)$ via $h \approx \epsilon_{\text{mach}}^{1/5}\max(|{}\theta{}|, 1) \approx 10^{-3}$ to $10^{-4}$ (relative bump $0.05\%$–$0.1\%$).
* **Solver-noise amplification trap:** If $V(\theta)$ comes from adaptive quadrature with tolerance $\tau_{\text{quad}} = 10^{-8}$, dividing by $12h^2$ with $h = 10^{-4}$ magnifies solver noise by $10^8$, destroying Gamma and Volga. Tighten solver tolerance to $10^{-13}$ or widen $h \sim \tau_{\text{quad}}^{1/6}$.

### 2. Automatic Differentiation (AD) & Complex-Step Differentiation

* **Complex-Step Derivative (for analytic/quadrature pricers without AD):** If your pricer uses real analytic functions (no `abs`, `max`, or discontinuous `if` branches), perturbing along the imaginary axis eliminates subtractive cancellation completely:
  $$\frac{\partial V}{\partial \theta} = \frac{\operatorname{Im}[V(\theta + i h)]}{h} + O(h^2), \qquad h = 10^{-20}. \tag{124d}$$
  *Caveat:* Standard `scipy.integrate.quad` and real FFT routines strip imaginary parts unless written with complex-safe NumPy primitives.
* **Adjoint Algorithmic Differentiation (AAD):** Often useful for multi-factor rate models (Cheyette, LMM, G2++) and SLV particle/PDE engines where sensitivities to dozens of curve nodes or local-vol pillars are required. Recording the computational tape (e.g., via JAX, PyTorch, or C++ operator-overloading AAD) yields **all** first-order Greeks in $2\times$–$4\times$ the cost of one forward pricing run, completely free of bump-size tuning. Forward-over-reverse AD (`jvp` of `grad`) computes exact Vanna and Volga cleanly.

### 3. Critical Edge Cases and Traps in Numerical Barrier Greeks

1. **Barrier Boundary Clipping ($S_0 - 2h \le H$):**
   When $S_0$ is close to $H$ (e.g., $S_0 = 80.10, H = 80.00$), a 5-point central stencil with $h = 0.10$ evaluates $S_0 - 2h = 79.90 < H$, where $V \equiv 0$. Because $V(S_0)$ has a **kink** at $S_0 = H$ ($\Delta_{DO}(H^-) = 0$ while $\Delta_{DO}(H^+) > 0$), central differencing across $H$ mixes alive values with dead zeros and creates severe artificial Gamma spikes.
   * **Conditional numerical workaround:** A one-sided 5-point forward stencil avoids evaluating knocked-out spot states, but only has its formal fourth-order accuracy when the alive-side price is sufficiently smooth and the grid is stable. Use it only after one-sided convergence tests:
     $$\Delta_{DO}(S_0) \approx \frac{-25V(S_0) + 48V(S_0+h) - 36V(S_0+2h) + 16V(S_0+3h) - 3V(S_0+4h)}{12h}. \tag{124e}$$
2. **Grid-Pinning / Barrier Crossing Jitter (FFT & Lattices):**
   In `moving_barrier_fft` or binomial trees, the barrier mask $\mathbf{1}_{\{x > h(t_i)\}}$ is applied at discrete grid nodes. If bumping $S_0 \to S_0 + h$ or $H \to H + h$ causes the barrier to cross a grid node, $V(\theta)$ jumps as a step function, giving $\Delta \approx 0$ between nodes and $\Delta \to \infty$ across a node.
   * **Fix:** Shift the *entire spatial grid* rigidly with $S_0$ (pinning $S_0$ to the exact same node index) when bumping $S_0$, or apply Brownian-bridge sub-grid survival weights near the wall.
3. **Pathwise Differentiation with Bridge Weights in Monte Carlo:**
   In `hw_mc_ko` or `sabr_bridge_mc`, naive pathwise differentiation fails because $\mathbf{1}_{\{\tau > T\}}$ is discontinuous. Replacing the indicator with smooth Brownian-bridge survival weights $B_i$ (Chapter 9) can smooth the estimator on surviving endpoint regions; differentiability at the boundary, payoff kink, and validity under the chosen stochastic model still require care. Where justified, differentiate the product $\prod_i B_i$ alongside the terminal payoff (clamping $B_i = 0$ cleanly if $S_{t_i} \le H$) for low-variance MC Delta and Vega.
4. **Cheyette / Markov-Functional State-Map Jacobian ($\partial R / \partial X$):**
   In Cheyette or Markov-functional models (Chapter 25), the barrier is observed on a swap rate $R(t) = F(t, X_t)$ while the solver evolves the Markov state $X_t$. By the chain rule,
   $$\frac{\partial V}{\partial R_0} = \frac{\partial V}{\partial X_0} \cdot \left(\frac{\partial F(0, X_0)}{\partial X_0}\right)^{-1}. \tag{124f}$$
   In extreme negative-rate regimes where $\partial_X F \approx 0$, this Jacobian explodes; enforce bracketed monotonic root-finding when bumping $R_0$.

---

# Appendix A. Step-by-Step Symbolic Derivation of Down-and-Out Call Vanna — Eq. (26e)

Equation (26e) expresses $\text{Vanna}_{DO} = \frac{\partial^2 C_{DO}}{\partial S_0 \partial \sigma} = \frac{\partial \Delta_{DO}}{\partial \sigma}$ in closed form. Because $\sigma$ enters both the standard normal arguments and the drift-reflection exponent $\lambda = \frac{r - q}{\sigma^2} + \frac{1}{2}$, differentiating $\Delta_{DO}$ term-by-term prevents sign errors.

Start from Equation (26b) for $K \ge H$:

$$\Delta_{DO} = \underbrace{e^{-qT}\Phi(d_1)}_{T_1} + \underbrace{\frac{2\lambda - 2}{S_0}\,w(S_0)\,C_{BS}(S_0^*, K)}_{T_2} + \underbrace{\left(\frac{H}{S_0}\right)^{2\lambda} e^{-qT}\Phi(\widetilde d_1)}_{T_3}, \tag{A.1}$$

where $w(S_0) = (H/S_0)^{2\lambda - 2}$, $S_0^* = H^2/S_0$, $\frac{\partial \lambda}{\partial \sigma} = -\frac{2(r-q)}{\sigma^3}$, and $\frac{\partial w}{\partial \lambda} = 2\ln\!\left(\frac{H}{S_0}\right) w(S_0)$.

1. **Differentiating $T_1$ (Vanilla Call Delta):**
   Using $\frac{\partial d_1}{\partial \sigma} = -\frac{d_2}{\sigma}$,
   $$\frac{\partial T_1}{\partial \sigma} = e^{-qT}\phi(d_1)\left(-\frac{d_2}{\sigma}\right) = \text{Vanna}_{BS}(S_0, K). \tag{A.2}$$

2. **Differentiating $T_2$ (Image-Weight Slope Term):**
   Apply the triple product rule to $\frac{2\lambda - 2}{S_0} \cdot w(S_0) \cdot C_{BS}(S_0^*, K)$:
   $$\frac{\partial T_2}{\partial \sigma} = \frac{2}{S_0}\frac{\partial \lambda}{\partial \sigma}\,w(S_0)\,C_{BS}(S_0^*, K) + \frac{2\lambda - 2}{S_0}\frac{\partial w}{\partial \lambda}\frac{\partial \lambda}{\partial \sigma}\,C_{BS}(S_0^*, K) + \frac{2\lambda - 2}{S_0}\,w(S_0)\,\mathcal V_{BS}(S_0^*, K), \tag{A.3}$$
   where $\mathcal V_{BS}(S_0^*, K) = \frac{\partial C_{BS}(S_0^*, K)}{\partial \sigma} = S_0^* e^{-qT}\phi(\widetilde d_1)\sqrt{T}$.

3. **Differentiating $T_3$ (Reflected Spot Delta Term):**
   Note that $\left(\frac{H}{S_0}\right)^{2\lambda} = \exp\!\left(2\lambda \ln\frac{H}{S_0}\right)$ and $\frac{\partial \widetilde d_1}{\partial \sigma} = -\frac{\widetilde d_2}{\sigma}$:
   $$\frac{\partial T_3}{\partial \sigma} = 2\ln\!\left(\frac{H}{S_0}\right)\frac{\partial \lambda}{\partial \sigma}\left(\frac{H}{S_0}\right)^{2\lambda} e^{-qT}\Phi(\widetilde d_1) + \left(\frac{H}{S_0}\right)^{2\lambda}\underbrace{e^{-qT}\phi(\widetilde d_1)\left(-\frac{\widetilde d_2}{\sigma}\right)}_{\text{Vanna}_{BS}(S_0^*, K)}. \tag{A.4}$$

4. **Summing (A.2), (A.3), and (A.4):**
   Grouping the $\frac{\partial \lambda}{\partial \sigma}$ terms together reproduces Equation (26e) identically. Any symbolic algebra engine (e.g., SymPy) or complex-step finite-difference test ($h = 10^{-20}$) can verify each term independently.

---

# Appendix B. Structured Products, Desk Playbooks, and Real-World Barrier Use Cases

> **Contract-interpretation update:** The introductory product sketches below are illustrative only. For precise autocallable/Lizard, KIKO, TARF, monitoring, event ordering, cashflow and conduct-control definitions, **Appendix E supersedes any abbreviated description in Appendix B**. Product names alone do not determine legal payoffs.


Mathematical formulas tell you what a barrier option is worth; market structure tells you *why* someone traded it. In practice, barriers rarely trade as isolated vanilla-plus-wall tickets. Instead, they are embedded inside hedging packages, retail yield-enhancement notes, and exotic volatility trades.

## B.1 Corporate Hedging vs. Yield Enhancement (Why Clients Trade Barriers)

| Participant & Goal | Typical Structure | Embedded Barrier Mechanics | Economic Trade-Off |
|---|---|---|---|
| **Corporate / Exporter Hedging** (reduce upfront option premium) | **Knock-Out Forward / Seagull / Range Forward** | Buy ATM call (or put) with an **up-and-out** (or down-and-out) barrier, or sell a **knock-in** wing to subsidize the hedge | Cheaper protection when spot stays inside a normal macro range; protection vanishes if a tail breakout hits the KO wall |
| **Private Bank / Retail Yield Enhancement** (earn above-market coupon) | **Reverse Convertible (RC) / Barrier Reverse Convertible (BRC) / Discount Certificate** | Investor is long a bond and **short a down-and-in put** (barrier $H \approx 60\%\text{–}80\%$ of $S_0$) | Investor collects rich coupon funded by selling downside barrier put; suffers full equity loss if $H$ is breached |
| **Directional Leveraged Speculation** | **Knock-Out Warrant / Turbo Certificate** | Deep-ITM call or put with a knock-out barrier set near the strike ($H \approx K$) | High leverage and near-zero time value, but instant total wipeout upon intraday touch |

## B.2 Complex Strategist Payoffs: Autocallables, Lizards, KIKOs, and Bermudan Hybrids

Structured-product strategists combine barriers with path-dependent coupons and early-redemption features to engineer specific yield and risk profiles:

1. **Autocallables (Phoenix & Snowball Notes):**
   * **Mechanism:** On periodic observation dates $t_1 < t_2 < \dots < t_M$, if the underlying (or worst-of basket) closes at or above an **autocall barrier** $B_{\text{call}}(t_i)$ (often $100\%$ of $S_0$, or stepping down over time), the note terminates early and pays $100\% + \text{coupon}$. At maturity $T$, if never called, principal is protected unless a **down-and-in put barrier** $H_{\text{KI}}$ (e.g., $60\%$) was breached.
   * **Desk risk profile:** The dealer is short a strip of digital call barriers (autocalls) and long a down-and-in put. As spot rallies toward $B_{\text{call}}$, the dealer's vega flips from short to long, forcing heavy dynamic delta-hedging adjustments near observation dates.
2. **Autocallable with a "Lizard" Feature:**
   * **Mechanism:** A **Lizard** adds an early defensive exit trigger—typically on the first or second observation date (e.g., Month 6 or Month 12)—where the note autocalls at par plus coupon if spot is above a **lowered initial trigger** (say $85\%$ or $90\%$ of $S_0$) even though the main autocall barrier sits at $100\%$.
   * **Why strategists use it:** If the underlying dips moderately early on, the Lizard feature lets the investor escape early with full principal and accrued coupon instead of staying trapped in a multi-year note exposed to the $60\%$ knock-in put. Pricing requires multi-slice PDEs or Monte Carlo with time-dependent upper/lower step barriers.
3. **KIKO (Knock-In Knock-Out) Options & Target Redemption Forwards (TARFs):**
   * **Mechanism:** Widely used in FX (e.g., USD/JPY, EUR/USD, USD/CNH) and commodity hedging. An exporter buys a strip of forwards at an enhanced rate $K_{\text{fav}}$ better than market forward:
     * If spot moves favorably, the contract **knocks out** once cumulative profit hits a target cap (TARF) or spot touches an upper KO barrier $U$.
     * If spot moves adversely past a **knock-in barrier** $L$, the exporter is forced to sell $2\times$ (or $3\times$) notional at the unfavorable strike $K_{\text{fav}}$.
   * **Potential asymmetry:** Target caps and leveraged knock-in obligations can create substantial asymmetric losses. Whether losses are legally or economically unbounded depends on the underlying, quote convention, leverage, settlement and contract terms.
4. **Bermudan + Barrier Hybrids (Callable Knock-Out Notes & Bermudan KO Swaptions):**
   * **Mechanism:** Combines **issuer/holder discretionary exercise** on discrete dates $\{t_1, \dots, t_M\}$ (Bermudan optimal stopping) with a **continuous or discrete knock-out barrier** $H$.
   * **Pricing architecture:** At every Bermudan exercise date $t_k$, backward induction (PDE or Longstaff–Schwartz regression) compares exercise value against continuation value *inside the alive domain* $D_{t_k}$, imposing $V(t_k, S) = 0$ outside $D_{t_k}$:
     $$V(t_k, S) = \mathbf 1_{\{S \in D_{t_k}\}} \max\!\Big(g_{\text{ex}}(S, t_k),\; \mathcal K_{\Delta t} V(t_{k+1}, \cdot)(S)\Big). \tag{B.1}$$
     In rates, **Bermudan knock-out swaptions** or **callable range accruals** couple Hull–White / G2++ / Cheyette dynamics with absorbing swap-rate or CMS-spread boundaries.

## B.3 How Hedge Funds and Exotic Desks Trade Barriers

* **Skew & Forward-Smile Relative Value:** Equity-index skew, correlation and volatility dynamics can materially change barrier survival and hedging costs. The direction of a down-and-out call price adjustment relative to constant-volatility Black–Scholes is **parameter- and calibration-dependent**; negative spot–vol correlation alone does not prove it is cheaper. Any relative-value claim needs matched vanilla calibration and a reproducible scenario analysis.
* **Vanna & Volga Harvesting:** Exotic dealers may accumulate material Vanna and Volga exposures near knock-in barriers; their signs depend on inventory and hedges. Volatility funds take the other side by trading barrier spreads or risk-reversal/butterfly packages calibrated to the desk's hedging pain points.
* **Worst-Of Basket Correlation Dispersion:** Multi-asset autocallables depend on the running minimum of $N$ stocks ($\min_{i} S_t^{(i)} \le H$). Correlation changes the probability that at least one constituent hits a barrier; its effect on issue economics and coupon is structure-, payoff- and calibration-dependent. Hedge funds trade single-stock vs. index volatility and correlation swaps against dealer autocallable hedging flows.

## B.4 The Dark Side: Manipulation, Window-Dressing, and "Cheating"

Because barrier payoffs are discontinuous at $S_t = H$ and create massive delta/gamma cliffs for dealers, barriers have a long history of market-conduct disputes:

1. **Potential barrier pushing and fixing-window abuse (prohibited conduct):**
   * If a dealer is short a large **down-and-out** option (meaning the dealer owes a large payout *unless* $H$ is touched), the dealer profits immediately if spot briefly ticks through $H$. Conversely, if a hedge fund holds a knock-in or digital barrier paying upon touch, aggressive selling or buying right before an illiquid FX cut-off (e.g., Tokyo fix, WM/Reuters 4:00 PM fix, or NY 10:00 AM cut) can push spot across $H$ to trigger or extinguish the contract.
   * **Contractual defense:** The applicable confirmation, definitions and calculation-agent provisions determine the observation source, fixing rules and dispute process. Do **not** assume a universal ISDA minimum-trade-size or venue threshold: these protections must be checked in the actual trade documents.
2. **Disguising Tail Leverage Inside "Zero-Cost" KIKOs:**
   * Historically, aggressive sales desks marketed leveraged KIKO forwards to corporate treasurers as "zero-cost enhanced forwards." Because the knock-in barrier was set far out-of-the-money, the initial mark-to-market looked benign while hiding massive **Volga** and **gap-risk** exposure. Large FX shocks, including the 2008 crisis and 2015 CHF unpegging, illustrate why leveraged barrier structures can produce severe losses; individual cases require transaction-specific evidence.
3. **Model-vs.-Fixing Mismatch ("Shadow Hedging"):**
   * Pricing a discrete-fixing barrier (observed only at daily closes) using a **continuously monitored** analytical formula—or vice versa—can cause material valuation differences; their size must be quantified for the contract and market. Similarly, over-hedging near a barrier pin ("pin risk") without disclosing liquidity impact can create conduct, disclosure, market-impact and valuation-control concerns. Specific enforcement outcomes require case-specific citations.

## How to use the companion code

1. Install Python with `numpy`, `scipy`, `matplotlib` and Jupyter.
2. Extract the entire ZIP; keep the notebook beside `barrier_pricers.py`, `advanced_pricers.py` and `integration_pricers.py`.
3. Open `Barrier_Options_Laboratory.ipynb` and run all cells in order.
4. Compare the exact, quadrature, bridge MC and finite-difference values before experimenting with parameters.
5. Treat the SABR simulator as a deliberately *biased* demonstration, not a production continuous-monitoring pricer.

### Closing thought

A barrier option asks a wonderfully inconvenient question: not just *where did the market finish?* but *where did it wander on the way?* Reflection turns that path question into Gaussian arithmetic in special cases. First passage, killed kernels, conditional bridges, PDEs and integral transforms extend the same idea far beyond Black–Scholes. The smartest pricing engine is not necessarily the one that simulates the most paths. It is the one that exploits the most structure **without pretending the structure is there when it isn't**.


---

# Appendix C. A friendly mathematical notation dictionary: how to read the symbols, and why mathematicians write them that way

> **For the junior quant, the curious coder, and the reader who last saw calculus sometime during the reign of the dinosaurs.** None of these symbols is magic. Most are compact instructions about *what is varying*, *what is being averaged*, or *which paths survive*. Read the equation like a sentence before trying to calculate it.

## C.1 The grammar of an equation

| Notation | Say it aloud | What it means | Why write it this way? |
|---|---|---|---|
| $x=y$ | x equals y | Two expressions describe the same quantity | An identity can be checked from either side. |
| $x\equiv y$ | x is defined as y / identically y | Definition or identity, depending on context | Separates definitions from empirical approximations. |
| $x\approx y$ | x approximately equals y | Numerical or asymptotic approximation | Signals error may remain. |
| $x\propto y$ | x is proportional to y | A constant multiple relates them | Highlights scaling rather than a precise coefficient. |
| $x\to0$ | x tends to zero | Limit of increasingly small values | Useful for checking model limiting cases. |
| $f(x)$ | f of x | A rule mapping input x to output | Makes the input explicit. |
| $f'(x)$, $f''(x)$ | first / second derivative | Slope / curvature | Risk sensitivities are derivatives of a price function. |
| $\partial_x f$ | partial f with respect to x | Change x while holding other inputs fixed | Necessary when $f$ depends on spot, time and volatility. |
| $\partial_{xy}f$ | mixed partial derivative | How x-sensitivity changes as y changes | This is the SABR correlation term and Vanna. |
| $\int_a^b f(x)\,dx$ | integral from a to b | Add infinitesimal contributions across an interval | Pricing is a weighted average over outcomes. |
| $\sum_{j=1}^n a_j$ | sum from j=1 to n | Add a finite collection | Trees, quadrature and spectral series. |
| $\prod_{j=1}^n a_j$ | product from j=1 to n | Multiply terms | Survival over successive conditional bridge segments. |
| $\inf\{t:\cdots\}$ | earliest time satisfying condition | First hitting time | Barriers care about the first touch, not only the last price. |
| $\sup_{0\le t\le T}S_t$ | largest price along the path | Running maximum | Upper barrier trigger. |
| $\mathbf1_{\{A\}}$ | indicator of event A | 1 when A occurs, 0 otherwise | Turns a payoff on or off. |
| $\max(x,0)=x^+$ | positive part | Ignore negative payoff | European call payoff. |
| $\mid$ | given / conditional on | Restrict attention to specified information | Bridge survival is conditional on endpoints. |
| $\mathbb P(A)$ | probability of A | Likelihood of an event | Hitting probabilities. |
| $\mathbb E[X]$ | expectation of X | Probability-weighted average | Risk-neutral valuation. |
| $\operatorname{Var}(X)$ | variance of X | Expected squared deviation from its mean | Volatility and MC uncertainty. |
| $\operatorname{Cov}(X,Y)$ | covariance | How two quantities move together | Correlated SABR shocks. |
| $\sim$ | is distributed as | Specifies a random variable's probability law | $Z\sim N(0,1)$ is a standard normal. |
| $\Phi(z)$ | Phi of z | Probability a standard normal is at most z | Closed-form Gaussian integrals. |
| $\phi(z)$ | phi of z | Standard-normal density at z | Differentiating $\Phi$ and computing kernels. |
| $\mathcal O(h^p)$ | order h to p | Error scales no worse than a constant times $h^p$ near zero | Describes asymptotic discretization accuracy, not a guarantee at one grid. |
| $\nabla$, $\mathcal L$ | gradient, generator | Collection of slopes; infinitesimal evolution operator | Compact PDE notation. |
| $\forall$, $\exists$, $\iff$ | for all, exists, if and only if | Logical scope | States exactly when a claim applies. |
| $\mathbb Q$, $\mathbb P$ | Q-measure, P-measure | Risk-neutral and real-world probability conventions | A probability law depends on the question being asked. |

**Subscripts and superscripts:** $S_0$ is spot *now*, $S_t$ is spot at time $t$, and $S_T$ is spot at expiry. $S^2$ is a square, but $S^*$ may mean a reflected spot, not an exponent. $V_{SS}$ means a second derivative, **not** $V$ times $S$ times $S$. $p^A$ means a density **absorbed at the barrier**, not a power. The meaning comes from the definition near the equation.

**Greek letters are labels, not decoration:** $\mu$ usually denotes drift, $\sigma$ volatility, $\rho$ correlation, $\eta$ short-rate diffusion volatility, $\nu$ volatility-of-volatility, $\tau$ a hitting time, and $\lambda$ an image exponent. But letters are recycled between chapters: always read the local definition.

## C.2 Units are an underrated lie detector

- $S,K,H,L,U$: units of currency per share or quote currency per base unit.
- $r,q,a$: typically inverse years ($\mathrm{yr}^{-1}$), although $a$ is *also* used for a dimensionless log-corridor width in Chapter 5.
- $T,t,\Delta t$: years. $rT$ and $\sigma\sqrt T$ must be dimensionless in exponential/CDF arguments.
- $\sigma$: inverse square-root years ($\mathrm{yr}^{-1/2}$) in a geometric Brownian model; $\sigma^2T$ is dimensionless.
- $\log(S/H)$: dimensionless because it is a logarithm of a ratio of prices with identical units.
- $\eta$: rate units per square-root year in Hull–White.
- $\Delta=\partial V/\partial S$: option-value units divided by spot units; $\Gamma=\partial^2V/\partial S^2$: option-value units divided by spot squared.
- $\partial V/\partial\sigma$: per **unit** of volatility (e.g. 1.00 = 100 volatility percentage points). To quote per one volatility point, divide by 100.

If you find $\Phi(S-H)$ without a dimensionless normalization, stop. A normal CDF expects a pure number. If a Hull–White rate payoff of 0.0036 is presented as a dollar premium without notional/accrual conversion, stop again.

## C.3 Why $dW_t$ and $(dW_t)^2=dt$ appear in Itô's lemma

A Brownian increment over a small interval $\Delta t$ is approximately $\sqrt{\Delta t}\,Z$, with $Z\sim N(0,1)$. Its square is therefore of *order* $\Delta t$, unlike the square of an ordinary smooth increment, which is of order $(\Delta t)^2$. The shorthand

$$ (dW_t)^2=dt,\qquad dW_t\,dt=0,\qquad (dt)^2=0 $$

is **quadratic-variation bookkeeping**, not ordinary algebra with infinitesimals. Itô's formula for $f(S,t)$ is

$$df=f_t\,dt+f_S\,dS+\tfrac12 f_{SS}\,(dS)^2.$$

For $f(S)=\log S$, $f_S=1/S$ and $f_{SS}=-1/S^2$. If $dS=(r-q)Sdt+\sigma S dW$, the square term contributes $\sigma^2S^2dt$ and hence

$$d\log S=(r-q-\tfrac12\sigma^2)dt+\sigma dW.$$

**In everyday language:** logarithms turn percentage changes into additive changes, but randomness imposes a half-variance correction. It is not a mysterious fee imposed by mathematicians.

## C.4 A probability *density* is not a probability

The standard normal density is $\phi(z)=e^{-z^2/2}/\sqrt{2\pi}$. It can exceed one for sufficiently concentrated distributions after rescaling, because its **height** is not a probability. Probability is the **area under the density**:

$$\mathbb P(a<Z<b)=\int_a^b\phi(z)dz=\Phi(b)-\Phi(a).$$

For a log price $X_T\sim N(m,v^2)$, the density at $y$ is $\phi((y-m)/v)/v$. The factor $1/v$ is the Jacobian: when you stretch the horizontal axis, the density height must shrink so the total area stays one.

A *killed density* $p^A(T,y\mid x)$ integrates to **less than one**, because the missing area is probability mass that hit the barrier. This is why its transition matrix is called **sub-stochastic**.

## C.5 Derive a Gaussian payoff integral without hand-waving

Let $Y\sim N(m,v^2)$ and consider $\mathbb E[e^{jY}\mathbf1_{\{Y>b\}}]$. Substitute the Gaussian density:

$$\int_b^\infty e^{jy}\frac{1}{v\sqrt{2\pi}}e^{-(y-m)^2/(2v^2)}dy.$$

Complete the square in the exponent:

$$jy-\frac{(y-m)^2}{2v^2}=-\frac{(y-m-jv^2)^2}{2v^2}+jm+\frac12j^2v^2.$$

The first term is just another normal density, now centered at $m+jv^2$. The remainder is constant with respect to $y$. Therefore

$$\boxed{\mathbb E[e^{jY}\mathbf1_{\{Y>b\}}]=e^{jm+j^2v^2/2}\Phi\!\left(\frac{m+jv^2-b}{v}\right).}$$

Set $j=0$ to count *probability*, and $j=1$ to count *asset-weighted probability*. Subtract strike times the first from barrier times the second, and the down-and-out call follows from the image-density difference. That is the secret behind the apparently terrifying four-$\Phi$ formula.

## C.6 Reflection: why a negative Gaussian is not a negative probability

Let $X_t=x+\mu t+\sigma W_t$ with $x>0$, killed when it first hits zero. For $y>0$,

$$p^A(t,y\mid x)=p_\mu(t,y\mid x)-e^{-2\mu x/\sigma^2}p_\mu(t,y\mid -x).$$

**Read it:** count all paths that arrive at $y$, then subtract the paths that had previously touched the wall, represented by a *weighted mirror source*. The second term is an accounting device; it is **not** a negative probability. At $y=0$ the two contributions cancel exactly. Integrating over $y>0$ gives survival probability.

Why an exponential weight? A constant drift changes the relative likelihood of a path ending at $y$ by a Gaussian likelihood ratio. Reflection is symmetric in the zero-drift world; the exponential restores the correct drifted measure. The weight can exceed one because it is a likelihood ratio, not a probability.

## C.7 Brownian bridges: what can happen between two perfectly innocent observations?

Suppose the log-distances above a lower barrier at the two ends of an interval are $x>0$ and $y>0$. The exact Black–Scholes conditional *crossing* probability is

$$\mathbb P(\text{touch}\mid x,y)=\exp\left(-\frac{2xy}{\sigma^2\Delta t}\right).$$

The *survival* probability is one minus that. Example: $x=y=0.02$, $\sigma=0.20$, $\Delta t=1/252$. Then the exponent is approximately $-5.04$, so crossing probability is about $0.00647$. If the endpoints are closer to the wall, that probability can become substantial even though neither observed price crossed it.

**Why the vertical bar $\mid$?** It means *given the two observed endpoints*. We are not claiming the whole market has a 0.65% probability of hitting. We are asking what could have happened in the invisible interval conditional on those particular endpoints.

## C.8 PDEs: a balance sheet for changes in value

A pricing PDE is not an incantation. It balances four forces:

$$V_t+\underbrace{b(S,t)V_S}_{\text{drift}}+\underbrace{\tfrac12 a(S,t)^2V_{SS}}_{\text{randomness/curvature}}-\underbrace{rV}_{\text{discounting}}=0.$$

- $V_t$: how value changes with time when spot is held fixed.
- $bV_S$: how expected movement of the underlying changes value.
- $\frac12a^2V_{SS}$: how randomness interacts with payoff curvature.
- $-rV$: the discounting term under a money-market numeraire.

**Boundary condition:** $V(t,H)=0$ means the option is worthless once knocked out. **Terminal condition:** $V(T,S)=(S-K)^+$ says what it pays at expiry if alive. The PDE plus both conditions determines the price in the living region. In SABR the volatility is another state, so an additional second derivative and a mixed derivative are required.

## C.9 Measures and numeraires: whose averaging rule are we using?

The superscript in $\mathbb E^{\mathbb Q}$ means the expectation is computed using a *risk-neutral pricing measure*, not necessarily the real-world distribution of returns. With money-market discounting,

$$V_0=\mathbb E^{\mathbb Q}\!\left[e^{-\int_0^T r_sds}\,\text{payoff}\right].$$

If the interest rate is deterministic, the exponential can be moved outside the expectation. If it is random, it cannot generally be replaced by $e^{-\int_0^T\mathbb E[r_s]ds}$: expectation and exponentiation do not commute. Under a $T$-forward measure, a zero-coupon bond $P(0,T)$ becomes the numeraire, so

$$V_0=P(0,T)\mathbb E^{\mathbb Q^T}[\text{payoff}].$$

But changing numeraire also changes drift. **Never mix a forward-measure expectation with a money-market-measure drift.** A forward-price PDE returning an undiscounted payoff expectation is not automatically a cash premium.

## C.10 Correlation and the mixed derivative in SABR

Write two correlated shocks using independent Brownian motions:

$$dW_1=\rho\,dW_2+\sqrt{1-\rho^2}\,dW_\perp.$$

The covariance is $d\langle W_1,W_2\rangle=\rho dt$. For log-forward $x=\log F$ and log-volatility $z=\log\alpha$, the instantaneous covariance is $\rho\nu\alpha dt$. Itô's second-order expansion therefore contains

$$\rho\nu\alpha V_{xz}.$$

**Read it:** if a move in spot changes the effect of a move in volatility, correlation changes the option's value. Setting this term to zero does not merely simplify the code; it changes the stochastic model.

## C.11 Greeks: the first derivative is a slope; the second is how the slope changes

For a price $V(S,\sigma,t;H,K)$:

| Greek | Mathematical definition | Plain-English risk question |
|---|---|---|
| Delta | $V_S$ | If spot rises a little, how much does the price move? |
| Gamma | $V_{SS}$ | How quickly does Delta itself change? |
| Vega | $V_\sigma$ | What if volatility changes? |
| Vanna | $V_{S\sigma}$ | How does Delta respond to volatility, or Vega to spot? |
| Volga/Vomma | $V_{\sigma\sigma}$ | How does Vega change as volatility changes? |
| Theta | $V_t$ at fixed model state | How does value change as calendar time passes? |
| Rho | $V_r$ | What if the rate assumption moves? |
| Barrier sensitivity | $V_H$ | What if the contractual barrier level changes? |

**Subtle but important:** $V_H$ is not Delta. It differentiates with respect to a *different contract parameter*. Near a lower absorbing wall, the boundary identity $V(H,H)=0$ implies $V_S(H^+,H)+V_H(H^+,H)=0$ when the indicated one-sided derivatives exist. It does **not** mean that either derivative is zero individually. A knock-out price is zero at the wall, yet its alive-side slope need not be zero.

### A worked Greek derivation from the mirror formula

For $K\ge H$, let $s^*=H^2/S$, $a=2\lambda-2$, $w=(H/S)^a$, and write

$$V(S)=C_{BS}(S,K)-w(S)C_{BS}(s^*,K).$$

The chain rule says $w_S=-aw/S$ and $s^*_S=-s^*/S$. Therefore

$$V_S=C_{BS,S}(S,K)+\frac{aw}{S}C_{BS}(s^*,K)+\frac{ws^*}{S}C_{BS,S}(s^*,K).$$

The **two plus signs** are not a typo: differentiating the *negative* mirror term produces them because both the mirror weight and mirror spot decrease with $S$ (subject to the sign of $a$ for the weight term). Differentiate again to obtain

$$V_{SS}=C_{BS,SS}(S,K)-\frac{a(a+1)w}{S^2}C_{BS}(s^*,K)-\frac{2(a+1)ws^*}{S^2}C_{BS,S}(s^*,K)-\frac{w(s^*)^2}{S^2}C_{BS,SS}(s^*,K).$$

This is the compact version of the manuscript's Gamma expression. It is easier to check because every term corresponds to an ordinary product- or chain-rule contribution. For Vanna, differentiate the *Delta* expression with respect to $\sigma$; remember that $a$ and $w$ depend on volatility whenever $r\ne q$.

## C.12 Finite differences: why a smaller bump is not always better

For a smooth function $f(x)$, the fourth-order central first derivative is

$$f'(x)\approx\frac{-f(x+2h)+8f(x+h)-8f(x-h)+f(x-2h)}{12h}.$$

The corresponding second derivative is

$$f''(x)\approx\frac{-f(x+2h)+16f(x+h)-30f(x)+16f(x-h)-f(x-2h)}{12h^2}.$$

The coefficients cancel lower-order Taylor terms. That explains the odd-looking 8, 16 and 30. But subtracting nearly equal computed prices amplifies rounding and solver error; for Gamma it is divided by $h^2$. Near a barrier, a symmetric bump may cross into the already-knocked-out region, so the assumed smoothness fails. A one-sided formula can avoid crossing, but it does **not** magically eliminate the kink or monitoring-grid noise.

## C.13 FFT, quadrature, eigenfunctions and Volterra: four ways of adding things up

- **Quadrature:** replace an integral by a weighted sum of carefully chosen points. Gauss–Hermite is suited to Gaussian weights; Gauss–Legendre to smooth finite-interval integrals. It still needs the *correct integrand*.
- **FFT:** exploit the fact that a translation-invariant convolution becomes multiplication in frequency space. It makes free Gaussian propagation fast, but does not automatically enforce continuous barrier survival.
- **Eigenfunction/spectral expansion:** express the killed density as standing-wave modes that vanish at both walls. Each mode decays exponentially with time. Long maturities often favor this representation.
- **Volterra equation:** solve for an unknown first-hit density from its history. The upper integration limit is the current time, so the equation is causal and triangular. Weak singularities such as $(t-s)^{-1/2}$ are integrable, but evaluating them directly at $s=t$ is not.

**Why so many methods?** They are different ways of exploiting structure. The fastest reliable method is the one that preserves the correct *path event* while controlling its numerical error.

## C.14 The three questions to ask of every equation

1. **What is the random object?** Spot, rate, volatility, or a whole path? What probability measure is used?
2. **What is the event and boundary?** Never touched, first touched, observed at fixings, or paid at a stopping time?
3. **What is exact and what is approximate?** A theorem, a discretization, a calibration assumption, or a numerical observation?

If those three questions have answers, the notation is doing its job. If not, even the prettiest LaTeX can conceal a very expensive mistake.

---

# Appendix D. Guided equation-reading map and additional validation notes

The table below is a reading companion to the displayed equations in Chapters 1–26. It does not renumber them. **Start with the event, then the density, then the payoff.**

| Chapters | Equation family | How to read it | Main trap |
|---|---|---|---|
| 1–2 | Payoff, stopping time, SDE, Itô | Define the contract, then model how the state evolves | Confusing European exercise with discrete barrier monitoring |
| 3–4 | Gaussian reflection, truncated moments | Count surviving paths, then integrate their payoff | Treating image weights as probabilities or using the wrong strike domain |
| 4.5 / Appendix A | Delta, Gamma, Vanna, Volga | Differentiate *both* mirror spot and mirror weight | Omitting chain-rule terms or crossing the barrier with finite-difference bumps |
| 5 | Infinite images and sine series | Enforce both absorbing walls by two equivalent kernel representations | Truncation cancellation, especially for long maturities |
| 6–7 | First passage, flux, moving walls | Differentiate survival or solve for the first-hit law | Using constant-wall reflection for a curved boundary |
| 8–9 | Brownian bridge and Rao–Blackwell | Condition on endpoints, then average conditional survival | Assuming a frozen-volatility bridge is exact in SABR |
| 10–11 | CRR, LR, killed-cell matrices | Approximate the expectation with weighted endpoints or cells | Inferring barrier convergence from vanilla convergence |
| 12 / 19 | Hull–White Gaussian clock and PDE | Transform an OU rate into time-changed Brownian motion, but keep stochastic discounting | Mixing measures or trusting a clipped Volterra prototype |
| 13 | Dupire and absorbing PDE | Infer a local diffusion from vanilla surfaces, then solve a path-sensitive boundary problem | Assuming vanilla calibration fixes all barrier prices |
| 14 / 20 | SABR covariance and 2D PDE | Correlation creates a mixed derivative; the barrier is absorbing for every vol state | Dropping mixed terms or assuming numerical positivity |
| 14.5 | LSV leverage and conditional variance | Match vanilla marginals using conditional RMS stochastic volatility | Treating conditional regression as automatically stable in sparse wings |
| 22–23 | Gaussian quadrature, FFT, Volterra | Compute integrals and propagations efficiently | Confusing faster *time-sliced* monitoring with exact continuous monitoring |
| 24–25 | LMM, HJM, G2++ | Define the numeraire and factor state before writing drift or barrier | Forgetting accrual, settlement and the nonlinear observable mapping |
| 26 | Numerical Greeks and error orders | Differentiate an accurate, smooth-enough pricing map | Bumps smaller than numerical noise or crossing the knockout boundary |

### D.1 Worked exercise: from a contract to a price

A one-year down-and-out call has $S_0=100$, $K=100$, $H=80$, $r=3\%$, $q=1\%$, $\sigma=20\%$.

1. **Contract:** payoff is $(S_T-100)^+$ if the path never touches 80; otherwise zero.
2. **Log distance:** $x=\log(100/80)\approx0.22314$.
3. **Log drift:** $\mu=r-q-\sigma^2/2=0.03-0.01-0.02=0$.
4. **Volatility distance:** $v=\sigma\sqrt T=0.2$.
5. **Mirror:** because drift is zero, the image weight is one; the mirrored mean is $-x$.
6. **Payoff integration:** integrate only above $\log(K/H)=x$, using the two truncated moments in Appendix C.5.
7. **Result:** $C_{DO}\approx8.73472240$, matching the independent numerical benchmark for this specific contract.
8. **Sanity:** the value must be nonnegative and no greater than the corresponding vanilla call. As $H\downarrow0$, it should approach vanilla.

### D.2 Worked exercise: why the SABR generator has a cross term

For $dF=\alpha FdW_1$, $d\alpha=\nu\alpha dW_2$, $d\langle W_1,W_2\rangle=\rho dt$, define $x=\log F$, $z=\log\alpha$. The diffusion coefficients in $(x,z)$ are $\alpha$ and $\nu$, so the covariance is $\rho\alpha\nu dt$. The multivariate Itô expansion has $\tfrac12 V_{xz}d\langle x,z\rangle+\tfrac12 V_{zx}d\langle z,x\rangle=\rho\alpha\nu V_{xz}dt$. That is why the generator contains **one full** cross term, not half and not twice.

### D.3 Worked exercise: what the numerical validation actually establishes

The original extension suite reported 41 executed checks, including 8 explicit benchmark passes and 33 numerical observations. **An observation is not a mathematical proof.** For example, a Hull–White PDE may stabilize while sharing a remote-boundary bias; Gaussian-cell quadrature may change direction under refinement; and a Monte Carlo confidence interval excludes time-discretization bias. Preserve all these limitations when presenting the compendium to junior colleagues.

### D.4 Suggested learning order

1. Read Chapters 1–4 with Appendix C.1–C.6 beside you.
2. Derive one single-barrier payoff integral yourself (Appendix D.1).
3. Learn first passage and bridges (Chapters 6–9); they explain why the terminal price is not enough.
4. Move to PDEs and numerics (Appendix C.8 and C.13, Chapters 10–13 and 19–23).
5. Only then tackle SABR/LSV and higher-order Greeks (Appendix C.10–C.12).
6. Finally, read the structured-product appendix as *product examples*, not as universal contractual or market-conduct statements.

**Closing reminder:** Mathematical notation is a compression format for reasoning. Decompress it carefully, and the apparently intimidating equation usually becomes a short story about drift, randomness, survival and discounting. The markets, regrettably, do not promise to make that story end happily.

---

# Appendix E. Structured products: contract-first payoff mathematics, worked paths, model risk and control failures

> **A coupon is not a promise of profit; a barrier is not a cushion unless the contract says so.** This appendix distinguishes **defined illustrative structures** from marketed product names, which have no universally binding payoff specification. All amounts below are from the investor or corporate client's perspective unless otherwise stated. Actual confirmations, prospectuses, fixing rules and issuer credit terms take precedence.

## E.1 Start with the event calendar, not the headline yield

A structured payoff is a **state machine**: it remembers what happened earlier and uses that history to determine what happens next. For each fixing, ask: (1) Is the trade still alive? (2) Was a coupon earned? (3) Did the autocall or target-redemption event occur? (4) Was a knock-in observed? (5) What settles and when? An event on a holiday, an amended observation, a disrupted fixing, or an early termination can change the answer. A simulated GBM path at monthly endpoints does **not** reveal intramonth highs or lows.

Write $t_1<\cdots<t_n=T$ for observation times and $X_i=S_{t_i}/S_0$ for the normalized underlying. For a basket of $d$ names, $X_i=\min_{1\le j\le d}(S_{j,t_i}/S_{j,0})$ is the **worst-of** level. This is a minimum across constituents at one observation, not the minimum price reached at every instant since inception.

## E.2 Phoenix-style autocallable: derive each cashflow

For a deliberately specified **illustrative** note, let notional $N$, coupon $cN$ per observation, coupon barrier $B_C$, ordinary autocall level $A$, and principal barrier $B_P$ all be expressed as fractions of initial spot. Let $\tau_A=\min\{i:i\ge i_0, X_i\ge A\}$ be the first eligible call observation (or $+\infty$). Before redemption, the coupon on fixing $i$ is

$$C_i=Nc\,\mathbf1_{\{X_i\ge B_C\}}\,\mathbf1_{\{i\le\tau_A\}}.$$

With **coupon memory**, define $m_i$ as the number of prior consecutive unpaid coupons. When the coupon barrier is met, pay $Nc(1+m_i)$ and reset memory; otherwise pay zero and increment $m_i$. Some actual contracts have different memory rules, especially at redemption or maturity.

If the note calls at $i<n$, principal repayment is $N$ at $t_i$ and no later coupons are earned. If it survives until $T$, one illustrative **European-style** capital repayment is

$$R_T=N\left[\mathbf1_{\{X_n\ge B_P\}}+\min(X_n,1)\mathbf1_{\{X_n<B_P\}}\right].$$

**Read it:** above the principal barrier, receive principal; below it, participate in the fall of the worst-performing underlying from its initial level, not merely in the amount *below the barrier*. This is a contingent protection threshold, not a deductible. A different **path-monitored knock-in** replaces $\{X_n<B_P\}$ with $\{\min_i X_i\le B_P\}$ (or continuous-time minimum if contractually required). In that version, a previous breach can activate downside exposure even if the final level subsequently recovers below the initial level.

**Worked example:** $N=1{,}000$, $c=2\%$ per quarter, $B_C=70\%$, $A=100\%$, $B_P=60\%$. Fixings 90%, 105%, 40% pay $20$ at quarter 1 and $1{,}020$ at quarter 2; the third fixing never occurs for this terminated note. Fixings 90%, 55% with no early call and a 60% European principal barrier return **$550 principal**, not $1,000: the final 55% level is below the 60% threshold. Coupons, if any, are separate. With 55%, 90%, **European** principal returns $1{,}000$; with **path-observed** knock-in it returns $900$ in this defined example. The difference is the observation convention, not a pricing mistake.

## E.3 What makes a Lizard feature a Lizard?

A Lizard is **not universally equivalent to a lower ordinary autocall level**. A commonly encountered design offers an additional early redemption opportunity provided a separate **no-breach condition** has held over a specified period. Define a Lizard redemption event at observation $i$ by

$$L_i=\{X_i\ge A_L\}\cap\left\{\min_{1\le j\le i}X_j\ge B_L\right\},\qquad i\ge i_L.$$

The first condition asks whether the current level is high enough. The second asks whether the Lizard protection floor has *ever* been breached at an eligible observation. Some contracts monitor the Lizard floor continuously or on a different schedule; replace the minimum accordingly. The first eligible event among ordinary autocall and Lizard redemption terminates the note; ordinary call takes precedence if both occur on the same fixing in the companion example.

**Worked example:** ordinary call at 100%, Lizard trigger at 90% from quarter 2, no-breach floor at 70%. A path 85%, 92% qualifies for Lizard redemption at quarter 2. A path 65%, 92% **does not**, because the earlier 65% fixing breached the no-breach floor. It is wrong to inspect only the second fixing.

**Reader trap:** Lizard protection is a condition for *early redemption*, not automatically principal protection at maturity. The exact Lizard definition and whether the breach observation is continuous must be read from the terms.

## E.4 KIKO: knock-in and knock-out are separate switches

KIKO describes a family of products with a **knock-in** and a **knock-out**. It does **not** inherently specify an FX forward, a target profit, or a fixed payoff sign. For a transparent educational leveraged-forward example, let $K=100$, $H_{KI}=80$, $H_{KO}=120$, client notional $N=1$, and downside leverage $\ell=2$. The client receives a positive $S_T-K$ and pays a negative $S_T-K$; a prior KI activates leverage on negative outcomes, while KO extinguishes the terminal payment.

$$\Pi_T=\mathbf1_{\{\tau_{KO}>T\}}N(S_T-K)\left[1+(\ell-1)\mathbf1_{\{\tau_{KI}\le T\}}\mathbf1_{\{S_T<K\}}\right].$$

**Three paths:** (90,120) hits KO and pays zero; (75,90) activates KI and pays $2(90-100)=-20$; (90,110) hits neither and pays $+10$. This is **one specified illustrative payoff**, not the formula for every KIKO confirmation.

**Event ordering matters.** A KI may permanently change notional; a KO may cancel all future deliveries; some contracts provide KI/KO priority or only monitor one barrier on specified dates. Under a continuous path with distinct lower and upper barriers, both cannot be first at exactly the same instant, but a coarse observation interval may hide which occurred first. The companion engine uses observed levels and must not be presented as resolving intra-interval first-hit ordering.

## E.5 TARF is not KIKO: it has a cumulative redemption state

A target redemption forward (TARF) typically comprises multiple fixing/settlement dates and a running *favorable-side gain target*. Define client cashflow at fixing $i$ by

$$g_i=N(S_{t_i}-K)\left[\mathbf1_{\{S_{t_i}\ge K\}}+\ell\mathbf1_{\{S_{t_i}<K\}}\right],$$

and accumulated qualifying gain $G_i=\sum_{j\le i}\max(g_j,0)$, subject to the contractual last-fixing convention. Terminate at the first fixing when the target $G^*$ is reached. **Losses do not erase previously accrued favorable-side gains in this example**, and can be multiplied by leverage. Other contracts differ.

At the target-crossing fixing, three conventions are worth distinguishing:

1. **Full:** pay the entire favorable fixing, even if the cumulative gain overshoots the target.
2. **Capped:** pay only the amount remaining to reach the target.
3. **None:** omit the fixing that triggers target redemption.

For $K=100$, $N=1$, $\ell=2$, target $10$, and fixings 95, 104, 109, 105: the **capped** cashflows are $-10,+4,+6$, then terminate; the fourth fixing is irrelevant. The initial $-10$ loss is not netted against the favorable-side target. With the **full** convention the third cashflow would be $+9$; with **none**, zero. These choices are economically material.

**What is the hidden asymmetry?** Favorable receipts terminate the structure; unfavorable settlements can continue and may use larger notional. “Zero upfront premium” does not mean zero economic cost, no contingent liability, or no mark-to-market loss.

## E.6 Bermudan barrier hybrids and event ordering

A Bermudan right may be exercised only at specified dates. For a surviving state $s$ at an exercise date, its dynamic-programming value is

$$V_i(s)=\max\{g_i(s),\;\mathbb E^{\mathbb Q}[D(t_i,t_{i+1})V_{i+1}(S_{i+1})\mid S_i=s]\}.$$

For a knockout state, value is zero (or contractual rebate). A KIKO, coupon-memory, target-accrual or Lizard hybrid adds discrete state variables: *alive*, *knocked in*, *unpaid coupons*, *cumulative target* and possibly *eligible exercise*. A one-dimensional Black–Scholes formula cannot generally replace this state machine. The supplied companion module implements **cashflows and a simple autocall Monte Carlo**, not a general multi-state Bermudan PDE or optimal stopping engine.

## E.7 What a pricing model must add to the payoff definition

The deterministic path engine tells you **what a contract pays on a given path**. Pricing additionally requires a probability model, discounting, market calibration, event monitoring and settlement rules. The companion autocall MC uses risk-neutral constant-volatility GBM at discrete fixings:

$$S_{t_{i+1}}=S_{t_i}\exp\{(r-q-\tfrac12\sigma^2)\Delta t+\sigma\sqrt{\Delta t}Z_i\},\quad Z_i\sim N(0,1).$$

Its estimated price is $\widehat V=M^{-1}\sum_{m=1}^M\sum_i e^{-rt_i}\,\mathrm{CF}_i^{(m)}$ and its reported standard error is the sample standard deviation of *discounted path values* divided by $\sqrt M$. That standard error does **not** capture volatility-model, calibration, credit, correlation, fixing-convention, or continuous-monitoring bias. For a worst-of basket, correlated asset simulation is needed; the provided helper computes worst-of levels from a supplied basket path but is not a complete multi-asset stochastic-volatility pricer.

## E.8 Market misconduct, vulnerabilities and preventive controls

This is a **defensive taxonomy**, not a how-to guide for misconduct and not an allegation against any identified person or institution.

| Risk or abuse pattern | Why it matters | Controls and evidence |
|---|---|---|
| Potential barrier/fixing manipulation | A small movement around a binary observation can change large payouts | Independent source timestamps, execution audit trail, surveillance, conflicts review, abnormal-price escalation |
| Nonrepresentative or erroneous prints | A purported touch may be a bad quote or outside contractual observation rules | Confirmation-defined rate source, determination agent, dispute and correction procedures |
| Continuous-versus-discrete monitoring mismatch | Valuation and payout can disagree | Trade capture of fixing schedule; independent payoff replay and model convention checks |
| Lizard no-breach history omitted | Incorrect early redemption | Complete observation history, independent no-breach flags, source and timezone checks |
| KI/KO event ordering lost in coarse data | Wrong activated state or early termination | Tick/official-fixing evidence where contract requires it, explicit ordering and unresolved-event escalation |
| TARF favorable-target netting error | Wrong termination and cashflow amount | Separate positive accrual from negative settlement, three last-fixing conventions tested |
| Coupon memory reset error | Missing or duplicated accrued coupons | State-machine replay, coupon ledger and settlement reconciliation |
| Worst-of constituent substitution or corporate action | Artificially changes minimum normalized performance | Constituent identifiers, adjustment methodology and approval audit |
| Pricing inputs or model overrides | Skew, correlation, volatility and credit assumptions can shift value | Independent price verification, model change controls, input lineage and sensitivity challenge |
| Selective backtests / favorable-path illustrations | Conceals tail risk and reinvestment risk | Full scenario distribution, loss tails, early-call frequency, reproducible seeds and stress tests |
| Hidden leverage and misleading 'protection' claims | Clients may misunderstand contingent principal exposure | Clear maximum-notional disclosure, suitability, adverse cashflow examples, legal review |
| Conflicted hedging near fixings | Execution and valuation conflicts | Pre/post-trade monitoring, segregation, market-conduct controls and independent investigation |
| Unverified issuer guarantees or liquidity claims | Credit and secondary-market risk are separate from payoff mathematics | Issuer/guarantor confirmation, offering documentation, liquidity and valuation disclosures |

**Legal caution:** The 2005 ISDA/EMTA/FXC Barrier Option Supplement supplies terminology and confirmation provisions; it does **not** impose a universal trade-size threshold or eliminate the need to inspect the executed confirmation. Regulatory enforcement claims require specific case citations. SEC investor guidance explicitly discusses complexity, issuer credit, pricing differences and the possibility of losing principal. See [SP1] and [SP2].

### E.8A When the option becomes a story: who wanted what, who bore the risk?

**How to read these stories.** The named cases below are based on publicly documented enforcement or legal materials. Where numerical cashflows are supplied, they are explicitly **fictional teaching illustrations**, not reconstructions of actual litigants' trades. An adverse outcome, aggressive pricing or a complicated payoff is not by itself proof of fraud. We distinguish established regulatory findings, allegations, settlements, judicial decisions and hypothetical mechanisms.

#### Story 1. The exporter who wanted certainty: Korea's KIKO controversy

**The person at the table.** Imagine the treasurer of a Korean electronics exporter. The factory pays wages and suppliers in won but receives dollars from overseas customers. A stronger won makes those dollar receipts worth fewer won. A hedge is not a luxury: it helps the company plan payroll and capital expenditure.

**What was bought and sold?** In a simplified KIKO package, the exporter **buys a USD put** (a right to sell dollars for won at an agreed rate) but also **sells a USD call** to the bank, sometimes with leverage activated after a specified exchange-rate barrier. The bought protection and sold obligation may have different notionals. The package can be arranged with little or no initial premium because the premium for the sold option helps fund the purchased protection. The bank is the counterparty, not necessarily an illicit 'cheater'.

**Why agree?** A quoted hedge rate may look better than a conventional forward in a moderate range of exchange rates. A manager can understand the base case and still underestimate the tail obligation. Even an experienced treasurer may have forecast dollar receipts but not a robust contingency plan for a doubled delivery obligation or sharp currency depreciation.

**Illustrative ledger, not an actual KIKO confirmation.** Suppose the exporter expects to receive USD 1 million and agrees to deliver USD 2 million at KRW 1,000 per dollar if an adverse knock-in event occurs. If the market reaches KRW 1,400 per dollar, delivering the extra USD 1 million at KRW 1,000 rather than its KRW 1,400 market value creates a KRW 400 million adverse difference on that extra amount. This is a deliberately isolated component: the full net result also depends on the export receipts, purchased put, settlement rules, actual knock-in/knock-out conditions and transaction dates. It is not a claim that any named exporter incurred this exact amount.

**What happened historically?** Korean exporters suffered significant losses on KIKO transactions amid the 2008 currency shock. Korean Supreme Court decisions in 2013 rejected fraud/unfair-practice claims in the cases considered while articulating suitability and explanation obligations; subsequent dispute mediation recommended compensation for certain companies based on their circumstances. The facts and legal outcomes differ by case. Sources: [K1] and [K2].

**The deeper question:** Was the customer unable to calculate a payoff, or did the sales narrative make the *range of plausible outcomes* appear narrower than the contractual obligation? The validation exercise is to compare expected dollar receipts, maximum contingent dollar delivery, stress exchange rates and liquidity needs on the **same dated cashflow ledger**. A 'zero-cost' premium is not zero economic exposure.

#### Story 2. The sophisticated investor and the missing incentive: ABACUS 2007-AC1

**Who was involved?** The SEC's ABACUS matter concerned a synthetic mortgage-linked collateralized debt obligation marketed to institutional investors. A hedge fund had an adverse economic position relative to investors in the transaction. The controversy was not that a retail customer failed to understand a call option. It concerned what investors were told about portfolio selection and conflicting interests.

**What was the economic bet?** In a simplified synthetic credit structure, investors receiving periodic premium-like payments can be exposed to losses if referenced mortgage securities deteriorate. A party taking the opposite credit position benefits from that deterioration. The cashflows can be understood by financially sophisticated professionals, yet the identity and incentives of parties influencing the reference portfolio may still matter to the investment decision.

**What was established?** In 2010, Goldman Sachs agreed to pay USD 550 million to settle SEC charges. The SEC said marketing materials were incomplete concerning Paulson & Co.'s portfolio-selection role and adverse position; Goldman acknowledged the incompleteness while settling without admitting or denying the allegations. This is **a synthetic credit product case, not a barrier-option case**. It belongs here as a carefully labelled analogy about information asymmetry, not as proof of a barrier manipulation. Source: [K3].

**Why an engineer can still be misled:** Knowing the pricing equation does not reveal undisclosed conflicts, the provenance of underlying assets or whether an apparently independent selector has aligned incentives. Mathematics can calculate the payoff conditional on the inputs; it cannot certify that the inputs and representations are complete.

#### Story 3. When a fixing becomes the disputed fact: FX benchmark enforcement

**The ordinary legitimate trade.** A corporate treasurer or fund manager may choose a published benchmark fixing because both sides need a transparent, reproducible exchange rate for settlement. A derivative can reference the same benchmark; its contractual payoff may be sensitive to that observation. Benchmark use is normal, not evidence of misconduct.

**The documented misconduct.** In November 2014, the US CFTC announced settlements with five banks totaling more than USD 1.4 billion for attempted manipulation of FX benchmark rates and related conduct. The regulator described coordination through private communications to benefit trading positions. This establishes benchmark misconduct in those enforcement actions; it **does not establish that each case involved a barrier-option trigger**. Source: [K4].

**Why it matters for a barrier reader:** A contract may turn a continuous economic exposure into a yes/no decision at a particular observation. That makes independent fixing data, time zones, correction procedures and conflicts surveillance vital. We do not need to describe how someone might move a price to teach why a nonrepresentative observation can create a disputed payout.

#### Story 4. The attractive coupon and the invisible short put (fictional teaching case)

A saver is offered a note paying 12% annually, described in a brochure as paying a high coupon unless a familiar share index suffers a large fall. The investor is not buying a riskless deposit. In a simplified barrier reverse convertible, the investor effectively holds issuer credit exposure and **sells downside option protection** in return for the coupon. A severe fall can leave the investor with substantially reduced principal repayment. The dealer or issuer may hedge that option exposure, but its profit is not automatically the customer's loss, and there is no allegation of fraud in this fictional case.

For a USD 10,000 notional note with a 60% principal threshold and a defined European-style terminal rule, suppose the final index level is 45% of initial. Illustratively, principal repayment is USD 4,500, not USD 10,000; any coupons received are separate. If the final level is 65%, the same defined rule returns principal. If the note instead uses a continuously monitored knock-in, a past breach may matter even after recovery. **The label 'protected' must always be followed by its precise condition.** See Appendix E.2 for the distinction between European and path-observed principal barriers.

**Why a trained person might accept it:** They may knowingly sell tail insurance because they value the coupon and believe the downside probability is low. A loss then does not prove deception. The failure becomes a conduct question if relevant contingent risks, issuer credit exposure, fees, scenarios or contractual terms were misrepresented or omitted.

#### E.8A.5 How to distinguish risk transfer from wrongdoing

| Question | What the reader must establish |
|---|---|
| Who entered the trade? | Client, issuer, dealer, adviser, reference-asset selector and calculation agent, with distinct roles |
| What did each party buy or sell? | Cashflow sign, optionality, contingent notional and first-hit or fixing rule |
| Why was it attractive? | Hedge, coupon, financing, liquidity, regulatory capital or a genuine market view |
| Who bore the adverse tail? | Stress losses, margin and liquidity demands, and ability to unwind |
| What was disclosed? | Confirmation, scenario analysis, conflicts, model assumptions and fees |
| What evidence supports wrongdoing? | Findings, orders, judgments, documents and chronology, not loss size alone |
| What would a validator replay? | Complete path, observation source, event ordering, ledger and independent valuation |

**A final moral:** a contract can be mathematically precise and commercially misleading; it can also be mathematically complicated and perfectly legitimate. A sophisticated counterparty can be disadvantaged by undisclosed facts, while an inexperienced counterparty can knowingly take a risk. Never infer intent from the payoff alone.

**Case-source register (distinct from mathematical references):**

- **[K1]** Soong Hee Lee (2014), *Supreme Court Decisions on KIKO Cases*, *The Asian Business Lawyer*, 14, 103–124. https://kiss.kstudy.com/Detail/Ar?key=3294281
- **[K2]** Kim & Chang (2020), *The FSS Financial Dispute Mediation Committee Recommends Compensation for KIKO Damages*. https://www.kimchang.com/en/insights/detail.kc?idx=20709&sch_section=4
- **[K3]** US Securities and Exchange Commission (15 July 2010), *Goldman, Sachs & Co. and Fabrice Tourre*, Litigation Release 21592. https://www.sec.gov/enforcement-litigation/litigation-releases/lr-21592
- **[K4]** US Commodity Futures Trading Commission (12 November 2014), Release 7056-14, *CFTC Orders Five Banks to Pay over $1.4 Billion in Penalties for Attempted Manipulation of Foreign Exchange Benchmark Rates*. https://www.cftc.gov/PressRoom/PressReleases/7056-14

## E.9 Worked-path audit checklist

- Normalize every underlying by **its own** initial fixing before taking a worst-of minimum.
- State whose perspective each payoff uses; changing investor to issuer reverses cashflow signs.
- Record the exact coupon, call, Lizard, KI, KO and target schedules separately.
- Test **equal-to-barrier** cases: $\ge$ versus $>$ can be contractual.
- Test the same endpoint with two different histories to expose path dependence.
- Test early termination: no cashflows after a valid redemption.
- Test last-fixing conventions and coupon memory at redemption.
- Check principal and cashflow units; a rate payoff is not a notional cashflow until multiplied by notional/accrual where applicable.
- Separate model price from issuance price, issuer credit exposure, funding and fees.
- Maintain an auditable independent calculation for every materially discontinuous event.

## E.10 Source-grounded structured-product bibliography

The following references supplement, rather than replace, the original mathematical bibliography. Official/legal sources are separated from explanatory sources; none implies that every marketed product follows the illustrative payoff definitions above.

- **[SP1]** U.S. Securities and Exchange Commission, Office of Investor Education and Advocacy (2015), *Investor Bulletin: Structured Notes*. https://www.investor.gov/introduction-investing/general-resources/news-alerts/alerts-bulletins/investor-bulletins-76 . Primary investor-risk disclosure.
- **[SP2]** ISDA, EMTA and Foreign Exchange Committee (2005), *Barrier Option Supplement to the 1998 FX and Currency Option Definitions*. https://www.newyorkfed.org/medialibrary/microsites/fxc/files/2005/fxc051206a.pdf . Primary contractual terminology; read with the applicable confirmation.
- **[SP3]** Financial Markets Lawyers Group / Foreign Exchange Committee (2005), *Practice Notes to the 2005 Barrier Option Supplement*. https://www.newyorkfed.org/medialibrary/microsites/fmlg/files/documentation/PracNotes2005.pdf . Explains the contractual terminology and examples.
- **[SP4]** LSEG / FTSE Russell (2026), *Autocallables Q&A*. https://www.lseg.com/en/insights/ftse-russell/autocallables-q-and-a . Explanatory discussion of coupon, autocall and principal barriers.
- **[SP5]** ION Markets (2024), *Handling the complexities of TARF FX options*. https://iongroup.com/blog/markets/handling-the-complexities-of-tarf-fx-options/ . Market-practice overview of target-redemption FX structures.
- **[SP6]** Rubinstein, M., and Reiner, E. (1991), *Breaking Down the Barriers*, *Risk*, 4(8), 28–35. Classical single-barrier formulae; bibliographic corroboration: https://cir.nii.ac.jp/crid/1573668925324617472?lang=en .
- **[SP7]** Merton, R. C. (1973), *Theory of Rational Option Pricing*, *Bell Journal of Economics*, 4(1), 141–183. Original barrier-option foundation: https://ideas.repec.org/a/rje/bellje/v4y1973ispringp141-183.html .
- **[SP8]** Itkin, A., and Muravey, D. (2020), *Semi-closed form prices of barrier options in the Hull–White model*, arXiv:2004.09591. https://arxiv.org/abs/2004.09591 . Research method, not proof that this package implements the published solver.
- **[SP9]** Leisen, D., and Reimer, M. (1996), *Binomial models for option valuation: examining and improving convergence*, *Applied Mathematical Finance*, 3(4), 319–346. https://doi.org/10.1080/13504869600000015 . Vanilla convergence does not establish hybrid barrier convergence.

**Bibliography status:** these entries are individually identified, with primary sources where available. The original compendium contains other research references and some historical aliases; this is an expanded, curated bibliography, **not a claim to exhaustive coverage of all structured-product literature or every case of misconduct**.


# Barrier Options Field Guide: Advanced Validation and Derivation Addendum

**Gene Boo | Research validation extension | 9 December 2026**

This is a companion to the existing 26-chapter book, not a replacement. Existing pricer signatures are unchanged. The runnable suite is `validate_advanced_barriers.py`. A numerical comparison without an independent reference is **OBSERVED**, not a pass certificate. The supplied original synchronized-validation note reports previous execution; the accompanying JSON documents this fresh run.

## A. Hull–White: calibration, discounting, and absorbing PDE

Under the money-market measure,

$$dr_t=[\theta(t)-ar_t]dt+\eta dW_t,\quad a>0.$$

Write $r_t=m(t)+X_t$ where $m'(t)=\theta(t)-am(t)$ and $X_t=\eta\int_0^t e^{-a(t-s)}dW_s$. Thus

$$\operatorname{Var}(r_t)=\frac{\eta^2}{2a}(1-e^{-2at}),\qquad I_T=\int_0^T r_sds.$$

The Gaussian identity $\mathbb E[e^{-I_T}]=\exp(-\mathbb E[I_T]+\operatorname{Var}(I_T)/2)$ explains why replacing the stochastic discount factor by $e^{-\int \mathbb E[r]dt}$ is incorrect. To reproduce $P(0,T)=e^{-fT}$ with $r_0=f$,

$$\theta(t)=af+\frac{\eta^2}{2a}(1-e^{-2at}).$$

The barrier price for a short-rate call $g(r_T)=(r_T-K)^+$ and lower level $h$ satisfies

$$V_t+(\theta(t)-ar)V_r+\tfrac12\eta^2V_{rr}-rV=0,\quad V(t,h)=0,\quad V(T,r)=g(r).$$

**What was actually checked:** the flat initial bond curve is recovered at maturities 0.5, 1, 3 and 7 years to numerical precision. For $(r_0,K,h,T,f,a,\eta)=(.03,.03,.015,1,.03,.15,.01)$, the original PDE yielded 0.0036071621, 0.0035909804 and 0.0035938005 for 80, 160 and 320 spatial intervals, with twice as many time steps. The nonmonotone difference is a warning not to infer an asymptotic order from three prices. The OU-bridge MC uses trapezoidal stochastic discounting and approximate crossing; its sampling standard error does **not** include this bias.

**Volterra caution:** the transformed Brownian clock is $u(t)=\eta^2(e^{2at}-1)/(2a)$ and the transformed lower boundary is $b(u)=e^{at(u)}[h-m(t(u))]$. The Fortet equation

$$\frac{\phi(b(u)/\sqrt u)}{\sqrt u}=\int_0^u f_\tau(v)\frac{\phi((b(u)-b(v))/\sqrt{u-v})}{\sqrt{u-v}}\,dv$$

is a first-kind weakly singular equation. The supplied implementation stores **cell hitting masses**, rather than pointwise densities, and uses midpoint kernel samples. It does not analytically integrate diagonal singularities and clips negative estimates. Consequently, monotonicity after clipping does not validate its first-passage law. The observed expiry CDFs were 0.1252374, 0.1228684 and 0.1212341 at 50, 100 and 200 cells. A genuinely robust product-integration solver needs integrated kernel weights, positivity diagnostics **before** clipping, and independent Brownian-bridge first-passage checks. It must remain a research prototype.

## B. SABR: two-factor operator and numerical caveats

For lognormal SABR ($\beta=1$), under a compatible forward numeraire,

$$dF_t=\alpha_tF_t\,dW_{1,t},\quad d\alpha_t=\nu\alpha_t\,dW_{2,t},\quad d\langle W_1,W_2\rangle_t=\rho\,dt.$$

Set $x=\log F$, $z=\log\alpha$. The covariance matrix is

$$\begin{pmatrix}e^{2z}&\rho\nu e^z\\\rho\nu e^z&\nu^2\end{pmatrix}.$$

The backward generator follows directly from Itô:

$$\mathcal LV=\tfrac12e^{2z}(V_{xx}-V_x)+\rho\nu e^zV_{xz}+\tfrac12\nu^2(V_{zz}-V_z).$$

The code includes the mixed derivative and uses a 2D sparse implicit Euler solve. **However:** centered mixed derivatives are not automatically monotone; far-forward payoff and zero-gradient volatility boundaries are approximations; correlation and volatility-domain truncation can matter. The zero-vol-of-vol limiting benchmark is the Black–Scholes **forward-measure** barrier price, without an extra discount factor. With $F_0=K=100$, $H=80$, $\alpha_0=.2$, $T=1$, that limit is 7.8765866857. The near-zero-$\nu$ PDE at $n_f=110$ returned 7.874331443, a difference of about 0.00226. This is a useful limiting check, not proof of full SABR accuracy.

For correlated Monte Carlo, write $dW_1=\rho dW_2+\sqrt{1-\rho^2}dW_\perp$. Conditioning on the volatility driver leaves Gaussian randomness with clock $(1-\rho^2)\int_0^T\alpha_s^2ds$, but also a generally **moving conditional barrier**. Therefore the supplied frozen-$\alpha$ Brownian bridge is an approximation. The full conditional heat-potential solver described by Lipton and Sepp is **not** implemented.

## C. CRR and Leisen–Reimer: what convergence actually says

For one step of length $\Delta t$, let $A=e^{(r-q)\Delta t}$. Risk-neutrality gives $p=(A-d)/(u-d)$. Under the stock-weighted measure, $p^*=pu/A$, whence $u=Ap^*/p$ and $d=A(1-p^*)/(1-p)$. Leisen–Reimer chooses $p$ and $p^*$ through a Peizer–Pratt normal-tail inversion to improve **vanilla** convergence.

The tree uses a *diffusion* bridge survival factor on each discrete branch. This is a hybrid: conditional Brownian-bridge survival is exact given Black–Scholes endpoints, but binomial branch probabilities and endpoints are only approximations to the continuous diffusion. For the manuscript's benchmark, the exact price is 8.7347223997. At $N=51$, CRR+bridge gives 8.7705386 and LR+bridge 8.7343268; at $N=401$, CRR+bridge gives 8.7362039 and LR+bridge 8.7319683. LR is **not** uniformly more accurate at every $N$, and neither error sequence is guaranteed monotone. Do not report second-order barrier convergence without an observed-order study over aligned barrier placements.

## D. FFT, Gaussian cells, and Gauss–Hermite

For log price $x$, the free transition operator is

$$\mathcal T_{\Delta t}V(x)=e^{-r\Delta t}\int V(y)\,\frac{\phi((y-x-\mu\Delta t)/(\sigma\sqrt{\Delta t}))}{\sigma\sqrt{\Delta t}}\,dy.$$

Translation invariance allows convolution and FFT. For a moving barrier $h(t)$, the code alternates Gaussian propagation and endpoint masks. It therefore prices a **time-sliced monitoring approximation**, not an exact continuously monitored knock-out. For $H(t)=80e^{.03t}$, the FFT errors against exact exponential-barrier reflection were approximately 0.0525, 0.0397 and 0.0295 at 40, 80 and 160 time slices on a 512-point grid. Refinement reduces error here, but a fixed spatial grid can eventually dominate.

Gaussian-cell propagation uses exact normal-CDF **cell probabilities**, but midpoint continuation values and barrier masks remain approximate. On the supplied 150-cell grid, the errors increased from about 0.102 at 40 steps to 0.136 at 80 steps. **This is a concrete observed nonconvergence warning**, not evidence that the method is accurate. Joint spatial/temporal refinement and exact killed-cell weights are the next improvements.

For Gauss–Hermite quadrature, the probabilists' nodes $z_i$ and weights $w_i$ satisfy

$$\mathbb E[g(Z)]\approx\frac1{\sqrt{2\pi}}\sum_i w_i g(z_i),\quad Z\sim N(0,1).$$

A call payoff has a kink, so higher order need not monotonically reduce error. In the supplied one-forward test, the errors at 16, 32, 64 and 128 nodes were approximately $6.94\cdot10^{-5}$, $1.19\cdot10^{-5}$, $1.65\cdot10^{-5}$ and $2.70\cdot10^{-5}$. Splitting at the strike and using truncated Gaussian moments is preferable where possible.

## E. Bibliography corrections (source-checked)

The following replace or complete the provisional entries in the manuscript. These are references **to the research**, not claims that the algorithms in those papers were implemented here.

- **R3:** Andersen, L. B. G., Andreasen, J., and Eliezer, D. (2002). *Static replication of barrier options: some general results*. *Journal of Computational Finance*, **5**(4), 1–25. DOI: https://doi.org/10.21314/JCF.2002.082 . Earlier working-paper versions circulated in 1998–2000.
- **R5/R17:** Itkin, A., and Muravey, D. (2020). *Semi-closed form prices of barrier options in the Hull–White model*. arXiv:2004.09591. **Merge R17 into R5** and update later cross-references.
- **R13:** Lipton, A., and Sepp, A. (2022). *Toward an efficient hybrid method for pricing barrier options on assets with stochastic volatility*. arXiv:2202.07849.
- **R14:** Hambly, B., Mariapragassam, M., and Reisinger, C. (2016). *A forward equation for barrier options under the Brunick–Shreve Markovian projection*. *Quantitative Finance*, **16**(6). DOI: https://doi.org/10.1080/14697688.2015.1099718 .
- **R15:** Phelan, C. E. (2018). *Fourier transform methods for the pricing of barrier options and other exotic derivatives*. PhD thesis, University College London. https://discovery.ucl.ac.uk/10056432/
- **R16:** Aimi, A., Guardasoni, C., Ortiz-Gracia, L., and Sanfelici, S. (2023). *Fast barrier option pricing by the COS BEM method in Heston model (with Matlab code)*. *Computational Methods in Applied Mathematics*, **23**(2), 301–331. DOI: https://doi.org/10.1515/cmam-2022-0088 .

## F. Honest acceptance gates

1. **Verified analytical benchmark:** independent closed form or independently integrated killed density, with numerical tolerance specified.
2. **Convergence observed:** at least three grid sizes; vary far-domain and volatility boundaries separately.
3. **Monte Carlo uncertainty:** report sampling SE and time-step bias separately, using common random numbers where appropriate.
4. **First-passage prototype:** reject numerical clipping as a substitute for positivity and normalization tests.
5. **Publication claim:** only call an engine validated for the explicitly documented parameter region and tests. None of these experiments constitutes production certification.

**Conclusion:** the existing research code is useful and executable, but it is not uniformly convergent across all tested numerical methods. The Gaussian-cell and Volterra observations are especially important follow-up work. This addendum documents what the code *does*, what the mathematics *proves*, and what remains an approximation.



# Appendix F. The Mathematical Toolbox: Symbols, Formulae, and How to Derive Them

> **For the reader who knows A-level calculus:** This appendix is the toolkit to keep open beside the main book. A symbol is not an explanation; each family below tells you what it means, why it is used, what assumptions it needs, and where it can mislead you. We use a *down-and-out call* as our recurring example. You are not expected to memorize everything. The aim is to learn how to reconstruct it.

## F.1 A suggested route from school mathematics to option pricing

| Your starting skill | Next idea | Why a barrier option needs it | Guide location |
|---|---|---|---|
| Algebra and functions | Piecewise payoff, positive part, indicators | A contract switches on and off | Ch. 1, App. E |
| Exponentials and logarithms | Log returns, compounding | Multiplicative prices become additive | Ch. 2 |
| Differentiation | Delta, Gamma, PDE derivatives | A price changes with spot and time | Ch. 4.5, 13, 26 |
| Integration | Expectations, probability density, discounting | Price = weighted average of possible payoffs | Ch. 4, 22 |
| Normal distribution | Gaussian tails and CDF | Brownian terminal prices | Ch. 3–4 |
| Conditional probability | Brownian bridge | Endpoints do not reveal whether a barrier was crossed | Ch. 8–9 |
| Taylor series | Itô correction and finite differences | Random increments have non-negligible squared terms | Ch. 2, 26 |
| Differential equations | Backward pricing PDE | Carry value from maturity back to today | Ch. 11–14, 19–20 |
| Complex numbers | Fourier/Laplace transforms | Turn convolution and differential operators into simpler expressions | Ch. 23 |
| Linear algebra | Covariance, eigenfunctions, transition matrices | Multiple assets, double barriers, fast backward propagation | Ch. 5, 11, 15, 22 |

**What is the central thread?** The contract tells us what pays. Probability tells us how likely each possible journey is. Discounting converts future cash into today's value. A boundary condition removes journeys that have already triggered the barrier. Numerical algorithms carry this logic through when algebra stops being friendly.

## F.2 The master notation ledger and the mathematics behind it

**Start here if you know A-level mathematics.** Every symbol in this appendix has a job. We first name it, then show the operations it participates in, and finally connect those operations to option prices. A derivative is a sensitivity, an integral is an accumulation, and a probability density tells us how to weight possible outcomes. The more sophisticated mathematics is built from these ideas.

### F.2.1 Contract and price symbols

| Symbol | Say it | Meaning and units | Important qualification |
|---|---|---|---|
| $S_0,S_t,S_T$ | S nought, S at t, S at T | Asset price at inception, now, expiry; currency/share or FX quote | Price versus forward must be distinguished |
| $F_t$ | F at t | Forward price, same price units | Its drift depends on numeraire |
| $K$ | K | Strike, same units as $S$ | A payoff kink occurs at $K$ |
| $H,L,U$ | H, lower, upper | Barrier levels, same units as observable | $H$ also denotes a Hurst exponent in rough models; define locally |
| $T,t,\Delta t$ | T, t, delta t | Expiry, current time, time increment; years | Calendar and year fraction may differ |
| $r,q$ | r, q | Risk-free and dividend/foreign rates; inverse years | Stochastic rates remain inside expectations |
| $V(t,S)$ | V of t and S | Option value; currency units | Path-dependent products need extra state |
| $g(S_T)$ | g of terminal S | Terminal payoff | An at-hit rebate is a separate cashflow |
| $R$ | R | Cash rebate | Hit-date and expiry-date rebates differ |
| $\mathbf1_A$ | indicator of A | One if $A$ occurs, zero otherwise | Not itself a probability |
| $(x)^+$ | positive part | $\max(x,0)$ | Has a kink at zero |
| $\tau_H$ | tau H | First hitting time of barrier; years | A stopping time, not terminal price |
| $D$ | D | Alive state-space region | Sometimes $D=\sigma^2/2$ means diffusivity; redefine locally |
| $\mathbb Q,\mathbb P$ | Q, P | Pricing and physical measures | Pricing probabilities are not forecasts |
| $B_t$ | B at t | Money-market numeraire | Elsewhere $B(t,T)$ is a bond loading |
| $P(t,T)$ | P t T | Unit-payment discount bond price | $P(t,t)=1$ |
| $D(t,T)$ | Discount factor | $\exp[-\int_t^T r_u du]$ | Random if rates are stochastic |

### F.2.2 Probability, calculus and stochastic symbols

| Symbol | Meaning | How to interpret it |
|---|---|---|
| $\mathbb E[X]$ | Expectation | Probability-weighted average |
| $\mathbb E[X\mid\mathcal F_t]$ | Conditional expectation | Average using information known at $t$ |
| $\Pr(A)$ | Event probability | Between zero and one |
| $p(t,y\mid x)$ | Transition density | Density of destination $y$ given starting state $x$ |
| $p^A(t,y\mid x)$ | Killed density | Counts only paths surviving an absorbing boundary |
| $\Phi(z),\varphi(z)$ | Normal CDF and density | $\Phi'(z)=\varphi(z)$ |
| $W_t,dW_t$ | Brownian motion/increment | $\mathbb E[dW_t]=0$, $\mathbb E[(dW_t)^2]=dt$ in Itô shorthand |
| $\sigma,\sigma^2$ | Volatility and variance rate | Log-return units: year$^{-1/2}$ and year$^{-1}$ |
| $\mu$ | Drift | Expected infinitesimal displacement per unit time |
| $\rho$ | Correlation | In $[-1,1]$; a full correlation matrix must be positive semidefinite |
| $f',f''$ | Ordinary derivatives | Slope and curvature |
| $\partial_xf,\partial_{xx}f$ | Partial derivatives | Vary $x$, holding other inputs fixed |
| $\int_a^bf(x)dx$ | Integral | Accumulated contributions |
| $\sum_{j=1}^na_j$ | Sum | Add discrete contributions |
| $\inf,\sup$ | Infimum, supremum | Greatest lower and least upper bounds |
| $\mathcal A$ | Infinitesimal generator | Local expected evolution operator |
| $\delta(x-y)$ | Dirac point source | Unit point mass in a distributional sense |
| $\widehat f(s)$ | Laplace transform | Exponentially weighted time integral |
| $i,\Re z,\Im z$ | Complex notation | $i^2=-1$; real/imaginary components |
| $\operatorname{Res}$ | Residue | Coefficient of a simple reciprocal pole term |
| $O(h^p)$ | Big-O order | Error bounded by a multiple of $h^p$ near zero |
| $\langle X,Y\rangle_t$ | Quadratic covariation | Accumulated shared random variation |
| $\mathcal F_t$ | Information at time $t$ | Events observable up to that time |
| $C_K,C_{KK},C_T$ | Call-price derivatives | Strike slope, strike curvature, maturity sensitivity |
| $p_T(s),F_T(s)$ | Terminal density/CDF | $F_T(s)=\int_{-\infty}^sp_T(u)du$ |

### F.2.3 Model and numerical symbols

| Symbol | Context | Explanation |
|---|---|---|
| $\beta,\nu,\alpha_t$ | SABR | Backbone exponent, vol-of-vol, volatility factor |
| $v_t,\kappa,\theta,\xi$ | Heston | Variance, mean reversion, long-run variance, vol-of-vol |
| $L(t,S)$ | SLV | Leverage function |
| $a,b,\eta$ | Gaussian rates | Factor reversion speeds and volatility |
| $x_t,y_t$ | G2++/Cheyette | Model-specific states |
| $B_a(t,T)$ | Gaussian rates | Bond factor loading |
| $\lambda,J,N_t$ | Bates | Jump intensity, log-jump size, count |
| $A_t,E_t$ | Parisian | Total occupation time and current excursion age |
| $M_t,m_t$ | Extrema | Running maximum/minimum |
| $\Psi(z)$ | Lévy | Characteristic exponent with local sign convention |
| $\Delta x,\Delta t$ | Numerical grids | Spatial and temporal steps |
| $Q_{ij}$ | Killed transition | Surviving cell transition probability |
| $\varepsilon$ | Error tolerance | State absolute/relative units |

### F.2.4 Algebra before calculus: rearranging equations without fear

Calculus is easier when algebra feels familiar. Before differentiating anything, learn to rearrange it carefully. An equation is a balance: doing the same permitted operation to both sides preserves equality. You may add the same quantity, multiply by the same nonzero number, factor, expand or substitute an equivalent expression. You **cannot** divide by something that might be zero without considering that case separately.

**Fractions.** $a/b+c/d=(ad+bc)/(bd)$ for nonzero $b,d$. To solve $3x/5=12$, multiply both sides by $5$ and divide by $3$, giving $x=20$. If a rate formula contains $1/a$, always ask what happens at $a=0$ before coding it.

**Factorization.** $x^2-9=(x-3)(x+3)$ because multiplying the brackets gives $x^2+3x-3x-9$. This tells us $x^2-9=0$ has solutions $x=\pm3$. The zero-product rule works because a product is zero only if at least one factor is zero.

**Completing the square.** This is particularly important because a Gaussian density is an exponential of a *square*. Start with

$$x^2+6x+5.$$

Half the coefficient of $x$ is $3$. Add and subtract $3^2=9$:

$$x^2+6x+5=(x^2+6x+9)-9+5=(x+3)^2-4.$$

**Why bother?** We have rewritten a quadratic as a perfect square plus a constant. Its minimum is now obvious: $(x+3)^2\ge0$, so the minimum value is $-4$ at $x=-3$. The general identity is

$$\boxed{ax^2+bx+c=a\left(x+\frac{b}{2a}\right)^2+c-\frac{b^2}{4a},\quad a\ne0.}$$

**A Gaussian calculation using exactly the same trick.** Let $Z\sim N(0,1)$. To calculate $\mathbb E[e^{tZ}]$, write its integral:

$$\mathbb E[e^{tZ}]=\frac1{\sqrt{2\pi}}\int_{-\infty}^{\infty}e^{tz-z^2/2}dz.$$

Complete the square in the exponent:

$$tz-\frac{z^2}{2}=-\frac12(z^2-2tz)=-\frac12(z-t)^2+\frac{t^2}{2}.$$

The integral of the shifted standard-normal density is one, hence

$$\boxed{\mathbb E[e^{tZ}]=e^{t^2/2}.}$$

This elementary result is why lognormal expectations and Gaussian interest-rate bond convexity contain a *plus one-half variance* term. For $X=m+sZ$, $\mathbb E[e^X]=e^{m+s^2/2}$. In a Gaussian-rate model, $\mathbb E[e^{-I}]=e^{-\mathbb E[I]+\operatorname{Var}(I)/2}$ when $I$ is Gaussian. **Same algebra, much fancier financial application.**

**Exponents and logarithms.** $e^{a+b}=e^ae^b$, $\log(ab)=\log a+\log b$ for positive $a,b$, and $\log(e^x)=x$. This is why $\log(S_T/S_0)$ turns a product of price-growth factors into a sum of log returns. The logarithm of a negative price is not defined in ordinary real arithmetic.

**Square roots and rationalization.** $\sqrt{x^2}=|x|$, not automatically $x$. For $x\ne0$, $(\sqrt{1+x}-1)/x=1/(\sqrt{1+x}+1)$ after multiplying numerator and denominator by the conjugate. The second expression is numerically more stable near zero. This is the same reason to use `expm1` for expressions such as $1-e^{-aT}$.

**Functions and inverse functions.** If $y=e^x$, then $x=\log y$ for $y>0$. If $y=\Phi(x)$, its inverse $x=\Phi^{-1}(y)$ is defined for $0<y<1$. An inverse function is not a reciprocal: $f^{-1}(x)$ generally does **not** mean $1/f(x)$.

**Units are algebra too.** A strike and spot can be subtracted only if expressed in the same units; $\sigma\sqrt T$ is dimensionless when volatility has units year$^{-1/2}$ and time is in years. A probability has no units, while a density in price has units inverse price. If an equation fails a units check, it cannot be right.

**Three quick exercises.** (1) Complete the square in $x^2-4x+7$: $(x-2)^2+3$. (2) Solve $2x^2-8x=0$: $2x(x-4)=0$, so $x=0$ or $4$. (3) For $X\sim N(0.02,0.04)$, compute $\mathbb E[e^X]=e^{0.02+0.04/2}=e^{0.04}$; here $0.04$ is the **variance**, not the standard deviation.

### F.2.5 Ordinary calculus: the rules, and why they matter

| Operation | Rule | Financial use |
|---|---|---|
| Power | $(x^n)'=nx^{n-1}$ | Taylor expansions and finite differences |
| Exponential | $(e^{g(x)})'=e^{g(x)}g'(x)$ | Discount factors and lognormal prices |
| Logarithm | $(\log x)'=1/x$ | Log returns and $d_1$ |
| Product | $(fg)'=f'g+fg'$ | Vega, Vanna and hedging |
| Quotient | $(f/g)'=(f'g-fg')/g^2$ | Swap-rate sensitivities |
| Chain | $(f\circ g)'=f'(g)g'$ | All normal-CDF Greeks |
| Partial derivative | $\partial_SV$ | Change spot while fixing other model inputs |
| Integration by parts | $\int u\,dv=uv-\int v\,du$ | Dupire and Laplace derivatives |
| Substitution | $u=g(x),\ du=g'(x)dx$ | Gaussian standardization |
| Fundamental theorem | $\frac d{dx}\int_a^xf(u)du=f(x)$ | Density/CDF connection |

**Worked chain rule.** If $f(x)=e^{x^2}$, write $u=x^2$. Then $df/du=e^u$ and $du/dx=2x$. Multiply: $f'(x)=2xe^{x^2}$. This same two-step reasoning differentiates $\Phi(d_1)$: first $\Phi'(d_1)=\varphi(d_1)$, then multiply by the derivative of $d_1$.

**Leibniz rule, including moving limits.** If $I(K)=\int_K^\infty f(s,K)ds$, then, under suitable regularity and tail conditions,

$$I'(K)=-f(K,K)+\int_K^\infty\partial_Kf(s,K)ds.$$

This is the key to the strike Greeks and the Breeden–Litzenberger result below. The lower-limit term is not optional: it happens to vanish for a call because its payoff is zero at $s=K$.

**L'Hôpital's rule.** If numerator and denominator both approach zero (or both diverge), and the theorem's differentiability and limit hypotheses hold, a ratio's limit may equal the limit of the ratio of derivatives. For the Gaussian-rate loading,

$$\lim_{a\to0}\frac{1-e^{-a(T-t)}}a=\lim_{a\to0}(T-t)e^{-a(T-t)}=T-t.$$

This explains the zero-mean-reversion limit. In code, `-expm1(-a*(T-t))/a` reduces cancellation, with a separate limit at $a=0$.

**Integration as expectation.** A payoff $g(s)$ under density $p(s)$ has expected value $\int g(s)p(s)ds$. For a European call, the lower integration limit is its strike; for a continuously monitored knock-out, replace the unrestricted density with the *killed* density. A perfectly evaluated integral of the wrong density is still the wrong option price.

### F.2.6 The normal distribution's two derivative identities

The standard normal density and CDF are

$$\varphi(z)=\frac{e^{-z^2/2}}{\sqrt{2\pi}},\qquad \Phi(z)=\int_{-\infty}^z\varphi(u)du.$$

The fundamental theorem gives $\Phi'(z)=\varphi(z)$; the chain rule gives $\varphi'(z)=-z\varphi(z)$. These two identities, plus the product rule, account for much of the algebra in vanilla Greeks.

### F.2.7 Black–Scholes Delta, Gamma, Vega and Vanna from first principles

For a European call with deterministic continuously compounded $r,q$ and constant volatility $\sigma$,

$$C=Se^{-qT}\Phi(d_1)-Ke^{-rT}\Phi(d_2),$$

$$d_1=\frac{\log(S/K)+(r-q+\sigma^2/2)T}{\sigma\sqrt T},\qquad d_2=d_1-\sigma\sqrt T.$$

**Decoder:** $S$ is today's price, $K$ strike, $T$ years to expiry, $r$ risk-free rate, $q$ dividend yield, $\sigma$ annualized volatility. A partial derivative changes one input while holding the others fixed. The Gaussian identity $Se^{-qT}\varphi(d_1)=Ke^{-rT}\varphi(d_2)$ follows by substituting the definitions and simplifying their exponential ratio.

**Delta.** Differentiate both call terms with respect to $S$. The two chain-rule terms containing $\varphi$ cancel by the Gaussian identity:

$$\boxed{\Delta=\partial_SC=e^{-qT}\Phi(d_1).}$$

**Gamma.** Differentiate Delta again, using $\partial_Sd_1=1/(S\sigma\sqrt T)$:

$$\boxed{\Gamma=\partial_{SS}C=\frac{e^{-qT}\varphi(d_1)}{S\sigma\sqrt T}.}$$

**Vega.** Differentiate the call with respect to $\sigma$, factor the same Gaussian identity, and use $\partial_\sigma d_1-\partial_\sigma d_2=\sqrt T$:

$$\boxed{\mathcal V=\partial_\sigma C=Se^{-qT}\varphi(d_1)\sqrt T.}$$

**Vanna, route 1: differentiate Delta with respect to volatility.** Rewrite

$$d_1=\frac{\log(S/K)+(r-q)T}{\sigma\sqrt T}+\frac{\sigma\sqrt T}{2}.$$

Differentiating the reciprocal and linear terms gives $\partial_\sigma d_1=\sqrt T-d_1/\sigma=-d_2/\sigma$. Thus

$$\boxed{\partial_\sigma\Delta=e^{-qT}\varphi(d_1)\left(\sqrt T-\frac{d_1}{\sigma}\right)=-\frac{e^{-qT}\varphi(d_1)d_2}{\sigma}.}$$

**Vanna, route 2: differentiate Vega with respect to spot.** Apply the product rule to $Se^{-qT}\varphi(d_1)\sqrt T$, then $\varphi'(d_1)=-d_1\varphi(d_1)$ and $\partial_Sd_1=1/(S\sigma\sqrt T)$:

$$\partial_S\mathcal V=e^{-qT}\varphi(d_1)\sqrt T-Se^{-qT}\sqrt T\frac{d_1\varphi(d_1)}{S\sigma\sqrt T}=e^{-qT}\varphi(d_1)\left(\sqrt T-\frac{d_1}{\sigma}\right).$$

Both routes agree because sufficiently smooth mixed derivatives commute. **Everyday explanation:** Vanna answers either “how does Delta change when volatility changes?” or “how does Vega change when the share price changes?” It is ordinary chain and product rules applied twice. For barrier payoffs, the derivatives can become unstable or one-sided near the wall, so do not transplant the vanilla formula without re-deriving the barrier value.

### F.2.8 Strike Delta and Breeden–Litzenberger: where the probabilities hide

**This is a different derivative from spot Delta.** Keep today's spot and maturity fixed, and change the *contractual strike*. For deterministic rates and a sufficiently regular European call surface,

$$C(K,T)=e^{-rT}\int_K^\infty(s-K)p_T(s)ds.$$

Apply the Leibniz rule from F.2.5. The lower-bound contribution is $(K-K)p_T(K)=0$, while $\partial_K[(s-K)p_T(s)]=-p_T(s)$. Therefore

$$\boxed{C_K=-e^{-rT}\int_K^\infty p_T(s)ds=-e^{-rT}\mathbb Q(S_T>K).}$$

**Everyday explanation:** Raising the strike by a tiny amount reduces the call's payoff by that amount *only on paths where it finishes in the money*. The strike slope is therefore minus the discounted probability of finishing above the strike. For example, if the slope is $-0.55$ and $rT=0.05$, the risk-neutral tail probability is approximately $0.55e^{0.05}=0.5782$, or 57.82%. This is not a physical forecast.

Differentiate once more, using the fundamental theorem:

$$\boxed{C_{KK}=e^{-rT}p_T(K),\qquad p_T(K)=e^{rT}C_{KK}.}$$

This is the **Breeden–Litzenberger identity**: the curvature of the European call-price curve across strikes reveals the *risk-neutral terminal density*. The first strike derivative is the value of a unit cash-or-nothing digital with a minus sign: $D_{\mathrm{digital}}=-C_K$. Since a density is nonnegative, arbitrage-free calls must be decreasing and convex in strike: $C_K\le0$, $C_{KK}\ge0$.

**Black–Scholes cross-check:** holding $\sigma$ fixed when differentiating the *flat-volatility Black–Scholes model* gives

$$C_K=-e^{-rT}\Phi(d_2),\qquad C_{KK}=\frac{e^{-rT}\varphi(d_2)}{K\sigma\sqrt T}.$$

Thus $p_T(K)=\varphi(d_2)/(K\sigma\sqrt T)$, the lognormal density. **For an observed volatility smile, do not hold implied volatility fixed across strikes** when extracting the market density: differentiate the *total fitted call-price surface*, including its strike-dependent volatility. Use arbitrage-aware interpolation because second numerical differences amplify quote noise.

**Historical source:** Breeden, D. T. and Litzenberger, R. H. (1978), “Prices of State-Contingent Claims Implicit in Option Prices,” *The Journal of Business* 51(4), 621–651, DOI [10.1086/296025](https://doi.org/10.1086/296025).

### F.2.9 Why this leads directly to the forward Kolmogorov equation

Breeden–Litzenberger tells us the **terminal density** at every maturity. The forward Kolmogorov, or **Fokker–Planck**, equation tells us **how that density evolves through time** under a chosen diffusion model. These are complementary views of the same object.

Under the risk-neutral local-volatility diffusion with deterministic rates,

$$dS_t=(r-q)S_tdt+\sigma_{\rm loc}(t,S_t)S_tdW_t,$$

let $p(T,s)$ denote the density of $S_T$ given today's spot. The forward density equation is

$$\boxed{\partial_Tp=-\partial_s[(r-q)sp]+\frac12\partial_{ss}[\sigma_{\rm loc}^2(T,s)s^2p].}$$

**Everyday explanation:** Probability does not vanish when share prices move. Drift transports probability toward different prices; diffusion spreads it. The first derivative describes transport, and the second derivative describes spreading. The equation starts from a concentrated initial probability at today's spot and propagates the density forward to later dates.

**Where does it come from?** The backward generator acts on a smooth test payoff $f$ as $\mathcal Af=(r-q)sf_s+\tfrac12\sigma_{\rm loc}^2s^2f_{ss}$. Differentiate $\mathbb E[f(S_T)]=\int f(s)p(T,s)ds$ with respect to $T$, use the generator, then integrate by parts to transfer derivatives from $f$ to $p$. Assuming boundary flux terms vanish, the adjoint operator gives precisely the forward equation above. This is the mathematical relationship between the **backward value equation** and the **forward density equation**.

### F.2.10 Derive Dupire from strike curvature and forward probability flow

We now connect the two identities rather than quoting Dupire as a mysterious calibration formula. Start from the call integral and differentiate with respect to maturity:

$$C_T=-rC+e^{-rT}\int_K^\infty(s-K)p_T(T,s)ds.$$

Substitute the Fokker–Planck equation. For the drift contribution, integrate by parts once:

$$-\int_K^\infty(s-K)\partial_s[(r-q)sp]ds=(r-q)\int_K^\infty sp\,ds.$$

Use $\int_K^\infty sp\,ds=e^{rT}(C-KC_K)$. For the diffusion term, integrate by parts **twice**, setting $a(T,s)=\sigma_{\rm loc}^2(T,s)s^2$:

$$\frac12\int_K^\infty(s-K)\partial_{ss}[ap]ds=\frac12a(T,K)p(T,K),$$

assuming the required boundary terms vanish. Finally use **Breeden–Litzenberger** $e^{-rT}p(T,K)=C_{KK}$:

$$\boxed{C_T=\frac12\sigma_{\rm loc}^2(T,K)K^2C_{KK}-(r-q)KC_K-qC.}$$

Solve for the local variance:

$$\boxed{\sigma_{\rm loc}^2(T,K)=\frac{2[C_T+(r-q)KC_K+qC]}{K^2C_{KK}}.}$$

**This is why Dupire has exactly these derivatives:** $C_T$ measures how the *entire option-price surface* changes as maturity increases; $C_K$ encodes the risk-neutral tail probability; $C_{KK}$ encodes the terminal density; and the factor $K^2$ comes from the proportional diffusion coefficient $\sigma_{\rm loc}S$. The drift and discount terms account for carry and present value. The formula requires an arbitrage-free sufficiently smooth European call surface, deterministic rates and yield, and diffusion assumptions. It must be modified for jumps, discrete dividends and stochastic discounting.

### F.2.11 Why Dupire's exact vanilla fit is not a barrier fit

Suppose two models have the same terminal density $p_T(s)$ at every maturity, so their European call prices agree. They can nevertheless assign different probabilities to a path that falls through $80$ and later recovers to $110$. **A vanilla option sees only the final $110; a down-and-out call sees the earlier $80 touch and is cancelled.**

Breeden–Litzenberger extracts **terminal** densities. Dupire constructs a Markov diffusion consistent with those marginal densities under its assumptions. Neither alone identifies every joint path law or first-passage distribution. For a barrier we instead require a killed transition density $p^A(T,y\mid x)$ or an equivalent absorbing PDE, bridge law, first-hit distribution or validated path simulation. The forward density equation must then be solved on the *alive domain* with absorbing boundary and probability flux leaving the domain; the lost mass is first-hit probability. The backward equation values the surviving cashflows. This is the precise link from strike derivatives to barrier pricing.

### F.2.12 Stochastic calculus: the three extra rules

Ordinary Taylor expansion says $df\approx f_tdt+f_xdX+\tfrac12f_{xx}(dX)^2$. For an Itô diffusion $dX=b\,dt+a\,dW$, Brownian increments have typical size $\sqrt{dt}$, so their squares contribute at order $dt$. In quadratic-variation shorthand, $(dW)^2=dt$, $dt\,dW=0$, and $(dt)^2=0$. These are not ordinary algebraic equalities of infinitesimals.

Therefore

$$\boxed{df(t,X_t)=[f_t+bf_x+\tfrac12a^2f_{xx}]dt+af_xdW_t.}$$

**Log-price example:** $f(S)=\log S$ has $f'=1/S$ and $f''=-1/S^2$. For $dS=(r-q)Sdt+\sigma S\,dW$, Itô gives

$$d\log S=(r-q-\sigma^2/2)dt+\sigma dW.$$

The $-\sigma^2/2$ is the curvature correction, not a trading cost.

**Stochastic product rule:** for continuous Itô processes, $d(XY)=X\,dY+Y\,dX+d\langle X,Y\rangle$. If two Brownian shocks have correlation $\rho$, their cross variation is $d\langle W_1,W_2\rangle=\rho dt$. That produces the mixed derivative in SABR, Heston and multi-asset PDEs. Under square-integrability and adaptedness, the Itô integral has zero expectation and satisfies the isometry $\mathbb E[(\int_0^TH_t\,dW_t)^2]=\mathbb E[\int_0^TH_t^2dt]$.

### F.2.13 Exercises and independent checks

1. **Chain rule:** Differentiate $e^{3x^2}$. **Answer:** $6xe^{3x^2}$.
2. **L'Hôpital:** Evaluate $\lim_{a\to0}(1-e^{-aT})/a$. **Answer:** $T$.
3. **Vanna:** Differentiate Vega with respect to spot and Delta with respect to volatility. **Answer:** both equal $e^{-qT}\varphi(d_1)(\sqrt T-d_1/\sigma)$ under the vanilla model.
4. **Strike slope:** If $C_K=-0.60$, $r=0.04$, $T=1$, find $\mathbb Q(S_T>K)$. **Answer:** $0.60e^{0.04}\approx0.6245$.
5. **Digital:** A unit cash-or-nothing call is worth $-C_K$ under deterministic discounting. If $C_K=-0.60$, a digital paying $10$ is worth **$6**, not $6e^{0.04}$ (the latter is its undiscounted risk-neutral expectation).
6. **Dupire:** Why does the local-vol formula divide by $K^2C_{KK}$? **Answer:** $C_{KK}$ is discounted terminal density; $K^2$ is the squared proportional spot factor in the local diffusion variance.
7. **Barrier:** Can strike curvature alone price a continuously monitored down-and-out call? **Answer:** No. It does not specify the probability of first hitting the wall and recovering before expiry.
8. **Itô:** If $dX=\mu dt+\sigma dW$, show $d(X^2)=(2\mu X+\sigma^2)dt+2\sigma XdW$. The extra $\sigma^2dt$ comes from quadratic variation.

**Cross-reading:** Chapter 4 for vanilla Greeks; Chapter 6 for first passage; Chapter 13 for Dupire; Chapter 16 for numerical engines; Chapter 22 for density quadrature; Chapter 23 for transforms; Appendix I for Laplace/complex analysis. Each method uses the same basic rule: identify the cashflow, the correct probability law, and the mathematical operation that connects them.


### F.2.14 Probability measures: changing the weights, not changing history

We have said repeatedly that an expectation is a probability-weighted average. Now let us make that statement precise, because **Radon–Nikodym derivatives and changes of numeraire are just careful ways of changing those weights**.

#### F.2.14.1 Begin with a two-outcome example

Suppose a future cashflow is $120$ in an up state and $80$ in a down state. Under a real-world probability measure $\mathbb P$, suppose the probabilities are $0.70$ and $0.30$. Its physical expected cashflow is $0.70(120)+0.30(80)=108$.

Now suppose the *pricing* probabilities under $\mathbb Q$ are $0.55$ and $0.45$. Its pricing-measure expected cashflow is $0.55(120)+0.45(80)=102$. **The two possible payoffs did not change. Only the weights changed.** To obtain a present value under a deterministic continuously compounded rate $r$, discount the risk-neutral expectation by $e^{-rT}$. Neither expectation is automatically a market price without its appropriate pricing assumptions.

We can translate one expectation into the other using a weight for each outcome:

$$L(\text{up})=\frac{0.55}{0.70}=\frac{11}{14},\qquad L(\text{down})=\frac{0.45}{0.30}=1.5.$$

Then $\mathbb E^{\mathbb P}[L]=0.70(11/14)+0.30(1.5)=1$ and

$$\mathbb E^{\mathbb Q}[X]=\mathbb E^{\mathbb P}[LX]=0.70\frac{11}{14}(120)+0.30(1.5)(80)=102.$$

**Everyday explanation:** If an outcome receives less probability under the new measure, its weight is below one; if it receives more, its weight is above one. Multiplying by the weight and then averaging with the original probabilities gives the new average. This is the discrete version of the Radon–Nikodym derivative.

#### F.2.14.2 The Radon–Nikodym derivative, carefully stated

For probability measures $\mathbb Q$ and $\mathbb P$ on the same measurable space, if $\mathbb Q$ is **absolutely continuous** with respect to $\mathbb P$ (every $\mathbb P$-impossible event is also $\mathbb Q$-impossible), the Radon–Nikodym theorem supplies a nonnegative random variable

$$\boxed{L=\frac{d\mathbb Q}{d\mathbb P},\qquad \mathbb E^{\mathbb P}[L]=1,\qquad \mathbb E^{\mathbb Q}[X]=\mathbb E^{\mathbb P}[LX].}$$

The symbols $d\mathbb Q/d\mathbb P$ look like an ordinary fraction, but they mean a **density of one probability measure relative to another**, not the derivative of a price with respect to a numerical variable. In a continuous state model with densities $p_{\mathbb P}(x)$ and $p_{\mathbb Q}(x)$, the weight is $L(x)=p_{\mathbb Q}(x)/p_{\mathbb P}(x)$ wherever the denominator is positive. Then $\int X(x)p_{\mathbb Q}(x)dx=\int X(x)L(x)p_{\mathbb P}(x)dx$.

For a terminal density $L_T=d\mathbb Q/d\mathbb P$ on $\mathcal F_T$, define $L_t=\mathbb E^{\mathbb P}[L_T\mid\mathcal F_t]$. This is the **density process**. Under suitable equivalence and integrability conditions it is a positive martingale. Changing measure does not make an event that was impossible under an equivalent original measure suddenly possible.

#### F.2.14.3 Girsanov: what happens to Brownian drift?

Let $W_t^{\mathbb P}$ be Brownian motion under $\mathbb P$ and take a constant $\theta$. Define

$$L_T=\exp\left[-\theta W_T^{\mathbb P}-\frac12\theta^2T\right].$$

Complete the square in the normal density, exactly as in F.2.5, to see why $\mathbb E^{\mathbb P}[L_T]=1$. Define $d\mathbb Q/d\mathbb P=L_T$. Under Girsanov's theorem (with the appropriate martingale conditions),

$$\boxed{W_t^{\mathbb Q}=W_t^{\mathbb P}+\theta t}$$

is Brownian motion under $\mathbb Q$. If under $\mathbb P$ a stock satisfies $dS/S=\mu_{\mathbb P}dt+\sigma dW^{\mathbb P}$, substitute $dW^{\mathbb P}=dW^{\mathbb Q}-\theta dt$:

$$\frac{dS}{S}=(\mu_{\mathbb P}-\sigma\theta)dt+\sigma dW^{\mathbb Q}.$$

Choosing $\theta=(\mu_{\mathbb P}-(r-q))/\sigma$ produces risk-neutral drift $r-q$ in this simple complete-market setting. **The price paths have not been physically altered**; the probability law used to average them has changed. In incomplete markets, no-arbitrage alone may not select a unique pricing measure.

**Why the exponential weight works.** Under $\mathbb P$, $W_T^{\mathbb P}$ has normal density $\varphi_T(w)=e^{-w^2/(2T)}/\sqrt{2\pi T}$. Multiplying by $L_T$ produces

$$L_T(w)\varphi_T(w)=\frac1{\sqrt{2\pi T}}\exp\left[-\frac{w^2+2\theta Tw+\theta^2T^2}{2T}\right]=\frac1{\sqrt{2\pi T}}e^{-(w+\theta T)^2/(2T)}.$$

This is a Gaussian density centred at $-\theta T$. Therefore under $\mathbb Q$, $W_T^{\mathbb P}$ has mean $-\theta T$, while $W_T^{\mathbb Q}=W_T^{\mathbb P}+\theta T$ has mean zero. Girsanov's theorem establishes the corresponding Brownian property for the **whole process**, not merely its final distribution. The completed square is the bridge from school algebra to a probability-measure change.

#### F.2.14.4 Change of numeraire: changing the measuring stick

A **numeraire** is a strictly positive tradable asset used as the unit in which other asset prices are measured. Think of expressing the same height in metres rather than feet: the underlying object does not change, but its numerical description does. In finance the analogy is more subtle because the new unit itself can be random, and the probability weights must change consistently.

Let $B_t$ be the money-market account and $N_t>0$ another tradable numeraire. Suppose $\mathbb Q^B$ is the measure associated with $B$, and $\mathbb Q^N$ the measure associated with $N$. Under standard no-arbitrage and integrability assumptions, the density process is

$$\boxed{\left.\frac{d\mathbb Q^N}{d\mathbb Q^B}\right|_{\mathcal F_t}=\frac{N_t/B_t}{N_0/B_0}.}$$

For a payoff $X_T$ in currency units, its value is equivalently

$$\boxed{V_t=B_t\mathbb E_t^{\mathbb Q^B}\left[\frac{X_T}{B_T}\right]=N_t\mathbb E_t^{\mathbb Q^N}\left[\frac{X_T}{N_T}\right].}$$

**Step-by-step check at time zero:** $\mathbb E^{\mathbb Q^N}[X_T/N_T]=\mathbb E^{\mathbb Q^B}[(N_T/B_T)/(N_0/B_0)\cdot X_T/N_T]=(B_0/N_0)\mathbb E^{\mathbb Q^B}[X_T/B_T]$. Multiplying by $N_0$ returns $B_0\mathbb E^{\mathbb Q^B}[X_T/B_T]$. **The price is unchanged.** We changed the units and the probability weights together.

**A caution:** This is not ordinary differentiation of a payoff with respect to probability. It is *reweighting an expectation* using the Radon–Nikodym density. The $d$ in $d\mathbb Q^N/d\mathbb Q^B$ is measure-theoretic notation, not the same operation as $dV/dS$.

#### F.2.14.5 Short-rate measure versus forward measure: a practical bond example

Under the money-market measure, the short rate $r_t$ determines the account $B_t=\exp(\int_0^t r_u du)$. The value of a unit-payment bond maturing at $T$ is

$$P(t,T)=B_t\mathbb E_t^{\mathbb Q^B}\left[\frac1{B_T}\right].$$

Choose the **$T$-maturity bond** $P(t,T)$ as the new numeraire. The associated $T$-forward measure is $\mathbb Q^T$. For a cashflow $X_T$ paid at that same date,

$$\boxed{V_t=P(t,T)\mathbb E_t^{\mathbb Q^T}[X_T].}$$

**Why this helps:** the random discount factor has disappeared *from inside the expectation* because the bond price outside already represents the appropriate discounting. The risk has not disappeared; it has moved into the probability weights and the forward-measure dynamics. If $X_T$ is a bond-option payoff, this can make the calculation much easier.

For example, a $T$-settled claim paying $100$ if an event occurs has price $100P(t,T)\mathbb Q^T(\text{event}\mid\mathcal F_t)$, assuming the event is measurable at $T$. This is the forward-measure counterpart of strike Delta and digital pricing. With a *random payment date* such as an at-hit rebate, one fixed $T$-forward measure cannot simply be used without carefully accounting for the actual cashflow time.

#### F.2.14.6 Forward rates, numeraires and the drift change

For a forward contract delivering an asset at $T$, the forward price under constant deterministic rates and continuous dividend yield is $F_t=S_te^{(r-q)(T-t)}$. In stochastic-rate models, forwards and bond ratios require the relevant tradable numeraire and covariance adjustments. Under a $T$-forward measure, a suitable **tradable forward price** (for example, the ratio of an asset price to the $T$-bond, with cashflow conventions handled correctly) is a martingale when expressed in the correct units. Its drift need not be zero under the money-market measure.

A useful rate example is the simple forward rate over $[T_1,T_2]$:

$$L(t;T_1,T_2)=\frac1\delta\left(\frac{P(t,T_1)}{P(t,T_2)}-1\right),\qquad\delta=T_2-T_1\text{ in year fractions}.$$

Under the $T_2$-forward measure, the bond-price ratio $P(t,T_1)/P(t,T_2)$ is a martingale under standard assumptions, and hence so is $L(t;T_1,T_2)$ for $t\le T_1$. Under the money-market measure, covariance with the numeraire generally creates a drift. **This is why changing from short-rate to forward-rate pricing is not merely substituting a different interest rate into the same formula.**

#### F.2.14.7 A short numerical example and three traps

Suppose $P(0,T)=0.95$ and under the $T$-forward measure a $10$ digital payoff has event probability $0.60$. Its price is $0.95\times10\times0.60=5.70$. Do not multiply by an additional $e^{-rT}$: that would discount twice. If the payoff is in a foreign currency, first specify the conversion and numeraire consistently; changing the drift alone does not transform a foreign-paid payoff.

**Trap 1:** Risk-neutral probabilities are not real-world forecasts. **Trap 2:** A density ratio is not a spot-price Greek. **Trap 3:** Changing numeraire changes the associated measure, but not the arbitrage-free value of the same correctly specified cashflow.

### F.2.15 Forward Kolmogorov, backward valuation and the probability-flow picture

Return to $dS=b(t,S)dt+a(t,S)dW$ under a specified measure. Its **backward generator** acts on a smooth payoff $f$ as

$$\mathcal Af=b(t,s)f_s+\frac12a(t,s)^2f_{ss}.$$

The **forward Fokker–Planck equation** acts on the probability density $p(t,s)$:

$$\boxed{p_t=-\partial_s(bp)+\frac12\partial_{ss}(a^2p).}$$

To see why, take a smooth test function $f$ and write $\mathbb E[f(S_t)]=\int f(s)p(t,s)ds$. Itô's lemma gives $d\mathbb E[f(S_t)]/dt=\mathbb E[\mathcal Af(S_t)]$. Integrate the drift term $\int bf_sp\,ds$ by parts once, and the diffusion term $\int\tfrac12a^2f_{ss}p\,ds$ by parts twice. If the boundary terms vanish, all derivatives transfer from $f$ onto $p$, giving the forward equation. This is the **adjoint** relationship.

**Picture it with people moving between rooms.** The forward equation starts with everyone in one room and asks how the crowd spreads across rooms over time. The backward equation starts with a reward assigned to each future room and asks what that reward is worth from today's room. They use the same transition probabilities but in opposite directions.

For a continuously monitored lower barrier $H$, the forward density is solved only on $s>H$ with absorbing boundary $p(t,H)=0$ for a regular nondegenerate diffusion. The total surviving probability is $M(t)=\int_H^\infty p(t,s)ds$. Define the probability current $j(t,s)=b(t,s)p(t,s)-\tfrac12\partial_s[a(t,s)^2p(t,s)]$, so $p_t=-\partial_s j$. If current vanishes at infinity, then $M'(t)=j(t,H)$. At a lower absorbing wall, this current is normally negative; the **positive outward hitting flux** is $J_{\mathrm{out}}(t)=-j(t,H)$, giving $M'(t)=-J_{\mathrm{out}}(t)$. The **lost probability mass is the first-hit distribution**. The backward option value obeys $V(t,H)=0$ for a zero-rebate knockout and a terminal payoff condition at maturity.

This completes the bridge: **Breeden–Litzenberger extracts terminal densities from vanilla prices; Fokker–Planck evolves densities; Dupire identifies a local diffusion consistent with vanilla call surfaces; an absorbing boundary removes hit paths; and backward propagation prices the surviving payoff.** Each arrow uses assumptions, and no arrow makes a vanilla surface uniquely determine every path-dependent price.

### F.2.16 Exercises: probability reweighting and numeraire changes

1. **Two-state reweighting.** If $\mathbb P$ probabilities are $(0.8,0.2)$ and $\mathbb Q$ probabilities are $(0.6,0.4)$, find $L=d\mathbb Q/d\mathbb P$. **Answer:** $(0.75,2)$, with $\mathbb E^{\mathbb P}[L]=0.8(0.75)+0.2(2)=1$.
2. **Forward-measure digital.** A claim pays $20$ at $T$ if an event occurs, $P(0,T)=0.92$, and $\mathbb Q^T(A)=0.25$. **Answer:** $20(0.92)(0.25)=4.60$.
3. **Why not discount twice?** The $T$-bond price already carries the correct discounting when the $T$-forward expectation is used.
4. **Girsanov sign check.** If $dW^{\mathbb Q}=dW^{\mathbb P}+\theta dt$, then $dW^{\mathbb P}=dW^{\mathbb Q}-\theta dt$ and the drift changes from $\mu_{\mathbb P}$ to $\mu_{\mathbb P}-\sigma\theta$.
5. **Forward versus backward.** Which equation starts from a known probability distribution? **Answer:** Fokker–Planck. Which starts from a known terminal payoff? **Answer:** the backward valuation PDE.
6. **Barrier flux.** If surviving probability decreases from $0.9$ to $0.8$, the probability of a hit during that interval is $0.1$ (assuming no other source of probability loss).

**Further reading:** Girsanov and change-of-numeraire theorems require martingale/integrability hypotheses; this introductory derivation explains their mechanics, not their full measure-theoretic proofs. See Chapters 12, 15, 24–25 and Appendix I for rates, FX, transforms and probability measures.


## F.3 Ten mathematical building blocks, derived from the ground up

The purpose of this section is to turn ten apparently difficult ideas into calculations you can reproduce. Each building block starts with an actual contract or numerical question, derives the mathematics, explains the symbols, and identifies what would make the answer wrong. Read F.2 first for algebra, calculus, probability measures and Itô's lemma. Throughout, prices are under a specified pricing measure; where we use constant $r,q,\sigma$, we say so explicitly.

### F.3.1 Payoffs, indicators and the difference between a destination and a journey

**Start with money.** A call with strike $K=100$ gives its holder the right to receive the amount by which the share exceeds $100$ at expiry. If the share ends at $115$, it pays $15. If it ends at $93$, it pays nothing. Write this as

$$g(S_T)=(S_T-K)^+=\max(S_T-K,0).$$

The superscript $+$ means “take the positive part,” not “add one.” The same function can be written piecewise:

$$g(S_T)=\begin{cases}S_T-K,&S_T>K,\\0,&S_T\le K.\end{cases}$$

Now add a *continuously monitored lower knockout* at $H=80$. The option is cancelled the first time the share touches $80$ or goes below it. Define the first-hit time

$$\tau_H=\inf\{u\ge0:S_u\le H\}.$$

The alive event at expiry is $\{\tau_H>T\}$. An indicator $\mathbf1_A$ is one if event $A$ happened and zero otherwise. The expiry cashflow is therefore

$$Y_T=(S_T-K)^+\mathbf1_{\{\tau_H>T\}},\qquad X_0=e^{-rT}Y_T.$$

**Compare two journeys:** $100\to105\to115$ never touches $80$, so its expiry cashflow is $15$. The journey $100\to75\to115$ ends at exactly the same $115$ but touched the wall, so its cashflow is $0$. A formula based on $S_T$ alone cannot distinguish these journeys.

**Why is the indicator so useful?** It converts a contractual yes/no rule into arithmetic: multiplying by zero cancels a payment. A fixed rebate of $R=5$ paid *immediately* at first touch adds the separate discounted term $5e^{-r\tau_H}\mathbf1_{\{\tau_H\le T\}}$. If the rebate is payable at expiry, replace that factor by $5e^{-rT}$. These are different contracts.

**Decoder:** $S_u$ is spot at time $u$; $T$ expiry; $K$ strike; $H$ lower wall; $\tau_H$ first hitting time; $r$ continuously compounded deterministic rate; $Y_T$ actual expiry cashflow; $X_0$ its discounted value along one simulated path. The *price* is $\mathbb E^{\mathbb Q}[X_0]$, not $X_0$ itself.

**Check yourself:** With $K=100$, $H=80$ and expiry spot $120$, what happens if the share touched $79$ yesterday? The zero-rebate down-and-out pays **zero**, not $20. A discretely monitored contract might survive if yesterday was not a fixing date; the monitoring convention must be read from the confirmation.

### F.3.2 Continuous compounding, logarithms and the Itô correction

**Ordinary compounding first.** If an amount $A$ grows at constant rate $r$, then $dA/dt=rA$. Divide by $A$ and integrate:

$$\int_{A_0}^{A_T}\frac{dA}{A}=\int_0^Tr\,dt\quad\Longrightarrow\quad\log(A_T/A_0)=rT.$$

Exponentiate both sides: $A_T=A_0e^{rT}$. To find today's value of a certain payment at $T$, reverse the growth: $A_0=A_Te^{-rT}$. At $r=5\%$ and $T=1$, $105$ payable in a year is worth $105e^{-0.05}\approx99.88$ today. The payment date matters.

**Why use logarithms for share prices?** Suppose price multiplies by $1.10$ and then by $0.90$. The combined factor is $1.10(0.90)=0.99$. Logarithms turn multiplication into addition:

$$\log(S_T/S_0)=\log(1.10)+\log(0.90)=\log(0.99).$$

Under risk-neutral geometric Brownian motion with constant $r,q,\sigma$,

$$dS_t=(r-q)S_t\,dt+\sigma S_t\,dW_t.$$

Let $f(S)=\log S$. Ordinary differentiation gives $f'(S)=1/S$ and $f''(S)=-1/S^2$. Itô's lemma (derived in F.2) says

$$df=f'(S)dS+\tfrac12f''(S)(dS)^2.$$

Brownian quadratic variation contributes $(dS)^2=\sigma^2S^2dt$ in Itô shorthand. Substitute *each* term:

$$d\log S=\frac1S[(r-q)Sdt+\sigma S dW]-\frac1{2S^2}[\sigma^2S^2dt].$$

Cancel the $S$ factors:

$$\boxed{d\log S=(r-q-\tfrac12\sigma^2)dt+\sigma dW.}$$

Integrate from zero to $T$:

$$\boxed{\log(S_T/S_0)=(r-q-\tfrac12\sigma^2)T+\sigma W_T,\qquad S_T=S_0e^{(r-q-\sigma^2/2)T+\sigma W_T}.}$$

**The surprising part:** the log-price drift is $r-q-\sigma^2/2$, not $r-q$. The minus half-variance term is the curvature correction from applying a nonlinear logarithm to a random process. It is *not* a fee or an expected loss from trading. Because $W_T\sim N(0,T)$, completing the square gives $\mathbb E[e^{\sigma W_T}]=e^{\sigma^2T/2}$, so $\mathbb E^{\mathbb Q}[S_T]=S_0e^{(r-q)T}$ as required.

**Decoder:** $dW$ is a Brownian increment; $\sigma$ is annualized volatility (year$^{-1/2}$); $r,q,\sigma^2$ are rates (year$^{-1}$). $\log$ is the natural logarithm. This exact solution assumes constant coefficients; it is not the exact solution of an arbitrary local-volatility model.

### F.3.3 Expected payoff: from a weighted average to a killed density

**Start with three possible outcomes.** Suppose a payoff is $0$, $10$, or $30$, with pricing probabilities $0.50$, $0.30$, and $0.20$. Its expected payoff is $0(0.50)+10(0.30)+30(0.20)=9$. With continuously many possible outcomes, replace the sum by an integral:

$$\mathbb E[g(Y)]=\int_{-\infty}^{\infty}g(y)p_Y(y)dy.$$

Here $p_Y(y)dy$ is approximately the probability that $Y$ lies in a tiny interval of width $dy$ near $y$. A density is **not** itself a probability: its height can exceed one, but its total integral must equal one.

For a Markov process started at $x$, the ordinary transition density $p(T,y\mid x)$ includes every journey ending at $y$. With a knockout, we only want paths that never touched the forbidden region. Define the *killed* density by

$$\Pr_x(X_T\in dy,\tau_D>T)=p^A(T,y\mid x)dy.$$

The knockout value, with deterministic discounting and terminal payoff $g$, is

$$\boxed{V_0=e^{-rT}\int_Dg(y)p^A(T,y\mid x)dy.}$$

**Why doesn't the killed density integrate to one?** Some paths have disappeared from the alive population because they hit the barrier. Thus

$$\int_Dp^A(T,y\mid x)dy=\Pr_x(\tau_D>T)\le1.$$

For example, if survival probability is $0.75$, the surviving density integrates to $0.75$, not one. Dividing it by $0.75$ would instead produce the *conditional* terminal density given survival. If using that normalized density, you must multiply its expected payoff by $0.75$ again.

**A concrete calculation:** Suppose surviving terminal outcomes pay $10$ on 20% of all original paths and $30$ on 10%, while 70% of paths are knocked out. The undiscounted knockout expectation is $10(0.20)+30(0.10)=5$. If you normalize the surviving probabilities to $2/3$ and $1/3$, the conditional payoff average is $16.67$, but you must multiply by survival probability $0.30$ to recover $5$.

**Decoder:** $D$ is the alive region; $\tau_D$ is its exit time; $x,y$ are states, not necessarily share prices; $p^A$ is a *subprobability* density; $g$ is the cashflow. If a model requires volatility, rates or coupon-memory states, $x,y$ must include them, or the single-state Markov formula is insufficient.

### F.3.4 Reflection: deriving the absorbing Gaussian kernel

Imagine a random walker starting $x=0.20$ units above a wall at zero. It moves continuously with Brownian volatility $\sigma$ and no drift:

$$X_t=x+\sigma W_t,\qquad x>0.$$

Without a wall, its density at destination $y$ is the Gaussian

$$p(t,y\mid x)=\frac1{\sigma\sqrt{2\pi t}}\exp\left[-\frac{(y-x)^2}{2\sigma^2t}\right].$$

**Why ordinary Gaussian endpoints are not enough:** A path could start at $0.20$, touch zero, and finish at $0.30$. The unrestricted Gaussian counts it. A knockout must exclude it.

**Reflection step by step.** Take a path that first touches zero at some time $\tau<t$, then ends at positive $y$. Keep the path up to $\tau$ unchanged, and reflect its subsequent movements about zero. The reflected path ends at $-y$. This is a one-to-one correspondence for continuous, zero-drift Brownian paths. Because Brownian increments are symmetric, the probability weight of the reflected collection is exactly the Gaussian density for ending at $-y$ from $x$.

By symmetry of Gaussian differences, $p(t,-y\mid x)=p(t,y\mid -x)$. Therefore the density of **forbidden hit-and-recover paths** ending at $y>0$ is $p(t,y\mid -x)$. Subtract it:

$$\boxed{p^A(t,y\mid x)=\frac{e^{-(y-x)^2/(2\sigma^2t)}-e^{-(y+x)^2/(2\sigma^2t)}}{\sigma\sqrt{2\pi t}},\quad x,y>0.}$$

**Three checks.** (1) At the wall $y=0$, both exponentials are equal, so $p^A=0$. (2) As $t\downarrow0$, the kernel concentrates at $y=x$ for interior $x$. (3) For $x,y>0$, $(y+x)^2\ge(y-x)^2$, so the difference is nonnegative.

**With constant drift $\mu$**, the correct image formula becomes

$$\boxed{p^A_\mu(t,y\mid x)=p_\mu(t,y\mid x)-e^{-2\mu x/\sigma^2}p_\mu(t,y\mid -x),}$$

where $p_\mu(t,y\mid z)$ is normal with mean $z+\mu t$ and variance $\sigma^2t$. The exponential factor corrects for the asymmetry introduced by drift. **Do not** use the unweighted image when drift is nonzero, and do not assume this Gaussian formula survives general stochastic volatility, jumps or a moving barrier.

### F.3.5 First hitting, occupation time and consecutive excursions

Three contracts may all mention “below $80” but mean completely different things.

**First hit:** cancel the first time the share touches $80$. Define $\tau_H=\inf\{t\ge0:S_t\le H\}$. A brief touch is sufficient.

**Cumulative occupation:** cancel when total time below $80$ reaches one hour. Define $A_T=\int_0^T\mathbf1_{\{S_u<80\}}du$. Separate visits are added together.

**Consecutive excursion:** cancel only after one uninterrupted hour below $80$. Define $E_t=t-\sup\{u\le t:S_u\ge80\}$ when below $80$, and $E_t=0$ when at or above the level, with the initial-state convention stated. Returning above the level resets this clock.

**Numerical story:** The share stays below $80$ for 40 minutes, recovers, then spends another 35 minutes below. A first-touch barrier cancels during the first spell. A 60-minute cumulative occupation rule cancels 20 minutes into the second spell. A 60-minute consecutive rule does **not** cancel, because neither individual spell lasted an hour.

For the simpler Brownian distance $X_t=x+\sigma W_t$, $x>0$, with zero drift, reflection gives the hitting probability by time $T$:

$$\Pr_x(\tau_0\le T)=2\Phi\left(-\frac{x}{\sigma\sqrt T}\right).$$

**Derive the density of the first-hit time.** Set $z(T)=-x/(\sigma\sqrt T)$. Then $z'(T)=x/(2\sigma T^{3/2})$. Differentiate $2\Phi(z(T))$ using $\Phi'=\varphi$ and the chain rule:

$$f_{\tau_0}(T)=2\varphi(z(T))z'(T)=\boxed{\frac{x}{\sigma\sqrt{2\pi T^3}}e^{-x^2/(2\sigma^2T)}}.$$

**Check the units:** $x/\sigma$ has units $\sqrt{\text{time}}$, and $T^{-3/2}$ makes the density units inverse time. A density at time $T$ is not the probability of hitting at exactly that instant. To obtain probability of hitting between $t_1$ and $t_2$, integrate the density over that interval.

**Occupation is not first hit.** By Fubini/Tonelli under the appropriate integrability assumptions,

$$\mathbb E[A_T]=\int_0^T\Pr(X_u<0)du.$$

The right side has units of *time*, not probability. It cannot be substituted for $\Pr(\tau_0\le T)$. These distinct states lead to distinct pricing PDEs and numerical algorithms.

### F.3.6 Brownian bridges: detecting hidden crossings between observations

Suppose the log-price begins and ends above a lower barrier during one quarter-year interval. Does that prove it never touched the barrier? **No.** It might have fallen below and recovered between the two observations.

Let $x>0$ and $y>0$ be starting and ending *log-distances* above the wall. Under constant-volatility Brownian log-price, conditional on both endpoints, the probability of surviving the wall is the ratio

$$\Pr(\text{survive}\mid x,y)=\frac{p^A(\Delta t,y\mid x)}{p(\Delta t,y\mid x)}.$$

Substitute the reflected Gaussian from F.3.4. The reflected-to-unrestricted density ratio simplifies because

$$(y+x)^2-(y-x)^2=4xy.$$

Thus

$$\boxed{\Pr(\text{survive}\mid x,y)=1-e^{-2xy/(\sigma^2\Delta t)},\quad \Pr(\text{cross}\mid x,y)=e^{-2xy/(\sigma^2\Delta t)}.}$$

**Numerical example:** $x=y=0.05$, $\sigma=0.20$, $\Delta t=0.25$. The exponent is $-2(0.05)(0.05)/(0.04\times0.25)=-0.5$. Therefore crossing probability is $e^{-0.5}\approx0.60653$, or **60.65%**, even though both observed endpoints are above the wall. The conditional survival probability is only **39.35%**.

**How to use this in code:** For each simulated interval, calculate its endpoint distances. If either endpoint is already at or beyond the absorbing wall, the path is knocked out. Otherwise use the bridge crossing probability to account for unobserved touches. Alternatively multiply conditional survival probabilities when calculating a conditional expected payoff, with proper treatment of stochastic factors and interval independence conditional on the simulated skeleton.

**Limit:** The formula is exact for constant-coefficient Brownian log-price dynamics with a flat barrier. It is not an exact correction for SABR, Bates jumps or a curved wall without a separate derivation.

### F.3.7 Itô's lemma, hedging and the backward pricing PDE

Let a state variable satisfy $dX_t=b(t,X_t)dt+a(t,X_t)dW_t$. We want the value $V(t,X_t)$ of a claim depending on this state. A second-order Taylor expansion contains $V_tdt+V_xdX+\tfrac12V_{xx}(dX)^2$. Since $(dW)^2=dt$ in quadratic-variation shorthand, Itô's lemma yields

$$\boxed{dV=\left[V_t+bV_x+\tfrac12a^2V_{xx}\right]dt+aV_xdW.}$$

**Why the curvature term exists:** A Brownian movement is typically proportional to $\sqrt{dt}$, so its square is proportional to $dt$. Ordinary smooth movements have squares of smaller order. Random motion therefore makes curvature affect expected change even over tiny intervals.

**From dynamics to pricing:** Under a risk-neutral measure associated with the money-market numeraire, an appropriately discounted *tradable, self-financing gain process* must be a martingale. For a derivative with no intermediate cashflows, this gives the backward valuation equation

$$\boxed{V_t+bV_x+\tfrac12a^2V_{xx}-rV=0}$$

under the stated one-factor Markov model and short rate $r$. In GBM spot coordinates, $b=(r-q)S$ and $a=\sigma S$, so

$$\boxed{V_t+(r-q)SV_S+\tfrac12\sigma^2S^2V_{SS}-rV=0.}$$

**Why does dividend yield enter?** Holding a share earns its dividend yield; the *ex-dividend* spot drift under the pricing measure is $r-q$. The derivative itself may have different cashflows, so coupons or rebates require jump/payment conditions or source terms.

**Boundary and terminal data:** A zero-rebate down-and-out call has $V(t,H)=0$ on the alive-side boundary and $V(T,S)=(S-K)^+$ for $S>H$. We know the payoff at expiry and solve **backward** to earlier dates. If a rebate is paid at first touch, the boundary becomes its appropriately valued payment, not automatically zero.

**Decoder:** $V_t$ is time sensitivity; $V_S$ is Delta; $V_{SS}$ is Gamma; $b$ drift; $a$ diffusion loading. This equation assumes the selected state is Markov and complete enough to represent the contract.

### F.3.8 Backward operators: the common engine behind trees, quadrature and PDEs

An **operator** is a rule that takes a whole function as input and returns another function. For example, differentiating maps $f(x)=x^2$ into $f'(x)=2x$. A pricing operator maps a future payoff function into today's value function.

Let $D$ be the alive region and $\tau_D$ its first exit time. For a future continuation function $f$, define

$$\boxed{(\mathcal K_{t,u}f)(x)=\mathbb E_{t,x}^{\mathbb Q}\left[e^{-\int_t^u r_vdv}f(X_u)\mathbf1_{\{\tau_D>u\}}\right],\quad u>t.}$$

**Everyday explanation:** Start from today's state $x$. Imagine all possible surviving states at the next date $u$. Look up the continuation value $f$ at each destination, multiply by its probability, add the results, and discount. Paths that hit the barrier contribute zero in this zero-rebate formulation.

For deterministic $r$ and a killed transition density,

$$\boxed{(\mathcal K_{t,u}f)(x)=e^{-r(u-t)}\int_Df(y)p^A(u-t,y\mid x)dy.}$$

A tree approximates the integral with branches. Gaussian-cell quadrature uses probability weights $Q_{ij}$ for each destination cell. Monte Carlo samples paths. A PDE solver approximates the same backward evolution through derivatives. A Fourier or COS method represents the function in a spectral basis. **They differ computationally, not in the underlying contractual expectation.**

**Two-step example:** Suppose at a future date a contract pays $10$ in surviving state A and $0$ in surviving state B. From today's state, surviving transition probabilities are $0.30$ to A and $0.40$ to B, with $0.30$ knockout. At zero interest, the current value is $0.30(10)+0.40(0)+0.30(0)=3$. The probabilities do not sum to one *within the alive states* because the missing mass represents absorption.

**Composition:** With the same Markov model, consistent survival rule and discounting, $\mathcal K_{t,v}=\mathcal K_{t,u}\mathcal K_{u,v}$ for $t<u<v$. This is the semigroup/Chapman–Kolmogorov idea. It explains why backward induction works. At a coupon, exercise or observation date, insert the correct contractual event operator; it need not commute with propagation.

### F.3.9 Laplace, Fourier and the resolvent: making time disappear temporarily

Suppose a barrier-survival function $u(t,x)$ satisfies the heat equation on $x>0$:

$$u_t=D u_{xx},\qquad u(t,0)=0,\qquad u(0,x)=f(x),\quad D>0.$$

**Why is this difficult?** The unknown depends on *both* time and position. A Laplace transform in time turns the time derivative into algebra:

$$\widehat u(s,x)=\int_0^\infty e^{-st}u(t,x)dt.$$

Integrate by parts:

$$\int_0^\infty e^{-st}u_tdt=[e^{-st}u]_0^\infty+s\widehat u=-f(x)+s\widehat u,$$

assuming the boundary term at infinity vanishes. Therefore the PDE becomes

$$\boxed{(s-D\partial_{xx})\widehat u(s,x)=f(x),\qquad\widehat u(s,0)=0.}$$

**Everyday explanation:** We have temporarily traded a problem involving time and position for an ordinary differential equation in position, with a parameter $s$. The barrier remains a zero boundary condition. We still must undo the transform to recover a particular maturity.

For the killed evolution operator $P_t^A$, define its resolvent

$$R_sf(x)=\int_0^\infty e^{-st}(P_t^Af)(x)dt.$$

The resolvent satisfies $(s-\mathcal A^A)R_sf=f$ under appropriate domain and convergence assumptions. In a half-line Brownian problem, its Green kernel involves $k=\sqrt{s/D}$:

$$\boxed{G_s(x,y)=\frac{e^{-k|x-y|}-e^{-k(x+y)}}{2Dk}.}$$

The second term enforces absorption because the two terms cancel at $y=0$. To recover time, use the Bromwich inversion

$$u(t,x)=\frac1{2\pi i}\int_{c-i\infty}^{c+i\infty}e^{st}\widehat u(s,x)ds.$$

**Why complex contours?** The transformed function is evaluated at complex $s=c+i\omega$. The imaginary part represents oscillating frequencies; the real part provides damping. Poles and square-root branch cuts influence how the inversion contour can be deformed. Appendix I derives these ideas from complex numbers and Fourier transforms.

**Distinguish two uses of Fourier:** A spatial FFT accelerates Gaussian convolution; numerical Laplace inversion reconstructs maturity dependence. They are connected by transform mathematics but do not operate on the same variable. The transform parameter $s$ is not automatically the market interest rate $r$.

### F.3.10 Correlation, covariance and multiple barrier paths

Two assets can individually have a high probability of surviving their barriers, yet the probability that **both** survive depends on how their paths move together.

Let $B_1,B_2$ be independent Brownian motions. Construct correlated drivers as

$$dW_1=dB_1,\qquad dW_2=\rho\,dB_1+\sqrt{1-\rho^2}\,dB_2,\quad -1\le\rho\le1.$$

**Verify the variance:** $\mathbb E[(dW_2)^2]=\rho^2dt+(1-\rho^2)dt=dt$; the cross term vanishes because the $B$ drivers are independent. **Verify the covariance:** $\mathbb E[dW_1dW_2]=\rho\mathbb E[(dB_1)^2]=\rho dt$. Therefore $d\langle W_1,W_2\rangle=\rho dt$.

**A probability example:** Suppose each asset has a 70% chance of surviving its own barrier. If their *whole path events* are independent, both survive with probability $0.70^2=0.49$. If the assets follow identical paths with identical barriers, both survive with probability $0.70$. From the two marginal survival probabilities alone, the joint survival lies between $\max(0,0.70+0.70-1)=0.40$ and $\min(0.70,0.70)=0.70$. This is why multiplying marginal survival probabilities without proving independence can be badly wrong.

**How correlation enters the PDE:** For two diffusion states $dS_i=b_i dt+a_i dW_i$, Itô's formula for $V(t,S_1,S_2)$ includes

$$\boxed{V_t+b_1V_{S_1}+b_2V_{S_2}+\tfrac12a_1^2V_{S_1S_1}+\tfrac12a_2^2V_{S_2S_2}+\rho a_1a_2V_{S_1S_2}-rV=0.}$$

The mixed derivative comes from $dS_1dS_2=\rho a_1a_2dt$. For three or more assets, a valid correlation matrix must be symmetric, have ones on the diagonal, and be positive semidefinite: $z^\top\mathbf Rz\ge0$ for every real vector $z$. A matrix violating this cannot describe a consistent Gaussian covariance structure.

**Barrier implication:** A worst-of knock-out or knock-in depends on a joint stopping event, not merely terminal correlation. Simulating correlated endpoints without accounting for intrastep barrier crossings can still bias prices. Multi-asset bridge methods require model-consistent joint crossing treatment.

### F.3.11 Ten questions that connect the building blocks

1. **What does a knockout indicator do?** It sets a payment to zero when the contractual hit event occurs.
2. **Why does the log-price drift contain $-\sigma^2/2$?** Itô curvature correction; check by recovering $\mathbb E[S_T]$.
3. **Why can a killed density integrate to less than one?** The missing mass represents absorbed paths.
4. **Why subtract a Gaussian image?** To remove hit-and-recover paths and enforce the absorbing boundary.
5. **Are first-hit probability and expected occupation time the same?** No: one is dimensionless; the other has time units.
6. **Can two above-barrier endpoints hide a crossing?** Yes; the bridge formula quantifies the conditional chance.
7. **Why does the PDE contain Gamma?** Brownian quadratic variation makes curvature contribute at order $dt$.
8. **What does a backward operator do?** It averages future continuation values over surviving states and discounts them.
9. **Why transform a barrier PDE?** To replace the time derivative by algebra, solve a boundary problem, and invert.
10. **When may two survival probabilities be multiplied?** When the relevant *path survival events* are independent, not merely when terminal correlations are small.

**Further reading:** Chapters 3–8 for reflection, first passage and bridges; Chapters 11, 16 and 22 for killed quadrature and numerical propagation; Chapter 23 and Appendix I for Fourier/Laplace/contours; Chapters 14–15 for stochastic volatility and correlation barriers. For each method, preserve the same payoff, monitoring rule, pricing measure and payment dates before comparing results.


## F.4 A dedicated backward-propagation tutorial: from expiry to today

The main text uses backward induction in Chapters 10–11, 19–20, 22 and Appendix E, but this is where we assemble the method in one place. Imagine a board game: you know the prize at the last square. Work backwards to decide the value of standing on each earlier square.

### F.4.1 One-step binomial example, calculated by hand

Let $S_0=100$, one-step up multiplier $u=1.1$, down multiplier $d=0.9$, strike $K=100$, and a one-period risk-free growth factor $R_f=1.02$. The risk-neutral up probability is found by making expected stock growth match the forward:

$$p=\frac{R_f-d}{u-d}=\frac{1.02-0.9}{1.1-0.9}=0.6.$$

The terminal call pays $10$ in the up state and $0$ in the down state. Backward propagation gives

$$V_0=\frac{p(10)+(1-p)(0)}{1.02}=\frac6{1.02}\approx5.88235.$$

**Why each step is legal:** first calculate the two terminal payoffs, then average them using the no-arbitrage probabilities, then discount by the risk-free growth factor. **What changes for a barrier?** If the down branch touches a down-and-out barrier, set its continuation value to zero; but if a branch starts and ends above the wall, continuous monitoring may still require a Brownian-bridge survival factor. A binomial tree is not automatically an exact diffusion.

### F.4.2 Three dates and the recursion

For dates $t_0<t_1<\cdots<t_N=T$, write $V_N(x)=g(x)$ and recurse

$$V_n(x)=\int_D e^{-r\Delta t_n}p^A_n(y\mid x)V_{n+1}(y)dy.$$

**Lay explanation:** each earlier value is a weighted average of all the later values that can be reached without knocking out. **Decoder:** $n$ labels the time step, $D$ the alive states, $p^A_n$ the killed transition density for that interval. If there is an at-hit rebate, add its correctly discounted first-hit contribution for the step. If the rate is stochastic, the discounting must be included in the full-state transition/expectation.

### F.4.3 Matrix version, and why rows sum to less than one

Partition the alive region into cells and let $Q^{(n)}_{ij}$ be the probability of starting in cell/state $i$, surviving the interval, and entering cell $j$. Then

$$\mathbf V_n=e^{-r\Delta t_n}Q^{(n)}\mathbf V_{n+1}.$$

**Decoder:** bold $\mathbf V$ is a column of prices at grid states; matrix multiplication performs all the weighted averages simultaneously. The sum $\sum_jQ^{(n)}_{ij}\le1$ because missing mass corresponds to knockout **or** artificial grid truncation; an adequate domain and correct kernel are needed to interpret it purely as knockout. **Sanity check:** a row sum above one is a numerical or modeling error for a nonnegative killed transition matrix.

### F.4.4 Add Bermudan exercise or autocall events in the right order

For a holder's Bermudan option at an exercise date, $V_n(x)=\max\{E_n(x),C_n(x)\}$ inside the alive region, where $C_n$ is discounted continuation and $E_n$ immediate exercise. For an issuer-callable note, the relevant min/max depends on who controls exercise and what they pay. An autocallable's automatic redemption is **not** an optimization: it is a contractual event rule. In every case, decide whether barrier monitoring, coupon accrual, redemption and exercise occur before or after the fixing, and follow the confirmation.

### F.4.5 PDE interpretation: backward in time, not backward in probability

The backward PDE is solved from terminal condition $V(T,x)=g(x)$ toward $t=0$. The forward Fokker–Planck equation instead propagates probability density from a known starting state toward later dates. These are adjoint viewpoints. In a simple constant-rate model,

$$\frac{d}{dt}\int_D p(t,x)V(t,x)dx$$

can be studied by integration by parts; when forward and backward equations match and boundary flux terms are correctly handled, the expected discounted value is consistent. **Important:** the two PDEs run in opposite time directions, but they describe the same stochastic process. The 'backward' equation does not imply that market prices literally move backward in time.

### F.4.6 A five-minute numerical checklist

1. Write the terminal payoff in the correct currency.
2. Specify the alive region and whether touch means $<$ or $\le$.
3. Compute or approximate the surviving transition probabilities.
4. Discount and average the continuation values.
5. Apply exercise, coupon, autocall or reset rules in their contractual order.
6. Check boundary value, nonnegativity and vanilla/knockout bounds where applicable.
7. Refine spatial grid, time grid and distant boundaries separately.

## F.5 Other formula families worth keeping at hand

| Family | Core identity | Meaning / qualification |
|---|---|---|
| Black–Scholes call | $C=S_0e^{-qT}\Phi(d_1)-Ke^{-rT}\Phi(d_2)$ | $d_1=[\ln(S_0/K)+(r-q+\sigma^2/2)T]/(\sigma\sqrt T)$, $d_2=d_1-\sigma\sqrt T$; constant parameters |
| Put–call parity | $C-P=S_0e^{-qT}-Ke^{-rT}$ | Matching European exercise, dates and settlement |
| Knock-in/out parity | $V_{KI}+V_{KO}=V_{vanilla}$ | Same terminal payoff, monitoring and zero rebate; pathwise partition |
| Brownian first-hit transform | $\mathbb E_x[e^{-s\tau_0};\tau_0<\infty]=e^{-x(\mu+\sqrt{\mu^2+2\sigma^2s})/\sigma^2}$ | Constant drift and volatility, lower wall at zero |
| Heat generator | $\mathcal A f=bf_x+\tfrac12a^2f_{xx}$ | State-dependent drift/diffusion |
| Gaussian bond identity | $\mathbb E[e^{-I}]=e^{-\mathbb E I+\operatorname{Var}(I)/2}$ | Only when integrated rate $I$ is Gaussian |
| OU variance | $\sigma^2(1-e^{-2at})/(2a)$ | Constant $a,\sigma$; use $\sigma^2t$ at $a=0$ |
| HJM drift | $\alpha(t,T)=\sum_i\sigma_i(t,T)\int_t^T\sigma_i(t,u)du$ | Independent Brownian factors under money-market measure; add correlations otherwise |
| SLV leverage | $L^2(t,s)\mathbb E[v_t\mid S_t=s]=\sigma_{loc}^2(t,s)$ | Markovian-projection conditions and stable conditional expectation required |
| Fourier convolution | $\mathcal F[f*g]=\mathcal F[f]\mathcal F[g]$ | Translation-invariant convolution, not automatic barrier absorption |
| Fourth-order first derivative | $f'(x)\approx[f(x-2h)-8f(x-h)+8f(x+h)-f(x+2h)]/(12h)$ | Smooth function and controlled solver noise; do not cross a knockout kink |

## F.6 Exercises with complete solutions

**Exercise F1 (payoff):** A down-and-out call has $K=100$, $H=80$. Its path goes $100\to75\to120$. What is the undiscounted payoff? **Solution:** $20$ for a vanilla call, but zero for the down-and-out because $75<80$ triggered knockout. The final $120$ cannot revive it.

**Exercise F2 (risk-neutral probability):** In a one-step tree $u=1.2,d=0.9,R_f=1.05$, find $p$. **Solution:** $(1.05-0.9)/(1.2-0.9)=0.5$. If $p$ were outside $[0,1]$, the chosen tree parameters would violate the simple one-period no-arbitrage condition.

**Exercise F3 (Gaussian standardization):** A driftless Brownian log-distance is $x=0.1$ with $\sigma=0.2,T=1$. What is the chance of hitting zero by expiry? **Solution:** $2\Phi(-0.5)\approx0.617075$. The terminal chance of finishing below zero is only $\Phi(-0.5)\approx0.308538$; reflection supplies the hit-and-recover paths.

**Exercise F4 (units):** Why is $\int_0^T\Pr(S_t<H)dt$ not a first-hit probability? **Solution:** it integrates a dimensionless number against years, so the result has units of years. It is expected occupation time, not a dimensionless event probability.

**Exercise F5 (matrix):** A killed transition row is $(0.3,0.5)$. What is the knockout probability over that step? **Solution:** $1-0.3-0.5=0.2$. If future values are $(10,4)$ and discount factor is $0.98$, today's continuation is $0.98(0.3\cdot10+0.5\cdot4)=4.90$.

**Exercise F6 (backward versus forward):** Which direction does the density equation run, and which direction does the value equation run? **Solution:** density starts at today's known state and runs forward; valuation starts with known expiry payoff and runs backward. They use consistent transition dynamics.

**Exercise F7 (Greek):** Why may central finite differences fail at a barrier? **Solution:** a symmetric spot bump can cross from alive to knocked-out states, violating the smoothness assumptions behind the Taylor expansion. Use an alive-side derivative with careful convergence analysis.

**Exercise F8 (two assets):** Two independent survival events each have probability $0.8$. Find joint survival; repeat if paths are identical. **Solution:** $0.64$ if independent, $0.8$ if identical. Marginal probabilities alone do not specify the joint law.

## F.7 The three-question test for every equation

1. **What is the random object and which measure is being used?** Spot, rate, variance, or the whole path? Money-market, forward, annuity or real-world measure?
2. **What is the contract event?** Terminal payoff, first touch, discrete fixing, occupation clock, or early exercise? What is the payment date and currency?
3. **What has actually been proved?** Exact theorem under named assumptions, asymptotic approximation, numerical discretization, calibration target, or empirical observation?

If you cannot answer those questions, don't trust the prettiest formula on the page. Especially if I wrote it. 😁

# Appendix G. A–Z Dictionary of Options, Stochastic Mathematics, and Numerical Methods

> This is a *learning* dictionary, not a competition to use the most intimidating vocabulary. Every entry answers: what is it, why do we care, and what mistake should we avoid? Where a term has several meanings, the model-specific meaning takes precedence.

## G.1 A–Z concepts

**Absorbing boundary.** A boundary where a path stops contributing to a surviving contract once it is first reached. A zero-rebate down-and-out call has $V(t,H)=0$. It does **not** mean the underlying price physically stops moving. *See Ch. 3, 13.*

**American option.** An option exercisable at any eligible time before expiry. Unlike a European option, its value includes the decision to exercise early. An American barrier option combines an exercise problem with a hitting problem. *See Ch. 10, App. E.*

**Arbitrage.** A trading arrangement that yields a riskless gain without a net initial cost under the relevant idealized assumptions. Risk-neutral probabilities are chosen to prevent simple arbitrage, not because they predict actual frequencies. *See Ch. 2, 10.*

**At-hit rebate / at-expiry rebate.** A payment made when the wall is first touched versus a payment at the fixed expiry if it was touched. The two differ because their discounting dates differ. *See Ch. 6.*

**Backward induction / backward propagation.** Start from known terminal payoffs and calculate earlier continuation values by discounting and averaging over next states. This is the computational core of trees, dynamic programming and killed-cell quadrature. *See App. F.4.*

**Backward Kolmogorov equation.** The PDE governing expected future payoffs as a function of the *starting* state. With discounting it becomes the Feynman–Kac pricing PDE. *See Ch. 13, 19.*

**Barrier monitoring.** The contractual rule defining when a level is checked: continuously, at discrete fixings, during a window or on specified events. Continuous and daily fixing contracts are not the same instrument. *See Ch. 1, 13.3.*

**Bates model.** Heston stochastic variance plus price jumps. Jump overshoots may trigger knockout without landing exactly at the wall. *See Ch. 14 advanced sections.*

**Bermudan option.** Exercisable at a finite set of dates. At each exercise date, compare continuation with exercise value, taking account of who holds the right. *See Ch. 10, App. E.*

**Black–Scholes / Black model.** A constant-volatility lognormal benchmark. Black is commonly expressed on forwards; Black–Scholes on spot with carry. They are essential checks, not universal descriptions of markets. *See Ch. 2–4.*

**Bromwich inversion.** Recover a time function from its Laplace transform by integrating along a vertical contour in the complex plane. Numerical inversion needs convergence and contour control. *See Ch. 23.*

**Brownian bridge.** Brownian motion conditioned on its endpoints. Even when both endpoints lie above a barrier, the unseen path may have crossed it. *See Ch. 8–9.*

**Brownian motion.** A continuous random process with independent normally distributed increments, mean zero and variance equal to elapsed time. It is not a smooth differentiable curve. *See Ch. 2.*

**Call / put.** A call pays $(S_T-K)^+$; a put pays $(K-S_T)^+$. Adding a barrier modifies whether that payoff survives. *See Ch. 1.*

**Characteristic function.** $\varphi(u)=\mathbb E[e^{iuX}]$, a Fourier representation of a distribution. It describes terminal outcomes, but by itself does not usually describe the running maximum. *See Ch. 23, Heston.*

**Cheyette model.** A finite-dimensional Markovian realization of a suitable separable HJM forward-rate volatility structure. Its state variables and bond reconstruction depend on the normalization. *See Ch. 25.*

**Conditional expectation.** The average of a random outcome given known information. Bridge survival is conditional on both endpoints. The tower property says that averaging conditional averages recovers the unconditional average. *See Ch. 8–9.*

**Continuity correction.** An asymptotic adjustment to a continuously monitored barrier to approximate a discretely monitored one. It is not exact in all regimes and should not be applied twice. *See Ch. 13.3.*

**Correlation / covariance.** Covariance measures co-movement in units; correlation standardizes it to $[-1,1]$. For multiple factors, the entire correlation matrix must be positive semidefinite. *See Ch. 14–15.*

**Coupon memory.** A structured-note state variable recording missed coupons that may later be paid if conditions are met. It makes the payoff path-dependent. *See App. E.*

**Cumulative Parisian barrier.** Triggered when total time on the wrong side of a wall exceeds a grace period, even if the time comes from separate excursions. *See Ch. 7.*

**Delta.** $\partial V/\partial S$, the local slope of option value with respect to spot. Near a knockout wall, the alive-side derivative can differ from the dead-side derivative. *See Ch. 4.5.*

**Density.** Probability per unit of the variable, not probability itself. A density integrates over a region to produce a probability. *See Ch. 3.*

**Discount factor.** Multiplier converting future money to present value. With deterministic rates it is $e^{-rT}$; with stochastic rates it is $e^{-\int_0^T r_sds}$. *See Ch. 12.*

**Double barrier.** Two walls enclosing an alive corridor. Repeated reflection produces an image series; eigenfunctions produce an alternative spectral representation. *See Ch. 5.*

**Dupire local volatility.** A state-and-time-dependent diffusion coefficient inferred, under assumptions, from an arbitrage-free vanilla call surface. It matches marginal vanilla prices, not all path-dependent prices across models. *See Ch. 13.*

**Eigenfunction / eigenvalue.** A function whose shape is preserved by an operator, multiplied by a scalar. In a double-barrier corridor, sine eigenfunctions vanish at both walls and their time coefficients decay. *See Ch. 5.*

**European option.** Exercised at a fixed expiry. This does *not* imply that its barrier is observed only at expiry. *See Ch. 1.*

**Excursion / consecutive Parisian barrier.** An excursion is one uninterrupted spell on a specified side of a level. A consecutive Parisian clock resets when the process returns; it does not add separate spells. *See Ch. 7.*

**Expected value.** Probability-weighted average. A risk-neutral price is an appropriately discounted expected payoff, under the correct pricing measure and market assumptions. *See Ch. 1–2.*

**Feller condition.** In the CIR/Heston square-root variance model, $2\kappa\theta\ge\xi^2$ is the familiar sufficient condition making zero variance unattainable from positive initial variance. Failure requires careful boundary treatment. *See Heston section.*

**Feynman–Kac theorem.** Relates a discounted stochastic expectation to a PDE with terminal and boundary conditions, under suitable regularity and integrability. It does not make an approximate numerical PDE exact. *See Ch. 19, 22.*

**First-passage time.** The earliest time a process touches or crosses a boundary. It is different from the time spent below the boundary. *See Ch. 6.*

**Flux.** The probability current leaving an alive region. The boundary outflow equals the first-hit time density in a suitable diffusion setting. *See Ch. 6.1.*

**Forward price.** A price for future delivery. Under its appropriate forward measure, a tradable forward can have zero drift in the relevant normalized model. Do not confuse a forward with a spot quote. *See Ch. 14, 24.*

**Forward propagation / Fokker–Planck.** Evolves the probability density from initial data to later times. It is adjoint to backward value propagation under matching assumptions and boundaries. *See Ch. 6.1, 13.1.*

**Fourier transform / FFT.** Fourier transforms express functions in oscillating frequencies; FFT is an efficient discrete algorithm. Speed does not remove grid, truncation or monitoring error. *See Ch. 23.*

**Gamma.** $\partial^2 V/\partial S^2$, the curvature of price in spot. Near a barrier, finite-difference estimates can become unstable if bumps cross the wall. *See Ch. 4.5, 26.4.*

**Gaussian / normal distribution.** Bell-shaped distribution determined by mean and variance. Standardization converts $X\sim N(m,s^2)$ into $(X-m)/s\sim N(0,1)$. *See Ch. 3–4.*

**Generator.** The infinitesimal operator $\mathcal Af=bf_x+\tfrac12a^2f_{xx}$ for a one-dimensional diffusion. It encodes local drift and random curvature. *See Ch. 22.*

**Green function.** The response of a linear differential operator to a point source, with the same boundary conditions as the problem. Integrating it against a payoff reconstructs the solution. *See Ch. 22–23.*

**Greeks.** Derivatives of option value with respect to risk factors or parameters: Delta, Gamma, Vega, Vanna, Volga, Theta and Rho. Their units and held-fixed variables matter. *See Ch. 4.5, 26.4.*

**Heston model.** Stochastic variance that mean-reverts as a square-root diffusion and is correlated with spot shocks. Its vanilla characteristic function is not an automatic continuously monitored barrier pricer. *See Ch. 14 advanced sections.*

**HJM.** Heath–Jarrow–Morton modeling of the full instantaneous forward-rate curve. No-arbitrage links forward drift to volatility. *See Ch. 25.*

**Hull–White.** Gaussian mean-reverting short-rate model with a deterministic drift function used to fit the initial yield curve. Rates can be negative; discounting is stochastic. *See Ch. 12, 19.*

**Implied volatility.** The volatility input that makes a chosen benchmark formula reproduce a quoted option price. It is a quotation representation, not necessarily realized future volatility. *See Ch. 13–14.*

**Indicator.** $\mathbf1_A$ equals one if $A$ occurs and zero otherwise. A barrier payoff often multiplies a vanilla payoff by a survival indicator. *See Ch. 1.*

**Integration by parts.** $\int u\,dv=uv-\int v\,du$. It turns the Laplace transform of a derivative into $s\widehat f(s)-f(0)$. *See Ch. 23.*

**Itô correction / quadratic variation.** Because Brownian increments have squared size of order $dt$, a second-derivative term survives in stochastic calculus. This produces the $-\sigma^2/2$ log-price correction. *See Ch. 2.*

**Jump diffusion.** A model with continuous shocks and sudden discontinuous changes. For barrier contracts, a jump crossing the wall triggers the contract even if it does not land on the wall. *See Bates section.*

**Killed kernel / killed semigroup.** A transition law that counts only paths remaining inside the alive domain. Its total probability mass is at most one. *See Ch. 3, 11, 22.*

**Knock-in / knock-out.** Knock-in activates upon a qualifying hit; knock-out terminates upon a qualifying hit. Matching zero-rebate versions partition the vanilla payoff path by path. *See Ch. 4.*

**Laplace transform.** An integral $\widehat f(s)=\int_0^\infty e^{-st}f(t)dt$ that turns time evolution into algebra or a spatial boundary problem. Its parameter $s$ need not be an interest rate. *See Ch. 23.*

**Leisen–Reimer lattice.** A binomial construction designed to improve vanilla convergence by matching binomial tails. Its vanilla convergence properties do not automatically extend to barriers. *See Ch. 10.*

**Leverage function (SLV).** A spot-time function multiplying a stochastic volatility driver to match local variance conditional on spot. Its calibration is a fixed-point problem. *See Ch. 14.5.*

**Lévy process.** A process with stationary independent increments, potentially including jumps. Wiener–Hopf factorization exploits this structure. *See Ch. 23.*

**LGM / LGM2F.** Linear Gaussian interest-rate models, with one or two Gaussian factors under specified numeraire/state conventions. Different formulations should not be conflated without a map. *See Ch. 25.*

**Local time.** A measure of how intensively a continuous process visits a level, defined through occupation-density limits. It is not simply ordinary clock time spent exactly at that level. *See Parisian/excursion discussion.*

**Markov property.** Given the present sufficient state, the conditional future does not require the earlier history. A path-dependent contract can often be made Markov by adding memory variables. *See Ch. 11, App. E.*

**Martingale.** A process whose conditional future expectation equals its current value under a specified measure. Discounted tradable prices are martingales under suitable no-arbitrage assumptions and numeraire. *See Ch. 2, 12.*

**Measure / numeraire.** A numeraire is the reference asset used to express prices; changing it changes the associated pricing probabilities and drifts. Never change discounting without changing measure consistently. *See Ch. 12, 15.*

**Monte Carlo.** Numerical averaging over simulated paths. Sampling error decreases with path count, but time discretization and model bias are separate. *See Ch. 9, 17, 20.*

**Moving barrier.** A time-dependent wall $H(t)$. A coordinate change may flatten the wall while making the drift time-dependent. Flat-wall reflection is then not generally valid. *See Ch. 7.*

**No-arbitrage probability.** A probability chosen so discounted prices are consistent with a specified market model. It is not a subjective probability of a market rise. *See Ch. 10.*

**Normal CDF / density.** $\Phi(z)=\Pr(Z\le z)$ for $Z\sim N(0,1)$; $\varphi(z)=e^{-z^2/2}/\sqrt{2\pi}$. A density is a height, a CDF is accumulated probability. *See Ch. 4.*

**Occupation time.** The integral of an indicator over time, such as $\int_0^T\mathbf1_{\{S_t<H\}}dt$. Its units are time. *See Ch. 6–7.*

**Optimal stopping.** Choosing an exercise time to maximize or minimize value under contractual rights. This differs from an automatic autocall trigger. *See App. E.*

**OU process.** Ornstein–Uhlenbeck mean-reverting Gaussian process $dX=-aXdt+\sigma dW$. Its variance is $\sigma^2(1-e^{-2at})/(2a)$ for $a>0$. *See Ch. 12, 25.*

**Parisian option.** A barrier option triggered by time spent beyond a level, either cumulative or consecutive depending on contract. *See Ch. 7.*

**Partial differential equation (PDE).** An equation involving derivatives in time and state variables. Pricing PDEs combine dynamics, discounting, terminal payoff and barrier boundary conditions. *See Ch. 13, 19–20.*

**Payoff / premium.** Payoff is the cashflow defined by the contract; premium is the amount paid for the claim. An undiscounted expected payoff is not necessarily a premium. *See Ch. 1.*

**Probability flux.** Rate at which probability mass crosses a boundary, used to recover first-passage densities. *See Ch. 6.1.*

**Quadrature.** Deterministic numerical integration using selected nodes and weights. It is effective only if the integrand represents the correct surviving law. *See Ch. 22.*

**Quanto.** A contract whose payout currency or fixed conversion convention differs from the underlying's native denomination. Drift adjustments and payoff conversion depend on the precise contract. *See Ch. 15.2.*

**Rao–Blackwellization.** Replacing a noisy random payoff by its conditional expectation to reduce variance, when the conditional expectation is correctly computed. Brownian-bridge survival weighting is a barrier example. *See Ch. 9.*

**Rebate.** Payment associated with a barrier event. Its amount, currency and payment time are part of the contract. *See Ch. 6.*

**Reflection principle.** Brownian path symmetry that maps hit-and-recover paths to reflected endpoints. It explains the subtraction of an image Gaussian. *See Ch. 3.*

**Resolvent.** Time-Laplace transform of a semigroup, formally $(s-\mathcal A)^{-1}$ under appropriate operator conditions. *See Ch. 22–23.*

**Risk-neutral measure.** Probability law used to price discounted cashflows consistently with the numeraire. It is not the investor's actual beliefs. *See Ch. 2, 12.*

**Rough volatility.** Volatility dynamics with irregular time behavior and memory, often represented by Volterra kernels. The variance process alone may not be finite-dimensional Markov. *See Heston/rough section.*

**SABR.** Stochastic Alpha Beta Rho model, with a forward and a stochastic volatility factor. Its vanilla implied-volatility approximation does not solve barrier first passage. *See Ch. 14.*

**Semigroup.** A family of operators satisfying $P_{s+t}=P_sP_t$ under time-homogeneous Markov dynamics. Killed semigroups carry only surviving paths. *See Ch. 11, 22.*

**Skew / smile.** Dependence of implied volatility on strike. Different models can match vanilla smiles yet disagree on barrier paths. *See Ch. 13–14.*

**SLV / LSV.** Stochastic local volatility: a stochastic volatility driver combined with a spot-time leverage function. The calibration target is vanilla marginals, not necessarily barrier prices. *See Ch. 14.5.*

**Spectral expansion.** Express a solution in eigenfunctions, such as sine waves that vanish at double barriers. *See Ch. 5.*

**Static replication.** Constructing a payoff from traded instruments with limited rebalancing under specific assumptions. Simple barrier replication identities can fail under skew, jumps or carry. *See Ch. 4.5.*

**Stopping time.** A random time whose occurrence can be determined from information available up to that time, such as first barrier touch. *See Ch. 6.*

**Straddle / risk reversal / butterfly.** Vanilla option combinations commonly used to describe volatility level, skew and curvature. Exact market quoting conventions matter. *See Ch. 13.2.*

**Structured note.** A bond-like instrument with embedded derivative cashflows, often coupons, early redemption and contingent principal risk. The term sheet overrides generic product labels. *See App. E.*

**Survival probability.** Probability a path has not touched its knockout boundary by a specified time. It is not the same as probability of ending above the boundary. *See Ch. 3, 6.*

**TARF.** Target redemption forward: a sequence of contingent FX/commodity settlements with a cumulative target and termination rules. The target and leverage conventions must be explicitly specified. *See App. E.*

**Taylor expansion.** Approximation using derivatives, $f(x+h)=f(x)+hf'(x)+\tfrac12h^2f''(x)+\cdots$. It underlies Itô calculus and finite-difference error analysis. *See Ch. 2, 26.*

**Theta / time decay.** Sensitivity to the passage of calendar time, with sign convention stated. Do not confuse $\partial_tV$ with derivative with respect to time-to-maturity $\tau=T-t$. *See Ch. 26.*

**Time change.** Replacing calendar time by a variance or quadratic-variation clock. It can simplify Gaussian diffusions but often bends the barrier. *See Ch. 12, 14.*

**Transition matrix.** A matrix of probabilities between discrete states. A killed transition matrix has row sums no greater than one because probability leaks through the barrier. *See Ch. 11.*

**Unrestricted kernel.** Transition density ignoring any earlier barrier hits. Use it for vanilla payoffs; do not use it unchanged for continuously monitored knockouts. *See Ch. 3.*

**Vanna / Volga.** Vanna is the mixed spot-volatility derivative; Volga is the second volatility derivative. Both can be large and unstable near barrier events. *See Ch. 4.5, 26.*

**Variance reduction.** Methods that reduce Monte Carlo sampling uncertainty, such as antithetics, control variates and conditional expectations. They do not automatically remove discretization bias. *See Ch. 9.*

**Vega.** Sensitivity of option price to volatility. Always state whether it is per unit volatility or per one percentage point. *See Ch. 4.5.*

**Volterra equation.** An integral equation whose upper integration limit is the current time. It appears in moving-boundary first-passage problems and rough-volatility dynamics. *See Ch. 7, 22.*

**Wiener–Hopf factorization.** Factorization for extrema of suitable Lévy processes, often at independent exponential stopping times. Fixed-maturity prices require a further time inversion. *See Ch. 23.*

**Worst-of basket.** A payoff or barrier linked to the lowest normalized performance among several assets. Correlation and full path dependence matter. *See Ch. 15, App. E.*

**XVA.** Valuation adjustments for credit, funding, collateral and related costs. They are not included automatically in a clean mathematical barrier value. *See risk discussion.*

**Yield curve.** Interest rates or discount factors indexed by maturity. The initial curve and the option volatility surface are different calibration targets. *See Ch. 12, 25.*

**Zero-coupon bond.** A security paying one unit at one maturity. Its price is $P(t,T)$; at maturity $P(T,T)=1$. *See Ch. 12.*

## G.2 Confusable pairs: a quick diagnostic

| Easily confused | Correct distinction |
|---|---|
| Terminal below-barrier probability vs hitting probability | Hit-and-recover paths contribute only to the latter |
| First-passage probability vs occupation time | Probability is dimensionless; occupation time has time units |
| Risk-neutral vs real-world probabilities | Pricing consistency versus empirical forecasts |
| European exercise vs continuous monitoring | Exercise date and barrier observation schedule are independent choices |
| Forward vs backward PDE | Density evolves forward; continuation value evolves backward |
| Exact killed kernel vs endpoint mask | Only the killed kernel includes intrastep absorption exactly under its model |
| Vanilla smile fit vs barrier fit | Terminal marginals do not determine joint path laws |
| At-hit vs at-expiry rebate | Discounting and payment conventions differ |
| Numerical convergence vs agreement | Two biased algorithms can agree; benchmark and error budgets are needed |
| Auto-call vs Bermudan exercise | Automatic event rule versus discretionary optimal stopping |
| Variance vs volatility | Variance is the square of volatility; units differ |
| Price vs Greek | A smooth-looking price can hide unstable numerical derivatives |

## G.3 How to use this dictionary without drowning in it

Read the first four chapters, then return here whenever an unfamiliar word appears. Explain the term aloud without symbols. Next write its defining formula, identify the units, and locate one example in the book. Only then move on. The aim is not to become fluent in intimidating jargon. The aim is to spot when a beautiful equation is answering the wrong question.

# Appendix H. Guided Reading, Source Map, Exercises, and Independent Study Programme

> A library should tell a young reader **what to read next and why**, not merely drop thirty citations like confetti. This appendix provides a route from A-level mathematics to research papers, with reading questions, primary-source attribution, and explicit limits on what each source proves. Publisher/DOI details below are identified where checked; the entire book's historical reference list has not undergone exhaustive claim-by-claim verification.

## H.1 A twelve-stage self-study journey

| Stage | What to master | Main guide chapters | Evidence you understand it |
|---|---|---|---|
| 1. Payoffs | Calls, puts, barriers, cashflow timing, units | 1, App. E, F.3.1 | Draw five price paths with identical terminal price but different barrier outcomes |
| 2. Probability | Density, CDF, conditional expectation, normal distribution | 3–4, App. F–G | Calculate $\Phi$-based probabilities and explain why a density can exceed one |
| 3. Calculus | Product/chain rule, Taylor series, Gaussian integration | 2, 4, App. F | Derive the log-price Itô correction from derivatives |
| 4. Stochastic foundations | Brownian motion, stopping time, first passage | 3, 6 | Explain why the terminal distribution misses hit-and-recover paths |
| 5. First barrier price | Reflection, image density, payoff integration | 3–4 | Reproduce a down-and-out call integral and boundary check |
| 6. Conditional paths | Brownian bridges and Monte Carlo | 8–9 | Derive the conditional crossing probability from a density ratio |
| 7. Backward propagation | Trees, killed matrices, PDE terminal/boundary data | 10–11, F.4 | Compute a three-date option by hand, including knockout |
| 8. Numerical error | Quadrature, grids, convergence, Greeks | 17, 22, 26 | Explain sampling error versus discretization bias |
| 9. Smile models | Dupire, SABR, SLV, Heston | 13–14, 20 | Explain why two models matching vanillas can disagree on barriers |
| 10. Rates | Discount bonds, Hull–White, LGM, HJM/Cheyette | 12, 19, 24–25 | Explain stochastic discounting and a numeraire change |
| 11. Advanced transforms | Laplace, residues, Wiener–Hopf, FFT | 23 | Solve a simple inverse Laplace transform and state its assumptions |
| 12. Structured products | Autocalls, Parisian clocks, KIKO, TARF, validation | 7, 15, App. E | Replay a path through a state machine and reconcile every cashflow |

**Study rule:** Spend as long as necessary on stages 1–7. A learner who truly understands the backward recursion and reflection argument has the core of this book. The exotic models can wait. Markets are not going anywhere, regrettably.

## H.2 Reading tiers: what each reference is actually good for

### Tier 1: approachable mathematical and finance foundations

1. **John C. Hull, *Options, Futures, and Other Derivatives*** (choose a recent library edition). Start with option payoffs, arbitrage, binomial trees and Black–Scholes. **Question:** Why is the tree probability chosen from the risk-free growth factor rather than from a bullish forecast? *Status:* standard textbook recommendation; edition-specific pagination not verified.
2. **Sheldon Ross, *A First Course in Probability*** (library edition). Focus on conditional probability, random variables, expectations, normal distributions and conditioning. **Question:** Why can two paths with the same endpoint have different maximum values? *Status:* textbook recommendation; edition not specified.
3. **Steven Shreve, *Stochastic Calculus for Finance I: The Binomial Asset Pricing Model***. Start with backward induction and risk-neutral pricing before continuous time. **Question:** How does a payoff at the last tree layer determine the earlier value? *Status:* bibliographic title established; edition/pagination not checked here.
4. **Steven Shreve, *Stochastic Calculus for Finance II: Continuous-Time Models***. Use after Brownian and calculus prerequisites. **Question:** Where does the extra second derivative in Itô's formula come from? *Status:* advanced bridge text; do not expect a first-time reader to absorb it in one sitting.

### Tier 2: foundational papers behind the barrier chapters

5. **Black, F. and Scholes, M. (1973), “The Pricing of Options and Corporate Liabilities,” *Journal of Political Economy* 81(3), 637–654.** DOI: [10.1086/260062](https://doi.org/10.1086/260062). **Read for:** replication and the PDE argument. **Question:** Which assumptions permit a riskless instantaneous hedge? **Do not infer:** that its constant-volatility world captures skew or jumps.
6. **Merton, R. C. (1973), “Theory of Rational Option Pricing,” *Bell Journal of Economics and Management Science* 4(1), 141–183.** DOI: [10.2307/3003143](https://doi.org/10.2307/3003143). **Read for:** option-pricing restrictions and the down-and-out foundation. **Question:** What does the barrier remove from the vanilla payoff? **Do not infer:** that the result automatically handles moving barriers or stochastic volatility.
7. **Reiner, E. and Rubinstein, M. (1991), “Breaking Down the Barriers,” *Risk* 4(8), 28–35.** **Read for:** the single-barrier formula family and conventions. **Question:** Why must strike-above-barrier and strike-below-barrier regimes be distinguished? *Status:* title/journal/year as carried in the base bibliography; no DOI asserted.
8. **Broadie, M., Glasserman, P. and Kou, S. (1997), “A Continuity Correction for Discrete Barrier Options,” *Mathematical Finance* 7(4), 325–349.** DOI: [10.1111/1467-9965.00035](https://doi.org/10.1111/1467-9965.00035). **Read for:** discrete-versus-continuous monitoring asymptotics. **Question:** Why does moving a continuous barrier *away* from spot approximate discrete observation? **Do not infer:** exactness near the wall or under general SLV.
9. **Andersen, L. B. G., Andreasen, J. and Eliezer, D. (2002), “Static Replication of Barrier Options: Some General Results,” *Journal of Computational Finance* 5(4).** DOI: [10.21314/JCF.2002.082](https://doi.org/10.21314/JCF.2002.082). **Read for:** conditions for replication and its limitations. **Question:** What breaks when volatility or carry assumptions change?

### Tier 3: numerical methods and probability

10. **Glasserman, P. (2004), *Monte Carlo Methods in Financial Engineering*, Springer.** Publisher page: [Springer book](https://link.springer.com/book/10.1007/978-0-387-21617-1). **Read for:** simulation, conditional Monte Carlo, variance reduction and Greeks. **Question:** Why is a small confidence interval not evidence of a small time-step bias?
11. **Karatzas, I. and Shreve, S. E. (1991), *Brownian Motion and Stochastic Calculus*, 2nd ed., Springer.** **Read for:** rigorous Brownian reflection, stopping times and stochastic integration. **Question:** What hypotheses are needed to stop a martingale and take expectations? *Status:* textbook recommendation; edition-specific theorem numbers not checked.
12. **Abate, J. and Whitt, W. (1995), “Numerical Inversion of Laplace Transforms of Probability Distributions,” *ORSA Journal on Computing* 7(1), 36–43.** DOI: [10.1287/ijoc.7.1.36](https://doi.org/10.1287/ijoc.7.1.36). **Read for:** numerical transform inversion and error cross-checks. **Question:** Why compare two independent inversion schemes instead of trusting one discretization?
13. **Leisen, D. and Reimer, M. (1996), “Binomial Models for Option Valuation: Examining and Improving Convergence,” *Applied Mathematical Finance* 3(4), 319–346.** DOI: [10.1080/13504869600000015](https://doi.org/10.1080/13504869600000015). **Read for:** vanilla binomial convergence. **Do not infer:** guaranteed second-order convergence for a barrier lattice.

- **[R23]** Fang, F. and Oosterlee, C. W. (2008). *A Novel Pricing Method for European Options Based on Fourier-Cosine Series Expansions.* *SIAM Journal on Scientific Computing*, **31**(2), 826–848. DOI: [10.1137/080718061](https://doi.org/10.1137/080718061). Foundational European COS method; not itself a proof of continuously monitored barrier absorption.
- **[R24]** Fang, F. and Oosterlee, C. W. (2009). *Pricing Early-Exercise and Discrete Barrier Options by Fourier-Cosine Series Expansions.* *Numerische Mathematik*, **114**(1), 27–62. DOI: [10.1007/s00211-009-0252-4](https://doi.org/10.1007/s00211-009-0252-4). Published early-exercise and discretely monitored barrier COS extension; do not equate its implementation with the present quadrature hybrid.


### Tier 4: smile, stochastic volatility and term structures

14. **Dupire, B. (1994), “Pricing with a Smile,” *Risk* 7(1), 18–20.** **Read for:** local-volatility calibration from vanilla prices. **Question:** Why does taking derivatives of a noisy call surface create unstable local variance? *Status:* historical journal entry from base bibliography; no DOI asserted.
15. **Hagan, P. S., Kumar, D., Lesniewski, A. S. and Woodward, D. E. (2002), “Managing Smile Risk,” *Wilmott*, September, 84–108.** [Author-paper copy](https://www.deriscope.com/docs/Hagan_2002.pdf). **Read for:** SABR and smile dynamics. **Do not infer:** a continuously monitored barrier formula from a vanilla implied-volatility approximation.
16. **Heston, S. L. (1993), “A Closed-Form Solution for Options with Stochastic Volatility with Applications to Bond and Currency Options,” *Review of Financial Studies* 6(2), 327–343.** DOI: [10.1093/rfs/6.2.327](https://doi.org/10.1093/rfs/6.2.327). **Read for:** characteristic functions and stochastic variance. **Question:** Why is the absorbing boundary not supplied by a vanilla characteristic function?
17. **Bates, D. S. (1996), “Jumps and Stochastic Volatility: Exchange Rate Processes Implicit in Deutsche Mark Options,” *Review of Financial Studies* 9(1), 69–107.** DOI: [10.1093/rfs/9.1.69](https://doi.org/10.1093/rfs/9.1.69). **Read for:** jump compensation and exchange-rate options. **Question:** What happens when a jump overshoots a barrier?
18. **Gyöngy, I. (1986), “Mimicking the One-Dimensional Marginal Distributions of Processes Having an Itô Differential,” *Probability Theory and Related Fields* 71, 501–516.** DOI: [10.1007/BF00699039](https://doi.org/10.1007/BF00699039). **Read for:** Markovian projection. **Question:** Why do identical terminal marginals not imply identical first-passage probabilities?
19. **Hull, J. and White, A. (1990), “Pricing Interest-Rate-Derivative Securities,” *Review of Financial Studies* 3(4), 573–592.** DOI: [10.1093/rfs/3.4.573](https://doi.org/10.1093/rfs/3.4.573). **Read for:** Gaussian rates and term-structure pricing. **Question:** Why does stochastic discounting stay inside an expectation?
20. **Heath, D., Jarrow, R. and Morton, A. (1992), “Bond Pricing and the Term Structure of Interest Rates: A New Methodology for Contingent Claims Valuation,” *Econometrica* 60(1), 77–105.** DOI: [10.2307/2951677](https://doi.org/10.2307/2951677). **Read for:** no-arbitrage forward-rate drift. **Question:** How does bond-price Itô curvature constrain the forward curve?
21. **Itkin, A. and Muravey, D. (2020), “Semi-Closed Form Prices of Barrier Options in the Hull–White Model,” arXiv:2004.09591.** [Preprint](https://arxiv.org/abs/2004.09591). **Read for:** moving boundaries and rates barriers. **Do not infer:** that this guide's Volterra prototype implements the paper's validated algorithm.
22. **Lipton, A. and Sepp, A. (2022), “Toward an Efficient Hybrid Method for Pricing Barrier Options on Assets with Stochastic Volatility,” arXiv:2202.07849.** [Preprint](https://arxiv.org/abs/2202.07849). **Read for:** conditioning and heat-potential approaches. **Question:** What boundary remains after conditioning on the volatility driver?

### Tier 5: path dependence, products and contractual controls

23. **Chesney, M., Jeanblanc-Picqué, M. and Yor, M., research on Parisian options and Brownian excursions.** **Read for:** excursion clocks and occupation time. *Status:* full bibliographic details need publisher-level verification; no invented DOI is supplied.
24. **ISDA/EMTA/FXC (2005), *Barrier Option Supplement to the 1998 FX and Currency Option Definitions*.** [Primary contractual document](https://www.newyorkfed.org/medialibrary/microsites/fxc/files/2005/fxc051206a.pdf). **Read for:** barrier terminology and confirmation conventions. **Question:** What exactly counts as a touch in the executed confirmation?
25. **U.S. Securities and Exchange Commission, *Investor Bulletin: Structured Notes* (2015).** [Investor guidance](https://www.investor.gov/introduction-investing/general-resources/news-alerts/alerts-bulletins/investor-bulletins-76). **Read for:** issuer risk, complexity, pricing and principal loss. **Question:** Why is a high coupon not equivalent to capital protection?

## H.3 The research-paper reading method

Do not start by trying to understand every line of a 40-page paper. Work in five passes:

1. **Question:** What financial contract or mathematical object is being studied? Write the payoff in one line.
2. **Assumptions:** Copy the model SDE, probability measure, monitoring convention and boundary conditions. Identify the most restrictive assumption.
3. **Main result:** Find the theorem or pricing formula. Decode every symbol and its units before attempting the proof.
4. **One limiting case:** Set volatility-of-volatility to zero, remove a barrier, let correlation vanish or move the barrier far away. Does the result reduce to something already understood?
5. **Reproduce one number:** Implement or calculate a small example and compare an independent method. If you cannot reproduce it, label the claim unverified rather than copying it into a production engine.

**Citation discipline:** cite the source for what it actually establishes. A vanilla characteristic-function paper is not a barrier-crossing theorem; a binomial convergence result for vanilla calls is not a theorem about hybrid bridge lattices.

## H.4 A practical six-week learning laboratory

| Week | Small project | Required validation |
|---|---|---|
| 1 | Write payoff functions for vanilla, down-and-out, up-and-in, double knockout | Path-by-path parity and boundary tests |
| 2 | Compute Black–Scholes call and a reflection-based down-and-out call | Independent numerical integration of killed density |
| 3 | Simulate terminal Brownian values and add bridge survival weights | Compare sampling CI with analytic reflection price; distinguish bias |
| 4 | Build a 3-, 5- and 25-step tree with backward induction | Compare against Black–Scholes; identify barrier alignment effects |
| 5 | Build a killed-cell matrix and propagate values backward | Row sums at most one; convergence under grid refinement |
| 6 | Explore a moving barrier or stochastic-volatility extension | Clearly label approximations and test a known limiting case |

### Suggested pseudocode for a killed backward recursion

```text
INPUT: contract, dates, alive states, transition model
SET terminal_value[state] = payoff(state) if alive, else 0
FOR n = last interval DOWN TO first:
    FOR each alive state i:
        continuation[i] = discounted sum over j of
            surviving_transition_probability(n, i, j) * terminal_value[j]
        value[i] = apply_contract_events(continuation[i], state=i, date=n)
    terminal_value = value
OUTPUT: value at initial state, with grid/error diagnostics
```

**What is missing from the pseudocode?** Calibration, state augmentation for coupon memory or Parisian age, stochastic discounting, exact intrastep monitoring, interpolation, and robust boundary conditions. That omission is deliberate: it is a teaching skeleton, not a production pricer.

## H.5 Capstone exercises, with worked answers

**H1. Same endpoint, different journey.** Two paths start at 100 and end at 110; one stays above 80, the other touches 75. For a down-and-out call struck at 100, their undiscounted payoffs are $10$ and $0$. **Lesson:** terminal marginal distributions alone do not identify path survival.

**H2. Rebate timing.** A barrier is hit at $t=0.25$ years; a $100$ rebate is due immediately or at $T=1$, with $r=4\%$ continuously compounded. Present values are $100e^{-0.04(0.25)}\approx99.005$ and $100e^{-0.04}\approx96.079$. **Lesson:** contract cashflow timing matters even with identical hit events.

**H3. A two-state killed matrix.** Suppose $Q=\begin{pmatrix}0.4&0.3\\0.1&0.7\end{pmatrix}$ and terminal values are $(10,5)^\top$, with discount factor $0.99$. Backward values are $0.99(5.5,4.5)^\top=(5.445,4.455)^\top$. Missing row masses $0.3$ and $0.2$ represent knockout probability. **Lesson:** a sub-stochastic matrix carries absorption naturally.

**H4. Why a rate barrier is different.** A rate payoff is discounted by $\exp[-\int_0^T r_sds]$. Even if $r_T$ is known, the integral is generally not determined. **Lesson:** a rate model may require joint-state information about the accumulated discounting path.

**H5. SABR limiting test.** Let $\nu=0,\beta=1$ and $\alpha_t=\alpha_0$. Then $dF=\alpha_0F dW$, so $\log(F_T/F_0)=-\alpha_0^2T/2+\alpha_0W_T$. **Lesson:** any general SABR code should recover the Black lognormal limit before it is trusted on barriers.

**H6. Explain a failed backtest.** A bridge-corrected Monte Carlo estimate has a tiny standard error but differs from an exact barrier price. Possible causes include incorrect drift, wrong monitoring convention, approximate bridge in a stochastic-volatility model, and time-step bias. **Lesson:** precision of the sample average is not correctness of the model.

## H.6 Sources, attribution and unresolved bibliographic work

The references in Chapters 18 and 26 and Appendix E are retained. Entries here are organized for pedagogy rather than replacing the original reference IDs. Selected metadata was cross-checked against publisher, professional society or institutional bibliographic pages for Merton, Broadie–Glasserman–Kou, Heston, Heath–Jarrow–Morton, Abate–Whitt, Gyöngy and Glasserman. Some other references remain reading recommendations pending exact edition or publication verification. **Do not claim that every source cited in the entire guide has been independently checked.**

For each future citation addition, record: full author list; year; exact title; venue and volume/issue/pages; DOI or stable publisher link if present; theorem or numerical claim supported; model assumptions; and whether the cited result was independently reproduced. Keep unverified bibliographic entries explicitly marked rather than filling gaps by guesswork.

## H.7 Final learning checkpoint

A learner is ready to leave the introductory track when they can: (i) write a contract payoff and stopping rule; (ii) derive the log-price process; (iii) explain the image subtraction; (iv) calculate a bridge crossing probability; (v) propagate a payoff backward through a small tree or killed matrix; (vi) state what a PDE boundary condition means; and (vii) distinguish a verified identity from a numerical approximation. That is a more meaningful graduation test than memorizing one hundred equations.

*If you can explain a barrier to a friend using a path drawn on a napkin, and then reconstruct its mathematical price, you have understood the looking-glass trick. The rest is technique, patience, and a healthy distrust of unexplained minus signs.*


### H.8 Remaining mathematical and publication verification gates

This revision is **not** a claim that every equation is correct. Before release, independently check (i) each numbered equation and local symbol decoder, including higher Greeks and FX payout transformations; (ii) Cheyette bond reconstruction and swap-rate monotonicity under explicit normalization; (iii) Fourier image-kernel indexing and all numerical error orders; (iv) the ten advanced modules' deep theorem hypotheses; (v) every figure asset and every bibliography claim-to-source mapping; (vi) companion code and notebook clean execution; and (vii) Markdown rendering, especially HTML tables and display math. Passing a balanced-delimiter check does not establish any of these. Keep the prior MASTER_5 immutable as a rollback.


## Appendix I. From school calculus to Laplace transforms, contours, DFTs and barrier prices

![The Bromwich line, a branch point, and a pole are different objects in the complex plane.](figures/bromwich_contour_geometry.png)

*Figure: The Bromwich line, a branch point, and a pole are different objects in the complex plane.*

### I.1 The one question behind all the mathematics

Imagine a share at $100, a strike at $100, and a knock-out floor at $80. At expiry, the holder receives the amount by which the share exceeds $100, **provided it has never touched $80**. The holder receives zero if it touched $80 even once, including if the price later recovered. We need to add up the payoffs of all journeys that survived. Chapters 3–4 solve this with a reflected Gaussian; Chapter 22 integrates the surviving density directly; Chapter 23 evaluates the same integral using FFT or transforms. This appendix teaches the mathematics needed to understand why those methods are related.

### I.2 Start with a weighted average, not a complex number

For possible outcomes $y$ with probability density $p(y)$, the expected reward is $\int g(y)p(y)dy$. If the reward is $10$ in one outcome with probability $0.3$ and $0$ otherwise, its expectation is $3$. With a barrier, the density must exclude hit-and-recover paths. Call it $p^A$. The option value is $e^{-rT}\int g(y)p^A(T,y\mid x)dy$ under deterministic rates. Here $A$ means absorbing, $x$ is starting log-distance above the barrier, and $y$ is terminal log-distance. The *integral* does the averaging; the *killed density* enforces the contract.

### I.3 Why transforms exist: make difficult operations easier

A multiplication table turns repeated addition into multiplication. A logarithm turns multiplication into addition. Likewise, a **Laplace transform** turns a time derivative into algebra, and a **Fourier transform** turns a convolution into multiplication. The transform is not the final answer; it is a change of representation that makes an intermediate calculation easier.

For a function $f(t)$ defined for $t\ge0$,

$$F(s)=\mathcal L[f](s)=\int_0^\infty e^{-st}f(t)dt.$$

The parameter $s$ is initially a real positive number; later it becomes complex. The factor $e^{-st}$ makes later times contribute less and can make the integral converge. **This is a mathematical weighting parameter, not automatically the market interest rate.**

### I.4 Work through the elementary transforms

For $f(t)=1$ and $s>0$,

$$\mathcal L[1]=\left[-\frac{e^{-st}}s\right]_0^\infty=\frac1s.$$

For $f(t)=e^{-at}$ and $s+a>0$,

$$\mathcal L[e^{-at}]=\int_0^\infty e^{-(s+a)t}dt=\frac1{s+a}.$$

For $f(t)=t$, integrate by parts: $\int_0^\infty te^{-st}dt=1/s^2$. More generally, $\mathcal L[t^n]=n!/s^{n+1}$ for nonnegative integer $n$.

**What does $1/(s+2)^2$ mean?** Reverse the last two examples: it corresponds to $t e^{-2t}$. The extra squared denominator produces an extra factor of time. This becomes our first repeated-pole contour example.

### I.5 The derivative identity, with the missing boundary term

Use integration by parts, taking $u=e^{-st}$ and $dv=f'(t)dt$:

$$\int_0^\infty e^{-st}f'(t)dt=[e^{-st}f(t)]_0^\infty+s\int_0^\infty e^{-st}f(t)dt.$$

If $e^{-st}f(t)\to0$ at infinity, the bracket is $-f(0)$. Thus

$$\boxed{\mathcal L[f'](s)=sF(s)-f(0).}$$

**Everyday explanation:** knowing how something changes is not enough to reconstruct it; we also need where it started. The $-f(0)$ term carries that starting value into the transformed equation. For $f(t)=e^{-2t}$, the left side is $-2/(s+2)$ and the right side is $s/(s+2)-1=-2/(s+2)$. Both agree.

### I.6 Why complex numbers appear at all

A complex number $s=c+i\omega$ has a real part $c$ and an imaginary part $\omega$. The imaginary unit satisfies $i^2=-1$. Euler's identity gives $e^{i\theta}=\cos\theta+i\sin\theta$. Therefore

$$e^{-st}=e^{-ct}(\cos\omega t-i\sin\omega t).$$

The real part $c$ controls exponential damping; the imaginary part $\omega$ scans oscillations of different frequencies. Once we know the transform along a vertical line $s=c+i\omega$, Fourier inversion can reconstruct the damped original function. This is the origin of the Bromwich inversion formula.

### I.7 From Laplace to Fourier to the DFT and FFT

The continuous Fourier transform of $h(t)$ is $\widehat h(\omega)=\int_{-\infty}^{\infty}h(t)e^{-i\omega t}dt$. If $h(t)=e^{-ct}f(t)$ for $t\ge0$ and zero for $t<0$, then $\widehat h(\omega)=F(c+i\omega)$. Fourier inversion yields

$$f(t)=\frac{e^{ct}}{2\pi}\int_{-\infty}^{\infty}e^{i\omega t}F(c+i\omega)d\omega.$$

Writing $s=c+i\omega$ gives the **Bromwich integral**:

$$\boxed{f(t)=\frac1{2\pi i}\int_{c-i\infty}^{c+i\infty}e^{st}F(s)ds.}$$

For sampled values $h_0,\ldots,h_{N-1}$, the discrete Fourier transform (DFT) is

$$H_k=\sum_{n=0}^{N-1}h_n e^{-2\pi i kn/N},\quad h_n=\frac1N\sum_{k=0}^{N-1}H_k e^{2\pi i kn/N}.$$

The FFT is a fast algorithm to calculate the DFT; it is **not a different mathematical transform**. A DFT assumes periodic extension of its samples, so zero-padding and truncation control matter. Spatial FFT convolution in Chapter 23 and frequency-based numerical Bromwich inversion both exploit Fourier ideas, but they transform *different variables* and solve *different intermediate problems*. Do not conflate a spatial FFT with Laplace inversion in maturity.

### I.8 Why the contour is a vertical line

The Bromwich line $\Re s=c$ must lie to the right of the singularities of $F(s)$ and within a region where the transform exists. Imagine standing at a fixed horizontal position $c$ on a complex-number plane and walking from very negative to very positive imaginary height. The inversion integral adds all those frequency contributions. If we deform that line into another contour, we must account for any singularities crossed and prove that the extra connecting arcs vanish. That is the point of contour integration, not an artistic choice of path.

### I.9 Residues: how an isolated pole contributes

A pole is a point where a complex function blows up like $1/(s-s_0)$ or a higher inverse power. The **residue** is the coefficient of $1/(s-s_0)$ in the local expansion. For $F(s)=1/(s+2)$, $e^{st}F(s)$ has a pole at $s=-2$ with residue $e^{-2t}$. If the contour can be closed leftward for $t>0$ and its distant arc vanishes, the residue theorem recovers $f(t)=e^{-2t}$.

For $F(s)=1/(s+2)^2$, the pole is order two. Its residue after multiplication by $e^{st}$ is the derivative of $e^{st}$ at $s=-2$, namely $te^{-2t}$. This matches the elementary Laplace table. **Do not use residues without checking contour orientation, poles crossed and large-arc decay.**

### I.10 Branch cuts: why not everything is a pole

The square root $\sqrt s$ has two signs. To make it a single-valued complex function, choose a branch, usually the principal branch with a cut along the negative real axis. Approaching $s=-u$ from above gives $\sqrt{-u+i0}=i\sqrt u$; approaching from below gives $-i\sqrt u$. The two values disagree, so a contour wrapping the cut receives a *continuous contribution*, not a single residue.

A useful identity is

$$\mathcal L\left[\frac1{\sqrt{\pi t}}\right](s)=\frac1{\sqrt s},\qquad \Re s>0.$$

Derive it by substituting $z=st$ into the Gamma integral $\Gamma(1/2)=\sqrt\pi$. This is a model for the square-root branch points that appear when we solve a diffusion resolvent. For a finite interval between two absorbing barriers, discrete sine modes instead lead to poles at negative eigenvalues. Thus barrier *geometry* influences the singularities encountered during inversion.

### I.11 Derive the barrier resolvent from the heat equation

Consider a driftless Brownian coordinate $X_t=x+\sqrt{2D}W_t$ for $x>0$, killed on first reaching zero. Its transition density satisfies $\partial_t p=D\partial_{yy}p$, $p(t,0\mid x)=0$, and $p(0,y\mid x)=\delta(y-x)$. The Dirac delta is an idealized unit probability concentrated at the starting point. Transform in time, use Section I.5, and obtain $(s-D\partial_{yy})G_s=\delta(y-x)$.

For $y\ne x$, solve $G''=k^2G$ with $k=\sqrt{s/D}$ and $\Re k>0$. The general solution on each side of $x$ is a combination of $e^{ky}$ and $e^{-ky}$. The wall requires $G_s(x,0)=0$; decay at infinity removes the growing exponential; continuity at $x$ joins the two pieces. Integrate the ODE across $x$ to find $-D(G_y(x+)-G_y(x-))=1$. These conditions determine

$$G_s(x,y)=\frac{e^{-k|x-y|}-e^{-k(x+y)}}{2Dk}.$$

**Check:** at $y=0$ the two exponentials agree and cancel. That is the exact mathematical statement that paths touching the wall are removed. Inverting each exponential-in-square-root term gives

$$p^A(t,y\mid x)=\frac{e^{-(y-x)^2/(4Dt)}-e^{-(y+x)^2/(4Dt)}}{\sqrt{4\pi Dt}}.$$

The first Gaussian counts every endpoint journey; the second removes hit-and-recover journeys. Integrating this killed density against the call payoff recovers the option price. **This is the full circle: contract → absorbing boundary → transformed ODE → contour inversion → killed probability → payoff integral.**

### I.12 A complete numerical contour-pricing example

For the one-year down-and-out call of Section 23.9, let $x=\log(1.25)$, $a=\log(1.25)$, $\mu=0.03$, $D=0.02$, and $T=1$. The drifted resolvent follows by an exponential gauge change:

$$G_s^\mu(x,y)=e^{\mu(y-x)/(2D)}\frac{e^{-k|x-y|}-e^{-k(x+y)}}{2Dk},\quad k=\sqrt{\frac{s+\mu^2/(4D)}D}.$$

Multiply this resolvent by the call payoff $80e^y-100$ and integrate over $y\ge a$. Because $a=x$ in this particular example, the integral can be completed algebraically to obtain the $\widehat U(s)$ in Section 23.9. Numerically invert it at $T=1$ with either the de Hoog or Talbot contour algorithm; then multiply by $e^{-0.05}$ for discounting. The companion script performs both inversions and independently computes the killed-density `quad` and FFT results.

**Actual results:** direct quadrature $10.351345201185$, de Hoog $10.351345201185$, Talbot $10.351345201185$, FFT on 32,769 points $10.351344394974$. The FFT discrepancy is finite-grid error; the contour results are not evidence that inversion always achieves machine precision on other parameter sets. Try moving the barrier nearer to spot, increasing maturity, and changing the drift. Verify convergence and precision anew.

### I.13 Numerical inversion is not automatically stable

The Bromwich formula integrates oscillatory complex values. Truncating the frequency range introduces tail error; sampling too coarsely introduces aliasing; choosing $c$ too far right magnifies $e^{ct}$ and rounding error. Talbot contours bend into the left complex half-plane to exploit decay; de Hoog inversion accelerates a Fourier-series representation. Both require sufficient working precision and consistent square-root branches. Agreement between them is a strong check **for the tested case**, not a universal theorem of accuracy.

### I.14 What to remember, and six exercises with answers

1. **What is $\mathcal L[1]$?** $1/s$, for $\Re s>0$.
2. **Why does $\mathcal L[f']$ contain $-f(0)$?** Integration by parts retains the initial value.
3. **Why does a DFT need padding for linear convolution?** Without padding, periodic extension wraps tail contributions around the grid.
4. **Why does the barrier resolvent vanish at zero?** Its two image exponentials cancel there.
5. **What is the inverse of $1/(s+2)^2$?** $te^{-2t}$, from an order-two residue or direct Laplace integration.
6. **Can a vanilla terminal characteristic function alone price a continuously monitored barrier?** Generally no: it lacks the running-minimum or first-hit information. We need a killed kernel, boundary solution or extrema factorization.

**One-sentence summary:** Direct quadrature adds surviving payoff contributions; FFT adds many of the same contributions quickly using translation invariance; Laplace and contour methods first solve the time-dependent survival law in a transformed representation and then reconstruct it. The contract, probability measure, payment date and boundary condition must be identical across all three.



## Editorial and implementation verification addendum (reviewed pair)

This addendum records corrections and boundaries of validity for the companion notebook. It does not supersede the detailed derivations above.

### A. Three independent numerical error categories

1. **Model error:** Black–Scholes, local volatility, SABR, Hull–White and LMM specify different stochastic dynamics. Agreement at one parameter point is not calibration or model validation.
2. **Monitoring error:** endpoint monitoring is a different contract from continuous first passage. For a *fixed exact underlying process* and nonnegative knockout payoff, the discrete-monitoring knockout is at least as valuable as its continuously monitored counterpart. An Euler-discretized simulation adds another error whose sign is not guaranteed.
3. **Numerical error:** time step, spatial grid, finite integration domain, truncation of image series, oscillatory quadrature, finite precision and Monte Carlo standard error must be separated. Standard error never includes time-step or model bias.

### B. Absorbing boundaries and the mixed-derivative caution

For lognormal SABR with $x=\log F$ and $z=\log\alpha$, the interior generator is

$$\mathcal L=\tfrac12 e^{2z}(\partial_{xx}-\partial_x)+\rho\nu e^z\partial_{xz}+\tfrac12\nu^2(\partial_{zz}-\partial_z).$$

A centred discretization of the cross derivative has both positive and negative off-diagonal coefficients. **Implicit Euler does not by itself guarantee positivity** of the discrete solution. The notebook's 2D SABR solver also uses approximate volatility-domain Neumann conditions and a simplified distant forward boundary. It must be regarded as a *research demonstration* until a positivity-preserving scheme, complete boundary forcing, and independent mesh/outer-domain sweeps have been established. An assertion that a few prices are positive is not a general stability proof.

**Intuition:** A two-dimensional diffusion can travel diagonally because its shocks are correlated. A naive nine-point grid can assign negative numerical weights to some diagonal moves even though true probabilities are nonnegative.

**Decoder:** $F$ is forward; $\alpha$ is instantaneous SABR volatility; $\nu$ is volatility of volatility; $\rho$ is Brownian correlation; $\partial_{xz}$ means differentiate once in each coordinate.

### C. Short-rate and bond-measure consistency

The flat-curve Hull–White drift $\theta(t)=af+\eta^2(1-e^{-2at})/(2a)$ is written for $a>0$ and $r_0=f$. At $a=0$, the appropriate continuous limit of the drift is $\eta^2t$, not zero. A flat initial discount curve is reproduced by $P(0,T)=e^{-fT}$ only under the corresponding calibrated initial condition. The notebook now explicitly rejects $a\le0$ in its analytic flat-curve bond helper rather than dividing by zero.

**Intuition:** The model's random short rates need a time-dependent drift adjustment so that their discounted average still agrees with today's bond curve.

**Decoder:** $a$ is mean reversion, $f$ is the flat continuously compounded initial forward rate, $\eta$ is short-rate volatility, and $P(0,T)$ is the time-zero zero-coupon bond price.

### D. Payoff-event chronology

For a KIKO path that hits the knock-in before the knock-out, the **first event** remains KI even when the contract later knocks out. The companion notebook previously overwrote that history when KO occurred. The reviewed version preserves the first event and separately records the KO state. This is a history-recording correction, **not** a claim that the illustrative KIKO terms reproduce every dealer confirmation.

### E. Mandatory release gates

- Execute every notebook cell in order in a clean kernel; retain errors and outputs for review.
- Test all four single-barrier call/put and up/down configurations, in/out parity, monotonicity in strike and barrier, and near-barrier cancellation.
- Verify double-barrier image sums against an independently implemented eigenfunction expansion, including short maturities and narrow corridors.
- Refine time, space and artificial domains independently for local-volatility, Hull–White and SABR PDEs; inspect negative values and probability-mass conservation.
- For SABR, test $\nu\to0$ against the Black–Scholes limit at several strikes, barriers and correlations, not just one point.
- For moving barriers, compare discrete and continuous monitoring on an exponential wall where reflection gives an exact reference.
- Validate payout currency, settlement dates, rebate timing, calendar conventions and contract event priority against the actual confirmation.
- Treat the embedded educational implementations as **not production validated** unless these gates are independently documented and passed.

### F. Companion integrity

The companion file for this reviewed edition is `GB_Barrier_Options_Field_Guide_MASTER_11_VALIDATED.ipynb`. It embeds its pricing functions, does not require standalone local Python modules, and contains supplementary economic invariants. Figures generated at runtime are illustrative and not external source evidence.


## MASTER_11 numerical evidence and release status (11 December 2026)

Fresh execution of all 45 code cells completed with no exceptions, but execution success does not establish accuracy. In the reproduced benchmark, direct quadrature, de Hoog and Talbot gave 10.351345201185; a 32,769-point FFT gave 10.351344394974 (absolute difference about 8.06e-7). A separate 16/32/64/128-node Hermite study did not converge monotonically and does not support machine precision at 16–32 nodes. SABR PDE spot-grid tests at 40, 70 and 110 nodes produced 7.78191495, 7.79317443 and 7.78885897, so no convergence order or positivity guarantee is claimed. The near-zero-vol-of-vol Black-limit check gave 7.87433144 versus Black reference 7.87658669, a discrepancy about 0.00226. A Brownian flat-wall first-passage integral and reflection identity both returned 0.4532547047537365; this does **not** validate the Hull–White Volterra prototype. The prototype CDF at expiry was 0.12286836 for one scenario and monotonic in that scenario, but lacks an independent reference. Bibliographic claim-by-claim verification remains open.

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
