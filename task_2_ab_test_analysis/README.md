# Task 2 — A/B Test Analysis: Paywall Redesign

**Author:** Heghine Ghaldunts  
**Experiment duration:** ~19 days  
**Dataset:** ~892K paywall visits

---

## Objective

Evaluate whether a redesigned subscription paywall (Variant B — updated pricing layout and copy) should be shipped to replace the existing design (Variant A — control). Decision is based on two primary metrics: **conversion rate** and **revenue per visitor**.

---

## Data

| Column | Description |
|--------|-------------|
| `visit_id` | Unique paywall visit identifier |
| `date` | Visit date (YYYY-MM-DD) |
| `variant` | A (control) or B (treatment) |
| `conversion` | 1 if subscription purchased, else 0 |
| `revenue` | Revenue in USD (0.0 if no conversion) |

**Key characteristics:** ~50/50 variant split · ~0.5% conversion rate · zero-inflated revenue distribution · data quality issues present

---

## Approach

### Data Quality
- Detected and removed duplicate `visit_id`s
- Identified and excluded visits contaminated across both variants
- Flagged and resolved conversion/revenue inconsistencies (conversion=1, revenue=0)

### Statistical Testing
| Metric | Test | Correction |
|--------|------|------------|
| Conversion rate | Two-proportion z-test | Bonferroni (α = 0.025) |
| Revenue per visitor | Mann-Whitney U + bootstrap CI | Bonferroni (α = 0.025) |

- **Significance level:** α = 0.05 (family-wise); Bonferroni-corrected to **0.025 per test** (2 primary metrics)
- **Bootstrap samples:** 5,000

### Deeper Analysis
- Day-by-day novelty effect check (time trend in conversion rates)
- Sample Ratio Mismatch (SRM) test to validate random assignment
- Segment-level breakdown

---

## Files

| File | Description |
|------|-------------|
| `task_2_ab_test_analysis.ipynb` | Full analysis, statistical tests, and ship recommendation |
