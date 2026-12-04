# Hospital Patient Flow & Resource Allocation DSS: St. Jude's Hospital
 
**Group Members:** Faith Mwaniki (671414) | Zamzam Abdikadir (673135) | Istabraq Kulow (669569) | Brian Mutua (672299)

## Problem Statement
St. Jude's Hospital runs ten clinical departments with 500 active doctors and 850 inpatient beds, yet patient waiting times average over 152 minutes across the facility. Under its current policy, every department receives the exact same staffing allocation regardless of clinical urgency, and patients are seen on a first-come, first-served basis. As a result, life-threatening `Critical` patients wait just as long as routine `Low` severity visits, while long inpatient stays create bed congestion in acute wards.

## Dataset
The analysis uses the [Hospital Operations Dataset](https://www.kaggle.com/datasets/arsalanjamal002/hospital-operations-dataset), which contains 100,000 patient visit records across ten departments (`ICU`, `Emergency`, `Cardiology`, `Neurology`, `Oncology`, `General Surgery`, `Orthopedics`, `Pediatrics`, `Gynecology`, and `Dermatology`) and four triage severity levels (`Critical`, `High`, `Medium`, and `Low`).
 which contains 100,000 patient visit records across ten departments (`ICU`, `Emergency`, `Cardiology`, `Neurology`, `Oncology`, `General Surgery`, `Orthopedics`, `Pediatrics`, `Gynecology`, and `Dermatology`) and four triage severity levels (`Critical`, `High`, `Medium`, and `Low`). Each record tracks arrival and discharge dates, waiting duration, length of stay, attending physician, treatment cost, readmission status, and clinical outcome.

## Methodology
Following Herbert Simon's decision-making phases (Intelligence, Design, Choice, and Implementation), the project links four tools into a single workflow:

* **Python & Power Query:** Audited all 100,000 rows for completeness and date accuracy, engineered delay tiers (`normal`, `delayed`, `critical`), and grouped the records into compact departmental, triage, and ward summary tables.
* **Excel Solver (Simplex LP) & What-If Analysis:** Built three linear optimization models to test physician reallocation, fast-track triage lanes, and ward bed expansion under budget and occupancy caps, followed by a two-variable sensitivity table testing arrival surges (`-10%` to `+20%`) against staffing levels (`450` to `700` doctors).
* **Power BI Dashboard:** Designed a three-page interactive dashboard (*Executive Overview*, *Detailed Analysis*, and *Decision Support*) so hospital managers can filter bottlenecks and compare optimization scenarios without touching spreadsheets. [Power BI Dashboard Visualizations](https://app.powerbi.com/view?r=eyJrIjoiODQ2Y2ViOTUtMTEyYS00YzE5LWIzZjEtNzliMTdlZGE5ZWQ1IiwidCI6IjE2ZDgzZWU2LTI1NGEtNDY5ZC1hNmNjLTU0ZTJjYTIzMTNlNyIsImMiOjh9
) 

## Key Findings
* **Flat Staffing Bottleneck:** Every department operates with 500 active doctors (20 patients per doctor), leaving wait times stuck between `150.02` and `152.95` minutes across all units.
* **No Triage Prioritization:** `Critical` (`150.87` mins) and `High` (`152.26` mins) severity arrivals wait virtually the same duration as `Low` severity patients (`152.12` mins), with `80.88%` of all visits exceeding the 60-minute delay threshold.
* **Critical Care Bed Strain:** While `Critical` patients make up only `4.96%` of arrivals, their `19.94`-day average stay is nearly ten times longer than `Low` severity stays (`2.00` days), driving overall bed occupancy to `86.30%`.
* **Consistent Daily Demand:** Admissions average roughly `14,286` visits per day across all seven days of the week, leaving no quiet weekend lulls to clear backlogs.

## Recommendations & Conclusion
A phased hybrid strategy gives St. Jude's Hospital the strongest clinical improvement without unnecessary upfront payroll expansion:

1. **Immediate (Months 1–2):** Roll out budget-neutral triage fast-track lanes (`250` doctors for `Critical`, `150` for `High`, `50` for `Medium`, `50` for `Low`). This cuts `Critical` wait times by **70.4%** (down to `44.62` minutes) with **$0** added to the `$61.28M` baseline budget.
2. **Short-Term (Months 3–6):** Add **31 targeted surge beds** (`7` High, `14` Medium, `10` Low) for **$46,500** annually to bring facility bed occupancy safely down from `86.30%` to `83.31%` (below the `85%` overcrowding threshold).

Overall, pairing data profiling with linear optimization and interactive visual reporting replaces static guesswork with a practical planning tool that cuts urgent delays and prepares the hospital for seasonal patient surges.
