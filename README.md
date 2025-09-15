## Customer Churn Prediction & Retention Analysis
# Project Description

This project predicts customer churn for a telecom company using the Telco Customer Churn dataset. The goal is to identify customers at high risk of leaving and provide actionable insights to improve retention and revenue. The project includes data cleaning, feature engineering, exploratory analysis, machine learning modeling, and final recommendations for business strategy.

# Dataset

- **Source**: Kaggle – Telco Customer Churn Dataset(https://www.kaggle.com/datasets/blastchar/telco-customer-churn)

- **Records**: 7,043 customers

- **Features**: 21 original attributes including demographics, services subscribed, contract details, billing, and churn status

**Target Variable:** Churn (Yes/No)

# Features Used

- **Demographics:** SeniorCitizen, Dependents

- **Tenure & Charges:** tenure, MonthlyCharges, TotalCharges, ChargesPerMonth, HighMonthlyCharge, HighCharge_ShortTenure

- **Services:** OnlineSecurity, TechSupport, NumInternetServices, HasAddOns

- **Contract & Payment:** Contract (Month-to-month, One year, Two year), PaymentMethod (Credit card, Electronic check, Mailed check), PaperlessBilling

- **Phone Services:** PhonePlan (No phone service, Single line, Multiple lines)

- **Engineered Features:** 8 new features including service counts, high charge flags, and derived monthly charges

**Finalized Features for Modeling:** 21 features including demographic, service, billing, contract, payment, and engineered indicators

# Methodology
**1. Data Preprocessing**

- Checked for null values and cleaned inconsistencies

- Merged PhoneService and MultipleLines into a single categorical feature

- Simplified add-on service features by removing redundant “No Internet Service” category

- Converted binary categorical features to 0/1

- Applied **one-hot encoding** for multi-category features: InternetService, Contract, PaymentMethod, PhonePlan

**2. Exploratory Data Analysis (EDA)**

- Visualized churn distribution, service adoption, contract types, and monthly charges

- Identified high-risk customer groups (month-to-month contracts, high monthly charges, low tenure)

**3. Feature Engineering**

- Created 8 additional features including ChargesPerMonth, HighMonthlyCharge, HighCharge_ShortTenure, NumInternetServices, HasInternet, and HasAddOns

- Improved predictive power of models and business interpretability

**4. Modeling**

- Implemented three models: Logistic Regression, Random Forest, and XGBoost

- Trained models with and without SMOTE to handle class imbalance

- Evaluated using Accuracy, Precision, Recall, ROC-AUC

**5. Model Comparison**

- **Step 1 (Basic 28 Features):** Logistic Regression → high recall (91%) but low precision (45%), tree-based models → better balance but lower recall

- **Step 2 (+8 Engineered Features):** Small improvement in ROC-AUC (83%), tree-based recall still low

- **Step 3 (Finalized Features):**

  - Logistic Regression improved recall (80%) with better precision (51%)

  - Ensemble (Logistic Regression + XGBoost) provided balanced results: Accuracy 78%, Precision 57%, Recall 66%, ROC-AUC 84%

# Results & Insights

- **High churn risk:** Month-to-month contracts, high monthly charges, low tenure

- **Retention drivers:** Long-term contracts, auto-payment methods, additional online services

- **Final Model Recommendation:**

  - **High Recall Scenario:** Logistic Regression (No SMOTE) → detect most churners, higher false positives

  - **Balanced Scenario:** Ensemble (LogReg + XGBoost, No SMOTE) → focus on most likely churners, reduce false positives, cost-efficient

# Business Recommendations

**1.** Promote yearly or two-year contracts to reduce churn

**2.** Offer targeted discounts or incentives for high-risk customers

**3.** Encourage customers to adopt add-on services for better loyalty

**4.** Automate payment methods to reduce churn risk

# Libraries & Tools

- Python ≥3.8

- pandas, numpy, matplotlib, seaborn, scikit-learn, xgboost, imblearn

- Optional visualization: plotly, streamlit

# Usage

**1.** Clone the repository

**2.** Load the dataset (Telco-Customer-Churn.csv)

**3.** Run the notebook to execute preprocessing, feature engineering, and modeling steps

**4.** Visualize results and generate predictions for new customer data
