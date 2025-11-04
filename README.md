# AdventureWorks Sales Analysis Dashboard (Power BI)

This repository contains an end-to-end Business Intelligence project analyzing sales performance for the fictional AdventureWorks company. The project involved connecting to a live SQL Server database, performing ETL, modeling the data into a Star Schema, developing analytical measures with DAX, and building a multi-page, interactive dashboard.

---

## 🚀 Final Dashboard Preview

### 1. Executive Summary
Provides a high-level overview of key performance indicators (KPIs), sales trends over time, and performance by region and category.
<img width="1808" height="1034" alt="Screenshot 2025-11-04 172101" src="https://github.com/user-attachments/assets/1e8e0b03-b958-49c4-a539-0296e084f0e2" />

### 2. Product Deep Dive
Drills down into product-level performance, identifying top-selling products, profitability by category/subcategory, and top orders.
<img width="1797" height="1011" alt="Screenshot 2025-11-04 172124" src="https://github.com/user-attachments/assets/b1e86a2d-98fb-4ae5-bcc4-bfb1e596cb81" />

### 3. Customer Analysis
Focuses on customer demography and value, showcasing Top 10 customers, orders by occupation, sales by city, and average customer value.
<img width="1815" height="1026" alt="Screenshot 2025-11-04 172136" src="https://github.com/user-attachments/assets/8b663c0e-4fe0-4235-86fb-3bc49bee46ce" />

---

## 🔑 Key Business Insights

* **Sales vs. Profitability:** While **Bikes** drive the vast majority of sales (96.5% of $29.36M), **Accessories** deliver a significantly higher profit margin (62.6% vs. 40.6% for Bikes).
* **Top Performer:** The 'Mountain-200 Black' models are consistent top-selling products, indicating strong market demand.
* **Customer Demographics:** Customers in 'Professional' and 'Management' occupations account for the largest share of orders, highlighting a key target demographic.
* **Geographic Focus:** North America is the dominant sales region, but cities in Australia (like London, Paris, and Wollongong) represent significant, concentrated customer bases.

---

## 🛠️ Technical Stack

* **Visualization & Analysis:** Power BI Desktop
* **Database:** Microsoft SQL Server (SSMS)
* **ETL:** Power Query (M Language)
* **Analysis:** DAX (Data Analysis Expressions)

---

## ⚙️ Project Methodology

### 1. Data Source & Setup
The project utilizes the `AdventureWorksDW2022` sample database. The `.bak` file was restored and hosted locally using **SQL Server Management Studio (SSMS)**. Power BI connects directly to this live SQL Server instance.

### 2. ETL (Extract, Transform, Load)
Extensive transformations were performed using **Power Query**:
* **Schema Optimization:** The original database's **Snowflake Schema** was denormalized into an optimized **Star Schema**.
* **Query Merging:** Dimension tables were flattened. For example, `DimProduct`, `DimProductCategory`, and `DimProductSubcategory` were merged into a single, comprehensive `DimProduct` table. A similar process was applied to `DimCustomer` and `DimGeography`.
* **Data Cleaning:** Checked for nulls, removed redundant columns, and ensured correct data types for all fields.

### 3. Data Modeling
A clean Star Schema was implemented in Power BI's model view. All dimension tables (`DimProduct`, `DimCustomer`, `DimDate`) are linked directly to the `FactInternetSales` table via one-to-many relationships.

<img width="1689" height="1219" alt="Screenshot 2025-11-04 172736" src="https://github.com/user-attachments/assets/a7bfe51c-91d4-414c-83dd-805a18c1a406" />

### 4. DAX Measures
Over 10 explicit measures were written in DAX to provide deep analytical insights beyond simple sums or counts. Key measures include:
```dax
-- Calculates Year-over-Year sales growth
Sales YoY % = 
DIVIDE(
    ([Total Sales] - [Sales PY]),
    [Sales PY]
)
````

```dax
-- Calculates the average revenue generated per customer
Avg Sales per Customer = 
DIVIDE(
    [Total Sales], 
    [Total Customers]
)
```

```dax
-- Calculates the total number of unique customers
Total Customers = 
DISTINCTCOUNT(FactInternetSales[CustomerKey])
```

### 5\. UI/UX & Visualization

A professional, user-centric report was designed:

  * **Custom Theme:** A dark navigation panel and a light-gray canvas background with "floating" white visual cards (using shadows and borders).
  * **Bookmark Navigation:** The left-side panel uses buttons linked to bookmarks to navigate between pages (`Executive Summary`, `Product`, `Customer`).
  * **Synced Slicers:** Slicers for `Year`, `Month`, `Category`, and `Region` are synced across all pages for a unified filtering experience.

-----

## 📁 How to View This Project

Organizational policies restrict the use of the `Publish to web (public)` feature. Therefore, the best way to interact with this report is to view the local file.

**Option 1 (Recommended):**

1.  Download the `AdventureWorks_Dashboard.pbix` file from this repository.
2.  Open the file using Power BI Desktop.

**Option 2 (Re-create Connection):**

1.  Download and restore the `AdventureWorksDW2022.bak` file (available from Microsoft) to your own local SQL Server instance.
2.  Open the `.pbix` file.
3.  If prompted, update the data source credentials in Power BI to point to your local SQL Server instance (e.g., `localhost\SQLEXPRESS`).


```
```
