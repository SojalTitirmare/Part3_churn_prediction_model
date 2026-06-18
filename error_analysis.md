# Error Analysis — Customer Churn Prediction Model

## 1. Objective
This document analyzes the prediction errors of the churn classification model to understand model limitations and their business impact on retention strategy.

The analysis focuses on two key error types:
- False Positives (FP)
- False Negatives (FN)


## 2. False Negatives (Most Critical Error)

### Definition
False Negatives refer to customers who actually churned (1) but were predicted as non-churn (0) by the model.

### Observations
A portion of churned customers were not identified by the model, particularly those with subtle behavioral changes before churn.

### Business Impact
- Direct revenue loss due to missed retention opportunities
- Loss of high-value customers who were not targeted by retention campaigns
- Reduced effectiveness of churn prevention strategies

### Key Insight
False Negatives are the most critical error type because failing to identify churn-prone customers leads to irreversible customer loss and revenue decline.


## 3. False Positives

### Definition
False Positives refer to customers who did not churn (0) but were incorrectly predicted as churn risk (1).

### Observations
Some stable, loyal customers were incorrectly flagged as at risk of churn.

### Business Impact
- Increased marketing and retention campaign costs
- Unnecessary offers or discounts given to loyal customers
- Minor inefficiency in targeting strategy

### Key Insight
Although false positives increase operational cost, they are less harmful compared to false negatives in a churn prediction context.


## 4. Error Behavior Patterns

The following behavioral trends were observed:

- Customers with low recency and low engagement are correctly identified as churn risk
- Customers with inconsistent purchase patterns may be misclassified
- Limited support or interaction history leads to higher prediction uncertainty
- High-frequency customers with sudden inactivity are sometimes misclassified


## 5. Threshold Selection Impact

A decision threshold of **0.35** was used instead of the default 0.5.

### Reason for Adjustment
- Improve recall and capture more potential churn customers
- Align model with business priority of minimizing customer loss

### Impact of Threshold Change
- Increased recall (better churn detection)
- Slight decrease in precision
- Improved alignment with retention strategy objectives


## 6. Business Interpretation

The model prioritizes identifying potential churn customers over perfect classification accuracy.

This is acceptable because:
- Retention campaigns can tolerate some false positives
- Missing churned customers has a higher financial impact than over-targeting



## 7. Conclusion

- The model effectively identifies most churn patterns
- False Negatives remain the most important area for improvement
- Future improvements should focus on richer behavioral features and temporal patterns
- Overall model is suitable for business decision support in retention strategy