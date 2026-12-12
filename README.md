# Employee Attrition Analysis

Exploratory analysis and classification of employee churn on a 100,000-record HR dataset, with engineered tenure and workload features.

Status: complete (exploratory). See [Results](#results) for an important caveat on the reported accuracy.

## Data

[`Data.csv`](Data.csv): 100,000 employees and 21 columns, covering department, job title, age, tenure, education, monthly salary, weekly hours, overtime, projects handled, sick days, remote-work frequency, training hours, promotions, satisfaction score, performance rating and the target `churn` (Yes/No). The source of the data is not recorded.

**Class balance:** 90.1% No and 9.9% Yes.

## Method

[`employee_retention_analysis.py`](employee_retention_analysis.py) runs the analysis end to end:

1. Cleaning, outlier inspection (IQR), one-hot encoding of categorical columns, standard scaling.
2. Engineered features, such as `Loyalty_Score` (years at company × satisfaction) and performance per working hour.
3. Correlation analysis against `churn`.
4. Classifiers: logistic regression, decision tree, k-nearest neighbours, random forest, and a hard-voting ensemble.

## Results

Re-running the script reproduces about 90% test accuracy for every tree and ensemble model (test set: 12,631 employees, 1,253 of whom churned):

| Model | Accuracy | Recall (churn = Yes) | F1 (churn = Yes) |
|:--|--:|--:|--:|
| Random forest | 90.08% | 0.00 | 0.00 |
| Decision tree | 90.08% | 0.00 | 0.00 |
| k-NN | 89.49% | 0.01 | 0.02 |
| Voting ensemble | 90.08% | — | — |

**These models do not yet predict churn.** 90.1% is exactly the share of employees who stay, so predicting "No" for everyone gives the same accuracy, and recall on employees who actually left is essentially zero. The earlier version of this README, which described random forest and voting as the best performers at about 90%, should be read in that light.

## Next steps

- Report recall, precision, F1 and PR-AUC for the minority class instead of accuracy.
- Handle the imbalance with class weights, threshold tuning on a validation split, or resampling inside cross-validation.
- Check whether any feature carries signal at all: the strongest correlations with churn are below |r| = 0.01, which suggests the label may be close to independent of the features (as in many synthetic HR datasets).

## Running

```bash
pip install -r requirements.txt
python employee_retention_analysis.py
```
