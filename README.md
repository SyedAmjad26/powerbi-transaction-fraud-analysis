# Transaction Fraud Analysis Command Center

<img width="1167" height="652" alt="main_dashboard" src="https://github.com/user-attachments/assets/fddb8f3b-f7e0-499a-a3ad-3c93f97727b0" />


## Executive Summary
A major financial institution is experiencing an unacceptably high volume of credit card transaction fraud, resulting in severe financial losses and compromised customer trust. The objective of this project is to engineer an interactive, analytical command center that allows risk management teams to instantly isolate fraudulent anomalies across millions of transactions by geography, merchant category, and time-series trends to deploy targeted security interventions.

## Data Engineering & Architecture
* **Data Volume:** Processed and analyzed 1.29 million raw transaction records.
* **Data Modeling:** Engineered a highly efficient **Star Schema** to optimize Power BI's VertiPaq memory engine. 
* **Database Structure:** 
  * `fact_transactions`: Core transactional data containing foreign keys and numeric metrics (amounts, fraud flags).
  * `dim_customer`: Demographic and geographic dimensions for cardholders.
  * `dim_merchant`: Categorical data for transaction locations and industry types.
  * `dim_calendar`: Centralized Date dimension generated via DAX to optimize the VertiPaq engine, replacing the heavy Auto Date/Time default feature and enabling dynamic Time-Intelligence calculations across the model.
* **Time Intelligence Optimization:** Disabled hidden auto-date/time hierarchies to enforce a strict, continuous date timeline for high-performance timeline slicers without bloating the file size.

## Key DAX Metrics
Developed custom DAX measures to dynamically calculate risk across any filtered dimension:
* **Total Frauds:** `Total Frauds = CALCULATE(SUM(fact_transactions[is_fraud]))`
* **Fraud Rate:** `Fraud Rate = DIVIDE([Total Frauds], [Total Transactions], 0)`
* **Financial Loss Ratio:** `Financial Loss Ratio = DIVIDE([Total Fraud Amount],SUM(fact_transactions[amt]),0)`
* **Total Fraud Amount:** `Total Fraud Amount = 
CALCULATE(
    [Total Amount],
    'fact_transactions'[is_fraud] = 1
)`

## Advanced UI/UX & Analytical Features
* **Custom Report Page Tooltips:** Replaced default text tooltips with dynamic, embedded mini-dashboards. Hovering over a state on the primary geographic map instantly triggers a Top N filtered bar chart exposing the 10 highest-risk cities within that specific state.


<img width="1165" height="652" alt="Screenshot 2026-12-12 234720" src="https://github.com/user-attachments/assets/48d41c92-dfce-4feb-8c9b-e38f21dce9f4" />



* **Enterprise Interface:** Designed a high-contrast, dark-mode visual interface with strict grid alignment to minimize cognitive load for analysts.
* **Cross-Filtering Engine:** Integrated synchronized slicers (Geography, Industry Category, and Date Range) to allow instantaneous, multi-variable drill-downs.


## Actionable Business Insights

- **High-Ticket Fraud Exposure (Volume vs. Value):** Across **1.3M transactions** (**$91.22M** total volume), the portfolio **Fraud Rate** is **0.58%**, yet fraud losses totaled **$3.99M**—a **4.37% Financial Loss Ratio**. Because dollar losses (4.37%) are **~7.5x** higher than transaction frequency (0.58%), fraudsters are disproportionately targeting high-value purchases.
- **Primary Risk Driver (`Shopping Net`):** Online retail (`Shopping Net`) represents the largest systemic vulnerability in the portfolio:
  - **Elevated Frequency:** **1.74% Fraud Rate** (**1,602** cases)—exactly **3x** the 0.58% portfolio baseline.
  - **Severe Dollar Bleed:** **$1.60M** lost on **$8.13M** in volume, driving a **19.68% Financial Loss Ratio** (**~4.5x** the portfolio average).
  - **High Materiality:** Generates only **8.9%** of total transaction value, yet accounts for **40.1%** of all financial fraud losses.
- **Small-Sample Outlier Handling:** Unfiltered state-level slicing flagged **Delaware (`DE`)** at a 100% fraud rate (9 cases, $4.63K) and **Rhode Island (`RI`)** at 2.73% (15 cases, $10.99K). Combined, these represent **<0.4%** of total losses ($15.62K of $3.99M). Rather than distorting policy around small-sample noise, both were isolated as low-volume anomalies (likely single-card compromises) while strategy stayed focused on high-materiality drivers.
- **Targeted Risk Mitigation:** Adding blanket security friction to high-volume everyday terminals like `Grocery POS` risks alienating legitimate customers. Risk controls—specifically step-up authentication (3D Secure / OTP) and stricter velocity limits—should instead target high-value `Shopping Net` transactions.
