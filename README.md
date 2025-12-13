# 🛒 E-Commerce Sales Dashboard (Power BI)

## 📌 Overview
This project presents an interactive **Power BI dashboard** designed to analyze e-commerce sales performance, customer behavior, and product trends.  
The dashboard helps stakeholders make data-driven decisions by tracking key business KPIs, identifying top-performing categories, and analyzing regional sales patterns.

---

## 🎯 Objective
- Analyze overall sales and profit performance
- Track customer and order trends
- Identify top-selling products and categories
- Understand regional and payment mode distribution
- Build an interactive dashboard using Power BI and DAX

---

## 📊 Dataset
The project uses two CSV files:

### 1️⃣ Orders.csv
Contains order-level information:
- Order ID  
- Order Date  
- Customer Name / ID  
- State / Region  
- Payment Mode  

### 2️⃣ Details.csv
Contains product-level details:
- Order ID  
- Category  
- Sub-Category  
- Quantity  
- Sales  
- Profit
This follows a **star-schema design**, enabling efficient analysis.

---

## 📈 Key KPIs
- Total Sales
- Total Profit
- Total Quantity Sold
- Average Order Value (AOV)

## 📊 Dashboard Preview
![E-commerce Sales Dashboard](dashboard.png)

---

## 🧮 DAX Measures Used
```DAX
Total Sales = SUM(Details[Sales])

Total Profit = SUM(Details[Profit])

Total Orders = DISTINCTCOUNT(Orders[Order ID])

Total Customers = DISTINCTCOUNT(Orders[Customer Name])

Profit Margin % =
DIVIDE([Total Profit], [Total Sales], 0) * 100
This follows a **star-schema design**, enabling efficient analysis.

---

## 🛠️ Requirements

To view and interact with this dashboard, the following are required:

- **Power BI Desktop** (latest version recommended)
- **Windows OS** (Power BI Desktop is Windows-based)
- CSV data files:
  - `Orders.csv`
  - `Details.csv`

### Optional
- Microsoft Excel (for viewing raw CSV files)
- GitHub account (to download project files)

No additional programming libraries are required, as all data modeling, calculations, and visualizations are performed within Power BI using DAX.


### 🔗 Data Model
A relationship is created using:
