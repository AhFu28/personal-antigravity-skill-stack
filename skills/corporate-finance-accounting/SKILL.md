---
name: corporate-finance-accounting
description: Use when performing corporate financial valuation, ratio analysis, accounting audits, capital structure optimization, or asset pricing modeling.
---

# Corporate Finance & Accounting

## Overview
Comprehensive skill referencing frameworks, methodologies, formulas, and code workflows for corporate finance & accounting.

## When to Use

### Triggering Symptoms
- Need to model or analyze tasks related to accounting.
- Need to model or analyze tasks related to finance.
- Need to model or analyze tasks related to financial ratio.
- Need to model or analyze tasks related to dividend policy.
- Analyzing documents or codes referencing: accounting, finance, financial ratio, dividend policy, asset pricing, capital budgeting.

### When NOT to Use
- Macroeconomic forecasting or central bank monetary policy analysis (use financial-risk-policy instead).
- Asset trading rules based solely on price charts (use technical-analysis-trading instead).

## Core Frameworks & Concepts
- Capital Asset Pricing Model (CAPM): Relationship between systematic risk and expected return for assets.
- Weighted Average Cost of Capital (WACC): Minimum return a company must earn on an existing asset base to satisfy its creditors, owners, and providers of capital.
- Miller-Modigliani Theorems: Propositions regarding the irrelevance of capital structure and dividend policy in frictionless markets.
- DuPont Analysis: Decomposing Return on Equity (ROE) into profit margin, asset turnover, and financial leverage.

## Key Formulas & Equations
- Extracted formula: `http://eur-lex.europa.eu/LexUriServ/LexUriServ.do?uri=COM:2010:2020:FIN:EN:PDF`
- WACC Formula: \(WACC = \frac{E}{V} R_e + \frac{D}{V} R_d (1 - T_c)\).
- CAPM Expected Return: \(E(R_i) = R_f + \beta_i (E(R_m) - R_f)\).
- DuPont ROE: \(ROE = \frac{\text{Net Income}}{\text{Sales}} \times \frac{\text{Sales}}{\text{Assets}} \times \frac{\text{Assets}}{\text{Equity}}\).
- Extracted formula: `ii)SP2= 2008 : the global meltdown year of 2008 with  overall market return = -52%`
- Extracted formula: `iii) SP3= 2009-2013: the recovery period with overall market = 94%`
- Extracted formula: `i) SP1= 2003 -2007: bull period with overall market movement = 434%`
- Extracted formula: `Accounting, Auditing &amp; Accountability Journal, Vol. 18 Iss 3 pp. 434-440 <a href="https://`
- Extracted formula: `Accounting, Auditing &amp; Accountability Journal, Vol. 18 Iss 3 pp. 410-433 <a href="https://`
- Extracted formula: `Qualitative Research in Accounting &amp; Management, Vol. 12 Iss 2 pp. 153-171 <a href="https://`
- Extracted formula: `Accounting &amp; Management, Vol. 12 Iss 2 pp. 106-126 <a href="https://doi.org/10.1108/`
- Extracted formula: `in Accounting &amp; Management, Vol. 10 Iss 3/4 pp. 259-278 <a href="https://doi.org/10.1108/`
- Extracted formula: `Management, Vol. 10 Iss 3/4 pp. 196-212 <a href="https://doi.org/10.1108/QRAM-03-2013-0014">https://`
- Extracted formula: `justed mean quality score for tier A is 2.211 + 2.204 = 4.415.`
- Extracted formula: `aware of the journal (Awareij = 1) and the journal receives a qual-`
- Extracted formula: `where QualityMax = 5 is the maximum quality rating possible for`
- Extracted formula: `and clustering", Accounting Research Journal, Vol. 27 Iss 3 pp. 226-248 <a href="https://doi.org/10.1108/`
- Extracted formula: `286-300 <a href="https://doi.org/10.1108/ARJ-08-2013-0054">https://doi.org/10.1108/ARJ-08-2013-0054</`

## Typical Workflows
1. Identify the key variables and metrics involved in the domain analysis.
2. Formulate the mathematical model or structural relation based on baseline literature.
3. Preprocess and format input data.
4. Execute quantitative estimation (using Python or Stata models).
5. Interpret risk, governance, or operations outputs and formulate strategic decisions.

## Reference Implementation & Code
```python
# Python model for Weighted Average Cost of Capital (WACC)
def calculate_wacc(equity, debt, cost_of_equity, cost_of_debt, tax_rate):
    total_val = equity + debt
    w_equity = equity / total_val
    w_debt = debt / total_val
    return (w_equity * cost_of_equity) + (w_debt * cost_of_debt * (1 - tax_rate))
```

## Common Mistakes
- Using static historical beta in CAPM calculations during structural industry shifts (causes valuation errors).
- Treating depreciation and amortization as cash items when evaluating capital budgeting opportunities (always use free cash flows).
