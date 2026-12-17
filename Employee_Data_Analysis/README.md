# Employee Data Analysis using Pandas and NumPy

## Project Overview

This project focuses on analysing a sample employee dataset containing 2,000 employee records. It involves data inspection, data cleaning, handling missing values, removing duplicate records, and performing numerical calculations using Python.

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

The dataset intentionally contains missing values and duplicate records for practising data-cleaning techniques.

## Operations Performed

### 1. Pandas – Data Inspection and Cleaning

- Imported and loaded the CSV dataset using `pd.read_csv()`.
- Displayed the first and last records using `head()` and `tail()`.
- Checked the number of rows and columns using `shape`.
- Inspected column names using `columns`.
- Checked data types using `dtypes`.
- Identified missing values using `isnull()` and `sum()`.
- Calculated the total number of missing values.
- Identified duplicate records using `duplicated()`.
- Displayed duplicate records for inspection.
- Generated a statistical summary using `describe()`.
- Created a separate copy of the original dataset using `copy()`.
- Removed duplicate records using `drop_duplicates()`.
- Filled missing numerical values in Age and Salary using the median.
- Filled missing categorical values in Country, Department and Position using the mode.
- Converted Joining_Date into a proper datetime format using `to_datetime()`.
- Validated the cleaned dataset by checking missing values, duplicate records, dataset shape and data types.

### 2. NumPy – Numerical Calculations

- Converted Salary and Age columns into NumPy arrays using `to_numpy()`.
- Calculated average salary using `np.mean()`.
- Calculated median salary using `np.median()`.
- Found maximum and minimum salary using `np.max()` and `np.min()`.
- Calculated salary standard deviation using `np.std()`.
- Calculated total salary using `np.sum()`.
- Calculated average employee age.
- Identified the youngest and oldest employee.
- Filtered employees earning more than ₹1,00,000 using conditional array filtering.
- Counted employees earning above ₹1,00,000.
- Calculated the average salary of employees earning above ₹1,00,000.

## Data Cleaning Results

| Description | Records |
|---|---:|
| Original employee records | 2,000 |
| Duplicate records removed | 40 |
| Final cleaned records | 1,960 |
| Missing values after cleaning | 0 |
| Remaining duplicate rows | 0 |

## Project Files

- `Employee_Data_Analysis.ipynb` – Google Colab notebook containing the implementation.
- `employee_records_.csv` – Original practice dataset containing missing values and duplicate records.

## How to Run

1. Open the notebook in Google Colab.
2. Upload the employee CSV dataset.
3. Update the CSV file path in the notebook if necessary.
4. Run the cells from top to bottom.

## Outcome

Practised data inspection, data cleaning, handling missing values, removing duplicate records, working with NumPy arrays, and performing numerical calculations on an employee dataset using Pandas and NumPy.
