
# Hands-on Labs (Week 2)

## Lab 1 – Build a dimensional model in Snowflake
1. Create schemas: `RAW`, `CURATED`, `ANALYTICS`
2. Load raw orders/customers/products
3. Design:
   - `dim_customer`
   - `dim_product`
   - `dim_time`
   - `fact_sales` (define grain!)

Deliverable: ERD sketch + create table SQL.

## Lab 2 – Query nested JSON data
1. Create `raw_events(payload VARIANT)`
2. Insert a few JSON records
3. Extract fields and flatten arrays using `FLATTEN`
4. Build a curated table `curated_event_items`

Deliverable: SQL that produces a clean relational output.

## Lab 3 – Convert Raw → Curated tables
Choose 3 quality rules:
- deduplicate keys
- standardize timestamps/timezone
- enforce numeric types
- handle nulls

Deliverable: before/after row counts and a short quality summary.

