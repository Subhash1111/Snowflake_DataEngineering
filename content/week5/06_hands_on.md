# Hands‑on Practicals: Governance

## Objective
Implement safeguards for cost and data access.

## Lab 1: Create a Resource Monitor
Prevent accidental overspending.
```sql
USE ROLE ACCOUNTADMIN;

CREATE OR REPLACE RESOURCE MONITOR dev_monitor
  WITH CREDIT_QUOTA = 50
  FREQUENCY = MONTHLY
  START_TIMESTAMP = IMMEDIATELY
  TRIGGERS 
    ON 80 PERCENT DO NOTIFY
    ON 100 PERCENT DO SUSPEND;
    
ALTER WAREHOUSE compute_wh SET RESOURCE_MONITOR = dev_monitor;
```

## Lab 2: Row Access Policy (Security)
Restrict access to data based on user role.
1. **Create Policy:**
   ```sql
   CREATE OR REPLACE ROW ACCESS POLICY region_policy 
   AS (region_val STRING) RETURNS BOOLEAN ->
     CASE 
       WHEN 'ADMIN' = CURRENT_ROLE() THEN TRUE
       WHEN 'NA_MANAGER' = CURRENT_ROLE() AND region_val = 'NA' THEN TRUE
       ELSE FALSE
     END;
   ```
2. **Apply Policy:**
   ```sql
   ALTER TABLE sales_data ADD ROW ACCESS POLICY region_policy ON (region);
   ```
3. **Test:** Log in as `NA_MANAGER` and `SELECT * FROM sales_data`. You should only see 'NA' rows.
