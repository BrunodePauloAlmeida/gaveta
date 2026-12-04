# Gaveta

**A SQL database written from scratch in Rust: pages and B+ trees on disk, a write-ahead log that survives crashes, snapshot transactions for many connections, and a query planner. Every result is checked against SQLite on millions of random queries, and every write is interrupted by forced crashes to prove nothing committed is ever lost.**

A database is the kind of program people trust without looking inside. Gaveta ("drawer") builds one from the bottom up to earn that trust in the open: the file format, the tree that keeps rows sorted, the log that makes a commit durable, the rules that let readers and writers work at once, and the SQL on top. The interesting part is not any single piece but proving that they hold together under crashes, concurrency and odd queries.

## The hard problem

1. **Storage.** Fixed-size pages, a page cache with eviction, and B+ trees for tables and indexes, with splits, merges and overflow pages for long values.
2. **Durability.** A write-ahead log with checkpoints. After a crash at any point, recovery brings back every committed transaction and nothing of the uncommitted ones.
3. **Concurrency.** Snapshot isolation through multiversion rows, several connections at once, and conflict detection for writers.
4. **SQL.** A parser for a defined subset of SQL (tables, indexes, SELECT with joins, grouping, ordering, subqueries, INSERT, UPDATE, DELETE, transactions), a planner that chooses indexes and join orders from statistics, and EXPLAIN to show the plan.
5. **Proof by comparison.** A generator of random schemas, data and queries in the style of sqllogictest, run on Gaveta and on SQLite, with any difference reduced to a minimal case.
6. **Proof by crashing.** A file layer that can stop or lose unsynced writes at any point, used to crash every kind of write many thousands of times.

## How it is checked

- SQLite is the separate reference: same statements, same answers (order-insensitive where SQL leaves order open).
- Crash tests compare the database after recovery with a model of what was committed.
- Concurrency tests look for the anomalies that snapshot isolation forbids.

Exact targets are in [ROADMAP.md](ROADMAP.md).

## Rules this project follows

- Written from scratch: no database libraries in the engine. SQLite is used only in the test harness, as the reference.
- Deterministic tests: the same seed gives the same queries, crashes and results.

## Status

Starting point only. See [ROADMAP.md](ROADMAP.md) and [docs/research.md](docs/research.md).

## Built with

Rust for the engine. The comparison harness drives SQLite through Python's standard `sqlite3` module.

## Setup

```bash
cargo test
```

## License

MIT. See [LICENSE](LICENSE).
