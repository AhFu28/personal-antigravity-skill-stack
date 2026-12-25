---
name: supply-chain-management
description: Use when designing supply chain networks, optimizing logistics, managing inventory systems, or analyzing operations management workflows.
---

# Supply Chain Management

## Overview
Comprehensive skill referencing frameworks, methodologies, formulas, and code workflows for supply chain management.

## When to Use

### Triggering Symptoms
- Need to model or analyze tasks related to supply chain.
- Need to model or analyze tasks related to logistics.
- Need to model or analyze tasks related to operations management.
- Need to model or analyze tasks related to procurement.
- Analyzing documents or codes referencing: supply chain, logistics, operations management, procurement, inventory management, sustainable supply.

### When NOT to Use
- General financial analysis without product flow, sourcing, or distribution metrics.

## Core Frameworks & Concepts
- SCOR Model (Supply Chain Operations Reference): Standard framework linking process steps (Plan, Source, Make, Deliver, Return, Enable) to performance metrics.
- Bullwhip Effect: Phenomenon where order variability amplifies as it travels up the supply chain.
- Just-In-Time (JIT) / Lean: Operations philosophy focusing on minimizing waste, reducing lead times, and maintaining low inventory levels.
- Reverse Logistics: Process of planning, implementing, and controlling the efficient flow of materials and products from the point of consumption back to the point of origin.

## Key Formulas & Equations
- Extracted formula: `Similar to Equations (1)-(3), Equation (4) is convex since d2=dT2TCUp ¼ 2Kp=T3 8`
- Extracted formula: `K0:5l ¼ min 0:174371=0:19242; 0:633708=0:593797; 0:191921=0:175022`
- Extracted formula: `Equation (3) is convex since ðd2=dT2ÞTCUrm ¼ 2ðKrm=T3Þ 8 T40 since Krm40.`
- Economic Order Quantity (EOQ): \(EOQ = \sqrt{\frac{2DS}{H}}\), where \(D\) is annual demand, \(S\) is setup cost, and \(H\) is holding cost per unit.
- Extracted formula: `Production Management, Vol. 36 Iss 2 pp. 220-238 <a href="https://doi.org/10.1108/`
- Reorder Point (ROP): \(ROP = d \times L + SS\), where \(d\) is daily demand, \(L\) is lead time, and \(SS\) is safety stock.
- Extracted formula: `Journal of Modelling in Management, Vol. 11 Iss 4 pp. 932-948 <a href="https://doi.org/10.1108/`
- Extracted formula: `Journal of Logistics Management, Vol. 28 Iss 1 pp. 127-149 <a href="https://doi.org/10.1108/`
- Extracted formula: `href="https://doi.org/10.1108/IJLM-06-2012-0045">https://doi.org/10.1108/IJLM-06-2012-0045</a>`
- Extracted formula: `of Physical Distribution &amp; Logistics Management, Vol. 32 Iss 3 pp. 203-222 <a href="https://`

## Typical Workflows
1. Identify the key variables and metrics involved in the domain analysis.
2. Formulate the mathematical model or structural relation based on baseline literature.
3. Preprocess and format input data.
4. Execute quantitative estimation (using Python or Stata models).
5. Interpret risk, governance, or operations outputs and formulate strategic decisions.

## Reference Implementation & Code
```python
# Python implementation of Economic Order Quantity (EOQ)
import math
def calculate_eoq(demand, setup_cost, holding_cost):
    return math.sqrt((2 * demand * setup_cost) / holding_cost)
```

## Common Mistakes
- Ignoring supplier lead time variability when calculating safety stock levels (leads to stockouts or bloated inventories).
- Failing to integrate cross-functional forecasting between marketing and supply chain systems (causes the bullwhip effect).
