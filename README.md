# 🩺 Exploratory Data Analysis — Pima Indians Diabetes Dataset

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat&logo=pandas&logoColor=white)
![seaborn](https://img.shields.io/badge/seaborn-4C72B0?style=flat)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat&logo=jupyter&logoColor=white)

## 📌 Project Overview

Exploratory Data Analysis on the Pima Indians Diabetes Dataset — 
a real-world medical dataset containing diagnostic measurements 
from 768 female patients of Pima Indian heritage.

The goal is to identify key risk factors associated with diabetes 
diagnosis through systematic data cleaning, statistical analysis, 
and hypothesis-driven visualization.

---

## 🔍 Key Findings

- **Glucose** is the strongest predictor of diabetes (correlation: 0.49)
- **Insulin** is the second most relevant variable (correlation: 0.38)
- Diabetic patients show a median age ~10 years higher than non-diabetic
- Glucose acts as a **discriminant threshold (~120 mg/dL)** regardless of age
- Dataset shows **mild class imbalance** (65% non-diabetic / 35% diabetic)
- Survival bias detected in older age groups — diabetic patients 
  are underrepresented at advanced ages

---

## 🧹 Data Cleaning Decisions

| Variable | Issue | Decision | Criterion |
|----------|-------|----------|-----------|
| BloodPressure | Values < 50 mmHg | Removed | Incompatible with life |
| SkinThickness | Values ≥ 60 mm | Removed | Physiologically improbable |
| Total removed | 23 records (3%) | | |

---

## 📊 Visualizations

### Correlation Matrix
![Correlation Matrix](images/matriz_correlacion.png)

### Age Distribution by Outcome
![Boxplot Age](images/boxplot_edad_outcome.png)

### Age vs Glucose & Insulin by Outcome
![Scatter Age](images/scatter_edad_glucosa_insulina.png)

### Pregnancies vs Glucose by Outcome
![Scatter Pregnancies](images/scatter_embarazos_glucosa.png)

### Outcome Distribution
![Outcome](images/distribucion_outcome.png)

---

## 📂 Project Structure
```
diabetes-eda/
├── data/
│   └── diabetes.csv
├── images/
│   ├── matriz_correlacion.png
│   ├── boxplot_edad_outcome.png
│   ├── scatter_edad_glucosa_insulina.png
│   ├── scatter_embarazos_glucosa.png
│   └── distribucion_outcome.png
├── notebooks/
│   └── diabetes_eda.ipynb
├── .gitignore
└── README.md
```

---

## 🛠️ Tech Stack

- Python 3
- pandas, NumPy
- Matplotlib, Seaborn
- Jupyter Notebook

---

## 👤 Author

**Saúl Peregrina Fuentes**  
Data Scientist | Biomedical Engineer  
[LinkedIn](https://linkedin.com/in/saul-peregrina-ds) · 
[GitHub](https://github.com/SaulPeregrina00)
