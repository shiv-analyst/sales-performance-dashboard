# Sales Performance Dashboard (Excel)

An interactive sales dashboard built in Excel to track revenue performance across regions, product categories, and time periods using Pivot Tables, Pivot Charts, and Slicers.

![Dashboard Overview](screenshots/dashboard_overview.jpg)

## Overview

This project takes raw transaction-level sales data and turns it into a one-page executive dashboard, the kind a sales manager could glance at to answer "how are we doing, and where" without opening a single pivot table manually.

**Dataset:** 60 transactions across 12 months (Jan–Dec), covering 4 regions (North, South, East, West), 5 product categories (Electronics, Clothing, Furniture, Food, Stationery), and 8 customers.

## Key Features

- **KPI Cards** — Total Revenue (₹5,41,920), Total Transactions (60), Best-Performing Category, and Best Month, calculated dynamically from the underlying data
- **Pivot Tables** — Revenue broken down by Category, Region, Month, and Customer
- **Interactive Charts** — Revenue by Category and Revenue by Month, built directly off Pivot Tables so they update automatically when the source data changes
- **Slicers** — One-click filtering across all visuals
- **Three-sheet structure**:
  - `Data` — raw transaction log (Order ID, Month, Region, Category, Customer, Units Sold, Unit Price, Revenue)
  - `Analysis` — Pivot Table breakdowns by Category, Region, Month, and Customer
  - `Dashboard` — the consolidated visual summary

## Key Insights

- **Electronics** is the dominant category, contributing ₹4,02,500 (~74%) of total revenue despite being only 1 of 5 categories
- **West** is the top-performing region by revenue (₹1,63,700), followed closely by South
- **December** was the best month (₹67,640), while **January** was the weakest (₹27,560) — suggesting a seasonal ramp-up through the year
- **Anita** was the highest-revenue customer (₹1,05,030)

## Tools Used

- Microsoft Excel (Pivot Tables, Pivot Charts, Slicers, KPI formulas)

## File

- `Sales_Dashboard.xlsx` — the complete workbook (Data, Analysis, and Dashboard sheets)

## What I'd Add Next

- Year-over-year comparison once more periods of data are available
- A profit margin view (currently revenue-only; would need cost data per transaction)
- A DAX/Power BI version for a more interactive, web-shareable dashboard
