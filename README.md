# Customer Churn Prediction (Telco)

This repository uses the Telco Customer Churn dataset (IBM / Kaggle style) to build classification models (Logistic Regression, Random Forest, XGBoost) to predict customer churn.

Dataset source (original):
- IBM / Kaggle Telco Customer Churn dataset (7043 rows). Example: https://www.kaggle.com/datasets/blastchar/telco-customer-churn
- IBM code pattern & data: https://github.com/IBM/telco-customer-churn-on-icp4d

This repo includes a locally-hosted CSV (data/telecom_customer_churn.csv) matching the schema of the IBM/Kaggle dataset.

## Structure
```
Customer_Churn_Prediction/
├── data/telecom_customer_churn.csv
├── notebooks/churn_prediction.ipynb
├── models/ (contains saved model if you train locally)
├── requirements.txt
└── README.md
```

## How to run
1. pip install -r requirements.txt
2. Open notebooks/churn_prediction.ipynb and run cells. Notebook trains Logistic Regression, Random Forest, and XGBoost and saves best model to models/best_model.pkl
