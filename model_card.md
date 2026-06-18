# Customer Churn Prediction Model Card

## 1. Model Overview
This model predicts whether a customer is likely to churn within the next 60 days based on historical behavioral, transactional, and engagement data.

The model is designed to support marketing and retention teams in identifying high-risk customers and enabling targeted retention strategies.


## 2. Model Details

- **Model Type:** Gradient Boosting (XGBoost Classifier)
- **Problem Type:** Binary Classification
- **Target Variable:** churn_next_60d
- **Training Approach:** Supervised learning using historical customer behavior data
- **Feature Set:** RFM-based and behavioral features derived from transactional and support data


## 3. Input Features

The model uses the following feature categories:

### RFM Features
- Recency (days since last purchase before snapshot)
- Frequency (number of orders)
- Monetary (total spend)

### Behavioral Features
- Order quantity patterns
- Discount usage behavior
- Return behavior

### Support Features
- Number of support tickets
- Resolution time
- Customer sentiment score
- Reopened ticket frequency

### Customer Attributes
- City tier
- Age group
- Acquisition channel
- Loyalty tier



## 4. Model Performance

Evaluated on a held-out test dataset:

- **Precision:** (fill from metrics.json)
- **Recall:** (fill from metrics.json)
- **F1 Score:** (fill from metrics.json)
- **ROC-AUC:** (fill from metrics.json)
- **Decision Threshold:** 0.35

> Note: Threshold was adjusted from 0.5 to 0.35 to prioritize recall and ensure maximum identification of potential churn customers.


## 5. Intended Use

This model is intended for:

- Identifying customers at high risk of churn
- Prioritizing retention campaigns
- Supporting CRM decision-making
- Improving customer lifetime value (CLV)

It should be used as a decision-support tool, not for fully automated decision-making.


## 6. Limitations

- Model depends on historical patterns and may not capture sudden behavioral shifts
- Performance may degrade if customer behavior changes significantly over time
- Data quality issues (missing support or engagement data) can impact predictions
- Model assumes availability of complete and accurate snapshot-based data

## 7. Ethical Considerations

- The model should not be used to unfairly exclude or penalize customers
- Predictions must not be used for discriminatory targeting based on sensitive attributes
- Retention strategies should remain customer-centric and value-driven


## 8. Monitoring Plan

After deployment, the following should be continuously monitored:

- Data drift in input features (RFM and engagement metrics)
- Distribution shift in churn predictions
- Model performance decay (precision/recall over time)
- API latency and failure rates (if deployed via FastAPI)
- Business impact (retention uplift, revenue saved)

Retraining should be triggered when performance drops significantly or data drift is detected.


## 9. Notes

- The model was trained using only pre-snapshot features to avoid data leakage.
- Evaluation metrics are based on a stratified hold-out test set.
- Feature importance indicates that recency and frequency are the strongest churn predictors.