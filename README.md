# Business Case

Heart disease is a major health problem in the world. Many people die from it every year, and in many cases, it is not detected early. If we can predict the chances of heart disease early, we can help save lives and give proper treatment on time.

In this project, we are trying to build a machine learning model that can predict whether a person has heart disease or not, based on their health data like age, blood pressure, cholesterol, chest pain type, etc.

## Objective:
The main goal is to analyze patient health data and train a model that can tell us if a person is likely to have heart disease or not.

## Problem Statement:
We have a dataset that contains health-related information of patients along with a label showing whether they had heart disease or not. We want to use this data to build a model that can predict heart disease for new patients.

## Goals:
- Understand and clean the data
- Do some analysis (EDA) to find patterns in the data
- Prepare the data (encoding, scaling, etc.)
- Train different models like Logistic Regression, Decision Tree, Random Forest, etc.
- Check which model works best using accuracy, confusion matrix, and ROC curve
- Find out which features (columns) are most important in prediction
- Create a useful system that can help doctors or health workers in early diagnosis

## Real-Life Use:
If this model works well, it can be used in hospitals, health camps, or even mobile health apps. It can help doctors take better decisions and save time. Also, it can help in areas where there are fewer doctors or less medical equipment.


## Domain Analysis: Healthcare – Heart Disease Prediction

This project is related to the healthcare domain, specifically cardiology (heart-related diseases). Heart disease is a serious health issue and detecting it early is very important. Doctors usually look at different factors to decide if a person is at risk.

In our dataset, we have many medical features (columns) that are related to a patient’s health. These features help us understand the condition of the heart and other body functions. By using this data, we can train a model to predict heart disease.

### Important Features in the Dataset:

| Feature Name                          | What it Means |
|--------------------------------------|---------------|
| `age`                                 | Age of the patient |
| `sex`                                 | Gender of the patient (1 = male, 0 = female) |
| `chest_pain_type`                     | Type of chest pain the person has |
| `resting_blood_pressure`              | Blood pressure when the person is at rest |
| `serum_cholesterol_mg_per_dl`         | Cholesterol level in the blood |
| `fasting_blood_sugar_gt_120_mg_per_dl`| Is fasting blood sugar > 120 mg/dl? (1 = yes, 0 = no) |
| `resting_ekg_results`                 | ECG results (heart activity) |
| `max_heart_rate_achieved`             | Maximum heart rate during exercise |
| `exercise_induced_angina`             | Chest pain caused by exercise (1 = yes, 0 = no) |
| `oldpeak_eq_st_depression`           | ST depression value (from ECG) |
| `slope_of_peak_exercise_st_segment`  | Slope of the ST segment during peak exercise |
| `num_major_vessels`                  | Number of major blood vessels seen in imaging |
| `thal`                               | Thalassemia result (normal/fixed defect/reversible defect) |

These features are either numbers or categories and are very important in checking how the heart is functioning.

### Why this Domain Matters:

- Heart disease is one of the top causes of death.
- Early prediction can help save lives.
- With the help of machine learning, we can find hidden patterns and assist doctors in decision-making.
- In areas where medical facilities are limited, such models can give basic support to healthcare workers.

  ##  Final Model Performance Conclusion

We evaluated multiple machine learning models and applied hyperparameter tuning to improve their performance:

- **Logistic Regression** achieved the highest **testing accuracy of 92%**, outperforming all other models.
- **Random Forest**, after tuning, reached **89% accuracy**, showing strong performance with good generalization.
- **Decision Tree** and **Gradient Boosting** both improved to **81% test accuracy** after tuning.
- **SVM** consistently underperformed with only **56% accuracy**, even after tuning.

###  Why Logistic Regression is the Best:
- It achieved the **highest test accuracy (92%)**, which means it generalizes well on unseen data.
- It has **low variance** (small gap between training and testing accuracy), indicating a balanced and robust model.
- Logistic Regression is also **simple, fast, and easy to interpret**, making it suitable for deployment and real-time use.

###  Recommended Final Model: **Logistic Regression**
