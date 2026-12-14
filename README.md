# Lab 18 — Model Evaluation: Diagnosing a Metric That Chose Itself

## ECON 5200 — Causal Machine Learning & Applied Analytics

### Overview

This lab looks at how choosing different evaluation metrics can lead to different conclusions about which model performs best. It also looks at bootstrap confidence intervals, decision thresholds, and the costs of incorrect predictions.

### Key Results

| Metric | Winning model | Reference value |
|---|---|---:|
| Accuracy | Gradient boosting | 0.8923 |
| ROC AUC | Random forest | 0.8981 |
| Average precision | Gradient boosting | 0.7189 |
| Minimum cost | Logistic regression | 0.4347 |

### Paired Bootstrap Results

| Comparison | Expected 95% confidence interval |
|---|---|
| Forest vs. boosting — Accuracy | [-0.0087, 0.0033] |
| Forest vs. boosting — ROC AUC | [0.0020, 0.0135] |
| Forest vs. boosting — Average precision | [-0.0201, 0.0125] |
| Logistic vs. forest — Minimum cost | [-0.0337, 0.0347] |

### Main Takeaway

Different metrics can produce different winners, but that doesn't necessarily mean one model is better than another. The random forest's lead in ROC AUC is the only one supported by the expected paired confidence intervals. I think the main takeaway is that we should decide which metric matters most before looking at the results.

### Repository Contents

- Lab 18 Jupyter notebook — completed code, diagnoses, and written answers.
- `src/evaluation.py` — evaluation functions, including the paired bootstrap function.
- `README.md` — summary of the lab and its findings.

### Note on Results

Some of my results differed slightly from the expected output. My paired ROC AUC gap was 0.0078 when rounded to four decimal places, but the original check cell still returned an assertion error. I left the original check unchanged and included the discrepancy in my submission.
