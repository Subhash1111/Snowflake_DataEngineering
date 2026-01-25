# Analytical Transformations

![Analytical Transformations](/assets/week4_analytical_transformations.png)

## Advanced SQL Patterns

### 1. Window Functions
Perform calculations across a set of table rows that are somehow related to the current row.
- **RANK()**: Ranking items within a group.
- **LEAD()/LAG()**: Accessing subsequent/preceding rows (great for time series).
- **RATIO_TO_REPORT()**: Calculating percentage of total.

### 2. PIVOT / UNPIVOT
Rotates a table-valued expression by turning the unique values from one column in the expression into multiple columns.
```sql
SELECT * 
FROM monthly_sales 
PIVOT(SUM(amount) FOR month IN ('JAN', 'FEB', 'MAR')) 
AS p;
```

### 3. Cortex GenAI Functions
Snowflake now includes built-in LLM functions for sentiment analysis, summarization, and translation.
```sql
SELECT SNOWFLAKE.CORTEX.SENTIMENT(review_text) FROM reviews;
```
