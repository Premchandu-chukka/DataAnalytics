Adult Census Income Dataset – Exploratory Data Analysis (EDA)

## Project Overview
This project performs Exploratory Data Analysis (EDA) and data cleaning on the Adult Census Income Dataset using Python. The objective is to understand the dataset, explore demographic and employment-related information, identify data-quality issues, and perform statistical analysis.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- AutoViz
- Sweetviz
- YData Profiling

## Dataset Description
The Adult Census Income Dataset contains information about individuals, including:
- Age
- Workclass
- Education
- Marital Status
- Occupation
- Relationship
- Race and Gender
- Capital Gain and Capital Loss
- Hours Worked Per Week
- Native Country
- Income Category

## Project Tasks

### 1. Dataset Understanding
- Load the dataset into a Pandas DataFrame.
- Display the first and last 10 records.
- Identify rows, columns, data types, and missing values.
- Separate categorical and numerical columns.

### 2. Data Exploration and Statistical Analysis
- Filter individuals based on age and education.
- Identify individuals working more than 40 hours per week with income above 50K.
- Calculate average age, working hours, and capital gain.
- Calculate minimum, maximum, median, and standard deviation.
- Explore categorical distributions using `value_counts()`.

### 3. Missing Value Handling
- Identify missing values and calculate their percentages.
- Replace missing workclass and occupation values with "Unknown".
- Handle missing numerical values using median imputation.
- Apply forward filling and backward filling where appropriate.

### 4. Duplicate Detection
- Identify duplicate records.
- Display duplicate rows.
- Remove duplicate records.
- Verify the dataset after duplicate removal.

### 5. Outlier Analysis
- Calculate Q1, Q3, and Interquartile Range (IQR).
- Identify potential outliers using the IQR method.
- Explore distributions and relationships between numerical variables.

### 6. Automated EDA
- Generate exploratory visualizations using AutoViz.
- Create an automated data-analysis report using Sweetviz.
- Explore data profiling using YData Profiling.

## Key Python Concepts Practiced
- Pandas DataFrames
- NumPy operations
- Data filtering and indexing
- Descriptive statistics
- Missing-value treatment
- Duplicate removal
- Outlier detection using IQR
- Automated EDA

## How to Run the Project

1. Clone this repository:

   ```bash
   git clone YOUR_GITHUB_REPOSITORY_URL
   ```

2. Install the required libraries:

   ```bash
   pip install pandas numpy matplotlib
   pip install autoviz sweetviz ydata-profiling
   ```

3. Open the notebook using Jupyter Notebook or Google Colab.

4. Upload the Adult Census Income dataset (`Adult Data.csv`) to your working environment.

5. Update the dataset file path if necessary and run the notebook cells in order.

## Learning Outcome
This project helped develop practical skills in data exploration, data cleaning, statistical analysis, outlier detection, and automated EDA using Python libraries.

## Project Type
Beginner-Level Data Analytics Project