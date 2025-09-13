# Cell-Phone-Price-Prediction
Cell Phone Price Analysis and Prediction – Actionable Insights and Solutions Delivered
## Cell Phone Price Prediction – Machine Learning Project
📌 Project Overview

This project focuses on predicting the price range of mobile phones based on their specifications. Using a dataset with various phone features (battery, RAM, screen size, etc.), different machine learning classification models were trained and evaluated to classify phones into predefined price categories.

## Objectives

Perform data preprocessing and exploratory data analysis (EDA).

Identify which features contribute most to mobile phone pricing.

Train multiple ML classification models.

Evaluate and compare models to select the best one.

## Dataset

Features (examples – may vary in your dataset):

Battery Power

RAM

Screen Resolution

Internal Storage

Processor Speed

Primary/Secondary Camera

4G/3G support

Target Variable: price_range

0 → Low Cost

1 → Medium Cost

2 → High Cost

3 → Very High Cost

## Tech Stack

Programming: Python (Jupyter Notebook)

Libraries:

Pandas, NumPy – Data processing

Matplotlib, Seaborn – Visualization

Scikit-learn – ML models & evaluation

## Workflow

Data Preprocessing

Checked for null values and data consistency.

Normalized/standardized numerical features where necessary.

Exploratory Data Analysis (EDA)

Correlation heatmap to see feature impact on price.

Feature distributions for RAM, battery power, screen size, etc.

Insights on which specs most influence price.

Modeling

Applied classification models:

Logistic Regression

Decision Tree

Random Forest

Support Vector Machine (SVM)

K-Nearest Neighbors (KNN)

Hyperparameter tuning for performance improvement.

Evaluation

Metrics: Accuracy, Precision, Recall, F1-score.

Confusion matrix and classification report for detailed comparison.

## Key Insights

RAM was the most important factor in predicting price range.

Other strong predictors: battery power, pixel density, and processor speed.

Ensemble methods (Random Forest, Gradient Boosting) performed better than simple models.

## Results

Achieved high classification accuracy on test data.

Random Forest and SVM gave the best balance of accuracy and generalization.

Built a predictive model that can be used for pricing strategy analysis in the mobile market.
