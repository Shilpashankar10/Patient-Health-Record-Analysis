# 🏥 Patient Health Record Analysis

## 📌 Project Overview

The **Patient Health Record Analysis** project focuses on cleaning, preprocessing, analyzing, and visualizing healthcare data to extract meaningful insights from patient health records.

The project uses an uncleaned healthcare dataset and applies Python-based data cleaning techniques and Exploratory Data Analysis (EDA) to improve data quality, identify patterns, and understand patient health conditions.

## 🎯 Project Objectives

- Clean and preprocess raw healthcare data.
- Identify and handle missing and duplicate values.
- Detect and handle outliers.
- Correct inconsistent values and data types.
- Standardize categorical data.
- Perform Exploratory Data Analysis (EDA).
- Analyze patient demographics and health indicators.
- Identify relationships between different health attributes.
- Create meaningful visualizations.
- Extract actionable insights from healthcare data.

## 📂 Dataset Description

The dataset contains patient health records with **17 columns**, covering patient demographics, medical information, lifestyle factors, and health conditions.

### Column Descriptions

| Column Name | Description |
|---|---|
| Patient_ID | Unique identification number assigned to each patient. |
| Name | Name of the patient. |
| Age | Age of the patient in years. |
| Gender | Gender of the patient. |
| City | City where the patient resides. |
| BMI | Body Mass Index, used to assess body weight relative to height. |
| Blood_Pressure | Patient's blood pressure readings. |
| Heart_Rate | Number of heartbeats per minute. |
| Cholesterol_Level | Cholesterol level recorded for the patient. |
| Diabetic | Indicates whether the patient has diabetes. |
| Smoker | Indicates whether the patient is a smoker. |
| Medications | Medications prescribed to the patient. |
| Last_Visit_Date | Date of the patient's most recent hospital or medical visit. |
| Follow_Up | Number of days recommended until the next follow-up. |
| Diagnosis_Code | Medical diagnosis code associated with the patient's condition. |
| Notes | Additional observations or comments recorded by healthcare professionals. |
| Has_Disease | Indicates whether the patient has a disease (binary target variable). |

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Data analysis and preprocessing |
| Pandas | Data cleaning and manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Jupyter Notebook | Development and analysis |
| Git & GitHub | Version control and project hosting |

## 🧹 Data Cleaning & Preprocessing

The following data cleaning techniques are applied:

- Checking and handling missing values.
- Identifying and removing duplicate records.
- Removing unwanted spaces and special characters.
- Correcting inconsistent categorical values.
- Converting columns into appropriate data types.
- Handling negative and unrealistic values.
- Detecting and handling outliers using statistical methods.
- Standardizing text formats.
- Cleaning and formatting date columns.
- Validating the cleaned dataset.

## 📂 Project Structure

```text
Patient-Health-Record-Analysis/
│
├── patienthealthcareanalysis.ipynb
├── Patient_Health_Records_Raw.csv
├── CleanedPatientHealthRecord.csv
└── README.md
```

## ⚙️ Installation & Setup

**1. Clone the repository**

```bash
git clone https://github.com/Shilpashankar10/Patient-Health-Record-Analysis.git
```

**2. Navigate to the project directory**

```bash
cd Patient-Health-Record-Analysis
```

**3. Install the required libraries**

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

**4. Launch Jupyter Notebook**

```bash
jupyter notebook
```

Open the project notebook to explore the analysis.

## 💡 Key Learnings

- Practical experience in handling uncleaned healthcare datasets.
- Data cleaning and preprocessing techniques using Pandas.
- Handling missing values and duplicates.
- Outlier detection and treatment.
- Statistical analysis using NumPy and Pandas.
- Exploratory Data Analysis.

## 🚀 Conclusion

This project demonstrates the importance of data cleaning, preprocessing, and Exploratory Data Analysis in transforming raw healthcare data into meaningful information.

By applying Python-based data analytics techniques, the project aims to improve data quality, identify patterns in patient health records, and derive meaningful insights from healthcare information.

## 👩‍💻 Author

**Shilpa Shankar**

Aspiring Data Analyst | Python | SQL | Excel | Power BI
](https://www.kaggle.com/datasets/mursaleen880/patient-health-record-raw-csv?resource=download&select=Patient_Health_Records_Raw.csv


# 🏥 Patient Health Record Analysis

## 📌 Project Overview

The **Patient Health Record Analysis** project focuses on cleaning, preprocessing, analyzing, and visualizing healthcare data to extract meaningful insights from patient health records.

The project uses an uncleaned healthcare dataset and applies Python-based data cleaning techniques and Exploratory Data Analysis (EDA) to improve data quality, identify patterns, and understand patient health conditions.

## 🎯 Project Objectives

- Clean and preprocess raw healthcare data.
- Identify and handle missing and duplicate values.
- Detect and handle outliers.
- Correct inconsistent values and data types.
- Standardize categorical data.
- Perform Exploratory Data Analysis (EDA).
- Analyze patient demographics and health indicators.
- Identify relationships between different health attributes.
- Create meaningful visualizations.
- Extract actionable insights from healthcare data.

## 📂 Dataset Description

The dataset contains patient health records with **17 columns**, covering patient demographics, medical information, lifestyle factors, and health conditions.

### Column Descriptions

| Column Name | Description |
|---|---|
| Patient_ID | Unique identification number assigned to each patient. |
| Name | Name of the patient. |
| Age | Age of the patient in years. |
| Gender | Gender of the patient. |
| City | City where the patient resides. |
| BMI | Body Mass Index, used to assess body weight relative to height. |
| Blood_Pressure | Patient's blood pressure readings. |
| Heart_Rate | Number of heartbeats per minute. |
| Cholesterol_Level | Cholesterol level recorded for the patient. |
| Diabetic | Indicates whether the patient has diabetes. |
| Smoker | Indicates whether the patient is a smoker. |
| Medications | Medications prescribed to the patient. |
| Last_Visit_Date | Date of the patient's most recent hospital or medical visit. |
| Follow_Up | Number of days recommended until the next follow-up. |
| Diagnosis_Code | Medical diagnosis code associated with the patient's condition. |
| Notes | Additional observations or comments recorded by healthcare professionals. |
| Has_Disease | Indicates whether the patient has a disease (binary target variable). |

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Data analysis and preprocessing |
| Pandas | Data cleaning and manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Jupyter Notebook | Development and analysis |
| Git & GitHub | Version control and project hosting |

## 🧹 Data Cleaning & Preprocessing

The following data cleaning techniques are applied:

- Checking and handling missing values.
- Identifying and removing duplicate records.
- Removing unwanted spaces and special characters.
- Correcting inconsistent categorical values.
- Converting columns into appropriate data types.
- Handling negative and unrealistic values.
- Detecting and handling outliers using statistical methods.
- Standardizing text formats.
- Cleaning and formatting date columns.
- Validating the cleaned dataset.

## 📊 Exploratory Data Analysis (EDA)

EDA is performed to understand the dataset and identify meaningful patterns.

Key analysis areas include:

- Patient age and gender distribution.
- City-wise patient distribution.
- BMI distribution and analysis.
- Blood pressure analysis.
- Heart rate distribution.
- Cholesterol level analysis.
- Diabetes and smoking status analysis.
- Medication analysis.
- Disease distribution among patients.
- Relationship between health indicators and disease status.

## 📈 Data Visualization

Various visualization techniques are used to understand and communicate the findings.

- Histograms
- Bar Charts
- Count Plots
- Box Plots
- Scatter Plots
- Violin Plots
- Pie Charts
- Correlation Heatmaps
- Distribution Plots

## 📂 Project Structure

```text
Patient-Health-Record-Analysis/
│
├── Dataset/
│   ├── Raw_Dataset.csv
│   └── Cleaned_Dataset.csv
│
├── Notebooks/
│   └── Patient_Health_Record_Analysis.ipynb
│
├── README.md
│
└── requirements.txt
```

## ⚙️ Installation & Setup

**1. Clone the repository**

```bash
git clone https://github.com/Shilpashankar10/Patient-Health-Record-Analysis.git```
```

**2. Navigate to the project directory**

```bash
cd Patient-Health-Record-Analysis
```

**3. Install the required libraries**

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

**4. Launch Jupyter Notebook**

```bash
jupyter notebook
```

Open the project notebook to explore the analysis.

## 💡 Key Learnings

- Practical experience in handling uncleaned healthcare datasets.
- Data cleaning and preprocessing techniques using Pandas.
- Handling missing values and duplicates.
- Outlier detection and treatment.
- Statistical analysis using NumPy and Pandas.
- Exploratory Data Analysis.
- Data visualization using Matplotlib and Seaborn.
- Extracting meaningful insights from healthcare data.

## 🚀 Conclusion

This project demonstrates the importance of data cleaning, preprocessing, and Exploratory Data Analysis in transforming raw healthcare data into meaningful information.

By applying Python-based data analytics techniques, the project aims to improve data quality, identify patterns in patient health records, and derive meaningful insights from healthcare information.

## 👩‍💻 Author

**Shilpa Shankar**

Aspiring Data Analyst | Python | SQL | Excel | Power BI)
