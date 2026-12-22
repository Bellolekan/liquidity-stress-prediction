# Customer Liquidity Stress Prediction

**Programme:** Data Science and Machine Learning  
**Institution:** The Incubator Hub  
**Group:** 177  
**Project:** End-to-end machine learning solution for predicting customer liquidity stress within 30 days  
**Contributors:** Bello Olalekan and Group 177

## Project overview

This project uses customer information and six months of financial transaction records to predict whether a customer may experience liquidity stress within the next 30 days. The objective is to identify useful patterns in customer balances and transaction behaviour and evaluate machine-learning models for this prediction task.

## Dataset

The assignment dataset contains:

- Training data: 40,000 rows and 184 columns.
- Test data: 30,000 rows and 183 columns.
- Target: `liquidity_stress_next_30d`.
- Target distribution in the training data: 34,000 class 0 (85%) and 6,000 class 1 (15%).

The original assignment datasets are not included in this repository because they were supplied for the project and should remain private unless permission to share them has been granted.

To run the notebook, place the three authorised dataset files in the same directory as the notebook:

- `Train (1).csv`
- `Test.csv`
- `data_dictionary.csv`

## Methodology

1. Load and inspect the training data, test data and data dictionary.
2. Explore the target distribution, customer characteristics and transaction patterns.
3. Remove the customer ID from model inputs and separate the target variable.
4. Split the training data into stratified 80% training and 20% validation subsets.
5. Scale numerical features and one-hot encode categorical features using preprocessing.
6. Train and compare Logistic Regression, Random Forest and HistGradientBoosting.
7. Evaluate models using accuracy, precision, recall, F1-score, ROC-AUC and average precision.
8. Examine a range of classification thresholds and select 0.26 as a candidate threshold based on validation F1-score.
9. Use permutation importance to examine influential features.
10. Fit the final HistGradientBoosting model on all 40,000 training records and generate predictions for the 30,000 test records.

## Validation results

| Model | Accuracy | Precision | Recall | F1-score | ROC-AUC | Average precision |
|---|---:|---:|---:|---:|---:|---:|
| Logistic Regression | 68.98% | 28.37% | 70.08% | 40.39% | 0.7532 | 0.3553 |
| Random Forest | 86.24% | 56.04% | 38.25% | 45.47% | 0.8011 | 0.5081 |
| HistGradientBoosting | 88.00% | 76.20% | 29.08% | 42.10% | 0.8717 | 0.6071 |

At the candidate threshold of 0.26, the HistGradientBoosting validation results were:

- Precision: 54.71%
- Recall: 59.58%
- F1-score: 57.04%
- Confusion matrix: TN 6,208; FP 592; FN 485; TP 715.

The threshold was selected and evaluated on the same validation split, so this result may be optimistic and requires independent validation.

## Final prediction output

The final prediction file is `liquidity_stress_submission.csv`. It contains 30,000 rows and two columns:

- `ID`: customer identifier.
- `liquidity_stress_next_30d`: predicted class (0 or 1).

Prediction distribution:

- 24,903 predicted as no liquidity stress (0).
- 5,097 predicted as liquidity stress (1).

These are model predictions, not confirmed customer outcomes.

## Repository files

- `liquidity_stress_ML_Prediction.ipynb` — cleaned notebook containing the analysis, preprocessing, model training, evaluation and prediction workflow.
- `liquidity_stress_submission.csv` — final predictions for the test records.
- `Liquidity_Stress_Project_Report_Final.pdf` — project report.
- `requirements.txt` — Python package requirements.
- `README.md` — project overview and instructions.

## How to run

1. Create and activate a Python environment.
2. Install the packages listed in `requirements.txt`.
3. Place the three authorised dataset files listed in the Dataset section beside the notebook.
4. Open `liquidity_stress_ML_Prediction.ipynb` in Jupyter Notebook or JupyterLab.
5. Run the notebook cells in order.

Example installation command:

```bash
python -m pip install -r requirements.txt
```

## Limitations and next steps

The target is imbalanced, so accuracy alone does not adequately describe model performance. The candidate threshold was chosen on the validation data used to report its performance, which may lead to an optimistic estimate. The model has not been independently validated on a separate labelled dataset. Further independent validation, performance monitoring and regular evaluation would be required before any real-world use.

## References

1. The Incubator Hub — Data Science and Machine Learning course materials and project assignment brief.
2. Customer liquidity stress dataset and data dictionary supplied for the assignment.
3. Pandas documentation: https://pandas.pydata.org/docs/
4. NumPy documentation: https://numpy.org/doc/
5. Scikit-learn documentation: https://scikit-learn.org/stable/
6. Matplotlib documentation: https://matplotlib.org/stable/
