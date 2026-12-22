# Linear Regression – Medical Insurance Cost Prediction

## Overview
This project uses Linear Regression to predict medical insurance charges based on different features such as age, BMI, smoking status, and number of children.

## Dataset

**Source:** [Medical Insurance Cost Dataset – Kaggle](https://www.kaggle.com/datasets/mosapabdelghany/medical-insurance-cost-dataset)

The dataset contains information about 1,338 individuals and 7 columns.

**Target variable:** `charges`

Features used:
- Age
- Sex
- BMI
- Number of children
- Smoking status
- Region

**Target variable:** `charges`

## Steps Performed
1. Loaded and explored the dataset.
2. Checked for missing values and understood the data.
3. Preprocessed categorical features using encoding.
4. Split the dataset into training and testing sets.
5. Trained a Linear Regression model.
6. Evaluated the model using the R² score.

## Model Performance

**R² Score: 0.7811**

The model explains approximately 78.11% of the variation in insurance charges on the test dataset.

## What I Learned
- Understanding Linear Regression.
- Handling categorical features through encoding.
- Splitting data into training and testing sets.
- Training a regression model using Scikit-learn.
- Evaluating model performance using the R² score.

## Conclusion
This project helped me understand how Linear Regression works on a real-world dataset and how different features can be used to predict continuous numerical values.
