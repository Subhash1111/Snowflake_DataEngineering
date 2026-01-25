# Session 1 — Data Engineering Overview & First SQL

Understand the DE lifecycle and run your first SQL queries. Includes simple seaborn plots on synthetic data.

# 🧠 Data Engineering Overview — SQL & Databases

---

## 1️⃣ About SQL and Databases

**Structured Query Language (SQL)** is the universal language for managing and manipulating **relational data**.  
It enables you to:
- **Create** tables and schemas (`CREATE TABLE`)
- **Insert** or **update** data (`INSERT`, `UPDATE`)
- **Retrieve** insights (`SELECT`)
- **Control transactions** (`BEGIN`, `COMMIT`, `ROLLBACK`)

A **database** is an organized collection of data stored in structured form and managed by a **Database Management System (DBMS)** such as:
- **PostgreSQL**, **MySQL**, **SQLite** (open-source)
- **Oracle**, **SQL Server** (enterprise)

### ⚙️ How It Works
1. A **client** (app, Python script, or BI tool) sends a SQL query.  
2. The **database engine** parses, optimizes, and executes the query.  
3. The **storage layer** retrieves the data from tables and returns results to the client.

> 💡 SQL is **declarative** — you tell the database *what* you want, not *how* to do it.  
> The engine handles indexing, caching, concurrency, and durability behind the scenes.

![Database Overview](../assets/week1_DatabaseOverview.png)
![DDL and DML](../assets/week1_DDL_DML.png)

## 2️⃣ OLTP vs OLAP (Dell Laptop Example)

### 🧾 OLTP — Online Transaction Processing
- **Focus:** Real-time handling of small, frequent transactions.  
- **Use Case:** Dell’s order management system recording customer purchases.  
- **Operations:** `INSERT`, `UPDATE`, `DELETE` (fast, frequent).  
- **Schema:** Highly normalized (3NF).  
- **Data Volume:** Small per transaction but many transactions per second.

**Example:**  
A customer places an order for **25 laptops** on Dell’s website.
- The OLTP system stores the order: `OrderID`, `CustomerID`, `ProductID`, `Quantity`, `Status`.  
- It updates **inventory**, confirms **payment**, and logs the **transaction**.  
- All of this happens in **milliseconds**.

---

### 📊 OLAP — Online Analytical Processing
- **Focus:** Complex, aggregated analytical queries.  
- **Use Case:** Dell’s data warehouse for analyzing monthly laptop sales by region.  
- **Operations:** `SELECT`, `GROUP BY`, `JOIN` (read-heavy).  
- **Schema:** Denormalized (Star/Snowflake).  
- **Data Volume:** Large; fewer but more complex queries.

**Example:**  
The OLAP system (data warehouse) receives data from OLTP through ETL/ELT pipelines and computes:
- Total laptops sold per region  
- Average order size  
- Sales trends over time  

| Feature | OLTP | OLAP |
|----------|------|------|
| **Purpose** | Real-time transaction processing | Analytical reporting |
| **Operations** | Insert / Update / Delete | Complex Select / Aggregate |
| **Schema** | Normalized (3NF) | Denormalized (Star/Snowflake) |
| **Users** | Application users | Analysts / BI teams |
| **Latency** | Milliseconds | Minutes or hours |

![OLTP vs OLAP](public/assets/week1_OLTP_OLAP.png)

## 3️⃣ Database Normalization — 1NF, 2NF, 3NF

**Normalization** organizes data to reduce redundancy and improve consistency.

| **Normal Form** | **Rule** | **Fix Example** |
|------------------|----------|------------------|
| **1NF** | Each field holds **atomic (single)** values. | Split comma-separated items into separate rows. |
| **2NF** | In 1NF and every non-key column depends on the **entire key**. | Move repeating customer data into a separate table. |
| **3NF** | In 2NF and no transitive dependencies between non-key columns. | Remove “city” dependency from “zipcode.” |

### 🧩 Example

**Before Normalization:**

| OrderID | CustomerName | Product | City | Zip |
|----------|---------------|----------|------|-----|
| 101 | Alice | Laptop | Austin | 73301 |

**After Normalization:**
- **Customers**(`CustomerID`, `Name`, `City`, `Zip`)  
- **Orders**(`OrderID`, `CustomerID`, `ProductID`, `Qty`)  
- **Products**(`ProductID`, `Name`, `Price`)

> 💡 Normalization helps OLTP systems stay consistent and reduces data duplication.  
> OLAP systems, however, often use **denormalized schemas** for faster analytics.

![Normalized vs Denormalized](public/assets/week1_Normalized_Denormalized.png)
![Normalization Forms](public/assets/week1_NormalizationForms.png)



# Real Time Example for OLTP vs OLAP Data Storage
# 💽 OLTP vs OLAP — Day-by-Day Example (Dell Order Split Scenario)

---

## 🧭 Business Scenario

- **Oct 22 2025:** A customer orders **25 Dell laptops**, ETA = **Oct 31**  
- **Oct 23 2025:** Customer changes the order → **15 units ETA Oct 24** + **10 units ETA Oct 31**  
- **Oct 24 2025:** First 15 ship  
- **Oct 31 2025:** Remaining 10 ship  

We’ll see how this looks in:
1. **OLTP** — the operational database (current truth)  
2. **OLAP** — the warehouse (historical truth with SCD Type 2)

---

## 🧱 1️⃣ OLTP Schema (Normalized)

```sql
CREATE TABLE orders(
  order_id      INTEGER PRIMARY KEY,
  customer_id   TEXT NOT NULL,
  order_date    DATE NOT NULL,
  status        TEXT NOT NULL,
  promised_eta  DATE
);

CREATE TABLE order_items(
  order_id     INTEGER,
  product_id   TEXT,
  qty_ordered  INTEGER,
  unit_price   NUMERIC(10,2),
  PRIMARY KEY(order_id, product_id),
  FOREIGN KEY(order_id) REFERENCES orders(order_id)
);

CREATE TABLE shipments(
  shipment_id       TEXT PRIMARY KEY,
  order_id          INTEGER,
  eta               DATE,
  planned_ship_date DATE,
  actual_ship_date  DATE,
  status            TEXT,
  FOREIGN KEY(order_id) REFERENCES orders(order_id)
);

CREATE TABLE shipment_items(
  shipment_id TEXT,
  product_id  TEXT,
  qty         INTEGER,
  PRIMARY KEY(shipment_id, product_id),
  FOREIGN KEY(shipment_id) REFERENCES shipments(shipment_id)
);

CREATE TABLE order_events(
  order_id   INTEGER,
  event_ts   TIMESTAMP,
  event_type TEXT,
  details_json TEXT
);

## OLTP State by Day
## 📅 Day 0 — Oct 22 (Initial Order)

<table>
<tr>
<td style="vertical-align:top; width:50%">

### 🧾 orders

| order_id | customer_id | order_date | status | promised_eta |
|-----------|--------------|-------------|---------|---------------|
| 9001 | C-123 | 2025-10-22 | PLACED | 2025-10-31 |

</td>
<td style="vertical-align:top; width:50%">

### 📦 order_items

| order_id | product_id | qty_ordered | unit_price |
|-----------|-------------|--------------|-------------|
| 9001 | DELL-LAPTOP-15 | 25 | 1200.00 |

</td>
</tr>
</table>

---

<table>
<tr>
<td style="vertical-align:top; width:50%">

### 🚚 shipments

| shipment_id | order_id | eta | planned_ship_date | actual_ship_date | status |
|--------------|-----------|------|--------------------|------------------|---------|
| S-1 | 9001 | 2025-10-31 | NULL | NULL | PLANNED |

</td>
<td style="vertical-align:top; width:50%">

### 📦 shipment_items

| shipment_id | product_id | qty |
|--------------|-------------|-----|
| S-1 | DELL-LAPTOP-15 | 25 |

</td>
</tr>
</table>

## 📅 Day 1 — Oct 23 (Order Split)

<table>
<tr>
<td style="vertical-align:top; width:50%">

### 🧾 orders

| order_id | customer_id | order_date | status | promised_eta |
|-----------|--------------|-------------|---------|---------------|
| 9001 | C-123 | 2025-10-22 | AMENDED | 2025-10-31 |

</td>
<td style="vertical-align:top; width:50%">

### 🚚 shipments

| shipment_id | order_id | eta | planned_ship_date | actual_ship_date | status |
|--------------|-----------|------|--------------------|------------------|---------|
| S-1 | 9001 | 2025-10-31 | NULL | NULL | PLANNED |
| S-2 | 9001 | 2025-10-24 | NULL | NULL | PLANNED |

</td>
</tr>
</table>

---

<table>
<tr>
<td style="vertical-align:top; width:50%">

### 📦 shipment_items

| shipment_id | product_id | qty |
|--------------|-------------|-----|
| S-1 | DELL-LAPTOP-15 | 10 |
| S-2 | DELL-LAPTOP-15 | 15 |

</td>
<td style="vertical-align:top; width:50%">

*(Reserved for additional table, such as `order_events` or notes if needed)*

</td>
</tr>
</table>

## 📅 Day 2 — Oct 24 (First Shipment Shipped)

### 🚚 shipments

| shipment_id | order_id | eta | planned_ship_date | actual_ship_date | status |
|--------------|-----------|------|--------------------|------------------|---------|
| S-1 | 9001 | 2025-10-31 | NULL | NULL | PLANNED |
| S-2 | 9001 | 2025-10-24 | NULL | 2025-10-24 | SHIPPED |


## 📅 Day 3 — Oct 31 (All Shipped)

### 🚚 shipments

| shipment_id | order_id | eta | planned_ship_date | actual_ship_date | status |
|--------------|-----------|------|--------------------|------------------|---------|
| S-1 | 9001 | 2025-10-31 | NULL | 2025-10-31 | SHIPPED |
| S-2 | 9001 | 2025-10-24 | NULL | 2025-10-24 | SHIPPED |


# Summary

### 🟢 OLTP focus: shows the current operational state only;
### history lives in order_events.

## 🗄️ OLAP Schema (Star Model)

'''SQL 
CREATE TABLE DimOrder(
  order_sk     INTEGER PRIMARY KEY,
  order_id     INTEGER,
  promised_eta DATE,
  status       TEXT,
  valid_from   DATE,
  valid_to     DATE,
  is_current   BOOLEAN
);

CREATE TABLE FactOrderItem(
  order_id     INTEGER,
  product_id   TEXT,
  qty_ordered  INTEGER,
  unit_price   NUMERIC(10,2),
  load_dt      DATE
);

CREATE TABLE FactShipment(
  shipment_id      TEXT,
  order_id         INTEGER,
  product_id       TEXT,
  qty              INTEGER,
  planned_eta      DATE,
  actual_ship_date DATE,
  status           TEXT,
  load_dt          DATE
);

CREATE TABLE FactOrderSnapshot(
  snapshot_dt      DATE,
  order_id         INTEGER,
  status           TEXT,
  promised_eta     DATE,
  total_planned_qty INTEGER,
  total_shipped_qty INTEGER
);
SQL'''

# OLAP Loads Day-by-Day

## 🌙 Night of Oct 22 (Initial Load)

<table>
<tr>
<td style="vertical-align:top; width:50%">

### 🧾 DimOrder

| order_sk | order_id | promised_eta | status | valid_from | valid_to | is_current |
|-----------|-----------|---------------|----------|--------------|-------------|-------------|
| 101 | 9001 | 2025-10-31 | PLACED | 2025-10-22 | 9999-12-31 | 1 |

</td>
<td style="vertical-align:top; width:50%">

### 📦 FactOrderItem

| order_id | product_id | qty_ordered | unit_price | load_dt |
|-----------|-------------|--------------|-------------|----------|
| 9001 | DELL-LAPTOP-15 | 25 | 1200.00 | 2025-10-22 |

</td>
</tr>
</table>

---

<table>
<tr>
<td style="vertical-align:top; width:50%">

### 🚚 FactShipment

| shipment_id | order_id | product_id | qty | planned_eta | actual_ship_date | status | load_dt |
|--------------|-----------|-------------|-----|--------------|------------------|----------|----------|
| S-1 | 9001 | DELL-LAPTOP-15 | 25 | 2025-10-31 | NULL | PLANNED | 2025-10-22 |

</td>
<td style="vertical-align:top; width:50%">

*(Reserved for additional fact or notes if needed)*

</td>
</tr>
</table>

## 🌙 Night of Oct 23 (Amendment Detected)

<table>
<tr>
<td style="vertical-align:top; width:50%">

### 🧾 DimOrder

| order_sk | order_id | promised_eta | status  | valid_from | valid_to   | is_current |
|-----------|-----------|---------------|----------|--------------|-------------|-------------|
| 101 | 9001 | 2025-10-31 | PLACED  | 2025-10-22 | 2025-10-23 | 0 |
| 102 | 9001 | 2025-10-31 | AMENDED | 2025-10-23 | 9999-12-31 | 1 |

</td>
<td style="vertical-align:top; width:50%">

### 🚚 FactShipment

| shipment_id | order_id | product_id | qty | planned_eta | actual_ship_date | status | load_dt |
|--------------|-----------|-------------|-----|--------------|------------------|---------|----------|
| S-1 | 9001 | DELL-LAPTOP-15 | 10 | 2025-10-31 | NULL | PLANNED | 2025-10-23 |
| S-2 | 9001 | DELL-LAPTOP-15 | 15 | 2025-10-24 | NULL | PLANNED | 2025-10-23 |

</td>
</tr>
</table>

---

<table>
<tr>
<td style="vertical-align:top; width:50%">

### 📊 FactOrderSnapshot

| snapshot_dt | order_id | status  | promised_eta | total_planned_qty | total_shipped_qty |
|--------------|-----------|----------|---------------|--------------------|--------------------|
| 2025-10-23 | 9001 | AMENDED | 2025-10-31 | 25 | 0 |

</td>
<td style="vertical-align:top; width:50%">

*(Reserved for additional fact or summary view if required)*

</td>
</tr>
</table>

## 🌙 Night of Oct 24 (First Shipment Shipped) & 🌙 Night of Oct 31 (Final Shipment Shipped)

<table>
<tr>
<td style="vertical-align:top; width:50%">

### 🚚 Night of Oct 24 — FactShipment

| shipment_id | order_id | product_id | qty | planned_eta | actual_ship_date | status  | load_dt |
|--------------|-----------|-------------|-----|--------------|------------------|----------|----------|
| S-2 | 9001 | DELL-LAPTOP-15 | 15 | 2025-10-24 | 2025-10-24 | SHIPPED | 2025-10-24 |

</td>
<td style="vertical-align:top; width:50%">

### 🚚 Night of Oct 31 — FactShipment

| shipment_id | order_id | product_id | qty | planned_eta | actual_ship_date | status  | load_dt |
|--------------|-----------|-------------|-----|--------------|------------------|----------|----------|
| S-1 | 9001 | DELL-LAPTOP-15 | 10 | 2025-10-31 | 2025-10-31 | SHIPPED | 2025-10-31 |

</td>
</tr>
</table>

---

<table>
<tr>
<td style="vertical-align:top; width:50%">

### 📊 Night of Oct 24 — FactOrderSnapshot

| snapshot_dt | order_id | status | promised_eta | total_planned_qty | total_shipped_qty |
|--------------|-----------|---------|---------------|--------------------|--------------------|
| 2025-10-24 | 9001 | PARTIALLY_SHIPPED | 2025-10-31 | 25 | 15 |

</td>
<td style="vertical-align:top; width:50%">

### 📊 Night of Oct 31 — FactOrderSnapshot

| snapshot_dt | order_id | status | promised_eta | total_planned_qty | total_shipped_qty |
|--------------|-----------|---------|---------------|--------------------|--------------------|
| 2025-10-31 | 9001 | SHIPPED | 2025-10-31 | 25 | 25 |

</td>
</tr>
</table>

# Summary

🟦 OLAP focus: keeps all versions and facts — you can query “as of Oct 22” or “as of Oct 31”.

## 🖼️ Recommended Diagrams

Below are the conceptual visuals you can include alongside this section:

1. **SQL Architecture**
   - SQL Client → Database Engine → Storage Layer
   - Show query flow and result return

2. **OLTP vs OLAP (Dell Example)**
   - Dell order process → OLTP for transactions → OLAP for reporting

3. **Normalization Levels**
   - Unnormalized → 1NF → 2NF → 3NF  
   - Highlight how data splits into multiple linked tables

## ✨ Summary

- SQL is the foundation of **data engineering** — connecting applications, pipelines, and analytics.  
- OLTP handles day-to-day operations, while OLAP drives business insight.  
- Normalization ensures consistency; denormalization powers analytics.  
- A strong understanding of these principles forms the base for advanced topics like **data modeling, ETL, and warehouse design**.

# Key Takeaways

| Feature | OLTP | OLAP |
|----------|------|------|
| **Purpose** | Run the business now | Analyze the business over time |
| **Behaviour on Change** | Overwrites rows → current state| Inserts new version → keeps history |
| **Schema** | Normalized (3NF) | Denormalized (Star/Snowflake) |
| **Query Type** | “What should ship today?” | “How did orders evolve this week?” |
| **Example Data** | 15 + 10 split (current truth) | 25 initial → 15 + 10 versions (saved)|


## 🧩 In summary:
## OLTP is your real-time system of record; OLAP is your system of insight.
## The first updates rows for speed and accuracy; the second appends history for analytics and trend analysis.

## 1. Data Engineering in a Nutshell
**Lifecycle:** Ingest → Validate/Clean → Transform/Model → Store → Serve/Analyze → Orchestrate/Monitor  
**Why SQL?** It's the universal language for querying structured data, building transformations, and validating quality.

### Simple Data Pipeline Diagram (ASCII)
```
Sources -> [Ingest] -> [Staging] -> [Clean/Validate] -> [Transform] -> [Serve (BI/Data Science)]
```