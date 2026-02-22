🏥 Healthcare Readmission Prediction for Diabetes Patients

![Final Dashboard](visualizations/12_final_dashboard.png)

**End-to-End Healthcare Analytics Project**  
Predicting 30-day hospital readmissions using real-world UCI diabetes data.

---

📊 Project Overview
- **Dataset**: Diabetes 130-US Hospitals (1999–2008) – 101,766 encounters  
- **Goal**: Predict whether a diabetes patient will be readmitted within 30 days  
- **Best Model**: **XGBoost** → **AUC = 0.6298**

🔍 Key Insights
- Only **11.2%** of patients readmitted within 30 days (highly imbalanced)
- Highest risk groups: Age 50–70, African-American patients, A1Cresult = None or >8
- Strongest predictors: prior inpatient visits, length of stay, number of medications

🛠️ Tech Stack
- **Python** • Pandas • Scikit-learn • XGBoost • SHAP • Seaborn • Matplotlib  
- SMOTE for class imbalance  
- Full feature engineering (diagnosis grouping, medication counts)

📁 Project Structure 
healthcare-readmission-prediction/
├── visualizations/     # 12 professional plots (01–12)
├── models/             # XGBoost_model.pkl
├── processed/          # Cleaned dataset
├── raw/                # Original UCI files
├── EXECUTIVE_SUMMARY.md
├── README.md
├── requirements.txt
└── healthcare_analytics.ipynb


Business Impact: Can be deployed in hospital systems to flag high-risk patients for targeted follow-up and reduce costly readmissions.















