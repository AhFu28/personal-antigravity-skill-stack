---
name: internal-audit-risk-based
description: Use when designing risk-based audit programs, assessing internal controls, or testing compliance with frameworks like COSO or ISO 19011.
---

# Risk-Based Internal Audit

## Overview
Risk-Based Internal Audit (RBIA) focuses audit resources on the areas of highest risk to ensure controls are functioning and corporate governance is robust.

## When to Use

### Triggering Symptoms
- Creating audit plans, programs, or workpapers.
- Assessing corporate governance, internal controls, and compliance processes.
- Defining audit universes, inherent risks, and control ratings.

### When NOT to Use
- External financial auditing for statutory reporting (external audit has distinct regulations).
- Simple bookkeeping or accounting audits without risk assessment.

## Core Frameworks & Concepts
- COSO Framework: Five components (Control Environment, Risk Assessment, Control Activities, Information & Communication, Monitoring).
- ISO 19011: Guidelines for auditing management systems.
- Three Lines of Defense Model: 1st line (management control), 2nd line (risk & compliance), 3rd line (internal audit).

## Key Formulas & Equations
- Audit Risk Formula: \(Audit\ Risk\ (AR) = Inherent\ Risk\ (IR) \times Control\ Risk\ (CR) \times Detection\ Risk\ (DR)\).
- Materiality Threshold: E.g., \(0.5\% - 1.0\%\) of total revenue, or \(5\% - 10\%\) of pre-tax income.
- Extracted formula: `<a href="https://doi.org/10.1108/ARJ-07-2016-0092">https://doi.org/10.1108/ARJ-07-2016-0092</a>`
- Extracted formula: `SSRN: https://ssrn.com/abstract=2462059.`
- Extracted formula: `for each questionnaire group. Overall, the average risk assessment (1=very low risk; 10=very`
- Extracted formula: `these dependent variable differences is statistically significant (p = .437 for risk; p = .373 for`
- Extracted formula: `in Accounting &amp; Management, Vol. 11 Iss 4 pp. 278-285 <a href="https://doi.org/10.1108/`
- Extracted formula: `Research in Accounting &amp; Management, Vol. 11 Iss 4 pp. 380-415 <a href="https://doi.org/10.1108/`

## Typical Workflows
1. Establish the audit universe and perform a firm-wide risk assessment.
2. Design an audit plan targeting high-risk business units.
3. Perform control walkthroughs and substantive testing.
4. Document audit findings, draft audit reports, and agree on corrective action plans.
5. Follow up on audit recommendation implementations.

## Reference Implementation & Code
```python
# Example audit sample size calculator (Poisson distribution based)
def calculate_sample_size(population_size, confidence_level=0.95, expected_error_rate=0.0):
    # Standard internal audit sampling table mapping
    if expected_error_rate == 0.0:
        return 60  # Typical sample size for high confidence control testing
    return 90
```

## Common Mistakes
- Auditing everything equally instead of focusing on high-risk areas (wastes resources).
- Failing to verify findings with objective evidence (relying solely on verbal management representations).
