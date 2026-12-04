# Research notes

Facts checked on 4 December 2026.

## Testing a SQL engine by comparison: sqllogictest

- Sqllogictest is a program from the SQLite project that verifies an SQL engine computes correct results by comparing them with the answers of other engines to the same queries. It is engine-neutral.
- It works in two modes: completion (run a prototype script on a reference engine and record the results) and validation (run the full script and check the results).
- It is concerned only with correct results: not performance, index use, disk or memory use, transactions or concurrency. Those need their own tests here.
- The SQLite documentation says SLT compared SQLite with PostgreSQL, MySQL, Microsoft SQL Server and Oracle 10g on 7.2 million queries (1.12 GB of test data).

## How SQLite tests crashes

- SQLite inserts an alternative virtual file system that lets the test harness simulate the state of the database file after a crash, and checks for corruption with an integrity check. Gaveta's fault-injecting file layer follows the same idea.

## Standard references

- Write-ahead logging and recovery: the ARIES family of algorithms (Mohan and others, ACM Transactions on Database Systems, 1992).
- B+ trees: Comer, "The Ubiquitous B-Tree", ACM Computing Surveys, 1979.
- Snapshot isolation and its anomalies: Berenson and others, "A Critique of ANSI SQL Isolation Levels", SIGMOD 1995.

SQLite is in the public domain and ships with Python's standard library, so the harness can use it offline.
