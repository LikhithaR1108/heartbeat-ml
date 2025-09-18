# Heart Disease Prediction — Proof of Work
**Author:** Likhitha Raavi  
**Run Timestamp:** 2025-09-18 05:05:38

## Dataset Snapshot
|   age |   sex |   cp |   trestbps |   chol |   fbs |   restecg |   thalach |   exang |   oldpeak |   slope |   ca |   thal |   target |
|------:|------:|-----:|-----------:|-------:|------:|----------:|----------:|--------:|----------:|--------:|-----:|-------:|---------:|
|    63 |     1 |    3 |        145 |    233 |     1 |         0 |       150 |       0 |       2.3 |       0 |    0 |      1 |        1 |
|    37 |     1 |    2 |        130 |    250 |     0 |         1 |       187 |       0 |       3.5 |       0 |    0 |      2 |        1 |
|    41 |     0 |    1 |        130 |    204 |     0 |         0 |       172 |       0 |       1.4 |       2 |    0 |      2 |        1 |
|    56 |     1 |    1 |        120 |    236 |     0 |         1 |       178 |       0 |       0.8 |       2 |    0 |      2 |        1 |
|    57 |     0 |    0 |        120 |    354 |     0 |         1 |       163 |       1 |       0.6 |       2 |    0 |      2 |        1 |

## Class Balance
|   class |   count |
|--------:|--------:|
|       1 |     165 |
|       0 |     138 |

## Models & Metrics
|                     |   Accuracy |   Precision |   Recall |   F1-score |   ROC-AUC |
|:--------------------|-----------:|------------:|---------:|-----------:|----------:|
| Logistic Regression |     0.8361 |      0.8485 |   0.8485 |     0.8485 |    0.9091 |
| Decision Tree       |     0.8197 |      0.8056 |   0.8788 |     0.8406 |    0.8409 |
| Random Forest       |     0.7869 |      0.75   |   0.9091 |     0.8219 |    0.9113 |

**Best Model:** Logistic Regression (Accuracy = 0.8361)

## Notes on Trade-offs
- In heart disease prediction, recall is critical to minimize false negatives (missing actual cases).
- Class weights were used for LR/RF to handle any class imbalance.

## Saved Artifacts
- EDA figures: distributions, class balance, correlation heatmap
- Confusion matrices and ROC curves per model
- Per-model text reports in this folder
- `model_performance.csv` and best model file `best_model_logistic_regression.joblib`


**Environment**
- Python: 3.12.11 (Linux 6.1.123+)
- NumPy: 2.0.2
- Pandas: 2.2.2
- scikit-learn: (imported)
