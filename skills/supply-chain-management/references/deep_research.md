# Deep Research: Supply Chain Management

## Domain Synthesis & Literature Overview
This research guide aggregates the mathematical frameworks, core models, standard code workflows, and empirical literature for **Supply Chain Management** based on a subset of matching library volumes.

---

## Core Theoretical Frameworks
- SCOR Model (Supply Chain Operations Reference): Standard framework linking process steps (Plan, Source, Make, Deliver, Return, Enable) to performance metrics.
- Bullwhip Effect: Phenomenon where order variability amplifies as it travels up the supply chain.
- Just-In-Time (JIT) / Lean: Operations philosophy focusing on minimizing waste, reducing lead times, and maintaining low inventory levels.
- Reverse Logistics: Process of planning, implementing, and controlling the efficient flow of materials and products from the point of consumption back to the point of origin.

---

## Key Mathematical Formulas & Equations
- Extracted formula: `Similar to Equations (1)-(3), Equation (4) is convex since d2=dT2TCUp ¼ 2Kp=T3 8`
- Extracted formula: `K0:5l ¼ min 0:174371=0:19242; 0:633708=0:593797; 0:191921=0:175022`
- Extracted formula: `Equation (3) is convex since ðd2=dT2ÞTCUrm ¼ 2ðKrm=T3Þ 8 T40 since Krm40.`
- Economic Order Quantity (EOQ): \(EOQ = \sqrt{\frac{2DS}{H}}\), where \(D\) is annual demand, \(S\) is setup cost, and \(H\) is holding cost per unit.
- Extracted formula: `Production Management, Vol. 36 Iss 2 pp. 220-238 <a href="https://doi.org/10.1108/`
- Reorder Point (ROP): \(ROP = d \times L + SS\), where \(d\) is daily demand, \(L\) is lead time, and \(SS\) is safety stock.

---
- Extracted formula: `Journal of Modelling in Management, Vol. 11 Iss 4 pp. 932-948 <a href="https://doi.org/10.1108/`
- Extracted formula: `Journal of Logistics Management, Vol. 28 Iss 1 pp. 127-149 <a href="https://doi.org/10.1108/`
- Extracted formula: `href="https://doi.org/10.1108/IJLM-06-2012-0045">https://doi.org/10.1108/IJLM-06-2012-0045</a>`
- Extracted formula: `of Physical Distribution &amp; Logistics Management, Vol. 32 Iss 3 pp. 203-222 <a href="https://`

## Discovered Terminology & Definitions
- **Definition:** Such a shift denotes the importance some scholars pay on the
- **Definition:** (2009) and refers to uniquely identifiable objects (things) and their virtual representations in
- **Definition:** The illustration represents Steps 4-7 of FAHP procedure
- **Definition:** ij is defined as the grey number for a specialist p, who will evaluate the impact of
- **Definition:** which aij represents each element of the average matrix:
- **Definition:** the Table in Figure 9 represents the 24 activities
- **Definition:** individual products, the supply chain model represents the majority of products using
- **Definition:** performance assessment typically refers to the definition of performance metrics and

---
- **Definition:** the real motivation refers to the enterprise responsibility to society (companies A, H and J)
- **Definition:** road freight dominates, as it represents the primary method of transport compared to

## Reference Code Workflows
```python
# Python implementation of Economic Order Quantity (EOQ)
import math
def calculate_eoq(demand, setup_cost, holding_cost):
    return math.sqrt((2 * demand * setup_cost) / holding_cost)
```

---

## Domain Bibliography & Sources
Below are the key source materials in your library that fall under this domain, including short summaries and metadata:

#### BOOKS_Examining_CO2e reduction within the German logistics sector 54-84pdf_Unknown.pdf (0.29 MB)
> The International Journal of Logistics Management Examining CO2e reduction within the German logistics sector Jens Tacken, Vasco Sanchez Rodrigues, Robert Mason, Article information To cite this document Jens Tacken, Vasco Sanchez Rodrigues, Robert Mason, (2014) Examining CO2e reduction within the German logistics sector, The International Jour...

#### BOOKS_An_ISM-based approach analyzing interactions among variables of reverse logistics i_Unknown.pdf (0.21 MB)
> Journal of Modelling in Management An ISM-based approach analyzing interactions among variables of reverse logistics in automobile industries V. Ravi, Ravi Shankar, Article information To cite this document V. Ravi, Ravi Shankar, (2017) An ISM-based approach analyzing interactions among variables of reverse logistics in automobile industries, J...

#### Operations Management Sustainability and Supply Chain Management 12th Edition.pdf (34.6 MB)
> OPER ATIONS MANAGEMENT Sustainability and Supply Chain Management TWELFTH EDITION JAY HEIZER  BARRY RENDER  CHUCK MUNSON O P E R A T I O N S MANAGEMENT Sustainability and Supply Chain Management This page intentionally left blank T W E L F T H E D I T I O N O P E R A T I O N S MANAGEMENT Sustainability and Supply Chain Managemen...

#### Day1-W01-ch01-Introduction to Operations Management-student.pdf (1.77 MB)
> Elliot Simangunsong, Ph.D. Dip.SCM(ITC) CERTIFICATE OF BUSINESS MANAGEMENT Operations Management elliotpmbs.ac.id o Ph.D in Management Science (LUMS-United Kingdom) o Associate Professor Business Simulation, Operations Management and Supply Chain Management o Head of Doctoral Program in Management  Entrepreneurship Universitas Prasetiya Mulya...

#### Day8-CBM Operations Management  Quality Management.pdf (1.31 MB)
> Copyright  2016, 2013, 2010 Pearson Education, Inc. All Rights Reserved CBM Operations Management Quality Management Nugroho Suryo, PhD Copyright  2016, 2013, 2010 Pearson Education, Inc. All Rights Reserved What is Quality (1)  Perceived quality is governed by the magnitude and direction of the gap between customers expectations and their pe...

#### Day15-Supply Chain.pdf (1.16 MB)
> Supply Chain Management Operations Management, Thirteenth Edition, Global Edition Principles of Operations Management, Eleventh Edition PowerPoint slides by Jeff Heyl Certificate Business Management Deva Dharmapuspa July 2022 Learning Objectives 11.1 Explain the strategic importance of the supply chain 11.2 Identify six sourcing strategies 11.3...

#### IoT-based framework for performance measurement A real-time supply chain decision alignment ( pp. 688-712 ).pdf (0.69 MB)
> Industrial Management  Data Systems IoT-based framework for performance measurement A real-time supply chain decision alignment Mahdi Rezaei, Mohsen Akbarpour Shirazi, Behrooz Karimi, Article information To cite this document Mahdi Rezaei, Mohsen Akbarpour Shirazi, Behrooz Karimi, (2017) IoT-based framework for performance measurement A real-...

#### Logistics and supply chain education and jobs a study of UK markets (537-552).pdf (0.66 MB)
> The International Journal of Logistics Management Logistics and supply chain education and jobs a study of UK markets Chee Yew Wong, David B. Grant, Barbara Allan, Inga Jasiuvian, Article information To cite this document Chee Yew Wong, David B. Grant, Barbara Allan, Inga Jasiuvian, (2014) Logistics and supply chain education and jobs a study...

#### Configuration of supply chain integration and delivery performance, Unitary structure model and fuzzy approach.pdf (0.59 MB)
> Journal of Modelling in Management Configuration of supply chain integration and delivery performance Unitary structure model and fuzzy approach Premaratne Samaranayake, Tritos Laosirihongthong, Article information To cite this document Premaratne Samaranayake, Tritos Laosirihongthong, (2016) Configuration of supply chain integration and delive...

#### 4th party logistics service providers and industrial cluster competitiveness Collaborative operational capabilities framework ( pp. 1303-1330  ).pdf (0.57 MB)
> Industrial Management  Data Systems 4th party logistics service providers and industrial cluster competitiveness Collaborative operational capabilities framework Nachiappan Subramanian, Angappa Gunasekaran, Thanos Papadopoulos, Pie Nie, Article information To cite this document Nachiappan Subramanian, Angappa Gunasekaran, Thanos Papadopoulos, P...

#### Logistics activities in supply chain business process A conceptual framework to guide their implementation (6-30).pdf (0.52 MB)
> The International Journal of Logistics Management Logistics activities in supply chain business process A conceptual framework to guide their implementation Márcia Maria Penteado Marchesini, Rosane Lúcia Chicarelli Alcântara, Article information To cite this document Márcia Maria Penteado Marchesini, Rosane Lúcia Chicarelli Alcântara, (2016) Lo...

#### Key factors for the adoption of RFID in the logistics industry in Taiwan (61-81).pdf (0.51 MB)
> The International Journal of Logistics Management Key factors for the adoption of RFID in the logistics industry in Taiwan Hsin-Pin Fu, Tien-Hsiang Chang, Arthur Lin, Zi-Jun Du, Kuei-Ying Hsu, Article information To cite this document Hsin-Pin Fu, Tien-Hsiang Chang, Arthur Lin, Zi-Jun Du, Kuei-Ying Hsu, (2015) Key factors for the adoption of RFI...

#### A grey DEMATEL approach to develop third-party logistics provider selection criteria ( pp. 690-722 ).pdf (0.46 MB)
> Industrial Management  Data Systems A grey DEMATEL approach to develop third-party logistics provider selection criteria Kannan Govindan, Roohollah Khodaverdi, Amin Vafadarnikjoo, Article information To cite this document Kannan Govindan, Roohollah Khodaverdi, Amin Vafadarnikjoo, (2016) A grey DEMATEL approach to develop third-party logistics p...

#### A reverse logistics inventory model for plastic bottles (315-333).pdf (0.39 MB)
> The International Journal of Logistics Management A reverse logistics inventory model for plastic bottles Nouri Matar, Mohamad Y. Jaber, Cory Searcy, Article information To cite this document Nouri Matar, Mohamad Y. Jaber, Cory Searcy, (2014) A reverse logistics inventory model for plastic bottles, The International Journal of Logistics Managem...


