# Intro to dbt (Data Build Tool)

![dbt Workflow](/assets/bonus_dbt_intro.png)

## What is dbt?
**dbt (data build tool)** is a transformation workflow that lets you quickly and collaboratively deploy analytics code following software engineering best practices like modularity, portability, CI/CD, and documentation.

## Why use dbt with Snowflake?
1.  **SQL-First:** Write business logic in standard SQL `SELECT` statements (Models). dbt handles the DDL (Create Table/View/Merge).
2.  **Testing:** Built-in data quality tests (`unique`, `not_null`, `relationships`) ensure trust.
3.  **Documentation:** Auto-generates linege graphs and data dictionaries.
4.  **Version Control:** Everything is code (Git), enabling collaboration and safe deployments.

## The Workflow
1.  **Develop:** Write models in `.sql` files using Jinja templating (e.g., `{{ source('raw', 'orders') }}`).
2.  **Test:** Run `dbt test` to validate assumptions.
3.  **Deploy:** Schedule jobs in dbt Cloud or Airflow to materialize tables in Snowflake.
