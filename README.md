# 💳 Credit Card Fraud Detection 🚀

> Detecting fraudulent transactions in real-world financial data using machine learning and advanced evaluation techniques.

---

## 📌 Overview

This project focuses on building a **robust fraud detection system** using machine learning on a **highly imbalanced dataset**.
The objective is to accurately identify fraudulent transactions while minimizing false positives — a critical requirement in real-world banking systems.

---

## ⚙️ Tech Stack

* 🐍 Python
* 📊 NumPy, Pandas
* 📈 Matplotlib, Seaborn
* 🤖 Scikit-learn

---

## 📊 Dataset

* 📦 **284,807 transactions**
* ⚠️ Highly imbalanced:

  * Non-Fraud: ~99.83%
  * Fraud: ~0.17%
* 🔐 Features are **PCA-transformed (V1–V28)** for privacy
* Additional features: `Time`, `Amount`, `Class`

---

## 🔍 Problem Statement

Fraud detection is a **highly imbalanced classification problem**, where traditional metrics like accuracy can be misleading.
The challenge is to design a model that effectively identifies rare fraud cases without generating excessive false alarms.

---

## 🚀 Approach

### 1️⃣ Data Preprocessing

* Checked and confirmed no missing values
* Removed duplicate transactions
* Applied **log transformation** to reduce skewness in `Amount`

---

### 2️⃣ Exploratory Data Analysis (EDA)

* Visualized extreme class imbalance
* Analyzed transaction distributions
* Explored feature relationships using correlation

---

### 3️⃣ Handling Class Imbalance

* Applied `class_weight` to penalize fraud misclassification
* Used **Stratified splitting** to maintain class distribution
* Implemented **Stratified K-Fold Cross Validation**

---

### 4️⃣ Model Building

Compared multiple models:

* 🌳 Decision Tree
* ⚡ Hist Gradient Boosting
* 🌲 Random Forest

---

### 5️⃣ Model Evaluation

Used metrics suitable for imbalanced data:

* 🎯 **PR-AUC (Primary Metric)**
* 📊 Confusion Matrix
* 📉 Precision, Recall, F1-score

---

### 6️⃣ Hyperparameter Tuning

* Used **RandomizedSearchCV**
* Optimized:

  * `n_estimators`
  * `max_depth`
  * `min_samples_leaf`
  * `max_features`

---

## 🏆 Results

* 🥇 Best Model: **Random Forest Classifier**
* 📉 Test Accuracy: ~99.95% *(misleading due to imbalance)*
* 🎯 **PR-AUC Score: ~0.86**
* ✅ High precision with strong fraud detection capability

---

## 📈 Key Insights

* 🚫 Accuracy is unreliable for imbalanced datasets
* 🎯 PR-AUC is a more meaningful metric for fraud detection
* ⚖️ Class weighting significantly improves performance
* 🌲 Ensemble models outperform single models

---

## 🧠 Learning Outcomes

* Handling real-world imbalanced datasets
* Choosing appropriate evaluation metrics
* Implementing cross-validation techniques
* Performing hyperparameter tuning
* Building scalable ML pipelines

---

## 📂 Project Structure

```
credit-card-fraud-detection/
│
├── fraud_detection.ipynb
├── requirements.txt
├── .gitignore
├── README.md
```

---

## ⚡ How to Run

```bash
pip install -r requirements.txt
```

```bash
jupyter notebook
```

---

## 📥 Dataset

Dataset from Kaggle:
👉 https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud

---

## 📊 Final Output

The optimized Random Forest model achieved a **PR-AUC score of ~0.86**, demonstrating strong ability to detect fraudulent transactions while maintaining a balance between precision and recall.

---

## 🚀 Future Improvements

* 🔁 Apply SMOTE / advanced resampling
* ⚡ Experiment with XGBoost / LightGBM
* 🌐 Build real-time fraud detection API
* 📊 Deploy interactive dashboard using Streamlit

---

## 👨‍💻 Author

**Manjunathen P**

---

## ⭐ Support

If you found this project useful, consider giving it a ⭐ on GitHub!
