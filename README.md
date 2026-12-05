# pr_2_powerbi_gr13184
# 🛍️ Myntra Sales Analytics Dashboard
### Interactive E-Commerce Sales Analysis Using Microsoft Power BI

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Data Analytics](https://img.shields.io/badge/Data%20Analytics-E--Commerce-blue?style=for-the-badge)
![Business Intelligence](https://img.shields.io/badge/Business-Intelligence-purple?style=for-the-badge)
![Project Status](https://img.shields.io/badge/Project-Completed-success?style=for-the-badge)

---

# 📌 1. Project Overview

The **Myntra Sales Analytics Dashboard** is an interactive Business Intelligence project developed using Microsoft Power BI.

The project focuses on analysing e-commerce sales performance through interactive dashboards, key performance indicators (KPIs), data visualization, and business intelligence techniques.

E-commerce platforms generate large volumes of transactional data, including customer orders, product categories, brands, geographical information, and revenue records.

Analysing this information is essential for understanding sales performance, identifying popular product categories, evaluating brand performance, and monitoring geographical sales distribution.

This project transforms sales-related data into meaningful business insights through an interactive Power BI dashboard designed with a Myntra-inspired visual theme.

The dashboard provides an overview of important sales metrics and allows users to explore order distribution across brands, product categories, and city tiers.

The report contains two pages and incorporates interactive navigation, slicers, KPI cards, and multiple visualizations.

## 🎯 Project Objectives

- Analyse overall e-commerce sales performance.
- Monitor total orders and revenue.
- Understand order distribution across product categories.
- Compare sales performance across different brands.
- Analyse geographical order distribution by city tier.
- Provide interactive filtering capabilities.
- Develop a visually appealing sales analytics dashboard.
- Support data-driven business decisions.
- Demonstrate practical Business Intelligence skills using Power BI.

---

# 🛠️ 2. Technology Stack

| Technology | Purpose |
|---|---|
| Microsoft Power BI Desktop | Dashboard development and visualization |
| Power Query Editor | Data cleaning and transformation |
| DAX | KPI calculations and analytical measures |
| CSV / Excel | Dataset input and storage |
| Data Modelling | Organizing and connecting datasets |
| JSON Theme | Dashboard styling and colour customization |
| GitHub | Project documentation and version control |

---

# 📂 3. Dataset Description

The project uses e-commerce sales data to analyse orders, revenue, product categories, brands, and geographical distribution.

The dataset provides the foundation for evaluating sales performance through different business dimensions.

### Main Analytical Dimensions

**1. Brand**

Used to analyse order distribution across different brands.

Brands visible in the dashboard include:

- Nike
- HRX
- H&M
- Levis
- Puma
- Adidas

**2. Category**

Used to analyse product-category-wise order distribution.

Categories visible in the dashboard include:

- School Shoes
- Jeans
- T-Shirts
- Heels
- Dresses

**3. City Tier**

Used to understand geographical order distribution across different city tiers.

The dashboard provides a comparison of orders across city-tier categories.

**4. Sales and Orders**

Used to calculate important business indicators such as total orders and total revenue.

---

# 📊 4. Dashboard Architecture

The Power BI report is organized into two report pages.

The dashboard uses a Myntra-inspired visual theme with a customized sidebar, navigation icons, KPI cards, slicers, and interactive charts.

### Dashboard Pages

| Page | Description |
|---|---|
| Page 1 | Sales Overview |
| Page 2 | Additional Sales Analysis |

The report includes sidebar navigation for switching between the two pages.

A separate Filter navigation option is also provided in the sidebar design.

---

# 📈 5. Page 1 – Sales Overview

## Objective

The Sales Overview page provides a consolidated view of the e-commerce sales performance.

It helps users monitor important sales indicators and understand order distribution across product categories, brands, and geographical segments.

## Key Performance Indicators (KPIs)

### 1. Total Orders

**Displayed Value: 177,820**

Represents the total number of orders recorded in the sales dataset.

This KPI provides an overview of the overall order volume.

**Business Value:**
- Monitor overall order activity.
- Understand sales volume.
- Evaluate order distribution.
- Track business performance.

### 2. Total Revenue

**Displayed Value: 27.19K**

Represents the revenue indicator displayed in the dashboard.

This KPI provides a quick overview of the revenue generated through sales transactions.

**Business Value:**
- Monitor revenue performance.
- Understand overall sales generation.
- Support revenue analysis.
- Evaluate business growth.

---

# 🎛️ 6. Interactive Slicers

The Sales Overview page contains three major slicers.

### 1. Brand Slicer

Allows users to filter the dashboard based on individual brands.

This helps compare sales and order performance across different brands.

### 2. Category Slicer

Allows users to filter sales information based on product categories.

This helps users analyse the performance of specific product segments.

### 3. City Tier Slicer

Allows users to filter sales information according to geographical city-tier categories.

This supports geographical sales analysis.

### Benefits of Interactive Slicers

- Dynamic filtering of dashboard visuals.
- Brand-specific sales analysis.
- Category-level comparison.
- Geographical sales exploration.
- Improved dashboard interactivity.
- Better analytical flexibility.

---

# 📊 7. Sales Visualizations

The Sales Overview page contains multiple visualizations to represent e-commerce performance.

## 1. Order Distribution by City Tier

**Chart Type:** Doughnut Chart

This visualization represents the distribution of orders across different city tiers.

It helps understand how orders are distributed geographically.

### Analytical Purpose

- Compare order distribution across city tiers.
- Identify geographical sales patterns.
- Understand the contribution of different city categories.
- Support location-based business analysis.

## 2. Orders by Category

**Chart Type:** Clustered Column Chart

This visualization compares the number of orders across different product categories.

Categories visible in the chart include:

- School Shoes
- Jeans
- T-Shirts
- Heels
- Dresses

### Analytical Purpose

- Identify popular product categories.
- Compare order volumes.
- Understand product demand.
- Evaluate category-level performance.

### Business Value

This visualization helps identify product categories that contribute significantly to overall order volume.

## 3. Order by Brand

**Chart Type:** Horizontal Bar Chart

This visualization compares order distribution across different brands.

Brands visible in the dashboard include:

- Nike
- HRX
- H&M
- Levis
- Puma
- Adidas

### Analytical Purpose

- Compare brand-level order volumes.
- Identify brands with higher order activity.
- Understand customer purchasing patterns.
- Evaluate brand performance.

### Business Value

This chart helps businesses understand brand-level demand and identify important contributors to order volume.

---

# 🎨 8. Dashboard UI and Theme Design

The dashboard uses a Myntra-inspired interface designed to create a professional e-commerce analytics experience.

The design focuses on consistency, readability, navigation, and visual hierarchy.

## Design Elements

### 1. Custom Header

The top navigation area contains:

- Myntra branding.
- Sales Overview title.
- Dashboard icon.
- Date information.

### 2. Custom Sidebar

The left sidebar provides navigation between report sections.

It includes:

- Page 1 navigation.
- Page 2 navigation.
- Filter navigation.

### 3. KPI Cards

The dashboard uses specially designed KPI cards to display:

- Total Orders.
- Total Revenue.

Custom icons are used to improve the visual presentation of important business metrics.

### 4. Interactive Slicers

The dashboard includes brand, category, and city-tier slicers.

### 5. Visual Consistency

The report maintains a consistent design through:

- Coordinated colours.
- Structured chart placement.
- Consistent typography.
- Custom visual backgrounds.
- Organized layout.
- Navigation elements.

---

# 🧮 9. DAX and Analytical Calculations

DAX (Data Analysis Expressions) is used in Power BI to create measures and calculate important business indicators.

The dashboard uses analytical calculations to support sales and order analysis.

### Example DAX Measures

**Total Orders**

```dax
Total Orders =
COUNTROWS('Sales')
```

**Total Revenue**

```dax
Total Revenue =
SUM('Sales'[Revenue])
```

**Brand-wise Orders**

```dax
Brand Orders =
COUNTROWS('Sales')
```

**Category-wise Orders**

```dax
Category Orders =
COUNTROWS('Sales')
```

**Average Order Value**

```dax
Average Order Value =
DIVIDE(
    [Total Revenue],
    [Total Orders],
    0
)
```

*Note: These are example calculations. Replace the table and column references with the actual names used in the final Power BI model. The exact order-counting logic should also reflect whether the dataset contains one row per order or multiple rows per order.*

---

# 🏗️ 10. Data Modelling

Data modelling is an important part of developing an interactive Power BI dashboard.

The data model organizes sales information to support calculations, filtering, and visual analysis.

### Main Analytical Dimensions

- Brand
- Product Category
- City Tier
- Orders
- Revenue

### Benefits of Data Modelling

- Organizes sales-related information.
- Supports interactive filtering.
- Enables category-level analysis.
- Improves analytical consistency.
- Supports business KPI calculations.
- Provides a foundation for interactive reporting.

The final table relationships and cardinalities can be reviewed in Power BI Model View.

---

# 🎛️ 11. Dashboard Interactivity

The dashboard provides multiple interactive features.

### Page Navigation

The custom sidebar allows users to navigate between Page 1 and Page 2.

### Brand Filtering

Users can select specific brands to explore related sales information.

### Category Filtering

Users can select product categories to analyse category-level performance.

### City Tier Filtering

Users can explore order distribution across different geographical categories.

### Cross-Visual Interaction

Selecting categories or brands can filter or highlight other visuals according to the configured visual interactions.

### Dynamic KPI Updates

KPI cards respond to the selected filters when their underlying measures and visual interactions are configured accordingly.

---

# 💼 12. Business Applications

The dashboard can support multiple e-commerce business activities.

### Sales Performance Monitoring

Track order volume and revenue to understand overall business performance.

### Product Category Analysis

Identify categories with higher order activity and understand product demand.

### Brand Performance Analysis

Compare brands and evaluate their contribution to order volume.

### Geographical Analysis

Understand order distribution across city tiers.

### Business Planning

Use sales indicators to support inventory planning, category management, and business strategy.

### Decision-Making

Provide management with a visual summary of important sales indicators.

---

# 📁 13. Project Folder Structure

The recommended GitHub repository structure is:

```text
Myntra-Sales-Analytics-Dashboard/
│
├── README.md
│
├── Dashboard/
│   └── Myntra_Sales_Dashboard.pbix
│
├── Dataset/
│   └── Sales.csv
│
├── Theme/
│   └── Myntra.json
│
├── Screenshots/
│   ├── Sales_Overview.png
│   └── Sales_Analysis.png
│
└── Documentation/
    ├── DAX_Measures.md
    └── Data_Model.png
```

*This is a recommended structure. Update the file and folder names according to the actual files in your repository.*

---

# ⚙️ 14. How to Run the Project

Follow these steps to explore the dashboard.

### Prerequisites

- Microsoft Power BI Desktop.
- Sales dataset files.
- GitHub account for repository access.

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Open the Project Folder

Navigate to the downloaded repository.

### Step 3: Open the Power BI File

Open the `.pbix` file using Microsoft Power BI Desktop.

### Step 4: Configure Data Sources

If the original dataset paths are unavailable, update the file locations through:

Home → Transform Data → Data Source Settings.

### Step 5: Refresh the Dataset

Select Refresh to load the available sales data.

### Step 6: Explore the Dashboard

Use the sidebar navigation to switch between pages.

Apply Brand, Category, and City Tier slicers to explore the sales information.

---

# 🧠 15. Skills Demonstrated

This project demonstrates practical knowledge of Business Intelligence and Data Analytics.

### Power BI

- Dashboard development.
- Interactive reporting.
- KPI cards.
- Data visualization.
- Slicers and filters.
- Page navigation.
- Cross-visual interactions.

### DAX

- Aggregation functions.
- SUM.
- COUNTROWS.
- DIVIDE.
- KPI development.
- Analytical measures.

### Power Query

- Data import.
- Data preparation.
- Data transformation.
- Column management.
- Data type handling.

### Business Intelligence

- E-commerce analytics.
- Sales performance monitoring.
- Brand analysis.
- Category analysis.
- Geographical analysis.
- Business decision support.

### Dashboard UI Design

- Custom sidebar design.
- Header design.
- Icon integration.
- Theme customization.
- Visual formatting.
- Consistent dashboard layout.

---

# 🚀 16. Future Enhancements

Potential improvements for future versions include:

- Monthly and yearly sales trend analysis.
- Revenue comparison across brands.
- Category-wise revenue analysis.
- Customer segmentation.
- Average order value analysis.
- Sales forecasting.
- Product demand prediction.
- Profitability analysis.
- Customer purchase behaviour analysis.
- Integration with live e-commerce databases.
- Automated sales reporting.

---

# 📌 17. Project Outcomes

The Myntra Sales Analytics Dashboard demonstrates how Power BI can transform e-commerce sales data into an interactive Business Intelligence solution.

By combining KPI monitoring, brand analysis, category analysis, geographical order distribution, and interactive filtering, the dashboard provides a structured approach to understanding sales performance.

The project demonstrates the practical application of data modelling, DAX, Power Query, and visualization techniques in the e-commerce domain.

It also highlights the importance of dashboard design and interactive reporting in making business data easier to understand.

---

# 👩‍💻 18. Author

**Project Title:** Myntra Sales Analytics Dashboard

**Domain:** E-Commerce Analytics | Business Intelligence | Data Analytics

**Technology Stack:** Microsoft Power BI, DAX, Power Query, CSV, JSON Theme

**Project Type:** Interactive Sales Analytics Dashboard

Developed as a practical Business Intelligence project to demonstrate the use of data analytics and visualization in e-commerce sales management.

---

⭐ If you find this project useful, consider giving the repository a star!
