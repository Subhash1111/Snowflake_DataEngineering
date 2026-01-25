
# Snowflake Focus: VARIANT & Flattening JSON

Snowflake stores semi-structured data in a native way.

## VARIANT data type
`VARIANT` can hold JSON-like objects and arrays.

Example table:
```sql
CREATE OR REPLACE TABLE raw_events (
  event_ts TIMESTAMP,
  payload VARIANT
);
```

Insert (example):
```sql
INSERT INTO raw_events VALUES
  (CURRENT_TIMESTAMP(), PARSE_JSON('{"user":{"id":101,"city":"Austin"},"items":[{"sku":"A1","qty":2},{"sku":"B2","qty":1}]}'));
```

## Accessing JSON paths
```sql
SELECT
  payload:user:id::NUMBER    AS user_id,
  payload:user:city::STRING  AS city
FROM raw_events;
```

## Flattening arrays with FLATTEN
```sql
SELECT
  e.event_ts,
  e.payload:user:id::NUMBER AS user_id,
  f.value:sku::STRING       AS sku,
  f.value:qty::NUMBER       AS qty
FROM raw_events e,
LATERAL FLATTEN(input => e.payload:items) f;
```

**Pattern:** raw `VARIANT` → curated relational columns.

