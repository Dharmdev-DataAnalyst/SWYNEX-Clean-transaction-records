# SWYNEX-Clean-transaction-records

## SWYNEX tech Project:-

### Project Overview

This project focuses on cleaning and improving data quality by identifying and fixing common data-related issues. The main objective is to transform raw, inconsistent, and incomplete data into a clean, accurate, and reliable dataset.

The project applies multiple data cleaning techniques, followed by validation checks to ensure the dataset meets the required quality standards.

### Objectives

1.Identify and remove duplicate records.

2.Handle missing and null values.

3.Detect and fix constraint violations.

4.Identify and correct empty string values.

5.Validate the cleaned dataset.

6.Generate a summary of data cleaning and validation results.

### Data Cleaning Operations

1. Duplicate Records Removal

Identified duplicate records in the dataset.
Removed unnecessary duplicate entries.
Ensured data consistency and uniqueness.

2. Missing Value Handling
 
Identified missing and null values across columns.
Handled missing values using appropriate cleaning techniques.
Improved dataset completeness.

3. Constraint Violation Fixing

Identified records that violated predefined data constraints.
Corrected invalid or inconsistent values and also deleted blank rows.
Ensured that data follows the required rules and conditions.

4. Empty String Value Error Fixing

Detected empty string values ('') in the dataset.
Replaced or handled empty strings appropriately.
Prevented empty strings from being treated as valid data.

✅ Data Validation Results

After completing the cleaning process, validation checks were performed to verify the quality and consistency of the dataset.

### Operations performed on Retail sales CSV Sheet:-

Step1:-

Firstly Created a Copy of the Original File and Saved as Retail_sales_cleaned.xlsx file format because i am working on WPS tool where after any formatting done on file then need to save it as xlsx file format.

Step2:-

Then I have check the count of Rows initially it is 525 Rows. After that check Duplicated OrderID and highlighted them after that deleted those duplicate values with keeping First occurrence. After Deleting duplicated value 5oo Rows remains.

Step3:-

Then I check Date column their Format is given value as DD-MM-YYYY ,I have changed that format according to requirement like as YYYY-MM-DD and also value as Invalid Date,I have changed that format according to requirement like as YYYY-MM-DD and after that i have deleted those invalid Data value rows(9 rows deleted)

Step4:-

I have inserted new Column after unit_price as "quantity X unit_price". After that i have performed calculation between those two columns and stored output in that newly created column. At that time i realized where unit_price having Blank value outcome is 0 then i have decided to remove blank cell rows.

Step5:-

I moved to unit_price column ,there i have checked Initially 10 rows are Blank but after removing duplicate rows from OrderID there was 8 rows. I have selected those Blank cells and removed from table. Now Finally We have 492 Records in sheet.

Step6:-

I have also checked category column there i observed 'home' value cell giving alert as 'empty string value' like that then i cleared those empty string value and also replaced value 'home' as 'Home'.

### Key Outcomes

♠ Duplicate records identified and removed.

♠ Missing values handled appropriately.

♠ Constraint violations corrected.

♠ Empty string errors fixed.

♠ Validation checks performed after cleaning.

♠ Improved overall data quality and reliability.

### Project Workflow

♦ Load the raw dataset.

♦ Inspect the dataset and identify data quality issues.

♦ Detect and remove duplicate records.

♦ Handle missing values.

♦ Identify and fix constraint violations.

♦ Detect and handle empty string values.

♦ Perform validation checks.

♦ Generate the final cleaning summary.

♦ Save the cleaned dataset.


