# Snowflake Security & Sharing

![Security & Sharing](/assets/week5_security_sharing.png)

## Security Layers
1.  **Network Policy:** Whitelist IP addresses required to access the account.
2.  **Authentication:** MFA (Multi-Factor Auth), SSO (Single Sign-On).
3.  **Encryption:** End-to-end encryption. Tri-Secret Secure allows you to bring your own key (BYOK).

## Data Sharing
Snowflake's superpower. Share data without copying it.
- **Direct Share:** Share specific tables with another Snowflake account.
- **Reader Account:** Share data with a client who *doesn't* have Snowflake.
- **Marketplace:** Buy/Sell/Free datasets (weather, demographics, etc.).
