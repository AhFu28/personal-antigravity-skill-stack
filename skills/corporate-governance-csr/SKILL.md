---
name: corporate-governance-csr
description: Use when evaluating corporate governance structures, CSR initiatives, stakeholder engagement strategies, or board of directors performance.
---

# Corporate Governance & CSR

## Overview
Comprehensive skill referencing frameworks, methodologies, formulas, and code workflows for corporate governance & csr.

## When to Use

### Triggering Symptoms
- Need to model or analyze tasks related to csr.
- Need to model or analyze tasks related to corporate social responsibility.
- Need to model or analyze tasks related to governance.
- Need to model or analyze tasks related to board of directors.
- Analyzing documents or codes referencing: csr, corporate social responsibility, governance, board of directors, board effectiveness, stakeholder.

### When NOT to Use
- General public relations campaigns without corporate accountability or policy metrics.
- General sales strategy or marketing mix design.

## Core Frameworks & Concepts
- Agency Theory: Analyzing conflict of interest between principal (shareholders) and agent (management) and how governance controls align incentives.
- Triple Bottom Line (TBL): Framework for measuring sustainability focusing on three parts: Social (People), Environmental (Planet), and Financial (Profit).
- Stakeholder Theory: View that companies should create value for all stakeholders (customers, employees, suppliers, communities) rather than just shareholders.
- GRI Standards: Global Reporting Initiative standards for sustainability and ESG disclosure reporting.

## Key Formulas & Equations
- Extracted formula: `Accounting Research Journal, Vol. 29 Iss 3 pp. 348-366 <a href="https://doi.org/10.1108/`
- Board Independence Ratio: \(BIR = \frac{\text{Number of Independent Directors}}{\text{Total Number of Directors}}\).
- Extracted formula: `persistence", European Journal of Innovation Management, Vol. 18 Iss 1 pp. 110-127 <a href="https://`
- ESG Score Aggregation: \(S_{ESG} = w_E S_E + w_S S_S + w_G S_G\) where \(w\) are weights and \(S\) are sub-scores.
- Extracted formula: `Journal of Retail &amp; Distribution Management, Vol. 44 Iss 2 pp. 159-177 <a href="https://`
- Extracted formula: `href="https://doi.org/10.1108/CCIJ-01-2014-0003">https://doi.org/10.1108/CCIJ-01-2014-0003</a>`
- Extracted formula: `Vol. 35 Iss 1 pp. 97-111 <a href="https://doi.org/10.1108/IJBM-12-2015-0195">https://doi.org/10.1108/`
- Extracted formula: `International Journal of Bank Marketing, Vol. 35 Iss 1 pp. 128-146 <a href="https://doi.org/10.1108/`
- Extracted formula: `href="https://doi.org/10.1108/JSM-09-2012-0171">https://doi.org/10.1108/JSM-09-2012-0171</a>`
- Extracted formula: `banking", International Journal of Bank Marketing, Vol. 27 Iss 6 pp. 408-427 <a href="https://`

## Typical Workflows
1. Identify the key variables and metrics involved in the domain analysis.
2. Formulate the mathematical model or structural relation based on baseline literature.
3. Preprocess and format input data.
4. Execute quantitative estimation (using Python or Stata models).
5. Interpret risk, governance, or operations outputs and formulate strategic decisions.

## Reference Implementation & Code
```python
# Python structure for corporate governance profile analysis
def check_governance_compliance(num_directors, num_independent, has_audit_committee):
    independence_ratio = num_independent / num_directors
    is_compliant = independence_ratio >= 0.33 and has_audit_committee
    return {"independence_ratio": independence_ratio, "is_compliant": is_compliant}
```

## Common Mistakes
- Treating CSR as a pure marketing expense rather than an embedded strategic value creation driver.
- Overlooking board independence guidelines, leading to severe agency costs and monitoring failures.
