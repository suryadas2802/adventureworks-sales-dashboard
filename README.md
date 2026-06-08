# AdventureWorks Sales Dashboard — Power BI

**Can a single dashboard replace five separate reporting requests?**

![MIT License](https://img.shields.io/badge/license-MIT-blue.svg)
![Power BI](https://img.shields.io/badge/Built%20with-Power%20BI-F2C811?logo=powerbi&logoColor=black)

![Dashboard Preview](assets/screenshots/exec_tab.png)

---

## 📌 Table of Contents

1. [Overview](#overview)
2. [Problem Statement](#problem-statement)
3. [The Data](#dataset)
4. [Tools and Technologies](#tools-and-technologies)
5. [Methods](#methods)
6. [Key Features](#key-features)
7. [Dashboard Pages](#dashboard-pages)
8. [How to Run This Project](#how-to-run-this-project)
9. [Results & Conclusion](#results--conclusion)
10. [Future Work](#future-work)
11. [Author & Contact](#author--contact)

---

## Overview

AdventureWorks Cycles is a global manufacturer and retailer of bicycles and accessories. Leadership needed a single source of truth across sales, product performance, and customer behaviour — without opening five separate reports or waiting on the analytics team.

This project delivers a fully interactive Power BI dashboard across four purpose-built pages: an executive summary, a geographic sales map, a product-level drillthrough, and a customer analytics view. Every KPI is calculated in DAX, every page is connected, and every insight is one click away.

---

## Problem Statement

Sales, product, and customer data existed in separate systems. No one had a consolidated view of:

- Whether revenue and orders were trending up or down month-on-month
- Which product categories and individual products were driving or dragging performance
- Where in the world orders were coming from
- Which customers were most valuable and what they had in common

The dashboard was structured to answer these questions across four stakeholder views:

| Stakeholder | Question |
|---|---|
| Executive | How is the business performing overall this month vs last? |
| Sales Manager | Where are orders and revenue coming from geographically? |
| Product Manager | Is a specific product hitting its revenue, profit, and order targets? |
| Marketing / CRM | Who are the top customers, and what do they look like demographically? |

---

## Dataset

**Source:** AdventureWorks sample dataset (Microsoft)  
**Scope:** Multi-year transactional sales data across customers, products, and territories

| Table | Description |
|---|---|
| `Calendar Lookup` | Date dimension — year, month, start of week/month |
| `Territory Lookup` | Geographic dimension — country, continent |
| `Product Lookup` | Product dimension — name, subcategory, category |
| `Product Categories Lookup` | Category hierarchy |
| `Product Subcategories Lookup` | Subcategory hierarchy |
| `Customer Lookup` | Customer attributes — full name, occupation, income level |
| `Measure Table` | All calculated DAX measures |
| `Price Adjustment (%)` | What-if parameter for scenario modelling |
| `Product Metric Selection` | Field parameter for dynamic product metric switching |
| `Customer Metric Selection` | Field parameter for dynamic customer metric switching |

---

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Power BI Desktop | Primary development environment |
| Power Query | Data import, cleaning, and transformation |
| DAX | All calculated measures and KPIs |
| What-if Parameters | Profit scenario modelling on Product Detail page |
| Field Parameters | Dynamic metric switching on Product and Customer pages |
| Drillthrough | Navigation from Exec Dashboard to Product Detail |
| Custom Tooltips | Richer context on category-level chart hover |

---

## Methods

1. **Data modelling** — built a star schema in Power BI with `Calendar Lookup`, `Territory Lookup`, `Product Lookup`, and `Customer Lookup` as dimension tables, connected to a central fact table via appropriate keys
2. **DAX measures** — created all metrics in a dedicated `Measure Table` to keep the model clean; measures include total revenue, total orders, total profit, return rate, previous-month comparisons, average revenue per customer, and target gap calculations
3. **What-if scenario** — added a `Price Adjustment (%)` parameter so stakeholders can model the profit impact of a price change without touching the data
4. **Dynamic metrics** — implemented field parameters for both the Product Detail and Customer Detail pages so users can switch the chart axis between different KPIs without navigating away
5. **Navigation** — built a custom navigation panel with icon buttons to move between pages cleanly; drillthrough set up from the Exec Dashboard product table to the Product Detail page
6. **Custom tooltip** — designed a category-level tooltip page that surfaces richer breakdown data on hover without cluttering the main visuals

---

## Key Features

**Executive KPI strip with MoM tracking**
Three KPI cards — Total Revenue, Total Orders, Total Returns — each showing the current month value alongside the previous month figure. Direction and magnitude are visible at a glance.

**Revenue trend line with cross-filter**
A monthly revenue line chart that filters the rest of the Exec Dashboard when a data point is selected. Breakdowns by year, country, and subcategory are available via legend and slicers.

**Orders by category bar chart**
Horizontal bar chart showing order volume across product categories. Clicking a category cross-filters the product pivot table below it.

**Product pivot table with return rate**
A matrix showing each product's total orders, revenue, and return rate side by side — the fastest way to identify which products are both popular and problematic.

**Geographic map page**
An ArcGIS/filled map showing total orders by country with a continent slicer. Identifies which regions are over- or under-performing.

**Product Detail drillthrough with targets**
A dedicated drillthrough page reachable from any product name. Shows three gauge visuals — revenue vs target, profit vs target, orders vs target — alongside a weekly profit trend line and a price adjustment scenario tool.

**Customer Detail analytics**
Tracks total customers and average revenue per customer over time. Two donut charts break down orders by occupation and income level. A searchable top-customers table ranks individuals by revenue.

---

## Dashboard Pages

### 1. Exec Dashboard
The business overview. KPI cards, MoM indicators, a revenue trend line, orders by category, and a product-level matrix. Slicers for year and continent filter the full page simultaneously.

### 2. Map
Geographic view of total orders by country. Continent slicer on the left panel. Use this to identify regional sales concentration or growth opportunities.

### 3. Product Detail *(Drillthrough)*
Reached by right-clicking any product name on the Exec Dashboard and selecting Drillthrough. Shows revenue, profit, and order gauges against monthly targets, a weekly profit line, and a price adjustment parameter to model margin impact.

### 4. Customer Detail
Customer-level analytics. Line chart tracks unique customers and revenue per customer over time. Donut charts segment orders by occupation and income level. Table ranks top customers by total revenue with drill-in cards for the selected customer.

---

## How to Run This Project

1. Clone or download the repository
2. Open `adventureworks_sales_dashboard.pbix` in Power BI Desktop
3. If prompted to connect to a data source, update the file path to match your local copy of the AdventureWorks dataset
4. Use the navigation panel on the left of each page to move between Exec Dashboard, Map, Product Detail, and Customer Detail
5. On the Exec Dashboard, right-click any product name in the matrix and select **Drillthrough → Product Detail** to open the product-level view
6. On the Product Detail page, drag the **Price Adjustment (%)** slider to model the impact of a price change on adjusted profit

> Requires Power BI Desktop (free). Download at [powerbi.microsoft.com](https://powerbi.microsoft.com).

---

## Results & Conclusion

The dashboard consolidates what previously required multiple reports and manual data pulls into a single file any stakeholder can navigate independently.

| Page | What it answers |
|---|---|
| Exec Dashboard | Is the business growing or declining this month? Which products and categories are driving it? |
| Map | Where in the world are orders coming from? |
| Product Detail | Is this specific product hitting its targets? What happens to profit if the price changes? |
| Customer Detail | Who are the best customers? What do high-value customers look like demographically? |

The what-if parameter on the Product Detail page goes a step further — it turns a read-only report into a lightweight decision support tool that any product manager can use without a data team in the room.

---

## Future Work

- Connect to a live AdventureWorks SQL database so the dashboard refreshes automatically rather than from a static file
- Add a Returns analysis page to investigate whether high return rates are concentrated in specific products, customers, or geographies
- Build forecasting visuals using Power BI's built-in analytics pane to project forward revenue and order trends
- Add row-level security so regional sales managers only see data for their own territories

---

## Author & Contact

Built by **Surya Das**

[LinkedIn](https://linkedin.com/in/yourprofile) · [Portfolio](https://yourportfolio.com) · [GitHub](https://github.com/yourusername)

---

*Dataset: AdventureWorks sample data (Microsoft) · Portfolio use only · [MIT License](LICENSE)*
