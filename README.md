# Customer Behavioral Analytics & Portfolio Optimization (B2B)
![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python&logoColor=white)
![Library](https://img.shields.io/badge/Library-Pandas%20%7C%20Seaborn-1f425f)
![Focus](https://img.shields.io/badge/Focus-Customer%20Behavior%20%7C%20Profitability-purple)
![Method](https://img.shields.io/badge/Method-Cohort%20Analysis%20%7C%20Segmentation-orange)
![Status](https://img.shields.io/badge/Status-Completed-green)

A strategic analysis of a B2B Office Supplies business operating with zero new customer acquisition since 2020. This project diagnoses a structural shift in purchasing habits and prescribes a "surgical" delisting strategy that eliminates 25% of losses while protecting core revenue.

## 📁 Project Structure

```
├── 01_Time_Between_Purchase_Analysis.ipynb           # Diagnosis: Understand how customer behavior has evolved
├── 02_Retention_and_Expansion_Analysis.ipynb         # Diagnosis: Confirm business health without new customers
├── 03_SKU_Portfolio_Analysis_and_Segmentation.ipynb  # Segmentation: Identify profit drivers and loss-makers
├── 04_Customer_Segmentation.ipynb                    # Segmentation: Classify customers by value, their behaviour and recent activity
├── 05_Strategic_Decisions.ipynb                      # Strategy: Generate actionable delisting and pricing recommendations
│
├── Dataset (Orders, Products, Customers)             # Raw Data
└── README.md
```

## Project Overview

The business faced a unique constraint: growth relied entirely on the existing customer base (no new acquisition since 2020). The goal was to determine if the business was healthy and how to optimize profitability without the lever of new user growth.

By integrating Time Between Purchases (TBP) analysis with SKU/Customer segmentation, this project identified a structural shift in customer behavior and executed a portfolio optimization plan that significantly reduced losses with minimal revenue risk.

## Key Business Outcomes

- **Strategy Shift:** Identified a transition from "Novelty" to "Utility/Habit" buying, evidenced by shortening repurchase cycles. This invalidated static retention windows in favor of dynamic, behavior-driven metrics.

- **Growth Driver:** Validated that Net Dollar Retention (NDR) increased ~150%, driven purely by increased order frequency rather than Average Order Value (AOV).

- **Profit Optimization:** Proposed a targeted delisting of "Bleeder" products (List A & B) derived from the SKU Segmentation matrix.

   - Result: Elimination of 24.4% of total losses ($29K).

   - Cost: Impacted only 6.8% of total sales ($117K).

   - Risk Profile: Low. The delisted products had minimal exposure to "Structurally Profitable" customers.


## Analysis Roadmap

1. **Time Between Purchase (TBP) Analysis**

   **Objective:** Analyze purchase frequency evolution over 5 years.  
   **Finding:** Median inter-purchase time compressed ~52% (≈130 → 62 days), indicating a structural shift from novelty to habit buying; cohort checks and censoring rules (P85 ≈ 162 days) confirm the change.

2. **Retention & Expansion Analysis**

   **Objective:** Assess health of the existing customer base in the absence of acquisition.  
   **Finding:** Retention is stable and Net Dollar Retention grew ~150%, driven by higher order frequency (not AOV) — implies focus should shift from acquisition to expansion/cross-sell.

3. **SKU Portfolio Segmentation (Triple-Metric Matrix)**

   **Methodology:** Built a 3-axis segmentation framework classifying each SKU by **Revenue (volume)**, **Profit (contribution)**, and **Margin (efficiency)**.  
   **Deep Dive:** Pareto analysis shows extreme concentration (top 20% SKUs → ~77–80% profit/sales; bottom ~30% drive the majority of losses). Produced actionable Lists A & B of SKUs for delist/pricing action.

4. **Customer Segmentation (Probabilistic & Behavioral)**

   **Methodology:** Multi-dimensional segments combining revenue, profit, median repurchase, IQR volatility, and status confidence (HIGH/LOW based on history).  
   **Finding:** Segments isolate cohorts for action — notably, **30% of loss-making customers drive ~80% of losses**; activity status breakdown: Active 565 / At-Risk 151 / Inactive 84.

5. **Strategic Decision Engine**

   **Objective:** Synthesize findings into a final execution plan.  
   **Action:** Rule-based delisting simulations and P&L trade-offs finalized Lists A & B; confirmed measured outcome — **24.4% of losses eliminated (~$29K) for a 6.8% sales impact (~$117K)**. Recommend A/B holdouts, substitution elasticity tests, and periodic monitoring post-implementation.



## 📈 Business Recommendations

### Priority 1: Portfolio Optimization (Quick Win)
1. **Delist immediately:** 24 SKUs (List A) with zero profitable customer exposure
2. **Delist with caution:** 58 additional SKUs (List B) from loss-making categories
3. **Expected impact:** Save $29K in losses with minimal sales impact

### Priority 2: Margin Recovery (Root Cause)
1. **Machines:** Investigate sharp margin deterioration (13% → -12%)
   - Check: Discounting practices, procurement costs, returns, shipping allocation
2. **Bookcases:** Address consistent margin decline over 3 years
3. **Tables:** Root cause analysis for persistent negative margin (-3.6% to -9.7%)

### Priority 3: Customer-Focused Actions
1. **Protect Profit Engines:** Top 20% customers = 56% of profit
   - Retention focus, tailored offers, avoid aggressive delisting that affects them
2. **Target High Loss-Drivers:** Top 30% of loss-makers = 80% of losses
   - Investigate pricing/discounting abuse
   - Consider delisting only for loss-making products bought exclusively by this segment
3. **Use behavior-driven gates:** Only apply relative-to-self rules for HIGH confidence customers

### Priority 4: Strategic Shift
1. **From acquisition to expansion:** Zero new customers since 2020; focus on existing base growth
2. **Increase AOV:** Current AOV is stable; test bundling/cross-sell for mid-tier products
3. **Category penetration:** Analyze which customer segments buy which categories; promote cross-category adoption


## 🛠️ Technologies Used

- **Python 3.13.5**
- **Pandas:** Data manipulation and aggregation
- **Matplotlib & Seaborn:** Data visualization
- **Jupyter Notebooks:** Interactive analysis and documentation
- **NumPy:** Statistical computations


## 📝 Notes

- **Data period:** 2018–2022 (2022 excluded from TBP analysis due to censoring)
- **Recent focus:** Customer segmentation uses 2021–2022 data only (stable customer base, evolved behavior)
- **B2B context:** Behavior is irregular and event-driven; medians and IQR preferred over averages
- **Confidence levels:** HIGH confidence only assigned to customers with ≥5 repeat purchases

---