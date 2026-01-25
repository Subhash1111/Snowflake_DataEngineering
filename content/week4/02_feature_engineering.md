# Feature Engineering for Analytics & ML

![Feature Engineering](/assets/week4_feature_engineering.png)

## What is Feature Engineering?
Transforming raw data into features suitable for Machine Learning models.

## Common Techniques in Snowflake

### 1. One-Hot Encoding
Converting categorical variables into binary columns.
```sql
SELECT 
    IFF(category = 'A', 1, 0) as is_category_a,
    IFF(category = 'B', 1, 0) as is_category_b
FROM raw_data;
```

### 2. Missing Value Imputation
Filling nulls with defaults or averages.
```sql
SELECT 
    COALESCE(age, AVG(age) OVER()) as clean_age 
FROM users;
```

### 3. Scaling / Normalization
Adjusting values to a common scale (e.g., 0 to 1).
```sql
SELECT 
    (val - MIN(val) OVER()) / (MAX(val) OVER() - MIN(val) OVER()) as normalized_val
FROM sensors;
```
