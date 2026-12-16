# Customer Liquidity Stress Prediction Using Machine Learning

## Project Overview

This project develops an end-to-end machine learning solution to predict whether a customer is likely to experience liquidity stress within the next 30 days.

The solution uses customer demographic information, account balances and historical financial transaction patterns to identify potential liquidity stress.

## Project Objective

To develop a classification model capable of identifying customers at risk of liquidity stress within the next 30 days.

## Dataset

The project uses:
- 40,000 labelled training records.
- 30,000 unlabelled test records.
- 182 predictive features.

The target variable is `liquidity_stress_next_30d`:
- 0: No liquidity stress.
- 1: Liquidity stress.

## Methodology

The project followed these stages:

1. Data loading and exploration.
2. Exploratory Data Analysis (EDA).
3. Data preprocessing.
4. Numerical feature scaling.
5. Categorical feature encoding.
6. Model development and comparison.
7. Prediction threshold optimisation.
8. Permutation feature importance.
9. Final model training and test prediction.

## Models Evaluated

- Logistic Regression
- Random Forest Classifier
- HistGradientBoosting Classifier

## Model Performance

HistGradientBoosting achieved the strongest overall validation performance.

| Metric | Result |
|---|---:|
| ROC-AUC | 0.8717 |
| Average Precision | 0.6071 |
| Optimised Precision | 54.71% |
| Optimised Recall | 59.58% |
| Optimised F1-score | 57.04% |

The selected candidate classification threshold was 0.26.

## Key Findings

Monthly average account balances, deposit values and withdrawal-related transaction features were among the most important predictors.

## Final Predictions

The final model generated predictions for 30,000 test customers:

- No liquidity stress: 24,903
- Liquidity stress: 5,097

## Tools and Technologies

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- GitHub

## Project Files

- `liquidity_stress_ML_Prediction.ipynb` – Complete machine learning workflow, analysis and results.

## Conclusion

This project demonstrates the application of machine learning to customer financial transaction data for identifying potential future liquidity stress and supporting proactive financial risk monitoring.

## Author

BELLO OLALEKAN GROUP 177: Machine Learning Project – Customer Liquidity Stress Prediction
