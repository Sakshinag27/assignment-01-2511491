## ETL Decisions

### Decision 1 – Standardizing Date Formats
Problem:  
The raw dataset contained inconsistent date formats (e.g., DD-MM-YYYY, MM/DD/YYYY, and text-based formats), which could lead to incorrect grouping and analysis.

Resolution:  
All dates were standardized to the ISO format (YYYY-MM-DD) to maintain consistency. Additionally, a separate dim_date table was created with derived attributes like day, month, and year to support more efficient time-based analysis.

---

### Decision 2 – Handling Inconsistent Category Casing
Problem:  
Product categories in the raw data had inconsistent casing (e.g., "electronics", "Electronics", "ELECTRONICS"), leading to incorrect aggregations.

Resolution:  
All category values were normalized to a consistent format (proper case, e.g., “Electronics”). This ensured accurate grouping and improved the reliability of analytical queries.

---

### Decision 3 – Handling Missing and Null Values
Problem:  
Some fields (such as price or units sold) contained NULL or missing values, which could distort calculations like total sales.

Resolution:  
Rows containing critical missing values were either cleaned or excluded based on their impact on analysis. Where applicable, default values were assigned to maintain consistency. In addition, total sales were computed as units_sold × unit_price, ensuring accurate calculations and preventing errors caused by NULL values.