## Medical Cost Prediction Using Regression Models
A regression-based project predicting individual medical insurance charges using demographic and lifestyle factors. The dataset (from Kaggle's Medical Cost Personal Dataset) includes variables such as age, BMI, smoker status, and region.

### Tools and Libraries
- Languages: Python
- Libraries: pandas, seaborn, matplotlib, scikit-learn
- Models: Linear Regression, Random Forest Regressor
- Techniques: Feature Scaling, One-Hot Encoding, Model Evaluation (MAE, RMSE, R^2), Pipeline Automation

### Dataset Information
- Source: Kaggle
- Features:
- age
- sex (male/female)
- bmi
- children (number of dependents)
- smoker (yes/no)
- region
- charges (target variable)

### Methodology
- Exploratory Data Analysis (EDA)
- visualized distributions of medical charges and the impact of smoking
- created a correlation heatmap to identify relationships between variables
- observed that smoking status and age strongly correlate with medical costs

- Data Preprocessing
- standardized numerical features (age, bmi, children) using StandardScaler
- One-hot encoded categorical variables (sex, smoker, region) using OneHotEncoder
- Combined transformations via a ColumnTransformer

- Model Training
- Linear Regression served as a baseline model
- Random Forest Regressor was used to capture nonlinear relationships
- Split dataset into 80% training and 20% testing

- Evaluation Metrics
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R^2 Score (Coefficient of Determination)

### Results Summary

- Model: R^2 Score MAE RMSE
- Linear Regression: 0.784 4,181 5,796
- Random Forest Regressor: 0.865 2,556 4,579

### Interpretation

- the Random Forest model explained about 86% of the variance in medical costs, significantly outperforming the linear model
- on average, predictions were within 2,500-4,500 dollars of true charges
- smoker status emerged as the most influential predictor

# Author
Benjamin Henson
https://www.linkedin.com/in/hensonben/
