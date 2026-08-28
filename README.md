# Clinical Readmission Prediction Dashboard  
Machine Learning project to predict hospital readmission using UCI dataset.
Machine Learning + SHAP Explainability + Power BI

This project delivers an end‑to‑end clinical analytics solution for predicting hospital readmission risk using the **Diabetes 130‑US Hospitals dataset**.  
It combines **Python**, **XGBoost**, **SHAP**, and **Power BI** to create a fully interpretable, clinically oriented dashboard.

---

## 📌 Project Overview

Hospital readmissions are costly, clinically relevant, and often preventable.  
This project builds a complete pipeline to:

- clean and preprocess clinical data  
- train a predictive model (XGBoost)  
- explain predictions using SHAP  
- visualize insights in an interactive Power BI dashboard  

The result is a tool that supports clinicians, administrators, and data teams in identifying high‑risk patients and understanding the drivers behind readmission risk.

---

## 📊 Dashboard Screenshots

### **Overview Page**
![Overview](powerbi/imgs/overview.png)

### **Risk Analysis**
![Risk Analysis](powerbi/imgs/RiskAnalysis.png)

### **Diagnostic Analysis**
![Diagnostic Analysis](powerbi/imgs/DiagAnalysis.png)

### **Operational Insights**
![Operational Insights](powerbi/imgs/OperationalInsights.png)

---

## 🏥 Dataset

**Source:** Diabetes 130‑US Hospitals (UCI Machine Learning Repository)  
**Rows:** 101,766 encounters  
**Columns:** 55 clinical variables  

Includes:

- demographics  
- admission/discharge details  
- diagnoses (ICD‑9)  
- medications  
- procedures  
- lab results  
- readmission label  

---

## 🔧 ETL Pipeline

Implemented in `02_etl_preprocessing.ipynb`:

- missing value handling  
- removal of high‑missingness columns  
- ICD‑9 → clinical category mapping  
- one‑hot encoding  
- normalization  
- leakage prevention  
- export to `data/processed/`

---

## 🧠 Modeling

Model: **XGBoost Classifier**

Why XGBoost?

- excellent performance on tabular clinical data  
- handles missing values  
- interpretable via SHAP  
- robust to heterogeneous features  

Metrics evaluated:

- ROC‑AUC  
- PR‑AUC  
- confusion matrix  
- precision, recall, F1  
- lift curve  
- KS statistic  

---

## 🔍 Explainability (SHAP)

SHAP was used to generate:

- **global feature importance**  
- **mean(|SHAP value|)**  
- **patient‑level SHAP waterfall**  
- **SHAP summary plot**  

Exports:

```
data/processed/feature_importance_xgb.csv
data/processed/shap_mean_abs.csv
data/processed/shap_summary.csv
data/processed/shap_waterfall_all/
```

These files feed the **Model Explainability** and **Patient Explorer** pages in Power BI.

---

## 📈 Power BI Dashboard Pages

- **Overview** — global KPIs  
- **Risk Analysis** — demographic & clinical risk patterns  
- **Diagnostic Analysis** — risk by diagnosis category  
- **Patient Explorer** — patient‑level SHAP waterfall  
- **Operational Insights** — LOS, medications, utilization  
- **Model Explainability** — SHAP + feature importance  
- **Technical Documentation** — full project description  
- **About This Dashboard** — purpose & authorship  

## 📥 Download do Dashboard (Power BI)

O arquivo completo do dashboard (.pbix) está disponível para download:

🔗 **Download Power BI Dashboard (.pbix)**  
https://1drv.ms/u/c/922494d5394bc193/IQADrIDpgv0xQIICjXCLnd5qAYAMDP63JKSTtsYv9NGBFh8?e=cQtP4D


---

## 🗂 Repository Structure

```
Clinical-Readmission-Prediction/
│
├── data/
│   ├── raw/
│   ├── processed/
│   │   ├── shap_waterfall_all/
│   │   ├── shap_summary.csv
│   │   ├── shap_mean_abs.csv
│   │   └── feature_importance_xgb.csv
│
├── notebooks/
│   ├── 01_data_exploration.ipynb
│   ├── 02_etl_preprocessing.ipynb
│   ├── 03_model_training.ipynb
│   ├── 04_model_evaluation.ipynb
│   └── 05_model_inference.ipynb
│
├── powerbi/
│   ├── dashboard.pbix
│   └── imgs/
│       ├── overview.png
│       ├── RiskAnalysis.png
│       ├── DiagAnalysis.png
│       └── OperationalInsights.png
│
└── README.md
```


---

## 👤 Author

**Renato Maciel da Silva**  
Physiotherapist & Healthcare Data Engineer  
Porto Metropolitan Area, Portugal  

- LinkedIn: https://linkedin.com/in/renato-maciel-silva  
- GitHub: https://github.com/Renato-M-Silva  

---

## 📌 License

MIT License — free for educational and professional use.

