# 📊 HR Data Analytics – YuvaIntern Internship

## 🚀 Project Overview

This project focuses on collecting, cleaning, validating, and analysing employee workforce data as part of the **YuvaIntern HR Data Analytics Internship**.

The objective is to improve HR data quality and use statistical techniques to identify meaningful insights from employee data.

---

## 📁 Dataset Overview

- 👥 **Employee Records:** 2,000
- 📊 **Analysis Columns:** 15
- 🏢 **Domain:** Human Resources
- 🛠️ **Tool Used:** Microsoft Excel

### 📌 Key Dataset Fields
- Employee ID
- Age and Gender
- Department and Job Role
- Education
- Joining Date
- Monthly Salary
- Performance Rating
- Job Satisfaction
- Work Experience
- Overtime
- Attrition
- Monthly Absences
- Annual Training Hours

---

# 📅 Week 1 – HR Data Collection & Preparation

## 🧹 Data Cleaning Activities

- Checked the dataset for missing values.
- Standardized inconsistent text values in Gender, Department, Overtime, and Attrition.
- Used Excel functions such as `TRIM()`, `UPPER()`, `LOWER()`, and `PROPER()`.
- Checked duplicate Employee IDs and duplicate records.
- Validated data categories and consistency.
- Documented data cleaning activities and methods.

## 📈 Data Quality Results

| Quality Check | Result |
|---|---:|
| Employee Records | 2,000 |
| Analysis Columns | 15 |
| Missing Joining Dates | 10 |
| Missing Job Satisfaction Values | 16 |
| Duplicate Employee IDs | 0 |
| Duplicate Full Records | 0 |

💡 Missing values were retained rather than filled with assumptions.

## 📦 Week 1 Deliverables

1. Cleaned HR Employee Workforce Dataset (`.xlsx`)
2. Week 1 Data Preparation Report (`.docx`)
3. Excel Cleaning Documentation

**✅ Status: Completed**

---

# 📅 Week 2 – HR Data Statistical Analysis

## 🎯 Objective

To analyse employee salary data using statistical techniques and identify whether salary differences across gender and departments are statistically significant.

## 🛠️ Tools & Techniques

- Microsoft Excel
- Excel Data Analysis ToolPak
- Independent Samples T-Test
- One-Way ANOVA
- Tukey HSD Post-Hoc Test

## 🧪 1. Independent Samples T-Test

**Purpose:** To compare the average salaries of male and female employees.

| Metric | Result |
|---|---:|
| Male Employees | 1,039 |
| Female Employees | 917 |
| Male Average Salary | 44,583.81 |
| Female Average Salary | 42,982.33 |
| P-Value | 0.296776427 |
| Significance Level | 0.05 |

**📌 Finding:** The p-value is greater than 0.05. Therefore, the result is not statistically significant. There is insufficient evidence of a difference in average salaries between male and female employees.

## 📊 2. One-Way ANOVA

**Purpose:** To compare average salaries across six departments.

| Metric | Result |
|---|---:|
| Departments Analysed | 6 |
| Employees Analysed | 1,772 |
| F-Statistic | 22.19121203 |
| P-Value | 1.25389E-21 |
| F-Critical | 2.219164598 |
| Significance Level | 0.05 |

**📌 Finding:** The p-value is less than 0.05. Therefore, the null hypothesis is rejected. There is a statistically significant salary difference among at least two departments.

*Note: 1,772 employees were included in the ANOVA after excluding records with unknown or blank department values.*

## 🔍 3. Tukey HSD Post-Hoc Test

**Purpose:** To identify which department pairs have statistically significant salary differences.

| Metric | Result |
|---|---:|
| Total Comparisons | 15 |
| Significant Comparisons | 8 |
| Not Significant Comparisons | 7 |
| Significance Level | 0.05 |

**📌 Finding:** Out of 15 department comparisons, 8 showed statistically significant differences and 7 did not.

## 💡 Key Learning Outcomes

- Understood statistical hypothesis testing.
- Compared salaries across gender groups.
- Analysed salary variations across departments.
- Applied ANOVA and Tukey HSD techniques.
- Interpreted p-values and statistical significance.
- Developed data-driven HR insights.

## 📦 Week 2 Deliverables

1. HR Statistical Analysis Excel Workbook (`.xlsx`)
2. Week 2 Statistical Analysis Report (`.docx`)

**✅ Status: Completed**

---

## 🧰 Tools & Technologies

- 📗 Microsoft Excel
- 🧮 Excel Formulas
- 📊 Data Analysis ToolPak
- 🧹 Data Cleaning & Validation
- 📈 Statistical Analysis
- 🧪 Hypothesis Testing

---

# 📅 Week 3 – HR Data Visualization & Dashboard Reporting

Developed an interactive HR Analytics Dashboard using Microsoft Power BI to analyze employee demographics, workforce distribution, salary trends, and attrition patterns.

**Tools:** Power BI | Power Query | Excel

**Key Highlights:**
- Analyzed 2,000 employee records.
- Created interactive KPI cards and visualizations.
- Developed department-wise and attrition analysis.
- Implemented interactive slicers for dynamic reporting.

📂 **[View Week 3 HR Analytics Project](Week_3_HR_Data_Visualization_and_Reporting/)** 

---

# 📅 Week 4 – HR Metrics & Predictive Analytics

## 🚀 Project Overview

Developed a Machine Learning-based HR Analytics solution to analyze employee attrition patterns and predict employees who may be at risk of leaving the organization.

The project involved data preprocessing, exploratory data analysis, machine learning model development, evaluation, and hyperparameter tuning.

## 🎯 Objectives

- 📊 Analyze employee attrition patterns.
- 🧹 Prepare and preprocess HR data for machine learning.
- 🤖 Build classification models to predict employee attrition.
- ⚖️ Compare different machine learning algorithms.
- ⚙️ Optimize model performance using GridSearchCV.
- 📈 Evaluate models using classification metrics and visualizations.

## 🛠️ Tools & Technologies

- 🐍 Python
- ☁️ Google Colab
- 🐼 Pandas
- 🔢 NumPy
- 📊 Matplotlib
- 🎨 Seaborn
- 🤖 Scikit-learn
- 📗 Microsoft Excel

## 🧠 Machine Learning Models

1. Logistic Regression
2. Decision Tree Classifier
3. Tuned Decision Tree Classifier

## 📈 Model Performance Comparison

| Model | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Logistic Regression | 53.50% | 17.30% | 49.23% | 25.60% | 0.4890 |
| Decision Tree | 41.50% | 17.12% | 67.69% | 27.33% | 0.5132 |
| Tuned Decision Tree | 39.00% | 17.92% | 76.92% | 29.07% | 0.5484 |

## ⚙️ Hyperparameter Tuning

Used GridSearchCV with 5-fold cross-validation to identify the best Decision Tree parameters.

**Best Parameters:**
- Criterion: Gini
- Maximum Depth: 6
- Minimum Samples Leaf: 5
- Minimum Samples Split: 10

**Best Cross-Validation F1-Score:** 0.2966

## 💡 Key Findings

- Identified employee attrition patterns through exploratory data analysis.
- Developed and compared three classification models.
- Improved the Decision Tree model using hyperparameter tuning.
- Achieved a recall of 76.92% with the tuned Decision Tree.
- Observed a high number of false-positive predictions, indicating limitations in model reliability.

## 📊 Model Evaluation & Visualizations

- 🔲 Confusion Matrix
- 📈 ROC Curve Comparison
- ⭐ Feature Importance
- 📋 Classification Report
- ⚖️ Model Performance Comparison

## 📦 Week 4 Deliverables

1. Google Colab Machine Learning Notebook (`.ipynb`)
2. HR Metrics & Predictive Analytics Report (`.docx`)
3. Model Performance Comparison (`.csv`)
4. Confusion Matrix Visualization (`.png`)
5. ROC Curve Visualization (`.png`)
6. Feature Importance Visualization (`.png`)
7. Trained Machine Learning Model (`.pkl`)

**✅ Status: Completed**

---

## 🎓 Week 4 Learning Outcomes

- Understood machine learning classification workflows.
- Learned data preprocessing using Scikit-learn.
- Implemented Logistic Regression and Decision Tree models.
- Evaluated models using classification metrics.
- Applied hyperparameter tuning using GridSearchCV.
- Interpreted confusion matrices, ROC curves, and feature importance.
- Understood the importance of evaluating false positives and false negatives in HR prediction.


## 📌 Internship Progress

| Week | Task | Status |
|---|---|---|
| Week 1 | HR Data Collection & Preparation | ✅ Completed |
| Week 2 | HR Data Statistical Analysis | ✅ Completed |
| Week 3 | HR Data Visualization & Reporting | ✅ Completed |
| Week 4 | HR Metrics & Predictive Analytics | ✅ Completed |
---

## 🎓 Overall Learning

This internship project has provided practical experience in HR data preparation, data quality validation, statistical analysis, and interpretation of business insights using Microsoft Excel.

---

**✨ Created as part of the YuvaIntern HR Data Analytics Internship.**
