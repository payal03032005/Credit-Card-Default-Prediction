# Credit Card Default Prediction Using Feature Engineering

## 📌 Project Overview

This project focuses on predicting whether a credit card customer will default on their next month's payment using Machine Learning.

It uses the **Default of Credit Card Clients** dataset from Kaggle and implements feature engineering techniques to create meaningful features from existing customer data.

A Random Forest Classifier is trained using both original and engineered features to compare model performance.

## 🎯 Project Objectives

- Load and explore the credit card dataset.
- Identify missing values.
- Perform One-Hot Encoding on categorical features.
- Scale numerical features using StandardScaler.
- Create meaningful features using Feature Engineering.
- Train a Random Forest Classifier.
- Evaluate model performance using different metrics.
- Compare original and feature-engineered models.

## 📂 Dataset

**Dataset Name:** Default of Credit Card Clients

**Source:** Kaggle

**Download:** https://www.kaggle.com/datasets/uciml/default-of-credit-card-clients-dataset

**Dataset File:** `UCI_Credit_Card.csv`

**Target Variable:** `default.payment.next.month`

- `0` – No Default
- `1` – Default

Download the CSV file from Kaggle and place it in the same directory as the Jupyter Notebook.

## 🛠️ Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

## ⚙️ Project Implementation Steps

### Step 1: Load Dataset and Explore Missing Values
- Load the CSV dataset using Pandas.
- Explore the dataset structure.
- Identify missing values.
- Remove duplicate records.

### Step 2: One-Hot Encoding
- Identify categorical columns.
- Apply One-Hot Encoding to SEX, EDUCATION, and MARRIAGE.
- Convert categorical values into numerical features.

### Step 3: Numerical Feature Scaling
- Split the dataset into training and testing sets.
- Apply StandardScaler to numerical features.
- Use SimpleImputer to handle missing values.
- Build a reusable preprocessing pipeline.

### Step 4: Random Forest Model Training
- Train a Random Forest Classifier.
- Generate predictions using testing data.
- Evaluate the model using:
  - Accuracy
  - Precision
  - Recall
  - F1-Score
  - ROC-AUC
  - Confusion Matrix

### Step 5: Feature Engineering and Performance Comparison

Create the following additional features:

| Engineered Feature | Description |
|---|---|
| Credit Utilization | Latest bill amount divided by credit limit |
| Payment-to-Bill Ratio | Total payment divided by total bill |
| Total Bill Amount | Sum of monthly bill amounts |
| Total Payment Amount | Sum of monthly payment amounts |
| Average Payment Status | Average repayment status |
| Maximum Payment Delay | Maximum repayment status |
| Bill Amount Change | Difference between latest and oldest bill |

Train another Random Forest model using the engineered features and compare its performance with the baseline model.

## 🤖 Machine Learning Algorithm

**Random Forest Classifier**

Random Forest is a supervised Machine Learning algorithm that combines multiple decision trees to perform classification.

It is used in this project to predict whether a customer is likely to default on credit card payments.

## 📊 Model Evaluation

The project compares two models:

1. Baseline Random Forest Model
2. Feature-Engineered Random Forest Model

The following metrics are used:

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC

Feature importance analysis is also performed to identify the contribution of engineered features.

## 💻 Installation and Execution

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/credit-card-default-prediction.git
```

### 2. Navigate to the Project Folder

```bash
cd credit-card-default-prediction
```

### 3. Install Required Libraries

```bash
pip install pandas numpy matplotlib scikit-learn jupyter
```

### 4. Download the Dataset

Download `UCI_Credit_Card.csv` from Kaggle and place it in the project folder.

### 5. Run Jupyter Notebook

```bash
jupyter notebook
```

Open the notebook and execute all cells sequentially.

## 📁 Project Structure

```text
Credit-Card-Default-Prediction/
│
├── Credit_Card_Default_Prediction.ipynb
├── UCI_Credit_Card.csv
└── README.md
```

## ✨ Key Learning Outcomes

- Understanding dataset exploration and preprocessing.
- Applying One-Hot Encoding and StandardScaler.
- Creating meaningful features using Feature Engineering.
- Building reusable Python functions.
- Training a Random Forest classification model.
- Evaluating and comparing Machine Learning models.
- Understanding the importance of feature selection and model performance.

## 📝 Conclusion

This project demonstrates an end-to-end Machine Learning workflow for credit card default prediction.

It highlights the importance of data preprocessing and feature engineering in developing classification models.

By comparing the baseline and feature-engineered Random Forest models, the project evaluates how additional features influence prediction performance.

## ⚠️ Disclaimer

This project is developed for educational purposes only. It is not intended for making actual credit approval or financial decisions.

## 👩‍💻 Author

**Your Name**

Payal Sune
