# Decarbonizing Corporate Travel using Celonis Process Intelligence

**Summer Analytics 2026 | Sustainability Capstone**

Celonis process mining analysis of 65,289 corporate trips to identify travel emission hotspots and recommend actions to support Net Zero 2030.

---

## Table of Contents
- [Problem Statement](#problem-statement)
- [Objectives](#objectives)
- [Dataset](#dataset)
- [Approach](#approach)
- [Dashboards](#dashboards)
- [Key Findings](#key-findings)
- [Recommendations](#recommendations)
- [Illustrative Impact Scenario](#illustrative-impact-scenario)
- [Tools Used](#tools-used)
- [Limitations](#limitations)
- [Future Scope](#future-scope)
- [Repository Contents](#repository-contents)
- [Author](#author)

---

## Problem Statement

Corporate travel creates significant operating costs and CO₂ emissions. Organizations need better visibility into how and why employees travel in order to reduce emissions, improve policy compliance, and support their sustainability goals.

## Objectives

- Analyse corporate travel emissions
- Identify high-emission countries and business units
- Detect high-carbon and out-of-policy trips
- Analyse the end-to-end travel approval process using process mining
- Recommend actions to reduce emissions and improve process efficiency

**Expected outcome:** an interactive executive dashboard, a process flow analysis, and sustainability recommendations.

---

## Dataset

The dataset contains the travel request and approval workflow of a company, together with trip and emissions details.

| Statistic | Value |
|---|---|
| Total trips | 65,289 |
| Departure countries | 9 |
| Business units | 11 |
| Travel purposes | 4 |
| Transport modes | 8 |
| Process activities | 11 |

**What it covers:** travel request creation and approval, manager and executive approvals, transport mode selection (air, rail, etc.), departure and arrival locations, business unit and traveller details, purpose of travel, travel cost and expense reimbursement, CO₂ emissions per trip, and activity timestamps used as the process mining event log.

**Standard process flow:**

Travel Request → Approval → Booking → Travel → Expense Reimbursement

> The raw dataset is not included in this repository.

---

## Approach

1. **Business understanding:** studied the corporate travel workflow, identified sustainability challenges, and defined project objectives and KPIs.
2. **Data collection:** loaded the event log, trip data, and event attributes into Celonis and checked data quality and structure.
3. **Process modelling:** prepared the event log for process mining and analysed the travel workflow using Celonis Process Intelligence.
4. **Process mining analysis:** analysed the end-to-end process using Process Explorer, Variant Explorer, Case Explorer, and Throughput Time analysis to find bottlenecks and inefficiencies.
5. **Dashboard development:** designed an Executive Dashboard, Regional Benchmarking dashboards, and Process Mining dashboards with interactive filters and KPI cards.
6. **Insights and recommendations:** identified emission hotspots, compared business units and travel purposes, and proposed actions to support the Net Zero 2030 goal.

---

## Dashboards

### Executive Dashboard
KPI cards (total trips, total CO₂, total travel cost, average CO₂ per trip), CO₂ emissions by departure country, and CO₂ emissions by travel purpose, with filters for country, business unit, purpose, transport mode, high-carbon, and out-of-policy trips.

![Executive Dashboard](docs/screenshots/01_executive_dashboard.png)

### Regional Analysis
Emission hotspots by business unit and transport mode, plus the share of high-carbon and out-of-policy trips.

![Regional Analysis](docs/screenshots/02_regional_analysis.png)

### Process Flow
Process Explorer and Variant Explorer showing the end-to-end travel approval process.

![Process Flow](docs/screenshots/03_process_flow.png)

### Performance Analysis
Case Explorer and Throughput Time Explorer showing how long individual cases take.

![Performance Analysis](docs/screenshots/04_performance_analysis.png)

---

## Key Findings

> Figures marked with **~** were read from chart bars in the dashboard screenshots and are approximate. Figures without **~** were shown directly on the dashboard.

**Emissions overview**
- Corporate travel generated **178.09M kg CO₂e** across **65,289 trips**, with a total travel cost of about **$140M** and an average of about **2,728 kg CO₂e per trip**.

**Where emissions come from**
- **Country:** Australia is the largest source (~90M kg, **~50%** of the total), followed by Brazil (~40M kg, **~22%**) and China (~28M kg, **~15%**). These three countries together account for roughly **~88%** of all travel emissions.
- **Purpose:** Customer visits account for the largest share of emissions, followed by conferences and exhibitions.
- **Business unit:** Sales has the highest emissions.
- **Transport mode:** Air travel dominates CO₂ output.
- **Compliance:** High-carbon trips remain significant, and policy compliance can be improved.

**Process findings**
- Most trips follow the standard 11-step path from travel request through approval, booking, travel, and expense reimbursement.
- Some cases deviate from the standard path, for example cases that include a trip extension, or cases that end before expense reimbursement.
- Case throughput time was **16.9 days on average** (median 18.8 days, maximum 37.9 days), as shown in the Throughput Time Explorer.

---

## Recommendations

| Recommendation | What it means |
|---|---|
| **Monitor emissions continuously** | Use dashboards to track emissions and policy compliance, and review KPIs regularly to spot hotspots. |
| **Focus on high-impact areas** | Prioritize the departments, travel purposes, and regions with the highest emissions, and set department-level reduction targets. |
| **Promote sustainable travel** | Encourage rail or other low-carbon options for short-distance trips. |
| **Increase virtual collaboration** | Replace non-essential trips with virtual meetings and support hybrid work practices. |
| **Strengthen policy compliance** | Enforce stricter approval for out-of-policy and high-carbon trips, and improve employee awareness. |
| **Drive Net Zero 2030 goals** | Build sustainability metrics into travel planning and decision-making. |

---

## Illustrative Impact Scenario

This is an **example calculation, not a measured result.** Because Australia accounts for roughly half of all emissions (~90M kg), even a modest reduction there has a large effect:

> A 10% reduction in emissions from Australian departures would save about **9M kg CO₂e**, roughly **5%** of the total 178M kg.

This shows why prioritizing the highest-emitting regions is the most effective place to start.

---

## Tools Used

- **Celonis Process Intelligence:** Knowledge Model, Process Explorer, Variant Explorer, Case Explorer, Throughput Time Explorer, dashboards
- **Process mining** on an event log of travel activities with timestamps

---

## Limitations

- This was a course project (Summer Analytics 2026) using a provided dataset.
- The Celonis workspace is no longer accessible, so the figures in this repository come from the dashboard screenshots in the presentation. Values marked **~** are approximate readings from charts.
- Business impact statements describe *potential*, not measured, savings.
- Transport modes appear as IDs in the source data, so some charts show codes instead of names.

---

## Future Scope

- AI-based recommendations of the most sustainable travel option
- Real-time ERP integration (for example SAP or Concur) with Celonis
- Predictive carbon forecasting from historical travel data
- Automated sustainability and ESG reporting
- An executive mobile dashboard
- Smart approval workflows that flag high-carbon or out-of-policy requests automatically

---

## Repository Contents

```
├── README.md
└── docs/
    ├── Hansika_Capstone_SA.pdf
    └── screenshots/
        ├── 01_executive_dashboard.png
        ├── 02_regional_analysis.png
        ├── 03_process_flow.png
        └── 04_performance_analysis.png
```

---

## Author

**Bollu Hansika**
B.Tech Mathematics and Computing, National Institute of Technology Warangal

- GitHub: @Kernelcraftt
- LinkedIn: https://www.linkedin.com/in/hansika-bollu-b2b0b6377

