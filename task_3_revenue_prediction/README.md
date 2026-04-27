# Task 3 — 30-Day User Revenue Prediction

**Author:** Heghine Ghaldunts  
**Train set:** ~390K users · **Test set:** ~224K users  
**Prediction window:** Revenue in first 30 days, using only D1–D3 behavior

---

## Objective

Predict how much revenue a user will generate in their first 30 days (`revenue_30d`) using only behavioral signals observed in the **first 3 days after registration**. The model is intended to support:

- Marketing budget allocation toward high-LTV acquisition channels
- Personalized onboarding (e.g., offering trials to high-intent users)
- Early revenue forecasting for recent cohorts

---

## Data

| File | Rows | Description |
|------|------|-------------|
| `train.csv` | ~390K | Training set with known targets |
| `test.csv` | ~224K | Held-out evaluation set |

**Target variables:**

| Column | Type | Description |
|--------|------|-------------|
| `revenue_30d` | Float (USD) | Primary target — total revenue in 30 days |
| `is_payer_30d` | Binary (0/1) | Auxiliary target — whether user made any payment |

**Key challenges:** ~1.7% payer rate (severe class imbalance) · heavy-tailed revenue distribution · missing values in several feature groups (~107 features total)

---

## Approach

### Model Architecture: Two-Stage Pipeline

```
Stage 1 (Classifier):  LightGBM  →  P(user is a payer)
Stage 2 (Regressor):   LightGBM  →  E[revenue | payer]
Final prediction:      P(payer) × E[revenue | payer]
```

Rationale: Directly regressing `revenue_30d` on all users (98.3% zeros) produces models that predict near-zero for everyone. Separating the classification and regression problems yields better calibration on both.

### Feature Engineering
- Imputed structurally missing columns (e.g., `median_inter_open_hrs`, `timing_consistency`) with 0 — missingness itself is informative (single app open)
- Label-encoded categorical features (`platform`, `country`, `user_segment`, etc.)
- Retained pre-engineered composite scores (`engagement_score`, `monetization_score`, `paid_intent_score`) as features

### Top Predictive Signals (from EDA)
- `converted_in_3d`, `d1_converted` — direct early conversion (|r| > 0.35)
- `paid_tap_to_convert`, `monetization_score` — premium feature intent
- `saves_3d`, `max_funnel_depth` — usage depth and workflow completion

### Evaluation Metrics
- **Classifier:** ROC-AUC, Average Precision (PR-AUC)
- **Final regressor:** MAE, RMSE on `revenue_30d` across full test set

---

## Files

| File | Description |
|------|-------------|
| `task_3_revenue_prediction.ipynb` | Full pipeline: EDA, feature engineering, model training, evaluation |
