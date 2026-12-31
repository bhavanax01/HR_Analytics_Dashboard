# HR Analytics & Employee Attrition Dashboard

An interactive Power BI dashboard built for the **Syntecxhub Data Analytics Internship (Project 2)** to analyze employee demographics, compensation, tenure, and key drivers of attrition across departments and job roles.

---

## Project Objectives
* Analyze employee distribution across salary slabs, departments, and experience levels.
* Identify patterns and high-risk segments driving employee attrition.
* Perform correlation analysis between working experience, monthly income, and attrition.
* Build core HR KPIs (`Total Employees`, `Attrition Count`, `Attrition Rate`, `Retention Rate`, `Avg Monthly Income`) for workforce decision-making.

---

## Dataset & Data Preparation
* **Source File:** `HR_Analytics.csv` (1,480 raw records across 38 employee attributes).
* **Data Cleaning Steps:**
  * Removed **10 duplicate `EmpID` records** (`RM1461`–`RM1470`), establishing a clean baseline of **1,470 unique employees**.
  * Standardized inconsistent categorical values in `BusinessTravel` (`TravelRarely` → `Travel_Rarely`).
  * Preserved `null` entries in `YearsWithCurrManager` (57 rows) so average tenure calculations remain unbiased.

---

## Key KPIs & DAX Measures
| Metric | Value | DAX Formula |
| :--- | :---: | :--- |
| **Total Employees** | **1,470** | `DISTINCTCOUNT(HR_Analytics[EmpID])` |
| **Attrition Count** | **237** | `CALCULATE(DISTINCTCOUNT(HR_Analytics[EmpID]), HR_Analytics[Attrition] = "Yes")` |
| **Attrition Rate** | **16.12%** | `DIVIDE([Attrition Count], [Total Employees], 0)` |
| **Retention Rate** | **83.88%** | `1 - [Attrition Rate]` |
| **Avg Monthly Income** | **$6,503** | `AVERAGE(HR_Analytics[MonthlyIncome])` |

---

## Key Insights from the Analysis
* **Compensation & Early-Career Risk:** Employees in the **Upto 5k** salary slab account for **68.8% of all attrition** (163 out of 237 exits, a **21.76%** attrition rate), whereas employees earning **15k+** have only a **3.76%** attrition rate.
* **Experience vs. Income Correlation:** Scatter plot analysis confirms a strong positive correlation between `TotalWorkingYears` and `MonthlyIncome`, with attrition heavily concentrated among employees with fewer than 10 years of total experience.
* **Department Breakdown:**
  * **Research & Development:** 133 exits out of 961 employees (**13.84%** attrition rate) — highest volume of exits.
  * **Sales:** 92 exits out of 446 employees (**20.63%** attrition rate) — highest departmental attrition rate.
  * **Human Resources:** 12 exits out of 63 employees (**19.05%** attrition rate).
* **High-Attrition Roles:** **Sales Representatives** experience the highest turnover rate at **39.76%** (33 of 83), followed by **Laboratory Technicians** at **23.94%** (62 of 259) and **Human Resources** roles at **23.08%** (12 of 52).
* **Overtime Impact:** Employees working overtime leave at nearly triple the rate (**30.53%**, 127 of 416) compared to non-overtime staff (**10.44%**, 110 of 1,054).

---

## Tools & Technologies
* **Microsoft Power BI Desktop** (Data Modeling, DAX Measures, Interactive Visuals)
* **Microsoft Excel** (Deduplication & Data Standardization)
* **Git & GitHub** (Version Control & Project Hosting)

---

## How to View the Dashboard
1. Download `HR_Analytics_Dashboard.pbix` from this repository.
2. Open the file using **Microsoft Power BI Desktop**.
3. Use the interactive visuals and filters to explore attrition across departments, salary slabs, and experience tiers.

---

**Author:** [Bhavana Raj T](https://github.com/bhavanax01)
