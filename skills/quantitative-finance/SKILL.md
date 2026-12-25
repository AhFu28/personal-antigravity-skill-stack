---
name: quantitative-finance
description: Use when modeling asset pricing options, portfolio optimization, stochastic calculus, or quantitative financial algorithms.
---

# Quantitative Finance

## Overview
Comprehensive skill referencing frameworks, methodologies, formulas, and code workflows for quantitative finance.

## When to Use

### Triggering Symptoms
- Need to model or analyze tasks related to quantitative finance.
- Need to model or analyze tasks related to mathematical finance.
- Need to model or analyze tasks related to black scholes.
- Need to model or analyze tasks related to option pricing.
- Analyzing documents or codes referencing: quantitative finance, mathematical finance, black scholes, option pricing, stochastic calculus, portfolio optimization.

### When NOT to Use
- Qualitative technical analysis chart pattern drawing (use technical-analysis-trading instead).
- Basic accounting journal entry book auditing (use corporate-finance-accounting instead).

## Core Frameworks & Concepts
- Black-Scholes-Merton Model: Mathematical model for pricing derivative contracts (options).
- Modern Portfolio Theory (MPT) / Markowitz Frontier: Mean-variance framework for constructing portfolios to maximize expected return for a given risk.
- Arbitrage Pricing Theory (APT): Asset pricing model stating that an asset's expected return is a linear function of various macroeconomic risk factors.

## Key Formulas & Equations
- Black-Scholes Call Option Price: \(C(S_t, t) = N(d_1) S_t - N(d_2) K e^{-r(T-t)}\), where \(d_1 = \frac{\ln(S_t/K) + (r + \sigma^2/2)(T-t)}{\sigma \sqrt{T-t}}\) and \(d_2 = d_1 - \sigma \sqrt{T-t}\).
- Extracted formula: `run however, a difference notation, ∆=1-l is first defined; where l is permitted to define a`
- Extracted formula: `Where:  Гi = - (I-Ω1- …- Ωi), Ecm = error correction parameter, and i = 1, 2, 3,….k-1.`

## Typical Workflows
1. Identify the key variables and metrics involved in the domain analysis.
2. Formulate the mathematical model or structural relation based on baseline literature.
3. Preprocess and format input data.
4. Execute quantitative estimation (using Python or Stata models).
5. Interpret risk, governance, or operations outputs and formulate strategic decisions.

## Reference Implementation & Code
```python
# Python implementation of Black-Scholes call option price
import math
from scipy.stats import norm
def black_scholes_call(S, K, T, r, sigma):
    d1 = (math.log(S / K) + (r + 0.5 * sigma ** 2) * T) / (sigma * math.sqrt(T))
    d2 = d1 - sigma * math.sqrt(T)
    return S * norm.cdf(d1) - K * math.exp(-r * T) * norm.cdf(d2)
```

## Common Mistakes
- Assuming asset returns are normally distributed with thin tails (underestimates tail risk and extreme black swan events).
- Ignoring transactions costs and market liquidity constraints when backtesting mean-variance portfolio rebalancings.
