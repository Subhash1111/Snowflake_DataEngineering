
# ETL vs ELT (and why Snowflake prefers ELT)

![ETL vs ELT](/assets/week2_etl_vs_elt.webp)

## ETL (Extract → Transform → Load)
Transformation happens *before* loading into the warehouse.

Pros:
- Warehouse stores clean curated data only

Cons:
- Harder to reprocess when business logic changes
- Scaling transformation compute can be harder outside the warehouse

## ELT (Extract → Load → Transform)
Load raw into the warehouse, transform *inside* the warehouse.

Pros:
- Raw data preserved for reprocessing
- Transformations scale with warehouse compute
- Easier lineage and governance inside one platform

Cons:
- Requires strong governance so raw doesn’t become messy

## Why Snowflake fits ELT well
Snowflake provides:
- elastic compute for transformations (virtual warehouses)
- scalable storage
- governance + roles + auditing
- strong support for structured + semi-structured formats

