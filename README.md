*************Telecom Customer Churn Prediction************************

Internship Task 4 – Machine Learning

This project predicts whether a telecom customer will churn (leave the service) using a Machine Learning model trained on the Telco Customer Churn Dataset.


---

🧹 1. Steps Performed

✔ Data Cleaning

Converted TotalCharges to numeric

Filled missing values

Dropped unnecessary customerID column


✔ Feature Encoding

Label Encoding for Yes/No columns

One-Hot Encoding for remaining categorical columns


✔ Scaling

StandardScaler used for Logistic Regression


✔ Model Training

Logistic Regression

Random Forest Classifier


✔ Model Evaluation

Achieved ~80% accuracy with Logistic Regression

Random Forest also performed strongly

Checked Precision, Recall, F1-score

Plotted Feature Importance


✔ Model Saving

Used joblib:

churn_model.pkl  
scaler.pkl


---

📊 2. Dataset

Telco Customer Churn Dataset
Source: Kaggle


---

🚀 3. Technologies Used

Python

Pandas

NumPy

Matplotlib

Seaborn

Scikit-Learn

Joblib

Jupyter Notebook



---

📁 4. Files Included

notebook/task4_churn_prediction.ipynb

dataset/WA_Fn-UseC_-Telco-Customer-Churn.csv

churn_model.pkl

scaler.pkl

README.md