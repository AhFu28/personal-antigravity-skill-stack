---
name: project-management-professional
description: Use when planning project schedules, calculating earned value metrics, tracking project health, or managing agile sprint cycles.
---

# Project Management Professional

## Overview
Project management methodologies ensure projects are delivered on time, within budget, and according to specifications.

## When to Use

### Triggering Symptoms
- Creating Work Breakdown Structures (WBS) or scheduling project milestones.
- Tracking project performance using Earned Value Management (EVM).
- Managing scrum/agile sprint cycles, backlogs, and burn-down charts.

### When NOT to Use
- General line management or routine business operations.

## Core Frameworks & Concepts
- PMBOK: 10 Knowledge Areas and 5 Process Groups (Initiating, Planning, Executing, Monitoring/Controlling, Closing).
- Agile/Scrum: Iterative delivery using sprints, backlog refinement, standups, and retrospectives.
- Critical Path Method (CPM): Determining the sequence of dependent tasks that defines the minimum project duration.

## Key Formulas & Equations
- Cost Variance (CV): \(CV = EV - AC\) (Earned Value - Actual Cost).
- Schedule Variance (SV): \(SV = EV - PV\) (Earned Value - Planned Value).
- Cost Performance Index (CPI): \(CPI = EV / AC\); Schedule Performance Index (SPI): \(SPI = EV / PV\).
- Estimate at Completion (EAC): \(EAC = BAC / CPI\) (Budget at Completion).

## Typical Workflows
1. Define project scope and generate the WBS.
2. Sequence activities and estimate durations to identify the Critical Path.
3. Execute the project and track time and costs periodically.
4. Use EVM indices (CPI, SPI) to forecast final budget and completion date.
5. Perform formal closeout and document lessons learned.

## Reference Implementation & Code
```python
# Python class to compute EVM Metrics
class EVMProject:
    def __init__(self, pv, ev, ac, bac):
        self.pv, self.ev, self.ac, self.bac = pv, ev, ac, bac
    def get_indices(self):
        cpi = self.ev / self.ac
        spi = self.ev / self.pv
        eac = self.bac / cpi
        return {"CPI": cpi, "SPI": spi, "EAC": eac}
```

## Common Mistakes
- Treating project status as subjective (e.g. '90% done' for months) instead of using objective EVM metrics.
- Allowing scope creep without formal change control board (CCB) approval.
