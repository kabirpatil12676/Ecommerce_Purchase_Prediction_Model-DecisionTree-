# E-commerce Purchase Prediction using Decision Trees

## Project Overview
This project aims to predict whether a visitor to an e-commerce website is likely to complete a purchase based on their browsing behavior. The objective is to help businesses identify high-intent users, optimize marketing strategies, and improve overall conversion rates.

A Decision Tree classification model was developed using structured exploratory data analysis, feature preprocessing, and pruning techniques to ensure interpretability and reliable performance.

---

## Business Problem
E-commerce platforms receive large volumes of traffic daily, but only a small fraction of visitors convert into customers. Without predictive insights, marketing efforts often become inefficient and expensive.

This project addresses the following question:

Which website visitors are most likely to complete a purchase?

---

## Dataset Description
- Total sessions: 12,330 unique user sessions  
- Feature types: Numerical and categorical variables  
- Target variable: Purchase (Yes / No)  
- Primary challenge: Class imbalance  

Each row represents a unique user session, ensuring unbiased behavioral analysis.

---

## Exploratory Data Analysis (EDA)
Exploratory data analysis was conducted to understand user behavior and identify patterns related to purchasing activity. The analysis includes:
- Distribution analysis of numerical features  
- Relationship between session behavior and purchase outcome  
- Correlation analysis  

---

## Data Preprocessing
- Missing values were handled appropriately  
- Categorical features were encoded  
- Feature matrices were prepared for modeling  
- Class imbalance was considered during evaluation  

---

## Model Development
- Algorithm: Decision Tree Classifier  

Decision Trees were selected for their interpretability, allowing clear explanation of model decisions to business stakeholders.

### Pruning Strategy
To reduce overfitting and improve generalization, the following pruning techniques were applied:
- Maximum tree depth  
- Minimum samples required for splitting  
- Minimum samples required at leaf nodes  

---

## Model Evaluation
Due to class imbalance, performance was evaluated using the F1-score rather than accuracy.

| Metric   | Result |
|----------|--------|
| F1-score | Meets or exceeds the benchmark value of 0.55 |

This ensures a balanced evaluation of both precision and recall.

---

## Model Interpretability
The trained Decision Tree was visualized to analyze decision paths and feature importance, enabling transparency and explainability for non-technical stakeholders.

---

## Business Impact
- Identifies high-intent visitors for targeted marketing  
- Reduces inefficient advertising spend  
- Supports conversion-focused personalization  
- Enhances data-driven decision-making  

---

## Technology Stack
- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- Scikit-learn  

---

## Key Learnings
- Importance of appropriate evaluation metrics for imbalanced datasets  
- Effect of pruning on controlling model complexity  
- Value of interpretability in business-driven machine learning projects  

---

## Future Enhancements
- Explore ensemble models such as Random Forest and Gradient Boosting  
- Apply hyperparameter tuning using GridSearchCV  
- Address class imbalance using techniques like SMOTE or class weighting  

---

## Author
Kabir Patil  
B.Tech | Aspiring Data Analyst and Machine Learning Engineer
