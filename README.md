# 💳 Credit Card Fraud Detection

##  Project Overview

This project focuses on detecting fraudulent credit card transactions using machine learning techniques. The goal is to identify fraud cases effectively despite highly imbalanced data.

---

##  Objective

* Detect fraudulent transactions from normal ones
* Handle class imbalance problem
* Build a reliable machine learning model
* Evaluate performance using appropriate metrics

---

##  Tools & Technologies

* Python
* Pandas
* NumPy
* Matplotlib & Seaborn
* Scikit-learn

---

##  Dataset

The dataset contains credit card transactions with:

* Time
* Amount
* PCA-transformed features (V1–V28)
* Target variable (`Class`)

  * 0 → Normal
  * 1 → Fraud

---

## 📊 Visualizations

### Fraud vs Normal Transactions

![Fraud Distribution](images/fraud_distribution.png)

### Amount Distribution by Class

![Amount Distribution](images/amount_boxplot.png)

### Confusion Matrix

![Confusion Matrix](images/confusion_matrix.png)

---

##  Methodology

1. Data loading and exploration
2. Handling class imbalance using undersampling
3. Feature scaling using StandardScaler
4. Train-test split
5. Model building using Logistic Regression
6. Model evaluation using confusion matrix and classification report

---

## 📈 Results & Insights

* The dataset was highly imbalanced
* After balancing, model performance improved significantly
* Fraud detection recall improved from **0.58 → 0.90**
* The model successfully detects most fraudulent transactions

---

##  Conclusion

The project demonstrates how handling class imbalance can significantly improve fraud detection performance. The model achieves a good balance between precision and recall.

---

##  Future Improvements

* Try advanced models (Random Forest, XGBoost)
* Use SMOTE for better balancing
* Deploy model using a web app (Streamlit)

---

## 👨‍💻 Author

Akash Prakashan
