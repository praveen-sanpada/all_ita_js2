# Security — 50+ Topics & Questions

## Important Topics

- CIA triad; risk, threat, vulnerability
- AuthN vs AuthZ; MFA
- Network security: firewalls, VPNs, proxies, DMZ
- TLS/PKI; certificates; HSTS/CSP
- Web vulns: OWASP Top 10 (SQLi/XSS/CSRF/SSRF/etc.)
- Secure coding: input validation, output encoding
- Secrets management; key rotation
- Infra security: hardening, least privilege
- Logging/monitoring: SIEM, alerting
- Incident response and forensics


## Interview Questions (49)

1) Differentiate threat, vulnerability, and risk with simple examples.
2) Explain defense-in-depth with layers for a web app.
3) MFA factors and common implementations; phishing-resistant MFA.
4) TLS handshake basics; perfect forward secrecy; cipher suites.
5) PKI components: CAs, CRLs/OCSP; certificate pinning trade-offs.
6) Set security headers: CSP/HSTS/X-Frame-Options/X-Content-Type-Options.
7) SQLi prevention: parameterized queries; ORM pitfalls.
8) XSS types (reflected/stored/DOM) and mitigation strategies.
9) CSRF risks in cookie-based auth; SameSite flags and double-submit tokens.
10) SSRF examples and typical cloud metadata exposure; mitigations.
11) Deserialization attacks; safe serialization formats.
12) IDOR/insecure direct object references; access control checks.
13) Rate limiting and lockout policies to prevent brute force.
14) Password storage best practices; hashing with salt and pepper.
15) JWT security: algorithm confusion, audience/issuer, rotation.
16) OAuth 2.0 grant types and OIDC; PKCE and mobile apps.
17) Session management: fixation, rotation, secure cookie flags.
18) Secure file upload patterns; content-type and malware scanning.
19) CORS misconfigurations; preflight caching; credentialed requests.
20) Clickjacking and frame-busting; sandboxing iframes.
21) Network segmentation; VLAN/zero-trust; microsegmentation.
22) WAF basics; tuning managed rules vs custom rules.
23) Secrets management solutions (Vault/SM/PS) and lease/rotation.
24) Key management with KMS/HSM; envelope encryption.
25) Log integrity and tamper evidence; centralized logging.
26) Security testing: SAST, DAST, IAST; when to run in CI.
27) Threat modeling (STRIDE/LINDDUN) for a new feature.
28) Supply chain risks; dependency signing; SBOM usage.
29) Container security: base images, user, capabilities, seccomp.
30) Kubernetes security: RBAC, NetworkPolicy, admission controls.
31) Cloud security shared responsibility model.
32) GuardDuty vs Inspector vs Security Hub—what they cover.
33) Data classification and DLP controls in SaaS/IaaS.
34) Least privilege IAM policies; boundary and permission set.
35) mTLS between microservices; cert rotation.
36) API security: rate limits, authn/z, schema validation.
37) Replay attack protections; nonce and timestamps.
38) CSRF vs XSS vs CORS—clarify differences and mitigations.
39) Side-channel risks (timing) and constant-time comparisons.
40) Secure secrets in CI/CD; avoiding exposure in logs.
41) Incident response runbook: detection → containment → eradication → recovery.
42) Forensics basics: chain of custody; volatile data priority.
43) Bug bounty program do’s and dont’s; disclosure policies.
44) Ransomware defenses and recovery strategies.
45) Zero trust concepts and implementing stepwise.
46) Privacy regulations (GDPR/CCPA) and engineering impact.
47) Anonymization vs pseudonymization; re-identification risks.
48) Security metrics/KPIs; mean time to detect/respond.
49) Security reviews: checklists for design and code.
