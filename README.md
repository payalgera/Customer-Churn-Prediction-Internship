# 📊 Task 2: Customer Churn Prediction

---

## 🎯 Project Goal

The primary objective of this project was to **build a predictive machine learning model** to identify customers at high risk of churning (leaving the service). This analysis provides the business with actionable data to deploy targeted retention strategies.

## 🛠️ Tools & Technologies

* **Python:** The core programming language.
* **Pandas:** Used for data cleaning, transformation, and feature engineering.
* **Scikit-learn:** Used for model building (Random Forest Classifier) and evaluation.
* **SQL (Conceptual):** Used to define the initial data extraction query.

---

## 📈 Key Results & Model Performance

The final Random Forest model achieved strong performance on unseen data:

| Metric | Score | Interpretation |
| :--- | :--- | :--- |
| **Recall** | [Insert Your Recall Score Here] | The model correctly identified [Score]% of all actual churning customers. **(Crucial for retention)** |
| **Precision** | [Insert Your Precision Score Here] | When the model predicted a customer would churn, it was correct [Score]% of the time. |
| **Accuracy** | [Insert Your Accuracy Score Here] | Overall correctness. |

## 🔑 Top Churn Drivers

Based on model feature importance, the top three factors driving churn are:

1.  **Contract Type:** Customers on a month-to-month contract are X times more likely to churn.
2.  **Tenure:** Customers with tenure less than Y months show high instability.
3.  **Monthly Charges:** High monthly bills without corresponding service bundles.

---

## 💡 Actionable Strategies

* **Targeted Outreach:** Immediately flag the **top 10%** of customers with a churn probability score **above 0.70** for proactive outreach from the customer success team.
* **Contract Migration:** Offer a 1-year contract discount to high-risk customers currently on a month-to-month plan.
* **Service Audit:** For customers with high charges and low usage, offer a service review to downsize their plan and prevent sticker shock.

---

## 🔗 Repository Contents

* `churn_prediction_model.ipynb`: The complete code for data processing, model training, and evaluation.
* `Churn_Prediction_Report.pdf`: The detailed final report (PDF/PPT) with all visualizations and strategies.
