# Titanic Survival Prediction Using Machine Learning

## Overview
This project predicts whether a passenger survived the Titanic disaster using various Machine Learning classification algorithms. The dataset was preprocessed, scaled, and used to train multiple models. The performance of each model was evaluated using accuracy, precision, recall, F1-score, and confusion matrices.

## Dataset
The project uses the Titanic dataset containing passenger information such as:

- Passenger Class (Pclass)
- Sex
- Age
- Number of Siblings/Spouses (SibSp)
- Number of Parents/Children (Parch)
- Fare
- Embarked Port
- Alone

### Target Variable
- **Survived**
  - 0 = Did Not Survive
  - 1 = Survived

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

## Project Workflow

1. Data Loading and Exploration
2. Data Cleaning and Preprocessing
3. Feature Encoding
4. Feature Scaling using StandardScaler
5. Train-Test Split
6. Model Training
7. Model Evaluation
8. Performance Comparison

## Models Implemented

- Logistic Regression
- K-Nearest Neighbors (KNN)
- Naive Bayes
- Decision Tree Classifier
- Support Vector Machine (SVM)

## Results

| Model | Accuracy |
|---------|---------|
| Logistic Regression | 77.0% |
| K-Nearest Neighbors (KNN) | 78.1% |
| Naive Bayes | 77.5% |
| Decision Tree | 76.9% |
| Support Vector Machine (SVM) | **82.6%** |

### Best Performing Model

**Support Vector Machine (SVM)** achieved the highest accuracy of **82.6%**, making it the most effective model for predicting passenger survival in this project.

## Key Learnings

- Data preprocessing and feature scaling significantly impact model performance.
- Different classification algorithms perform differently on the same dataset.
- Evaluation metrics such as Precision, Recall, and F1-Score provide deeper insights beyond accuracy.
- SVM demonstrated superior classification performance on the Titanic dataset.

## Future Improvements

- Hyperparameter tuning using GridSearchCV
- Feature engineering
- Ensemble methods such as Random Forest and XGBoost
- Deployment using Streamlit or Flask

## Author

**Kankana Ghosh**  
B.Tech, Electronics & Communication Engineering  
University Visvesvaraya College of Engineering (UVCE)
