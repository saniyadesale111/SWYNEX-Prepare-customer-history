# SWYNEX Data Science Internship — Task 1: Prepare Customer History

## Overview
This repository contains the completed work for **Task 1: Prepare customer history** (simulated customer churn project) under the SWYNEX Data Science Internship.

## Files Included
- `practice-data.csv` — Original supplied synthetic dataset (160 rows, 6 columns)
- `data-dictionary.csv` — Field descriptions and units
- `task1_prepare_customer_history.ipynb` — Google Colab / Jupyter Notebook for inspection, validation, group-aware splitting, and encoding
- `clean_customer_history.csv` — Output clean dataset with `split` label and one-hot encoded contract columns (`contract_Annual`, `contract_Monthly`, `contract_Quarterly`)
- `split_plan.csv` — Train/test split plan grouped by `customer_id`
- `validation_results.csv` — Completed validation log (T01, T02, T03)

## Key Decisions & Leakage Prevention
1. **Missing Value Inspection:** Verified all 6 columns in `practice-data.csv`; found 0 missing values and 0 exact duplicate rows. Added strict checks so missing values are flagged rather than silently replaced.
2. **Group-Aware Split Plan:** The dataset has 8 unique customers (`CUSTOMER-001` to `CUSTOMER-008`), each with 20 records. To prevent customer-level data leakage, a customer-level split was applied on `customer_id`:
   - **Train:** 6 customers (`CUSTOMER-001`, `003`, `004`, `005`, `007`, `008`) — 120 rows
   - **Test:** 2 customers (`CUSTOMER-002`, `006`) — 40 rows
   - **Overlap:** 0 customers
3. **Contract Encoding:** Converted the categorical `contract` column into binary numeric columns (`contract_Annual`, `contract_Monthly`, `contract_Quarterly`).

## Validation Summary
- **T01 (Normal input):** PASS — All 160 rows passed schema, missing-value, and constraint checks.
- **T02 (Missing or empty input):** PASS — Synthetic `NaN` in `monthly_charge` was flagged immediately.
- **T03 (Constraint violation):** PASS — Synthetic `tenure_months = -5` was caught and rejected.

## Assumptions & Limitations
- Data is purely synthetic/fictional for practice use only.
- With only 8 unique customers, test metrics in later modeling tasks may show high variance across random seeds.
