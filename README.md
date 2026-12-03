# Credit Card Default Prediction Using Feature Engineering

## Project Overview
This project aims to predict whether a credit card customer will default on their next month's payment using Machine Learning.

The project uses the Default of Credit Card Clients dataset from Kaggle and focuses on feature engineering and data preprocessing techniques.

## Dataset
- Source: Kaggle
- Dataset: Default of Credit Card Clients
- Records: 30,000
- Target: `default.payment.next.month`

## Technologies Used
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Project Steps
1. Load and explore the dataset.
2. Identify missing values.
3. Perform data cleaning.
4. Apply One-Hot Encoding to categorical features.
5. Scale numerical features using StandardScaler.
6. Perform feature engineering.
7. Train a Random Forest Classifier.
8. Evaluate model performance.
9. Compare original and engineered features.
10. Identify important features.

## Feature Engineering
The project creates additional features such as:
- Credit Utilization
- Average Payment Status
- Maximum Payment Delay
- Total Bill Amount
- Total Payment Amount
- Payment-to-Bill Ratio
- Bill Amount Change

## Model Evaluation
The model is evaluated using:
- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC
- Confusion Matrix

## Objective
To understand how feature engineering and preprocessing techniques can influence machine learning model performance.

## Dataset Download
https://www.kaggle.com/datasets/uciml/default-of-credit-card-clients-dataset

## Disclaimer
This project is developed for educational purposes only and is not intended for real-world credit approval decisions.
