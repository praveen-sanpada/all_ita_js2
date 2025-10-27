# Node.js — 50+ Topics & Questions

## Important Topics

- Event loop phases; microtasks vs macrotasks
- Streams & backpressure; pipeline()
- CommonJS vs ES Modules; top-level await
- Worker threads vs cluster vs child_process
- Error handling; domain deprecation; process events
- Graceful shutdown; signals
- HTTP clients (undici/fetch); AbortController
- Security: prototype pollution; deps audit
- Performance: V8 optimizations; deopts
- Observability: logs, metrics, tracing
- Auth: sessions vs JWT; cookies; CSRF
- CORS & preflight
- Rate limiting & throttling


## Interview Questions (49)

1) Draw the Node event loop and place timers, I/O callbacks, check, close phases.
2) Explain microtasks vs macrotasks ordering for Promises and setTimeout.
3) Buffers vs Streams—use cases; implement a backpressure-aware file proxy.
4) CommonJS vs ESM—interop pitfalls; import cycles; top-level await behavior.
5) When to use worker_threads vs cluster vs child_process; IPC and overhead.
6) Design graceful shutdown: stop accepting, drain keep-alive, close DB/queues.
7) Implement an HTTP client with undici and AbortController with retries.
8) process.nextTick vs setImmediate; starvation risks and fixes.
9) Avoid memory leaks: listeners, timers, closures; diagnostic tools (heap snapshots).
10) What are hidden classes and ICs in V8; avoid de-optimization patterns.
11) Global error handlers for uncaughtException/unhandledRejection—safe use?
12) Structure logs (JSON), correlation IDs; ship to ELK/OTEL.
13) Implement request timeouts and circuit breakers for downstream calls.
14) How to sanitize input and avoid prototype pollution in parsing.
15) Secure cookies (HttpOnly/Secure/SameSite) and CSRF mitigations.
16) CORS configuration with credentials; preflight caching and risks.
17) Rate limiting strategies (token bucket/sliding window) with Redis.
18) Implement health/readiness endpoints; dependency checks.
19) ETag/Cache-Control for caching dynamic responses.
20) Containerization best practices: non-root, distroless, tini, signals.
21) Use async-local-storage to propagate trace IDs across awaits.
22) Implement a request queue/semaphore for per-route concurrency caps.
23) WebSockets vs SSE vs long polling—tradeoffs and examples.
24) HTTP/2 server in Node—benefits and gotchas (header compression, streams).
25) Secure secrets in process.env; rotation; SOPS/Secrets Manager.
26) Design idempotency keys for POST endpoints to prevent duplicates.
27) OpenTelemetry tracing: spans, context, exporters.
28) Implement pagination (offset vs cursor) with stable ordering.
29) Diagnose a slow endpoint: CPU profile, heap, flamegraph workflow.
30) Handle big integers and JSON safely; lossless parsing options.
31) Validate and sanitize payloads with Zod or Joi; error mapping.
32) JWT pitfalls: audience/issuer; rotation; clock skew handling.
33) mTLS between services in Node; client cert validation.
34) Implement structured API errors (RFC7807) with codes and details.
35) Design a robust config loader: env → files → defaults; schema validation.
36) Protect against request smuggling behind proxies; trust proxy settings.
37) Implement multipart streaming upload to S3/GCS without buffering.
38) Build a metrics endpoint for Prometheus; histograms & buckets.
39) Design feature flags and gradual rollout logic in Node services.
40) Explain backpressure in streams and how pipeline() helps.
41) When to prefer worker_threads for CPU-bound tasks; pool design.
42) Use AbortSignal across libraries to cancel in-flight operations.
43) Create a minimal service template (logging, config, health, metrics).
44) Implement A/B or canary routing at app level with headers/flags.
45) Handle SIGTERM/SIGINT correctly in containers; exit codes.
46) Safely parse user-controlled JSON; limits and timeouts.
47) Implement an isomorphic fetch wrapper (Node + browser).
48) Paginate large result sets via keyset pagination; pros/cons.
49) Explain difference between req/res streaming and buffering.
