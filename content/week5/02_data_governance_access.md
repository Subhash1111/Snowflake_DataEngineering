# Data Governance & Access Control

![Governance](/assets/week5_governance.png)

## Role Based Access Control (RBAC)
Snowflake uses a hierarchy of roles to manage privileges.
- **AccountAdmin:** Top-level role (dangerous, use sparingly).
- **SysAdmin:** Owns warehouse, databases, and other objects.
- **SecurityAdmin:** Manages users and roles.
- **Custom Roles:** e.g., `DATA_SCIENTIST`, `REPORTING_USER`.

## Fine-Grained Governance

### 1. Dynamic Data Masking
Hides sensitive data (PII) at query time based on the user's role.
```sql
CREATE MASKING POLICY email_mask AS (val string) RETURNS string ->
  CASE
    WHEN current_role() IN ('ANALYST') THEN val
    ELSE '***MASKED***'
  END;
```

### 2. Row Access Policies
Filters rows based on user attributes. E.g., A regional manager sees only rows where `region = 'North'`.

### 3. Object Tagging
Tag columns as `PII`, `CONFIDENTIAL`, etc., to track sensitive data across the account.
