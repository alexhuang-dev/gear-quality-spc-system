# Security Policy

## Supported Versions

The latest tagged release is supported. Older releases may receive fixes when the issue is small and low-risk.

## Data And Secrets

This project is a gear inspection quality analysis system. Do not commit:

- `.env` files
- webhook tokens
- API keys or model provider tokens
- enterprise endpoint credentials
- production measurement data
- customer, supplier, or part-identifying datasets
- generated reports containing proprietary inspection results
- SQLite databases or runtime artifacts

The repository includes `.env.example` with placeholders only.

Use synthetic or anonymized CSV samples for examples, tests, and public issues.

## Runtime Data

Generated runtime files live under `data/`, `test_runs/`, and related local output folders. These should stay local and out of version control.

Ignored examples:

- SQLite history databases
- generated JSON / HTML / SVG / PDF reports
- temporary review databases
- local dashboard caches
- incoming or processed inspection files with sensitive plant data

## Webhook And Alert Boundary

The alert layer is webhook-ready, but real enterprise endpoints must be configured by the deployer. Before exposing the service outside a local environment, add:

- authentication and authorization for API routes
- secret management for webhook credentials
- rate limits and replay protection
- network segmentation review
- audit logging for report delivery and approvals

## Industrial Execution Boundary

The system analyzes inspection data and generates reports. It does not directly control production equipment, PLCs, MES, ERP, SCADA, or actuator systems.

Before connecting it to production workflows, review:

- operator access control
- plant-specific data classification
- report retention policy
- outbound notification allowlists
- environment-specific safety and compliance requirements

## Reporting A Vulnerability

Please open a private security advisory on GitHub if available, or contact the repository owner through GitHub. Include:

- affected version or commit
- reproduction steps
- expected and actual behavior
- whether private inspection data, credentials, or generated reports can be exposed or modified
