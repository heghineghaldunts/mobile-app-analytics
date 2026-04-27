# 📊 Data Science Take-Home Tasks

**Author:** Heghine Ghaldunts  
**Domain:** Mobile App Analytics — Freemium Subscription Product  
**Stack:** Python · pandas · scikit-learn · LightGBM · SciPy · Seaborn

---

## Overview

This repository contains solutions to three end-to-end data science tasks for a mobile creative photo editor app (iOS & Android, freemium model) operating across Brazil, Vietnam, Egypt, and Germany.

| Task | Topic | Notebook |
|------|-------|----------|
| [Task 1](task_1_funnel_analysis/) | Subscription Funnel Analysis | `task_1_funnel_analysis.ipynb` |
| [Task 2](task_2_ab_test_analysis/) | A/B Test Analysis — Paywall Redesign | `task_2_ab_test_analysis.ipynb` |
| [Task 3](task_3_revenue_prediction/) | 30-Day User Revenue Prediction | `task_3_revenue_prediction.ipynb` |

---

## Repository Structure

```
├── task_1_funnel_analysis/
│   ├── task_1_funnel_analysis.ipynb
│   └── README.md
├── task_2_ab_test_analysis/
│   ├── task_2_ab_test_analysis.ipynb
│   └── README.md
├── task_3_revenue_prediction/
│   ├── task_3_revenue_prediction.ipynb
│   └── README.md
└── README.md
```

---

## Quick Summary

### Task 1 — Funnel Analysis
Analyzed 2 weeks of behavioral data (~39K app opens, ~152K events) to map the subscription funnel across 4 markets. Identified critical drop-off points and delivered actionable recommendations for Q1 2024 product planning.

### Task 2 — A/B Test Analysis
Evaluated a paywall redesign experiment across ~892K visits over 19 days. Performed rigorous statistical testing (proportion z-test + Mann-Whitney U, Bonferroni-corrected) on conversion rate and revenue per visitor to produce a ship/no-ship recommendation.

### Task 3 — Revenue Prediction
Built a two-stage ML model (LightGBM classifier + regressor) to predict 30-day user revenue from the first 3 days of behavioral signals. Trained on ~390K users; evaluated on ~224K held-out users.

---

## How to Run

Each notebook is self-contained. Open in Jupyter or Google Colab, update the `BASE_PATH` / data path variable in the configuration cell, and run all cells.

```bash
pip install pandas numpy matplotlib seaborn scipy scikit-learn lightgbm
```
