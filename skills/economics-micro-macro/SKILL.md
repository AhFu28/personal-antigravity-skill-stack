---
name: economics-micro-macro
description: Use when modeling economic growth, analyzing inflation/unemployment dynamics, estimating market structures, or studying trade policies.
---

# Economics (Micro & Macro)

## Overview
Comprehensive skill referencing frameworks, methodologies, formulas, and code workflows for economics (micro & macro).

## When to Use

### Triggering Symptoms
- Need to model or analyze tasks related to microeconomics.
- Need to model or analyze tasks related to macroeconomics.
- Need to model or analyze tasks related to economic growth.
- Need to model or analyze tasks related to inflation.
- Analyzing documents or codes referencing: microeconomics, macroeconomics, economic growth, inflation, unemployment, trade policy.

### When NOT to Use
- Tactical corporate sales planning or specific firm-level inventory control models (use sales-marketing-kotler-framework or supply-chain-management instead).

## Core Frameworks & Concepts
- IS-LM-BP Model: Macroeconomic model showing the relationship between interest rates, output, and balance of payments under different exchange rate regimes.
- Cobb-Douglas Production Function: Model representing the technological relationship between capital and labor output.
- Monopolistic Competition: Market structure characterized by many firms selling differentiated products with free entry and exit.

## Key Formulas & Equations
- Cobb-Douglas Production: \(Y = A K^\alpha L^\beta\), where \(Y\) is output, \(K\) is capital, \(L\) is labor, and \(\alpha, \beta\) are elasticities.
- Extracted formula: `and choose ϵ = 0.15 throughout this paper.`
- Extracted formula: `where bp ¼ ðn00 þ n11Þ=N is the probability of correctly predicted`
- Extracted formula: `= −+1 are the starting values and η*`
- Extracted formula: `the unemployment persistence parameter. If α=1, then the shocks will`
- Extracted formula: `dicted positive changes; bpy ¼ ðn00 þ n01Þ=N is the probability of`
- Extracted formula: `Since H = Z-1, i.e.,`
- Extracted formula: `(8) by q and consider the fact that qA = SZ-1 and qB = TZ-1 then we have`
- Extracted formula: `where H = Z-1. By partitioning S, T, dan H we can write`

## Typical Workflows
1. Identify the key variables and metrics involved in the domain analysis.
2. Formulate the mathematical model or structural relation based on baseline literature.
3. Preprocess and format input data.
4. Execute quantitative estimation (using Python or Stata models).
5. Interpret risk, governance, or operations outputs and formulate strategic decisions.

## Reference Implementation & Code
```python
# Python model for Cobb-Douglas production function output
def cobb_douglas_output(A, K, L, alpha=0.3, beta=0.7):
    return A * (K ** alpha) * (L ** beta)
```

## Common Mistakes
- Treating short-run economic equilibrium policies as long-run growth strategies (ignores structural inflation and debt accumulation constraints).
- Failing to check for stationarity of variables before modeling cointegration relations.
