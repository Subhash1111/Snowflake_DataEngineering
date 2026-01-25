# Session 2 — Snowflake Fundamentals

This session introduces **Snowflake** as a modern cloud data platform.
We focus on what Snowflake is, why it exists, and how it differs from traditional databases.

---

## ❄️ What is Snowflake?

Snowflake is a **cloud-native data platform** designed for:
- Analytics
- Data engineering
- Data science
- Secure data sharing

Snowflake runs on:
- AWS
- Azure
- Google Cloud Platform (GCP)

It abstracts away infrastructure management, scaling, and tuning.

![Snowflake Architecture](/assets/week1_SnowflakeArchitecture.png)


---

## 🚀 Why Snowflake Was Created

Traditional data warehouses struggled with:
- Coupled compute and storage
- Limited concurrency
- Manual capacity planning
- High operational overhead

Snowflake solves these by:
- Separating compute and storage
- Providing elastic compute
- Enabling workload isolation
- Offering near-zero maintenance

---

## 🧱 Snowflake Architecture Overview

Snowflake consists of three logical layers:

### 1️⃣ Cloud Services Layer
- Authentication and authorization
- Query parsing and optimization
- Metadata management
- Transaction control

### 2️⃣ Compute Layer (Virtual Warehouses)
- Independent compute clusters
- Scale up/down or out
- Auto-suspend and auto-resume
- Isolated workloads

### 3️⃣ Storage Layer
- Centralized cloud object storage
- Columnar, compressed format
- Automatically managed micro-partitions

![Compute Storage Separation](/assets/week1_compute_storage_separation.png)

---

## 🔄 Separation of Compute and Storage

| Traditional Systems | Snowflake |
|--------------------|-----------|
| Compute tied to storage | Compute and storage are independent |
| Scaling impacts entire system | Scale compute per workload |
| Resource contention | Workload isolation |
| Manual tuning | Fully managed |

Benefits:
- High concurrency
- Predictable costs
- Better performance

---

## 🏢 Virtual Warehouses

A **Virtual Warehouse** is Snowflake’s compute engine.

Characteristics:
- Executes SQL queries
- Consumes credits while running
- Can be resized instantly
- Can auto-suspend when idle

Warehouse sizes range from X-Small to 6X-Large.

![Warehouse Sizes](/assets/week1_warehouse_sizes.png)
![Warehouse Scalig](/assets/week1_warehouse_scaling.png)

---

## 🧠 Query Execution Flow

1. User submits SQL
2. Cloud Services optimize the query
3. Virtual Warehouse executes it
4. Results are returned

Snowflake manages indexing, partitioning, and execution internally.

---

## 🗂️ Snowflake Object Hierarchy

```
Account
 └── Database
     └── Schema
         └── Tables / Views / Stages
```

Common objects:
- Database
- Schema
- Table
- View
- Stage

![Object Hierarchy](/assets/week1_object_hierarchy.png)

---

## 🧪 First Snowflake SQL Example

```sql
CREATE DATABASE sales_db;
CREATE SCHEMA sales_db.raw;

CREATE TABLE sales_db.raw.orders (
  order_id INTEGER,
  customer_id STRING,
  order_date DATE,
  order_amount NUMBER(10,2)
);
```

Snowflake supports standard ANSI SQL.

---

## 💡 Key Characteristics

- Fully managed
- Elastic and scalable
- High concurrency
- Secure by design
- Pay-as-you-use cost model

---

## 🔑 Key Takeaways

- Snowflake is cloud-native
- Compute and storage are decoupled
- Virtual Warehouses enable isolation
- SQL remains the primary interface

---

## ➡️ What’s Next

Next, we will cover:
- Snowflake editions
- Roles and users
- Warehouses in detail
- Hands-on queries
