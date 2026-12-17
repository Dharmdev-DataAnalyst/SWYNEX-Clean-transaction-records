# SWYNEX-Retail Sales Data Analysis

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

7.Formatted some inappropriate values of columns.

8.Extracted and calculated some necessary columns 

9.KPIs and Line Charts according to pivot tables built.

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

### Data Analysis and operations

1. I have opened retail_sales_cleaned.xlsx file and found some case issues, So i have Formatted in Region and Category column.

2. I have made copy of that file(Workbook) and named it as AnalysisRetail_sales.xlsx and also renames sheet as modified file, then Started calculating Net Sales, Net Cost, Return Rate using the existing column values.

3. After that we needed months then i have also extracted month from Order_date.

4. And then We got Gross Profit and Gross Margin % using existing value columns.

5. I have made another sheet Group by Calculations there pivot tables according to need net sales and net Profits by Months, Region and Category.

6. Created one more sheet name as KPI Information and there i have calculated some KPIs mentioned from retails sales table.

7. I have created one more sheet name it as 'Filters with pivot tables' and extracted Net sales, Gross Profit, Return Rate, Margin % and filters added of months and Region.

8.When i build KPIs at that time i have taken reference from pivot tables calculated necessary values.So that on applying filter and slicer after report connection value should Dynamically Change. 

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

### Key Insights(Numerical Finding):-

1. Overall Sales Performance:-
   
	> Total Net Sales reached 754,970 across 5 months.
	
	> A total of 483 transactions were recorded.

	> Total Gross Profit was 265,230.07.
	
	> The overall gross profit margin was approximately 35.13%.
	
2. April Recorded the Highest Sales:-

	> April generated the highest net sales of 161,510.
	
	> February followed with 157,910 in net sales.
	
	> January recorded the lowest sales at 130,430.
	
	> This indicates strong sales performance during April.
	
3. May Had the Highest Number of Transactions:-	
	
    > May recorded the highest number of transactions (101).
	
	> April followed with 100 transactions.
	
	> March had the lowest transaction count (92).
	
	> Despite having the most transactions, May generated lower sales than February and April.

### Final Task Of this Project and closure on this :-

> Analyzed retail sales data across regions, categories, and months.

> Reviewed key KPIs: Net Sales, Gross Profit, Gross Margin, and Return Rate.

> Identified top-performing regions and product categories.

> Highlighted sales and profitability improvement opportunities.

> Prepared a 6-slide stakeholder presentation covering:

#### Business Questions & Scope
1. Data Preparation
2. Validated KPIs
3. Key Findings
4. Recommendations & Quantified Scenarios
5. Limitations & Next Steps
6. Outcome

Converted dashboard insights into actionable business recommendations to support better retail decision-making.

Status: Analysis and stakeholder presentation completed.

### Author Name:

Dharmdev Yadav
