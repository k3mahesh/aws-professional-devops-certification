# 🎯 AWS Certified DevOps Engineer - Professional (DOP-C02) Master 23-Day Roadmap

> **Author / Trainer**: Senior Certification Trainer (20+ Years Professional Experience)  
> **Exam Date**: August 20, 2026  
> **Preparation Window**: July 29, 2026 – August 20, 2026 (23 Days)  
> **Target Passing Score**: 850+ / 1000 (Passing score: 750)

---

## 🧭 Executive Strategy & Trainer Blueprint

Passing the **AWS Certified DevOps Engineer - Professional (DOP-C02)** exam requires more than simple service definitions. The DOP-C02 exam evaluates your capability to **automate, secure, scale, log, monitor, and maintain** complex, multi-account, resilient cloud environments on AWS.

### 🔑 The 4 Pillars of DOP-C02 Success:
1. **Multi-Account Architecture Thinking**: AWS Organizations, Control Tower, SCPs, Cross-Account IAM Roles, Cross-Account S3/KMS Bucket Policies, and Centralized Logging.
2. **Automated Deployment & Rollback**: Zero-downtime deployment strategies (Blue/Green, Canary, Rolling), CodePipeline + CodeDeploy triggers, CloudFormation Rollback Configuration, and SSM Automation.
3. **Event-Driven Auto-Remediation**: EventBridge -> Lambda / SSM Automation -> AWS Config Rules / GuardDuty finding response without manual intervention.
4. **Observability & Log Aggregation**: CloudWatch Logs Insights, Subscription Filters -> Kinesis Data Firehose -> OpenSearch / S3, AWS X-Ray distributed tracing, and metric anomaly detection.

---

## 📊 Exam Domain Breakdown

| Domain | Domain Name | Weight | Target Preparation Days |
| :--- | :--- | :--- | :--- |
| **Domain 1** | SDLC Automation | **22%** | Days 1 – 4 (Jul 29 – Aug 1) |
| **Domain 2** | Configuration Management and IaC | **17%** | Days 5 – 8 (Aug 2 – Aug 5) |
| **Domain 3** | Resilient Cloud Solutions | **15%** | Days 9 – 11 (Aug 6 – Aug 8) |
| **Domain 4** | Monitoring and Logging | **15%** | Days 12 – 14 (Aug 9 – Aug 11) |
| **Domain 5** | Incident and Event Response | **14%** | Days 15 – 17 (Aug 12 – Aug 14) |
| **Domain 6** | Security and Compliance | **17%** | Days 18 – 20 (Aug 15 – Aug 17) |
| **Final Sprint**| Practice Exams & Revision | **—** | Days 21 – 23 (Aug 18 – Aug 20) |

---

## 📅 Day-by-Day Master Curriculum

---

### 🚀 PHASE 1: SDLC Automation (Domain 1 | 22% Weight)
**Focus**: CI/CD pipelines, deployment strategies, cross-account artifact sharing, container & serverless deployments.

#### 📌 Day 1 (July 29): AWS Code Suite Core & Deployment Strategies
- [ ] **AWS CodeCommit, CodeBuild, CodeDeploy, CodePipeline**:
  - CodeBuild `buildspec.yml` structure (phases: install, pre_build, build, post_build, artifacts, cache).
  - CodeDeploy AppSpec file specification (`appspec.yml` for EC2/On-Prem, ECS, Lambda).
  - CodeDeploy Deployment Configurations: `CodeDeployDefault.OneAtATime`, `CodeDeployDefault.HalfAtATime`, `CodeDeployDefault.AllAtOnce`, custom canary/linear configs.
- [ ] **Deployment Strategy Comparison**:
  - **In-Place / Rolling**: Downtime risk, capacity reduction vs cost savings.
  - **Blue/Green**: Zero downtime, instant rollback, target groups switching via ALB/Route 53.
  - **Canary**: Shift 10% traffic for X minutes, monitor CloudWatch alarms, auto-rollback on alarm breach.
  - **Linear**: Shift X% traffic every Y minutes.
- [ ] **Exam Scenario Mastered**: Configuring CodeDeploy Hooks (`BeforeInstall`, `AfterInstall`, `ApplicationStart`, `ValidateService`, `BeforeBlockTraffic`, `AfterBlockTraffic`) and handling hook script failures.

#### 📌 Day 2 (July 30): Advanced CI/CD Pipelines & Cross-Account Deployment Architecture
- [ ] **Cross-Account CI/CD Pipelines**:
  - Centralized DevOps Account hosting CodePipeline vs Stage/Prod Target Accounts.
  - S3 Artifact Bucket setup with Customer Managed KMS Keys (CMK) enabled for cross-account decryption.
  - S3 Bucket Policy allowing Target Accounts `s3:GetObject` / `s3:PutObject`.
  - KMS Key Policy allowing Target Account IAM Roles `kms:Decrypt`, `kms:GenerateDataKey`.
  - CodePipeline action configuration using `RoleArn` to assume execution roles in target accounts.
- [ ] **CodePipeline Trigger Mechanics**:
  - EventBridge rules vs Polling for CodeCommit/S3 source actions.
  - Webhooks for GitHub / Bitbucket integrations (Secret token validation, IP whitelisting).
- [ ] **Exam Scenario Mastered**: Solving cross-account permission denied errors during CodeDeploy steps in multi-account pipelines.

#### 📌 Day 3 (July 31): Container & Serverless CI/CD Automation
- [ ] **ECS & EKS Deployment Pipelines**:
  - ECS Blue/Green deployments using CodeDeploy + AWS Fargate / EC2 launch types.
  - Dual Target Groups (`TargetGroup1`, `TargetGroup2`) configuration on ALB.
  - CodeDeploy `taskdef.json` and `appspec.yaml` parameter overrides.
  - EKS CI/CD: CodeBuild running `kubectl` / `helm` with IAM roles mapped via `aws-auth` ConfigMap or EKS Pod Identity.
- [ ] **Serverless CI/CD (AWS SAM & Lambda)**:
  - Lambda Traffic Shifting: `DeploymentPreference` types (`Canary10Percent10Minutes`, `Linear10PercentEvery1Minute`).
  - Pre-traffic (`PreTraffic`) and Post-traffic (`PostTraffic`) validation Lambda functions.
  - Automatic rollback on CloudWatch Alarm triggering during traffic migration.
- [ ] **Exam Scenario Mastered**: ECS deployment failure due to health check timeouts vs task definition revision mismatch.

#### 📌 Day 4 (August 1): Quality Gates, Automated Testing & Pipeline Security
- [ ] **Pipeline Quality Gates & Approval Actions**:
  - Manual Approval steps in CodePipeline integrated with SNS notifications and IAM permissions.
  - Automated security scanning in CodeBuild (SAST/DAST integration like SonarQube, Trivy, Snyk).
  - Gating pipeline progression based on CloudWatch Synthetics canary results.
- [ ] **Artifact Management & Caching**:
  - CodeBuild caching strategies (S3 cache vs Local Docker layer cache / Source cache).
  - CodeArtifact setup: Upstream repositories, domain policies, package versioning, VPC Endpoints for CodeArtifact.
- [ ] **AWS CodeGuru** ⚠️ NEW — HIGH YIELD:
  - CodeGuru Reviewer: Automated PR code analysis for security vulnerabilities, resource leaks, concurrency bugs.
  - CodeGuru Profiler: Runtime CPU/memory hotspot detection with heap summary recommendations.
  - Integration with CodeCommit and GitHub via repository association.
- [ ] **Amazon ECR Deep Dive** ⚠️ NEW — HIGH YIELD:
  - Lifecycle Policies: Expire untagged/old images automatically to control storage costs.
  - Enhanced Scanning (Amazon Inspector): Continuous OS + package vulnerability scanning (vs Basic on-push only).
  - Cross-Account Access via ECR repository resource policy.
  - Pull-Through Cache: Mirror Docker Hub / Quay images into private ECR registry.
- [ ] **Lambda Versions, Aliases & Provisioned Concurrency** ⚠️ NEW — HIGH YIELD:
  - Versions: Immutable code+config snapshots. Aliases: Named pointers (PROD, STAGING) with weighted routing.
  - Weighted Alias: Route 90% to v5, 10% to v6 for canary traffic shifting.
  - Provisioned Concurrency: Pre-warm execution environments to eliminate cold start latency.
- [ ] **Exam Scenario Mastered**: Accelerating CodeBuild build times for Docker images using local caching and Amazon ECR caching layers.

---

### 🛠️ PHASE 2: Configuration Management & IaC (Domain 2 | 17% Weight)
**Focus**: CloudFormation advanced patterns, AWS CDK, Systems Manager (SSM), AppConfig, Elastic Beanstalk.

#### 📌 Day 5 (August 2): Advanced Infrastructure as Code (AWS CloudFormation)
- [ ] **CloudFormation Core Architecture**:
  - Nested Stacks (`AWS::CloudFormation::Stack`) vs StackSets (`AWS::CloudFormation::StackSet`).
  - StackSets deployment targets (AWS Organizations OUs, Auto-deployment to new accounts, Concurrency & Failure Tolerance).
  - Dynamic References (`{{resolve:ssm:...}}`, `{{resolve:secretsmanager:...}}`).
  - Exporting / Importing Outputs (`Fn::ImportValue`) & managing tight stack coupling.
- [ ] **Safe Deployment Controls & Drift Management**:
  - Change Sets (Previewing resource changes before execution).
  - Drift Detection (Detecting manual out-of-band changes to stack resources).
  - Stack Policies (Preventing accidental updates/deletions of critical resources like DBs).
  - `DeletionPolicy` (`Retain`, `Snapshot`, `Delete`) and `UpdateReplacePolicy`.
  - Custom Resources (`AWS::CloudFormation::CustomResource`) backed by Lambda / SNS.
- [ ] **Exam Scenario Mastered**: Resolving `UPDATE_ROLLBACK_FAILED` state using `ContinueUpdateRollback` with skip resource options.

#### 📌 Day 6 (August 3): AWS CDK, SAM, AppConfig & Feature Toggles
- [ ] **AWS Cloud Development Kit (CDK)**:
  - CDK Constructs (L1, L2, L3 patterns), CDK Stacks, CDK Pipelines (self-mutating pipelines).
  - `cdk synth`, `cdk diff`, `cdk deploy` commands and bootstrap stack management (`CDKToolkit`).
- [ ] **AWS AppConfig & Dynamic Configuration**:
  - AppConfig Components: Application, Environment, Configuration Profile, Deployment Strategy.
  - Dynamic feature toggles without redeploying code or restarting applications.
  - Validators (JSON Schema or Lambda functions) to reject invalid configuration deployments.
  - Automated Rollback triggered by CloudWatch Alarms during configuration rollout.
- [ ] **Exam Scenario Mastered**: Safely deploying runtime configuration changes to a fleet of microservices with zero downtime and instant auto-rollback upon elevated error rates.

#### 📌 Day 7 (August 4): AWS Systems Manager (SSM) Suite Deep Dive
- [ ] **SSM Parameter Store vs AWS Secrets Manager**:
  - Parameter Store: Standard vs Advanced parameters, hierarchy, KMS encryption, parameter policies (expiration/notification).
  - Secrets Manager: Automatic secret rotation via Lambda, multi-region secret replication, cross-account secret access.
- [ ] **SSM Fleet Management & Automation**:
  - SSM Agent installation, IAM Instance Profiles (`AmazonSSMManagedInstanceCore`).
  - State Manager: Enforcing instance configuration state (e.g., anti-virus updates, logging agents).
  - Patch Manager: Patch Baselines, Maintenance Windows, Patch Groups, compliance reporting.
  - Run Command: Executing scripts across EC2 fleets without SSH keys.
  - SSM Automation Documents: Executing complex operational workflows across accounts.
- [ ] **Exam Scenario Mastered**: Automating OS patch compliance across hybrid and multi-account EC2 fleets with zero SSH exposure.

#### 📌 Day 8 (August 5): Elastic Beanstalk & Hybrid Configuration Management
- [ ] **AWS Elastic Beanstalk Configuration**:
  - Saved Configurations, `.ebextensions` config files, `.platform` hooks.
  - Deployment Policies: All at once, Rolling, Rolling with additional batch, Immutable, Traffic splitting.
  - Leader Election & Cron Jobs on Beanstalk worker environments (`cron.yaml`).
- [ ] **Image Builder & Golden AMI Pipelines**:
  - EC2 Image Builder: Image Pipelines, Recipes, Infrastructure Configurations, Distribution Settings.
  - Golden AMI distribution across accounts with AMI sharing and encrypted KMS keys.
- [ ] **Exam Scenario Mastered**: Migrating legacy Elastic Beanstalk blue/green deployments to immutable deployments with health checks.

---

### 🌐 PHASE 3: Resilient Cloud Solutions (Domain 3 | 15% Weight)
**Focus**: Multi-Region architectures, High Availability, Disaster Recovery (RTO/RPO), Route 53, Auto Scaling.

#### 📌 Day 9 (August 6): Route 53, Global Traffic Steering & Fault Tolerance
- [ ] **Amazon Route 53 Advanced Routing**:
  - Routing Policies: Failover, Latency-Based, Geolocation, Geoproximity (Traffic Flow), Weighted, Multi-Value Answer.
  - Route 53 Health Checks: Endpoint monitoring, Calculated health checks, CloudWatch metric health checks.
  - Private Hosted Zones & Cross-VPC / Cross-Account DNS Resolution via Route 53 Resolver Rules & Endpoints.
- [ ] **AWS Application Recovery Controller (ARC)**:
  - Routing Control & Readiness Checks for multi-region active-active and active-passive architectures.
  - AWS Global Accelerator: Static Anycast IP addresses, traffic dial adjustments, endpoint group health checks.
- [ ] **Exam Scenario Mastered**: Configuring seamless DNS failover between primary AWS region and secondary DR region without caching issues (TTL tuning).

#### 📌 Day 10 (August 7): Auto Scaling, Load Balancing & Stateful Resiliency
- [ ] **Auto Scaling Groups (ASG) Deep Dive**:
  - Scaling Policies: Target Tracking, Step Scaling, Simple Scaling, Predictive Scaling.
  - Lifecycle Hooks (`autoscaling:EC2_INSTANCE_LAUNCHING`, `autoscaling:EC2_INSTANCE_TERMINATING`) + SSM / EventBridge / Lambda for state cleanup.
  - Warm Pools & Instance Refresh for zero-downtime AMI updates.
  - Mixed Instances Policies: On-Demand + Spot Instance allocation strategies.
- [ ] **Elastic Load Balancing (ALB / NLB / GWLB)**:
  - ALB Sticky Sessions, Target Group Health Checks, Deregistration Delay (Connection Draining).
  - NLB Cross-Zone Load Balancing, TLS Termination, Elastic IP attachment.
- [ ] **Exam Scenario Mastered**: Gracefully draining connections and flushing local logs from EC2 instances during ASG scale-in events.

#### 📌 Day 11 (August 8): Multi-Region Data Resiliency, DR Strategies & Chaos Engineering
- [ ] **AWS Fault Injection Simulator (FIS)** ⚠️ NEW — HIGH YIELD:
  - Chaos Engineering: Experiment templates (actions, targets, stop conditions).
  - Supported faults: EC2 stop/terminate, ECS task stop, RDS failover, network latency injection, AZ outage simulation.
  - Stop Conditions: Always define CloudWatch Alarm to halt experiment if impact exceeds threshold.
  - Exam pattern: "validate application survives AZ failure with zero manual steps" → AWS FIS.
- [ ] **Multi-AZ vs Multi-Region Distinction** ⚠️ NEW — HIGH YIELD:
  - Multi-AZ: Protects single data center failure within region. RDS Multi-AZ = ~2 min automatic failover.
  - Multi-Region: Protects full regional outage. Requires Aurora Global DB / DynamoDB Global Tables / S3 CRR.
- [ ] **AWS Data Resiliency Services**:
  - Amazon Aurora Global Databases: Storage-level replication (< 1 second latency), regional failover (managed RTO < 1 min).
  - Amazon DynamoDB Global Tables: Multi-region active-active replication, conflict resolution (last-writer-wins).
  - Amazon S3 Cross-Region Replication (CRR): KMS-encrypted CRR, S3 Replication Time Control (RTC) with 15-minute SLA.
  - AWS Backup: Multi-region backup policies, Cross-Account Backup, Write Once Read Many (WORM) via AWS Backup Vault Lock.
- [ ] **Disaster Recovery Strategy Comparison**:
  - **Backup & Restore**: High RTO / High RPO (Lowest Cost).
  - **Pilot Light**: Core data replicated, minimal compute idle.
  - **Warm Standby**: Scaled-down shadow environment running in target region.
  - **Multi-Region Active-Active**: Zero RTO / Minimal RPO (Highest Cost).
- [ ] **Exam Scenario Mastered**: Meeting strict SLA requirements (RTO < 5 mins, RPO < 1 min) for global enterprise applications.

---

### 👁️ PHASE 4: Monitoring, Observability & Logging (Domain 4 | 15% Weight)
**Focus**: Centralized logging, CloudWatch Logs/Metrics, AWS X-Ray, OpenSearch, Kinesis streaming.

#### 📌 Day 12 (August 9): Centralized Logging & Log Ingestion Pipeline
- [ ] **Multi-Account Centralized Logging Architecture**:
  - CloudWatch Logs Agent / Unified CloudWatch Agent configuration (`amazon-cloudwatch-agent.json`).
  - CloudWatch Logs Subscription Filters to Kinesis Data Streams / Kinesis Data Firehose across accounts.
  - Cross-Account Destination (`PutDestination`, `PutDestinationPolicy`) permissions.
  - Kinesis Data Firehose transformation via Lambda -> Amazon S3 (partitioned by year/month/day/hour) & Amazon OpenSearch Service.
- [ ] **S3 Log Management & Analytics**:
  - S3 Object Lock, Lifecycle rules (Transition to Glacier Instant Retrieval / Deep Archive), Athena queries over compressed log files.
- [ ] **Exam Scenario Mastered**: Building a high-throughput, cost-effective cross-account log aggregation system with automated S3 partitioning.

#### 📌 Day 13 (August 10): CloudWatch Metrics, Insights, Alarms & Synthetics
- [ ] **CloudWatch Advanced Capabilities**:
  - CloudWatch Metric Filters: Extracting custom metrics from unstructured/JSON log streams.
  - CloudWatch Metric Math & Composite Alarms (combining multiple alarms with AND/OR logic).
  - CloudWatch Anomaly Detection: Statistical baseline tracking.
  - CloudWatch Logs Insights: Writing queries (`fields`, `filter`, `stats`, `sort`, `limit`).
- [ ] **Synthetic Monitoring & User Experience**:
  - CloudWatch Synthetics: Writing Node.js / Python Puppeteer canaries for continuous REST API & UI testing.
  - CloudWatch RUM (Real User Monitoring) & CloudWatch Application Signals.
- [ ] **Amazon CloudWatch Evidently** ⚠️ NEW — HIGH YIELD:
  - Feature Flags: Roll out features to % of users without redeployment.
  - A/B Experiments: Measure metric impact of feature variations on real users.
  - KEY DISTINCTION: Evidently = feature rollout/experimentation per user. AppConfig = configuration values/files for all users.
- [ ] **AWS Trusted Advisor Integration** ⚠️ NEW:
  - Service Limits checks → EventBridge → Lambda/SNS for automated capacity alerts.
  - Requires Business or Enterprise Support for programmatic API access.
- [ ] **Exam Scenario Mastered**: Reducing alarm noise by replacing 50 single-metric alarms with Composite Alarms and Anomaly Detection thresholds.

#### 📌 Day 14 (August 11): Distributed Tracing (AWS X-Ray) & APM Observability
- [ ] **AWS X-Ray Distributed Tracing**:
  - X-Ray Daemon setup on EC2 / ECS / EKS / Lambda.
  - AWS X-Ray SDK: Instrumenting HTTP requests, AWS SDK calls, SQL queries.
  - Trace Header Propagation (`X-Amzn-Trace-Id`) across microservice boundaries.
  - X-Ray Analytics, Service Graph, Subsegments, Annotations (indexed metadata for filtering) vs Metadata (non-indexed).
- [ ] **Container & Lambda Observability**:
  - CloudWatch Container Insights (Prometheus metrics integration).
  - CloudWatch Lambda Insights (Memory usage, cold start analytics).
- [ ] **Exam Scenario Mastered**: Identifying microservice latency bottlenecks across a multi-tier serverless & container architecture using AWS X-Ray Service Graph.

---

### ⚡ PHASE 5: Incident & Event Response (Domain 5 | 14% Weight)
**Focus**: EventBridge routing, AWS Config rules, automated remediation, incident management.

#### 📌 Day 15 (August 12): Event-Driven Automation with EventBridge, Step Functions & SQS/SNS
- [ ] **Amazon EventBridge Architecture**:
  - Event Buses: Default, Custom, Partner Event Buses.
  - EventBridge Event Patterns: Matching JSON structures, content filtering (prefix, numeric range, exists matching).
  - Cross-Account Event Routing: Event Bus Target configuration, IAM policies allowing `events:PutEvents`.
  - EventBridge Pipes: Source -> Filter -> Transform -> Target (API Destinations, Step Functions, SQS, Kinesis).
  - Dead Letter Queues (DLQ) & Retry Policies for failed event invocations.
- [ ] **AWS Step Functions** ⚠️ NEW — HIGH YIELD:
  - Standard vs Express Workflows (duration, exactly-once vs at-least-once, pricing).
  - States: Task, Choice, Wait, Parallel, Map, Pass, Succeed, Fail.
  - Retry with exponential backoff: `IntervalSeconds`, `MaxAttempts`, `BackoffRate`.
  - Catch: Fallback state on unrecoverable errors.
  - `.waitForTaskToken` integration pattern for human approval or external system callbacks.
  - Exam pattern: "multi-step remediation with error handling and branching logic" → Step Functions over Lambda chains.
- [ ] **Amazon SQS & SNS DevOps Patterns** ⚠️ NEW — HIGH YIELD:
  - SQS FIFO vs Standard: When order matters, use FIFO with `MessageGroupId`.
  - Dead Letter Queue (DLQ): Set `maxReceiveCount`, configure CloudWatch alarm on DLQ depth.
  - Visibility Timeout: Must be ≥ consumer Lambda timeout to prevent duplicate processing.
  - SNS Fan-Out: One topic → multiple SQS queues for parallel, decoupled processing.
  - SNS Message Filtering: Route specific event types to correct subscriber queues.
- [ ] **Exam Scenario Mastered**: Routing security events real-time from 50 AWS workload accounts to a Security Operations Center (SOC) AWS account.

#### 📌 Day 16 (August 13): Automated Remediation with AWS Config, Config Aggregators & SSM
- [ ] **AWS Config & Compliance Governance**:
  - AWS Config Managed Rules vs Custom Config Rules (Lambda-backed).
  - Config Conformance Packs: Deploying rule bundles across Organization OUs.
  - Automated Remediation Actions: Mapping AWS Config non-compliant evaluation results to SSM Automation Documents.
  - Remediation Retries, Parameter mapping (e.g., passing non-compliant `ResourceId` to SSM).
- [ ] **AWS Config Aggregators** ⚠️ NEW — HIGH YIELD:
  - Organization Aggregator: Auto-discovers all accounts in org, aggregates compliance across all regions into Security account.
  - Individual Account Aggregator: Manually specify source accounts.
  - Aggregated data is READ-ONLY — remediation triggered from source accounts.
  - Exam pattern: "single compliance dashboard across 80 accounts" → Config Aggregator (NOT Lambda polling each account).
- [ ] **AWS Chatbot** ⚠️ NEW:
  - SNS → AWS Chatbot → Slack / Microsoft Teams / Amazon Chime.
  - Supports running SSM runbooks directly from Slack during incident response.
  - Exam pattern: "notify on-call engineers in Slack when CodePipeline fails" → CloudWatch Alarm → SNS → AWS Chatbot.
- [ ] **Auto-Healing Infrastructure Patterns**:
  - EventBridge detecting GuardDuty finding -> triggering Lambda -> revoking malicious IAM permissions / isolating EC2 Security Group.
  - Auto-scaling instance termination -> EventBridge notification -> Automated EBS snapshot & EC2 state dump.
- [ ] **Exam Scenario Mastered**: Automatically remediating unencrypted S3 buckets or open SSH security groups across all organization accounts within 30 seconds.

#### 📌 Day 17 (August 14): Service Health Monitoring, Incident Manager & OpsCenter
- [ ] **AWS Systems Manager Incident Manager**:
  - Incident Manager Response Plans, Escalation Plans, On-call Schedules.
  - Automated creation of Incident rooms (AWS Chatbot integration with Slack / Amazon Chime).
- [ ] **AWS Health & Operational Dashboards**:
  - AWS Health API & AWS Personal Health Dashboard (PHD) notifications.
  - EventBridge rules matching AWS Health event types (e.g., scheduled maintenance, hardware degradation).
  - SSM OpsCenter: OpsItems creation, aggregation, and operational playbook execution.
- [ ] **Exam Scenario Mastered**: Automatically rerouting traffic away from degraded EC2 instances ahead of scheduled AWS hardware maintenance.

---

### 🛡️ PHASE 6: Security, Compliance & Governance (Domain 6 | 17% Weight)
**Focus**: Multi-Account governance, Control Tower, Guardrails, IAM advanced policies, KMS, Secrets Manager, Security auditing.

#### 📌 Day 18 (August 15): AWS Organizations, Control Tower & Governance
- [ ] **AWS Organizations & Account Architecture**:
  - Organizational Units (OUs), Management Account vs Member Accounts vs Security Tooling Accounts.
  - Service Control Policies (SCPs): Evaluation logic (Explicit Deny overrides everything, Requires explicit Allow).
  - SCP Inheritance down the OU hierarchy.
  - Tag Policies, Backup Policies, AI Services Opt-Out Policies.
- [ ] **AWS Control Tower & Service Catalog**:
  - Control Tower Landing Zone, Guardrails (Mandatory vs Strongly Recommended vs Elective; Preventive via SCP vs Detective via Config).
  - AWS Service Catalog: Provisioned products, Portfolio sharing across accounts, Constraint rules (`Launch Role`).
- [ ] **Exam Scenario Mastered**: Restricting region usage and enforcing encryption across all enterprise accounts using organization-wide SCPs without breaking service roles.

#### 📌 Day 19 (August 16): Advanced IAM, Key Management (KMS) & Secrets Security
- [ ] **IAM Policy Mechanics & Multi-Account Trust**:
  - Policy Evaluation Logic (Deny > Explicit Allow > Implicit Deny).
  - IAM Role Assumption (`sts:AssumeRole`, `sts:AssumeRoleWithWebIdentity`), External ID protection against confused deputy problem.
  - Attribute-Based Access Control (ABAC) using tags (`aws:PrincipalTag/Department` == `aws:ResourceTag/Department`).
- [ ] **AWS KMS (Key Management Service)**:
  - Symmetric vs Asymmetric KMS Keys, KMS Key Policies vs IAM Policies.
  - KMS Grant Management (`kms:CreateGrant`), Automatic Key Rotation (yearly for AWS-managed keys vs Customer Managed Keys).
  - Cross-Account KMS Access patterns for S3, EBS, RDS, and CodePipeline artifacts.
- [ ] **Secrets Manager Deep Dive**:
  - Multi-Region Secret Replication, Automatic rotation using VPC-attached Lambda functions.
- [ ] **Exam Scenario Mastered**: Enabling cross-account deployment pipelines to read encrypted S3 artifacts using custom KMS key policies.

#### 📌 Day 20 (August 17): Threat Detection, Compliance Auditing & Log Security
- [ ] **AWS Security Services Suite**:
  - **Amazon GuardDuty**: Threat detection (Malware Protection, S3, EKS, RDS), EventBridge integration for finding alerts.
  - **AWS Security Hub**: Centralized compliance scores (CIS AWS Foundations Benchmark, PCI DSS), ASFF format.
  - **Amazon Inspector**: Automated vulnerability management for EC2, ECR container images, and Lambda functions.
  - **Amazon Macie**: Automated PII / sensitive data discovery in S3 buckets.
  - **AWS WAF & Shield**: Web Application Firewall rules (IP sets, Rate-based rules, Managed rule groups) + AWS Shield Advanced protection.
- [ ] **Audit Trail & CloudTrail Security**:
  - CloudTrail Multi-Region Organizational Trails.
  - CloudTrail Digest File Integrity Validation (Cryptographic verification).
  - CloudWatch Logs / EventBridge destination for CloudTrail events.
- [ ] **Exam Scenario Mastered**: Safeguarding CloudTrail log files from unauthorized deletion or tampering by rogue administrators.

---

### 🏆 PHASE 7: Final Sprint – Practice Exams, Scenario Drills & Exam Day (Days 21–23)

#### 📌 Day 21 (August 18): Full-Length Timed Practice Exam #1 & Review
- [ ] **Practice Exam Execution (180 Minutes)**:
  - Take a full 75-question timed mock exam under strict test conditions.
- [ ] **Deep Error Analysis**:
  - Review EVERY question (both correct and incorrect answers).
  - Identify target weak domains (e.g., if scoring < 75% in Incident Response or IaC).
  - Create immediate revision notes for missed questions in `07-practice-and-scenarios/`.

#### 📌 Day 22 (August 19): Full-Length Timed Practice Exam #2 & Weak Spot Drills
- [ ] **Practice Exam Execution (180 Minutes)**:
  - Take a second full 75-question timed mock exam (Target score: > 85%).
- [ ] **Targeted Weak Spot Drilling**:
  - Drill down into specific trick concepts:
    - CodeDeploy hook order (`BeforeInstall` vs `ValidateService`).
    - CloudFormation stack update failure options (`ContinueUpdateRollback`).
    - EventBridge bus permissions vs Lambda invocation permissions.
    - KMS Key Policy vs IAM Role permissions in cross-account access.
    - CloudWatch subscription filter cross-account destination setups.

#### 📌 Day 23 (August 20): Final High-Yield Review & Exam Execution
- [ ] **Morning (2 Hours)**:
  - Review the **High-Yield Exam Cheat Sheet & Gotchas** in `README.md`.
  - Re-read key service limits and architectural patterns.
- [ ] **Exam Strategy Reminders**:
  - **Time Allocation**: ~2.4 minutes per question (75 questions in 180 mins).
  - **Pacing**: Flag long scenario questions and answer obvious pattern-matches first.
  - **Process of Elimination**: Eliminate options that require manual steps when automated options are present.
  - **Keywords**: "Least operational overhead" -> Native AWS managed services (AppConfig, SSM, EventBridge). "Zero downtime" -> Blue/Green / Canary.
- [ ] **GO CLEAR THE EXAM WITH AN 850+ SCORE! 🎓**

---

## 📌 Daily Study Tracking Checklist

- [ ] Day 01 (Jul 29): AWS Code Suite & Deployment Strategies
- [ ] Day 02 (Jul 30): Advanced CI/CD Pipelines & Cross-Account Architecture
- [ ] Day 03 (Jul 31): Container & Serverless CI/CD Automation
- [ ] Day 04 (Aug 01): Quality Gates, Automated Testing & Pipeline Security
- [ ] Day 05 (Aug 02): Advanced Infrastructure as Code (AWS CloudFormation)
- [ ] Day 06 (Aug 03): AWS CDK, SAM, AppConfig & Feature Toggles
- [ ] Day 07 (Aug 04): AWS Systems Manager (SSM) Suite Deep Dive
- [ ] Day 08 (Aug 05): Elastic Beanstalk & Hybrid Configuration Management
- [ ] Day 09 (Aug 06): Route 53, Global Traffic Steering & Fault Tolerance
- [ ] Day 10 (Aug 07): Auto Scaling, Load Balancing & Stateful Resiliency
- [ ] Day 11 (Aug 08): Multi-Region Data Resiliency & Disaster Recovery
- [ ] Day 12 (Aug 09): Centralized Logging & Log Ingestion Pipeline
- [ ] Day 13 (Aug 10): CloudWatch Metrics, Insights, Alarms & Synthetics
- [ ] Day 14 (Aug 11): Distributed Tracing (AWS X-Ray) & APM Observability
- [ ] Day 15 (Aug 12): Event-Driven Automation with Amazon EventBridge
- [ ] Day 16 (Aug 13): Automated Remediation with AWS Config & SSM
- [ ] Day 17 (Aug 14): Service Health Monitoring, Incident Manager & OpsCenter
- [ ] Day 18 (Aug 15): AWS Organizations, Control Tower & Governance
- [ ] Day 19 (Aug 16): Advanced IAM, Key Management (KMS) & Secrets Security
- [ ] Day 20 (Aug 17): Threat Detection, Compliance Auditing & Log Security
- [ ] Day 21 (Aug 18): Full-Length Practice Exam #1 & Review
- [ ] Day 22 (Aug 19): Full-Length Practice Exam #2 & Targeted Drills
- [ ] Day 23 (Aug 20): Final High-Yield Revision & Exam Day Success!
