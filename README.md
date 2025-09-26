💳 Credit Card Fraud Detection

Detecting fraudulent transactions is a critical task in financial systems where trust and security are paramount. This project leverages scikit-learn’s Logistic Regression on the Kaggle Credit Card Fraud Dataset to classify transactions as legitimate (0) or fraudulent (1).

📂 Dataset

Source: https://www.kaggle.com/mlg-ulb/creditcardfraud



Features:

Time: Seconds elapsed between each transaction and the first transaction.

V1–V28: Anonymized features obtained via PCA transformation for confidentiality.

Amount: Transaction amount.

Class: Target variable → 0 = Legit | 1 = Fraud.

⚠️ Highly imbalanced dataset: Only ~0.17% of transactions are fraudulent.