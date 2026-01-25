# Session 1 — Data Engineering Overview & First SQL

Understand the Data Engineering lifecycle and run your first SQL queries.
This session builds the foundation for working with analytical platforms like Snowflake.

---

## 🧠 Data Engineering in a Nutshell

### What is Data Engineering?

Data Engineering focuses on **designing, building, and operating data pipelines**
that move data from source systems into analytics-ready platforms.

### Typical Data Engineering Lifecycle

```
Sources → Ingest → Validate/Clean → Transform → Store → Serve (BI/ML) → Monitor
```

### Why SQL Matters

SQL is the **universal language** for working with structured data:
- Used in databases, warehouses, and analytics tools
- Declarative: you specify *what* you want, not *how*
- Optimized by the database engine

---

## 🧾 SQL and Databases — The Basics

### What is SQL?

**Structured Query Language (SQL)** allows you to:
- Create tables and schemas
- Insert, update, and delete data
- Query and aggregate datasets
- Control transactions

### Common Database Systems

| Type | Examples |
|-----|---------|
| Open-source | PostgreSQL, MySQL, SQLite |
| Enterprise | Oracle, SQL Server |
| Analytical | Snowflake, BigQuery |

### How a SQL Query Works

1. Client sends SQL query
2. Database parses and optimizes it
3. Engine reads data from storage
4. Results are returned

![Database Overview](/assets/week1_DatabaseOverview.png)

---

## 📊 OLTP vs OLAP — Conceptual View (Dell Example)

### OLTP — Online Transaction Processing

OLTP systems support **real-time business operations**.

```sql
SELECT *
FROM orders
WHERE order_id = 9001;
```

Characteristics:
- High volume of INSERT / UPDATE
- Normalized schemas
- Millisecond latency

---

### OLAP — Online Analytical Processing

OLAP systems support **analytics and reporting**.

```sql
SELECT
  DATE_TRUNC('month', order_date) AS month,
  SUM(order_amount) AS total_sales
FROM orders
GROUP BY month
ORDER BY month;
```

Characteristics:
- Read-heavy
- Large scans
- Aggregations
- Denormalized schemas

| Feature | OLTP | OLAP |
|-------|------|------|
| Purpose | Run the business | Analyze the business |
| Schema | Normalized | Denormalized |
| Queries | Point lookups | Aggregations |

![OLTP vs OLAP](/assets/week1_OLTP_OLAP.png)

---

## 🧩 Database Normalization

| Normal Form | Rule |
|-----------|------|
| 1NF | Atomic columns |
| 2NF | Full dependency |
| 3NF | No transitive dependency |

![Normalized](/assets/week1_NormalizedvsDenormalized.png)
![Normalization Forms](/assets/week1_NormalizationForms.png)



---

## 🔑 Key Takeaways

- SQL is foundational to data engineering
- OLTP handles operational data
- OLAP preserves historical data
- Normalization vs denormalization is intentional

---

## ➡️ What’s Next

Next sessions will cover Snowflake architecture and query execution.
