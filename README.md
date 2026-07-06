# Model Evaluation and Hyperparameter Tuning

## Project Overview

This project demonstrates the evaluation and optimization of machine learning models using the Titanic dataset. Two baseline classification models were trained and evaluated, followed by hyperparameter tuning of the best-performing model using GridSearchCV.

---

## Dataset

Dataset: Titanic Dataset

The dataset was preprocessed before model training. The preprocessing included:

- Handling missing values
- Encoding categorical variables
- Feature engineering
- Data cleaning

The cleaned dataset is stored in:

data/final_cleaned_dataset.csv

---

## Project Structure

```
ML_MODEL_EVALUATION/

├── data/
├── images/
├── notebooks/
├── reports/
├── README.md
└── requirements.txt
```

---

## Technologies Used

- Python
- Pandas
- Scikit-learn
- Matplotlib
- Jupyter Notebook

---

## Models Used

- Logistic Regression
- Decision Tree Classifier

---

## Model Evaluation

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score

The best-performing model was selected based on these metrics.

---

## Hyperparameter Tuning

GridSearchCV was used to optimize the Logistic Regression model by tuning:

- C
- Solver
- Maximum Iterations

---

## Performance Visualization

The project includes:

- Confusion Matrix

Saved under:

images/confusion_matrix.png

---

## Results Summary

- Successfully trained two baseline models.
- Compared model performance using classification metrics.
- Optimized the best-performing model using GridSearchCV.
- Generated and saved performance visualizations.

---

## How to Run

1. Clone the repository.
2. Install the required dependencies.

```
pip install -r requirements.txt
```

3. Open

```
notebooks/model_evaluation_and_tuning.ipynb
```

4. Run all notebook cells.