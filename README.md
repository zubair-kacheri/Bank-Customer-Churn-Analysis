#  Bank Customer Churn Analysis – SQL Project

## Project Overview

Customer churn directly impacts a bank’s revenue and growth.
This SQL project focuses on analyzing customer behavior to identify key factors that influence **customer attrition** using structured query language only.

The project demonstrates strong SQL skills such as filtering, aggregation, case logic, joins, subqueries, and analytical reporting.

---

## Project Objectives

* Calculate overall customer churn rate.
* Identify churn patterns based on:

  * Age groups
  * Credit score ranges
  * Geography
  * Gender
  * Balance category
  * Active membership status
* Segment high-risk customers for churn.

---


##  SQL Analysis Performed

* Total customers & churn rate calculation
* Churn rate by geography, gender, and age group
* Impact of:

  * Credit score range
  * Account balance
  * Active membership
  * Number of products
* Identification of top churn-risk customer segments

---

##  Sample Queries

```sql
-- Overall churn rate
SELECT 
    COUNT(*) AS total_customers,
    SUM(exited) AS churned_customers,
    ROUND(SUM(exited) * 100.0 / COUNT(*), 2) AS churn_rate
FROM bank_churn_data;
```

```sql
-- Churn by geography
SELECT geography,
       COUNT(*) AS total_customers,
       SUM(exited) AS churned_customers,
       ROUND(SUM(exited) * 100.0 / COUNT(*), 2) AS churn_rate
FROM bank_churn_data
GROUP BY geography
ORDER BY churn_rate DESC;
```

---

##  Key Insights

* Inactive customers show the **highest churn probability**.
* Customers with **low credit scores and high balances** churn more frequently.
* Certain regions contribute to the majority of churn.
* Customers with only **one product** are at high risk.

---

## Business Impact

This project helps banking teams:

* Detect high-risk churn segments.
* Improve retention strategies.
* Design better loyalty & engagement programs.

---

##  Tools Used

| Tool                                | Purpose                             |
| ----------------------------------- | ----------------------------------- |
| **MySQL / PostgreSQL**              | Data storage & analysis             |
| **SQL**                             | Querying, transformation, reporting |

---

## Author

**Zubair Kacheri**
SQL Data Analyst | Banking Analytics | Data-Driven Insights

---

⭐ Star the repository if this project helped you learn SQL analytics!
