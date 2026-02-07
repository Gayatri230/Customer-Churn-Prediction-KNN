** Customer Churn Prediction using KNN
* Project Overview

This project predicts whether a telecom customer is likely to churn (leave the service) using the K-Nearest Neighbors (KNN) machine learning algorithm.
The goal is to help businesses identify at-risk customers and take proactive retention actions.

* Problem Statement

Customer churn is a major challenge for telecom companies. Retaining existing customers is cheaper than acquiring new ones.
This project builds a machine learning model to classify customers as:

Likely to churn

Likely to stay

-> Dataset

Name: Telco Customer Churn Dataset

Source: IBM Sample Dataset (Kaggle)

Target Variable: Churn

1 → Customer churned

0 → Customer stayed

-> Technologies Used

Python

Pandas, NumPy

Matplotlib

Scikit-learn

-> Data Preprocessing

The following steps were applied:

Removed irrelevant column (customerID)

Converted categorical variables into numerical format

Handled missing values in TotalCharges

Applied one-hot encoding for multi-category features

Scaled features using StandardScaler (important for KNN)

-> Model Used

Algorithm: K-Nearest Neighbors (KNN)

Why KNN?

Simple and intuitive

Works well for distance-based classification problems

Optimal K value selected using cross-validation

-> Model Evaluation

The model was evaluated using:

Accuracy Score

Confusion Matrix
Business Impact

-> This model can help companies:

Identify high-risk customers

Reduce customer loss

Improve customer retention strategies

Increase long-term revenue

-> Future Improvements

Try advanced models (Logistic Regression, Random Forest, XGBoost)

Handle class imbalance

Deploy the model using Flask or FastAPI

Add churn probability visualization

-> Conclusion

This project demonstrates an end-to-end machine learning workflow — from data preprocessing to model evaluation — using a real-world business problem.

Classification Report

These metrics help understand how well the model predicts churned and non-churned customers.
