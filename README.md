📊 Term Deposit Subscription Prediction (Bank Marketing)
📌 Objective

This project predicts whether a bank customer will subscribe to a term deposit based on marketing campaign data. Using the Bank Marketing Dataset (UCI ML Repository), various classification models are applied and explained with Explainable AI (XAI) techniques.

📂 Dataset

Source: Bank Marketing Dataset (UCI)

Contains customer demographics, financial details, and campaign-related information.

Target Variable: y → whether the customer subscribed to a term deposit (yes/no).

⚙️ Workflow

Load & Explore Data

Handle missing values, explore distributions, and correlations.

Feature Encoding

Encode categorical features (Label Encoding / One-Hot Encoding).

Model Training

Logistic Regression

Random Forest (can add others like XGBoost, SVM).

Model Evaluation

Confusion Matrix

F1-Score

ROC Curve & AUC

Explainability (XAI)

SHAP (SHapley Additive Explanations)

LIME (Local Interpretable Model-Agnostic Explanations)

Interpret at least 5 predictions to show feature contributions.

📊 Skills Gained

✅ Classification Modeling

✅ Feature Engineering & Encoding

✅ Model Interpretability with SHAP & LIME

✅ Customer Behavior Analysis

🛠️ Tech Stack

Python 🐍

Pandas, NumPy (Data Preprocessing)

Scikit-learn (Modeling & Evaluation)

Matplotlib, Seaborn (Visualization)

SHAP, LIME (Explainability)
📈 Results & Insights

Evaluated models using F1-score & ROC Curve.

Identified key factors influencing deposit subscription.

Explained predictions using SHAP & LIME for transparency.

📌 Future Work

Add more advanced models (XGBoost, LightGBM).

Hyperparameter tuning for improved performance.

Deploy model using Flask/FastAPI or Streamlit.
