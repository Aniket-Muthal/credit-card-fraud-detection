# 💳 **`Credit Card Fraud Detection`**
An intelligent, modular system that detects anomalous credit card transactions using clustering and neural networks for scalable fraud prevention.

---
## 📌 Project Overview
Company ABC, a major credit card company, faces challenges with its existing fraud detection system, which struggles to adapt to new fraud patterns. This project aims to build a scalable and modular fraud detection system using neural networks and clustering techniques, leveraging object-oriented programming (OOP) principles.

---
## 🎯 Objective
- Detect potentially fraudulent transactions using unsupervised and supervised learning.
- Build a modular pipeline using OOP for scalability and maintainability.
- Provide visual insights and statistical summaries to support fraud investigation.

---
## 📁 Dataset Description

### `cc_info.csv`
| Column             | Description                                      |
|--------------------|--------------------------------------------------|
| `credit_card`      | Unique identifier for each card                  |
| `city`             | City of the cardholder                           |
| `state`            | State of the cardholder                          |
| `zipcode`          | Zip code of the cardholder                       |
| `credit_card_limit`| Credit limit of the card                         |

### `transactions.csv`
| Column                    | Description                                  |
|---------------------------|----------------------------------------------|
| `credit_card`             | Unique identifier for each transaction       |
| `date`                    | Timestamp of the transaction                 |
| `transaction_dollar_amount` | Amount spent in the transaction           |
| `Long`                    | Longitude of transaction location            |
| `Lat`                     | Latitude of transaction location             |

---
## 🛠️ Tech Stack
- Python - Programming Language
- NumPy, Pandas - Data manipulation and analysis
- Matplotlib, Seaborn - Data visualization
- Scikit-learn - Machine Learning models and utilities
- TensorFlow / Keras - Deep Learning model
- Warnings - To suppress unnecessary warnings
nings

---
## 📂 Folder Structure

``` text
credit-card-fraud-detection/
├── 📁 data/                                      # Datasets used for analysis
│   ├── cc_info.csv                                # Cardholder demographic and account info
│   └── transactions.csv                           # Transaction-level data with fraud labels
│
├── 📁 notebooks/                                 # Exploratory and modeling notebooks
│   └── credit_card_fraud_detection_model.ipynb    # Main analysis and modeling notebook
│
├── README.md                                      # Project overview and instructions
└── LICENSE                                        # License information
```
---
## 🧹 Data Preprocessing
- Converted `credit_card` and `zipcode` to `object` type.
- Converted `date` to `datetime` format.
- Merged both datasets on `credit_card`.
- Extracted temporal features: `month`, `day`, `time`, `time_group`.

---
## 📊 Exploratory Data Analysis
- Univariate and bivariate analysis of categorical and numerical features.
- Fraud rate analysis across time, location, and transaction attributes.
- Correlation heatmaps and KDE plots for feature distributions.

---
## 🧱 Object-Oriented Design
Implemented a class `FraudDetectionModel` with the following methods:
- `data_preprocessing()`
- `build_kmeans()`
- `create_labels()`
- `visualize_fraudulent_transactions()`
- `build_model()`
- `train_model()`
- `evaluate_model()`

---
## 🔍 Clustering-Based Fraud Detection
- Applied **KMeans clustering** with 2 clusters.
- Identified the cluster with higher average transaction amount as fraudulent.
- Assigned binary fraud labels (`is_fraudulent`) accordingly.

---
## 🧠 Neural Network Model
- Built a feedforward neural network using TensorFlow/Keras.
- Input: One-hot encoded categorical features + scaled numerical features.
- Output: Binary classification (`fraudulent` or `not fraudulent`).
- Evaluated using classification report and confusion matrix.

### Architecture
- **Input Layer**: One-hot encoded categorical + scaled numerical features
- **Hidden Layers**: 64 → 32 neurons with ReLU activation
- **Output Layer**: Sigmoid activation for binary classification

### Evaluation
- **Loss Function**: Binary Crossentropy
- **Optimizer**: Adam
- **Metrics**: Accuracy

---
## ✅ Results
- Effective **clustering-based fraud labeling** enabled robust training data.
- Neural network achieved **near-perfect classification** with minimal false negatives.
- Visualizations provided **actionable insights** for fraud analysts.

| Metric               | Value     |
|----------------------|-----------|
| Accuracy             | 100%      |
| Precision (fraud)    | 100%      |
| Recall (fraud)       | 99.6%     |
| Fraud Detection Rate | ~1.8%     |

- Fraudulent transactions tend to have **higher dollar amounts** and occur more frequently during **late night and early morning hours**.
- Geographic patterns reveal elevated fraud rates in specific regions (e.g., Bronx, Detroit, Amarillo).

---
## 🧾 Conclusion
This project successfully demonstrates a hybrid fraud detection approach using clustering and neural networks. The modular design ensures scalability, and the visual analytics provide actionable insights. While the model performs well on historical data, future work should focus on real-time detection and interpretability using tools like SHAP.

---
## 🚀 Future Enhancements
- Incorporate geospatial anomaly detection.
- Use SHAP for model interpretability.
- Integrate real-time streaming data for live fraud detection.

---
## 👨‍💻 Author & Contact

**Aniket Muthal**

Let’s connect and advance strategic machine learning together 🚀
- 📧 Email: [aniketmuthal4@gmail.com]
- 🔗 LinkedIn: [https://www.linkedin.com/in/aniket-muthal]

---