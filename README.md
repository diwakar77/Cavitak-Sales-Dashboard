# Cavitak – Sales Performance & Profitability Dashboard

### Overview
The **Cavitak Sales Dashboard** is an interactive **Power BI project** designed to visualize sales, cost, and profit data for Cavitak’s electronic product portfolio.  
It helps business stakeholders quickly understand **revenue trends, customer contributions, and category-level profitability** across multiple regions and time periods.

---

## Key Objectives
- Track and analyze **Total Sales, Total Profit, and Total Cost**.
- Identify **Top 5 High-Value Customers**.
- Compare **Sales and Profit per Product**.
- Visualize **Category-wise Revenue Distribution**.
- Provide actionable insights through **dynamic KPIs** and **interactive filters**.

---

## DAX Measures Summary

| Measure | Formula | Purpose |
|----------|----------|----------|
| **Total Sales** | `SUMX('Sales', 'Sales'[Quantity] * 'Sales'[Unit Price])` | Total revenue generated |
| **Total Cost** | `SUMX('Sales', 'Sales'[Quantity] * 'Sales'[Unit Cost])` | Total cost incurred |
| **Total Profit** | `[Total Sales] - [Total Cost]` | Profit earned |
| **Profit Margin %** | `DIVIDE([Total Profit], [Total Sales], 0)` | Profitability ratio |
| **% of Total Sales** | `DIVIDE([Total Sales], CALCULATE([Total Sales], ALL('Customer')), 0)` | Contribution by customer |
| **Customer Rank** | `RANKX(ALL('Customer'[CustomerName]), [Total Sales], , DESC, DENSE)` | Top 5 customers ranking |

---

## Dashboard Pages & Visuals

| Visual | Type | Purpose |
|---------|------|----------|
| **Total Sales by Product** | Bar Chart | Shows which products generate the most revenue |
| **Sales Trend Over Time** | Line Chart | Tracks revenue trends across months |
| **Top 5 Customers by Revenue** | Table | Identifies key customers contributing to overall sales |
| **Category-wise Sales Distribution** | Donut Chart | Displays category contributions (Computers, Accessories, Mobile, Networking) |
| **Profit Analysis – Product Wise** | Matrix Table | Compares Revenue, Cost, and Profit per product |

---

## Technology Stack

- **Power BI Desktop**
- **Microsoft Excel / SharePoint**
- **DAX (Data Analysis Expressions)**
- **Power Query (M language)**
- **Microsoft Fabric (optional integration)**

---

## Insights Derived

- Printers and Laptops contribute the highest revenue (~40% combined).  
- Mobile & Networking categories yield the **strongest profit margins**.  
- Top 5 customers account for **80% of total sales**.  
- Computers dominate category share (~51%).  
- Seasonal patterns identified in monthly revenue trends.

---

## How to Use This Project

### Prerequisites
- Install **Power BI Desktop (latest version)**  
- Clone or download this repository  
- Ensure all files (especially Excel source data) remain in the `data/` folder  

### Open in Power BI
- Open `CAVITAK.pbix`  
- If prompted for data refresh, ensure the Excel path matches the local `data/PowerBI_Test_Data.xlsx`  

### Explore the Dashboard
- Use slicers for **Date** and **City**
- Hover for tooltips on **profit trends** and **customer breakdowns**
- Review insights via KPIs and charts

## 🧾 License

This project is licensed under the **MIT License** — feel free to use, adapt, and share with attribution.

---

## 📧 Author

**👤 Diwakar Vadde**  
Data Analyst | Power BI Developer | Visualization Specialist  
📧 diwakarvadde7755@gmail.com  
🔗 [LinkedIn](https://www.linkedin.com/in/diwakar-vadde-3197a8201)

---

## 🏁 Acknowledgment

Special thanks to **Cavitak Technologies** for providing the dataset and task framework that inspired this Power BI project.

