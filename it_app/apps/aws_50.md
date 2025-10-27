# AWS — 50+ Topics & Questions

## Important Topics

- Global infrastructure: Regions/AZs/Edge
- EC2/ASG/ELB basics
- S3 storage classes & policies
- IAM: users/roles/policies/MFA
- VPC: subnets, route tables, NAT/IGW, SG vs NACL
- RDS vs DynamoDB; Aurora
- Lambda & serverless; API Gateway
- CloudFront & edge security
- CloudWatch/CloudTrail; logging & alarms
- KMS & encryption; Secrets Manager
- ECS/EKS/Fargate; container orchestration
- Networking: Route53, PrivateLink, VPC endpoints
- Security: WAF/Shield/GuardDuty/Inspector
- IaC: CloudFormation/SAM/CDK/Terraform


## Interview Questions (50)

1) Explain AWS global infrastructure and the difference between Regions and AZs.
2) When to choose EC2 vs Lambda for a workload; cost and scaling considerations.
3) Compare EC2 pricing models: on-demand, reserved, spot, savings plans.
4) Design a highly available web app across multiple AZs with ALB and ASG.
5) S3 storage classes (Standard/IA/Glacier); lifecycle policies and costs.
6) S3 bucket policies vs IAM policies; least privilege examples.
7) S3 encryption options: SSE-S3, SSE-KMS, SSE-C; trade-offs and key rotation.
8) Host a static site on S3 + CloudFront; invalidations and OAC security.
9) IAM users vs roles vs groups; identity-based vs resource-based policies.
10) MFA, temporary credentials (STS/AssumeRole), and cross-account access.
11) VPC basics: public/private subnets; IGW vs NAT; route tables.
12) Security Groups vs NACLs; stateful vs stateless; typical rules.
13) Private connectivity to AWS services using VPC endpoints (gateway/interface).
14) Design a VPC with multi-tier app (web/app/db) and least privilege traffic.
15) RDS engines; Multi-AZ vs Read Replicas; failover behavior.
16) Aurora vs RDS MySQL/Postgres; serverless Aurora use cases.
17) DynamoDB capacity modes; partition keys; hot partitions and scaling.
18) DynamoDB Streams and Lambda triggers; change data capture patterns.
19) API Gateway REST vs HTTP APIs; integrations and authorizers.
20) Lambda cold start considerations; provisioned concurrency.
21) Event-driven architectures with SQS/SNS/EventBridge + Lambda.
22) CloudWatch metrics/logs/alarms; Logs Insights queries for troubleshooting.
23) CloudTrail vs CloudWatch; auditing and governance.
24) Encrypt data at rest and in transit; KMS key policies and grants.
25) WAF: managed rules vs custom; protecting against common attacks.
26) GuardDuty and Inspector: differences and when to enable.
27) ECS vs EKS vs Fargate; choosing for container workloads.
28) Service discovery and mesh (App Mesh) for microservices.
29) Blue/green and canary deployments with CodeDeploy and ALB.
30) CI/CD with CodePipeline/CodeBuild/CodeDeploy; artifacts and approvals.
31) Route53 routing policies (weighted, latency, failover, geolocation).
32) Edge optimizations with CloudFront; signed URLs vs signed cookies.
33) Multi-account strategy with AWS Organizations and SCPs.
34) S3 cross-region replication and KMS considerations.
35) Backups and DR: RPO/RTO; pilot light vs warm standby vs multi-site.
36) EBS snapshots and restores; incremental backups.
37) Systems Manager Parameter Store vs Secrets Manager.
38) Cost optimization: tagging, budgets, Trusted Advisor, rightsizing.
39) Autoscaling policies and target tracking for EC2 and ECS services.
40) Network Load Balancer vs Application Load Balancer use cases.
41) ALB sticky sessions and stateless service design.
42) VPC peering vs Transit Gateway vs PrivateLink.
43) Implementing Private CA and mTLS within AWS.
44) Control Tower and Account Factory for baseline governance.
45) Detect and remediate S3 public buckets at scale.
46) Design cross-region active-active architecture; data replication patterns.
47) Monitoring container workloads with CloudWatch Container Insights.
48) Use Athena + Glue for querying S3 data lakes; partitions and costs.
49) Incident response runbooks using Lambda/SSM automation.
50) Secure hybrid connectivity: Direct Connect vs Site-to-Site VPN.
