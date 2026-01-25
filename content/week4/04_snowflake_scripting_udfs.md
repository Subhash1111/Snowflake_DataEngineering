# Snowflake Scripting & UDFs

![Scripting & UDFs](/assets/week4_snowflake_scripting_udfs.png)

## Snowflake Scripting (SQL Blocks)
Procedural logic (IF, LOOP, TRY/CATCH) directly in SQL.
```sql
BEGIN
  LET count INT := 0;
  SELECT COUNT(*) INTO :count FROM my_table;
  IF (count > 0) THEN
    RETURN 'Has Data';
  ELSE
    RETURN 'Empty';
  END IF;
END;
```

## User Defined Functions (UDFs)
- **SQL UDFs:** Simple, scalar transformations.
- **Python/Java/JS UDFs:** Complex logic, regex, custom libraries.
- **Vectorized Python UDFs:** Optimized for batch processing arrays of data (great for ML inference).

## Stored Procedures
Used for administrative tasks and complex pipelines. Can execute DDL (CREATE TABLE, etc.), whereas UDFs usually cannot (they just return values).
