# HR Analytics – Predicting Employee Attrition

## Objective 
Use analytics and machine learning to understand the primary causes of employee resignation, explain model predictions with SHAP, and deliver actionable attrition prevention strategies alongside an interactive Power BI dashboard. 
    
---   

## 1. Data Understanding & Preparation  
- Imported and explored the HR dataset (**1,470 employee records across 35 variables**). 
- Verified there were no missing values.
- Removed non-informative columns: `EmployeeCount`, `EmployeeNumber`, `StandardHours`, `Over18`.
- Converted the target variable **Attrition** into binary format (`Yes = 1`, `No = 0`).

---

## 2. Exploratory Data Analysis (EDA)
- **Department-wise attrition**: Highest attrition counts in **Research & Development** and **Sales**; proportionally high rate in **Human Resources**.
- **Salary bands**: Higher attrition in the **Low** income band compared to Medium and High.
- **Promotions**: Employees with fewer or delayed promotions in recent years were more likely to leave.
- **Tenure**: Shorter-tenure and early-career employees had higher attrition.
- **Overtime**: Employees working overtime (`28.30%` of workforce) were substantially more prone to attrition.
- **Marital Status**: Single employees showed higher attrition than married or divorced employees.

---

## 3. Feature Engineering
- Created **IncomeBand** (`Low`, `Medium`, `High` via quantile binning `pd.qcut`).
- Derived a **Tenure** ratio (`YearsAtCompany / TotalWorkingYears`).
- Added a **PromotionGap** ratio (`YearsSinceLastPromotion / YearsAtCompany`).

---

## 4. Modeling & Accuracy Comparison
- Split dataset into stratified **training (1,176)** and **testing (294)** sets (`80/20`, `random_state=42`).
- Built preprocessing pipelines (`StandardScaler` for numeric features + `OneHotEncoder(drop="first")` for categorical features).
- Evaluated three classifiers on the test set (`247 Active`, `47 Resigned`):

| Model | Accuracy | ROC-AUC | Precision (Yes) | Recall (Yes) | F1-Score (Yes) | Confusion Matrix (`TN, FP, FN, TP`) |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| **Logistic Regression (Baseline)** | **88.10%** | **0.8122** | **0.7500** | 0.3830 | **0.5070** | `241, 6, 29, 18` |
| **Decision Tree (`max_depth=5`)** | 83.67% | 0.6591 | 0.4737 | 0.1915 | 0.2727 | `237, 10, 38, 9` |
| **Logistic Regression (`class_weight="balanced"`)** | 76.19% | 0.8106 | 0.3614 | **0.6383** | 0.4615 | `194, 53, 17, 30` |

---

## 5. SHAP Value Analysis (Model Explainability)
Applied `shap.LinearExplainer` (Logistic Regression) and `shap.TreeExplainer` (Decision Tree) to generate global beeswarm plots, mean `|SHAP|` feature rankings, and individual waterfall explanations for high-risk employees.

Top global attrition drivers by **Mean |SHAP|** (Logistic Regression):
1. `OverTime_Yes` (`0.751`)
2. `YearsSinceLastPromotion` (`0.574`)
3. `BusinessTravel_Travel_Frequently` (`0.507`)
4. `NumCompaniesWorked` (`0.465`)
5. `EnvironmentSatisfaction` (`0.442`)
6. `IncomeBand_Medium` (`0.392`)
7. `JobSatisfaction` (`0.355`)
8. `TotalWorkingYears` (`0.351`)
9. `JobInvolvement` (`0.335`)
10. `MaritalStatus_Single` (`0.331`)

---

## 6. Project Files & Deliverables

- **Notebook:** [`HR Analytics - Predict Employee Attrition.ipynb`](HR%20Analytics%20-%20Predict%20Employee%20Attrition.ipynb) (EDA, feature engineering, ML models, SHAP explainability, confusion matrices)
- **Power BI Dashboard:** [`Attrition analysis dashboard.pbix`](Attrition%20analysis%20dashboard.pbix) & [`HR_Attrition Dashboard.pdf`](HR_Attrition%20Dashboard.pdf)
- **Model Accuracy & Confusion Matrix Report:** [`Model_Accuracy_Report.pdf`](Model_Accuracy_Report.pdf)
- **Attrition Prevention Suggestions:** [`Attrition_Prevention_Suggestions.pdf`](Attrition_Prevention_Suggestions.pdf)
- **Internship Summary Report (2 Pages):** [`Project_Report.pdf`](Project_Report.pdf)
- **Datasets:**
  - Raw dataset: [`HR Employee Attrition.csv`](HR%20Employee%20Attrition.csv)
  - Scaled & encoded ML dataset: [`cleaned_hr_data.csv`](cleaned_hr_data.csv)
  - Cleaned business-readable dataset: [`hr_data_cleaned_original.csv`](hr_data_cleaned_original.csv) / [`hr_data_cleaned_original.xlsx`](hr_data_cleaned_original.xlsx)
- **Dependencies:** [`requirements.txt`](requirements.txt)
