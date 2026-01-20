# Employee Churn Prediction

This project analyzes employee data to predict churn (attrition) and identify key factors contributing to employee turnover.

## Project Overview

The goal of this analysis is to:
1.  **Analyze** the distribution of employee data (salary, age, satisfaction).
2.  **Engineer Features** that might better explain churn (e.g., `Loyalty_Score`, `Performance_Per_Hour`).
3.  **Build Predictive Models** to classify employees as likely to churn or not.

## Key Findings

-   **Top Predictors of Churn**:
    1.  **Employee Satisfaction Score**: Lower satisfaction is a strong indicator of churn.
    2.  **Training Hours**: The amount of training received significantly impacts retention.
    3.  **Loyalty Score**: A composite metric of tenure and satisfaction.
-   **Model Performance**:
    -   Random Forest and Voting Classifiers achieved the highest accuracy (~90%).
    -   Logistic Regression struggled with the data distribution (~51% accuracy).

## Installation & Usage

1.  **Clone the repository**:
    ```bash
    git clone [https://github.com/YOUR_USERNAME/employee-churn-analysis.git](https://github.com/YOUR_USERNAME/employee-churn-analysis.git)
    cd employee-churn-analysis
    ```

2.  **Install dependencies**:
    ```bash
    pip install -r requirements.txt
    ```

3.  **Run the analysis**:
    ```bash
    python churn_analysis.py
    ```

## Models Used
-   Logistic Regression
-   Random Forest Classifier (Best Performer)
-   Decision Tree
-   K-Nearest Neighbors (KNN)
-   Voting Classifier (Ensemble)

## Visualizations
The script generates a `feature_importance.png` demonstrating which factors most heavily influence the model's predictions.