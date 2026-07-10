# 📊 Customer Churn Prediction Analytics using Machine Learning

An end-to-end Machine Learning project that predicts whether a customer is likely to churn using historical customer data. The project includes data cleaning, exploratory data analysis (EDA), feature engineering, model building, model evaluation, feature importance analysis, and customer risk prediction to help businesses improve customer retention.



## 📌 Project Overview

Customer churn is one of the biggest challenges faced by subscription-based businesses. Losing existing customers directly impacts revenue and business growth.

This project aims to build a Machine Learning model that identifies customers who are likely to leave the service, enabling businesses to take proactive retention measures.



## 🎯 Objectives

- Perform data cleaning and preprocessing
- Explore customer behavior using EDA
- Build multiple Machine Learning models
- Compare model performance
- Evaluate models using ROC-AUC and Accuracy
- Identify the most important churn factors
- Predict high-risk customers for targeted retention campaigns



## 📂 Dataset

**Dataset:** Telco Customer Churn Dataset

The dataset contains customer demographic information, account details, services subscribed, billing information, and churn status.



## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- XGBoost
- Google Colab
- GitHub



## 📈 Project Workflow

1. Data Loading
2. Data Understanding
3. Data Cleaning
4. Exploratory Data Analysis (EDA)
5. Feature Engineering
6. Data Preprocessing
7. Train-Test Split
8. Feature Scaling
9. Model Building
   - Logistic Regression
   - Random Forest
   - XGBoost
10. Model Evaluation
11. Feature Importance Analysis
12. Customer Risk Prediction
13. Business Insights
14. Business Recommendations



## 🤖 Machine Learning Models

The following classification models were trained and compared:

- Logistic Regression
- Random Forest Classifier
- XGBoost Classifier

After comparison, Logistic Regression provided the best overall performance for this dataset.


## 📊 Model Performance

### Logistic Regression

- Accuracy: **81.2%**
- ROC-AUC Score: **0.863**

The ROC-AUC score indicates strong discrimination between customers who are likely to churn and those who are likely to remain.



## 🔍 Key Business Insights

The analysis identified several factors strongly associated with customer churn:

- Customers with shorter tenure are more likely to churn.
- Month-to-month contracts have the highest churn rate.
- Fiber Optic internet users show a higher likelihood of churn.
- Customers paying through Electronic Check tend to churn more frequently.
- Customers with Online Security and Tech Support services are more likely to remain loyal.
- Long-term contracts significantly reduce churn probability.



## 🚨 Customer Risk Prediction

The project generates a customer risk table containing:

- Customer ID
- Actual Churn
- Predicted Churn
- Churn Probability
- Risk Level (High / Medium / Low)

This enables businesses to prioritize high-risk customers for retention campaigns.



## 📁 Repository Structure

```
Customer-Churn-Prediction-Analytics/
│
├── Customer_Churn_Prediction_Analytics.ipynb
├── Telco_customer_churn.xlsx
├── Feature_Importance.csv
├── Customer_Risk_Predictions.csv
├── requirements.txt
└── README.md
```



## 🚀 Future Improvements

- Build an interactive Power BI Dashboard
- Deploy the model using Streamlit
- Hyperparameter tuning
- Cross-validation
- Model explainability using SHAP
- Real-time churn prediction API


## 👩‍💻 Author

**Farhatnaaz Ansari**

B.Tech (Information Technology - Data Science)

Aspiring Data Analyst | Machine Learning Enthusiast

GitHub: https://github.com/Farhatnaaz7

---

## ⭐ If you found this project useful, consider giving it a Star!
