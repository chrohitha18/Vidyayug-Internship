# Employee Data Analysis using Pandas, NumPy and SQL

## Project Overview

This project uses a sample employee dataset to practise data inspection, data cleaning, numerical calculations, and SQL data retrieval.

## Dataset

The practice dataset is intended to contain 2,000 employee records and 8 columns:

- Employee_ID
- Employee_Name
- Age
- Country
- Department
- Position
- Salary
- Joining_Date

The dataset includes missing values and duplicate records for practising data-cleaning techniques.

**Dataset note:** The CSV file is not currently stored in this project folder. Upload the employee CSV file to your Google Colab session before running the notebook, and make sure the path in `pd.read_csv()` matches its uploaded filename.

## Tasks

### Pandas – Data Inspection and Cleaning

- Load and inspect the employee CSV.
- Check dataset shape, column names, and data types.
- Identify missing values and duplicate records.
- Remove exact duplicate rows.
- Fill missing numerical values using the median.
- Fill missing categorical values using the mode.
- Convert Joining_Date to datetime.
- Validate the cleaned dataset.

### NumPy – Numerical Calculations

- Convert Salary and Age columns into NumPy arrays.
- Calculate mean, median, minimum, and maximum.
- Calculate standard deviation and total salary.
- Filter salaries above ₹1,00,000.

### SQL – Data Retrieval

- Store the cleaned DataFrame in an SQLite database.
- Retrieve employees using SELECT and WHERE.
- Group employees by department.
- Calculate department-wise employee counts and average salaries.

## Files

- `Employee_Data_Analysis.ipynb` – Google Colab notebook containing the implementation.
- Employee CSV – upload separately to Colab before running the notebook.

## How to Run

1. Open `Employee_Data_Analysis.ipynb` in Google Colab.
2. Upload the employee CSV file.
3. Update the CSV path in the notebook if its filename differs.
4. Run the cells from top to bottom.
