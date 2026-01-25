# Snowpark + Query Optimization

![Snowpark Optimization](/assets/week4_snowpark_query_optimization.png)

## Snowpark
A developer experience that allows you to write code in Python, Java, or Scala, but executes on Snowflake's elastic engine.
- **Lazy Evaluation:** Code is not executed until you call `.collect()` or `.save()`.
- **Pushdown:** Operations are translated to SQL.

## Query Profiling & Optimization
### 1. Query Profile
Visual tool to analyze query execution. Look for:
- **Exploding Joins:** Too many rows output.
- **Spilling to Disk:** Not enough memory (increase Warehouse size).
- **Pruning:** Did we scan 100 partitions or 1 million?

### 2. Clustering Keys
Sort data on disk to improve pruning for large tables.
```sql
ALTER TABLE large_table CLUSTER BY (date, region);
```

### 3. Search Optimization Service
Indexes columns for fast point lookups (needle in a haystack).
