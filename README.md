# Student Performance Prediction using Machine Learning

A machine learning project that analyzes the key factors influencing student academic success and predicts their final exam scores. The project covers the entire data pipeline, including comprehensive data cleaning, exploratory data analysis (EDA), feature engineering, predictive modeling, and feature importance visualization.

## Project Overview
Student performance is heavily influenced by a combination of demographic and socioeconomic factors—such as parental education levels, lunch types, test preparation courses, and previous academic records. This project explores these underlying variables and builds robust machine learning regression models to accurately forecast student exam outcomes, helping educators implement early intervention strategies.

## Objectives
- Analyze key demographic and academic factors affecting student performance.
- Clean and preprocess the dataset (handle missing values, encode categorical data, scale features).
- Build and train multiple machine learning regression models to predict final scores.
- Compare model performance using industry-standard evaluation metrics.
- Visualize feature importance to uncover which factors weight student outcomes the most.

## Tech Stack & Libraries Used
- **Language:** Python
- **Environment:** Jupyter Notebook / Google Colab
- **Libraries:** Pandas, NumPy, Scikit-Learn, Matplotlib, Seaborn

## Workflow & Key Steps Performed
1. **Data Collection:** Gathered student performance metrics from the target repository.
2. **Data Preprocessing:** Cleaned missing values, handled anomalies, performed label/one-hot encoding on categorical variables, and scaled numerical features.
3. **Exploratory Data Analysis (EDA):** Visualized feature distributions and correlation matrices between demographic factors and exam scores.
4. **Feature Engineering & Selection:** Selected and optimized relevant feature inputs to maximize algorithmic precision.
5. **Model Training:** Implemented multiple supervised learning algorithms to determine the most effective model structure.
6. **Model Evaluation:** Benchmarked test predictions against standardized baseline metrics.
7. **Feature Importance Analysis:** Leveraged tree-based weights to map out key predictive variables.

## Machine Learning Models Compared
- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor
- Gradient Boosting Regressor

## Evaluation Metrics Used
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score (Coefficient of Determination)

## Dataset Source
The data used throughout this project is sourced from [Kaggle](https://www.kaggle.com)

## Results & Final Outcome
The project successfully highlights the top sociological and structural factors impacting student success. By comparing multiple regression algorithms, the final optimized model yields robust and highly reliable score estimations, uncovering deep, actionable insights for academic institutions.
