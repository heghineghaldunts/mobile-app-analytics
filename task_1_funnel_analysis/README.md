# Task 1 — Subscription Funnel Analysis

**Author:** Heghine Ghaldunts  
**Data period:** November 6–19, 2023  
**Dataset:** ~39K app opens · ~152K in-app events

---

## Objective

Understand how users move through the subscription funnel of a freemium photo editor app across four markets (BR, VN, EG, DE), identify where and why users drop off, and surface actionable recommendations for Q1 2024 product planning.

---

## Data

| File | Rows | Description |
|------|------|-------------|
| `app_open_data.csv` | ~39K | App open events — platform, country, install flag |
| `event_data.csv` | ~152K | In-app behavioral events (registration, editing, subscription) |

**Funnel events (in order):**
`registration_open` → `registration_done` → `create_flow_open` → `editor_open` → `subscription_offer_open` → `object_export` → `subscription_done`

---

## Approach

- **Unit of analysis:** `device_skey` (chosen over `user_skey` because ~99% of `registration_open` events have null `user_skey` — using user IDs would severely undercount top-of-funnel)
- **Funnel type:** Open funnel focusing on 4 core stages: App Open → Editor Open → Paywall Seen → Subscription
- **Segmentation:** Platform (iOS vs Android) and country (BR, VN, EG, DE)
- **Statistical tests:** Chi-squared for cross-segment drop-off differences; Mann-Whitney U for non-normal distributions

---

## Key Findings

- Overall conversion from app open to subscription is very low (~0.25%), consistent with freemium benchmarks
- The largest absolute drop-off occurs between **Editor Open → Paywall**, suggesting most users engage with the product without encountering the monetization prompt
- Significant cross-market variation in paywall conversion rates
- The `source` field reveals distinct user journey patterns (Guest Mode editing → paywall at export)

---

## Files

| File | Description |
|------|-------------|
| `task_1_funnel_analysis.ipynb` | Full analysis with visualizations and recommendations |
