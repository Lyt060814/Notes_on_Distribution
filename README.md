# Notes on Distributions

This repository contains mathematical notes on probability distributions, focusing on the relationships between binomial, exponential, and Poisson distributions.

## Table of Contents

- [Notes on Distributions](#notes-on-distributions)
  - [Table of Contents](#table-of-contents)
  - [Binomial Distribution](#binomial-distribution)
  - [Exponential Distribution](#exponential-distribution)
  - [From Binomial Distribution to Poisson Distribution](#from-binomial-distribution-to-poisson-distribution)
  - [From Exponential Distribution to Poisson Distribution](#from-exponential-distribution-to-poisson-distribution)
    - [Method 1: Multiple Integral](#method-1-multiple-integral)
    - [Method 2: Differential Equation](#method-2-differential-equation)
  - [Files](#files)
  - [Mathematical Content](#mathematical-content)
  - [Usage](#usage)

## Binomial Distribution

The binomial distribution describes the number of successes in a fixed number of independent trials.

**Parameters:**
- `n`: number of trials
- `p`: probability of success in each trial

**Probability Mass Function:**
```
P(X = k) = C(n,k) × p^k × (1-p)^(n-k)
```

Where `C(n,k)` is the binomial coefficient.

## Exponential Distribution

The exponential distribution models the time between events in a Poisson process.

**Derivation:**
Starting with the probability of no events up to time `t`:
```
p(t + dt) = p(t) × (1 - λdt)
```

This leads to:
```
p(t) = e^(-λt)
```

**Cumulative Distribution Function:**
```
P(T ≤ t) = 1 - e^(-λt)
```

**Probability Density Function:**
```
f(t) = λe^(-λt)
```

## From Binomial Distribution to Poisson Distribution

The Poisson distribution can be derived as a limiting case of the binomial distribution.

**Key Steps:**
1. Consider `X ~ Binomial(N, λt/N)` where `N >> 1`
2. Take the limit as `N → ∞`
3. Use the approximation `(1 - λt/N)^N → e^(-λt)`

**Result:**
```
P(X = k) = (λt)^k × e^(-λt) / k!
```

This is the probability mass function of the Poisson distribution.

## From Exponential Distribution to Poisson Distribution

Two methods are presented for deriving the Poisson distribution from the exponential distribution:

### Method 1: Multiple Integral

This method uses multiple integration to find the probability of exactly `k` events occurring by time `t₀`.

**Key Steps:**
1. Set up the integral for the probability of `k` events
2. Use the exponential PDF: `f(t) = λe^(-λt)`
3. Define `V_k(t₀)` as a volume integral
4. Show by induction that `V_k(t₀) = t₀^k/k!`

**Result:**
```
P(X(t₀) = k) = (λt₀)^k × e^(-λt₀) / k!
```

### Method 2: Differential Equation

This method uses differential equations and Laplace transforms.

**Key Steps:**
1. Set up the recursive relationship: `P_k(t + Δt) = P_k(t)(1 - λΔt) + P_{k-1}(t)λΔt`
2. Take the limit as `Δt → 0` to get a differential equation
3. Use Laplace transforms to solve the equation
4. Apply the inverse Laplace transform

**Alternative: Iteration Method**
- Use an integral approach with nested integrals
- Simplify step by step to arrive at the same result

## Files

- `notes.tex` - LaTeX source file containing the mathematical notes
- `note_on_distributions.pdf` - Compiled PDF version of the notes
- `README.md` - This file

## Mathematical Content

The notes provide rigorous mathematical derivations showing how:

1. **Binomial → Poisson**: The Poisson distribution emerges as the limiting case of the binomial distribution when the number of trials approaches infinity while maintaining a constant expected value.

2. **Exponential → Poisson**: The Poisson distribution can be derived from the exponential distribution by considering the counting process of events with exponentially distributed inter-arrival times.

These relationships are fundamental in probability theory and have important applications in:
- Queueing theory
- Reliability analysis
- Modeling rare events
- Statistical inference

## Usage

To compile the LaTeX notes:
```bash
pdflatex notes.tex
```

The notes are written in English and use standard mathematical notation with LaTeX formatting.
