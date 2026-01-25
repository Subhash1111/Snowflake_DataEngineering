# Hands‑on Practicals: Ingestion & Automation

## Objective
Set up an automated pipeline that detects new files and processes them.

## Lab 1: Loading Data with Snowpipe
1. **Create a Stage:**
   ```sql
   CREATE OR REPLACE STAGE my_s3_stage 
   URL='s3://snowflake-workshop-lab/snowpipe/'
   FILE_FORMAT = (TYPE = CSV);
   ```
2. **Create Target Table:**
   ```sql
   CREATE TABLE snowpipe_table (json_data VARIANT);
   ```
3. **Create Pipe:**
   ```sql
   CREATE PIPE my_pipe AUTO_INGEST = TRUE AS
   COPY INTO snowpipe_table FROM @my_s3_stage;
   ```
   *(Note: Without actual S3 permissions, we simulate this by manually refreshing or using internal stages)*

## Lab 2: Streams & Tasks (Mini-Pipeline)
1. **Create Source & Target:**
   ```sql
   CREATE TABLE raw_sensors (id INT, temp FLOAT);
   CREATE TABLE clean_sensors (id INT, temp FLOAT, recorded_at TIMESTAMP);
   ```
2. **Create Stream:**
   ```sql
   CREATE STREAM sensor_stream ON TABLE raw_sensors;
   ```
3. **Create Task:**
   ```sql
   CREATE TASK process_sensors
     WAREHOUSE = COMPUTE_WH
     SCHEDULE = '1 MINUTE'
   AS
     INSERT INTO clean_sensors 
     SELECT id, temp, CURRENT_TIMESTAMP 
     FROM sensor_stream 
     WHERE metadata$action = 'INSERT';
   ```
4. **Test:**
   - Insert data into `raw_sensors`.
   - Wait 1 minute.
   - Check `clean_sensors`.
