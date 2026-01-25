# Snowpipe (Auto‑ingest)

## What is Snowpipe?
A serverless service that loads data as soon as it lands in your cloud bucket. 

## Architecture
1. **Source:** File lands in S3/Azure/GCS.
2. **Event:** Cloud provider sends notification (e.g., SQS event).
3. **Trigger:** Snowpipe wakes up, reads the file.
4. **Load:** Content is copied into the target table.

## Configuration Steps
1. Create a **Stage** pointing to S3.
2. Create a **Pipe**:
   ```sql
   CREATE PIPE my_pipe 
   AUTO_INGEST = TRUE 
   AS 
   COPY INTO target_table FROM @my_stage;
   ```
3. Configure **Event Notification** in your cloud provider to point to the Pipe's SQS queue.

## Billing
You are billed for "compute-seconds" used to load files. It is often cheaper and faster for steady streams than keeping a Virtual Warehouse running.
