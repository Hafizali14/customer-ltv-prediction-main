# Customer Lifetime Value (LTV) Prediction Model

## Project Overview
This project predicts the 6-month Customer Lifetime Value (LTV) of e-commerce customers based on historical purchase behavior. Using time-based feature engineering and supervised regression models, customers are segmented into actionable value tiers to support targeted marketing and retention strategies.

---

## Folder Structure
```text
customer-ltv-prediction/
├── data/
│   └── online_retail_II.csv          # Raw transactional dataset
├── notebooks/
│   └── ltv_prediction.ipynb          # End-to-end preprocessing, modeling & visualization notebook
├── outputs/
│   ├── best_ltv_model.pkl            # Serialized best-performing regression model
│   ├── final_ltv_predictions.csv     # Customer-level LTV predictions & marketing segments
│   ├── 1_feature_importance.png      # Feature importance chart
│   ├── 2_actual_vs_predicted.png     # Test-set actual vs. predicted scatter plot
│   └── 3_customer_segments.png       # Segment distribution & revenue contribution charts
└── README.md