# Hospital Readmission Prediction

**Authors:** Noah Cuau and Lucas Diaz (Group F10)

## Goal
Predict whether a diabetic patient will be readmitted to hospital, and when (no readmission, within 30 days, after 30 days), to help prioritise patient follow-up.

## Files
- `data/diabetic_data.csv`: raw data (101,766 encounters, 71,518 patients)
- `data/IDS_mapping.csv`: code mappings for admission and discharge types
- `cleaning.ipynb`: data cleaning and one-hot / ordinal encoding (produces the cleaned CSV files used by `IDS2026_HW10.ipynb`)
- `main.ipynb`: main pipeline. Patient-level split, three-class XGBoost, and comparison with Logistic Regression, KNN and Random Forest
- `main_corrige.ipynb`: corrected version with the binary task (readmitted or not) and the three-class task
- `models.ipynb`: first modelling experiments (earlier split, kept for reference)
- `IDS2026_HW10.ipynb`: homework report
- `model_metrics_comparison.png`: test-set comparison of the models (Figure 2)

## How to run
1. Install the libraries: `pip install pandas numpy scikit-learn xgboost matplotlib jupyter`
2. Run `main.ipynb` (reads `data/diabetic_data.csv` directly).
3. Optional: run `cleaning.ipynb` first if you want to reproduce the cleaned files used by the homework.

## Data split
To avoid leakage, the same patient never appears in more than one split. We use a stratified group split into 10 folds: 7 folds for training (about 70%), 1 for validation and 2 for test, giving a final 70/15/15 split. Oversampling, when used, is applied to the training set only.

## Results (test set)

Metrics are macro-F1 as the main measure, since the classes are imbalanced.

| Task | Model | Accuracy | Macro-F1 | ROC-AUC |
|---|---|---|---|---|
| Binary (readmitted or not) | Baseline (majority) | 0.539 | 0.350 | 0.500 |
| Binary (readmitted or not) | **XGBoost** | **0.658** | **0.648** | **0.715** |
| Three classes | Baseline (majority) | 0.539 | 0.234 | 0.500 |
| Three classes | **XGBoost** | **0.596** | **0.423** | **0.687** |

Other three-class models (macro-F1): Logistic Regression 0.392, KNN 0.351, Random Forest 0.334. See `model_metrics_comparison.png`.

## Limitations
- The data cover 1999–2008 and 130 hospitals, with no hospital identifier.
- Diagnoses are coded into broad categories, weight is missing for 97% of encounters, and HbA1c for 83%.
- Results are not directly comparable with studies that predict readmission within 30 days only.
- Class weights and threshold tuning raise macro-F1 for the rare class at the cost of accuracy.