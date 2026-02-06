# Fraud Detection Assignment – Accredian  
### Author: Akash Virdi  
### Tools: Python · Pandas · NumPy · Scikit-Learn · XGBoost · Matplotlib · Seaborn  

---

## 📌 Project Overview
This repository contains my submission for the Accredian Machine Learning Internship assignment.  
The goal is to develop a predictive model for fraudulent transactions using a dataset of **6.36 million financial records**.

The notebook includes all 8 required steps:
1. Data Cleaning  
2. Model Description  
3. Feature Selection  
4. Model Performance  
5. Key Fraud Indicators  
6. Interpretation  
7. Prevention Strategy  
8. Evaluation Plan  

---

## 📂 Repository Structure

```
├── Fraud_Detection_Assignment.ipynb # Main Jupyter Notebook
├── README.md # Project documentation
├── requirements.txt # Dependency list
├── images/ # Visualizations from the analysis
  ├── confusion_matrix.png
  ├── roc_curve.png
  ├── pr_curve.png
  └── feature_importance.png

```

---

## 🔍 Model Summary
- **Dataset Size:** 6,362,620 rows  
- **Target Variable:** isFraud  
- **Model Used:** XGBoostClassifier with class imbalance handling  
- **Key Engineered Features:**  
  - `errorOrig` — origin account balance inconsistency  
  - `errorDest` — destination account balance inconsistency  
  - One-hot encoded transaction type flags  

---

## 🎯 Model Performance
- **AUC:** 0.9996  
- **Recall (Fraud):** 0.99  
- **Precision (Fraud):** 0.91  
- **F1 Score:** 0.95  

Visualizations included:
- Confusion Matrix  
- ROC Curve  
- Precision–Recall Curve  
- Feature Importance Chart  

All plots are saved inside `/images/`.

---

## 📁 Dataset Information
The dataset is **NOT included** due to size limits.  
Download from the official sources:

- **Data Dictionary:** https://www.google.com/url?sa=D&q=https://drive.google.com/uc%3Fid%3D1VQ-HAm0oHbv0GmDKP2iqqFNc5aI91OLn%26export%3Ddownload&ust=1770444420000000&usg=AOvVaw0vm-Vqcfb2XSOBcmrZyQsm&hl=en-GB 
- **Data Source:** https://drive.usercontent.google.com/download?id=1VNpyNkGxHdskfdTNRSjjyNa5qC9u0JyV&export=download&authuser=0

---

## 🧪 How to Run the Notebook

```
pip install -r requirements.txt
jupyter notebook
```

Then open:

```
Fraud_Detection_Assignment.ipynb
```

---

## 🧠 Summary
This project demonstrates:
- Fraud detection using ML  
- Handling class imbalance  
- Large-scale data processing  
- Advanced feature engineering  
- XGBoost optimization  
- Business insight generation  

This repository is suitable for evaluation, learning, and demonstrating ML workflow skills.

---
