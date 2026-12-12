# 🌱 Carbon Footprint Prediction Using Machine Learning

## 📌 Project Overview
This project focuses on predicting individual carbon emissions based on household lifestyle patterns and daily consumption behaviours.

The analysis considers transportation habits, energy usage, dietary preferences, vehicle usage, waste generation, and other lifestyle factors to understand their influence on carbon emissions.

## 🎯 Project Objectives
- Predict individual carbon emissions using Machine Learning.
- Analyze lifestyle factors contributing to carbon emissions.
- Explore relationships between transportation, energy consumption, diet, and emissions.
- Compare multiple regression algorithms.
- Optimize model performance using hyperparameter tuning.
- Generate insights and recommendations for sustainable living.

## 📊 Dataset Information
- Total Records: 10,000
- Original Columns: 20
- Features after preprocessing and feature engineering: 31
- Target Variable: CarbonEmission
- Problem Type: Supervised Machine Learning – Regression
- Training Records: 8,000
- Testing Records: 2,000

## 🛠️ Tools & Technologies
- Python
- Google Colab
- Pandas & NumPy
- Matplotlib & Seaborn
- Scikit-learn
- Joblib

## 🔍 Project Workflow

1. **Data Loading:** Imported and explored the household lifestyle and carbon emission dataset.
2. **Data Cleaning:** Handled missing values, duplicate records, and inconsistent data.
3. **Exploratory Data Analysis:** Examined carbon emission patterns across transportation, heating sources, diet, and other lifestyle factors.
4. **Feature Engineering:** Expanded categorical and multi-value features for model development.
5. **Data Preprocessing:** Applied numerical scaling, categorical encoding, and train-test splitting.
6. **Model Building:** Developed and compared multiple regression algorithms.
7. **Hyperparameter Tuning:** Used RandomizedSearchCV to optimize the Gradient Boosting model.
8. **Model Evaluation:** Evaluated models using MAE, MSE, RMSE, R², Adjusted R², and MAPE.
9. **Feature Importance:** Identified the major factors influencing model predictions.

## 🤖 Machine Learning Models
- Linear Regression
- Ridge Regression
- Lasso Regression
- Decision Tree Regressor
- Random Forest Regressor
- Bagging Regressor
- Gradient Boosting Regressor
- Tuned Gradient Boosting Regressor

## 📈 Model Performance

The Tuned Gradient Boosting Regressor achieved the best performance.

| Evaluation Metric | Result |
|---|---:|
| MAE | 86.75 |
| RMSE | 116.26 |
| R² Score | 98.70% |
| Adjusted R² | 98.66% |
| MAPE | 4.04% |

## 🔑 Key Findings

- Vehicle Monthly Distance was the most influential feature, contributing 36.19% of the model's feature importance.
- Air Travel Score contributed 18.69%.
- Vehicle Type (electric) contributed 11.52%.
- Waste Volume Index contributed 5.04%.
- Transportation and air travel patterns were important factors in predicting carbon emissions.

## 💡 Business Insights

- Encourage reduced unnecessary vehicle usage.
- Promote shared and sustainable transportation.
- Reduce frequent air travel where possible.
- Encourage waste reduction, reuse, and recycling.
- Promote responsible consumption habits.
- Support energy-conscious household practices.

## 📂 Project Files

- `Carbon_Footprint_Prediction.ipynb` – Complete notebook containing data preprocessing, EDA, model development, evaluation, and insights.
- `best_carbon_emission_model.pkl` – Saved tuned Gradient Boosting model.
- `carbon_emission_preprocessor.pkl` – Saved preprocessing pipeline.

## 🏁 Conclusion

This project demonstrates how Machine Learning can be applied to predict individual carbon emissions using lifestyle and household consumption patterns.

The tuned Gradient Boosting model achieved an R² score of 98.70%, demonstrating strong predictive performance on the test dataset.

The project also identifies important emission-related factors and provides insights that can support more sustainable lifestyle decisions.

---

**Developed by Kushal Abhinith**
