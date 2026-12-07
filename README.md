# HR Analytics Dashboard (Power BI)

An interactive Power BI dashboard that looks at **employee attrition**: who is leaving the company, and what they have in common.

I built this to practise the full analyst workflow: cleaning raw HR data, modelling it, writing DAX measures, and turning it into a one-page report an HR manager could actually use.

![HR Analytics Dashboard](images/dashboard.png)

---

## What is "attrition"?

**Attrition** means employees leaving the company (resigning or otherwise moving on).
**Attrition rate** = employees who left ÷ total employees.

High attrition is expensive. Every person who leaves has to be replaced, trained, and brought up to speed. The aim of this dashboard is to show *where* people are leaving so HR knows where to focus.

---

## Project files

| File / folder | What it is |
|---|---|
| `HR Analytics Dashboard Power BI.pbix` | The Power BI report. Open it with Power BI Desktop. |
| `HR Analytics Dashboard using Power BI.pdf` | A PDF export of the dashboard, for anyone without Power BI. |
| `images/dashboard.png` | Screenshot used in this README. |
| `DATA/HR_Analytics Data.csv` | The original raw dataset (1,480 rows, 38 columns). |
| `DATA/HR_Analytics_Data_Cleaned.csv` | Cleaned version (1,470 rows). See *Data cleaning* below. |
| `READ ME.docx` | My original project notes in Word format. |

---

## Tools used

- **Power BI Desktop**: report and visuals
- **Power Query**: cleaning and shaping the data
- **DAX**: measures such as attrition count, attrition rate and averages
- **CSV**: data source

---

## Dataset at a glance

Each row is one employee. Some of the most useful columns:

| Column | Meaning |
|---|---|
| `EmpID` | Unique employee ID |
| `Attrition` | `Yes` if the employee left, `No` if they stayed |
| `Age`, `AgeGroup` | Age and age band (18-25, 26-35, …) |
| `Department`, `JobRole` | Where they work and what they do |
| `MonthlyIncome`, `SalarySlab` | Monthly salary and salary band (Upto 5k, 5k-10k, …) |
| `EducationField` | Background (Life Sciences, Medical, Marketing, …) |
| `JobSatisfaction` | 1 = Low, 2 = Medium, 3 = High, 4 = Very High |
| `OverTime` | Whether the employee works overtime |
| `YearsAtCompany` | Tenure in years |

---

## Key numbers (from the cleaned data)

| KPI | Value |
|---|---|
| Total employees | **1,470** |
| Employees who left | **237** |
| Attrition rate | **16.1%** |
| Average age | **37** |
| Average monthly salary | **6.5K** |
| Average years at company | **7** |

---

## What the dashboard shows

- **KPI cards**: headcount, attrition, attrition rate, average age, salary and tenure
- **Department slicer**: filter everything by HR, R&D or Sales
- **Attrition by Gender, Education, Age, Salary band, Job Role and Years at Company**
- **Job Role × Job Satisfaction matrix**: how many leavers each role had at each satisfaction level (1–4)

---

## Insights

Looking at both the **number** of leavers and the **rate** (the share of each group that left):

1. **Salary matters most.** 163 of the 237 leavers earned under 5K a month. That band has a 21.8% attrition rate, against 3.8% for people earning above 15K.
2. **Young employees leave the most.** The 26-35 group has the most leavers (116), but the 18-25 group has the highest *rate*: more than 1 in 3 (35.8%) left.
3. **Overtime is a big warning sign.** 30.5% of people working overtime left, compared with 10.4% of those who don't.
4. **Job roles.** Laboratory Technicians (62) and Sales Executives (57) have the most leavers. By rate, **Sales Representatives** are highest: 39.8% of them left.
5. **Departments.** Sales has the highest attrition rate (20.6%), followed by HR (19.0%) and R&D (13.8%).
6. **Education.** Life Sciences and Medical have the most leavers, but mainly because they are the largest groups. By rate, HR (25.9%), Technical Degree (24.2%) and Marketing (22.0%) backgrounds are higher.

### Suggestions for HR

- Review pay for the **Upto 5k** band, especially entry-level and lab or sales roles.
- Watch **overtime** levels. They are strongly linked to people leaving.
- Build onboarding, mentoring and growth paths for employees in their **first few years** and the **18-35** age range.
- Run stay interviews with **Sales Representatives** and **Laboratory Technicians**.

---

## Data cleaning

While checking the raw file I found a few problems and fixed them in `DATA/HR_Analytics_Data_Cleaned.csv`. The original file is kept unchanged.

| Issue | Fix |
|---|---|
| 10 duplicate employees (`EmpID` repeated: 7 exact copies, 3 with a different `YearsWithCurrManager`) | Kept the first row for each `EmpID` → 1,470 unique employees |
| `BusinessTravel` had 7 rows spelled `TravelRarely` | Changed to `Travel_Rarely` so it groups correctly |
| `YearsWithCurrManager` is blank for 57 employees | Left blank (the dashboard doesn't use this column) |
| `EmployeeCount`, `Over18`, `StandardHours` have the same value in every row | Kept for compatibility. They add no information to the analysis. |

### Known issues in the current `.pbix` (to fix in Power BI Desktop)

- **Employee count shows 1,473, not 1,470.** The report still reads the raw file, and 3 duplicate IDs got through.
  *Fix:* point the data source to `HR_Analytics_Data_Cleaned.csv`, or in Power Query select `EmpID` → *Remove Duplicates*.
- **Attrition by Gender shows 140 + 79 = 219, but total attrition is 237.** The correct split is **150 male / 87 female**. The visual probably has a filter or uses a different measure. Check the *Filters* pane on that visual.
- Donut chart labels are cut off (`48.9…`). Widen the visuals or show the percentage only.
- The matrix headers `1 2 3 4` are **Job Satisfaction** levels. Renaming them to Low / Medium / High / Very High would make the table clearer.
- `Avg Year` could be renamed to `Avg Years at Company`.

---

## How to open it

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows).
2. Clone or download this repository.
3. Open `HR Analytics Dashboard Power BI.pbix`.
4. If Power BI can't find the data, go to **Transform data → Data source settings** and point it to the CSV in the `DATA` folder.

No Power BI? Open the PDF or look at the screenshot above.

---

## Author

**Surya Pavan Karri**
Aspiring Data Analyst | Power BI | SQL | Excel
GitHub: [SuryapavanKarri](https://github.com/SuryapavanKarri)
