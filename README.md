# Employee Attrition Prediction

## 📌 Project Overview

Employee attrition is one of the biggest challenges organizations face today. Losing experienced employees leads to increased recruitment costs, training expenses, and reduced productivity. This project aims to predict whether an employee is likely to leave the company based on various workplace and employee-related factors.

Using the IBM HR Analytics dataset, this project performs data preprocessing, exploratory data analysis (EDA), machine learning model training, model evaluation, and business insight generation to help HR teams identify employees at higher risk of attrition.

---

## 🎯 Objectives

- Analyze employee attrition patterns.
- Identify the factors that contribute most to employee turnover.
- Build machine learning models to predict employee attrition.
- Compare different classification models.
- Generate actionable HR recommendations based on the findings.

---

## 📂 Dataset

**Dataset:** IBM HR Analytics Employee Attrition & Performance

- Total Records: **1470**
- Features: **35**
- Target Variable: **Attrition (Yes/No)**

The dataset contains employee information such as:

- Age
- Department
- Job Role
- Monthly Income
- Overtime
- Job Satisfaction
- Work-Life Balance
- Years at Company
- Total Working Years
- Performance Rating
- Education
- Marital Status
- and several other HR-related attributes.

---

## 🛠 Technologies Used

- Python 3
- Jupyter Notebook / VS Code
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## 📊 Project Workflow

### 1. Data Loading & Exploration

- Loaded the IBM HR dataset
- Explored dataset structure
- Identified target variable
- Calculated attrition rate
- Examined numerical and categorical features

---

### 2. Data Preprocessing

- Checked for missing values
- Removed unnecessary columns
- Converted target variable into binary format
- Applied One-Hot Encoding to categorical features
- Standardized numerical features using StandardScaler
- Split data into training and testing sets (80:20)

---

### 3. Exploratory Data Analysis

The following analyses were performed:

- Attrition Rate by Department
- Attrition Rate by Job Role
- Monthly Income vs Attrition
- Work-Life Balance vs Attrition
- Years at Company vs Attrition

---

### 4. Machine Learning Models

The following classification models were implemented:

- Logistic Regression
- Random Forest Classifier
- Gradient Boosting Classifier

---

### 5. Model Evaluation

Models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC Score
- Confusion Matrix

The best-performing model was selected based on its overall predictive performance.

---

### 6. Feature Importance

The project identifies the most influential factors affecting employee attrition.

Some important features include:

- Monthly Income
- Age
- OverTime
- Total Working Years
- Daily Rate
- Number of Companies Worked
- Stock Option Level
- Years with Current Manager
- Distance From Home
- Hourly Rate

---

## 📈 Visualizations

The project includes the following visualizations:

- Attrition Rate by Department
- Attrition Rate by Job Role
- Monthly Income Box Plot
- Work-Life Balance Analysis
- Years at Company Analysis
- Confusion Matrix
- Feature Importance Chart
- ROC Curve Comparison

---

## 💼 Business Insights

The analysis revealed that:

- Employees with lower monthly income were more likely to leave.
- Frequent overtime significantly increased attrition risk.
- Younger employees and employees with fewer years of experience had higher turnover.
- The Sales department recorded the highest attrition.
- Sales Representatives showed the highest employee turnover among all job roles.

---

## ✅ Recommendations

Based on the analysis:

- Focus retention efforts on the Sales department.
- Reduce excessive overtime to improve work-life balance.
- Provide career growth opportunities for younger employees.
- Review compensation for lower-paid employees.
- Conduct regular employee engagement and retention discussions.

---

## 📁 Project Structure

```
EmployeeAttrition_Karthii/
│
├── analysis.ipynb
├── HR_Attrition.csv
├── README.md
├── summary.docx
│
└── charts/
    ├── department_attrition.png
    ├── jobrole_attrition.png
    ├── income_boxplot.png
    ├── worklife_balance.png
    ├── years_company.png
    ├── confusion_matrix.png
    ├── feature_importance.png
    └── roc_curve.png
```


## 👨‍💻 Author

**Mommineedi Navyasree durga**

B.Tech – Computer Science Engineering

---
