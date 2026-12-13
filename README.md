# SaaS Subscription Funnel & Influencer ROI Analytics

An end-to-end user acquisition, trial conversion, and subscription revenue analysis for an MT4/MT5 trading journal platform, built using **Excel** and **Power BI**.

> **Data Privacy & Source Note:** Metrics and visuals are derived from backend user and subscription exports (`2,658` unique user records and `2,658` subscription records). To comply with confidentiality requirements, personal identifiers (`Full_Name`,`Mobile Number`,`Email`) etc have been removed, user and subscription IDs are anonymized (`USR_10010`, `SUB_50001`), and raw CSV files are omitted from this repository.

---

## Business Problem
Leadership needed clear visibility into user acquisition across India and UAE, contract ROI across three contracted influencers, trial-to-paid conversion bottlenecks, and recurring revenue across subscription tiers (`$10` Monthly, `$19` Quarterly, `$69` Annual).

---

## Dashboard Preview

### Page 1: Overview
![Page 1 Overview](Page1.png)

### Page 2: Influencer & Acquisition Decision
![Page 2 Influencer ROI](Page2.png)

### Page 3: Trials & Revenue
![Page 3 Trial Funnel](Page3.png)

### Page 4: Bottleneck Conclusion
![Page 4 Conclusion](Page4.png)
### Data Model (Star Schema)
![Data Model]

---

## Workflow & Methodology

### 1. Data Cleaning & Validation (Excel)
- Standardized raw backend column headers (`usr_id` → `User_ID`, `cntry` → `Country`, `src_channel` → `Channel`) and removed unused system columns (`server_node`, `legacy_code`).
- Cleaned text casing and trailing spaces (`India`, `UAE`) using `TRIM` and `PROPER`, and removed 5 duplicate user records.
- Merged user and subscription records via `XLOOKUP`, segmented funnel stages with `IFS`, and flagged trials expiring in December 2026.
- Built a `COUNTIFS` / `SUMIFS` and Pivot Table validation sheet to cross-check all 14 KPIs prior to Power BI modeling.

### 2. Data Modeling & DAX (Power BI)
- **Star Schema:** Connected `Dim_Users` and `Dim_Plan` to `Fact_Subscriptions`, supported by a custom `Dim_Date` calendar table.
- **Core DAX Measures:** Built dynamic conversion metrics (`DIVIDE`, `CALCULATE`, `DISTINCTCOUNT`), Month-over-Month revenue growth (`DATEADD`), conditional influencer verdicts (`SWITCH`), and expiring trial tracking.

#### Key DAX Example (Plain-Language Explanation)
```dax
Trials Expiring This Month =
VAR _s = DATE(YEAR([As Of Date]), MONTH([As Of Date]), 1)
VAR _e = EOMONTH([As Of Date], 0)
RETURN CALCULATE([Total Users],
        Fact_Subscriptions[Trial_Status] = "Active_Trial",
        Fact_Subscriptions[Trial_End] >= _s,
        Fact_Subscriptions[Trial_End] <= _e)
```
*How it works:* This measure dynamically captures the first and last day of the reporting month (`Dec 1–Dec 31, 2026`) and counts active trial users whose `Trial_End` date falls inside that window, giving the CRM team an actionable follow-up list.

---

## Data Dictionary & Metric Definitions

### Core Tables & Columns

| Table | Column | Description |
|---|---|---|
| `Dim_Users` | `User_ID` | Anonymized unique user identifier (`USR_10001` – `USR_12658`) |
| `Dim_Users` | `Signup_Date` | Account creation date (Jul 1, 2026 – Dec 12, 2026) |
| `Dim_Users` | `Country` | Standardized user geography (`India` or `UAE`) |
| `Dim_Users` | `Channel` | Specific acquisition source (`Direct Website`, `Organic Referral`, or influencer name) |
| `Dim_Users` | `Channel_Group` | High-level channel category (`Direct`, `Referral`, `Influencer`) |
| `Dim_Users` | `Terminal` | Trading platform used (`MT4` or `MT5`) |
| `Fact_Subscriptions` | `Sub_ID` | Anonymized subscription record identifier (`SUB_50001`+) |
| `Fact_Subscriptions` | `Is_Trial` | Indicates whether the user started a 28-day free trial (`Yes` / `No`) |
| `Fact_Subscriptions` | `Trial_Status` | Current funnel state (`No_Trial`, `Active_Trial`, `Trial_Ended_Not_Converted`, `Converted_To_Paid`) |
| `Fact_Subscriptions` | `Plan` | Active subscription tier (`Free`, `Monthly_10`, `Quarterly_19`, `Annual_69`) |
| `Fact_Subscriptions` | `Revenue_USD` | Transaction revenue in USD (`$0`, `$10`, `$19`, or `$69`) |
| `Fact_Subscriptions` | `Trial_End` / `Pay_Date` | Trial expiration date and paid conversion date |

### Key Metric Definitions
- **Overall Paid Conversion %:** `Paid Users / Total Users` (`452 / 2,658 = 17.0%`).
- **Trial-to-Paid Conversion % (All Trials):** `Converted From Trial / Total Trial Users` (`322 / 1,150 = 28.0%`).
- **Trial-to-Paid Conversion % (Completed Trials):** `Converted From Trial / Trial Ended Users` (`322 / 1,072 = 30.0%`), excluding users still inside an active 28-day trial.
- **Expiring Trials:** Users with `Active_Trial` status whose `Trial_End` falls within December 2026 (`78 users`).

---

## Key Findings (As of Dec 12, 2026)
- **Overall Funnel:** Out of **2,658** total users (**58.0% India**, **42.0% UAE**), **452** converted to paid plans (**17.0%** overall conversion), generating **$10,197** in revenue.
- **Trial Bottleneck:** **56.7%** of signups (**1,508 users**) never started a trial. Among the **1,072** completed trials, **322 converted (30.0%)** while **750 churned (70.0%)**, with India converting lower (**27.9%**) than UAE (**32.8%**).
- **Influencer Scorecard:**
  - **Hemanth:** 340 signups → 66 paid (**19.4%** conversion, **$1,435** revenue) — **Renew**
  - **Sahajdeep Singh:** 310 signups → 57 paid (**18.4%** conversion, **$1,331** revenue) — **Renew**
  - **Balakrushna:** 42 signups → 3 paid (**7.1%** conversion, **$57** revenue) — **Terminate**
- **Plan & Terminal Mix:** Annual plans represent **17% of paid users** (77 users) but generate **52% of total revenue ($5,313)**. Platform usage is **62% MT5** and **38% MT4**, with **78 active trials** expiring in December (44 MT5, 34 MT4).

---

## Business Recommendations
1. **Terminate Underperforming Influencer Contract:** End the contract with **Balakrushna** (7.1% conversion vs. 17.0% platform benchmark) and reallocate budget toward top-performing creators.
2. **Test a No-Card 14-Day Trial:** Address the 56.7% pre-trial drop-off by testing a card-free trial with a payment prompt on Day 12 (supporting UPI and debit cards alongside credit cards in India). A 10% lift in trial starts adds ~266 trials and ~$1,100–$1,700 in estimated revenue.
3. **Target Expiring December Trials:** Prioritize automated email/CRM follow-ups for the **78 users** whose trials expire this month (~22 expected conversions, ~$490 revenue).

---

## Assumptions & Limitations
- **Single Purchase Window:** Dataset captures initial user acquisition and first plan conversion (`Jul 1 – Dec 12, 2026`); recurring monthly/quarterly renewals are excluded.
- **Partial Current Month:** December 2026 reflects partial month-to-date performance through December 12, 2026 (`$1,432` MTD revenue).
- **Pre-Trial Drop-Off Hypothesis:** While data confirms 56.7% of users do not start a trial, attributing that drop-off specifically to credit card friction requires an A/B test to validate.

---

## How to View This Project
1. Download `SaaS-Subscription-Funnel-Analytics.pbix` from this repository.
2. Open the file in **Microsoft Power BI Desktop** (Windows) to explore all 3 interactive pages, slicers, and DAX measures.

