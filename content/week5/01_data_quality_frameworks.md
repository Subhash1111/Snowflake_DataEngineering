# Data Quality Frameworks

![Data Quality](/assets/week5_quality.png)

## Dimensions of Data Quality
When building pipelines, assess data against these pillars:
1.  **Completeness:** Is any data missing? (e.g., null customer IDs).
2.  **Accuracy:** Does the data reflect reality?
3.  **Freshness:** Is the data up-to-date?
4.  **Consistency:** Does it match data in other systems?

## Testing Strategies
### 1. Automated Testing
Use tools like **Great Expectations** or **dbt tests** to run checks *before* or *after* loading data.
- `unique`: Ensure primary keys are unique.
- `not_null`: Ensure critical columns are populated.
- `accepted_values`: Ensure status columns only contain 'active', 'inactive', etc.

### 2. Data Contracts
Formal agreements between data producers and consumers about the schema and semantics of data.
