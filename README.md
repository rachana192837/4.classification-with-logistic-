Logistic Regression on Breast Cancer Dataset
📌 Project Overview

This project applies Logistic Regression on the Breast Cancer dataset to classify tumors as benign or malignant. Logistic Regression is a commonly used binary classification algorithm that uses the sigmoid function to output probabilities.

📝 Steps Performed
1. Dataset Selection

Used the Breast Cancer dataset (commonly available in sklearn.datasets).
Target variable: diagnosis → Benign (B) or Malignant (M).

2. Data Preprocessing

Split the dataset into train and test sets.
Standardized features to ensure all input variables are on the same scale.

3. Model Training

Trained a Logistic Regression model on the training data.

4. Model Evaluation

Evaluated model performance using:
Confusion Matrix – to visualize TP, TN, FP, FN.
Precision & Recall – to assess correctness and sensitivity.
ROC Curve & AUC Score – to evaluate the model’s ability to distinguish between classes.
Achieved a strong ROC-AUC (~0.97) indicating excellent model performance.

5. Threshold Tuning

By default, Logistic Regression uses 0.5 as the probability cutoff.
Tuned the classification threshold to improve recall/precision trade-offs depending on application needs (e.g., cancer detection prefers higher recall).

6. Sigmoid Function Explanation

Logistic Regression applies the sigmoid function:
This function maps raw model outputs (any real number) into a probability between 0 and 1, allowing classification based on a chosen threshold.

📊 Results

The Logistic Regression model performed very well with:
High AUC (0.97)
Strong recall (important for detecting malignant cases)
Good precision-recall trade-off after threshold tuning.

✅ Conclusion

The Logistic Regression model provides a reliable and interpretable approach for binary classification on the Breast Cancer dataset. With proper threshold tuning, it can achieve high recall, making it suitable for medical applications where detecting malignant tumors is critical.
