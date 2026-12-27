# infrastructure-climate-risk-benchmarking
## 📌 Project Overview
An end-to-end quantitative risk benchmarking and business intelligence project evaluating 133 S&P 500 companies across capital-intensive infrastructure and industrial sectors (Energy, Utilities, Materials, and Industrials). 

Using Python for data auditing, peer-relative risk modeling, and composite scoring, paired with an interactive Power BI executive dashboard, this project quantifies sector-level concentration risk, market volatility (beta), and capital exposure to support corporate decarbonization and portfolio risk decisions.

---

## 📊 Executive Dashboard Preview
![Power BI Executive Dashboard](dashboard_preview.png)

---

## 🎯 Key Business Findings
* High-Risk Capital Concentration: Quantified $1,594.09B in market capitalization exposed to Tier 1: High Transition Risk across capital-intensive sectors.
* Sector Risk Divergence: Energy recorded the highest average environmental risk score (16.92) and highest market volatility (beta = 1.47), followed by Materials (12.51) and Utilities (11.80), while Industrials averaged 7.22.
* Defensive Volatility vs. Transition Risk: Identified an asymmetric risk profile in Utilities, which carries elevated environmental transition risk (11.80) despite low historical market volatility (beta = 0.64).
* Priority Advisory Targets: Engineered a weighted Advisory Priority Score (50% Environmental Risk, 30% Controversy Exposure, 20% Market Volatility) to rank top high-exposure companies, led by APA Corporation (76.0), Occidental Petroleum (71.9), 3M (70.6), ExxonMobil (69.7), and Phillips 66 (67.7).

---

## 🛠️ Methodology & Tech Stack
* **Python (pandas, numpy):**
  * Data Quality Audit: Filtered out outdated rating years (2021–2022) to ensure strict 2023 cross-sector comparability across 133 target obligors.
  * Peer Benchmarking & Risk Tiering: Engineered peer-relative environmental variance (Env_vs_Peer_Avg), performance flags (Lagging Peers vs. Outperforming Peers), and three transition risk tiers.
  * Composite Priority Scoring: Built a normalized multi-factor risk index (Advisory_Priority_Score) combining environmental risk, controversy levels, and market beta.
* Power BI:
  * Designed an interactive executive dashboard featuring KPI summary cards, sector-level slicers, risk-vs-volatility scatter analysis, and a dynamically sorted target prioritization table.

---

## 📂 Repository Structure
* kpmg_ica_esg_analysis.ipynb — Python notebook for data cleaning, feature engineering, peer benchmarking, and priority scoring.
* kpmg_ica_esg_cleaned.csv — Processed dataset exported from Python for Power BI modeling.
* dashboard.pbix — Interactive Power BI Desktop dashboard file.
* dashboard_preview.png — Full-screen visual snapshot of the Power BI report.
