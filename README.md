# Winter-Internship
# 📋 Copy-Paste Template for your GitHub `README.md` 

```markdown
# Customer Churn Prediction & Analysis System

An end-to-end Machine Learning project designed to predict customer churn for subscription-based business models using supervised learning.

## 📌 Project Overview
Customer retention is critical for any subscription service. This project simulates a standard machine learning engineering pipeline to predict whether a customer will churn (cancel their service) based on behavioral and demographic parameters.

## 🛠️ Tech Stack
- **Language**: Python
- **Libraries**: Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn
- **Model**: Random Forest Classifier

## ⚙️ Project Pipeline
1. **Synthetic Data Generation**: Simulates 1,000 customer records incorporating logical bias patterns (e.g., month-to-month contracts and high monthly charges increase churn risk).
2. **Exploratory Data Analysis (EDA)**: Features visualization of contract distribution and company tenure impacts.
3. **Feature Engineering**: Standardized numerical columns using `StandardScaler` and encoded categorical indicators using `LabelEncoder`.
4. **Model Training**: Evaluated a Random Forest model with a train-test split.
5. **Evaluation**: Computed Precision, Recall, Confusion Matrices, and mapped Feature Importances.

## 📈 Key Insights & Results
- **Accuracy**: 69%
- **Key Drivers of Churn**: Monthly Charges and Contract Tenure were identified as the highest-ranked indicators of customer attrition.
- Month-to-month contract types exhibited a significantly higher probability of churn compared to longer-term contracts.

