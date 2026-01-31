# Credit Card Fraud Detection

This project is a machine learning implementation for detecting fraudulent credit card transactions using Python in Jupyter Notebook. It explores real-world challenges like class imbalance and applies various models to identify fraud effectively.

## 🔍 Objective

To develop a classification model that can accurately identify fraudulent transactions in a highly imbalanced dataset using supervised machine learning techniques.

## 📁 Dataset

- The dataset used is the **Credit Card Fraud Detection** dataset available on [Kaggle](https://www.kaggle.com/mlg-ulb/creditcardfraud).
- It contains transactions made by European cardholders in September 2013.
- Features are anonymized using PCA (V1, V2, ..., V28) except for 'Time', 'Amount', and 'Class'.

## ⚙️ Technologies Used

- Python
- Jupyter Notebook
- Libraries: Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, Imbalanced-learn

## 📊 Data Preprocessing

- Data cleaning and normalization
- Handled class imbalance using:
  - Undersampling
  - Oversampling (SMOTE)
- Split the dataset into train and test sets

## 📈 Model Training

Trained and evaluated the following models:

- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier
- XGBoost Classifier (optional)
- K-Nearest Neighbors

## 🧪 Evaluation Metrics

Used metrics suited for imbalanced datasets:

- Confusion Matrix
- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC Curve

## ✅ Results

- Best performance achieved using **Random Forest** and **XGBoost**.
- ROC-AUC Score: ~0.98+
- High Recall rate for fraudulent transactions

## 📌 Key Insights

- Fraudulent transactions are rare (~0.17% of data)
- Precision-Recall balance is more important than accuracy
- Ensemble models performed better than individual classifiers

## 📎 Output Sample

Confusion Matrix: [[85280   15] [   5   144]]

Classification Report: precision    recall  f1-score   support 0       1.00      1.00      1.00     85295 1       0.91      0.97      0.94       149

ROC-AUC Score: 0.984

## 📂 Folder Structure

. ├── Credit-Card-Fraud-Detection.ipynb 
├── README.md └── dataset └── creditcard.csv


