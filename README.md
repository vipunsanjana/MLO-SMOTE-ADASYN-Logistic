
# 🏦 Bank Marketing Classification

This project demonstrates **Logistic Regression** for classifying **bank customer responses** using a **Bank Marketing dataset**. The model is trained, evaluated, and visualized entirely in a **Jupyter Notebook**.

---

## 📌 Features

* Apply **Logistic Regression** for binary classification
* Handle **imbalanced datasets** using **SMOTE** and **ADASYN**
* Evaluate model performance using:

  * **Confusion Matrix**
  * **Accuracy Score**
  * **Classification Report**
  * **ROC Curve & AUC Score**
* Visualize results with **Seaborn** and **Matplotlib**

---

## 📂 Project Structure

```
Bank-Marketing-Classification/
│── data/
│    └── Bank_Imbalance.CSV      # Dataset file
│── MLO-imbalanced-logistic-regression.ipynb   # Main notebook with full workflow
│── requirements.txt             # Dependencies
│── README.md                    # Documentation
```

---

## ⚙️ Installation

```bash
# Clone repository
git clone https://github.com/vipunsanjana/MLO-SMOTE-ADASYN-Logistic.git
cd MLO-SMOTE-ADASYN-Logistic

# Install dependencies
pip install -r requirements.txt

# Launch Jupyter Notebook
jupyter notebook
```

---

## 🚀 Usage

Open the notebook:

```
MLO-imbalanced-logistic-regression.ipynb
```

The notebook will:

* Load and explore the **Bank Marketing dataset**
* Handle **imbalanced data** using **SMOTE** and **ADASYN**
* Split data into **train and test sets**
* Train a **Logistic Regression** model
* Predict on the test set
* Display **Accuracy**, **Classification Report**
* Plot **Confusion Matrix** and **ROC Curve**

---

## 📊 Example Output

```
Accuracy: 0.61

Confusion Matrix:
[[750  50]
 [ 60 140]]

Classification Report:
              precision    recall  f1-score   support
           0       0.93      0.94      0.93       800
           1       0.74      0.70      0.72       200
           
ROC AUC Score: 0.88
```

---

## 📚 Learnings

* Logistic Regression is effective for **binary classification**
* **SMOTE** and **ADASYN** help address class imbalance
* **Confusion Matrix** and **ROC Curve** provide insights on model performance
* Data preprocessing, feature selection, and resampling improve predictive accuracy

---

## 🛠️ Tech Stack

* Python 3.x
* pandas, numpy
* scikit-learn
* imbalanced-learn (SMOTE, ADASYN)
* seaborn, matplotlib
* Jupyter Notebook

---

## 👨‍💻 Author

**Vipun Sanjana**
*Software Engineer | Full Stack | ML & DevOps*

---
