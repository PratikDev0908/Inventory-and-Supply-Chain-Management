# 📦 Inventory and Supply Chain Management Analysis | Power BI

An end-to-end **Business Intelligence and Data Analytics project** focused on analyzing inventory performance, warehouse utilization, transportation costs, sales trends, and supply chain operations using Microsoft Power BI.

The project transforms operational supply chain data into meaningful insights through interactive visualizations and key performance indicators (KPIs), helping businesses monitor inventory efficiency and evaluate operational performance.

## 📊 Dashboard Preview

![Inventory and Supply Chain Dashboard](images/dashboard-preview.png)

## 🎯 Project Objectives

- Analyze inventory levels and warehouse utilization to understand storage efficiency.
- Evaluate inventory turnover and days sales of inventory to assess stock management.
- Monitor transportation costs across different regions and product categories.
- Analyze sales trends over time to understand business performance.
- Evaluate average supplier lead times across product categories.
- Track backorders and order fulfillment status to identify potential operational issues.
- Provide an interactive dashboard to support data-driven inventory and supply chain decisions.

## 📁 Dataset Overview

The project uses an operational supply chain dataset containing **1,200 records and 15 columns**.

The dataset includes information related to:

| Category | Key Attributes |
|---|---|
| Time & Geography | Date, Region |
| Product Information | Category |
| Supplier & Warehouse | Supplier, Warehouse |
| Sales & Inventory | Units Sold, Inventory Level, Average Inventory |
| Logistics | Transportation Cost, Lead Time (Days) |
| Order Management | Order Status, Backorder, Order Accuracy |
| Cost & Capacity | Cost of Goods Sold (COGS), Warehouse Capacity |

**Dataset file:** `Inventory_SupplyChain_Dataset.csv`

## 📈 Key Performance Indicators (KPIs)

The dashboard tracks important operational metrics, including:

- **Warehouse Utilization:** Measures warehouse capacity utilization.
- **Days Sales of Inventory (DSI):** Evaluates how long inventory is held relative to sales.
- **Inventory Turnover:** Measures how efficiently inventory is sold and replenished.

## 📊 Dashboard Features & Analysis

### 1. Inventory & Warehouse Analysis
- Warehouse utilization monitoring through a gauge chart.
- Inventory levels across product categories and regions.
- Inventory turnover and days sales of inventory tracking.

### 2. Sales Performance Analysis
- Year-wise units sold analysis.
- Identification of sales trends over the reporting period.

### 3. Transportation Cost Analysis
- Comparison of transportation costs across regions.
- Category-wise transportation cost evaluation.

### 4. Lead Time Analysis
- Average lead time comparison across product categories.
- Evaluation of differences in lead time between categories.

### 5. Order & Backorder Analysis
- Backorder distribution by order status.
- Comparison of fulfilled, pending, and cancelled orders.

### 6. Interactive Dashboard
The dashboard includes interactive slicers for:
- Region
- Product Category

These filters allow users to explore operational metrics from different business perspectives.

## 🛠️ Tools & Technologies

- **Microsoft Power BI** – Dashboard development and data visualization.
- **Power Query** – Data cleaning and transformation.
- **DAX (Data Analysis Expressions)** – KPI calculations and analytical measures.
- **CSV** – Dataset storage and data source.

## 🔍 Key Business Applications

The analysis can help businesses:

- Monitor inventory utilization and stock efficiency.
- Identify categories and regions with different inventory requirements.
- Evaluate transportation expenditure.
- Monitor sales performance over time.
- Understand lead time variations.
- Track order fulfillment and backorder patterns.

## 📂 Repository Structure

```text
Inventory-and-Supply-Chain-Management/
│
├── Inventory and Supply Chain Management Analysis.pbix
├── Inventory_SupplyChain_Dataset.csv
├── title bar logo.png
├── images/
│   └── dashboard-preview.png
│
└── README.md
```

## 🚀 How to Use This Project

1. Clone this repository:

   ```bash
   git clone https://github.com/PratikDev0908/Inventory-and-Supply-Chain-Management.git
   ```

2. Open the downloaded project folder.

3. Open `Inventory and Supply Chain Management Analysis.pbix` using Microsoft Power BI Desktop.

4. If prompted, configure the dataset source path to the downloaded CSV file.

5. Explore the dashboard using the available Region and Category filters.

## 👨‍💻 Author

**Sarthak Pratik**

B.Tech – Production Engineering  
National Institute of Technology, Agartala

GitHub: [PratikDev0908](https://github.com/PratikDev0908)

---

⭐ If you find this project useful, consider giving the repository a star!
