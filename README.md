# Retail Sales & Performance BI Dashboards 📊📈

This project is a comprehensive Business Intelligence solution built in **Power BI**. It transforms raw transactional data into interactive, executive-level dashboards. The project demonstrates full-stack BI capabilities, including ETL (Extract, Transform, Load) processes, relational data modeling (Star Schema), DAX calculations, and advanced data visualization.

## 👤 Author
* **Name:** German Eduardo Meins Aguila
* **Student ID:** NF1028738

---

## 📂 Project Structure

### Power BI & Visuals
* **`Meins_German_Assn1.pbix`**: The core Power BI Desktop file containing the data model, DAX measures, and interactive reports.
* **`Executive Dashboard.png`**: High-level summary of business KPIs.
* **`Customer Analysis Dashboard.png`**: Deep dive into customer demographics and behavior.
* **`Product performance Dashboard.png`**: Analysis of product categories and profitability.

### Datasets (Star Schema)
The data model is built using a classic **Star Schema**, ensuring optimized query performance and accurate filtering:
* **Fact Table:** `FactOrders.csv` (Contains transactional metrics like Sales, Quantity, Discount, and Profit).
* **Dimension Tables:** * `DimCustomer.csv` (Customer segments and geography).
  * `DimDate.csv` (Time intelligence bridging).
  * `DimProduct.csv` (Product categories and sub-categories).
  * `DimRegion.csv` (Regional mappings).

---

## 🚀 Key Dashboards & Insights

### 1. Executive Dashboard
Designed for C-level stakeholders to get a quick pulse on business health.
* Tracks overall KPIs: Total Sales, Total Profit, and Total Orders.
* Displays time-series trends to identify seasonal peaks and overall growth.
* *(Include your screenshot here in GitLab by uploading it to the repo)*:
  `![Executive Dashboard](catches/Executive%20Dashboard.png)`

### 2. Customer Analysis Dashboard
Focuses on who is buying and where they are located.
* Segments customers by type (Consumer, Corporate, Home Office).
* Analyzes geographical profitability and sales distribution across regions.
* Highlights top-performing customers for targeted marketing.
* *(Include your screenshot here in GitLab by uploading it to the repo)*:
  `![Customer Analysis Dashboard](catches/Customer%20Analysis%20Dashboard.png)`

### 3. Product Performance Dashboard
Drills down into inventory and catalog success.
* Evaluates Sales and Profit margins by Category and Sub-Category.
* Identifies best-selling products and loss leaders.
* Helps in inventory planning and promotional strategies.
* *(Include your screenshot here in GitLab by uploading it to the repo)*:
  `!![Product Performance Dashboard](catches/Product%20performance%20Dashboard.png)`

---

## 📋 Requirements & Setup

To view and interact with this project:

1. Download and install [Microsoft Power BI Desktop](https://powerbi.microsoft.com/desktop/) (Free).
2. Clone this repository to your local machine:
   ```bash
   git clone <your-gitlab-repository-url>