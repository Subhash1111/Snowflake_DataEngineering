
# Dimensions vs Facts

This is the most important modeling distinction.

## Facts
Facts represent **events or measurements**.

Examples:
- sales transaction
- page view
- shipment delivered
- payment posted

Common fact columns:
- foreign keys (customer_id, product_id, time_id)
- measures (revenue, units, duration)

## Dimensions
Dimensions describe **who/what/where/when**.

Examples:
- customer (segment, city, join_date)
- product (category, brand)
- time (day, month, quarter, year)
- store/location

## Grain (must decide first)
Grain defines what one row in the fact table represents.

Example grains:
- “one row per order line”
- “one row per customer per day”
- “one row per session”

**Rule:** Decide grain first, then design facts and dimensions.

