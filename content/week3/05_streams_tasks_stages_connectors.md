# Streams, Tasks, Stages & Connectors

## 1. Streams (CDC - Change Data Capture)
Captures inserts, updates, and deletes on a table. allows you to process *only new changes*.
```sql
CREATE STREAM my_stream ON TABLE raw_data;
-- Query stream to see changes
SELECT * FROM my_stream;
```

## 2. Tasks (Scheduling)
Executes SQL statements on a schedule (Cron) or after another task (DAGs).
```sql
CREATE TASK my_task
  WAREHOUSE = compute_wh
  SCHEDULE = '5 MINUTE'
AS
  INSERT INTO final_table SELECT * FROM my_stream;
```

## 3. Stages
- **Internal Stage:** Storage inside Snowflake.
- **External Stage:** Pointer to S3/Azure/GCS.

## 4. Connectors
Native integrations for things like Kafka, ServiceNow, Google Analytics to bring data in easily.
