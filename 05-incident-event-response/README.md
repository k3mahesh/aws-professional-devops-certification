# ⚡ Domain 5: Incident and Event Response (14% Exam Weight)

[⬅️ Back to Master Orchestrator (README.md)](../README.md) | [📅 View Master Roadmap (ROADMAP.md)](../ROADMAP.md)

---

## 📌 Domain Overview & Exam Objectives

Domain 5 tests your capability to build automated event-driven architectures, self-healing incident remediation workflows, and operational notification systems.

### Key Knowledge Areas:
1. **Amazon EventBridge Event-Driven Automation**:
   - Custom Event Buses, Cross-Account Event Routing (`events:PutEvents`).
   - Event Patterns, Content Filtering, EventBridge Pipes (Source -> Filter -> Transform -> Target).
   - Dead Letter Queues (DLQ) & Retry Policies.
2. **AWS Step Functions (Workflow Orchestration)** ⚠️ HIGH YIELD:
   - Standard vs Express Workflows (duration, pricing, execution semantics).
   - States: Task, Choice, Wait, Parallel, Map, Pass, Succeed, Fail.
   - Error handling: `Retry` (exponential backoff) and `Catch` (fallback state).
   - Integration patterns: Optimistic (`.sync:2`), Request/Response, Callback (`.waitForTaskToken`).
   - Step Functions + EventBridge + Lambda for multi-step auto-remediation pipelines.
3. **Amazon SQS & SNS for DevOps Patterns** ⚠️ HIGH YIELD:
   - SQS Standard vs FIFO (ordering guarantee, exactly-once processing, MessageGroupId).
   - SQS Dead Letter Queue (DLQ): `maxReceiveCount`, redrive policy, DLQ alarms.
   - SQS Visibility Timeout: setting correctly to prevent duplicate processing.
   - SNS Fan-Out Pattern: one SNS topic -> multiple SQS queues for parallel processing.
   - SNS Message Filtering: filter policies to route messages to correct subscribers.
   - SNS + SQS + Lambda: decoupling CodePipeline notifications and auto-remediation triggers.
4. **AWS Config & Automated Remediation**:
   - AWS Config Managed Rules vs Custom Lambda Rules.
   - Config Conformance Packs across Organization OUs.
   - Automated Remediation Actions using SSM Automation Documents.
   - **AWS Config Aggregators** ⚠️ HIGH YIELD: Multi-account, multi-region compliance aggregation.
     - Organization Aggregator (auto-discovers accounts) vs Individual Account Aggregator.
     - Aggregated compliance view in Security/Governance account — no per-account setup needed.
5. **Incident Management & Operational Tooling**:
   - AWS Systems Manager Incident Manager (Response plans, Escalation paths).
   - **AWS Chatbot**: SNS -> AWS Chatbot -> Slack / Amazon Chime for real-time incident alerts.
     - Supported channels: Slack, Microsoft Teams, Amazon Chime.
     - Supports running SSM runbooks directly from Slack during incidents.
   - AWS Health Dashboard / Health API notification processing.
   - SSM OpsCenter for centralized operational issue management.
6. **AWS Service Quotas Automation**:
   - Service Quotas console: view applied vs default quota limits per service.
   - CloudWatch Alarms on quota usage metrics to alert before hitting limits.
   - Automated quota increase requests via `service-quotas:RequestServiceQuotaIncrease` API.
   - Trusted Advisor checks for service limit warnings → EventBridge → Lambda escalation.

---

## 📅 Scheduled Study Days

- [ ] **Day 15 (Aug 12)**: Event-Driven Automation with Amazon EventBridge
- [ ] **Day 16 (Aug 13)**: Automated Remediation with AWS Config & SSM
- [ ] **Day 17 (Aug 14)**: Service Health Monitoring, Incident Manager & OpsCenter

---

## 📐 Event-Driven Auto-Healing Flow

```
[ Security Event / GuardDuty ] 
             │
             ▼
    [ Amazon EventBridge ] 
             │
             ▼
   [ SSM Automation / Lambda ] ────► ( Remediates non-compliant resource instantly )
```

---

## 📐 AWS Step Functions State Machine Pattern (Multi-Step Remediation)

```
GuardDuty Finding
       │
       ▼
 EventBridge Rule
       │
       ▼
 Step Functions State Machine
  ├── [Choice] IsHighSeverity?
  │        ├── YES ─► [Task] Isolate EC2 (Lambda) ─► [Task] Notify Security Team (SNS) ─► [Task] Create OpsItem (SSM)
  │        └── NO  ─► [Task] Log Finding (CloudWatch) ─► [Succeed]
  └── [Catch all errors] ─► [Task] Alert on-call (SNS DLQ) ─► [Fail]
```

### Key Step Functions Exam Rules:
- Use **Standard Workflow** for long-running (up to 1 year), auditable processes (exactly-once execution).
- Use **Express Workflow** for high-volume, short-duration events (up to 5 minutes, at-least-once execution).
- `.waitForTaskToken` pattern: Step Functions pauses until an external system calls `SendTaskSuccess`/`SendTaskFailure` — used for human approvals or external system callbacks.
- **Retry with exponential backoff**: Use `IntervalSeconds`, `MaxAttempts`, `BackoffRate` in Retry block.

---

## 📐 SNS Fan-Out Pattern for DevOps Pipelines

```
[ CodePipeline Failure Event ]
             │
             ▼
       [ SNS Topic ]
        /     |     \
       /      |      \
      ▼       ▼       ▼
  [SQS Q1] [SQS Q2] [Lambda]
(Ticketing)(Metrics)(Slack Alert)
```

### SQS Key Exam Rules:
- **Visibility Timeout** must be >= Lambda function timeout to avoid duplicate processing.
- **DLQ** triggers a CloudWatch alarm on `ApproximateNumberOfMessagesNotVisible` to detect stuck messages.
- **FIFO Queue** requires `MessageGroupId` to guarantee order per group — do NOT use Standard SQS when order matters.

---

## 📐 AWS Config Aggregator — Multi-Account Compliance

```
[ Account A ] ─┐
[ Account B ] ─┤──► [ Config Aggregator in Security Account ] ──► Centralized Compliance Dashboard
[ Account C ] ─┘         (Organization Aggregator - auto-discovers all accounts in OU)
```

### Config Aggregator Exam Rule:
- Organization Aggregator requires delegated admin account set up in AWS Organizations.
- Aggregated data is read-only — remediation must still be triggered from source accounts.

---

## 📝 Practice Notes & Remediation Snippets

### Step Functions Snippet (Retry + Catch Pattern)
```json
{
  "RemediateInstance": {
    "Type": "Task",
    "Resource": "arn:aws:states:::lambda:invoke",
    "Parameters": { "FunctionName": "isolate-ec2" },
    "Retry": [{
      "ErrorEquals": ["Lambda.ServiceException"],
      "IntervalSeconds": 2,
      "MaxAttempts": 3,
      "BackoffRate": 2.0
    }],
    "Catch": [{
      "ErrorEquals": ["States.ALL"],
      "Next": "NotifyFailure"
    }],
    "Next": "NotifySuccess"
  }
}
```

### EventBridge Event Pattern (GuardDuty High Severity)
```json
{
  "source": ["aws.guardduty"],
  "detail-type": ["GuardDuty Finding"],
  "detail": {
    "severity": [{ "numeric": [">=", 7.0] }]
  }
}
```
