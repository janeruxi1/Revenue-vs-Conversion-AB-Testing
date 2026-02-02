# Revenue-vs-Conversion-An-End-to-End-A-B-Test-of-Free-Shipping-Thresholds

## Overview
This project simulates and analyzes a production-style A/B test for an e-commerce product change:
**increase the free-shipping threshold from $25 (Control) to $35 (Treatment)**.

**Business goal:** reduce shipping subsidy cost while maintaining revenue.

This repo demonstrates end-to-end experimentation skills:
- Experiment design & power planning
- Data QA (including Sample Ratio Mismatch checks)
- Primary metric inference (binary + continuous metrics)
- Robust confidence intervals via bootstrap
- Variance reduction with CUPED
- Segmentation / heterogeneous treatment effects
- Exec-style decision memo

---

## Experiment Design

### Hypothesis
Raising the free-shipping threshold will **reduce shipping subsidy cost per order** with **no meaningful negative impact on Revenue per Visitor (RPV)**.

### Randomization unit
**User-level** assignment (prevents cross-session contamination).

### Primary metric (pre-registered)
- **Revenue per Visitor (RPV)** = Total net revenue / Unique visitors

### Secondary metrics
- **Conversion rate (CVR)** = Visitors with ≥1 purchase / Visitors
- **Orders per Visitor (OPV)** = Total orders / Visitors
- **Average order value (AOV)** = Revenue / Orders (conditional on purchase)

### Guardrails
- Refund rate per order
- Cancellation rate per order

---

## Data
Data is **synthetically generated** to mimic realistic experiment logs:
- Right-skewed revenue/AOV
- User covariates (device, new vs returning, pre-period spend)
- Tradeoffs typical of pricing/shipping experiments

Processed dataset:
- `data/processed/events.csv`

---

## Methods

### Data quality
- Missing/duplicate checks
- **Sample Ratio Mismatch (SRM)** using chi-square test
- Covariate balance checks (device mix, new user mix, pre-period spend)

### Inference
- **RPV lift:** bootstrap confidence interval on user-level aggregated revenue
- **CVR lift:** two-proportion z-test CI
- Guardrails reported as differences with CIs

### Advanced
- **CUPED:** variance reduction for RPV using `pre_period_spend`
- **Segmentation:** treatment effects by device, new vs returning, and spend buckets

---

## Results (high level)
See:
- `notebooks/04_primary_analysis_bootstrap.ipynb`
- `notebooks/05_cuped_and_segments.ipynb`
- `reports/decision_memo.md`

Outputs:
- `reports/figures/` (plots)
- Summary tables in notebooks

---

## How to Run
1. Install dependencies:
   ```bash
   pip install -r requirements.txt
