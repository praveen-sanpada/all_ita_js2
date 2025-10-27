# MySQL — 50+ Topics & Questions

## Important Topics

- InnoDB internals (MVCC, redo/undo, doublewrite)
- Transactions & ACID; autocommit
- Isolation levels & anomalies; gap/next-key locks
- Indexes & sargability; covering indexes
- EXPLAIN/EXPLAIN ANALYZE; cost-based optimizer
- Joins & join order; driving tables
- Normalization vs denormalization; constraints
- Views, triggers, stored procedures/functions
- Partitioning; time-series; pruning
- Replication; backups; PITR; failover


## Interview Questions (50)

1) Explain MVCC in InnoDB and how snapshots are created with undo logs.
2) Contrast READ COMMITTED vs REPEATABLE READ vs SERIALIZABLE with examples.
3) What are gap locks/next-key locks and how do they prevent phantoms?
4) Design an optimal composite index for WHERE a=? AND b>? ORDER BY c DESC.
5) Interpret EXPLAIN output: type, key_len, rows, filtered, extra.
6) When is a covering index helpful; what are the downsides of SELECT *?
7) How does MySQL choose join order; when to use STRAIGHT_JOIN?
8) Detect and fix N+1 queries; EXISTS vs IN; semijoin strategies.
9) When to use FULLTEXT; stemming, stop words, and language limitations.
10) Partitioning pros/cons; effects on PK/FK; pruning correctness.
11) Handle deadlocks and implement transaction retry with backoff.
12) Idempotent insert/update patterns: INSERT ... ON DUPLICATE KEY UPDATE.
13) Temporary vs derived tables; optimizer materialization.
14) Hot counters and contention; atomic updates and sharding counters.
15) Redo/undo logs and doublewrite buffer; crash safety implications.
16) Backup strategies: logical vs physical; binlog-based PITR steps.
17) Charset/collation choices; case-insensitive comparisons issues.
18) Triggers vs application logic; coupling and performance trade-offs.
19) Updatable views; security barriers and limitations.
20) Plan stability; optimizer hints; managed plans.
21) Index maintenance; ANALYZE/OPTIMIZE TABLE effects.
22) Isolation anomalies demos and fixes.
23) Design orders/payments schema with referential integrity.
24) Implement soft deletes with filtered unique constraints.
25) Window functions for running totals; gaps & islands.
26) CTEs vs subqueries; optimization barriers & readability.
27) Pagination: OFFSET/LIMIT vs keyset pagination trade-offs.
28) Archive large tables; partition strategy and compression.
29) Find and analyze slow queries (performance_schema/sys, pt-query-digest).
30) AUTO_INCREMENT vs UUID/ULID PKs; index fragmentation considerations.
31) Avoid long transactions and lock contention; best practices.
32) Replication with GTID; failover basics and pitfalls.
33) Semi-sync replication; commit latency vs safety.
34) Read/write splitting; ensuring read-your-writes consistency.
35) Constraints vs app validation; ON DELETE/UPDATE semantics.
36) Generated columns and functional indexes; use cases.
37) JSON type and indexing via virtual columns; trade-offs.
38) Security: users, roles, grants, SSL/TLS; least privilege.
39) Plan a zero-downtime migration with pt-online-schema-change.
40) COUNT(*) performance and accurate estimates; optimizations.
41) Clustered vs secondary indexes in InnoDB; implications.
42) Diagnose deadlocks (SHOW ENGINE INNODB STATUS) and remediation.
43) Hotspot mitigation for sequential PKs; reverse indexes/auto-sharding.
44) Multi-tenant schema design: separate DB vs shared tenant_id.
45) EXPLAIN ANALYZE to compare estimated vs actual; tuning loop.
46) Temporary tables to simplify queries; memory vs disk tradeoffs.
47) Remove unused indexes safely; detecting via performance_schema.
48) Replica lag detection and mitigation strategies.
49) Time-series schema; retention; partition maintenance.
50) Handling large text/blob fields; offloading to object storage.
