# Car Price Prediction — Machine Learning Project

## 📘 Objective
The objective of this project is to build and evaluate a **machine learning model** that can accurately predict the **price of a car** based on various features such as brand reputation, horsepower, mileage, engine capacity, and other performance or design factors.  
This project aims to explore the relationship between car characteristics and their market price using data-driven insights.

---

## 🧩 Steps Performed

### 1. *Data Loading*
- Imported the **Car Price dataset** (downloaded from the provided source or CSV file).  
- Loaded the dataset into a pandas DataFrame for analysis.  
- Displayed dataset information, column types, and checked for missing values.

### 2. *Exploratory Data Analysis (EDA)*
- Examined key numerical and categorical features influencing car price.  
- Visualized feature correlations using *heatmaps* and *pair plots*.  
- Identified outliers and patterns among important variables such as *horsepower*, *mileage*, *engine size*, and *brand*.  

### 3. *Data Preprocessing*
- Handled missing values and outliers appropriately.  
- Encoded categorical variables (like *brand*, *fuel type*, *transmission*) using *LabelEncoder* or *OneHotEncoder*.  
- Scaled numerical features using *StandardScaler* to normalize the data.  
- Split the dataset into **training and testing sets** for model validation.

### 4. *Model Training*
- Implemented multiple regression algorithms to predict car prices:
  - *Linear Regression*  
  - *Random Forest Regressor*  
  - *Gradient Boosting Regressor*  
- Used a *Pipeline* to streamline preprocessing and model training.

### 5. *Model Evaluation*
- Evaluated models using metrics such as:
  - *R² Score*  
  - *Mean Absolute Error (MAE)*  
  - *Root Mean Squared Error (RMSE)*  
- Compared model performances to determine the most accurate and reliable regressor for this dataset.

---

## ⚙ Tools & Libraries Used
| Category | Tools/Libraries |
|-----------|----------------|
| Data Handling | pandas, numpy |
| Visualization | matplotlib, seaborn |
| Machine Learning | scikit-learn (LinearRegression, RandomForestRegressor, GradientBoostingRegressor, Pipeline) |
| Evaluation | r2_score, mean_absolute_error, mean_squared_error |

---

## 🏁 Outcome
- Developed a **regression-based machine learning model** capable of accurately predicting car prices based on key attributes.  
- Determined that models like *Random Forest* and *Gradient Boosting* deliver better accuracy due to their ability to capture complex relationships between features.  
- Gained valuable insights into the factors that most influence car pricing — such as *engine power, mileage, brand reputation,* and *car features*.  
- This project demonstrates the end-to-end ML workflow — from data cleaning and visualization to feature engineering and model evaluation.

---

