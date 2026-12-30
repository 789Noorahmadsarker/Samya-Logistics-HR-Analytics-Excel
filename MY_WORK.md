# My Work and Solution

[← Back to project introduction](README.md) · [← Problem statement](PROBLEM_STATEMENT.md)

---

## Summary

The solution is one Excel workbook with eight dashboard pages and a KPI guide. All pages share the same data and the same filters, so a number such as headcount is the same wherever it appears.

**Tools:** Microsoft Excel 365 · Pivot Tables · Slicers · Excel formulas · Native charts · Sparklines · Microsoft OneDrive · Microsoft PowerPoint

**My role:** I finalised the 28 KPIs, set the business rules for pay, bonus and leave, decided to start the dashboard from key management questions, reviewed the data and the results, and tested the workbook in Excel and in the browser.

**📊 Live dashboard:** [Open the workbook](https://noorahmadsarker.github.io/workbook.html?p=samya-hr-analytics) · **🎬 Presentation:** [Watch on YouTube](https://youtu.be/4UbNkBC2ra8)

---

## 1. How the Workbook Works

```mermaid
flowchart LR
    A[HR records<br>12 tables] --> B[Data sheet<br>1,944 rows]
    B --> C[Calculation sheets]
    S[Slicers and<br>Pivot Tables] --> C
    C --> D[8 dashboard pages]
    C --> E[Written findings]
    B --> F[14 data checks]
```

- **Summarised data:** the detailed records become 1,944 rows, one for each month, department and city (36 × 9 × 6). This keeps the file fast and keeps names and individual salaries out of it.
- **Filters:** four slicers (Year, Month, Department, City) are connected to hidden Pivot Tables. The formulas read the choice from there, so one click changes every page.
- **Calculations:** about 28,000 formulas, mainly `INDEX`, `MATCH`, `SUMIF`, `SUMIFS`, `COUNTIF` and `SUMPRODUCT`.
- **Findings in words:** the key findings and the ten answers are formulas too, so the text changes with the filters.
- **No macros and no add-ins:** the file works in Excel on the desktop and in a browser.

## 2. Design and Navigation

- One design on every page: menu and filters on the left, KPI cards at the top, key findings under them, charts below.
- **KPI cards** show the value, a 12-month trend line, and the change from last month and last year.
- **Blue is this year and grey is last year** when a chart compares two years. Orange marks a second group, such as exits or women.
- Green and red arrows show whether a change is good or bad.
- Each question on the **Key Questions** page has a link to the chart behind its answer.
- Each page fits on one full HD screen at 100% zoom.

## 3. Business Rules

| Topic | Rule |
|---|---|
| **Salary increase** | 0 to 20% once a year, based on the performance rating |
| **Bonus** | Three a year (Eid-ul-Fitr, Eid-ul-Azha and Durga Puja), for all staff, based on performance |
| **Annual leave** | 20 days, credited in full in January. People who join during the year get a share |
| **Unused leave** | Moves to the next year with no upper limit |
| **Absenteeism** | Sick days and unauthorised days only |
| **Leaders** | Level 4 (manager) and up |
| **Stars** | High potential and a rating of 4 or 5 |

## 4. How Each Question Was Answered

| Question | Page | Delivered by |
|---|---|---|
| How is our headcount changing? | Executive Overview | Headcount by month, this year against last year |
| How long does it take to hire someone? | Recruiting | Time to hire by month |
| Which hiring source brings people who stay? | Recruiting | Source of hire with first-year exits |
| Are women reaching leadership roles? | Diversity | Women and men by job level |
| Do women and men earn the same? | Compensation | Pay gap by department |
| Is absenteeism rising? | Leave & Absence | Absenteeism by month |
| How much do we owe in unused leave? | Leave & Absence | Leave liability by month with an upper limit |
| Why are people leaving? | Attrition | Exits by main reason |
| Which department loses the most people? | Attrition | Attrition by department |
| Are we losing our best people? | Performance | 9-box grid and stars who left |

---

## 5. Key Findings (2026)

### The company is shrinking
| | 2025 | 2026 | Change |
|---|---|---|---|
| Headcount in December | 1,110 | 880 | **−20.7%** |
| People who joined | 274 | 137 | **−50.0%** |
| People who left | 214 | 367 | **+71.5%** |
| Revenue | BDT 2.37 billion | BDT 1.82 billion | **−23.2%** |

### Attrition almost doubled
- Attrition went from **19.3%** to **36.8%**. The share of people let go by the company grew from 3.3% to 13.1%.
- The top recorded reasons are redundancy (68), job insecurity (64) and better pay elsewhere (59).
- Customer Service has the highest attrition, **45.2%**. Finance has the lowest, 23.0%.
- **35.8%** of new joiners left within their first year.

### Hiring is slower, and the source matters
- It takes **30.8 days** to hire someone, 4.6 days longer than in 2025.
- Only **22%** of the people who were assessed received an offer. This is the weakest step.
- Employee referral brought 41 people and 20% of them left within the first year. For agencies it was 19 people and 53%.

### Women earn less and hold few senior roles
- Women are **19.3%** of all staff and **16.4%** of leaders. None of the 8 people at the top level is a woman.
- On average women earn **7.9%** less than men. The gap is widest in Finance, 30.6%.

### Absence and unused leave are growing
- Absenteeism rose from 2.1% to **3.1%**. Unauthorised absence went from 1,334 to 2,512 days.
- Unused leave is worth **BDT 31.1 million**, up 20.9%.

### Top people are leaving while training is cut
- **19** stars left, up from 12 in 2025.
- Training spend fell by **86%** and the promotion rate went from 5.7% to 1.6%.

## 6. Suggested First Steps

| Signal | First step |
|---|---|
| 19 stars left | Hold a stay talk with each of the 56 stars still here |
| 35.8% of new joiners left within a year | Hire more through referrals and review the agency channel |
| 45.2% attrition in Customer Service | Study the exit interviews there first |
| 30.6% pay gap in Finance | Compare pay inside the same job level |
| BDT 31.1 million in unused leave | Plan leave dates before the new year is credited |

## 7. Quality Checks

The workbook has 14 checks, and all of them are OK. For example:

- Opening staff + hires − exits = closing staff, in each of the 36 months.
- Job levels, exit reasons, years of service and hiring sources each add up to their totals.
- Salary, bonus, leave liability and training cost match the source dataset.

The result is shown at the bottom of the Executive Overview page.

## 8. What to Keep in Mind

1. The company is fictional and the data is sample data. The findings show the method, not a real company.
2. The dashboard shows **what** happened. It does not prove **why**.
3. The pay gap compares averages, not people in the same job.
4. Some groups are small, for example 19 agency hires. Read them as a signal, not as proof.
5. The leave limit of BDT 35 million is an assumption.
6. A new month must be added to the workbook before the dashboard can show it. It does not refresh by itself.

---

## What This Project Shows

- Turning HR questions into **clear KPI definitions**
- Building an **interactive dashboard in Excel** without macros
- Findings in **plain words** that follow the filters
- Protecting **privacy** by using summarised data
- Presenting results to people who are not analysts

[← Back to project introduction](README.md) · [Next: KPI Guide →](KPI_GUIDE.md)
