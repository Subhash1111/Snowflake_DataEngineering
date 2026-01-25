# Batch vs Streaming Ingestion

![Batch vs Streaming](/assets/week3_batch_vs_streaming.png)

## Overview
Data ingestion is the first step in the data pipeline. You must decide *when* and *how* data lands in Snowflake.

## Batch Ingestion
- **Definition:** Large chunks of data loaded at scheduled intervals (e.g., daily, hourly).
- **Tools:** COPY INTO command, Airflow, dbt.
- **Pros:** simple, high throughput, cost-effective.
- **Cons:** High latency (data is old by the time it arrives).

## Streaming Ingestion
- **Definition:** Continuous loading of data as it is generated (real-time or near real-time).
- **Tools:** Snowpipe, Snowpipe Streaming API, Kafka Connector.
- **Pros:** Low latency, real-time insights.
- **Cons:** Higher complexity, potentially higher cost if not managed well.

## When to use what?
| Feature | Batch | Streaming |
| :--- | :--- | :--- |
| **Latency** | High (Hours/Days) | Low (Seconds/Minutes) |
| **Volume** | Massive bulk loads | Continuous small records |
| **Cost** | Lower (bulk discounts) | Higher (continuous compute) |
| **Use Case** | End-of-day reporting, Historical analysis | Fraud detection, Live dashboards |
