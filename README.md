Employee Attrition Prediction Using Logistic Regression
1. Problem Statement
TalentCore Pvt. Ltd. is experiencing increasing employee resignations, leading to higher
recruitment costs, project delays, and loss of skilled talent. The objective is to build an intelligent ML
system that predicts whether an employee is likely to leave the company based on job satisfaction,
salary, age, work-life balance, training hours, bonuses, and other work-related factors.
2. Dataset Description
The dataset contains 900 rows and 15 features representing realistic employee metrics. Target
Variable: 0 - Employee stays
1 - Employee leaves
3. Model Development
3.1 Baseline Logistic Regression
Accuracy: 0.86
Macro F1-score: 0.86
Observation: Good overall performance but slightly lower recall for employees who leave.
3.2 Ridge Logistic Regression (L2)
Accuracy: 0.86
Macro F1-score: 0.86
Observation: Balanced predictions but no improvement over baseline model.
3.3 Lasso Logistic Regression (L1)
Accuracy: 0.87
Macro F1-score: 0.87
Observation: Best performance with improved prediction of employee attrition and feature selection.
4. Model Comparison
Baseline Accuracy: 0.86
Ridge Accuracy: 0.86
Lasso Accuracy: 0.87
5. Final Recommendation
Lasso (L1-Regularized Logistic Regression) is recommended as it provides the best balance
between accuracy, interpretability, and generalization.
6. Business Impact
The model helps HR proactively identify at-risk employees, reduce attrition costs, and improve
workforce planning.
7. Conclusion
L1 regularization improves model performance and interpretability, making it the most suitable
model for employee attrition prediction.
