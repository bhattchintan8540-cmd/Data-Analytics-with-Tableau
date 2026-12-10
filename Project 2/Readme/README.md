# 📊 Comparative Sales and Customer Performance Dashboard —(Tableau)

An interactive **Tableau** business intelligence project that analyzes sales performance of a retail Superstore using the classic multi-table Superstore dataset. The dashboard enables comparative analysis of sales, profit, quantity, and discount across customers, products, categories, segments, regions, and time.

> **Repository:** [Data-Analytics-with-Tableau → Project 2](https://github.com/bhattchintan8540-cmd/Data-Analytics-with-Tableau/tree/main/Project%202)

---

## 📌 Table of Contents

- [Project Overview](#-project-overview)
- [Dataset Structure](#-dataset-structure)
- [Tableau Dashboard](#-tableau-dashboard)
- [Key Features & Interactivity](#-key-features--interactivity)
- [How to Use](#-how-to-use)
- [Dashboard Navigation Tip](#-dashboard-navigation-tip)
- [Tech Stack](#-tech-stack)

---

## 🔍 Project Overview

This project transforms raw transactional Superstore data into an interactive **Comparative Performance Dashboard**. It answers key business questions such as:

- Which product categories and sub-categories drive the highest sales and profit?
- How do different customer segments (Consumer, Corporate, Home Office) perform?
- What is the regional performance (East, West, Central, South)?
- How do discounts impact profitability?
- Who are the top customers by sales and profit?
- How has performance evolved over time (Order Date)?

The dashboard is designed for business users, sales managers, and analysts who need quick comparative insights with filtering and drill-down capability.

---

## 🗄️ Dataset Structure

The project uses four normalized CSV files located in the `Dataset/` folder:

| File              | Description                                      | Key Fields                                                                 |
|-------------------|--------------------------------------------------|----------------------------------------------------------------------------|
| **Orders.csv**    | Transaction-level order details (fact table)     | Order ID, Order Date, Ship Date, Ship Mode, Customer ID, Segment, Postal Code, Product ID, Sales, Quantity, Discount, Profit |
| **Customers.csv** | Customer dimension                               | Customer ID, Customer Name                                                 |
| **Products.csv**  | Product dimension                                | Product ID, Category, Sub-Category, Product Name                           |
| **Location.csv**  | Geographic dimension                             | Postal Code, City, State, Region, Country/Region                           |

### Relationships in Tableau

- **Orders** ↔ **Customers** on `Customer ID`
- **Orders** ↔ **Products** on `Product ID`
- **Orders** ↔ **Location** on `Postal Code`

---

## 📊 Tableau Dashboard

**File:** `Dashboard/Comparative Performance Dashboard.twbx`

The packaged workbook contains an interactive dashboard focused on **comparative performance analysis**. Typical views and KPIs include:

- **KPI Cards**: Total Sales, Total Profit, Profit Ratio, Average Discount, Total Quantity, Number of Orders
- **Category & Sub-Category Performance**: Sales vs Profit comparison (bar charts / treemaps)
- **Segment Analysis**: Performance breakdown by Consumer / Corporate / Home Office
- **Regional Performance**: Map or bar chart by Region / State / City
- **Time Trends**: Sales & Profit over years/months (using Order Date)
- **Top Customers / Products**: Ranked tables or bar charts
- **Discount Impact**: Scatter or dual-axis analysis of Discount vs Profit

---

## ✨ Key Features & Interactivity

- Dynamic filters for **Region**, **Category**, **Segment**, **Ship Mode**, and **Year**
- Parameter-driven measure selection (Sales / Profit / Quantity)
- Highlighting and comparative views (e.g., Sales vs Profit side-by-side)
- Tooltips with detailed metrics
- Clean, professional color palette and layout optimized for storytelling

---

## 🚀 How to Use

1. Clone or download this repository:  
   [https://github.com/bhattchintan8540-cmd/Data-Analytics-with-Tableau/tree/main/Project%202](https://github.com/bhattchintan8540-cmd/Data-Analytics-with-Tableau/tree/main/Project%202)

2. Open **Tableau Desktop** (or Tableau Public).

3. Open the file:  
   `Project 2/Dashboard/Comparative Performance Dashboard.twbx`

4. The data sources are already connected to the CSVs in the `Dataset/` folder.  
   If paths break, re-point the connections to the local CSV files.

5. Explore the dashboard using the available filters and interactive elements.

> **Note:** The `Working File/` folder is currently empty and can be used for intermediate Tableau workbooks (`.twb` / `.twbx`) during development.

---

## 🖱️ Dashboard Navigation Tip

**To freely move between the Sales Dashboard and the Customer Dashboard:**

> Hold **`Alt`** + **RIGHT CLICK** on Mouse and click on the blue drop-down button named as "Sales Dashboard / Customer Dashboard" on the top right corner of the dashboard screens. This allows you to switch between the two dashboards — "Sales Dashboard" and "Customer Dashboard" — freely.

---

## 🛠️ Tech Stack

- **Visualization Tool**: Tableau Desktop / Tableau Public
- **Data Format**: CSV (semicolon-delimited in source files)
- **Data Model**: Star schema (Orders as fact + dimension tables)


## NOTE

- There is a floating Drop Box can be seen in the Customer Dashboard as to get Proper Customer based on "City",  "Category"  and "Sub-Category"