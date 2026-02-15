# Credit Card Fraud Detection using Machine Learning

 Project Overview:
This project focuses on detecting fraudulent credit card transactions using machine learning.  
The dataset is highly imbalanced, with fraud transactions representing less than 1% of the total data.

The goal is to build an end-to-end ML pipeline that can accurately identify fraud while handling class imbalance.

Dataset:
- Source: Kaggle Credit Card Fraud Detection dataset
- Total transactions: ~284,000
- Features:
  - V1–V28: PCA-transformed anonymized features
  - Time: Seconds since first transaction
  - Amount: Transaction amount
  - Class: Target variable (0 = Normal, 1 = Fraud)



 Exploratory Data Analysis (EDA):
- Verified no missing values
- Identified severe class imbalance
- Analyzed transaction amount distributions
- Compared fraud vs normal behavior using visualizations


 Data Preprocessing:
- Separated features (X) and target (y)
- Applied StandardScaler to Time and Amount
- Performed stratified train-test split to preserve class distribution


 Models Used:

 1. Logistic Regression (Baseline)
- Used as an initial baseline model
- Showed low recall for fraud due to class imbalance

 2. Random Forest (Improved Model)
- Applied class_weight='balanced'
- Significantly improved recall for fraudulent transactions
- Captured non-linear patterns in data



 Evaluation Metrics:
Due to class imbalance, accuracy was not relied upon.

Used:
- Confusion Matrix
- Precision, Recall, F1-score
- ROC-AUC Curve
- Precision–Recall Curve

Primary focus was on **Recall for fraud (Class 1)**.



Results:
- Random Forest achieved higher recall for fraud compared to Logistic Regression
- ROC-AUC and Precision–Recall curves confirmed strong model performance on imbalanced data


Conclusion:
Starting with Logistic Regression as a baseline, Random Forest with class balancing significantly improved fraud detection performance.  
The final model demonstrates strong capability in identifying fraudulent transactions in highly imbalanced datasets.


Technologies Used:
- Python
- Pandas, NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook
