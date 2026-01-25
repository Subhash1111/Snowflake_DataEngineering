# Observability & Operational Excellence

![Observability](/assets/week5_observability.png)

## Monitoring Pipelines
You cannot manage what you cannot measure.
- **Task History:** Monitor success/failure of scheduled tasks.
- **Copy History:** Track file loading status.
- **Query History:** Identify long-running queries.

## Alerting
Set up email notifications or Slack alerts when:
- A pipeline fails.
- Data arrives late.
- Warehouse credit usage spikes.

## Resource Monitors
Hard limits on credit usage to prevent billing surprises.
```sql
CREATE RESOURCE MONITOR limit_100_credits
  WITH CREDIT_QUOTA = 100
  TRIGGERS ON 90 PERCENT DO NOTIFY
           ON 100 PERCENT DO SUSPEND_IMMEDIATE;
```
