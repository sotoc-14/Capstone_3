# EmporiUm Northeast Sales Analysis

Cassandra Soto | Year Up United | Data Analytics Capstone 3

## Project Overview

I built a two-page Power BI report to help EmporiUm’s Northeast sales team compare in-store revenue across Maine, Maryland, Massachusetts, and New Jersey from 2022 through 2025. The company assigns online sales to the West region, so I excluded them from Northeast totals.

## Key Findings

- Northeast stores generated **$24.24 million** over four years. After nearly flat sales in 2024, revenue grew **38.2%** in 2025, reaching $8.10 million.
- Technology & Accessories accounted for **$16.88 million**, approximately 70% of regional revenue.
- Maryland led the four states with **$11.45 million**, or 47.25% of regional revenue.
- *Harry Potter and the Sorcerer’s Stone* by J.K. Rowling led the book list with **$12,493.44** in sales.
- Stephen Hawking wrote two of the five highest-revenue titles.

## Business Recommendations

I recommend reviewing which technology products drove the 2025 increase before adjusting inventory. For book orders, managers can use the state slicer to see whether regional bestsellers also lead in their state.

## Report Pages

### Page 1 – Northeast Regional Sales Overview

- Sales trends from 2022–2025
- Sales performance by product category
- Revenue distribution by state

### Page 2 – Northeast Book Sales Analysis

- Top 5 best-selling books and their authors
- Top 5 books by revenue
- Book sales trends over time
- Interactive state slicer

## Data Preparation

I used Power Query to clean and transform the provided datasets. This included:

- Standardizing state names and abbreviations.
- Mapping states to their assigned regions.
- Splitting book titles and author names into separate columns.
- Correcting inconsistent book titles.
- Updating column data types.
- Creating relationships between tables using Store ID, Prod Num, State, and book titles.
- Using the Products table for categories to preserve 53,282 transactions containing category errors.

The book analysis covers the 90 titles matched to the supplied author list. It excludes textbooks and other products outside that list. Books were ranked by sales revenue.

## Tools Used

- Power BI Desktop
- Power Query
- Microsoft Excel
- GitHub

## Data Sources

- Capstone3_Sample_Sales.xlsx
- book list.txt

## Video Walkthrough

[Watch my 10-minute Power BI walkthrough]([TEMP_LINK](https://drive.google.com/file/d/1vGXtsmlDhInxBSBfIUwklzD-GU8jgGKL/view?usp=sharing))
