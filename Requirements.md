# Tableau Dashboard Requirement Document

## 1. Introduction
This document outlines the requirements for the development of **Sales** and **Customer Dashboards** in Tableau. The goal is to provide stakeholders with interactive and dynamic visualizations to analyze performance trends, KPIs, and customer insights, enabling better decision-making.

---

## 2. Sales Dashboard Requirements

### 2.1 KPI Overview
- Display summary metrics for **Total Sales, Profit, and Quantity**.  
- Compare **Current Year vs. Previous Year** values.  
- Use **visual performance indicators** (e.g., up/down arrow or color coding) to highlight positive or negative performance trends.  

### 2.2 Sales Trends
- Show **monthly trends** for Sales, Profit, and Quantity.  
- Compare **Current Year vs. Previous Year** performance.  
- Highlight **months with highest and lowest sales** using conditional formatting or annotations.  

### 2.3 Product Subcategory Comparison
- Compare **Sales and Profits by Product Subcategory**.  
- Show comparison between **Current Year and Previous Year**.  

### 2.4 Weekly Trends
- Present **weekly Sales and Profit data** for the current year.  
- Calculate and display **average weekly values**.  
- Highlight **weeks above and below average** for quick insights.  

---

## 3. Interactivity Requirements

### 3.1 Historical Data Selection
- Allow users to select any year for analysis.  
- Implement using **parameters** for dynamic year selection.  

### 3.2 Dashboard Navigation
- Provide **navigation buttons** to switch between dashboards (e.g., Sales Dashboard ↔ Customer Dashboard).  

### 3.3 Chart as Filter
- Enable **interactivity on charts** so users can filter underlying data by clicking on specific elements (e.g., bar, line, or map sections).  

---

## 4. Data Filter Requirements
- Provide filters for:  
  - **Product information:** Category, Subcategory.  
  - **Location information:** Region, State, City.  

---

## 5. Customer Dashboard Requirements

### 5.1 KPI Overview
- Display:  
  - **Total Customers**  
  - **Sales per Customer**  
  - **Total Orders**  
- Compare **Current Year vs. Previous Year** values.  

### 5.2 Customer Trends
- Present **monthly data trends** for Customers, Sales per Customer, and Orders.  
- Compare **Current Year vs. Previous Year**.  
- Highlight **highest and lowest values**.  

### 5.3 Customer Distribution
- Show distribution of customers based on **number of orders placed**.  
- Visualization format: Histogram or segmented bar chart.  

### 5.4 Top 10 Customers
- Display **Top 10 Customers by Profit**.  
- Include details:  
  - Rank  
  - Number of Orders  
  - Current Sales  
  - Current Profit  
  - Last Order Date  

---

## 6. General Requirements
- Ensure all dashboards follow a **consistent design theme** for ease of navigation and readability.  
- Use **tooltips** to display additional details on hover.  
- Optimize dashboards for **performance** (fast loading and filtering).  
- Design for both **desktop and large-screen presentations**.  
