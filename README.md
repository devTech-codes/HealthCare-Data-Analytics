# 🏥 Healthcare Analytics: Patient, Cost & Insurance Analysis


## 📌 Project Overview

This project analyzes healthcare admissions data from a hospital network to uncover insights into patient demographics, medical conditions, treatment costs over time, insurance coverage, and emergency admissions.

Using Python, Pandas, NumPy, and Matplotlib for data cleaning and exploratory analysis, and Power BI for an interactive dashboard, the project transforms raw patient records into meaningful insights that can support data-driven decision-making in hospital planning and resource management.



## 🎯 Project Objectives

- Clean and prepare the raw healthcare data so it is reliable for analysis.
- Explore the dataset to understand patients, conditions, costs and insurance coverage.
- Formulate and answer meaningful business questions using data.
- Build an interactive Power BI dashboard that summarises the key insights.
- Practise documenting a project clearly and professionally.


## 🛠️ Tools & Technologies

- **Python**: Data analysis and programming
- **Pandas**: Data cleaning, transformation, and aggregation
- **NumPy**: Numerical operations supporting the analysis
- **Matplotlib**: Data visualization (bar chart, histogram, line chart, scatter plot, and pie chart)
- **Power BI**: Interactive dashboard with KPI cards, slicers, DAX measures, and charts for each business question
- **Google Colab**: Notebook development and execution
- **Kaggle**: Source of the public dataset
- **GitHub**: Project documentation and version control


## 📂 Dataset Description and Kaggle Source

- **Source:** Kaggle: *Healthcare Dataset*  
 https://www.kaggle.com/datasets/prasad22/healthcare-dataset
- **Raw size:** 55,500 rows × 15 columns
- **Cleaned size:** 54,966 rows × 16 columns (one calculated column added)
- **Time period covered:** 8 May 2019 – 7 May 2024

| Column | Description |
|---|---|
| Name | Patient name |
| Age | Patient age (13–89 years) |
| Gender | Patient gender |
| Blood Type | Patient blood group |
| Medical Condition | Arthritis, Diabetes, Hypertension, Obesity, Cancer, Asthma |
| Date of Admission | Date the patient was admitted |
| Doctor | Doctor responsible for the patient |
| Hospital | Hospital name |
| Insurance Provider | Cigna, Medicare, UnitedHealthcare, Blue Cross, Aetna |
| Billing Amount | Treatment cost billed |
| Room Number | Room allotted |
| Admission Type | Emergency, Urgent or Elective |
| Discharge Date | Date the patient was discharged |
| Medication | Medication prescribed |
| Test Results | Normal, Abnormal or Inconclusive |
| Length of Stay | Discharge date minus admission date, in days |



## ❓ Business Questions

These are the questions that our analysis answers

| # | Business Question |
|---|---|
| 1 | Which medical condition affects the most patients across the network? |
| 2 | How is patient age distributed across the network? |
| 3 | How has average treatment cost changed over time? |
| 4 | Is there a relationship between patient age and treatment cost? |
| 5 | Which insurance provider covers the most patients? |

**Additional ad-hoc questions**

| # | Scenario | Question |
|---|---|---|
| A1 | Emergency staffing | How many emergency admissions occurred in each month of the year? |
| A2 | Finance review | How many patients have unusually high billing amounts (top 10%)? |
| A3 | Clinical review | How many emergency patients have abnormal test results? |

---

## 🧹 Data Cleaning and Preparation

All cleaning was done in Python (Pandas). Steps performed:

1. **Data inspection:** checked shape, columns, data types, missing values, duplicates and summary statistics.
2. **Removed duplicates:** the raw data had **534 duplicate rows**, which were dropped (55,500 → 54,966 rows).
3. **Standardised patient names:** removed extra spaces and applied proper case (e.g. `LesLie TErRy` → `Leslie Terry`).
4. **Fixed negative billing amounts:** the raw data had **108 negative billing values**, which are not valid costs. I replaced them with the mean billing amount.
5. **Converted data types:** converted the date columns to proper datetime format.
6. **Feature engineering:** created a **Length of Stay** column (in days) from admission and discharge dates.
7. **Final check:** confirmed no missing values and no duplicates remain.
8. **Exported** the cleaned data to `data/cleaned/healthcare_dataset_cleaned.csv`.

---

## 🔍 Exploratory Data Analysis

The EDA was done in the Python notebook with Matplotlib charts:

| Question | Technique / Chart |
|---|---|
| Patients by medical condition | Value counts → bar chart |
| Age distribution | Histogram (20 bins) + average age |
| Treatment cost over time | Monthly average billing → line chart |
| Age vs. treatment cost | Scatter plot (random sample of 1,000 patients) + senior (60+) average cost |
| Insurance provider coverage | Value counts → pie chart |
| Emergency admissions per month | Filter + group by month |
| High-cost patients | 90th percentile threshold |
| Emergency + abnormal results | Combined filter |

---

## 💡 Key Findings and Insights

All figures below come from the cleaned dataset.

**1. Medical conditions are almost evenly spread**
- Arthritis has the most patients (**9,218**), followed closely by Diabetes (9,216) and Hypertension (9,151).
- The gap between the highest and lowest condition (Asthma, 9,095) is only about 120 patients, so no single condition dominates.

**2. Patients are spread across all adult ages**
- Average age is **51.5 years** (range 13–89, median 52).
- The histogram is fairly flat between roughly ages 18 and 85, with very few patients outside that range.

**3. Average treatment cost is stable over time**
- Overall average billing amount is about **₹/$25,595** *(update the currency symbol to match your preference; the dataset does not state a currency)*.
- Monthly averages move within a narrow band of roughly **24,476 to 26,802**, with no clear long-term upward or downward trend. Yearly averages range from about 25,439 to 25,757.

**4. No relationship between age and treatment cost**
- The correlation between age and billing amount is almost zero (**−0.003**).
- Patients aged 60+ average about **25,564**, compared with **25,614** for those under 60, which is essentially the same.

**5. Insurance coverage is split almost equally**
- Cigna covers the most patients (**11,139, about 20.3%**), but all five providers sit between **19.7% and 20.3%**.

**Ad-hoc results**
- **Emergency admissions** are steady through the year, ranging from **1,452 (February) to 1,573 (July)** per month.
- **5,497 patients** have billing amounts above the 90th percentile.
- **6,038 emergency patients** have abnormal test results.

> **Overall insight:** In this dataset, patients, conditions, insurers and costs are very evenly distributed, with no strong patterns. This is a useful finding in itself, and it is typical of a clean, balanced public dataset. Real-world data would likely show more variation.

---

## ✅ Business Recommendations

These recommendations are based on the results above:

- **Plan resources for all conditions equally.** Since patient counts are nearly equal across the six conditions, no single condition justifies a major shift in resources.
- **Keep emergency staffing steady year-round.** Monthly emergency admissions vary only slightly, so seasonal staffing changes do not appear necessary.
- **Do not price or budget by age alone.** Age shows no relationship with cost, so other factors (condition, admission type, length of stay) should be explored to explain cost differences.
- **Review high-cost cases individually.** The 5,497 patients in the top 10% of billing can be reviewed by the finance team to understand what drives their costs.
- **Prioritise abnormal emergency cases for review.** The 6,038 emergency patients with abnormal test results can be flagged for clinical follow-up.
- **Keep a balanced insurance relationship portfolio.** No provider dominates, so the network is not dependent on any single insurer.

---

## 📊 Dashboard Preview

The Power BI dashboard includes KPI cards (Total Patients, Average Age, Average Treatment Cost, Total Insurance Providers), slicers for **Insurance Provider, Gender and Medical Condition**, and visuals for business question.

**Final Dashboard**

![Dashboard Page 1](https://github.com/devTech-codes/HealthCare-Data-Analytics/blob/main/screenshots/Healthcare%20Analysis%20Dashboard_3.png)


📁 Power BI file:[`powerbi/healthcare_dashboard.pbix`](https://github.com/devTech-codes/HealthCare-Data-Analytics/blob/main/powerbi/healthcare_dashboard.pbix)



## 📁 Project Folder Structure

```
HealthCare-Analytics/
│
├── data/
│   ├── raw/
│   │   └── healthcare_dataset.csv           
│   └── cleaned/
│       └── healthcare_dataset_cleaned.csv    
│
├── python/
│   ├── Hospital_data_analysis.ipynb         
│   └── hospital_data_analysis.py            
│
├── powerbi/
│   └── healthcare_dashboard.pbix           
│
├── screenshots/
│   ├── Healthcare Analysis Dashboard_1.png
│   ├── Healthcare Analysis Dashboard_2.png
│   └── Healthcare Analysis Dashboard_3.png
│
└── README.md
```

---

## ▶️ How to Run the Project

### Python analysis

1. **Clone the repository**
   ```bash
   git clone https://github.com/devTech-codes/HealthCare-Data-Analytics.git
   cd <HealthCare-Data-Analytics>
   ```
2. **Install the required libraries**
   ```bash
   pip install pandas numpy matplotlib jupyter
   ```
3. **Open the notebook**
   ```bash
   jupyter notebook python/Hospital_data_analysis.ipynb
   ```
4. **Update the file path.** The notebook was written in Google Colab and reads the data from Google Drive. Change the loading line to the local file:
   ```python
   df = pd.read_csv('../data/raw/healthcare_dataset.csv')
   ```
   *(Also remove the `drive.mount(...)` lines if you are not using Colab.)*
5. Run all cells from top to bottom.

### Power BI dashboard

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows).
2. Open `powerbi/healthcare_dashboard.pbix`.
3. If Power BI shows a data source error, go to **Transform data → Data source settings** and point it to `data/cleaned/healthcare_dataset_cleaned.csv`.

---

## 🏁 Conclusion

In this project I have used Kaggle healthcare dataset through the full analytics process: cleaning, exploring the data in Python, and building a Power BI dashboard. 

The main finding is that this dataset is very balanced: conditions, insurance providers, ages and costs are all spread evenly, and age has no relationship with cost. The most actionable outputs are the flagged groups for review: **5,497 high-cost patients** and **6,038 abnormal emergency cases**.

**Skills demonstrated:** data cleaning, feature engineering, exploratory data analysis, data visualisation, dashboard design (KPI cards, slicers, DAX measures), and translating data into business insights.



## 🙋 About Me

**[Your Name]**: Fresher Data Analyst  
📧 [ektaade407@gmail.com](mailto:ektaade407@gmail.com) | 💼 [LinkedIn](https://www.linkedin.com/in/ektaade27/) | 🐙 [GitHub](https://github.com/devTech-codes/)

⭐ If you found this project useful, feel free to star the repository!
