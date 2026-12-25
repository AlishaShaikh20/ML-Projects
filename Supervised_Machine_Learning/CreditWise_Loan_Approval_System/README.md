# CreditWise Loan Approval System

## Overview
Predicts whether a loan application should be approved or rejected based on applicant financial and personal information. The project explores machine learning techniques to improve consistency in loan approval predictions.

## Problem Statement
Loan approval decisions depend on several factors, including income, employment, credit history, and financial stability. This project uses supervised machine learning to predict loan approval outcomes based on historical applicant data.

## Features Used
Applicant/Coapplicant Income, Employment Status, Age, Marital Status, Dependents, Credit Score, Existing Loans, DTI Ratio, Savings, Collateral Value, Loan Amount, Loan Term, Loan Purpose, Property Area, Education Level, Gender, Employer Category.

## Models Compared
- Logistic Regression
- K-Nearest Neighbors (KNN)
- Gaussian Naive Bayes

## Results

### Baseline Models

| Model | Accuracy | F1 Score |
|---|---:|---:|
| Logistic Regression | 0.865 | 0.777 |
| Gaussian Naive Bayes | 0.865 | 0.769 |
| KNN | 0.760 | 0.571 |

### After Feature Engineering

Squared features were created for Credit Score and DTI Ratio to explore their nonlinear relationships with loan approval.

| Model | Accuracy | Precision | Recall | F1 Score |
|---|---:|---:|---:|---:|
| Logistic Regression | **0.880** | 0.785 | 0.836 | **0.810** |
| Gaussian Naive Bayes | 0.860 | **0.811** | 0.705 | 0.754 |
| KNN | 0.785 | 0.673 | 0.574 | 0.619 |

**Key Findings:**
- Logistic Regression achieved the highest accuracy and F1 score after feature engineering.
- Gaussian Naive Bayes achieved the highest precision.
- Feature engineering improved Logistic Regression's F1 score from 0.777 to 0.810.
- KNN showed comparatively lower performance across the experiments.

## Techniques Used
Data cleaning, missing-value imputation, exploratory data analysis, label encoding, one-hot encoding, feature engineering, feature scaling, train-test split, correlation analysis, and model evaluation.

## Tech Stack
`Python` · `Pandas` · `NumPy` · `Matplotlib` · `Seaborn` · `Scikit-learn`

## Methodology Note
In the current notebook, missing-value imputation and categorical feature encoding were performed before the train-test split. This introduces potential data leakage because preprocessing information from the test set is used during training preparation.

The reported scores are experimental results. A future improvement is to use a Scikit-learn Pipeline and ColumnTransformer to fit preprocessing steps only on training data and reevaluate model performance.

## Future Improvements
- Build a complete preprocessing and modeling pipeline.
- Perform cross-validation and hyperparameter tuning.
- Reevaluate performance after correcting preprocessing leakage.
- Develop a Flask or Streamlit web application for predictions.
- Explore model deployment and database integration.
