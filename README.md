# Bank Customer Churn Prediction
An end-to-end Machine Learning project that predicts whether a bank customer is likely to leave the bank based on demographic, financial, and account-related information. The project follows a complete ML pipeline from data preprocessing and exploratory data analysis (EDA) to model training, hyperparameter tuning, evaluation, and model selection.

## Project Overview
Customer churn prediction helps banks identify customers who are at risk of leaving, enabling proactive retention strategies. This project compares multiple machine learning algorithms and selects the best-performing model based on comprehensive evaluation metrics.

## Objectives

* Predict customer churn using machine learning.
* Perform exploratory data analysis to identify important patterns.
* Engineer new features to improve model performance.
* Handle class imbalance using SMOTE.
* Compare multiple classification algorithms.
* Select the best model using evaluation metrics.

## Dataset

**Dataset:** Bank Customer Churn Prediction (Kaggle)
**Features Used**

* Credit Score
* Geography
* Gender
* Age
* Tenure
* Balance
* Number of Products
* Has Credit Card
* Is Active Member
* Estimated Salary

**Target Variable**
* Exited (0 = Customer Stayed, 1 = Customer Churned)

##  Project Workflow

* Data Cleaning
* Exploratory Data Analysis (EDA)
* Feature Engineering
* Data Preprocessing
* One-Hot Encoding
* Feature Scaling
* Train-Test Split
* SMOTE for Class Imbalance
* Model Training
* Hyperparameter Tuning (GridSearchCV)
* Model Evaluation
* Model Comparison
* Feature Importance Analysis
* Model Serialization using Joblib

## Machine Learning Models

* Logistic Regression
* Random Forest (Selected Best Model)
* XGBoost (GridSearchCV Tuned)

## Evaluation Metrics

The models were evaluated using:

* Accuracy
* Precision
* Recall
* F1-Score
* ROC-AUC Score
* Confusion Matrix
* ROC Curve
* Precision-Recall Curve

## Final Model

Random Forest achieved the best overall performance on this dataset based on ROC-AUC and F1-Score, making it the final model selected for prediction.

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* XGBoost
* Imbalanced-learn (SMOTE)
* Joblib

## Project Structure

```text
Bank-Customer-Churn-Prediction/
│
├── Bank_Customer_Churn_Prediction.ipynb
├── bank_customer_churn_model.pkl
├── scaler.pkl
├── feature_names.pkl
├── requirements.txt
├── README.md
└── .gitignore
```

## How to Run

1. Clone the repository.
2. Install the required libraries:
pip install -r requirements.txt
3. Open the notebook:
jupyter notebook Bank_Customer_Churn_Prediction.ipynb
4. Run all cells sequentially.

## Future Improvements

* Explainable AI using SHAP values
* Automated model retraining
* REST API deployment using FastAPI or Flask
* Real-time prediction service
* Interactive business dashboard

## Author

**Shiza Aamir**

AI Engineering Student | Machine Learning | Computer Vision | Natural Language Processing
