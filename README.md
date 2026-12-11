# Dionei Junior

**Senior Data Engineer · Data platforms · Dublin, Ireland**

I build and run data platforms, with 5+ years of experience across GCP, AWS and Azure. I currently own the GCP data platform at Billor. Before that I worked on data reliability and governance for financial data at Asaas. I hold the Confluent Data Streaming Engineer (Architect) certification. Outside work I am building Runnel, a data extraction tool written in Rust.

## Main project: Runnel

Runnel is declarative extraction from HTTP APIs and SQL databases in one Rust binary. You describe an HTTP API in a YAML manifest, or read PostgreSQL, MySQL, SQL Server, BigQuery, DuckDB or Google Sheets, and Runnel stages the records and publishes them through a commit step, with each stream's cursor state kept in the destination.

- `validate`, `dry-run` and `explain` commands to check a connection before a real run
- Destinations include GCS, S3, Azure Blob, local storage, BigQuery, DuckDB and PostgreSQL; some are still experimental
- `runnel-mcp`, an MCP server, so agents can operate it

Status: release candidate. The repository will be public soon.

## Public projects

| Project | Description |
|---|---|
| [gcp-serverless-data-platform](https://github.com/juniorverli/gcp-serverless-data-platform) | Serverless data platform on GCP: synthetic TPC-H data generated with DuckDB, Pub/Sub, BigQuery, dbt models in bronze, silver and gold layers, Cloud Workflows and Terraform |
| [pokeapi-pipeline](https://github.com/juniorverli/pokeapi-pipeline) | PokéAPI extracted and normalised with dlt into Parquet on object storage, queried with DuckDB in a notebook |
| [duckdb-tpcds-generator](https://github.com/juniorverli/duckdb-tpcds-generator) | TPC-DS benchmark data generated with DuckDB and exported to Parquet |
| [trino-basic-auth-lab](https://github.com/juniorverli/trino-basic-auth-lab) | Trino with password authentication over HTTPS, in Docker Compose |
| [stranger-things-morse-decoder](https://github.com/juniorverli/stranger-things-morse-decoder) | Decodes the Morse code hidden in a Stranger Things trailer with OpenCV |

Planned: a streaming project about flights affected by weather (CDC, Kafka, Flink SQL, Paimon with Iceberg metadata), a lakehouse on open bike-share and weather data from Dublin, Toronto and Montreal (Trino, Apache Polaris, Iceberg, Superset with MCP), and a benchmark of Paimon with Iceberg metadata against native Iceberg.

## What I work on

- Cost-efficient ingestion: a dlt and Cloud Functions extraction framework that costs about US$10–40 a month, against an estimated US$250 a month for an Airbyte VM
- Data reliability: dbt tests for financial datasets with about 16 years of payment history
- Governance and privacy: OpenMetadata, anonymization, and row- and column-level security for GDPR and LGPD
- Medallion architectures with dbt and Databricks
- Natural-language analytics: a dashboard application built on dbt metadata and semantic-layer metrics

## Stack

- **Data:** BigQuery, Databricks, Spark, dbt, Airflow, dlt, DuckDB, Trino, Kafka, Iceberg
- **Languages:** Python, SQL, Rust
- **Cloud and infrastructure:** GCP, AWS, Azure, Terraform, Docker
- **Databases:** PostgreSQL, MySQL, SQL Server, Oracle, Redshift

## Talks

"Building a Modern ELT Pipeline with dbt on BigQuery: From Raw to Gold", Data Science and Engineering Club, Dublin, July 2026.

## Contact

[LinkedIn](https://www.linkedin.com/in/juniorverli/) · [Email](mailto:juniormverli@gmail.com)
