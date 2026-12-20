# ADR 0001: Local-First Development

- Status: Accepted
- Date: 2026-12-20

## Context

Atlas will use multiple distributed data technologies, including Kafka,
Spark, Flink and Iceberg.

Running all components as managed cloud services during development
would increase cost and make experimentation less convenient.

## Decision

Development will be local-first using Docker and Docker Compose wherever
practical.

AWS will be introduced incrementally for cloud-specific capabilities and
deployment validation.

## Consequences

- Lower initial development costs.
- Reproducible local environments.
- Easier onboarding for other engineers.
- Some differences between local and cloud environments must be tested
  explicitly before production deployment.
