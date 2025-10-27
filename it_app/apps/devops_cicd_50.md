# DevOps / CI-CD — 50+ Topics & Questions

## Important Topics

- Source control workflows (GitFlow/Trunk-based)
- CI pipelines: build/test/lint/scan
- Artifact repositories; SBOM; provenance
- Containers: Dockerfiles, multi-stage
- Orchestration: Kubernetes, Helm, Kustomize
- IaC: Terraform/CloudFormation
- Observability: Prometheus/Grafana; ELK/EFK
- Security: SAST/DAST/Secrets scanning
- Release strategies: blue-green/canary
- Incident management & SLOs


## Interview Questions (49)

1) Compare trunk-based vs GitFlow; impact on release cadence.
2) Design a CI pipeline for a monorepo with caching and matrix builds.
3) Create an SBOM and sign artifacts; why provenance matters (SLSA).
4) Write an efficient multi-stage Dockerfile for a Node service.
5) Choose base images; distroless vs alpine; non-root users.
6) Implement Docker layer caching in CI for faster builds.
7) Kubernetes deployment vs StatefulSet vs DaemonSet use cases.
8) Service exposure via Ingress vs LoadBalancer vs NodePort.
9) ConfigMap vs Secret; encryption at rest; sealed-secrets.
10) Horizontal Pod Autoscaler signals and tuning pitfalls.
11) RollingUpdate vs Recreate vs blue-green vs canary in K8s.
12) Helm charts vs Kustomize; templating vs overlays.
13) Terraform state management; backends and locking.
14) Idempotent Terraform plans; drift detection and remediation.
15) Set up GitHub Actions with reusable workflows and environments.
16) Jenkins pipeline (declarative) with parallel stages and approvals.
17) Implement dynamic environments (preview apps) per PR.
18) Circuit breaker and retry strategies at ingress/service mesh.
19) Service mesh (Istio/Linkerd) for mTLS, retries, and observability.
20) Centralized logging stack (EFK); parsing JSON logs.
21) Prometheus metrics: counters, gauges, histograms; RED/USE.
22) Alerting: SLO-based burn-rate alerts; paging policies.
23) On-call runbooks and incident response; postmortems.
24) Secrets management (Vault/SM/PS); rotation and leasing.
25) Supply chain security: signing images (cosign), policy (OPA/Gatekeeper).
26) Image scanning (Trivy/Grype) and dependency scanning (Snyk).
27) Blue/green deployment via ALB and weighted routing.
28) Canary deployments with progressive delivery (Argo Rollouts/Flagger).
29) GitOps with ArgoCD/Flux; reconcile loops and drift.
30) Database migrations in CI/CD; gating and rollback.
31) Feature flags vs environment toggles; kill switches.
32) Caching build artifacts and test results across jobs.
33) Test pyramid in pipelines; e2e vs integration vs unit.
34) Chaos engineering: fault injection and validation in staging.
35) Policy as code (OPA/Conftest) to enforce guardrails in CI.
36) Multi-cloud cluster federation; kubeconfig and contexts.
37) K8s resource limits/requests; eviction; QoS classes.
38) Autoscaling infra (Cluster Autoscaler, Karpenter).
39) Runtime security: Falco; audit logs; syscall rules.
40) Image pull policies and private registries; caching.
41) Argo Workflows for data/ML pipelines vs CI pipelines.
42) SBOM attestation upload to artifact repository.
43) S3/Artifactories for artifacts; retention and immutability.
44) CD pipeline with manual approval and rollback strategy.
45) Progressive delivery KPIs and automated rollback signals.
46) Zero-downtime deploy of stateful services; readiness & preStop hooks.
47) Disaster recovery drills for pipelines and infrastructure.
48) Cost monitoring for CI/CD runners and clusters.
49) Implementing pre-commit hooks and conventional commits.
