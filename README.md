<img src="assets/card.svg" width="100%" alt="Go Auto Service Revenue: forecasting monthly service revenue for seven dealerships">

# Go Auto service revenue forecasting

A team case study from NorQuest College's CMPT 3830, built around a question a service manager actually faces: **how much will this shop earn next month?**

> This repository is a write-up. The service records belong to Go Auto and are not published here, and neither are the team's Power BI files or notebooks.

## The question

A manager has to set next month's service budget before the month's transactions exist. The easy answers are to carry the latest month forward, or to average the last three months. We tested whether a model built on the shop's service history beats both.

## Data

- **234,512** service records from **seven Go Auto dealerships**, 2021–2025
- Monthly targets formed by summing cleaned service costs
- Four targets: total revenue per dealership, revenue by same-make vs off-make vehicles, revenue by first vs repeat visits (a repeat visit is a VIN seen earlier in the records), and revenue per vehicle model within a dealership

## Approach

1. **Features available at forecast time only:** prior revenue, a three-month revenue average, prior visit counts, average service value and calendar fields.
2. **Preprocessing fitted on training rows only:** an 80/20 random split, with missing-value rules and one-hot encoding learned from the training portion.
3. **Model comparison:** Linear Regression, Random Forest and Gradient Boosting for each target.
4. **Tuning with a check:** grid search on the best initial model per target (58 settings × 5 folds = 290 fits). Tuned models were kept only when they also scored better on the comparison rows. For dealer monthly revenue the tuned model was worse (R² 0.8274 → 0.8193), so the untuned Gradient Boosting model was kept.

## Results (random test split)

| Target | Selected model | Test R² |
|---|---|---|
| Dealer monthly revenue | Gradient Boosting | 0.827 |
| Same-make vs off-make revenue | tuned | 0.936 |
| First vs repeat-visit revenue | tuned | 0.896 |
| Dealer × vehicle-model revenue | tuned | 0.885 |

On the same 80 held-out dealer-months, Gradient Boosting's mean absolute error was **46% lower than carrying the last month forward** and **38% lower than a three-month average**.

Across all four models, a prior-revenue feature mattered most: the three-month average for dealer revenue (importance 0.53), and the last observed revenue for the other three targets.

## What this does not show yet

- The test rows were drawn at random from all months and were also used to choose between candidates. A forecast has to work on **later** months, so the next step is to fit and tune on earlier months, hold back a later block, and compare against both baselines on it.
- A single combined score can hide large misses for small dealerships or vehicle groups; errors should be reported per dealer and group.
- Revenue here comes from cleaned service costs; invoice totals would be a useful cross-check.

## Team and my role

Team Crane, four students. My part was the modelling stage: building the forecast-time features and training/test preprocessing, and comparing the three model families. Teammates led the baseline comparison, the business framing and the validation plan.

**Tools:** Python, pandas, scikit-learn, Power BI

<sub>Part of <a href="https://github.com/Harshmahajann">Harsh Mahajan's portfolio</a>.</sub>
