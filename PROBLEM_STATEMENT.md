# Problem Statement and Requirements

[← Back to project introduction](README.md)

---

## Business Context

Samya Logistics is a fictional logistics company in Bangladesh. It works in six cities: Dhaka, Chattogram, Gazipur, Jashore-Benapole, Sylhet and Bogura. It has nine departments and six job levels, from helpers to the CEO.

The company grew until September 2025, when it had 1,150 people. By December 2026 it had 880.

## Problem Statement

> HR data at Samya Logistics sits in many separate lists. Management cannot easily see **why people leave, whether hiring works, what people cost, and where to act first**.

The company needs one dashboard that answers these questions, in a tool that its managers already know: Microsoft Excel.

## Ten Key Questions

1. How is our headcount changing?
2. How long does it take to hire someone?
3. Which hiring source brings people who stay?
4. Are women reaching leadership roles?
5. Do women and men earn the same?
6. Is absenteeism rising?
7. How much do we owe in unused leave?
8. Why are people leaving?
9. Which department loses the most people?
10. Are we losing our best people?

## Requirements

| Area | What management needs to see |
|---|---|
| **Overview** | Headcount, hires, exits, attrition and revenue on one page |
| **Recruiting** | Each step from application to hire, time to hire, vacancy fill rate and source of hire |
| **Diversity** | Women and men by department and job level |
| **Compensation** | Salary and bonus cost, average pay and the pay gap |
| **Leave and absence** | Absenteeism, leave taken, leave balance and the value of unused leave |
| **Attrition** | Who leaves, when, why, and after how many years |
| **Performance** | Ratings, promotions, training, and top performers who leave |

## Success Criteria

| Criterion | What good looks like |
|---|---|
| **Simple** | A manager can use it without training |
| **Consistent** | Each KPI has one definition and shows the same number on every page |
| **Comparable** | Results can be read against last month and last year |
| **Explorable** | Filters by year, month, department and city on every page |
| **Private** | No employee names and no individual salaries in the dashboard |

## Data Covered

The sample dataset has 12 tables and about 110,700 rows. It covers 36 months, January 2024 to December 2026. All amounts are in Bangladeshi taka (BDT).

| Area | Table | Rows |
|---|---|---|
| **People** | Employees | 1,617 |
| | Monthly snapshot | 36,863 |
| **Pay** | Salary revisions | 2,017 |
| | Bonus payments | 9,227 |
| **Leave** | Leave entitlement | 3,777 |
| | Leave taken | 41,833 |
| **Hiring** | Approved vacancies | 896 |
| | Applicants | 8,885 |
| **Growth** | Performance ratings | 3,566 |
| | Promotions | 108 |
| | Training | 1,920 |
| **Business** | Monthly revenue | 36 |

The **Employee ID** links nine of the tables. The **Requisition ID** links vacancies with applicants, and the **month** links revenue with the staff data.

---

[Next: My Work and Solution →](MY_WORK.md)
