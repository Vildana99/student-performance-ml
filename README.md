# 🎓 Student Performance Classification Project

## 📌 Project Overview

This project focuses on predicting student academic success using machine learning classification models.  
The dataset used is the **Student Performance Dataset** from the UCI Machine Learning Repository.

The goal is to transform student performance prediction into a **binary classification problem (pass/fail)** and compare different machine learning models.

---

## 📊 Dataset Description

The dataset contains demographic, social, and academic information about students, including:

- Study time
- Absences
- Family background
- Previous grades (G1, G2, G3)
- Other personal and educational attributes

The target variable is derived from the final grade:

- **Pass (1): G3 ≥ 10**
- **Fail (0): G3 < 10**

---

## ⚙️ Data Preprocessing

The following preprocessing steps were applied:

- Conversion of target variable into binary classification (pass/fail)
- Encoding of categorical variables
- Feature selection and preparation
- Checking for missing values and duplicates (none found)

---

## 🤖 Machine Learning Models

The following classification models were implemented and compared:

- Logistic Regression
- Random Forest

---

## 📈 Evaluation Metrics

Model performance was evaluated using:

- Accuracy
- Confusion Matrix
- Precision
- Recall
- F1-score
- Feature Importance (for Random Forest)

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib

---

## 🚀 How to Run

1. Clone the repository:
```bash
git clone https://github.com/Vildana99/student-performance-ml.git
