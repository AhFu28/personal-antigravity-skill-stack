---
name: econometric-modeling-stata-python
description: Use when analyzing panel data, time-series econometrics, estimating fixed/random effects, VAR, VECM, or GARCH models in Stata or Python.
---

# Econometric Modeling (Stata & Python)

## Overview
Econometric modeling uses statistical methods to analyze economic data, estimate causal relationships, and forecast time-series trends.

## When to Use

### Triggering Symptoms
- Analyzing panel data (cross-section over time).
- Estimating stationary/non-stationary time series models.
- Testing for endogeneity, cointegration, or heteroskedasticity.

### When NOT to Use
- Machine learning classification models (e.g. Random Forests) focused solely on predictive accuracy without causal inference.

## Core Frameworks & Concepts
- Fixed Effects (FE) vs Random Effects (RE): FE controls for time-invariant unobserved heterogeneity; RE assumes unobserved effects are uncorrelated with regressors.
- VAR/VECM: Vector Autoregression for stationary multivariate time series; Vector Error Correction Model when series are cointegrated.
- ARCH/GARCH: Models for time-varying volatility clustering in financial returns.

## Key Formulas & Equations
- Panel Fixed Effects Model: \(y_{it} = \alpha_i + \beta x_{it} + u_{it}\), where \(\alpha_i\) is the individual fixed effect.
- GARCH(1,1) Variance: \(\sigma_t^2 = \omega + \alpha \epsilon_{t-1}^2 + \beta \sigma_{t-1}^2\).
- Extracted formula: `Journal of Modelling in Management, Vol. 11 Iss 4 pp. 932-948 <a href="https://doi.org/10.1108/`
- Extracted formula: `Journal of Logistics Management, Vol. 28 Iss 1 pp. 127-149 <a href="https://doi.org/10.1108/`

## Typical Workflows
1. Perform Unit Root Tests (ADF, Phillips-Perron) to check variable stationarity.
2. For panel data: Run Hausman test to decide between Fixed Effects and Random Effects.
3. Check for cointegration (Johansen test) to specify VAR vs VECM.
4. Estimate model parameters and run diagnostic tests (multicollinearity, serial correlation, heteroskedasticity).

## Reference Implementation & Code
```python
* Stata Panel Fixed Effects regression
xtset id time
xtreg y x1 x2, fe

* Python Fixed Effects using linearmodels
from linearmodels.panel import PanelOLS
mod = PanelOLS(y, x, entity_effects=True)
res = mod.fit()
```

## Common Mistakes
- Running Pooled OLS on panel data without testing for individual effects (leads to omitted variable bias).
- Regressing non-stationary time series without cointegration (causes spurious regression).
