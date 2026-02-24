# 📊 Sales Data Analysis – Power BI Project

**Author:** Mousumi Paul  
**Tool:** Microsoft Power BI  
**Dataset:** Store Sales Data (2020–2024)

---

## 📁 Project Structure

```
PowerBI-Sales-Analysis/
│
├── Sales_Data_Analysis.pbit        # Power BI Template file (open in Power BI Desktop)
│
├── data/
│   └── Store_Data.xlsx             # Source dataset
│
├── docs/
│   └── Power_BI_Project_1_Requirements.pptx  # Project requirements
│
├── screenshots/
│   ├── 01_Dashboard_Overview.png       # Main dashboard: Sales trends, Profit vs Net Sales, City-wise sales
│   ├── 02_Top_Bottom_Products.png      # Top & Bottom 5 products by Sales, Quantity, and Profit
│   ├── 03_Period_Comparison.png        # Period comparison with dual date filters (bar charts)
│   ├── 04_Sales_Profit_Comparison.png  # Side-by-side period comparison (bullet charts)
│   └── 05_Data_Table.png              # Detailed data table with slicers
│
└── README.md
```

---

## 📌 Project Overview

This Power BI report analyzes retail store sales data from **2020 to 2024** across multiple Indian cities. It provides interactive dashboards for performance monitoring, product analysis, and period-over-period comparison.

---

## 📊 Dashboard Pages

### Page 1 – Main Dashboard
- **Profit vs Net Sales** – Scatter plot showing correlation
- **Average Discount by Promotion Categories** – Bar chart (Weekend Flash Sale, Clearance Sale, Summer Sale, etc.)
- **Sales Trends by Period** – Area/bar chart showing daily sales from 2020–2024
- **Sales by City** – Line chart ranking cities (Bhopal leads, Bangalore lowest)
- **Number of Orders** – KPI card showing **3,510 orders**

### Page 2 – Product Performance
- **Top 5 Products by Sales** – Apple iPhone 14 (21.4M), MacBook Air, Sony Bravia TV, etc.
- **Bottom 5 Products by Sales** – Tupperware Lunch Box, L'Oreal Shampoo, etc.
- **Top/Bottom 5 by Quantity Sold**
- **Top/Bottom 5 by Profit**

### Page 3 – Period Comparison (Clustered Bar)
- Dual date slicers for comparing two custom time periods
- Side-by-side bars for **Total Sales**, **Total Profit**, **Total Quantity Sold**

### Page 4 – Period Comparison (Bullet Chart)
- Two independent date filters (Date Filter 1 & Date Filter 2)
- Orange vs Pink bullet charts for easy comparison of Sales, Profit, and Quantity

### Page 5 – Data Table
- Full transaction-level table with columns: CustomerID, PromotionID, Product ID, Date, Discount, Net Sales, Price per unit, Profit, Total Sales, Units
- Slicers: **Date**, **Customer Name**, **Product Name**, **Promotion Name**

---

## 🔑 Key Metrics (Full Date Range: Jan 2020 – Dec 2024)

| Metric | Value |
|--------|-------|
| Total Sales | ~122M |
| Total Profit | ~12.2M |
| Total Quantity Sold | ~7.1K |
| Number of Orders | 3,510 |
| Top Product | Apple iPhone 14 (₹21.4M) |
| Top City | Bhopal (~15M sales) |

---

## 🚀 How to Use

1. **Clone this repository**
   ```bash
   git clone https://github.com/<your-username>/PowerBI-Sales-Analysis.git
   ```

2. **Open the template** – Double-click `Sales_Data_Analysis.pbit` in Power BI Desktop.

3. **Load the data** – When prompted, point Power BI to `data/Store_Data.xlsx`.

4. **Explore the dashboards** – Use the date slicers and filters to analyze different time periods, products, and cities.

---

## 🛠 Requirements

- Microsoft Power BI Desktop (free download from [Microsoft](https://powerbi.microsoft.com/desktop/))
- The `.pbit` template file + `Store_Data.xlsx` data file

---

## 📂 Data Description (`Store_Data.xlsx`)

| Column | Description |
|--------|-------------|
| CustomerID | Unique customer identifier |
| PromotionID | Promotion applied (PR001–PR004 or 0 for none) |
| Product ID | Product code (P001–P030) |
| Date | Transaction date |
| Discount | Discount amount in ₹ |
| Discount Percentage | Discount % applied |
| Net Sales | Revenue after discount |
| Price per unit | Unit selling price |
| Profit | Profit per transaction |
| Total Sales | Gross sales before discount |
| Units | Quantity sold |

---

## 📸 Screenshots

### Main Dashboard
![Dashboard Overview](screenshots/01_Dashboard_Overview.png)

### Product Performance
![Top & Bottom Products](screenshots/02_Top_Bottom_Products.png)

### Period Comparison
![Period Comparison](screenshots/03_Period_Comparison.png)

### Sales vs Profit Comparison
![Sales Profit Comparison](screenshots/04_Sales_Profit_Comparison.png)

### Data Table
![Data Table](screenshots/05_Data_Table.png)

---

## 📄 License

This project is for educational/portfolio purposes.

---

*Created by Mousumi Paul*
