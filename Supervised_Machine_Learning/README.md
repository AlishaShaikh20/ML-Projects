
# Supervised Machine Learning

These are my supervised learning projects—both regression and classification—built while learning ML fundamentals in Python and Scikit-learn. Each folder has the notebook, dataset (where included), and its own README with full steps and results.

## Projects

| Project | Type | Model(s) | Main Result | Link |
|---|---|---|---|---|
| **Insurance Cost Prediction** | Regression | Linear Regression | R²: `0.78`, RMSE: `~5,800` | [LinearRegression](./LinearRegression) |
| **Employee Turnover Prediction** | Binary Classification | Logistic Regression (Baseline, L1, L2) | Accuracy: `~87.0%` with L1 | [Logistic_Regression](./Logistic_Regression) |
| **Iris Flower Classification** | Multi-class Classification | KNN, Gaussian Naive Bayes, Logistic Regression | `1.00` accuracy (small dataset) | [KNN_and_Naive_Bayes](./KNN_and_Naive_Bayes) |
| **ShopSmart Purchase Prediction** | Classification | Decision Tree | F1 Score: `0.634` | [Decision_Tree](./Decision_Tree) |
| **CreditWise Loan Approval** | Binary Classification | Logistic Regression, KNN, Naive Bayes | F1 Score: `0.79` | [CreditWise_Loan_Approval_System](./CreditWise_Loan_Approval_System) |

## What I practiced here
- Cleaning tabular data, encoding categorical columns, and splitting train/test sets properly
- Picking the right metric for the problem (R²/RMSE for regression, accuracy vs. F1 when classes might be imbalanced)
- Comparing multiple baseline models side by side instead of trusting just one
- Seeing how regularization (L1/L2) actually changes model performance

## Tools Used
`Python` · `Pandas` · `NumPy` · `Scikit-learn` · `Matplotlib` · `Seaborn` · `Jupyter Notebook`
