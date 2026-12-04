# Hospital Patient Flow and Resource Allocation Decision Support System (St. Jude's Hospital)

**Course:** IST4040A – Decision Support Systems  
**Institution:** United States International University – Africa (USIU-Africa)  

### Group Members
* **Faith Mwaniki** – 671414  
* **Zamzam Abdikadir** – 673135  
* **Istabraq Kulow** – 669569  
* **Brian Mutua** – 672299  

---

## 1. Project Overview
St. Jude's Hospital operates ten clinical departments serving 100,000 patient encounters with an active pool of 500 physicians and 850 inpatient beds. Under its baseline policy, resources are distributed uniformly across all departments (50 doctors per unit) and patients are treated on a first-come, first-served basis regardless of clinical urgency. This rigid approach drives average waiting times above 152 minutes facility-wide and leaves `Critical` triage patients waiting just as long as `Low` severity arrivals.

Following **Herbert Simon’s four-phase decision-making framework** (Intelligence, Design, Choice, and Implementation), this Decision Support System (DSS) integrates **Python**, **Power Query**, **Microsoft Excel Solver (Simplex LP)**, and **Microsoft Power BI** to optimize staffing, fast-track triage lanes, and inpatient bed allocation.

---

## 2. Data Source and Interactive Dashboard
* **Dataset:** Built on the [Hospital Operations Dataset](https://www.kaggle.com/datasets/arsalanjamal002/hospital-operations-dataset) (100,000 patient visit records across 10 clinical departments and 4 triage severity tiers).
* **Live Dashboard:** Explore the [Interactive Power BI Dashboard Visualizations](https://app.powerbi.com/view?r=eyJrIjoiODQ2Y2ViOTUtMTEyYS00YzE5LWIzZjEtNzliMTdlZGE5ZWQ1IiwidCI6IjE2ZDgzZWU2LTI1NGEtNDY5ZC1hNmNjLTU0ZTJjYTIzMTNlNyIsImMiOjh9) directly in your browser (no `.pbix` download required).

---

## 3. Repository Structure
* `data/` – Raw and cleaned patient encounter datasets alongside the Python Jupyter Notebook (`analysis_and_eda.ipynb`) for data validation and exploratory analysis.
* `decision_model/` – Excel workbook (`hospital_resource_decision_model.xlsx`) containing three linear optimization models (`Resource_Optimization`, `Triage_and_Severity`, `Bed_Capacity`) and a two-variable What-If sensitivity table (`Sensitivity`).
* `powerbi/` – Source Power BI Desktop file (`hospital_flow_dashboard.pbix`) featuring three interactive pages: *Executive Overview*, *Detailed Analysis*, and *Decision Support*.
* `presentation/` – Project presentation slides (`Hospital_Patient_Flow_Presentation.pptx`).
* `proposal/` – Initial project proposal document.
* `reports/` – Complete final technical report (`Final_Report_Hospital_Patient_Flow.pdf`).
* `screenshots/` – Step-by-step visual documentation covering Python EDA, Power Query transformations, Excel Solver setups, and Power BI visuals.

---

## 4. Key Analytical & Optimization Results

### Exploratory Data Analysis Takeaways
1. **Uniform Static Staffing:** All ten units operate with 500 active doctors (`20` patients/doctor), keeping departmental wait times between `150.02` and `152.95` minutes.
2. **Triage Queue Bottleneck:** `Critical` (`150.87` mins) and `High` (`152.26` mins) severity arrivals experience the same delays as `Low` severity patients (`152.12` mins), with `80.88%` of all arrivals exceeding the 60-minute critical delay threshold.
3. **Inpatient Bed Pressure:** `Critical` cases account for `4.96%` of arrivals (`4,960` visits) but average `19.94` bed-days (nearly 10× longer than `Low` severity stays at `2.00` days).
4. **Sustained Seven-Day Demand:** Patient arrivals remain steady across all days of the week (`~14,286` visits/day), leaving no weekend lulls to clear backlogs.

### Scenario Evaluation Summary (Simplex LP)

| Evaluation Criteria | Alternative 1: Status Quo (Baseline) | Alternative 2: Budget-Neutral Triage Fast-Track | Alternative 3: Targeted Staff & Bed Expansion |
| :--- | :---: | :---: | :---: |
| **Acuity-Weighted Dept Wait Time (Mins)** | 152.15 | 152.15 (Unchanged) | **116.15** (-23.7%) |
| **Risk-Weighted Triage Wait Time (Mins)** | 151.63 | **110.70** | **110.70** |
| **Critical Triage Wait Time (Mins)** | 150.87 | **44.62** (-70.4%) | **44.62** (-70.4%) |
| **Effective Facility Bed Occupancy (%)** | 86.30% | 86.30% | **83.31%** (<85% Target) |
| **Annual Operating & Expansion Cost ($)** | $61,275,000 | **$61,275,000** ($0 Extra) | $85,230,000 (Full Staff) / $61,321,500 (Bed-Only) |

### Recommended Phased Strategy
* **Phase 1 (Immediate):** Implement **Alternative 2 (Budget-Neutral Triage Fast-Track)** by dedicating 250 physicians to `Critical` arrivals and 150 to `High` severity cases, cutting life-threatening delays by **70.4%** with zero payroll increase.
* **Phase 2 (Short-Term):** Add **31 targeted surge beds** (`7` High, `14` Medium, `10` Low) for **$46,500** annually to reduce facility occupancy to **83.31%** without requiring an immediate $23.96M full-staff expansion.

