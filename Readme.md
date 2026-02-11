# Weekly Sales Dashboard for Departmental Stores

## 📌 Overview
This project focuses on building a **weekly sales dashboard** for a chain of departmental stores. The CEO, Sumera, required a simple, mobile-friendly, and insightful dashboard to track store and department performance every week.  

The dashboard helps monitor weekly sales trends, compare performance to the same week last year, calculate Year-to-Date (YTD) values, and track manager commissions.

---

## 🎯 Objectives
- Provide a **clear and concise view** of weekly sales by store and department  
- Compare current week sales to the **same week last year** using growth indices  
- Calculate **Year-to-Date (YTD) sales** and **YTD commissions** for managers  
- Identify **top-performing and underperforming stores/departments**  
- Deliver a **mobile-friendly dashboard** suitable for the CEO and management  

---

## ⚙️ Methodology

### 1. Data Organization
- Data is received weekly from POS systems in CSV/Excel format  
- Created a **star schema**:  
  - **Date dimension**: Week number, year, week start/end  
  - **Store dimension**: Store ID, name, manager  
  - **Department dimension**: Department ID, name  
  - **Fact table**: Weekly sales and transactions  

### 2. Key Calculations
- **Weekly Growth Index:**  
  `Index = Current Week Sales / Previous Year Week Sales * 100`  
  - >100 indicates growth (shown in green)  
- **YTD Sales:** Cumulative sales for the year up to the current week  
- **Top/Bottom Stores and Departments:** Based on total weekly sales  
- **Manager Commissions:** 0.5% of weekly sales for top 5 stores  

### 3. Dashboard Design
- Simple and uncluttered layout  
- Focus on **big numbers and key metrics**  
- Mobile-friendly design for easy CEO access  
- Visualizations include:  
  - Top 10 stores and departments  
  - Worst-performing units  
  - Weekly and YTD growth indices  
  - Manager commission tracking  

### 4. Weekly Refresh Process
- New weekly data is received and replaced in the Power BI dataset  
- Calculations and visuals **update automatically**  
- Estimated refresh time: a few minutes per week  
- Recommendation: Consider implementing a **centralized data pipeline** for faster and more reliable updates  

---

## 📊 Impact
- Enables **strategic decision-making** by providing weekly and YTD performance insights  
- Identifies top-performing stores and departments for targeted rewards  
- Automates **commission calculation** for managers of top stores  
- Provides **CEO-friendly dashboard** with simple design and mobile access  

---

## 🛠 Tools Used
- **Power BI**: Dashboard creation and visualization  
- **Excel / CSV**: Source data files  
- **Business Intelligence Concepts**: Star schema, indices, YTD calculations  
