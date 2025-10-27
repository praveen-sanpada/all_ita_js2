# Express — 50+ Topics & Questions

## Important Topics

- App vs Router; middleware pipeline
- Routing (params, query, nested routers)
- Error-handling middleware
- Validation & sanitization
- Static files & caching
- CORS & preflight
- Auth (sessions/JWT) & CSRF
- File uploads (multer/busboy)
- Rate limiting & throttling
- API versioning & OpenAPI/Swagger


## Interview Questions (49)

1) Express app vs Router—composition and when to split by domain.
2) Order of middleware execution and why it matters.
3) Write an error-handling middleware supporting sync and async errors.
4) Route params vs query params; validation patterns with Zod/Joi.
5) Implement nested routers (e.g., /users/:id/posts).
6) Build a 404 and 500 handler with JSON error envelopes.
7) ETag/Last-Modified/Cache-Control—configure for static assets.
8) CORS config for credentialed requests with a restricted origin list.
9) Implement rate limiting with Redis (sliding window).
10) Session-based auth vs JWT—when to choose which in Express.
11) Refresh token rotation and revocation endpoints.
12) Protect against CSRF in cookie-based sessions.
13) File upload streaming to S3 with validation; avoid buffering.
14) Add Helmet security headers; CSP and HSTS considerations.
15) Implement pagination/filter/sort; cursor vs offset.
16) Design route versioning; header-based vs path-based.
17) Serve a health/readiness endpoint with DB/queue checks.
18) Write integration tests with supertest for routes and errors.
19) Structure controllers/services; DI and testability.
20) Implement request/response validation and output whitelisting.
21) Return RFC7807 problem+json errors; standardize formats.
22) Implement signed URLs for secure downloads with range support.
23) Use async-local-storage to attach trace IDs to logs.
24) Implement idempotency keys for POST endpoints.
25) Guard against prototype pollution in query/body.
26) How to handle large JSON bodies; size limits and streaming.
27) Rate limit per API key and per-IP simultaneously.
28) Set Secure, HttpOnly, SameSite flags; explain risks if mis-set.
29) Log structured access logs with morgan/winston/pino.
30) Implement authorization middleware (RBAC/ABAC).
31) Protect behind reverse proxy; trust proxy and IP spoofing concerns.
32) Implement gzip/Brotli via compression; CPU vs latency tradeoff.
33) Return pagination Link headers and HATEOAS-style responses.
34) How to avoid CORS preflight for simple requests where possible.
35) Blueprint for OpenAPI documentation and client codegen.
36) Add request timeouts and abort downstream calls on timeout.
37) Implement upload limits and type filters; antivirus hooks.
38) Handle versioned media types and content negotiation.
39) Design a minimal boilerplate Express app with common middlewares.
40) Implement route-level feature flags and canaries.
41) Write a robust auth middleware chain (authn → authz → rate-limit).
42) Enforce JSON schema on inputs and outputs; AJV example.
43) Instrument metrics and traces with OpenTelemetry.
44) Use ETag/If-None-Match for cache validation on JSON endpoints.
45) Implement SSE endpoint for server-push updates.
46) WebSocket handoff and auth in Express apps.
47) Paginate using keyset pagination for performance.
48) Global error envelope with error codes and correlation IDs.
49) Graceful shutdown; drain keep-alive and finish in-flight requests.
