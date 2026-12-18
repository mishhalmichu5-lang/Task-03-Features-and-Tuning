Task 03 – Features and Tuning

Project Overview

This project focuses on improving a Decision Tree classification model using feature engineering and hyperparameter tuning.

The Iris dataset from Scikit-learn was used for this machine learning task.

Objectives

- Create at least two engineered features.
- Apply 5-fold cross-validation.
- Compare baseline and improved model performance.
- Perform hyperparameter tuning using GridSearchCV.
- Evaluate the final model using test data.

Dataset

The Iris dataset contains flower measurements belonging to three different species:

- Setosa
- Versicolor
- Virginica

Feature Engineering

Two new features were created:

1. Sepal Area = Sepal Length × Sepal Width
2. Petal Area = Petal Length × Petal Width

Model Used

Decision Tree Classifier.

Techniques Applied

- Train-test split
- Feature engineering
- Stratified 5-fold cross-validation
- Machine learning pipeline
- GridSearchCV
- Model evaluation
- Performance visualization

Results

Evaluation| Accuracy
Baseline CV Accuracy| 95.00%
Improved CV Accuracy| 95.83%
Best Tuned CV Accuracy| 97.50%
Baseline Test Accuracy| 93.33%
Tuned Test Accuracy| 93.33%

Conclusion

Feature engineering and hyperparameter tuning improved the cross-validation performance of the Decision Tree model.

The best cross-validation accuracy achieved was 97.50%.

The final test accuracy remained unchanged at 93.33%.

This project demonstrates the importance of feature engineering, cross-validation, and hyperparameter tuning in machine learning.

How to Run

1. Download the notebook.
2. Open Google Colab.
3. Upload the notebook.
4. Select Runtime → Run all.
5. Review the outputs and evaluation results.

Libraries Used

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn