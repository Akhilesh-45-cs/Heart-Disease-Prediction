# ❤️ Heart Disease Prediction using Machine Learning

## 🚀 Overview

This project builds a **machine learning classification system** to predict whether a person is at risk of **heart disease** based on clinical and medical attributes.

The goal is to assist in **early diagnosis** using data-driven insights.

---

## 📊 Dataset

* **File:** `heart_d_p.csv`
* **Type:** Structured medical dataset
* **Target Variable:** Presence of heart disease (0 = No, 1 = Yes)

### 🔹 Features include:

* Age
* Sex
* Chest pain type
* Resting blood pressure
* Cholesterol level
* Fasting blood sugar
* Rest ECG results
* Maximum heart rate
* Exercise-induced angina
* ST depression (oldpeak)
* Slope, CA, Thal

---

## ⚙️ Data Preprocessing

### 🔹 1. Data Cleaning

* Checked for missing/null values
* Handled inconsistencies in categorical features
* Ensured correct data types

---

### 🔹 2. Feature Encoding

* Converted categorical variables into numeric format
* Used label encoding / one-hot encoding where required

---

### 🔹 3. Feature Scaling

* Applied **StandardScaler**
* Ensures all features are on the same scale
* Important for models like SVM, Logistic Regression

---

### 🔹 4. Train-Test Split

* Split dataset into training and testing sets
* Typical ratio: **80:20**

---

## 🧠 Model Building

### Models Used:

* Logistic Regression
* Decision Tree
* Random Forest
* Support Vector Machine (SVM) *(if used)*

---

## 📈 Model Evaluation

Evaluated using:

* **Accuracy**
* **Precision**
* **Recall**
* **F1 Score**
* **Confusion Matrix**

---

## 📈 Results

### 🔹 Model Performance Comparison

| Model                        | Accuracy   | Precision (1) | Recall (1) | F1 Score (1) |
| ---------------------------- | ---------- | ------------- | ---------- | ------------ |
| Logistic Regression          | 84.39%     | 0.89          | 0.79       | 0.84         |
| K-Nearest Neighbors          | 87.01%     | 0.84          | 0.94       | 0.89         |
| Support Vector Machine (SVM) | **86.36%** | 0.83          | **0.95**   | 0.88         |

---


### 🔹 Key Observations

* **KNN achieved highest overall accuracy**, making it the best general model
* **SVM prioritized recall**, making it ideal for **disease detection scenarios**
* Logistic Regression provided a **stable and interpretable baseline**
* Models show strong performance with **balanced precision and recall (~0.84–0.89)**

---

### 🔹 Final Conclusion

The models demonstrate strong predictive capability for heart disease classification.

* **KNN** is best for overall performance
* **SVM** is best for medical safety (detecting disease cases)

👉 This makes the system suitable as a **decision-support tool for early diagnosis**, while not replacing clinical evaluation.

---

## 🔍 Key Insights

* Features like **chest pain type, max heart rate, and cholesterol** play a major role
* Model can assist in **early risk detection**
* Data preprocessing significantly impacts performance

---

## 🛠️ Tech Stack

* Python
* Pandas, NumPy
* scikit-learn
* Matplotlib / Seaborn
