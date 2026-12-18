# E-Commerce Sales Data Cleaning

## Project Overview

This project focuses on cleaning and preparing a raw e-commerce sales dataset using Python and Pandas.

The dataset contains inconsistent text values, missing values, invalid entries, mixed date formats, and duplicate records. The goal was to improve data quality while preserving useful information.

## Dataset Information

- **Original dataset:** `ecommerce_sales_raw_client_dataset.csv`
- **Cleaned dataset:** `Cleaned_Data.csv`
- **Final shape:** 500 rows × 14 columns
- **Tools:** Python, Pandas, Jupyter Notebook

### Columns

The cleaned dataset contains the following columns:

- Order_ID
- Customer_ID
- Product
- Category
- Order_Date
- Quantity
- Unit_Price
- Discount_Percent
- Payment_Method
- Order_Status
- Shipping_City
- Total_Price
- Discount_Amount
- Final_Amount

## Data Cleaning Process

### 1. Dataset Inspection
- Inspected the dataset using `head()`, `tail()`, `shape()`, and `info()`.
- Examined column values and data types.

### 2. Duplicate Handling
- Identified and removed 6 exact duplicate rows.
- Investigated repeated Order_ID values.
- Preserved four repeated Order IDs because their associated records contained different information and required client clarification.

### 3. Missing and Invalid Values
- Identified missing values and invalid entries.
- Replaced unrecoverable `ERROR` values with missing values.
- Avoided inventing information for records that could not be reliably corrected.

### 4. Text Standardization
- Removed unnecessary leading and trailing spaces.
- Standardized text capitalization.
- Handled invalid text entries.

### 5. Date Cleaning
- Converted mixed date formats into a standardized date representation.
- Preserved 491 valid dates.
- Retained 9 missing dates rather than guessing their values.

### 6. Numeric Data Cleaning
- Handled invalid Quantity values.
- Converted numeric columns into appropriate numeric data types.
- Treated the value `free` in Unit_Price as zero.
- Used verified Product and Unit_Price mappings to recover some missing values.

### 7. Calculated Columns

Created three additional columns:

- **Total_Price:** Quantity × Unit_Price
- **Discount_Amount:** Total_Price × Discount_Percent / 100
- **Final_Amount:** Total_Price − Discount_Amount

## Final Validation

The cleaned dataset was checked for:

- Exact duplicate rows.
- Remaining `ERROR` and `UNKNOWN` values.
- Missing values.
- Repeated Order_ID values.
- Correct calculated amounts.
- Appropriate column structure.

### Final Results

- Final dataset: 500 rows and 14 columns.
- Exact duplicate rows: 0.
- Remaining `ERROR` and `UNKNOWN` values: 0.
- Valid dates: 491.
- Missing dates: 9.
- Repeated Order IDs: 4 distinct IDs, retained for client clarification.

Some missing values were intentionally preserved because their original information could not be reliably recovered.

## Files Included

1. `Cleaned_Data.csv` – Final cleaned dataset.
2. `Notebook.ipynb` – Jupyter Notebook containing the data cleaning process and analysis.
3. `README.md` – Project documentation.

## Skills Demonstrated

- Python
- Pandas
- Data inspection
- Data cleaning
- Missing value handling
- Duplicate detection
- Data type conversion
- Date standardization
- Data validation
- Calculated columns
