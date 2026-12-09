# Predicting Cervical Biopsy Outcomes from Patient Risk Factors

A careful feasibility study: can routine intake data (age, reproductive history, smoking, contraception, prior diagnoses) flag patients who deserve closer follow-up? **Short answer: there is signal, but no model here is good enough to use.** The project is built to show how to evaluate that honestly.

*BU Data Science Capstone (DX799), Fall 2026. Python, scikit-learn, PCA, clustering.*

## Key results

Dataset: UCI Cervical Cancer (Risk Factors), 858 patients from one Venezuelan hospital, **55 biopsy-positive (6.4%)**. Test set: 172 patients, only **11 positives**, so each correct catch moves recall by about 9 points.

| Model | CV ROC-AUC | Test ROC-AUC | Positives caught (of 11) |
|---|---|---|---|
| Logistic regression (tuned) | n/a (F1 0.26) | 0.588 | 4 |
| Linear SVM | 0.716 | 0.590 | 2 |
| RBF SVM | 0.701 | 0.556 | 1 |
| Polynomial SVM | 0.709 | 0.663 | 1 |
| **Decision tree** | 0.659 | 0.614 | **6** |
| Random forest | 0.682 | 0.611 | 3 |
| KNN | 0.671 | **0.687** | 1 |
| Gradient boosting | **0.714** | 0.577 | 0 |

Takeaways:
- **Best ranking is not best detection.** KNN had the highest test AUC but caught 1 of 11; the tree had an ordinary AUC but caught 6.
- **Best validation score failed on test.** Gradient boosting won cross-validation, then predicted every patient negative on the test set.
- **Unsupervised clusters were more striking.** Three Ward clusters (754 / 76 / 28 patients), built without the biopsy label, had biopsy-positive rates of **4.6%, 14.5%, 32.1%**.
- The same factors recurred across methods: years of hormonal contraceptive use, age, and prior HPV or cancer diagnoses.

**Recommendation in the report: do not deploy any of these models.** The value is in the data-collection and validation roadmap.

## Why the evaluation is the point

- **Metrics matched to the problem:** at a 6.4% base rate, accuracy is misleading, so I report ROC-AUC, recall, precision, and confusion matrices.
- **Leakage control:** the three screening-test columns (Hinselmann, Schiller, Citology) were excluded as predictors because they sit on the same diagnostic pathway as the biopsy.
- **Imbalance handling:** class weights where supported. No resampling or threshold tuning, because 44 training positives would just overfit it.
- **Scaling inside the pipeline:** StandardScaler fit on training folds only for distance-based models.
- **Known flaw, stated openly:** median imputation was computed on all 858 rows before the split. I expect a small effect but did not re-run to measure it; the fix is putting the imputer inside the cross-validation pipeline.

## Limitations

55 positives and 11 test positives; one hospital; self-reported features; Dx fields of uncertain recording time; many models compared on a single test set (so the best score is optimistic); no calibration, external validation, or fairness audit.

## Next steps (from the report)

Audit when each field is recorded; move imputation into the pipeline with missingness indicators; SMOTE inside folds plus threshold tuning to a clinician-agreed sensitivity target; nested CV with confidence intervals; validate the cluster finding on a larger multi-site dataset; add SHAP and calibration checks.

## Ethics

Public, de-identified data, but reproductive and sexual health histories are sensitive. No claim here is causal, and nothing in this project should guide patient care.

## Repository structure

`

## Reproduce

1. Download the UCI Cervical Cancer (Risk Factors) dataset (Fernandes et al., 2017).
2. `pip install -r requirements.txt`
3. Run the notebook top to bottom (random seed fixed for reproducibility).
