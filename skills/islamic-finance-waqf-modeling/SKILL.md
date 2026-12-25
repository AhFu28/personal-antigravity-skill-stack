---
name: islamic-finance-waqf-modeling
description: Use when designing, evaluating, or modeling Sharia-compliant financial systems, mudharabah/murabahah contracts, sukuk issuance, or waqf (endowment) structures.
---

# Islamic Finance & Waqf Modeling

## Overview
Islamic finance operates under Sharia principles, prohibiting interest (Riba) and gambling (Maysir), and promoting risk-sharing (Mudharabah/Musharakah) and asset-backed financing.

## When to Use

### Triggering Symptoms
- Designing Sharia-compliant products or contracts for banking.
- Structuring Sukuk (Islamic bonds) or Waqf (charitable endowments).
- Analyzing profit-and-loss sharing (PLS) ratios or equity participation models.

### When NOT to Use
- Conventional debt structuring and interest-rate swaps.
- Standard asset management that does not require Sharia compliance screening.

## Core Frameworks & Concepts
- Mudharabah: Profit-sharing partnership where one partner provides capital and the other provides expertise.
- Murabahah: Cost-plus sale where the bank buys an asset and sells it to the customer at a marked-up price.
- Waqf: Perpetual charitable endowment where the principal asset is held and the returns are spent on public welfare.

## Key Formulas & Equations
- Profit Sharing Ratio (PSR): \(Profit_{customer} = PSR \times Net Profit\); \(Profit_{bank} = (1 - PSR) \times Net Profit\).
- Waqf Cash Return: \(R = Principal \times r_m\) where \(r_m\) is the investment returns rate.
- Extracted formula: `of Financial Reporting and Accounting, Vol. 12 Iss 1 pp. 76-98 <a href="https://doi.org/10.1108/`
- Extracted formula: `Journal of Financial Reporting and Accounting, Vol. 8 Iss 1 pp. 35-49 <a href="https://`
- Extracted formula: `rp −rf = αp + βp(rm −rf) + γp Max (rm −rf,0) + εp`
- Extracted formula: `rp −rf = αp + βp(rm −rf) + εp`
- Extracted formula: `k=1 Xkit includes k lagged ﬁrm characteristics such as ﬁrm size, tangibility, solvency, and`
- Extracted formula: `ri,t = αi,t + β1i,kMKTt+k + β2i,kSMBt+k + β3i,kHMLt+k + β4i,kUMDt+k + ϵi,t`
- Extracted formula: `probability (P=64%). Second, funding preferences are also aﬀected by the change in ﬁrm value.`
- Extracted formula: `business/worldbusiness/26singapore.html?pagewanted=all.`
- Extracted formula: `⊿sukukit=assetsit ¼ a þ b1 Profitabilityit−1 þ b2 Tangilityit−1 þ b3 Volatilitit−1 þ b4 Sizeit`
- Extracted formula: `⊿sukuk=assetsit ¼ a þ b1 Profitabilityit−1 þ b2 Tangilityit−1 þ b3 nondebt tax shieldsit−1`
- Extracted formula: `= (-116,920) + (3,856) * LTA + (86 857) * ROA`
- Extracted formula: `X1 - Xn = predictor variable (independent)`
- Extracted formula: `ROE = Return On Equity`
- Extracted formula: `Journal of Financial Reporting and Accounting, Vol. 3 Iss 1 pp. 41-47 <a href="https://`
- Extracted formula: `Islamic Accounting and Business Research, Vol. 1 Iss 2 pp. 114-127 <a href="https://`
- Extracted formula: `of Islamic and Middle Eastern Finance and Management, Vol. 6 Iss 4 pp. 304-321 <a href="https://`
- Extracted formula: `Malaysian experience", Humanomics, Vol. 30 Iss 3 pp. 227-254 <a href="https://doi.org/10.1108/`

## Typical Workflows
1. Perform Sharia compliance screening on underlying assets.
2. Structure profit-and-loss sharing terms or markup percentages.
3. Define clear ownership transfers in lease-to-own (Ijarah) or cost-plus (Murabahah) models.
4. Implement Waqf fund allocation workflows for community development.

## Reference Implementation & Code
```python
# Python model for profit distribution in Mudharabah
def distribute_profit(capital_provider, entrepreneur, total_profit, psr_ratio):
    provider_share = total_profit * psr_ratio
    entrepreneur_share = total_profit * (1 - psr_ratio)
    return {"capital_provider": provider_share, "entrepreneur": entrepreneur_share}
```

## Common Mistakes
- Treating profit-sharing ratios like fixed interest rates (PSR must be a percentage of actual profit, not a guaranteed return on capital).
- Mixing conventional interest-bearing assets with Sharia-compliant portfolios without separation.
