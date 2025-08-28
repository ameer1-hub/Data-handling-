Layoffs Data cleaning with sql
 Project Overview
   This project focuses on data cleaning and standardization of a global layoffs dataset using SQL. 
   The raw dataset contained duplicates,inconsistent text formats, missing values, and unstructured date fields.
   The goal was to prepare a clean and reliable dataset for further analysis.
   
Objectives
   Remove duplicate records.
   Standardize company, industry, and country names.
   Convertion of data types.
   Handling of missing or Null values.
   Create a clean staging table for analysis.
 
Key SQL Functions & concepts Used
   ROW_NUMBER() OVER (PARTITION BY …) → Duplicate detection.
   TRIM() → Remove extra spaces and trailing characters.
   STR_TO_DATE() → Convert text dates into DATE type.
   UPDATE … JOIN → Fill missing industry values.
   ALTER TABLE … MODIFY COLUMN → Change column type.

Conclusion
  This project demonstrates skills in SQL-based data cleaning and preprocessing, preparing messy real-world datasets for reliable analysis.
  It highlights key ETL techniques such as duplicate removal, data standardization, and handling null values.

