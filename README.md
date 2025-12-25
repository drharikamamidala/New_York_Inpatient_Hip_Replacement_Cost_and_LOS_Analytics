# 🏥 New York Inpatient Hip Replacement Cost & LOS Analytics

## 📌 Project Description

Analyzed **26,594 New York inpatient total hip replacement discharges** to identify key drivers of **length of stay (LOS), hospital cost variation, and severity-adjusted utilization**, supporting operational efficiency and value-based care decisions.

---

## 📊 Dataset Details

- **Source:** New York State Inpatient Discharge Data
- **Records:** 26,594 inpatient total hip replacement cases
- **Key Attributes:**
  - Facility & Health Service Area
  - APR-DRG Severity of Illness & Risk of Mortality
  - Length of Stay (LOS)
  - Estimated Cost, Charges
  - Patient Demographics & Disposition

---

## 🔍 Key Findings (Data-Driven Impact)

1. **APR-DRG severity is the dominant driver of cost and LOS**

   - _Extreme severity_ cases averaged **12.66 LOS days** and **$63,485 cost**, versus _Moderate_ cases at **2.68 days** and **$20,640**, validating severity-adjusted utilization risk.
   - ![Surgical Severity Analysis](./screenshots/surgical_severity_analysis.png)

2. **Large inter-hospital cost variation at comparable LOS levels**

   - Hospitals with ~2–3 day LOS showed **>$40K variation in average cost**, indicating pricing inefficiencies and reimbursement risk beyond clinical factors.
   - ![Performance Benchmarking](./screenshots/performance_benchmarking.png)

3. **Operational scale and geography influence efficiency**
   - High-volume surgical programs (≥600 cases) demonstrated **lower LOS with controlled costs**, while NYC and Long Island consistently exhibited higher average costs.
   - ![Cost & LOS Drivers](./screenshots/cost_and_los_drivers.png)

---

## 📈 Exploratory Analysis (TL;DR)

- **System-Wide Benchmarks**

  - Avg LOS: **2.65 days**
  - Avg Cost per Discharge: **$20.9K**
  - Avg Charge per Discharge: **$59.5K**
  - Cost-to-Charge Ratio: **~2.8×**
  - ![Executive Overview](./screenshots/executive_overview.png)

- **Patient Demographics**

  - Majority of utilization from **Age 50+**, with slightly higher LOS among female patients.
  - ![LOS by Patient Demographics](./screenshots/los_by_patient_demographics.png)

- **Hospital Volume & Efficiency**

  - Higher discharge volume correlated with **better LOS efficiency**, but not consistently lower cost.
  - ![Hospital Volume & Efficiency](./screenshots/hospital_volume_and_efficiency_overview.png)

- **Facility-Level Cost Outliers**
  - Identified hospitals with **high cost despite average LOS**, highlighting optimization opportunities.
  - ![Hospital Cost Comparison](./screenshots/hospital_cost_comparison.png)

---

## 🧮 DAX Measures

## Total Discharges

                        Total Discharges = COUNTROWS(hospital_discharges)

Counts the total number of hospital discharges.

## Total Hospitals

                        Total Hospitals = DISTINCTCOUNT(hospital_discharges[facility_id])

Counts the total number of distinct hospitals represented in the dataset.

## Average Cost per Discharge

                        Average Cost Per Discharge = DIVIDE(SUM(hospital_discharges[total_costs]),[Total Discharges])

Computes the average cost per discharge by dividing the total costs of hospital discharges by the total number of discharges.

## Average LOS Days

                        Average LOS Days = AVERAGE(hospital_discharges[length_of_stay])

Computes the average length of stay (LOS) days for patients across all facilities.

## % Var Average Cost per Discharge

                        % Var Average Cost per Discharge =
                                                          DIVIDE(
                                                              ([Average Cost Per Discharge]-[Average Cost per Discharge ALL]),
                                                              [Average Cost per Discharge ALL]
                                                          )

Calculates the percentage variation in the average cost per discharge compared to the overall average cost per discharge across all facilities.

## % Var Average LOS Days

                        % Var Average LOS Days =
                                                DIVIDE(
                                                    ([Average LOS Days]-[Average LOS Days ALL]),
                                                    [Average LOS Days ALL]
                                                )

Calculates the percentage variation in the average length of stay (LOS) days compared to the overall average LOS days across all facilities.
