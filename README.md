# Customer Churn Prediction in Telecom

A comparative study of machine learning classifiers for predicting customer churn, built as a term project for CSC 5825 (Intelligent Systems) at Wayne State University.

## Overview

Customer churn is a significant cost driver in the telecom industry. This project evaluates multiple classification approaches — from baseline models to ensemble methods — alongside dimensionality reduction and unsupervised clustering, to identify the most effective approach for predicting at-risk customers.

## Results Summary

| Model               | Accuracy | Precision | Recall | F1-Score | AUC   |
|---------------------|----------|-----------|--------|----------|-------|
| Logistic Regression | 0.807    | 0.769     | 0.724  | 0.741    | 0.856 |
| Naive Bayes         | 0.752    | 0.713     | 0.750  | 0.721    | 0.831 |
| Decision Tree       | 0.721    | 0.652     | 0.649  | 0.650    | 0.657 |

Logistic Regression achieved the best overall performance (80.7% accuracy, AUC 0.856). Ensemble methods (Bagging, AdaBoost) were also evaluated and further improved robustness over the baseline Decision Tree.

## Techniques Used

**Preprocessing**
- Missing value handling
- One-hot encoding for categorical features (gender, internet service type, etc.)
- Feature normalization
- Train / validation / test split: 70% / 10% / 20%

**Dimensionality Reduction**
- PCA applied to eliminate multicollinearity, retaining 95% of variance

**Classification Models**
- Logistic Regression
- Decision Tree
- Naive Bayes
- Bagging (variance reduction via bootstrap aggregation)
- AdaBoost (iterative reweighting of misclassified samples)

**Clustering**
- k-means (k=3) used to segment customers by behavioral and demographic features
- Cluster labels added as an engineered feature to improve classifier performance
- PCA used for 2D visualization of cluster separation

## Tech Stack

- Python 3
- scikit-learn
- Pandas
- NumPy
- Matplotlib / Seaborn
- Jupyter Notebook

## Project Structure

```
Customer-Churn-Prediction/
├── TermProjectCode_HQ8682.ipynb   # Full pipeline: preprocessing, models, evaluation
├── TermProjectReport_HQ8682.pdf   # Written report with methodology and results
└── README.md
```

## Key Findings

- Logistic Regression generalized well due to its simplicity and compatibility with PCA-transformed, normalized features
- Decision Trees overfit without regularization, limiting their test performance
- Naive Bayes performed reasonably well despite its feature independence assumption
- Adding k-means cluster labels as a feature marginally improved classifier performance by surfacing customer segmentation patterns

## Course

CSC 5825 — Intelligent Systems, Fall 2024
Department of Computer Science, Wayne State University
