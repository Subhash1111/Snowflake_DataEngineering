# Hands‑on Practicals: Transformations

## Objective
Write a Python UDF and optimize a query.

## Lab 1: Python UDF for Data Cleaning
1. **Create the UDF:**
   ```sql
   CREATE OR REPLACE FUNCTION clean_email(email STRING)
   RETURNS STRING
   LANGUAGE PYTHON
   RUNTIME_VERSION = '3.8'
   HANDLER = 'clean_email_py'
   AS
   $$
   def clean_email_py(email):
       if not email:
           return None
       return email.strip().lower()
   $$;
   ```
2. **Test it:**
   ```sql
   SELECT clean_email('  User@Example.COM  ');
   -- Output: user@example.com
   ```

## Lab 2: Query Optimization
1. Run a heavy query (e.g., massive join or full table scan).
2. Open **Query Profile** in Snowflake UI.
3. Identify the most expensive node (e.g., TableScan).
4. **Fix:** Add a filter or use a clustering key.
   ```sql
   -- Bad
   SELECT * FROM events;
   
   -- Better (Pruning)
   SELECT * FROM events WHERE event_date = CURRENT_DATE();
   ```
