# **End-to-End Business Intelligence with Snowflake and Power BI**

<img width="775" height="312" alt="Screenshot 2025-09-06 at 12 31 33 AM" src="https://github.com/user-attachments/assets/c98588f7-df1d-4011-b90c-eb2e383bedf2" />


---

## **Project Overview**
The goal of this project was to build an end-to-end **business intelligence solution** using **Snowflake** as the cloud data warehouse and **Power BI** for dynamic dashboards. The solution provides stakeholders with visibility into **compute costs, user activity, and ETL pipeline performance**, enabling cost optimization and operational excellence.  

---

## **Key Components & Technologies**

### **A. Snowflake Data Modeling**
- Designed and implemented a **star schema** for efficient reporting  
- **Fact Tables:** Query execution times, compute consumption, user access  
- **Dimension Tables:** `dim_user`, `dim_warehouse`, `dim_product`, `dim_time`  
- Used **SQL views and CTEs** to simplify complex logic and prepare data for BI integration  

### **B. Data Transformation**
- Pulled data from **Snowflake** and transformed with **Power Query** in Power BI  
- Applied filtering, renaming, calculated columns, and data type conversions  
- Ensured clean, structured data for downstream reporting  

### **C. Power BI Dashboard Development**
- Connected **Power BI ↔ Snowflake** via native connector (secure, real-time access + refresh)  
- Built dynamic dashboards using **DAX** to track key metrics:  
  - **Snowflake Warehouse Usage:** Compute time, query costs, storage trends  
  - **User Activity:** Session counts, query frequency, most active users  
  - **ETL & Pipeline Monitoring:** Load times, errors, success rates  

---

## **Key Highlights**
- **Successful Integration:** Secure, performant connection between Snowflake & Power BI  
- **Reusable Data Models:** Robust foundation with fact/dim tables & hierarchies for consistent reporting  
- **Cross-Team Insights:** Unified dashboards that improved cost monitoring, user activity tracking, and pipeline reliability  

---

## **Tech Stack**
- **Data Warehouse:** Snowflake, SQL (CTEs, Joins), Star Schema  
- **Business Intelligence:** Power BI, DAX, Power Query  
- **Integration & Analytics:** DirectQuery, Import Mode  
