# Employee Data Analysis

A beginner-friendly internship project for practising data cleaning, numerical analysis, basic machine learning, and SQL using a sample employee dataset in Google Colab.

## Project files

| File | Description |
| --- | --- |
| [Employee_Data_Analysis.ipynb](Employee_Data_Analysis.ipynb) | Notebook containing the step-by-step practice operations. |
| [employee_records_.csv](employee_records_.csv) | Original employee dataset (2,000 records, 8 columns). |

## Dataset

The dataset contains Employee_ID, Employee_Name, Age, Country, Department, Position, Salary, and Joining_Date. The original CSV contains missing values and duplicates for cleaning practice. The saved notebook uses a previously cleaned version with 1,960 records.

## Operations performed

### 1. Pandas
- Load, inspect, and summarize data using head, tail, shape, info, dtypes, and describe.
- Identify missing values, duplicates, and unique values; remove duplicates and fill missing values using appropriate statistics.
- Convert joining dates to datetime and validate the cleaned data.
- Practise loc, iloc, filtering, sorting, groupby, aggregation, merge, concat, correlation, and adding, renaming, and dropping columns.

### 2. NumPy
- Create arrays and inspect their shape, size, and data type.
- Practise indexing, slicing, zeros, ones, arange, and Boolean filtering.
- Calculate mean, median, minimum, maximum, sum, and standard deviation; sort arrays, find unique values, and use conditional selection.

### 3. Machine Learning
- Prepare Age as the input feature and Salary as the target.
- Split data into training (80%) and testing (20%) sets.
- Train a simple linear regression model with scikit-learn, predict salaries, and compare actual and predicted values.
- Evaluate using MAE, MSE, RMSE, and R². The saved run has R² of approximately -0.0084, so age alone is not a reliable salary predictor; the model is for learning purposes only.

### 4. SQL
- Create SQLite employee and department tables from DataFrames.
- Practise SELECT, DISTINCT, WHERE, BETWEEN, IN, LIKE, IS NULL, ORDER BY, LIMIT, and aggregate functions.
- Use GROUP BY, HAVING, INNER JOIN, LEFT JOIN, subqueries, and CASE.
- Practise basic INSERT, UPDATE, and DELETE on a separate in-memory practice database.

## How to run in Google Colab

1. Open [the notebook in Colab](https://colab.research.google.com/github/chrohitha18/Vidyayug-Internship/blob/dev1.1/Employee_Data_Analysis/Employee_Data_Analysis.ipynb).
2. Download the original CSV from this folder and upload it to the root of your Google Drive (My Drive).
3. Run the Google Drive mount cell and authorize access. Run the import cell before reading the CSV.
4. To practise from the original dataset, update the dataset-loading line to:

   ```python
   df = pd.read_csv('/content/drive/MyDrive/employee_records_.csv')
   ```

   If you already have employee_records_cleaned.csv in My Drive, you can keep the notebook's existing path instead.
5. Run the cells sequentially from top to bottom: Pandas → NumPy → Machine Learning → SQL. If the SQL extension is unavailable, install ipython-sql in Colab and rerun the SQL setup.

Keeping the CSV in Google Drive prevents it from disappearing when the Colab runtime resets. The SQLite database is created by the notebook during execution.

## Tools used
Python, Pandas, NumPy, scikit-learn, SQLite, and Google Colab.
