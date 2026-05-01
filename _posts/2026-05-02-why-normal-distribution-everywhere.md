---
layout: post
title: "Why Do We Keep Seeing the Normal Distribution Everywhere?"
date: 2026-05-02
---

If you've spent any time with data, you've seen it — the bell curve. Heights of people, measurement errors in physics experiments, stock returns over short intervals, pixel noise in images, test scores in a classroom. The Gaussian distribution shows up so reliably that it almost feels like a law of nature.

But why? What makes this particular shape so special that the universe seems to default to it?

The answer has taken nearly three centuries to fully assemble, and it arrived in pieces — from gambling tables in 18th-century London, astronomical observatories in Göttingen, a botanist's microscope in Edinburgh, and finally, the offices of information theorists in the mid-20th century. Each discovery was independent. Each arrived at the same curve. That convergence is itself a clue.

## Act I: The Gambler's Curve (1733)

The normal distribution was not discovered by a physicist or a philosopher. It was discovered by a gambler's consultant.

Abraham de Moivre was a French Huguenot mathematician living in London, making his living by solving probability problems for wealthy gamblers. His clients wanted to know things like: if a fair coin is flipped 100 times, what is the probability of getting 60 or more heads? The exact answer requires computing the binomial probability for 60 heads, then 61, then 62, all the way to 100, and summing them:

$$P(x) = \binom{N}{x} \pi^x (1-\pi)^{N-x}$$

For large $N$, this was brutally tedious — no calculators, no computers, just pen and paper. De Moivre needed a shortcut.

He noticed something. As the number of coin flips increased, the shape of the binomial distribution became smoother and smoother, approaching a continuous curve. Using Stirling's approximation for factorials ($n! \approx \sqrt{2\pi n}\left(\frac{n}{e}\right)^n$, which de Moivre himself helped develop), he showed in 1733 that the binomial distribution converges to a specific curve:

$$p(x) = \frac{1}{\sqrt{2\pi}\,\sigma} \exp\!\left(-\frac{(x - \mu)^2}{2\sigma^2}\right)$$

This was the first appearance of the normal distribution in mathematics. De Moivre published it in a supplement to his *Miscellanea Analytica*, and it was, at the time, simply a computational trick — a way to approximate binomial probabilities without doing hundreds of multiplications by hand.

He had no idea he had discovered one of the most fundamental objects in all of mathematics.

## Act II: The Astronomer's Error (1809)

Seventy-six years later, on the other side of the channel, Carl Friedrich Gauss was wrestling with a completely different problem: how to determine the orbits of celestial bodies from imperfect measurements.

Every astronomical observation contains error. Point your telescope at a star, record its position, and you'll get a slightly different number each time. Galileo had noted in the 17th century that these errors were symmetric — positive and negative deviations were equally likely — and that small errors occurred more frequently than large ones. But no one had a precise mathematical law for the distribution of these errors.

In his 1809 masterwork *Theoria motus corporum coelestium* (Theory of the Motion of Celestial Bodies), Gauss derived the distribution of measurement errors from first principles. His reasoning was elegant: he asked what error distribution would make the arithmetic mean the *best* estimate of the true value, in the sense of maximum likelihood. The answer was the same curve de Moivre had found:

$$p(\epsilon) = \frac{h}{\sqrt{\pi}} e^{-h^2 \epsilon^2}$$

where $h$ is a precision parameter (inversely related to variance). This is the normal distribution in a different parameterization. Gauss used it to develop the method of least squares, which remains the foundation of regression analysis to this day.

Gauss arrived at the bell curve not through gambling, but through astronomy. He had no knowledge of de Moivre's earlier work. The curve was so closely associated with him that it became known as the "Gaussian distribution" — a name that persists even though Karl Pearson later established de Moivre's priority, and Henri Poincaré coined the more neutral term "normal."

Meanwhile, Pierre-Simon Laplace had independently arrived at the same distribution in 1778 while studying the central limit theorem. Laplace showed something even more powerful: that the distribution of *means* of repeated samples would approach this curve regardless of the original distribution, provided the sample size was large enough. And in 1808, the American mathematician Robert Adrain independently derived the same formula. Four mathematicians, working on four different problems, all converged on the same curve.

## Act III: The Physicist's Random Walk (1827–1905)

In 1827, the Scottish botanist Robert Brown was examining pollen grains suspended in water under a microscope. He noticed that the tiny particles jittered around in an erratic, seemingly random dance. He couldn't explain it. Neither could anyone else for nearly eighty years.

In 1905, Albert Einstein published a paper that changed everything. He modeled the motion of suspended particles as the result of countless collisions with individual water molecules — each collision delivering a tiny, random kick. Einstein showed that if you track the displacement of a particle over time $t$, the probability of finding it at position $x$ follows:

$$p(x, t) = \frac{1}{\sqrt{4\pi D t}} \exp\!\left(-\frac{x^2}{4Dt}\right)$$

where $D$ is the diffusion coefficient. This is, once again, a Gaussian — emerging now not from coin flips or telescope readings, but from the physical bombardment of molecules.

The connection to the normal distribution is not accidental. Brownian motion is the continuous-time limit of a random walk: at each instant, the particle receives a small random displacement. The particle's position at time $t$ is the *sum* of a vast number of these tiny, independent kicks. And as de Moivre and Laplace had shown, sums of many independent random variables converge to a Gaussian.

Einstein's work did more than explain Brownian motion — it provided one of the first experimental confirmations of the atomic theory of matter. Jean Perrin's subsequent experiments measuring Brownian motion earned him the Nobel Prize in 1926. The normal distribution had moved from a mathematical curiosity to a tool for establishing the reality of atoms.

Louis Bachelier had actually modeled similar random fluctuations in financial markets five years before Einstein, in his 1900 thesis *Théorie de la spéculation*. The mathematics was essentially the same — prices, like pollen grains, are buffeted by many small independent forces — but Bachelier's work went largely unnoticed for decades.

## Act IV: The Theorem Takes Shape (1781–1935)

By the early 20th century, mathematicians had accumulated overwhelming empirical evidence that sums of random variables tend toward the Gaussian. But the *theorem* — the precise mathematical statement of when and why this happens — took over 150 years to reach its modern form.

**Laplace (1781)** proved the first general version: the sum of independent Bernoulli random variables, properly standardized, converges to the normal distribution. This is now called the de Moivre-Laplace theorem.

**Chebyshev (1887)** proposed attacking the problem using the method of moments — comparing the moments of sums of random variables with the moments of the Gaussian.

**Lyapunov (1900–1901)** achieved the first major generalization. Using the method of characteristic functions (a technique that would become standard), he proved the CLT for sums of *non-identically distributed* independent random variables, provided a certain moment condition is satisfied:

$$\lim_{n\to\infty} \frac{1}{B_n^{1+\delta/2}} \sum_{i=1}^{n} E\!\left[|X_i - \mu_i|^{2+\delta}\right] = 0$$

for some $\delta > 0$, where $B_n = \sum_{i=1}^n \sigma_i^2$. This condition ensures that no single variable dominates the sum.

**Lindeberg (1922)** found an even weaker sufficient condition, and **Feller (1935)** proved it was also *necessary*. The Lindeberg-Feller theorem is the definitive classical CLT: it tells us exactly when a sum of independent random variables converges to a Gaussian. The condition is intuitive — it requires that the contribution of each individual variable to the total variance becomes negligible as the number of variables grows.

The formal statement: for independent random variables $X_1, X_2, \ldots$ with means $\mu_i$ and variances $\sigma_i^2$, the standardized sum converges to $\mathcal{N}(0,1)$ if and only if for every $\varepsilon > 0$:

$$\lim_{n\to\infty} \frac{1}{B_n} \sum_{i=1}^{n} E\!\left[(X_i - \mu_i)^2 \,\mathbf{1}_{\{|X_i - \mu_i| > \varepsilon\sqrt{B_n}\}}\right] = 0$$

This is the Lindeberg condition: it says that the tails of the individual distributions contribute negligibly to the total variance. When this holds, the sum is Gaussian. When it fails, it need not be.

Adolphe Quételet, working in the mid-19th century, had been the first to apply the normal distribution to human characteristics — height, weight, chest circumference of soldiers. He called the mean the "average man" (*l'homme moyen*) and saw deviations from it as nature's errors. His work was philosophically controversial but empirically compelling: human traits really do cluster around a bell curve, because they are the sum of many small genetic and environmental influences.

## Act V: The Information Theorist's Proof (1948–1957)

Everything described so far explains *where* the normal distribution appears. But there is a deeper question: *why should we use it even when we don't know the underlying mechanism?*

The answer came from an unexpected direction: communication engineering.

In 1948, Claude Shannon published "A Mathematical Theory of Communication," founding the field of information theory. Among many contributions, Shannon formalized the concept of *entropy* for continuous distributions — a measure of uncertainty or randomness:

$$H(p) = -\int_{-\infty}^{\infty} p(x) \ln p(x) \, dx$$

Higher entropy means the distribution is more spread out, less committed to any particular outcome. Shannon showed that entropy quantifies the irreducible uncertainty in a signal — the minimum number of bits needed to encode it.

In 1957, E.T. Jaynes made the connection that unified everything. In his landmark paper "Information Theory and Statistical Mechanics," Jaynes proposed the **maximum entropy principle**: when choosing a probability distribution subject to known constraints, select the one that maximizes entropy. This is the distribution that assumes the least beyond what you actually know — the most "honest" or least biased choice.

Jaynes then asked: among all distributions with a given mean $\mu$ and variance $\sigma^2$, which one has maximum entropy? The answer requires solving a constrained optimization problem over the space of all probability density functions — a problem in the calculus of variations.

We construct the Lagrangian:

$$\mathcal{L}[p] = -\int p \ln p \, dx + \lambda_0\!\left(\int p \, dx - 1\right) + \lambda_1\!\left(\int x \, p \, dx - \mu\right) + \lambda_2\!\left(\int (x-\mu)^2 p \, dx - \sigma^2\right)$$

Setting the functional derivative to zero:

$$\frac{\delta \mathcal{L}}{\delta p} = -\ln p(x) - 1 + \lambda_0 + \lambda_1 x + \lambda_2 (x - \mu)^2 = 0$$

Solving for $p(x)$ and determining the Lagrange multipliers through the constraints, we arrive at:

$$\boxed{p(x) = \frac{1}{\sigma\sqrt{2\pi}} \exp\!\left(-\frac{(x - \mu)^2}{2\sigma^2}\right)}$$

The Gaussian distribution — again. But this time it emerges not from coin flips, not from telescope readings, not from molecular collisions, but from the *logic of inference itself*. When you know only the mean and variance of some quantity, the Gaussian is the most honest thing you can say about it. Any other distribution with the same mean and variance would smuggle in additional assumptions you have no basis for making.

## The Convergence

Step back and consider what has happened. Over three centuries, five independent lines of inquiry all arrived at the same mathematical object:

| **Who** | **When** | **Problem** | **Found the Gaussian via** |
|---|---|---|---|
| De Moivre | 1733 | Approximating gambling odds | Limit of the binomial |
| Gauss | 1809 | Astronomical measurement errors | Maximum likelihood estimation |
| Einstein | 1905 | Brownian motion of particles | Sum of molecular collisions |
| Lindeberg & Feller | 1922–1935 | When do sums converge? | Necessary and sufficient conditions for CLT |
| Jaynes | 1957 | Reasoning under uncertainty | Maximum entropy principle |

This is not a coincidence. These results are deeply connected:

The **Central Limit Theorem** says: *when a quantity arises from the sum of many small independent effects, it will be approximately Gaussian.* This is a statement about the physical world — about how quantities are generated.

The **Maximum Entropy principle** says: *when all you know about a quantity is its mean and variance, the Gaussian is the least biased distribution you can assign.* This is a statement about reasoning — about how we should think given limited information.

The bridge between them is this: the CLT tells us that sums of many small effects lose all distributional structure beyond their first two moments. Maximum entropy tells us that when only two moments are known, the Gaussian is the unique answer. The bell curve sits at the intersection of physics and epistemology.

## Why This Matters for Machine Learning

This understanding transforms how we think about modeling choices.

When we place Gaussian priors in Bayesian neural networks, we are not making an arbitrary choice — we are selecting the least biased prior given knowledge of mean and variance. When reinforcement learning algorithms use Gaussian policies, they are naturally implementing maximum entropy exploration. When we assume Gaussian noise in regression, we are encoding the belief that errors arise from many small, independent sources — exactly the setting where the CLT guarantees the assumption is reasonable.

Different constraints lead to different maximum entropy distributions: exponential distributions emerge when we only know the mean, uniform distributions when we only know the support. The Gaussian is special because mean and variance are the most common summary statistics we have — and the CLT ensures they are often the *only* ones that survive aggregation.

The next time you see a bell curve in your data, you can appreciate that it's there for a reason — either because the world built it from many small pieces, or because it's the most honest summary of what you know. Often, it's both.

## References

1. De Moivre, A. (1733). *Approximatio ad summam terminorum binomii $(a+b)^n$ in seriem expansi.* Supplement to Miscellanea Analytica.
2. Gauss, C.F. (1809). *Theoria motus corporum coelestium.* Hamburg: Perthes & Besser.
3. Laplace, P.S. (1781). Mémoire sur les probabilités. *Mémoires de l'Académie Royale des Sciences de Paris.*
4. Einstein, A. (1905). Über die von der molekularkinetischen Theorie der Wärme geforderte Bewegung von in ruhenden Flüssigkeiten suspendierten Teilchen. *Annalen der Physik*, 322(8), 549–560.
5. Lyapunov, A.M. (1901). Nouvelle forme du théorème sur la limite de probabilité. *Mémoires de l'Académie Impériale des Sciences de St.-Pétersbourg.*
6. Lindeberg, J.W. (1922). Eine neue Herleitung des Exponentialgesetzes in der Wahrscheinlichkeitsrechnung. *Mathematische Zeitschrift*, 15, 211–225.
7. Shannon, C.E. (1948). A Mathematical Theory of Communication. *Bell System Technical Journal*, 27(3), 379–423.
8. Jaynes, E.T. (1957). Information Theory and Statistical Mechanics. *Physical Review*, 106(4), 620–630.
9. Fischer, H. (2011). *A History of the Central Limit Theorem.* Springer.
10. Cover, T.M. & Thomas, J.A. (2006). *Elements of Information Theory*, 2nd Edition. Wiley.
