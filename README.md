# Customer Churn Prediction with XGBoost

A beginner-friendly machine-learning project that predicts whether a telecom customer will leave the company.

## Project Overview
The project uses XGBoost classification to predict customer churn using demographic, subscription, and billing information.

## Dataset
Telco_customer_churn.xlsx: 7,043 customers and 33 original columns. Target: Churn Value (0 = stayed, 1 = left).

## Workflow
1. Load and explore the dataset.
2. Clean columns and handle blank values.
3. Encode categorical features.
4. Create stratified training and test sets.
5. Train an XGBoost classifier.
6. Evaluate using a confusion matrix and explore model parameters.

## Tools
Python, pandas, NumPy, scikit-learn, XGBoost, Matplotlib, Jupyter Notebook, openpyxl.

## How to Run
1. Place Telco_customer_churn.xlsx beside customer_churn_prediction.ipynb.
2. Install dependencies: pip install notebook pandas numpy scikit-learn xgboost matplotlib openpyxl
3. Run jupyter notebook and execute the cells in order.

## What You'll Learn
Data cleaning, one-hot encoding, stratified splitting, XGBoost classification, and confusion matrix interpretation.

## Note
This is an educational demonstration. The current notebook uses the test set for early stopping; a separate validation set is recommended for rigorous evaluation.

## Author
Alia Al Qadri
Researcher | Data Analyst | Machine Learning
