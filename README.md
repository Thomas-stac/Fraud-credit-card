# Credit Card Fraud Detection – Kaggle Dataset

## 📋 Brief description and context

This project focuses on detecting fraudulent credit card transactions using the [Kaggle Credit Card Fraud dataset](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud).  
The dataset is **highly imbalanced**, with only a small fraction of fraudulent cases compared to legitimate ones, making it a challenging classification problem.  

To address this issue, I applied the SMOTE (Synthetic Minority Oversampling Technique), a machine learning method that generates synthetic samples of the minority class (fraudulent transactions) based on their nearest neighbors.  
This approach helps the model learn better decision boundaries and avoid bias toward the majority (non-fraudulent) class.  

The goal was to develop and evaluate multiple classification models to accurately detect fraud while minimizing false positives.

---

## 🏆 Achievements

- **Comprehensive modeling approach**: Implemented and compared Logistic Regression, Random Forest, XGBoost, and a Neural Network.
- **SMOTE integration**: Applied SMOTE to rebalance the dataset and improve fraud detection performance.
- **Feature scaling and preprocessing**: Standardized and normalized transaction data to ensure fair comparison between models.
- **Model interpretability**: Analyzed feature importance to identify which transaction patterns contributed most to fraud detection.
- **High detection accuracy**: Achieved over **99.9% overall accuracy**, with solid recall on fraudulent cases.

---

## 🎯 Responsibilities

### Data preprocessing
- Handled significant class imbalance using SMOTE.
- Applied scaling and normalization to numerical features for model stability.
- Conducted exploratory data analysis to identify trends and correlations in transaction behavior.

### Model development
- Built and trained multiple models: Logistic Regression, Random Forest, XGBoost, and a Neural Network.
- Tuned hyperparameters using grid search and validation sets.
- Monitored model convergence and validation performance to prevent overfitting.

### Evaluation and insights
- Evaluated models using accuracy, precision, recall.
- Observed improved fraud recall rates after applying SMOTE.
- Compared performance across models to identify the best-performing approach for production deployment.

---

## 🛠️ Technology stack

- **Programming language**: Python  
- **Libraries**:
  - `Pandas`, `NumPy`: For data manipulation and analysis.
  - `Scikit-learn`: For model training, evaluation, and SMOTE implementation.
  - `XGBoost`: For gradient boosting classification.
  - `TensorFlow` / `Keras`: For deep learning model implementation.
  - `Matplotlib` and `Seaborn`: For visualization and performance analysis.

---

## 🔍 Sample model performance metrics

| Metric       | Value |
|--------------|-------|
| Accuracy (overall) | 99.9% |
| Precision (Fraud)  | 0.83 |
| Recall (Fraud)     | 0.56–0.78 |
| Precision (Non-Fraud) | 1.00 |
| Recall (Non-Fraud)    | 1.00 |

---

## 🖥️ Key code snippets

All implementation details, preprocessing steps, and model evaluation outputs are available in the **Jupyter Notebook attached to this repository**.  
The notebook includes detailed code for SMOTE application, model training, and performance analysis with visualization.

---
