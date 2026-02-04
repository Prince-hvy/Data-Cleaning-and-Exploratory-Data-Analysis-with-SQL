# Data Cleaning with SQL
## 🧹 Introduction
This project focuses on cleaning and preparing a real-world dataset using SQL to make it suitable for analysis. The dataset contains information about global company layoffs and, like many real-world datasets, includes inconsistencies, duplicates, missing values, and formatting issues.

The objective of this project is to demonstrate a structured SQL-based data cleaning workflow, starting from raw data inspection to producing a clean, analysis-ready dataset that can later be used for exploratory data analysis or visualization.


**⚠️ Data Privacy Notice: The dataset used in this project is a simulated/anonymized version of real-world operational data. No confidential, proprietary, or personally identifiable information is included.**

## 🎯 Project Objectives

- Inspect and understand the structure of the raw dataset
- Clean and standardize inconsistent data
- Remove duplicates and irrelevant records
- Handle null and blank values logically
- Preserve raw data integrity using staging tables

## 🧹 Data Cleaning
When scrubbing data, I consistently focus on the following principles:

- Removing duplicate records
- Handling null or blank values (remove or impute where appropriate)
- Standardizing data formats
- Removing unnecessary or irrelevant columns
- Protecting raw data by working in staging tables

## 🔍 Initial Data Inspection

Before making any changes, I inspected the raw dataset to understand its structure and quality.

![picture](/Images/1.png)

The dataset contains information related to global layoffs, including:

- Company name
- Location
- Industry
- Total number laid off
- Percentage laid off
- Date
- Company stage
- Country
- Funds raised (in millions)

This dataset contains rich information but requires extensive cleaning before analysis.

## 🏗️ Creating a Staging Table

To ensure that the raw data remains untouched, I created a staging table. This allows experimentation and cleaning without risking data loss or corruption in the original dataset.

![picture](/Images/2.png)

Once the staging table was created, I inserted the necessary data into it.

![picture](/Images/3.png)

From this point onward, all transformations were applied only to the staging table.

## 🧩 Removing Duplicate Records

The dataset does not contain a unique identifier, making duplicate detection more challenging. To address this, I used a window function and partitioned the data by multiple columns to identify duplicate rows.

![picture](/Images/4.png)

To isolate duplicates, I created a Common Table Expression (CTE) and filtered rows where the row number was greater than 1.

![picture](/Images/5.png)

After identifying the duplicates, I removed them by inserting only distinct records into a new table and deleting duplicate entries from the staging table.

![picture](/Images/6.png)
![picture](/Images/7.png)

## 🧼 Standardizing Data
### Company Column

While reviewing the data, I noticed unnecessary whitespace in the company names. These inconsistencies can affect grouping and aggregation, so I cleaned them by trimming extra spaces.

![picture](/Images/8.png)

### Industry Column

Upon inspecting the industry column, I noticed multiple variations representing the same industry (e.g., different forms of “Crypto”).

![picture](/Images/9.png)

To ensure consistency, I standardized these values into a single industry category.

![picture](/Images/10.png)

### Country Column

In the country column, I identified formatting inconsistencies.

![picture](/Images/11.png)

These were corrected to maintain consistent country naming.

![picture](/Images/12.png)

### Date Column

The date column was stored as a text data type, which is not suitable for time-based analysis.

![picture](/Images/13.png)

I converted the column to a proper date format.

![picture](/Images/15.png)
![picture](/Images/16.png)

## 🚫 Handling Null and Blank Values
**Industry Column**

The industry column contained both null and blank values.

![picture](/Images/17.png)

However, by examining the company names associated with these records, I observed that the same companies had valid industry values elsewhere in the dataset.

![picture](/Images/18.png)

To resolve this:

- Blank values were first converted to nulls
- Industry values were updated using existing records from the same company

![picture](/Images/19.png)

## Removing Irrelevant Records

Records with null or blank values in both total_laid_off and percentage_laid_off were considered analytically irrelevant, as they provide no meaningful layoff information.

These records were removed.

![picture](/Images/20.png)

## 🧾 Final Cleanup

After completing the cleaning process, the helper column row_num used for duplicate detection was dropped, as it was no longer needed.

![picture](/Images/21.png)

## ✅ Final Result

The final dataset is:

- Free of duplicates
- Properly formatted
- Standardized across key dimensions
- Ready for exploratory data analysis or visualization

This cleaned dataset can now be confidently used for trend analysis, aggregation, and reporting.

## 🏁 Conclusion

This project demonstrates a practical SQL-based data cleaning workflow using real-world data challenges. By applying structured cleaning techniques—such as staging tables, window functions, standardization, and logical handling of null values—I transformed a messy dataset into a clean, reliable foundation for analysis.

This approach reflects real industry practices and highlights the importance of data preparation before any meaningful analysis can take place.

### 🛠️ Tools Used

- MySQL

