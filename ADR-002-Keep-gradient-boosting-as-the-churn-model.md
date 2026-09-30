# 🏛️ ADR-002: Keep gradient boosting as the churn model

| | |
|---|---|
| **Status** | Proposed (PR for #11) |
| **Date** | 2026-09-30 |
| **Deciders** | Product Owner (kimzed), reviewer of the #11 PR |

## Context

#11 asked to "improve the model, maybe try XGBoost". The Retention team calls the top of a ranked list each week (about 500 customers), so what matters is how many real leavers sit at the top, not accuracy at a 0.5 threshold. The model today is the notebook's `GradientBoostingClassifier(n_estimators=200, max_depth=3)` behind one-hot encoding and scaling.

## Options considered

All candidates use the same features (`features.py`) and preprocessing, on the same 5 stratified folds (seed 42) of the 10,000-row synthetic extract. Run: `uv run python -m tulip_churn.compare`, which writes `reports/model_comparison.md`.

| Model | ROC AUC | PR AUC | Precision top 10% | Recall top 10% |
|---|---|---|---|---|
| Gradient boosting (current) | 0.801 ± 0.008 | 0.522 ± 0.014 | 0.611 ± 0.017 | 0.322 ± 0.009 |
| XGBoost | 0.799 ± 0.010 | 0.520 ± 0.010 | 0.603 ± 0.015 | 0.318 ± 0.008 |
| HistGradientBoosting, class-weighted | 0.788 ± 0.006 | 0.505 ± 0.011 | 0.597 ± 0.022 | 0.314 ± 0.011 |
| Logistic regression, class-weighted | 0.757 ± 0.013 | 0.453 ± 0.021 | 0.540 ± 0.025 | 0.284 ± 0.013 |
| Logistic regression | 0.757 ± 0.012 | 0.454 ± 0.020 | 0.540 ± 0.032 | 0.284 ± 0.017 |

Ceiling: the synthetic data comes from a known formula (`synthetic.py`). Scoring with that true formula gives ROC AUC **0.810** and top-10% precision **0.628**. No model can do better on this data, and the current model is within about one point of it.

## Decision

Keep **gradient boosting** as it is. XGBoost is within noise of it and would add a dependency to the scoring service. Class weighting does not help ranking. It only shifts probabilities, and that is the decision threshold's job. The comparison stays in the repo so it can be re-run on the real extract, or when features change.

## Consequences

- No retrain or redeploy is needed for this decision. #46 still covers the live model.
- `xgboost-cpu` is a dev dependency only, used by the comparison.
- A better model needs **new signal, not a new algorithm**: for example CRM data available at scoring time (#36) or contact history. On the real Kaggle-style extract the ranking may differ, so re-run the comparison before the pilot.
- If the real extract changes the ranking, a new ADR replaces this one.
