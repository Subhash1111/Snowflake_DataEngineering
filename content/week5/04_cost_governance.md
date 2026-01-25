# Cost Governance

![Cost Governance](/assets/week5_cost.png)

## Controlling Compute Costs
1.  **Right-sizing Warehouses:** Don't use a 4X-Large for a simple task. Start X-Small and scale up.
2.  **Auto-Suspend:** Set warehouses to suspend after 60 seconds (or less) of inactivity.
3.  **Statement Timeouts:** Kill queries that run for > 2 hours automatically.

## Storage Costs
- **Time Travel:** Reduces storage cost by shortening retention period (standard is 1 day, can be up to 90 days).
- **Transient Tables:** For temporary data where you don't need Fail-safe (cheaper storage).

## Budgets (Snowflake Feature)
New feature to define spending limits for a group of objects and get alerted proactively.
