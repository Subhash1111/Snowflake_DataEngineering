# Transformation Strategies (SQL vs Code)

![Transformations](/assets/week4_transformations.png)

## Overview
Once data is loaded into Snowflake (ELT), it needs to be transformed into business-ready models.

## 1. SQL (Set-Based)
The native language of Snowflake. Best for:
- Joins, aggregations, filtering.
- Bulk operations on millions of rows.
- Standard dimensional modeling (Star Schema).

## 2. Snowpark (DataFrame API)
Allows you to write code in Python, Java, or Scala that executes inside Snowflake. Best for:
- Complex logic (loops, branching).
- ML/Data Science workflows.
- Migrating Spark jobs to Snowflake.

## 3. Best Practices
- **Pushdown:** Ensure your logic runs *on* Snowflake, not on the client.
- **Micro-partitions:** Leverage clustering for large tables.
- **Materialization:** Use Tables for permanent data, Views for logical abstraction.
