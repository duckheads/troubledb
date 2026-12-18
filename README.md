# TroubleDB

A lightweight PostgreSQL-dialect database written in Rust, designed to cause pain for developers

## Ideology

TroubleDB is a lightweight and Docker-friendly database designed to be dropped into an application in place of a real PostgreSQL instance in order to surface common database mistakes during development:

- **Indexing trade-offs**: Intentionally slows down reads without indexes and slows down writes when indexes are present.
- **Isolation levels**: Introduces engine-level noise that provokes isolation anomalies and conflicts without permanently corrupting user data.
- **Atomicity**: Occasionally throws random errors so that queries not grouped into a transaction expose data inconsistency.
- **Primary–replica replication**: Runs a single process exposing multiple ports to simulate primary–replica replication with noticeable lag.

## Initial Scope

- **SQL dialect** (PostgreSQL subset):
  - **DDL**: `PRIMARY KEY`, `FOREIGN KEY`, `CHECK`.
  - **DML**: `SELECT`, `WHERE`, `JOIN`, `GROUP BY`, `HAVING`.
- **Wire protocol**: PostgreSQL Simple Query to start
- **Storage engine**: Page-based disk storage with heap pages, B-Tree, WAL.
- **Replication**: Single process with multiple ports simulating replica asymmetry internally.
- **Configuration**: Environment variables and a TOML configuration file with presets.

## Architecture

## Roadmap

## Contributing

- [CODING_STANDARDS.md](./CODING_STANDARDS.md)
- [CONTRIBUTING.md](./CONTRIBUTING.md)
- [.github/AI_POLICY.md](./.github/AI_POLICY.md)

## License

Licensed under the [Apache License, Version 2.0](./LICENSE).
