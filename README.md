# Amazon Product Data Cleaning

## 1. Project Overview

This project focuses on cleaning an Amazon product dataset using Microsoft Excel as part of a Data Analytics internship task.

The main objective is to identify missing values, duplicate records, invalid entries, and formatting issues in the dataset.

## 2. Dataset Details

- **Dataset Name:** Amazon Product / Sales Dataset
- **Domain:** E-commerce / Retail
- **Source:** Kaggle
- **Original Format:** CSV
- **Number of Rows:** 1,465
- **Number of Columns:** 16
- **Tool Used:** Microsoft Excel

## 3. Dataset Source

[Kaggle – Amazon Sales Dataset](https://www.kaggle.com/datasets/karkavelrajaj/amazon-sales-dataset)

## 4. Tools Used

- Microsoft Excel

## 5. Data Cleaning Process

The following cleaning operations were performed:

1. Checked for fully duplicated rows.
2. Identified two missing values in the `rating_count` column.
3. Identified and cleared one invalid entry (`|`) in the `rating` column.
4. Converted `discounted_price` values from text to numeric format.
5. Converted `actual_price` values from text to numeric format.
6. Verified numeric values using the `ISNUMBER()` function.
7. Checked the `discount_percentage` column.
8. Verified `product_link` values and retained the existing data.

## 6. Business Questions

1. Which product categories have the highest number of listed products?
2. Which products have the highest customer ratings?
3. What is the average discount percentage?
4. How do actual prices compare with discounted prices?
5. Do products with higher discounts also have different ratings or rating counts?

## 7. Project Files

- `Amazon_Sales_Cleaning.xlsx` – Cleaned dataset.
- `Week_1_Amazon_Data_Cleaning_Report.docx` – Project report.

## 8. Conclusion

The Amazon product dataset was checked and cleaned using Microsoft Excel. Duplicate rows, missing values, invalid entries, and formatting issues were examined. The price columns were converted into numeric values and verified. The dataset is now prepared for further data analysis.

## 9. Author

**Name:** Gopika Mani  
**Project:** Week 1 – Find and Clean the Data  
**Field:** Data Analytics
