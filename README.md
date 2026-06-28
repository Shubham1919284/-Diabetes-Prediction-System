# 🩺 Diabetes Prediction System

**Machine Learning Classification Model — SVM**

---

## 📌 Project Overview

A machine learning classification model that predicts whether a person is **diabetic or non-diabetic** based on medical diagnostic measurements, using a **Support Vector Machine (SVM)** trained on the PIMA Indians Diabetes dataset.

---

## 🎯 Objective

- Predict diabetes likelihood from patient health parameters
- Compare feature averages between diabetic and non-diabetic patients
- Build a simple, deployable classification model

---

## 📂 Dataset

The **PIMA Indians Diabetes Dataset** — medical records of female patients.

**Size:** 768 records · **Features:** 8 · **Class balance:** 500 non-diabetic, 268 diabetic

### Features Used

| Feature                  | Description                  |
| ------------------------ | ----------------------------- |
| Pregnancies              | Number of pregnancies         |
| Glucose                  | Plasma glucose concentration  |
| BloodPressure             | Diastolic blood pressure      |
| SkinThickness             | Triceps skin fold thickness   |
| Insulin                  | 2-hour serum insulin          |
| BMI                       | Body Mass Index               |
| DiabetesPedigreeFunction  | Genetic influence              |
| Age                       | Age of the patient            |

**Target:** `Outcome` — `0` = Non-diabetic, `1` = Diabetic

---

## 🔧 Tech Stack

- **Language:** Python
- **Libraries:** NumPy, Pandas, Scikit-learn
- **Model:** Support Vector Machine (linear kernel)
- **Model Persistence:** Pickle

---

## 📊 Exploratory Data Analysis

- Checked class distribution (`Outcome.value_counts()`) — confirmed class imbalance (500 vs 268)
- Compared feature averages across diabetic vs. non-diabetic groups using `groupby()` — diabetic patients showed notably higher average Glucose (141.3 vs 110.0) and Insulin (100.3 vs 68.8)

---

## 🧱 Data Preparation

- Separated features (`X`) from target label (`Y`)
- Train-test split: **614 training / 154 testing** samples (80/20, stratified on Outcome to preserve class balance)

---

## 🤖 Model Training & Results

Trained an **SVM classifier with a linear kernel** (`sklearn.svm.SVC`).

| Metric | Score |
|---|---|
| Training Accuracy | 78.34% |
| **Test Accuracy** | **77.27%** |

---

## 🔍 Making Predictions

New patient data is passed as a NumPy array, reshaped for model compatibility, and classified as diabetic or non-diabetic by the trained model.

## 💾 Model Persistence

The trained model is saved with **Pickle** (`trained_model.sav`) so it can be reloaded and reused without retraining.

---

## ⚠️ Limitations

- No feature scaling applied (SVM is sensitive to feature magnitude — this likely caps achievable accuracy)
- No hyperparameter tuning performed
- Evaluated on accuracy only — no precision/recall/F1 or confusion matrix
- Zero values in features like Insulin and SkinThickness (likely missing data encoded as 0) were not handled

---

## 🚀 Future Enhancements

- Apply feature scaling/normalization (likely to improve SVM performance)
- Handle zero-value entries as missing data rather than literal zeros
- Add confusion matrix, precision, recall, and ROC-AUC for a fuller evaluation
- Compare against other classifiers (Random Forest, Logistic Regression) to benchmark SVM's performance
- Deploy as a Streamlit or Flask web app

---

## 📬 Author

**Shubham Kumar Jha**
Final-Year B.Tech (Data Science)

🔗 GitHub: [Shubham1919284](https://github.com/Shubham1919284)
🔗 LinkedIn: [shubham-kumar-jha](https://www.linkedin.com/in/shubham-kumar-jha-1a2b3c)
