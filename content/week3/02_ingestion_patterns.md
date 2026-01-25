# Data Ingestion Patterns

![Ingestion Patterns](/assets/week3_ingestion_patterns.png)

## 1. COPY INTO (Bulk Loading)
The standard way to load data from external stages (S3, Azure Blob, GCS) into Snowflake tables.
```sql
COPY INTO my_table
FROM @my_stage
FILE_FORMAT = (TYPE = CSV);
```

## 2. External Tables
Query data *in place* on cloud storage without loading it into Snowflake.
- **Pros:** No storage cost in Snowflake, immediate access.
- **Cons:** Slower query performance compared to native tables.

## 3. Snowpipe (Continuous Loading)
Serverless service that listens for file notifications (AWS SQS, Azure Event Grid) and loads data automatically.

## 4. Snowpipe Streaming
Writes rows directly to Snowflake tables via API (low latency), bypassing stages/files. Great for Kafka.
