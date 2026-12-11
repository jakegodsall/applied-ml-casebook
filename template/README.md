# Problem Title

> One-sentence description of the problem and dataset.

**Type:** <!-- Binary classification / Regression / etc. -->
**Metric:** <!-- Primary metric and why -->
**Data source:** <!-- Link or description -->

---

## 1. Problem Definition

- **Target:** what are we predicting?
- **User / use case:** who uses this model and how?
- **Metric:** chosen metric and justification
- **Baseline:** what does a naive predictor score?
- **What counts as good:** threshold for a useful model

## 2. Data Understanding

- **Data dictionary:** key columns and types
- **Quality issues:** missing values, outliers, inconsistencies
- **Target distribution:** class balance / skewness
- **Leakage risks:** any columns that could leak the target

## 3. Validation Strategy

- **Split approach:** (e.g. stratified 5-fold CV, time-based split)
- **Justification:** why this split reflects production conditions
- **Test set policy:** held out until final evaluation only

## 4. Baselines

| Model | CV Score | Notes |
|-------|----------|-------|
| DummyClassifier (most frequent) | | |
| Logistic Regression / Linear baseline | | |

## 5. Preprocessing and Features

- **Numeric:** imputation strategy, scaling
- **Categorical:** encoding strategy
- **New features:** engineered features and rationale
- **Pipeline:** all transforms inside `Pipeline` / `ColumnTransformer`

## 6. Model Comparison

| Model | Mean CV Score | Std | Notes |
|-------|--------------|-----|-------|
| | | | |
| | | | |

Folds: same splits used for all models.

## 7. Tuning

- **Model(s) selected:** and why
- **Search strategy:** (e.g. RandomizedSearchCV, Optuna)
- **Budget:** max iterations / time
- **Best params:**

| Param | Value |
|-------|-------|
| | |

## 8. Final Evaluation

> Test set used exactly once here.

- **Test score:**
- **Threshold analysis:** (if applicable)
- **Calibration:** reliability diagram
- **Error analysis:** where does the model fail?

## 9. Interpretation

- **Permutation importance:** top features
- **PDP / ICE:** key feature effects
- **SHAP:** summary plot and notable interactions

## 10. Conclusions

- **What worked:** techniques that improved performance
- **What didn't:** dead ends and why
- **Limitations:** data, model, or scope constraints
- **Next steps:** what would you try with more time

---

## How to copy this template for a new problem

```bash
cp -r template/ problems/<problem-name>/
cd problems/<problem-name>/
# rename or update README.md, then start in 01_eda.ipynb
```

1. Copy the `template/` folder to `problems/<problem-name>/`.
2. Drop raw data into `data/raw/` (never commit large files — use `.gitignore`).
3. Work through the notebooks in order; keep reusable logic in `src/`.
4. Run `make data` → `make train` → `make report` to verify full reproducibility before marking the problem done.
