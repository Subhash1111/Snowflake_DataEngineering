# Intro to Cortex AI

![Cortex AI](/assets/bonus_cortex_ai.png)

## AI on Your Data
**Snowflake Cortex** is a fully managed service that provides access to industry-leading Large Language Models (LLMs) directly within Snowflake, without requiring you to manage GPU infrastructure or move data to external APIs.

## Key Capabilities (SQL Functions)
These functions can be run on millions of rows instantly:
-   **`SNOWFLAKE.CORTEX.SUMMARIZE(text)`**: Generates a concise summary of long text fields (e.g., support emails, reviews).
-   **`SNOWFLAKE.CORTEX.SENTIMENT(text)`**: Returns a score from -1 (Negative) to 1 (Positive).
-   **`SNOWFLAKE.CORTEX.TRANSLATE(text, source, target)`**: Translates text between languages.
-   **`SNOWFLAKE.CORTEX.COMPLETE(model, prompt)`**: Generic completion (like ChatGPT) for custom tasks.

## Why it Matters
-   **Security:** Data never leaves the Snowflake governance boundary.
-   **Simplicity:** If you know SQL, you can build AI pipelines.
-   **Scale:** Vectorized processing allows batch inference on massive datasets.
