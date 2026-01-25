# Pipeline Design Principles

![Orchestration](/assets/week3_orchestration.png)

## Key Principles for Robust Pipelines

### 1. Idempotency
Your pipeline should produce the *same result* even if run multiple times.
- Use `MERGE` instead of `INSERT` to avoid duplicates.
- Use `COPY INTO` which tracks loaded files automatically.

### 2. Modularity
Break pipelines into small, reusable steps (Tasks, stored procs) rather than one giant script.

### 3. Error Handling & Alerting
- Capture failed loads.
- Use `ON_ERROR = CONTINUE` or `SKIP_FILE` options in COPY INTO.
- Set up email notifications for Task failures.

### 4. Schema Evolution
Handle upstream schema changes (new columns) gracefully.
- Use `MATCH_BY_COLUMN_NAME`.
- Ingest into `VARIANT` first, then parse.
