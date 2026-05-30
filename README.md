# E-Commerce Sales & Customer Lifetime Value (CLV) Relational Database Analytics

> **Professional Data Analyst Portfolio Project** | Relational Database Modeling, Business Analytics & Customer Retention Cohorts.

---

## Project Overview
This project presents an end-to-end data analytics solution on a public e-commerce public dataset containing over 100,000 orders spanning 2016 to 2018. 

As a Senior Data Analyst, this portfolio piece models customer demographics, order transactions, payment methods, and product dimensions in a **MySQL relational database**. It then designs and runs performant SQL queries to isolate critical business operational bottlenecks, marketing conversion parameters, and customer retention metrics.

```
Relational MySQL DB ---> Secure Ingestion (python-dotenv) ---> Python Core Analysis (Pandas) ---> Executive Visualization
```

---

## Business Problems & Objectives Addressed
To enable data-driven business decisions for the e-commerce platform's executive leadership, this analysis resolves three key operational pillars:
1.  **Product Strategy & Revenue Concentration:** Identifying which categories represent disproportionate revenue dependencies and mapping product pricing elasticity.
2.  **Fulfillment & Logistical Bottlenecks:** Pinpointing high average order item counts in remote customer cities and identifying delivery bottlenecks.
3.  **Customer Lifecycle & Lifetime Value (CLV):** Tracking cohort repurchase rates to evaluate acquisition efficiency and calculating moving transaction values.

---

## Relational Database Architecture (ERD)
The analysis joins, queries, and aggregates across five core relational tables inside our MySQL database:

```mermaid
erDiagram
    CUSTOMERS ||--o{ ORDERS : "places (customer_id)"
    ORDERS ||--o{ ORDER_ITEMS : "contains (order_id)"
    ORDERS ||--o{ PAYMENTS : "financed_by (order_id)"
    PRODUCTS ||--o{ ORDER_ITEMS : "categorizes (product_id)"
    
    CUSTOMERS {
        varchar customer_id PK
        varchar customer_unique_id
        varchar customer_city
        varchar customer_state
    }
    ORDERS {
        varchar order_id PK
        varchar customer_id FK
        datetime order_purchase_timestamp
        varchar order_status
    }
    ORDER_ITEMS {
        varchar order_id FK
        varchar product_id FK
        float price
        float freight_value
        varchar seller_id
    }
    PAYMENTS {
        varchar order_id FK
        int payment_installments
        float payment_value
        varchar payment_type
    }
    PRODUCTS {
        varchar product_id PK
        varchar product_category
    }
```

---

## Project Ingestion & Analysis Pipeline
1.  **Data Quality & Loading:** Raw transactional files (`customers.csv`, `orders.csv`, etc.) are securely read, DQA checked, and loaded into local MySQL schemas via a robust Python ingestion script (`csv_to_sql.py`).
2.  **Environment Security:** Following industry standard practices, all database connection credentials are fully parameterized and parsed using `load_dotenv` and a local `.env` file (no hardcoded passwords).
3.  **Analytical Ingestion:** The Jupyter Notebook connects to the local database securely to run 15 specialized business queries ranging from Basic to Advanced.

---

## Key Business Insights

### 1. High-Value Revenue Categories
*   **Insight:** Bed Table Bath, Health Beauty, and Computer Accessories dominate total revenue, generating over **30.9%** of cumulative platform sales.
*   **Actionable Rec:** Secure exclusive partnerships with leading sellers in these top-tier categories to avoid stockout churn while cross-selling high-margin accessory items to these cohorts.

### 2. Crucial Fin-Tech Installment Availability
*   **Insight:** Over **99.9%** of transaction volume utilizes installment plans, indicating that flexible financing options are a mandatory checkout conversion driver.
*   **Actionable Rec:** Maintain strong integrations with fintech payment providers and launch targeted promotional zero-interest credit campaigns during low-volume seasons.

### 3. Logistical & Regional Bottlenecks
*   **Insight:** Buyers are heavily concentrated in São Paulo (SP) and Rio de Janeiro (RJ). However, outer, more remote regions show much higher average products per order, as remote buyers consolidate carts to offset freight shipping fees.
*   **Actionable Rec:** Establish regional fulfillment centers closer to high-volume metropolitan markets to enable lower shipping rates and next-day free delivery.

### 4. Cohort Churn & Churn Velocity
*   **Insight:** Customer 6-month retention is extremely low (hovering between **0% and 5%**). The current model acts as a "leaky bucket," relying heavily on recurring customer acquisition cost (CAC).
*   **Actionable Rec:** Introduce automated post-purchase email flows, personalized coupons at month 3, and a structured loyalty points tier to stimulate high-margin repurchases.

---

## Tech Stack & Analytical Tooling
*   **Language:** Python 3 (Pandas, Seaborn, Matplotlib, NumPy)
*   **Database:** MySQL Server
*   **Integration:** `mysql-connector-python`, `python-dotenv`
*   **SQL Competencies:** Common Table Expressions (CTEs), Subqueries, Multi-table Joins, Running Aggregations, Window Functions (`LAG()`, `AVG() OVER()`, `DENSE_RANK() OVER()`).

---

## Future Roadmap & Next Steps
*   **Predictive Churn Modeling:** Develop a machine learning classification model in Python to identify customer accounts showing early churn behavior.
*   **Logistics Delivery Transit Study:** Conduct detailed time-series transit delay routing checks to optimize shipping networks.
*   **Interactive Streamlit Dashboard:** Build an interactive customer demographic and seller metric dashboard to present results to regional operations managers.

---
*Project curated and presented for Data Analyst and Analytics Engineering portfolio showcase.*
