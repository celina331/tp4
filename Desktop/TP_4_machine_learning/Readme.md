
**8. Final Discussion**

**Model Evaluation and Generalization**

- **Best Model:** Linear Regression achieved the best generalization, with a Testing RMSE of **1.1016** and a Testing R² of **0.2036**.
- **Generalization Gap:** Gradient Boosting showed the largest generalization gap (**0.0313**), indicating slight overfitting.
- **Overfitting Prevention:** Lasso regularization, Decision Tree depth limitation, and cross-validation helped control model complexity.
- **Model Selection:** Validation performance provides a more reliable basis for model selection than training performance.
- **Test Set Protection:** The final test set was kept separate from model selection to prevent data leakage and ensure an unbiased evaluation.
- **Model Performance:** The best R² (**0.2036**) suggests that the survey features have limited predictive power, explaining approximately 20.36% of the variation in student performance.

**Conclusion**

Linear Regression achieved the best overall testing performance. However, the relatively low R² indicates that the available survey features do not fully explain student performance. This experiment highlights the importance of model generalization, regularization, cross-validation, and reliable evaluation techniques in Machine Learning.
