# HR Analytics & Employee Attrition Dashboard

An interactive Power BI dashboard created for the **Syntecxhub Data Analytics Internship (Project 2)** to explore employee demographics, compensation slabs, tenure, and key drivers of attrition across departments and job roles.

---

## Project Objectives
* Analyze employee attrition patterns across departments, job roles, and salary brackets.
* Measure core workforce KPIs (`Total Employees`, `Attrition Count`, `Attrition Rate`, `Retention Rate`, and `Avg Monthly Income`).
* Examine the correlation between total working experience, monthly income, and employee attrition.
* Provide interactive department-level filtering to support HR retention decisions.

---

## Dataset & Data Preparation
* **Dataset:** `HR_Analytics.csv` (1,480 raw records across 38 employee attributes).
* **Data Cleaning (Microsoft Excel):**
  * Removed **10 duplicate `EmpID` records** (`RM1461`–`RM1470`), establishing a clean baseline of **1,470 unique employees**.
  * Standardized inconsistent values in `BusinessTravel` (`TravelRarely` → `Travel_Rarely`).
  * Retained blank (`null`) entries in `YearsWithCurrManager` (57 records) so average tenure metrics remain accurate.

---

## Dashboard Overview & Visuals

### 1. Executive KPI Cards
| KPI | Value | DAX Measure |
| :--- | :---: | :--- |
| **Total Employees** | **1,470** | `DISTINCTCOUNT(HR_Analytics[EmpID])` |
| **Attrition Count** | **237** | `CALCULATE(DISTINCTCOUNT(HR_Analytics[EmpID]), HR_Analytics[Attrition] = "Yes")` |
| **Attrition Rate** | **16.12%** | `DIVIDE([Attrition Count], [Total Employees], 0)` |
| **Retention Rate** | **83.88%** | `1 - [Attrition Rate]` |
| **Avg Monthly Income** | **$6,500** | `AVERAGE(HR_Analytics[MonthlyIncome])` |

### 2. Visual Breakdown
* **Attrition Count by Department (Bar Chart):** Compares total employee exits across *Research & Development* (133), *Sales* (92), and *Human Resources* (12).
* **Attrition Count by SalarySlab (Bar Chart):** Highlights attrition concentration across income tiers (*Upto 5k*, *5k-10k*, *10k-15k*, and *15k+*).
* **Attrition Count by JobRole (Bar Chart):** Ranks turnover across all 9 roles, led by *Laboratory Technician* (62), *Sales Executive* (57), *Research Scientist* (47), and *Sales Representative* (33).
* **Total Working Years & Monthly Income Correlation (Scatter Plot):** Plots individual employees (`EmpID`) by experience and salary, highlighting attrition (`Yes` in red vs. `No` in blue).
* **Interactive Department Slicer:** Filters all KPIs and charts dynamically across *Human Resources*, *Research & Development*, and *Sales*.

---

## Key Analytical Insights
* **Early-Career & Lower-Salary Attrition:** Employees in the **Upto 5k** salary slab account for **68.8% of all exits** (163 of 237, a **21.76%** attrition rate), whereas employees earning **15k+** show only a **3.76%** attrition rate.
* **Experience vs. Compensation Trend:** The scatter plot shows a strong positive correlation between `TotalWorkingYears` and `MonthlyIncome`, with red attrition clusters concentrated among employees with under 10 years of experience.
* **Department & Role Hotspots:** While **Research & Development** records the highest absolute exit count (133), **Sales** has the highest departmental attrition rate (**20.63%**), driven heavily by **Sales Representatives** (**39.76%** role attrition) and **Laboratory Technicians** (**23.94%** role attrition).

---

## Tools Used
* **Microsoft Power BI Desktop** — Data modeling, DAX measures, and interactive dashboard design
* **Microsoft Excel** — Data deduplication and value standardization
* **GitHub** — Project documentation and repository hosting

---

## How to Use
1. Download `HR_Analytics_Dashboard.pbix` from this repository.
2. Open the file in **Microsoft Power BI Desktop**.
3. Use the **Department** slicer in the top-right corner or click any bar to cross-filter the dashboard visuals.

---

**Author:** [Bhavana Raj T](https://github.com/bhavanax01)
