# Deep Research: Project Management & Professional Methodologies

## Part 1: Domain Synthesis

### Core Frameworks & Theories

#### 1. PMBOK Framework (Project Management Body of Knowledge)
The PMBOK framework, published by the Project Management Institute (PMI), is the standard body of knowledge for professional project management. It organizes project management into a matrix of **5 Process Groups** and **10 Knowledge Areas**, which map out a structured approach to managing any project:
*   **5 Process Groups**:
    1.  **Initiating**: Defining and authorizing a new project or project phase.
    2.  **Planning**: Establishing the project scope, objectives, and course of action to achieve them.
    3.  **Executing**: Completing the work defined in the project management plan.
    4.  **Monitoring & Controlling**: Tracking, reviewing, and regulating progress, and implementing changes where necessary.
    5.  **Closing**: Formally completing and finalizing all activities across all process groups.
*   **10 Knowledge Areas**:
    1.  **Integration Management**: Coordinating all project elements.
    2.  **Scope Management**: Ensuring the project includes all—and only—the work required.
    3.  **Schedule Management**: Managing the timely completion of the project (previously Time Management).
    4.  **Cost Management**: Planning, estimating, budgeting, and controlling costs.
    5.  **Quality Management**: Ensuring the project satisfies the needs for which it was undertaken.
    6.  **Resource Management**: Organizing, managing, and leading the project team and physical assets.
    7.  **Communications Management**: Ensuring timely and appropriate generation, collection, and distribution of project info.
    8.  **Risk Management**: Identifying, analyzing, and responding to project risks.
    9.  **Procurement Management**: Acquiring products, services, or results from outside the project team.
    10. **Stakeholder Management**: Identifying and engaging people, groups, or organizations that impact or are impacted by the project.

#### 2. Agile & Scrum Framework
Agile is an iterative, incremental project management methodology designed to respond to high uncertainty and rapid changes. A key organizational concept is the distinction between **"Being Agile"** (mindset, culture, and values) and **"Doing Agile"** (practices, tools, and ceremonies):
*   **Doing Agile**: Adopting practices such as sprints, user stories, backlog tracking, and daily stand-ups.
*   **Being Agile**: Shifting organizational culture to embrace collaborative leadership, shared responsibility, customer centricity, continuous learning, and transparency.
*   **Scrum Team Roles**:
    *   **Product Owner**: Focuses on maximizing product value. Responsibilities include defining the product vision, managing and prioritizing the Product Backlog, and representing stakeholders.
    *   **Scrum Master**: Serves as a coach for the Scrum process. Responsibilities include guiding the team in Scrum principles, removing operational obstacles (impediments), and facilitating ceremonies.
    *   **Developers**: A cross-functional team (typically 3 to 9 members) with all skills necessary to deliver a usable product increment.
*   **Scrum Artifacts & Commitments**:
    1.  **Product Backlog**: An ordered list of everything needed in the product. Commitment: **Product Goal** (the long-term target).
    2.  **Sprint Backlog**: The set of Product Backlog items selected for the sprint, plus a plan for delivering them. Commitment: **Sprint Goal** (the immediate sprint objective).
    3.  **Increment**: A concrete step toward the Product Goal, representing usable work completed during the sprint. Commitment: **Definition of Done (DoD)** (the quality standard that the work must meet).

#### 3. Critical Path Method (CPM) & Network Diagramming (Activity-on-Node / AON)
CPM is a scheduling technique that models project activities as a network of dependent tasks:
*   **AON Network**: Activities are represented by nodes, and arrows represent the logical relationships and sequencing between them.
*   **Forward Pass**: Traverses the network from start to finish to calculate the earliest possible start (ES) and finish (EF) times for each activity and determines the overall project duration.
*   **Backward Pass**: Traverses the network from finish to start to calculate the latest possible start (LS) and finish (LF) times for each activity without delaying the project completion.
*   **Critical Path**: The longest sequence of dependent activities through the project network. Activities on the critical path have zero float/slack ($LS = ES$ and $LF = EF$). Any delay in a critical path activity directly delays the project completion.

#### 4. Resource Constraints & Critical Chain Project Management (CCPM)
Traditional scheduling assumes unconstrained resources. When resources are constrained, projects must be scheduled around resource availability:
*   **Resource Smoothing**: Delaying non-critical activities within their slack limits to level out resource demand (time-constrained, resources are added if needed).
*   **Resource Leveling**: Rescheduling activities to resolve resource conflicts, which may extend the project duration (resource-constrained, time is variable).
*   **CCPM (Critical Chain)**: Formulated by Eliyahu Goldratt, CCPM addresses human behaviors like *Parkinson’s Law* (work expands to fill the time available) and *Student Syndrome* (procrastination until the deadline). Instead of adding safety margins to individual tasks, CCPM reduces task durations by 50% and aggregates safety margins into buffers:
    *   **Project Buffer**: Added at the end of the critical chain to protect the project delivery date.
    *   **Feeder Buffer**: Added where non-critical chains merge into the critical chain to prevent delays in non-critical tasks from blocking the critical chain.
    *   **Resource Buffer**: Alerts resources when they are about to be needed on the critical chain.

#### 5. Project Portfolio Management & Selection
Portfolio management ensures that an organization’s projects align with its strategic goals:
*   **The Implementation Gap**: A common problem where senior management formulates strategy but middle management executes projects that do not align, due to a lack of prioritization.
*   **Project Classification**: Projects are grouped into categories such as Strategic (supporting long-term goals), Operational (improving internal efficiency), or Compliance/Must-Do (meeting legal/regulatory requirements).
*   **Project Selection Models**:
    *   *Financial*: Payback Period, Net Present Value (NPV).
    *   *Nonfinancial*: Checklists (qualitative), Multi-Weighted Scoring Models (evaluating projects on weighted strategic criteria).
*   **Risk Balancing**: Using a matrix to balance project types (e.g., *Pearls* - high value, high feasibility; *Oysters* - high value, low feasibility; *Bread-and-Butter* - low value, high feasibility; *White Elephants* - low value, low feasibility).

#### 6. Business Intelligence (BI) Competence & Supply Chain Agility
Based on resource-based view (RBV) and dynamic capabilities:
*   **SC BI Competence**: Comprises three dimensions:
    *   *Managerial Competence*: Effectiveness of BI processes (collecting, analyzing, and distributing information).
    *   *Technical Competence*: Investment in and use of BI tools, technologies, and integrated information systems.
    *   *Cultural Competence*: Organizational culture characterized by mutual trust, commitment, information sharing, and collaborative decision-making.
*   **SC Agile Capabilities**: Defined across strategic, operational, and episodic levels, split into **Alertness** (detecting changes) and **Response Capability** (reconfiguring resources).
*   **SC Agile Performance**: Direct operational outcomes like customer satisfaction, changeover times, productivity, delivery, quality, lead time, and product innovation.

---

### Mathematical Foundations

#### 1. Earned Value Management (EVM) Formulas

*   **Planned Value ($PV$)** (Budgeted Cost of Work Scheduled - $BCWS$):
    $$PV = \text{Budget allocated to scheduled work packages}$$
*   **Earned Value ($EV$)** (Budgeted Cost of Work Performed - $BCWP$):
    $$EV = BAC \times \text{Percent Complete}$$
*   **Actual Cost ($AC$)** (Actual Cost of Work Performed - $ACWP$):
    $$AC = \text{Total actual cost incurred for work completed to date}$$
*   **Budget at Completion ($BAC$)**:
    $$BAC = \text{Total planned budget for the entire project}$$
*   **Cost Variance ($CV$)**:
    $$CV = EV - AC$$
    *(Positive = Under Budget, Negative = Over Budget)*
*   **Schedule Variance ($SV$)**:
    $$SV = EV - PV$$
    *(Positive = Ahead of Schedule, Negative = Behind Schedule)*
*   **Cost Performance Index ($CPI$)**:
    $$CPI = \frac{EV}{AC}$$
    *($CPI > 1$ means efficient cost performance)*
*   **Schedule Performance Index ($SPI$)**:
    $$SPI = \frac{EV}{PV}$$
    *($SPI > 1$ means efficient schedule performance)*
*   **Percent Complete Index - Budgeted Costs ($PCIB$)**:
    $$PCIB = \frac{EV}{BAC}$$
*   **Percent Complete Index - Actual Costs ($PCIC$)**:
    $$PCIC = \frac{AC}{EAC}$$
*   **Estimate at Completion ($EAC$)**:
    *   *Forecasted based on current CPI* (assumes future work will match current cost efficiency):
        $$EAC_f = \frac{BAC}{CPI}$$
    *   *Revised Estimate* (based on actual costs to date plus a revised estimate of remaining work):
        $$EAC_{re} = AC + ETC_{re}$$
*   **Estimate to Complete ($ETC$)**:
    *   *Forecasted based on current CPI*:
        $$ETC = \frac{BAC - EV}{CPI}$$
    *   *Revised*:
        $$ETC_{re} = \text{re-estimated cost for remaining work}$$
*   **To Complete Performance Index ($TCPI$)**:
    *   *Targeting original budget ($BAC$)*:
        $$TCPI_{BAC} = \frac{BAC - EV}{BAC - AC}$$
    *   *Targeting revised budget ($EAC$)*:
        $$TCPI_{EAC} = \frac{BAC - EV}{EAC - AC}$$
*   **Variance at Completion ($VAC$)**:
    *   *Forecasted*:
        $$VAC_f = BAC - EAC_f$$
    *   *Revised*:
        $$VAC_{re} = BAC - EAC_{re}$$
*   **Management Reserve Index ($MRI$)**:
    $$MRI = \frac{CV}{MR}$$
    *(where $MR$ is the Management Reserve)*

#### 2. Project Scheduling & PERT Formulas

*   **Weighted Average Activity Time ($t_e$)**:
    $$t_e = \frac{a + 4m + b}{6}$$
    *   $a$: Optimistic activity time
    *   $m$: Most likely activity time
    *   $b$: Pessimistic activity time
*   **Activity Standard Deviation ($\sigma_{t_e}$)**:
    $$\sigma_{t_e} = \frac{b - a}{6}$$
*   **Activity Variance ($\sigma_{t_e}^2$)**:
    $$\sigma_{t_e}^2 = \left(\frac{b - a}{6}\right)^2$$
*   **Project Expected Duration ($T_E$)**:
    $$T_E = \sum t_{e,\text{critical}}$$
    *(Sum of expected times of activities along the critical path)*
*   **Project Standard Deviation ($\sigma_{TE}$)**:
    $$\sigma_{TE} = \sqrt{\sum \sigma_{t_e,\text{critical}}^2}$$
    *(Square root of the sum of variances of critical path activities)*
*   **Z-Score for Scheduled Target Date ($T_S$)**:
    $$Z = \frac{T_S - T_E}{\sigma_{TE}}$$
    *(Used to find the probability of project completion by date $T_S$ using a standard normal distribution table)*

#### 3. Project Selection Formulas

*   **Net Present Value ($NPV$)**:
    $$NPV = I_0 + \sum_{t=1}^n \frac{F_t}{(1+k)^t}$$
    *   $I_0$: Initial investment (expressed as a negative cash flow)
    *   $F_t$: Net cash flow in period $t$
    *   $k$: Required discount/hurdle rate
    *   $t$: Time period (year, quarter, etc.)
*   **Payback Period**:
    $$\text{Payback Period} = \frac{\text{Initial Investment}}{\text{Annual Net Cash Flow}} \quad (\text{for uniform cash flows})$$

#### 4. Time/Cost Crashing Formula

*   **Cost Slope**:
    $$\text{Cost Slope} = \frac{\text{Crash Cost} - \text{Normal Cost}}{\text{Normal Time} - \text{Crash Time}}$$
    *(Cost to shorten an activity's duration by one unit of time)*

#### 5. Activity Slack/Float Formulas

*   **Total Slack ($TS$)**:
    $$TS = LS - ES = LF - EF$$
*   **Free Slack ($FS$)**:
    $$FS = ES_{\text{successor}} - EF_{\text{current}}$$
    *(Amount of time an activity can be delayed without delaying the early start of its successor)*

#### 6. Business Success Metrics

*   **Net Promoter Score ($NPS$)**:
    $$NPS = \% \text{Promoters} - \% \text{Detractors}$$
    *   *Promoters*: Users giving a score of 9-10
    *   *Passives*: Users giving a score of 7-8 (excluded from calculation)
    *   *Detractors*: Users giving a score of 0-6
*   **Churn Rate**:
    $$\text{Churn Rate} = \frac{\text{Customers lost during period}}{\text{Total customers at start of period}} \times 100\%$$
*   **Cost Per Acquisition ($CPA$)**:
    $$CPA = \frac{\text{Total marketing & sales cost spent}}{\text{Number of new customers acquired}}$$
*   **Customer Lifetime Value ($LTV$)**:
    $$LTV = \text{Average revenue per user (ARPU)} \times \text{Average customer lifespan}$$
*   **Advertising Click-Through Rate ($CTR$)**:
    $$CTR = \frac{\text{Clicks}}{\text{Impressions}} \times 100\%$$
*   **CPM (Cost Per Mille)**:
    $$CPM = \frac{\text{Total Cost}}{\text{Impressions}} \times 1000$$

---

### Operational Workflows

#### 1. Earned Value Management (EVM) Status Tracking
1.  **Baseline Setup**: Define project scope, create WBS, sequence activities, schedule them, and allocate resources and costs. Generate the time-phased planned value ($PV$) curve over the project life cycle.
2.  **Progress Measurement**: At the designated tracking date, measure physical progress (Percent Complete) and record actual costs incurred ($AC$) for all active work packages.
3.  **Metrics Calculation**:
    *   Calculate $EV = BAC \times \% \text{complete}$.
    *   Calculate variances: $CV = EV - AC$ and $SV = EV - PV$.
    *   Calculate indexes: $CPI = EV / AC$ and $SPI = EV / PV$.
4.  **Forecasting**:
    *   Calculate $EAC_f = BAC / CPI$ to predict the total cost at completion.
    *   Calculate $VAC_f = BAC - EAC_f$ to determine the expected budget surplus or deficit.
5.  **Recovery Analysis**:
    *   Calculate $TCPI_{BAC} = (BAC - EV) / (BAC - AC)$ to determine the efficiency required to recover the project to the original budget.
    *   If $TCPI_{BAC} > 1.10$, recovery is highly unlikely. Calculate $TCPI_{EAC} = (BAC - EV) / (EAC - AC)$ to see if the project can be completed within the revised estimate.
6.  **Corrective Action**: If CPI or SPI is below thresholds, run a root-cause analysis on critical path tasks and issue formal change requests via the Change Control Board (CCB).

```mermaid
graph TD
    A[Establish WBS & baseline PV] --> B[Execute project work]
    B --> C[Tracking Date: Measure % complete & AC]
    C --> D[Calculate EV, CV, SV, CPI, SPI]
    D --> E[Forecast EAC, VAC]
    E --> F{Is project on track?}
    F -- Yes --> B
    F -- No --> G[Calculate TCPI & identify variances]
    G --> H[Implement corrective actions / change control]
    H --> B
```

#### 2. CPM Network Diagramming Forward/Backward Pass
1.  **Define Activities & Logic**: Draw the precedence network (AON) showing tasks and sequence dependencies.
2.  **Forward Pass (Early Times)**:
    *   Start at the beginning of the network. For the initial node, set $ES = 0$.
    *   Calculate $EF = ES + \text{Duration}$.
    *   For subsequent nodes, set $ES = \max(EF_{\text{predecessors}})$. If an activity has multiple predecessors, it cannot start until all predecessors finish.
    *   The total project duration is the maximum $EF$ among the final activities.
3.  **Backward Pass (Late Times)**:
    *   Start at the end of the network. For the final activity, set $LF = \text{Project Duration}$ (or the target completion date).
    *   Calculate $LS = LF - \text{Duration}$.
    *   For preceding nodes, set $LF = \min(LS_{\text{successors}})$. If an activity has multiple successors, it must finish before any of them need to start.
4.  **Slack Calculation**:
    *   For each activity, calculate Total Slack $TS = LS - ES = LF - EF$.
    *   Calculate Free Slack $FS = ES_{\text{successor}} - EF_{\text{current}}$.
5.  **Critical Path Identification**: Identify activities where $TS = 0$. This sequence forms the Critical Path.

#### 3. Agile Scrum Sprint Execution Cycle
1.  **Backlog Grooming/Refinement**: The Product Owner continually updates and prioritizes user stories in the Product Backlog, estimating effort in Story Points with developers.
2.  **Sprint Planning**:
    *   Establish a **Sprint Goal** (why the sprint is valuable).
    *   Select items from the Product Backlog to form the **Sprint Backlog** (what will be delivered).
    *   Create a task breakdown and execution plan (how the increment will be delivered).
3.  **Sprint Execution**:
    *   Developers perform daily tasks, moving cards on the Kanban board (To-Do $\rightarrow$ Doing $\rightarrow$ Done).
    *   Hold the 15-minute **Daily Scrum** to synchronize daily progress and identify roadblocks.
    *   Track sprint progress using **Sprint Burn-down Charts** showing remaining hours vs. days.
4.  **Sprint Review**: Demonstrate the completed, usable product increment to customers and stakeholders. Verify completion against the **Definition of Done (DoD)**.
5.  **Sprint Retrospective**: Reflect on the team dynamics, processes, and tools during the sprint. Identify actionable improvement items for the next sprint.

---

### Standard Code Templates

#### 1. EVM Project Tracker Class (Python)
This Python class implements standard EVM metric calculations, indexes, and forecasting indicators:

```python
class EVMProject:
    """
    Computes Earned Value Management (EVM) metrics, performance indices, 
    and forecasts project cost and schedule outcomes.
    """
    def __init__(self, pv: float, ac: float, bac: float, percent_complete: float):
        self.pv = pv
        self.ac = ac
        self.bac = bac
        self.percent_complete = percent_complete
        # Calculate Earned Value
        self.ev = self.bac * (self.percent_complete / 100.0)

    def calculate_variances(self) -> dict:
        """Calculate Cost Variance (CV) and Schedule Variance (SV)."""
        cv = self.ev - self.ac
        sv = self.ev - self.pv
        return {"CV": cv, "SV": sv}

    def calculate_indices(self) -> dict:
        """Calculate Cost Performance Index (CPI) and Schedule Performance Index (SPI)."""
        cpi = self.ev / self.ac if self.ac > 0 else 0.0
        spi = self.ev / self.pv if self.pv > 0 else 0.0
        return {"CPI": cpi, "SPI": spi}

    def forecast_completion(self) -> dict:
        """Calculate Estimate at Completion (EAC), ETC, and Variance at Completion (VAC)."""
        indices = self.calculate_indices()
        cpi = indices["CPI"]
        
        # Forecasted EAC assuming past performance continues
        eac_f = self.bac / cpi if cpi > 0 else self.bac
        
        # Estimate to Complete (ETC)
        etc = eac_f - self.ac
        
        # Variance at Completion (VAC)
        vac = self.bac - eac_f
        
        return {"EAC_f": eac_f, "ETC": etc, "VAC": vac}

    def calculate_tcpi(self) -> dict:
        """Calculate To Complete Performance Index (TCPI) for BAC and EAC."""
        forecasts = self.forecast_completion()
        eac_f = forecasts["EAC_f"]
        
        # TCPI targeting original BAC
        num_bac = self.bac - self.ev
        den_bac = self.bac - self.ac
        tcpi_bac = num_bac / den_bac if den_bac > 0 else float('inf')
        
        # TCPI targeting forecasted EAC
        den_eac = eac_f - self.ac
        tcpi_eac = num_bac / den_eac if den_eac > 0 else float('inf')
        
        return {"TCPI_BAC": tcpi_bac, "TCPI_EAC": tcpi_eac}

    def get_full_status_report(self) -> dict:
        """Compile a full EVM progress report."""
        variances = self.calculate_variances()
        indices = self.calculate_indices()
        forecasts = self.forecast_completion()
        tcpi = self.calculate_tcpi()
        
        return {
            "PV": self.pv,
            "EV": self.ev,
            "AC": self.ac,
            "BAC": self.bac,
            "Percent_Complete": self.percent_complete,
            **variances,
            **indices,
            **forecasts,
            **tcpi
        }

# Example usage:
# proj = EVMProject(pv=10000, ac=9500, bac=50000, percent_complete=18)
# print(proj.get_full_status_report())
```

#### 2. PERT Statistical Analysis Calculator (Python)
This script calculates the expected time, variance, standard deviation for activities, and evaluates the probability of project completion by a target date:

```python
import math
from scipy.stats import norm  # Optional dependency for normal CDF distribution lookup

class PERTCalculator:
    """
    Computes PERT statistical durations, standard deviations, variances, 
    and handles project-level probability checks.
    """
    @staticmethod
    def calculate_activity_time(a: float, m: float, b: float) -> float:
        """Calculate expected activity duration (te)."""
        return (a + 4.0 * m + b) / 6.0

    @staticmethod
    def calculate_activity_std(a: float, b: float) -> float:
        """Calculate standard deviation of activity duration (sigma_te)."""
        return (b - a) / 6.0

    @staticmethod
    def calculate_activity_variance(a: float, b: float) -> float:
        """Calculate variance of activity duration (variance_te)."""
        return ((b - a) / 6.0) ** 2

    @classmethod
    def analyze_critical_path(cls, critical_activities: list) -> dict:
        """
        Calculates project-level expected duration and standard deviation 
        based on a list of critical path activities.
        Each activity in list is a tuple/dict with (a, m, b).
        """
        total_te = 0.0
        total_variance = 0.0
        
        for act in critical_activities:
            a, m, b = act['a'], act['m'], act['b']
            total_te += cls.calculate_activity_time(a, m, b)
            total_variance += cls.calculate_activity_variance(a, b)
            
        project_std = math.sqrt(total_variance)
        return {
            "Project_Expected_Duration": total_te,
            "Project_Variance": total_variance,
            "Project_Standard_Deviation": project_std
        }

    @classmethod
    def calculate_probability(cls, critical_activities: list, target_date: float) -> float:
        """
        Calculate normal probability of completing project by a target date 
        using cumulative normal distribution.
        """
        stats = cls.analyze_critical_path(critical_activities)
        te = stats["Project_Expected_Duration"]
        std = stats["Project_Standard_Deviation"]
        
        if std == 0:
            return 1.0 if target_date >= te else 0.0
            
        z_score = (target_date - te) / std
        # CDF calculation using math.erf (no external libraries required)
        probability = 0.5 * (1 + math.erf(z_score / math.sqrt(2.0)))
        return probability

# Example usage:
# critical_path_tasks = [
#     {'name': 'A', 'a': 2, 'm': 4, 'b': 6},
#     {'name': 'B', 'a': 3, 'm': 5, 'b': 13},
#     {'name': 'C', 'a': 4, 'm': 6, 'b': 8}
# ]
# print(PERTCalculator.analyze_critical_path(critical_path_tasks))
# print("Probability of completion in 18 days:", PERTCalculator.calculate_probability(critical_path_tasks, 18.0))
```

#### 3. CPM Schedule Network Calculator (Python)
This template implements a node-based Critical Path Method (CPM) scheduler that runs a forward and backward pass:

```python
class ActivityNode:
    def __init__(self, name: str, duration: float):
        self.name = name
        self.duration = duration
        self.predecessors = []
        self.successors = []
        # Early and Late times
        self.es = 0.0
        self.ef = 0.0
        self.ls = 0.0
        self.lf = 0.0
        self.slack = 0.0

class CPMScheduler:
    """Manages a network of ActivityNodes and runs CPM Forward and Backward passes."""
    def __init__(self):
        self.nodes = {}

    def add_activity(self, name: str, duration: float):
        self.nodes[name] = ActivityNode(name, duration)

    def add_dependency(self, predecessor: str, successor: str):
        pred_node = self.nodes[predecessor]
        succ_node = self.nodes[successor]
        pred_node.successors.append(succ_node)
        succ_node.predecessors.append(pred_node)

    def run_forward_pass(self):
        # Find start nodes (no predecessors)
        queue = [n for n in self.nodes.values() if not n.predecessors]
        visited = set()
        
        while queue:
            node = queue.pop(0)
            if node in visited:
                continue
                
            # ES is the max EF of predecessors
            if node.predecessors:
                node.es = max(p.ef for p in node.predecessors)
            else:
                node.es = 0.0
                
            node.ef = node.es + node.duration
            visited.add(node)
            
            for successor in node.successors:
                # Add to queue only if all predecessors of the successor are processed
                if all(p in visited for p in successor.predecessors):
                    queue.append(successor)

    def run_backward_pass(self):
        # Find project duration (max EF among final activities)
        project_duration = max(n.ef for n in self.nodes.values())
        
        # Find end nodes (no successors)
        queue = [n for n in self.nodes.values() if not n.successors]
        visited = set()
        
        while queue:
            node = queue.pop(0)
            if node in visited:
                continue
                
            # LF is the min LS of successors
            if node.successors:
                node.lf = min(s.ls for s in node.successors)
            else:
                node.lf = project_duration
                
            node.ls = node.lf - node.duration
            node.slack = node.ls - node.es
            visited.add(node)
            
            for predecessor in node.predecessors:
                if all(s in visited for s in predecessor.successors):
                    queue.append(predecessor)

    def get_critical_path(self) -> list:
        self.run_forward_pass()
        self.run_backward_pass()
        critical_path = [n.name for n in self.nodes.values() if n.slack == 0.0]
        return critical_path

    def print_schedule(self):
        print(f"{'Activity':<10}{'Duration':<10}{'ES':<6}{'EF':<6}{'LS':<6}{'LF':<6}{'Slack':<6}")
        for n in self.nodes.values():
            print(f"{n.name:<10}{n.duration:<10.1f}{n.es:<6.1f}{n.ef:<6.1f}{n.ls:<6.1f}{n.lf:<6.1f}{n.slack:<6.1f}")

# Example usage:
# cpm = CPMScheduler()
# cpm.add_activity("A", 5)
# cpm.add_activity("B", 3)
# cpm.add_activity("C", 4)
# cpm.add_dependency("A", "B")
# cpm.add_dependency("A", "C")
# print("Critical Path:", cpm.get_critical_path())
# cpm.print_schedule()
```

---

## Part 2: Individual Material Summaries

### 1. Business intelligence competence, agile capabilities, and agile performance in supply chain: An empirical study
*   **Title & Source File**: *Business intelligence competence, agile capabilities, and agile performance in supply chain: An empirical study* (Source: `BOOKS_Unknown_Business intelligence competence agile capabilities and agile performance in sup_Unknown.txt`)
*   **Authors**: Mohamad Sadegh Sangari and Jafar Razmi (2015), published in *The International Journal of Logistics Management*, Vol. 26 Issue 2, pp. 356-380.
*   **Key Objective & Hypothesis**:
    *   *Objective*: Study the role of Business Intelligence (BI) in achieving agility in the supply chain context by examining the relationships among BI competence, agile capabilities, and agile performance of the supply chain.
    *   *Hypotheses*:
        *   **H1**: Supply chain BI competence is defined as a higher-order construct formed by three dimensions: managerial, technical, and cultural competence.
        *   **H2**: Supply chain BI competence has a positive impact on supply chain agile capabilities.
        *   **H3**: Supply chain BI competence has a positive impact on the agile performance of the supply chain.
        *   **H4**: The agile performance of the supply chain is positively affected by its agile capabilities.
        *   **H5**: Supply chain agile capabilities mediate the relationship between supply chain BI competence and supply chain agile performance.
*   **Methodology (Data, models, variables used)**:
    *   *Theoretical Framework*: Draws from Resource-Based View (RBV), Dynamic Capabilities Perspective (DCP), and the competence-capability relationship paradigm.
    *   *Data Collection*: Survey of 184 manufacturing companies in the automotive industry in Iran (complying with ISO/TS 16949). Usable response rate was 51.8% (out of 355 contacted).
    *   *Analytical Tool*: Structural Equation Modeling (SEM) using LISREL 8.80. Reliability checked using Cronbach’s $\alpha$ and Confirmatory Factor Analysis (CFA).
    *   *Variables*:
        *   *SC BI Competence* (Managerial/Process Competence, Technical/Infrastructure Competence, Cultural/Collaboration Competence).
        *   *SC Agile Capabilities* (Strategic, Operational, and Episodic Alertness & Response).
        *   *SC Agile Performance* (customer satisfaction, process changeover time, productivity improvement, delivery, technological competitiveness, ratio of annual sales to total stock, cost, quality, lead time, process technology, ability to develop new products, and product innovation).
*   **Key Findings & Contributions**:
    *   The empirical results confirmed that SC BI competence is a multi-dimensional construct comprising managerial, technical, and cultural competence (supporting H1).
    *   SC BI competence is a key enabler of SC agility, showing a positive impact on agile capabilities ($\beta = 0.32$, supporting H2) and agile performance ($\beta = 0.35$, supporting H3).
    *   Agile capabilities positively affect agile performance ($\beta = 0.26$, supporting H4) and partially mediate the relationship between BI competence and SC agile performance (supporting H5).
    *   *Contribution*: Highlights that investing in technical software tools is not enough. Organizations must establish clear managerial processes and build a collaborative, trust-based culture with SC partners to share information and maximize agility.

### 2. Menjadi Agile VS Melakukan Agile
*   **Title & Source File**: *Menjadi Agile VS melakukan Agile* (Source: `TRAIN_Contoh_Menjadi Agile VS melakukan Agilepdf_Unknown.txt`)
*   **Key Objective & Hypothesis**:
    *   *Objective*: Clarify the critical difference between "Being Agile" (Menjadi Agile) and "Doing Agile" (Melakukan Agile) in organizations, explaining how software tools and certifications are tools rather than a guarantee of successful agile transformation.
*   **Methodology (Data, models, variables used)**:
    *   *Case Study*: Adobe's 2012 agile transformation. Adobe transitioned from a rigid, bureaucratic design to an agile framework, saving approximately 80,000 work hours per year.
    *   *Survey Data*: McKinsey research on corporate performance improvements from agile transformation.
    *   *Analytical Matrix*: Comparative evaluation of being agile vs. doing agile based on process outcomes, individual/organizational growth, long-term organizational value, and corporate performance.
*   **Key Findings & Contributions**:
    *   *Doing Agile*: Refers to adopting concrete processes and tools (creating sprints, backlogs, user stories, and using software like Trello or Kanban boards). While relatively simple to learn, it only provides incremental process improvements.
    *   *Being Agile*: Refers to internalizing a collaborative mindset, shared values, trust, transparency, continuous inspection, and adaptation. It results in fundamental organizational culture changes.
    *   *Impact of Agile Transformation* (McKinsey Survey):
        1.  Customer satisfaction increases by 10% to 30%.
        2.  Employee engagement increases by 20% to 30%.
        3.  Operational performance increases by 30% to 50%.
        4.  Financial performance increases by 20% to 30%.
    *   *Critical Elements for Successful Agile*: Focus on values, continuous improvement, empirical decision-making, constant communication, transparency, and collaborative trust.

### 3. Scrum Artifacts
*   **Title & Source File**: *Scrum Artifacts* (Source: `TRAIN_Contoh_Scrum Artifactspdf_Unknown.txt`)
*   **Key Objective & Hypothesis**:
    *   *Objective*: Define the core artifacts within the Scrum framework and highlight how they maximize transparency and maintain a shared focus for the Scrum Team.
*   **Methodology (Data, models, variables used)**:
    *   *Descriptive Model*: Evaluates the three primary artifacts (Product Backlog, Sprint Backlog, and Increment) and links each to its mandatory commitment.
    *   *Examples*: Includes tabular examples of backlog items (with time estimates), sprint tracking, and Definition of Done (DoD) criteria.
*   **Key Findings & Contributions**:
    *   Scrum artifacts are designed to maximize information transparency, enabling continuous inspection and adaptation.
    *   **The Three Artifacts & Commitments**:
        1.  **Product Backlog**: Ordered list of all features, requirements, and fixes needed for the product. Commitment: **Product Goal** (long-term plan).
        2.  **Sprint Backlog**: The selected items for the sprint, plus a plan to build the increment. Commitment: **Sprint Goal** (immediate sprint objective).
        3.  **Increment**: The sum of all completed backlog items during the sprint. Commitment: **Definition of Done (DoD)** (quality threshold).
    *   Work cannot be considered part of an increment unless it fully satisfies the Definition of Done (e.g., demo verified by the Product Owner, code review completed, unit testing passed).

### 4. Proses Pelaksanaan Scrum
*   **Title & Source File**: *Proses Pelaksanaan Scrum* (Source: `TRAIN_Unknown_Proses PelaksanaanScrumpdf_Unknown.txt`)
*   **Key Objective & Hypothesis**:
    *   *Objective*: Outline the execution workflows of the Scrum process, detail team roles, and provide practical tips and tools to support agile collaboration.
*   **Methodology (Data, models, variables used)**:
    *   *Process Workflow*: Splits Scrum execution into team formation and sprint execution.
    *   *Simulation Case Study*: Bank-backed startup developing an integrated financial app (connecting bank accounts, e-wallets, investments, and expenses).
    *   *Software Integration*: Evaluates Trello and Kanban board mapping (To-Do, Doing, Done).
*   **Key Findings & Contributions**:
    *   *Scrum Team Roles*: Product Owner (PO - manages business value, defines backlog), Scrum Master (SM - coaches team, removes impediments), Developers (cross-functional team of 3 to 9 members).
    *   *Epics to User Stories*: Easy ideas (Epics) are broken down into small, developer-manageable requirements (User Stories) to be resolved in Sprints (2 weeks to 1 month).
    *   *Daily Stand-Ups*: 15-minute standing meetings. Harvard Business Review (HBR) research shows that standing meetings increase creativity and engagement compared to sitting down.
    *   *Process Rules*: Avoid major changes to the sprint backlog mid-sprint, establish clear guidelines, enforce punctuality (with minor penalties for lateness), and use Kanban boards for visual tracking.
    *   *Agile Benefits*: Self-organization, minimal documentation overhead, strong communication, and incremental progress delivery.

### 5. Metrik yang Penting bagi Project Manager
*   **Title & Source File**: *Metrik yang Penting bagi Project Manager* (Source: `TRAIN_Unknown_metrik apa saja yang penting PMpdf_Unknown.txt`)
*   **Key Objective & Hypothesis**:
    *   *Objective*: Provide a comprehensive glossary of performance metrics that Project Managers must track to measure project, product, and business health.
*   **Methodology (Data, models, variables used)**:
    *   Categorizes performance metrics into four focus areas: General, Content, Mobile Apps, and Lead Generation sites.
*   **Key Findings & Contributions**:
    *   **General Success Metrics**:
        *   *NPS (Net Promoter Score)*: Integer based on % Promoters (score 9-10) minus % Detractors (score 0-6).
        *   *Revenue & MRR (Monthly Recurring Revenue)*: Tracks sales and monthly recurring financial inflows.
        *   *CPA (Cost Per Acquisition) vs. LTV (Lifetime Value)*: CPA measures customer acquisition cost; LTV measures lifetime customer value. High LTV/CPA ratio indicates profitability.
        *   *Magic Metric*: A unique metric that correlates strongly with long-term retention or conversion (e.g., viewing 10 articles in a month).
    *   **Content Metrics**: Share Rate, Page Views per User, New vs. Returning Visits, Bounce Rate %, Click-Through Rate (CTR), CPM (Cost Per Thousand Page Views), and Email Subscriber Rate %.
    *   **Mobile App Metrics**: App store ratings, downloads, activations, Daily Active Users (DAU), Monthly Active Users (MAU), uninstalls, session length, and session intervals.
    *   **Lead Generation Metrics**: Leads-to-Customers Ratio, Visit-to-Lead %, Form Abandonment Rate, Qualified Leads (e.g., criteria-matched personas), % Qualified Visits, Unsubscribe Rate, and Dwell Time (lamanya waktu di SERP).

### 6. Project Management: The Managerial Process, 7th Edition
*   **Title & Source File**: *Project Management: The Managerial Process, 7th Edition* (Source: `TRAIN_Mcgraw-Hill_Project Management_ The Managerial Process-McGraw-Hill Education pdf_2017.txt`)
*   **Authors**: Erik W. Larson and Clifford F. Gray (2018), published by McGraw-Hill Education.
*   **Key Objective & Hypothesis**:
    *   *Objective*: Provide a realistic, socio-technical view of project management. The authors emphasize that successful project management requires balancing technical tools (WBS, schedules, budgets, risk registers, and status reports) with sociocultural factors (leadership, teamwork, negotiation, politics, and customer expectations).
*   **Methodology (Data, models, variables used)**:
    *   *Textbook Format*: Integrates theory, calculations, exercises, and case studies.
    *   *Quantitative Models*: NPV, payback, multi-weighted scoring, precedence diagramming (AON), Forward/Backward pass algorithms, PERT statistical distributions, time-cost crashing trade-offs, and EVM forecasting.
*   **Key Findings & Contributions**:
    *   *Strategic Alignment*: Projects are the primary vehicle for implementing organizational strategy. Project managers must understand strategy to make appropriate trade-off decisions.
    *   *Defining Scope*: Utilizes a Project Scope Checklist, Work Breakdown Structure (WBS), Organization Breakdown Structure (OBS), and Responsibility Matrices (RM) to align deliverables with organizational divisions.
    *   *Network Computation*: Formalizes Forward and Backward pass calculations to determine activity early and late times, calculate Total Slack ($TS = LS - ES$) and Free Slack ($FS = ES_{\text{successor}} - EF$), and locate the Critical Path.
    *   *EVM Standards*: Establishes standard formulas for cost and schedule performance monitoring (PV, EV, AC, CV, SV, CPI, SPI, PCIB, PCIC, EAC, ETC, TCPI, VAC).
    *   *Agile Integration*: Discusses the integration of traditional CPM with Agile PM (Scrum, Kanban, Extreme Programming) for high-uncertainty project environments.
