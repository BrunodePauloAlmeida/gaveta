# Roadmap

## Where this is going

A small but real SQL database that never loses a committed transaction, agrees with SQLite on a defined subset of SQL, and shows why it chose each plan.

## Constraints

- The workspace desktop has no internet. The engine uses no outside crates; SQLite is reached only from the test harness through Python's standard library.
- The SQL subset is written down before the planner is built, and every comparison stays inside it.

## Phases

### 1. Pages and B+ trees
- [ ] Page format, page cache with eviction
- [ ] B+ tree insert, delete, range scan, splits and merges, overflow pages
- [ ] Structural checker for every tree invariant

### 2. Write-ahead log and recovery
- [ ] Log records, commit, checkpoints
- [ ] Recovery after a crash at any point
- [ ] Fault-injecting file layer: stop at any write, drop unsynced writes

### 3. Transactions
- [ ] Multiversion rows, snapshot isolation, writer conflicts
- [ ] Several connections at once; garbage collection of old versions

### 4. SQL
- [ ] Written SQL subset; parser and name resolution
- [ ] Executor: scans, index lookups, joins, grouping, ordering, subqueries
- [ ] Planner with statistics; EXPLAIN

### 5. Proof harness
- [ ] Random schema, data and query generator in the sqllogictest style
- [ ] Differential runs against SQLite; reduction of failing cases to a minimum
- [ ] Concurrency anomaly tests

### 6. Speed
- [ ] Bulk insert, index build, cache tuning, benchmarks

## Done means

- 1,000,000 random queries inside the subset give the same results as SQLite.
- 10,000 forced crashes in the middle of writes, with no committed transaction lost and no uncommitted change visible after recovery.
- Every B+ tree passes the structural checker after every operation in 100,000 random operation sequences.
- No anomaly forbidden by snapshot isolation in 10,000 random concurrent histories.
- 1,000,000 rows inserted in under 10 seconds, and an indexed lookup in under 1 ms, on the workspace machine.
- Same seed, same queries, crashes and results.

## Open decisions

- Exact SQL subset (types, NULL rules, which functions).
- Page size and cache size defaults.
- Whether to support serializable isolation later, on top of snapshots.

## Later

- A network protocol so other programs can connect.
- Serializable snapshot isolation.
