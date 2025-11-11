# SQL-project_1
# 📘 Customer Churn Analysis in E-Commerce Using MySQL

## 🧩 Project Overview
This project focuses on analyzing customer churn in an e-commerce platform using MySQL.  
It explores transactional and customer data to identify the key factors influencing churn and customer retention.  
The insights help businesses improve customer satisfaction and reduce attrition rates.

---

## 🎯 Objectives
- Analyze customer churn behavior using SQL queries  
- Identify patterns in purchase frequency, satisfaction, and payment methods  
- Find key metrics affecting churn rate  
- Provide actionable insights for customer retention  

---

## 🗂️ Dataset Description
| Table Name | Description |
|-------------|-------------|
| `customers` | Customer details (ID, Name, Tenure, Location, Satisfaction Score) |
| `orders` | Customer purchase information (Order ID, Date, Amount) |
| `products` | Product details (Product ID, Category, Price) |
| `payments` | Payment methods and statuses |
| `churn_data` | Indicates whether a customer has churned or not |

---

## 🧮 Key SQL Tasks
1. Find total number of active vs churned customers  
2. Calculate average order value per customer  
3. Identify most preferred payment methods  
4. Analyze top reasons for churn  
5. Generate churn rate by customer tenure  

**Example SQL Query:**
```sql
SELECT churn, COUNT(customer_id) AS total_customers
FROM churn_data
GROUP BY churn;
```

---

## 📊 Tools Used
- MySQL / SQL Workbench  
- Excel or Power BI (for visualization)  
- GitHub (for version control)

---

## 🚀 Project Outcome
- Identified major churn factors such as low satisfaction and irregular purchase patterns  
- Provided retention-focused insights for business strategy  
- Strengthened understanding of SQL joins, subqueries, and aggregate functions  

---

## 👩‍💻 Author
**FATHIMA C**  
Data Analytics Enthusiast | SQL & Power BI Learner
