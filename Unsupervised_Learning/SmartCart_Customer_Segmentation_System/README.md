# SmartCart Customer Segmentation System

## Overview

SmartCart Customer Segmentation System is an unsupervised machine learning project that groups e-commerce customers into meaningful segments based on their demographics, purchasing behaviour, spending patterns, and engagement.

The goal is to help businesses move beyond generic marketing strategies and make more informed, data-driven decisions through customer segmentation.

## Problem Statement

SmartCart currently applies the same marketing strategy to all customers, regardless of their purchasing behaviour or engagement.

This can lead to:
- Inefficient marketing campaigns.
- Missed opportunities to retain high-value customers.
- Difficulty identifying customers with low engagement or potential churn risk.
- Limited understanding of different customer spending patterns.

This project uses unsupervised learning techniques to discover natural customer groupings and identify actionable customer segments.

## Features Used

The segmentation process considers the following customer attributes:

- **Income and Recency**
- **Purchase Counts:** Web, Catalog, and Store
- **Web Visits**
- **Customer Complaints**
- **Product Spending Categories**
- **Demographic Information**
- **Household Information**

## Models Compared

Two clustering algorithms were implemented and compared:

1. **K-Means Clustering**
2. **Agglomerative Clustering**

## Results and Customer Segments

Four distinct customer segments were identified:

| Cluster | Customer Segment | Key Characteristics |
|---|---|---|
| 0 | Moderate Value Customers | Medium income, moderate spending, and average engagement. |
| 1 | High Value Customers | High income and spending, with frequent catalog and store purchases. |
| 2 | Low Spending Customers | Lower spending, high web visits, but relatively low conversion. |
| 3 | Loyal Premium Customers | High income and spending, with the highest engagement. |

### Key Insights

- **Cluster 3 – Loyal Premium Customers:** Identified as the most valuable segment, making it a priority for customer retention and loyalty initiatives.
- **Cluster 2 – Low Spending Customers:** Represents an opportunity for targeted promotions and strategies designed to improve conversion.
- **Cluster 0 – Moderate Value Customers:** Could benefit from personalized recommendations and engagement campaigns.
- **Cluster 1 – High Value Customers:** Offers opportunities for cross-selling and targeted product recommendations.

## Techniques Used

- Data Cleaning
- Exploratory Data Analysis
- Feature Engineering
- Feature Scaling
- Principal Component Analysis (PCA)
- K-Means Clustering
- Agglomerative Clustering
- Silhouette Score Evaluation
- Cluster Profiling and Interpretation

## Tech Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Future Improvements

- Develop an interactive dashboard for exploring customer segments.
- Introduce predictive churn scoring for individual customer segments.
- Deploy the segmentation system as a customer-insights API.

## Project Objective

The project demonstrates how unsupervised machine learning can uncover hidden patterns in customer data and translate them into actionable business insights for personalized marketing, customer retention, and business growth.
