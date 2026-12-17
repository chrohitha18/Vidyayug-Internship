# Employee Data Analysis using Pandas and NumPy

## Project Overview
This project focuses on analysing a sample employee dataset containing 2,000 employee records. It involves data inspection, data cleaning, and numerical calculations using Python.

## Technologies Used
- Python
- Pandas
- NumPy
- Google Colab

## Dataset Details
The dataset contains 2,000 employee records and 8 columns:
- Employee_ID
- Employee_Name
- Age
- Country
- Department
- Position
- Salary
- Joining_Date

The dataset includes missing values and duplicate records for practising data-cleaning techniques.

## Tasks Performed

### 1. Pandas – Data Inspection and Cleaning
- Imported and loaded the CSV dataset using Pandas.
- Explored records using `head()` and `tail()`.
- Checked dataset shape, column names, and data types.
- Identified missing values using `isnull()`.
- Counted total missing values.
- Identified and displayed duplicate records using `duplicated()`.
- Removed duplicate records using `drop_duplicates()`.
- Handled missing numerical values using median.
- Handled missing categorical values using mode.
- Converted Joining_Date into a proper datetime format.
- Validated the cleaned dataset by checking missing values, duplicates, and data types.

### 2. NumPy – Numerical Calculations
- Converted Salary and Age columns into NumPy arrays.
- Calculated average salary using `np.mean()`.
- Calculated median salary using `np.median()`.
- Found maximum and minimum salary using `np.max()` and `np.min()`.
- Calculated standard deviation using `np.std()`.
- Calculated total salary using `np.sum()`.
- Calculated average, minimum, and maximum employee age.
- Filtered employees earning more than ₹1,00,000 using conditional filtering.
- Calculated the average salary of employees earning above ₹1,00,000.

## Project Files
- `Employee_Data_Analysis.ipynb` – Google Colab notebook containing the implementation.
- `employee_records_.csv` – Employee dataset used for analysis.

## Outcome
Practised data inspection, data cleaning, handling missing values, removing duplicate records, and performing numerical calculations using Pandas and NumPy on an employee dataset.
