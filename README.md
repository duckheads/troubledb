<div align="center">
  <img src=".github/assets/logo.svg" alt="TroubleDB Logo" width="120" />
  <h1>TroubleDB</h1>
  <p>A lightweight PostgreSQL-dialect DBMS written in Rust, designed to cause pain for developers</p>

<p>
  <img src="https://img.shields.io/badge/Rust-000000?style=flat&logo=rust&logoColor=white" alt="Rust" />
  <img src="https://img.shields.io/badge/Dialect-PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white" alt="PostgreSQL Dialect" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/Status-WIP-yellow?style=flat" alt="Status: WIP" />
  <a href="./CONTRIBUTING.md"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat" alt="PRs Welcome" /></a>
  <a href="https://github.com/duckheads/troubledb/stargazers"><img src="https://img.shields.io/github/stars/duckheads/troubledb?style=flat" alt="GitHub Stars" /></a>
  <a href="https://github.com/duckheads/troubledb/issues"><img src="https://img.shields.io/github/issues/duckheads/troubledb?style=flat" alt="GitHub Issues" /></a>
</p>

<p>
  <a href="#ideology">Ideology</a> •
  <a href="#initial-scope">Initial Scope</a> •
  <a href="#architecture">Architecture</a> •
  <a href="#roadmap">Roadmap</a> •
  <a href="#contributing">Contributing</a> •
  <a href="#license">License</a>
</p>

</div>

---

## Ideology

TroubleDB is a lightweight DBMS designed to be dropped into an application in place of a PostgreSQL instance to catch DBMS usage mistakes:

- **Indexing trade-offs**: Intentionally slows down reads without indexes and slows down writes when indexes are present.
- **Isolation levels**: Introduces engine-level noise that provokes isolation anomalies and conflicts without permanently corrupting user data.
- **Atomicity**: Occasionally throws random errors so that queries not grouped into a transaction expose data inconsistency.
- **Primary–replica replication**: Runs a single process exposing multiple ports to simulate primary–replica replication with noticeable lag.

---

## Initial Scope

- **SQL dialect** (PostgreSQL subset):
  - **DDL**: `CREATE TABLE`, `ALTER TABLE`, `DROP TABLE`, `TRUNCATE`, `CREATE INDEX`, `DROP INDEX`.
  - **Constraints**: `PRIMARY KEY`, `FOREIGN KEY`, `CHECK`.
  - **DML**: `SELECT` (`WHERE`, `JOIN`, `GROUP BY`, `HAVING`), `INSERT`, `UPDATE`, `DELETE`.
  - **TCL**: `BEGIN`, `COMMIT`, `ROLLBACK` (statements outside an explicit transaction run in autocommit mode).
- **Wire protocol**: PostgreSQL Simple Query to start
- **Storage engine**: Page-based disk storage with heap pages, B-Tree, WAL.
- **Replication**: Single process with multiple ports simulating replica asymmetry internally.
- **Configuration**: Environment variables and a TOML configuration file with presets.

---

## Architecture

### Transport

- **Multi-port listeners**: One primary port and N replica ports in a single process.
- **PostgreSQL Wire v3 (Simple Query)**: Custom codec covering handshakes and query flow.
- **Session state**: Per-connection active transaction.
- **Crates**: [`tokio`](https://crates.io/crates/tokio) for async TCP management.

### SQL Frontend

- **Parser**: Delegated to library to parse SQL into an AST.
- **Subset gate**: Rejects SQL constructs outside the supported subset.
- **Analyzer**: Resolves tables, columns, and types against the [`System Catalog`](#system-catalog), producing a bound AST for the [`Planner`](#planner).
- **Crates**: [`sqlparser`](https://crates.io/crates/sqlparser).

### Planner

- **Logical plan**: Converts the bound AST into a tree of relational operators.
- **Rule-based rewrites**: Minimal passes such as predicate pushdown.
- **Physical plan**: Chooses concrete execution operators based on indexes, join strategy and so on.

### Query Executor

- **Execution model**: [Pull-based Volcano](https://habr.com/ru/articles/461699/) executor.
- **Expression evaluator**: Evaluates predicates, projections, and aggregates over rows.
- **Constraints**: Enforces constraints on writes.
- **Chaos hooks**: Invokes the [`Chaos Engine`](#chaos-engine) on sequential scans and index writes.

### Transaction Management

- **Lifecycle**: Manages `BEGIN`, `COMMIT`, `ROLLBACK`, autocommit, and transaction status tracking.
- **MVCC**: Maintains row versions and visibility snapshots according to the active isolation level.
- **Lock manager**: Manages row and table locks with deadlock detection.
- **Chaos hooks**: Invokes the [`Chaos Engine`](#chaos-engine) for safe isolation anomalies and random atomicity errors.

### Storage Engine

#### System Catalog

- **Metadata**: Stores definitions of tables, columns, types, indexes, and constraints.

#### Heap Storage

- **Slotted pages**: Fixed-size pages storing row payloads with stable `(page_id, slot_id)` addresses.
- **Row layout**: Serializes tuples with MVCC version headers and manages free space inside pages.

#### B-Tree Indexes

- **Index pages**: Persistent on-disk B+Tree pages mapping keys to heap tuple addresses.
- **Operations**: Supports lookups, inserts, deletes, and node splits/merges for primary keys and secondary indexes.

#### Disk Manager

- **Page I/O**: Reads, writes, and allocates fixed-size pages in database files.
- **Crates**: [`crc32fast`](https://crates.io/crates/crc32fast) for checksums.

#### WAL

- **Append-only log**: Records mutations and commits with monotonically increasing LSNs.
- **Crates**: [`crc32fast`](https://crates.io/crates/crc32fast) for checksums.

### Replication

- **Read-only enforcement**: Rejects write statements on replica ports with standard PostgreSQL read-only errors.
- **LSN-gated snapshots**: Tracks an independent `applied_lsn` per replica and restricts replica reads to MVCC versions committed at or before that LSN.
- **Asymmetry**: Advances each replica's `applied_lsn` behind the primary WAL according to its lag profile via the [`Chaos Engine`](#chaos-engine).

### Chaos Engine

- **Indexing penalties**: Injects read delays on sequential scans and write delays scaling with the number of table indexes.
- **Isolation noise**: Injects safe, in-memory MVCC anomalies and synthetic lock contention without corrupting persisted data.
- **Atomicity faults**: Probabilistically fails statements or commits with standard PostgreSQL errors to expose missing transactions.
- **Replica lag**: Controls per-replica lag for asymmetric replication.
- **Determinism**: Uses a seed for reproducible runs and records injected faults in server logs only.
- **Crates**: [`fastrand`](https://crates.io/crates/fastrand) for deterministic randomness.

### Configuration & Logging

- **TOML**: Loads server, replica, and chaos settings from a TOML config file with built-in presets.
- **Fail-fast**: Fails fast on missing or invalid required settings.
- **Server-side logging**: Emits structured server logs for queries, errors, and injected chaos events.
- **Crates**: [`tracing`](https://crates.io/crates/tracing), [`tracing-subscriber`](https://crates.io/crates/tracing-subscriber).

---

## Roadmap

### Phase 0 — Project Setup

- [ ] Cargo workspace and module layout.
- [ ] Fail-fast TOML and ENV configuration loader with built-in presets.
- [ ] Structured server-side logging.
- [ ] Minimal `Dockerfile` for local development.

### Phase 1 — Storage Engine Foundations

- [ ] [`Disk Manager`](#disk-manager) with page I/O and [`crc32fast`](https://crates.io/crates/crc32fast) checksums.
- [ ] [`Heap Storage`](#heap-storage) with slotted pages and `(page_id, slot_id)` addressing.
- [ ] [`WAL`](#wal) with LSN ordering, checksums, and startup recovery.
- [ ] [`System Catalog`](#system-catalog) for table, column, index, and constraint metadata.

### Phase 2 — Transport & Core SQL

- [ ] PostgreSQL Wire v3 Simple Query server over [`tokio`](https://crates.io/crates/tokio).
- [ ] [`SQL Frontend`](#sql-frontend) using [`sqlparser`](https://crates.io/crates/sqlparser), subset gate, and catalog analyzer.
- [ ] Rule-based [`Planner`](#planner) and pull-based Volcano [`Query Executor`](#query-executor).
- [ ] Basic table DDL and CRUD (`SELECT`, `WHERE`, `INSERT`, `UPDATE`, `DELETE`).

### Phase 3 — Indexes, Constraints & Queries

- [ ] On-disk [`B-Tree Indexes`](#b-tree-indexes) and `IndexScan` selection in [`Planner`](#planner).
- [ ] Constraint enforcement (`PRIMARY KEY`, `FOREIGN KEY`, `CHECK`).
- [ ] `JOIN`, `GROUP BY`, aggregates, and `HAVING`.

### Phase 4 — Transactions & Isolation

- [ ] `BEGIN`, `COMMIT`, `ROLLBACK`, and autocommit lifecycle.
- [ ] `MVCC` tuple versioning and snapshot visibility rules.
- [ ] `Lock manager` with row/table locks and deadlock detection.
- [ ] SQL isolation levels.

### Phase 5 — Chaos Engine

- [ ] Deterministic seeded PRNG ([`fastrand`](https://crates.io/crates/fastrand)) and stealth server-side chaos logs.
- [ ] Indexing penalties (slow `SeqScan`, write delay per table index).
- [ ] Safe in-memory isolation noise and synthetic lock contention.
- [ ] Probabilistic atomicity faults (mid-statement / commit errors).

### Phase 6 — Replication & Asymmetry

- [ ] Multi-port primary and replica listeners in a single process.
- [ ] Read-only enforcement on replica ports.
- [ ] Per-replica `applied_lsn` snapshots with asymmetric lag profiles.

### Post-MVP

- [ ] PostgreSQL Wire v3 Extended Query protocol (prepared statements for drivers and ORMs).
- [ ] Minimal `pg_catalog` compatibility for clients and tools.
- [ ] Buffer pool caching

---

## Contributing

- [CODING_STANDARDS.md](./CODING_STANDARDS.md)
- [CONTRIBUTING.md](./CONTRIBUTING.md)
- [.github/AI_POLICY.md](./.github/AI_POLICY.md)

---

## License

Licensed under the [Apache License, Version 2.0](./LICENSE).
