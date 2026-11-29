# Hospital Readmission Prediction

**Authors:** Noah Cuau and Lucas Diaz (Group F10)

## Goal
Predict whether a diabetic patient will be readmitted to hospital (yes or no), to help prioritise patient follow-up.

## Files
- `data/diabetic_data.csv`: raw data
- `cleaning.ipynb`: data cleaning
- `models.ipynb`: models and evaluation
- `IDS2026_HW10.ipynb`: homework report

## How to run
1. Install the libraries: `pip install pandas numpy scikit-learn xgboost matplotlib jupyter`
2. Run `cleaning.ipynb`.
3. Run `models.ipynb`.

## Result
Our best model is XGBoost. On the test set, its macro F1 is 0.649, compared with 0.350 for the baseline. These results may be optimistic because the same patient can appear in both training and test data.