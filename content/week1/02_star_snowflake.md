
# Data Modeling: Star & Snowflake Schemas

Data modeling turns “tables” into **business-friendly structures** that make analytics faster and consistent.

![Star schema example](/assets/week2_star-schema.png)

## Star schema (recommended starting point)
A **fact table** in the center with multiple **dimension tables** around it.

- Simple joins
- Excellent for BI and ad-hoc analysis
- Common in most modern warehouses

**Use when:** you want speed of understanding and performance.

## Snowflake schema
A normalized variant of star schema where dimensions are split into sub-dimensions.

- Reduces redundancy
- More joins and complexity
- Can be useful for very large/complex dimensions

**Use when:** dimension hierarchies are large and reused across domains.

## Practical advice
Start with **star schema**, then snowflake only when there’s a real need.

