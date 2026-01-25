# Hands-on Practicals: dbt & Cortex

## Part 1: dbt Model Structure
A simple dbt model file (`stg_customers.sql`) looks like this:

```sql
WITH raw_data AS (
    SELECT * FROM {{ source('shopify', 'customers') }}
),

cleaned AS (
    SELECT
        id AS customer_id,
        LOWER(email) AS email,
        created_at
    FROM raw_data
)

SELECT * FROM cleaned
```
*Note: dbt compiles this into a `CREATE OR REPLACE TABLE` statement automatically.*

## Part 2: Cortex AI Analysis
Let's analyze customer feedback directly in a worksheet!

1.  **Sentiment Analysis:**
    ```sql
    SELECT 
        feedback_text,
        SNOWFLAKE.CORTEX.SENTIMENT(feedback_text) as sentiment_score
    FROM customer_feedback
    WHERE feedback_date > CURRENT_DATE - 7;
    ```

2.  **Summarization:**
    ```sql
    SELECT 
        product_name,
        SNOWFLAKE.CORTEX.SUMMARIZE(review_body) as summary
    FROM product_reviews
    LIMIT 10;
    ```
