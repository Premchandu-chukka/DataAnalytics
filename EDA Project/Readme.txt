 📊 Adult Census Income Dataset — Exploratory Data Analysis (EDA)



---

## 🚀 Project Overview

This project focuses on **Exploratory Data Analysis (EDA)** and data cleaning using the Adult Census Income Dataset.

The main objective is to explore demographic and employment-related information, identify data-quality issues, understand numerical distributions, and discover patterns using Python libraries.

Through this project, I practiced the essential steps involved in preparing and analyzing real-world datasets.

## 🎯 Project Objectives

- Understand the structure and characteristics of the dataset.
- Explore demographic and employment-related attributes.
- Perform descriptive statistical analysis.
- Identify and handle missing values.
- Detect and remove duplicate records.
- Identify potential outliers using the IQR method.
- Generate automated EDA reports and visualizations.

## 🛠️ Technologies & Libraries

| Technology      | Purpose                        |
| --------------- | ------------------------------ |
| Python          | Programming                    |
| Pandas          | Data manipulation and analysis |
| NumPy           | Numerical operations           |
| Matplotlib      | Data visualization             |
| AutoViz         | Automated EDA                  |
| Sweetviz        | Exploratory data reports       |
| YData Profiling | Automated data profiling       |

## 📁 Dataset Description

The Adult Census Income Dataset contains demographic and employment-related information about individuals.

**Important attributes include:**

- `age` — Individual's age
- `workclass` — Employment category
- `education` — Educational qualification
- `marital_status` — Marital status
- `occupation` — Type of occupation
- `relationship` — Relationship category
- `race` — Race category
- `sex` — Gender
- `capital_gain` — Capital gain
- `capital_loss` — Capital loss
- `hours_per_week` — Weekly working hours
- `native_country` — Country of origin
- `income` — Income category

## 🔍 Project Workflow

### 01. 📌 Dataset Understanding

- Loaded the dataset using Pandas.
- Examined the first and last 10 records.
- Checked dataset dimensions and column names.
- Identified numerical and categorical variables.
- Inspected data types and missing values.

### 02. 📈 Data Exploration & Statistical Analysis

- Analyzed age, education, and income categories.
- Filtered individuals based on working hours and income.
- Calculated average age, working hours, and capital gain.
- Explored mean, median, minimum, maximum, and standard deviation.
- Used `value_counts()` to understand categorical distributions.

### 03. 🧹 Data Cleaning & Missing Values

- Identified missing values and their percentages.
- Replaced unknown workclass and occupation values with `Unknown`.
- Applied median imputation for numerical columns.
- Practiced forward filling and backward filling where appropriate.

### 04. 🔄 Duplicate Detection

- Identified duplicate records.
- Displayed duplicate rows.
- Removed duplicate records.
- Verified the cleaned dataset.

### 05. 📊 Outlier Detection

- Calculated Q1, Q3, and IQR.
- Identified potential outliers using the IQR method.
- Explored numerical distributions and relationships.

### 06. 🤖 Automated EDA

- Generated visualizations using AutoViz.
- Created automated analysis reports using Sweetviz.
- Explored dataset profiling using YData Profiling.

## 💻 Installation & Execution

**Step 1 — Clone the repository**

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

**Step 2 — Install dependencies**

```bash
pip install pandas numpy matplotlib
pip install autoviz sweetviz ydata-profiling
```

**Step 3 — Open the notebook**

Open the `.ipynb` file using Jupyter Notebook or Google Colab.

**Step 4 — Load the dataset**

Place `Adult Data.csv` in your working directory and update the file path in the notebook if required.

**Step 5 — Execute**

Run the notebook cells sequentially to explore the dataset and perform the analysis.

## 📚 Key Skills Demonstrated

- Exploratory Data Analysis (EDA)
- Data Cleaning and Preprocessing
- Pandas DataFrame Operations
- NumPy Numerical Analysis
- Descriptive Statistics
- Missing Value Treatment
- Duplicate Detection
- Outlier Detection using IQR
- Automated Data Profiling
- Data Visualization

## 🎓 Learning Outcomes

Through this project, I gained practical experience in:

- Understanding real-world datasets.
- Identifying data-quality problems.
- Applying data-cleaning techniques.
- Performing statistical analysis.
- Exploring distributions and potential outliers.
- Using Python libraries for exploratory data analysis.


