# week2-Assignment
# Titanic Dataset – Data Wrangling & Cleaning (Week 2)

## 📌 Overview
This repository contains the Week 2 assignment for Data Wrangling & Cleaning.  
The objective is to clean and preprocess the Titanic dataset by handling missing values, encoding categorical variables, normalizing numerical features, and analyzing feature relationships using a correlation heatmap.

---

## 📂 Dataset Description
The Titanic dataset was obtained from Kaggle and includes passenger information such as:
- Demographic details (Age, Sex)
- Travel information (Pclass, Fare, Embarked, Cabin)
- Family relationships (SibSp, Parch)
- Survival outcome (Survived)

---

## 🛠️ Tools & Libraries Used
The following Python libraries were used for data cleaning, transformation, and visualization:

- **pandas** – data loading, manipulation, and cleaning  
- **numpy (np)** – numerical operations and data handling  
- **matplotlib.pyplot** – basic plotting and figure handling  
- **seaborn (sns)** – advanced data visualization and heatmaps  

These libraries help ensure efficient preprocessing and clear visual analysis.

---

## 🧹 Data Cleaning & Transformation Steps

### 1. Handling Missing Values
- **Age**: Missing values were replaced using the median age to reduce the impact of outliers.
- **Cabin**: Due to a large number of missing values, the Cabin column was converted into a binary feature indicating the presence or absence of cabin information.

### 2. Encoding Categorical Variables
- **Sex**: Label encoded into numeric form (male = 0, female = 1).
- **Embarked**: Missing values were filled using the mode, followed by one-hot encoding to convert categories into numerical features.

### 3. Feature Scaling
- **Fare**: Normalized using Min-Max scaling to ensure consistent feature range and improved comparability.

---

## 📊 Correlation Heatmap
A correlation heatmap was created using only numerical features to visualize relationships between variables.  
Key observations include:
- A strong correlation between **Sex and Survived**, indicating higher survival rates among females.
- A moderate positive correlation between **Fare and Survived**, suggesting socio-economic influence.
- Weak correlation between **Age and Survived**, showing age alone is not a strong predictor.

The heatmap aids in feature understanding and supports future model selection.

---

## ✅ Data Quality Improvement Report
The original dataset contained missing values, inconsistent data formats, and categorical features unsuitable for direct analysis.  
After cleaning:
- All critical missing values were handled
- Categorical features were converted into numerical form
- Numerical features were normalized for consistency

These improvements enhanced data usability, interpretability, and made the dataset suitable for statistical analysis and machine learning applications.

---

## 📁 Repository Contents
- `Titanic_Data_Wrangling.ipynb` – Jupyter notebook containing data cleaning, transformation steps, and visualizations
- `titanic_cleaned.csv` – Final cleaned dataset ready for analysis
- `README.md` – Project description and data-quality report

---

## 🎯 Conclusion
This project demonstrates essential data wrangling techniques including missing value treatment, encoding, normalization, and exploratory data analysis. The cleaned dataset is reliable, well-structured, and ready for further predictive modeling.
