# 🏦 Banking Customer Churn Prediction Using ANN

An end-to-end Deep Learning project that predicts whether a bank customer is likely to leave the bank using an Artificial Neural Network (ANN), integrated with an interactive Streamlit web application.

## 🚀 Live Demo

[![Streamlit App](https://img.shields.io/badge/Streamlit-Live%20Demo-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)](https://ann-classification-churn-shivam.streamlit.app/)

Enter customer details and get real-time churn probability predictions.

## 🛠️ Technologies Used

- Python
- TensorFlow & Keras
- Scikit-learn
- Pandas & NumPy
- Streamlit
- Pickle

## 📊 Input Features and Recommended Ranges

Use the following ranges to test the application.

| Input Feature | Recommended Range / Options |
|---|---|
| Credit Score | 350–850 |
| Geography | France, Germany, Spain |
| Gender | Male, Female |
| Age | 18–92 years |
| Tenure | 0–10 years |
| Balance | 0–250,000 |
| Number of Products | 1–4 |
| Has Credit Card | 0 = No, 1 = Yes |
| Is Active Member | 0 = No, 1 = Yes |
| Estimated Salary | 0–200,000 |

## 🧪 Sample Test Inputs

| Input Feature | Customer A | Customer B |
|---|---:|---:|
| Credit Score | 750 | 450 |
| Geography | France | Germany |
| Gender | Male | Female |
| Age | 30 | 60 |
| Tenure | 7 | 2 |
| Balance | 50,000 | 150,000 |
| Number of Products | 2 | 1 |
| Has Credit Card | 1 | 0 |
| Is Active Member | 1 | 0 |
| Estimated Salary | 80,000 | 45,000 |

Try both customer profiles and compare their predicted churn probabilities.

## 🧠 Project Workflow

- Data cleaning and preprocessing.
- Label encoding and one-hot encoding.
- Train-test split and feature scaling.
- ANN model training using TensorFlow and Keras.
- Model evaluation and serialization.
- Streamlit application development and deployment.


⭐ If you found this project useful, consider starring the repository.

*Developed for educational and demonstration purposes.*
