
# Micro-partitioning, Time Travel & Fail-safe

## Micro-partitioning basics
Snowflake automatically organizes data into **micro-partitions**.
This improves pruning (scan less data) and reduces cost.

![Micro-partitions diagram](/assets/week2_micro-partitions.png)

Practical tips:
- filter by partition-friendly columns (e.g., date, timestamp)
- avoid random inserts that scatter data
- consider clustering only when needed

## Time Travel
Time Travel lets you query previous versions of data (within retention period).

Example:
```sql
SELECT * FROM curated_orders AT (OFFSET => -60*5); -- ~5 minutes ago
```

Uses:
- recover from accidental deletes
- compare changes after transformations
- audit and debugging

## Fail-safe
Fail-safe is an additional recovery window managed by Snowflake (for disaster recovery).
It’s not meant for day-to-day operations; rely on Time Travel + backups/clones for normal workflows.

