# Atlas — Real-Time Lakehouse & Internal Data Platform

Atlas is a production-inspired data platform designed to demonstrate
modern data engineering and data platform capabilities.

## Objectives

- Support batch and streaming data ingestion.
- Build an open lakehouse on object storage using Apache Iceberg.
- Process data with Apache Spark and Apache Flink.
- Provide reusable ingestion and transformation workflows.
- Enable reliable, observable and governed data products.
- Automate infrastructure and deployment workflows.

## Architecture

The platform will progressively incorporate:

- Ingestion: Python, PostgreSQL, Debezium, Kafka
- Storage: Amazon S3, Apache Iceberg, Parquet
- Processing: Apache Spark, PySpark, Apache Flink
- Transformation: dbt
- Query: Trino
- Orchestration: Apache Airflow
- Infrastructure: AWS, Terraform, Docker, Kubernetes
- Observability: Prometheus, Grafana
- Quality and governance: Great Expectations, OpenMetadata
- CI/CD: GitHub Actions

## Development Principles

- Local-first development to control cloud costs.
- Infrastructure as Code.
- Configuration-driven and reusable components.
- Automated testing and quality checks.
- Explicit architecture decisions.
- Incremental, reviewable changes.

## Project Status

Under active development. See the project documentation for architecture,
decisions and implementation progress.
