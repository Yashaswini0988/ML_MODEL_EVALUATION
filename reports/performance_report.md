# Performance Report

## Project Title
Model Evaluation and Hyperparameter Tuning using the Titanic Dataset

---

## Objective

The objective of this task was to evaluate multiple baseline machine learning models, compare their performance using standard classification metrics, and improve the best-performing model through hyperparameter tuning.

---

## Dataset

The Titanic dataset was used for this project. The dataset was preprocessed by handling missing values, encoding categorical variables, and performing feature engineering before model training.

---

## Baseline Models

Two baseline classification models were trained:

- Logistic Regression
- Decision Tree Classifier

Both models were trained using an 80/20 train-test split.

---

## Evaluation Metrics

The following evaluation metrics were used:

- Accuracy
- Precision
- Recall
- F1-Score

These metrics were selected because the Titanic dataset is a binary classification problem. Accuracy measures overall correctness, Precision measures the proportion of correct positive predictions, Recall measures the ability to identify actual positive cases, and F1-Score provides a balanced measure of Precision and Recall.

---

## Performance Comparison

Both baseline models were evaluated on the test dataset.

The Logistic Regression model produced reliable and consistent classification performance, while the Decision Tree Classifier showed competitive results but was more prone to overfitting.

Based on the evaluation metrics, Logistic Regression was selected as the best-performing baseline model.

---

## Performance Visualization

A Confusion Matrix was generated to visualize the classification performance of the selected model.

The confusion matrix illustrates:

- True Positives
- True Negatives
- False Positives
- False Negatives

The visualization was saved as:

images/confusion_matrix.png

---

## Hyperparameter Tuning

GridSearchCV was applied to the Logistic Regression model to optimize its hyperparameters.

The tuning process searched multiple parameter combinations using 5-fold cross-validation and selected the configuration with the highest validation accuracy.

The optimized model achieved improved performance compared to the baseline model.

---

## Conclusion

This task successfully demonstrated the evaluation and optimization of machine learning models. Logistic Regression and Decision Tree Classifier were trained and compared using standard classification metrics. Logistic Regression was selected as the best-performing model and further optimized using GridSearchCV. The optimized model provided better generalization and improved predictive performance.