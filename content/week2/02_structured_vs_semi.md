
# Structured vs Semi-Structured Data (JSON, Parquet, Avro)

Modern pipelines deal with a mix of formats:

- **Structured:** rows/columns (CSV, relational tables)
- **Semi-structured:** nested (JSON, Avro, Parquet)
- **Unstructured:** text/images/log blobs

![Semi-structured overview](/assets/week2_variant-json.png)

## What makes JSON special
- Nested objects and arrays
- Schema can evolve without breaking ingestion
- Great for event data (clickstream), APIs, logs

## Why warehouses still care about “structure”
To query efficiently, you often need to:
- extract important fields
- standardize types
- flatten arrays
- create curated columns for BI and ML

