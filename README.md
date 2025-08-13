# HR Attrition Analysis – MIS 311

## 📌 Introduction
This project analyzes Human Resources employee data to identify the key factors influencing employee attrition and propose strategies to improve retention.  
The dataset contains **1,465 cleaned records** (from the original 1,484), with 38 variables covering demographics, job information, income, and satisfaction ratings.

---


## 🛠 Technologies
- Python (Pandas, NumPy, Matplotlib, Seaborn)
- Excel / CSV for initial data handling
- Jupyter Notebook / Google Colab

---

## 📊 Analysis Summary

### 1. Data Cleaning
- Removed rows with ≤2 missing values
- Filled `YearsWithCurrManager` missing values with median = 3 years
- Removed 10 duplicate rows
- Kept outliers for realistic analysis
- Converted `Attrition` from Yes/No to 1/0  
- Created `IncomeLevel` categories using World Bank classification

### 2. Key Descriptive Insights
- **Attrition rate**: 16%
- **Years at company**: Avg = 7.03 years; median = 5 years
- **Monthly income**: Avg = $6,520; median = $4,941; mode = $2,342
- **Age distribution**: Centered in mid-30s

### 3. Correlation with Attrition
- Age: -0.16
- Monthly Income: -0.159
- Years at Company: -0.13

### 4. Regression Results

Attrition = 0.3731 − 0.00000595 × MonthlyIncome − 0.00398 × Age − 0.00387 × YearsAtCompany

- All predictors statistically significant (p < 0.05)
- R² = 0.0362 → Many other factors influence attrition

---

## 📈 Visualizations

### Attrition Rate by Age Group
![Attrition by Age Group](attrition_by_age.png)

### Attrition Rate by Income Level
![Attrition by Income Level](attrition_by_income.png)

### Correlation of Factors with Attrition
![Correlation Factors](correlation_factors.png)

### Regression Coefficients
![Regression Coefficients](regression_coefficients.png)

---

## 💡 Key Insights
1. **Young & new employees (26–35 years, <5 years tenure)** have the highest attrition risk  
   → Implement mentorship, onboarding programs, career progression paths
2. **Middle-income employees (low-middle & upper-middle)** account for ~90% of attrition  
   → Review pay structure, introduce competitive salaries and performance incentives
3. **High-income employees** have much lower attrition  
   → Maintain competitive packages to retain them

---

## 🚀 How to Run
  1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/<your-repo>.git
   cd <your-repo>

	2.	Install dependencies:

  pip install pandas numpy matplotlib seaborn


	3.	Run the analysis:

  python hr_data_analysis.py



⸻

📜 License

This project is for academic purposes.

