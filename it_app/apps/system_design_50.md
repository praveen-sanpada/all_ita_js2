# System Design — 50+ Topics & Questions

## Important Topics

- Requirements & constraints; load estimation
- CAP theorem & PACELC
- Consistency models & replication
- Sharding & partitioning strategies
- Caching (client/edge/app/db); expiry & invalidation
- Message queues & streaming (Kafka/SQS)
- Search & indexing; inverted indexes
- CDN & edge computing
- Storage choices (SQL/NoSQL/Object/Time-series)
- Rate limiting & backpressure
- Idempotency & exactly-once semantics
- Leader election & consensus (Raft)
- Observability: metrics, logs, traces; SLO/SLA/SLI
- Security: authn/z, mTLS, secrets
- Disaster recovery; multi-region; data sovereignty


## Interview Questions (50)

1) Estimate QPS, storage, and bandwidth for a social feed at 10M DAU.
2) Design a URL shortener: hash choice, collisions, DB schema, caching, analytics.
3) Design a rate limiter for APIs (token bucket/sliding window) at scale.
4) Design a real-time chat system: delivery guarantees, presence, scaling.
5) Design a news feed: fanout-on-write vs fanout-on-read; ranking; caching.
6) Design a notification system (email/push/SMS) with retries and dedupe.
7) Design a file storage service (S3-like): metadata, multipart upload, consistency.
8) Design an analytics event ingestion pipeline (Kafka + stream processing).
9) Design a search autocomplete with prefix queries and ranking.
10) Design a video streaming platform: CDN, ABR, origin protection.
11) Design an API gateway with authn/z, rate limits, and observability.
12) Design a ride-hailing dispatch system with geospatial indexing.
13) Design a collaborative document editor (CRDT/OT, conflict resolution).
14) Design a web crawler: politeness, dedupe, storage, and scaling.
15) Design a payment system: idempotency, reconciliation, PCI concerns.
16) Design a geo-distributed database: consistency, replication, failover.
17) Design a feature flag service: consistency, propagation, audit.
18) Design a metrics platform (Prometheus-like) for high cardinality.
19) Design a logging pipeline with indexing and retention policies.
20) Design a leader election mechanism with Raft/ZK/Consul.
21) Design a marketplace with search, recommendations, and inventory.
22) Design a map tile service; caching strategy and updates.
23) Design a URL scanner with sandboxing and reputation scoring.
24) Design a live comments system with moderation and rate limits.
25) Design a schema migration service ensuring zero downtime.
26) Design a multi-tenant SaaS with strong tenant isolation.
27) Design an email service with suppression, bounce handling, DKIM/SPF.
28) Design an IoT ingestion platform with device auth and throttling.
29) Design a fraud detection pipeline with feature stores.
30) Design a CDN log analysis system; near-real-time dashboards.
31) Design an A/B testing platform with exposure and stats engine.
32) Design a cache hierarchy (edge/app/db) and invalidation policy.
33) Design a data lake; governance, schema-on-read, lakehouse patterns.
34) Design a search engine ranking with inverted index and BM25.
35) Design a push notification fanout (WebPush/APNs/FCM).
36) Design a user activity timeline with pagination (cursor-based).
37) Design a short-lived token service with rotation and revocation.
38) Design a distributed lock service (Redlock/ZK) and failure modes.
39) Design a file virus scanning pipeline with isolation.
40) Design a stream processing job with exactly-once semantics.
41) Design an order management system with event sourcing.
42) Design a real-time leaderboard with time windows.
43) Design a recommendation service with offline/online stages.
44) Design a rate-limited web scraping system with headless browsers.
45) Design a global counter with high throughput and accuracy.
46) Design a thumbnailing image service; async processing; CDN.
47) Design a checkout/cart service; idempotency and concurrency control.
48) Design a secrets management system; audit and rotation.
49) Design a push-based configuration service with watch/notify.
50) Design a circuit breaker and bulkhead pattern for microservices.
