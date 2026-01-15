# Fraud Detection Using Supervised and Unsupervised Machine Learning

## Project Overview
Fraud detection is a real-world machine learning problem characterized by **extreme class imbalance**, evolving patterns, and high business risk.

This capstone project explores and compares:
- **Unsupervised anomaly detection** (Isolation Forest)
- **Supervised fraud classification** (Logistic Regression)

The goal is not to maximize accuracy, but to understand **tradeoffs between recall, precision, and business cost**.

---

## Dataset
- **Name:** Credit Card Transactions Dataset
- **Transactions:** 284,807
- **Fraud cases:** 492 (≈0.17%)

Due to licensing restrictions, the dataset is not included in this repository.

---

## Project Structure
notebooks/
├── 01_exploration_and_understanding.ipynb
├── 02_unsupervised_anomaly_detection.ipynb
└── 03_supervised_fraud_detection.ipynb

Each notebook represents a logical stage of the data science workflow.

---

## Models Used

### Unsupervised Learning
- **Isolation Forest**
- Detects rare and unusual transaction patterns
- Does not require labeled data
- Useful as an early-warning system

### Supervised Learning
- **Logistic Regression**
- Learns known fraud patterns
- Uses class weighting and threshold tuning
- High recall but low precision due to imbalance

---

## Key Findings
- Accuracy is misleading for imbalanced datasets
- Unsupervised models help discover unknown fraud patterns
- Supervised models are effective at exploiting known fraud behavior
- Threshold tuning allows control over business risk
- Real-world fraud systems use **both approaches together**

---

## Business Perspective
- Missing fraud leads to financial loss
- False positives cause customer dissatisfaction
- Models must balance recall and precision based on operational cost

This project demonstrates how machine learning supports decision-making rather than replacing it.

---

## Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib

---

## Author
**Bhavesh Lambar**

Aspiring Data Scientist | Machine Learning Enthusiast
