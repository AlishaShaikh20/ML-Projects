# Linear Regression – Medical Insurance Cost Prediction

## Overview
This project uses Linear Regression to predict medical insurance charges based on personal information such as age, BMI, sex, smoking status, and number of children.

I built this project while learning the fundamentals of supervised machine learning and regression using Python and Scikit-learn.

## Dataset

**Source:** [Medical Insurance Cost Dataset – Kaggle](https://www.kaggle.com/datasets/mosapabdelghany/medical-insurance-cost-dataset)

- Total records: 1,338
- Total columns: 7

### Features Used
- Age
- Sex
- BMI
- Number of children
- Smoking status

**Target variable:** `charges`

*Note: The `region` column was excluded from the model.*

## Steps Performed

1. Loaded the dataset using Pandas.
2. Explored the data and visualized the relationship between BMI and insurance charges using a scatter plot.
3. Converted categorical values in `sex` and `smoker` into numerical values using manual mapping.
4. Separated the input features (X) and target variable (y).
5. Split the dataset into training and testing sets using an 80:20 ratio.
6. Trained a Linear Regression model using Scikit-learn.
7. Generated predictions on the test dataset.
8. Evaluated the model using R², MAE, MSE, and RMSE.

## Model Performance

The model was evaluated on the test dataset.

| Evaluation Metric | Result |
|---|---:|
| R² Score | 0.7811 |
| Mean Absolute Error (MAE) | 4,213.48 |
| Mean Squared Error (MSE) | 33,979,257.05 |
| Root Mean Squared Error (RMSE) | 5,829.17 |

The R² score indicates that the model explains approximately 78.11% of the variation in insurance charges on the test dataset.

## What I Learned

- Understanding how Linear Regression works.
- Handling categorical data using manual mapping.
- Separating features and target variables.
- Performing train-test splitting.
- Training and testing a regression model.
- Understanding evaluation metrics such as R², MAE, MSE, and RMSE.
- Using data visualization to explore relationships between variables.

## Tools and Libraries

- Python
- Pandas
- Seaborn
- Matplotlib
- Scikit-learn
- Google Colab

## Conclusion

This project helped me understand how Linear Regression can be used for predicting continuous numerical values. It also gave me practical experience with data preprocessing, model training, prediction, and evaluation using a real-world dataset.
