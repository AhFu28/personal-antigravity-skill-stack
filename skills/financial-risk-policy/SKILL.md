---
name: financial-risk-policy
description: Use when modeling financial risk, calculating probability of default, evaluating monetary policy, analyzing exchange rate fluctuations, or structuring risk management policies.
---

# Financial Risk & Policy

## Overview
Comprehensive skill referencing frameworks, methodologies, formulas, and code workflows for financial risk & policy.

## When to Use

### Triggering Symptoms
- Need to model or analyze tasks related to systemic risk.
- Need to model or analyze tasks related to credit risk.
- Need to model or analyze tasks related to default risk.
- Need to model or analyze tasks related to interest rate.
- Analyzing documents or codes referencing: systemic risk, credit risk, default risk, interest rate, exchange rate, monetary policy.

### When NOT to Use
- General business strategy without quantitative risk models.
- Simple accounting audits without risk assessment methodologies.

## Core Frameworks & Concepts
- Merton Model: Structural credit risk model using option pricing to estimate probability of default.
- CoVaR (Conditional Value-at-Risk): Measure of systemic risk quantifying the risk contribution of a single institution to the financial system.
- Taylor Rule: Macroeconomic rule prescribing how central banks should adjust short-term interest rates in response to inflation and economic output deviations.
- Basel Accord Frameworks: International regulatory standards (Basel I, II, III) for bank capital adequacy, stress testing, and market liquidity risk.

## Key Formulas & Equations
- Extracted formula: `Electronic copy available at: http://ssrn.com/abstract=1681087`
- Extracted formula: `where 	it is a positive deﬁnite matrix and can be deﬁned as 	it = diag(Qit)−1/2Qit`
- Extracted formula: `the ﬁrst K principal components (we use K = 3). We also construct the Dynamic`
- Extracted formula: `t=0 describes the chosen interest rate path and T is the policy`
- Extracted formula: `Qit = (1 −αC −βC)	i + αCϵ∗`
- Value at Risk (VaR): \(\text{VaR}_\alpha(X) = -\inf \{ x \in \mathbb{R} : F_X(x) \ge \alpha \}\).
- Extracted formula: `The Merton default model equation is equal to: PD = N(-d2).`

## Typical Workflows
1. Identify the key variables and metrics involved in the domain analysis.
2. Formulate the mathematical model or structural relation based on baseline literature.
3. Preprocess and format input data.
4. Execute quantitative estimation (using Python or Stata models).
5. Interpret risk, governance, or operations outputs and formulate strategic decisions.

## Reference Implementation & Code
```python
# Python calculation of Value at Risk (VaR)
import numpy as np
def calculate_historical_var(returns, confidence_level=0.95):
    return -np.percentile(returns, (1 - confidence_level) * 100)
```

## Common Mistakes
- Assuming constant volatility during systemic stress events (volatility clustering renders static risk estimations obsolete).
- Neglecting macroeconomic feedback loops when structuring firm-level credit portfolio risk limits.
