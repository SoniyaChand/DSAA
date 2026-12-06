# Probability Distribution Function

A Probability Distribution describes how probabilities are assigned to the possible values of a random variable. It represents the likelihood of different outcomes of a random experiment.

A random variable is a variable whose value depends on the outcome of a random experiment. It is generally represented by X.

## Types of Probability Distribution

### 1. Discrete Probability Distribution (PMF)

A discrete probability distribution deals with countable values of a random variable.

**Probability Mass Function (PMF):**

P(X = x) = f(x)

**Properties of Discrete Probability Distribution (PMF):**

1. 0 ≤ P(X = x) ≤ 1 — The probability of any outcome always lies between 0 and 1.

2. Σ P(X = x) = 1 — The sum of probabilities of all possible outcomes is always equal to 1.

3. P(A) = Σ P(X = x), for x ∈ A — The probability of an event is the sum of the probabilities of its possible outcomes.

**Examples:**
- Binomial Distribution
- Poisson Distribution
- Bernoulli Distribution

### 2. Continuous Probability Distribution (PDF)

A continuous probability distribution deals with continuous values of a random variable within a given interval.

**Probability Density Function (PDF):**

P(a ≤ X ≤ b) = ∫ₐᵇ f(x) dx

**Properties of Continuous Probability Distribution (PDF):**

1. f(x) ≥ 0 — The probability density function is always non-negative.

2. ∫ f(x) dx = 1 (integrated from −∞ to ∞) — The total area under the probability density curve is always equal to 1.

3. P(X = x) = 0 — The probability of a continuous random variable taking any exact single value is zero.

**Examples:**
- Normal Distribution
- Uniform Distribution
- Exponential Distribution

## Mean (Expected Value)

The expected value represents the average or central value of a random variable.

For discrete distribution:

E(X) = μ = Σ x · P(X = x)

For continuous distribution:

E(X) = μ = ∫ x · f(x) dx (from −∞ to ∞)

## Variance

Variance measures how far the values of a random variable are spread from their mean.

Var(X) = σ² = E(X²) − [E(X)]²

For discrete distribution:

E(X²) = Σ x² · P(X = x)

For continuous distribution:

E(X²) = ∫ x² · f(x) dx (from −∞ to ∞)

## Standard Deviation

Standard deviation measures the spread of values around the mean.

σ = √Var(X)

**Properties:**
- Total probability is always equal to 1.
- Probability of any event lies between 0 and 1.
- For a continuous distribution, the area under the probability density curve is equal to 1.

## Applications

- Predicting the outcomes of random experiments.
- Statistical analysis and data science.
- Risk assessment and decision-making.
- Quality control and scientific research.
- Analyzing real-world uncertain events.