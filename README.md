# Customer Churn Prediction

This project focuses on predicting customer churn (`Exited = 1`) in a bank using Machine Learning techniques. The goal is to identify customers likely to leave the bank, improving retention strategies and business decisions.

## Project Overview

The dataset contains customer information, including demographic, account, and transaction features. The project applies data preprocessing, feature scaling, class balancing, and classification models to predict churn.

### Key Steps

1. **Data Preprocessing**  
   - Handling missing values  
   - One-Hot Encoding of categorical features  
   - Feature scaling for numeric variables using `StandardScaler`

2. **Handling Class Imbalance**  
   - Dynamic upsampling of the minority class (`Exited = 1`)  
   - Class weight adjustment for RandomForest

3. **Model Training and Evaluation**  
   - RandomForestClassifier with threshold tuning  
   - Logistic Regression as a baseline comparison  
   - Metrics: F1 score (to evaluate minority class) and AUC-ROC (overall model performance)

4. **Model Comparison**  
   - RandomForest outperformed Logistic Regression in both F1 and AUC-ROC metrics, capturing non-linear patterns in the data.

## Results

| Model                | F1 Score | AUC-ROC |
|---------------------|---------|---------|
| RandomForest         | 0.638   | 0.861   |
| Logistic Regression  | 0.508   | 0.763   |

## How to Run

1. Clone the repository:

```bash
git clone https://github.com/<your-username>/customer-churn-prediction.git
