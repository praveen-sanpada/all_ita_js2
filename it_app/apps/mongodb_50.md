# MongoDB — 50+ Topics & Questions

## Important Topics

- Document model & BSON
- Indexes (single/compound/multikey/text/TTL/hashed/partial)
- Aggregation pipeline & optimization
- Replica sets: elections; read prefs
- Transactions & retryable writes
- Sharding; shard key selection
- Change streams; triggers
- Security: roles, TLS, FLE
- Schema design: embed vs reference


## Interview Questions (48)

1) Embed vs reference—how read/write patterns drive the choice.
2) Model one-to-many and many-to-many in MongoDB; trade-offs.
3) Explain ObjectId layout; time component and uniqueness.
4) Compound vs multikey indexes; $elemMatch; index intersection.
5) Use partial indexes to reduce write amplification; examples.
6) Aggregation ordering: push $match/$project early; memory limits.
7) $lookup vs denormalization; pipeline $lookup on sharded collections.
8) Covered queries; how to verify with explain() and winningPlan.
9) TTL indexes for session expiration; automation and caveats.
10) Ascending vs descending in compound indexes; sort coverage.
11) Read preferences and consistency; reading from secondaries.
12) Write concerns (w/j/wtimeout); durability vs latency trade-offs.
13) Retryable writes semantics and idempotency requirements.
14) When to use multi-document transactions; penalties on throughput.
15) Replica set elections; priorities; hidden/arbiter nodes.
16) Sharding: choosing a shard key (cardinality, monotonicity, locality).
17) Detect and mitigate hot shards/jumbo chunks; balancing.
18) Top-N per group aggregation efficiently (bucket & window).
19) Pagination strategies: range queries vs skip/limit.
20) Change streams: resume tokens; at-least-once delivery; scaling.
21) Schema validation with $jsonSchema; enforcement strategies.
22) Capped collections—use cases and constraints.
23) Unique sparse index for optional fields; edge cases.
24) WiredTiger compression and cache tuning; working set size.
25) Backups: mongodump vs snapshots; Oplog PITR basics.
26) Security baseline: users/roles; TLS; client-side FLE.
27) $facet for multi-aggregation; performance considerations.
28) $graphLookup for hierarchies; limits and needed indexes.
29) Avoid full collection scans; use hint() and selective predicates.
30) Handling large arrays; positional operators and $slice.
31) Atomicity guarantees within a single document and implications.
32) Soft deletes and filtered queries; index considerations.
33) Versioned documents and schema evolution techniques.
34) Multi-tenant design patterns and isolation strategies.
35) Bulk writes; ordered vs unordered behavior and performance.
36) Online index builds; write amplification impacts.
37) Resharding considerations; operational risks and planning.
38) Geo indexes and queries; 2dsphere behaviors.
39) Text index stemming, scoring; multi-language fields.
40) Auditing strategies and field-level redaction.
41) Key metrics to monitor (opcounters, locks, queues, cache).
42) When to use $merge/$out; permissions and sharded impacts.
43) Analytical queries: Mongo vs exporting to OLAP systems.
44) Hybrid storage with S3/object stores; patterns.
45) Rollups on ingestion with change streams + aggregations.
46) Data masking for non-prod; secure dumps/restores.
47) Explain() output interpretation; winningPlan and stages.
48) Implementing idempotency at application level for inserts.
