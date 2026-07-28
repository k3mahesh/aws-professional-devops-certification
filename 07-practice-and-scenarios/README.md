# 🏆 Domain 7: Practice Exams, Scenario Drills & Final Revision

[⬅️ Back to Master Orchestrator (README.md)](../README.md) | [📅 View Master Roadmap (ROADMAP.md)](../ROADMAP.md)

---

## 📌 Phase Overview & Exam Strategy

The final 3 days (Days 21–23: August 18–20, 2026) are dedicated to full-length timed mock exams, in-depth error breakdown, target weak-spot drills, and high-yield keyword strategy.

---

## 📅 Final Sprint Timeline

- [ ] **Day 21 (Aug 18)**: Full-Length Timed Practice Exam #1 & Error Analysis
- [ ] **Day 22 (Aug 19)**: Full-Length Timed Practice Exam #2 & Target Weak Spot Drills
- [ ] **Day 23 (Aug 20)**: Final High-Yield Revision & Exam Execution Strategy

---

## 🧠 High-Yield DOP-C02 Scenario Pattern Recognition

Use this table to quickly map scenario requirements to the correct AWS architectural solution:

| Scenario Requirement | Immediate AWS Solution Pattern |
| :--- | :--- |
| **Deploy cross-account pipelines with S3 artifacts** | CodePipeline in DevOps acct + Customer Managed KMS Key (CMK) shared with Target acct role via Key Policy & S3 Bucket Policy |
| **Update EC2 application config with zero downtime and automated rollback** | AWS AppConfig + Deployment Strategy + CloudWatch Alarm validator |
| **Centralize log files across 100 AWS accounts** | CloudWatch Logs Subscription Filters -> Kinesis Firehose -> Central S3 Bucket + OpenSearch |
| **Detect & remediate unencrypted S3 buckets automatically with minimum overhead** | AWS Config Managed Rule `s3-bucket-server-side-encryption-enabled` + SSM Automation Document remediation |
| **Zero downtime container updates on Fargate with canary traffic shifting** | ECS Blue/Green deployment using CodeDeploy with ALB dual target groups |
| **Isolate compromised EC2 instances automatically upon security alert** | GuardDuty finding -> EventBridge rule -> Lambda function modifying EC2 Security Group rules |
| **Ensure CloudTrail log files are tampered-proof for auditors** | Enable CloudTrail Log File Integrity Validation (SHA-256 digest file signing) |
| **Roll back CloudFormation stack stuck in `UPDATE_ROLLBACK_FAILED`** | Call `ContinueUpdateRollback` specifying `ResourcesToSkip` |

---

## 📝 Practice Exam Score Log

| Date | Practice Exam | Score | Weak Areas Identified | Action Items |
| :--- | :--- | :--- | :--- | :--- |
| **Aug 18** | Practice Exam #1 | _/75 | | |
| **Aug 19** | Practice Exam #2 | _/75 | | |

---

## 🎓 Exam Day Readiness Checklist

- [ ] Reviewed high-yield cheat sheet in `README.md`
- [ ] Practiced pacing (~2.4 mins / question)
- [ ] Adequate rest before test day
- [ ] Identification & exam environment verified
- [ ] **READY TO WIN!**

---

## 🧪 Sample Practice Questions with Explanations

> Use these to calibrate your thinking before the real exam. Try to answer before reading the explanation.

---

**Q1.** A company uses CodePipeline to deploy to three accounts (Dev, Stage, Prod). Developers report that the pipeline fails at the Prod deploy stage with an "Access Denied" error when reading from the artifact S3 bucket. The S3 bucket uses default AWS-managed S3 encryption (`aws/s3`). What is the MOST LIKELY cause?

- A) The CodePipeline IAM role does not have S3 read permissions
- B) The S3 bucket is in a different region than CodePipeline
- C) Default AWS-managed S3 keys (`aws/s3`) cannot have key policies modified for cross-account access
- D) The Prod account IAM role does not have CodeDeploy permissions

**Answer: C** — Default `aws/s3` KMS keys are account-scoped and cannot be shared cross-account. You MUST create a Customer Managed Key (CMK), add the Prod account role to the CMK key policy with `kms:Decrypt`, and reference the CMK in the S3 bucket policy.

---

**Q2.** A DevOps team wants to automatically quarantine EC2 instances when GuardDuty detects cryptocurrency mining malware. The solution must remediate within 60 seconds and require zero manual steps. Which architecture achieves this with LEAST operational overhead?

- A) GuardDuty → SNS → email to security team → manual Security Group update
- B) GuardDuty → EventBridge Rule (pattern on finding type) → Lambda (remove Security Group rules + attach quarantine SG)
- C) GuardDuty → CloudWatch Alarm → SSM Run Command → update Security Group
- D) AWS Config rule → SSM Automation → update Security Group

**Answer: B** — EventBridge natively captures GuardDuty findings as events. A Lambda function triggered by EventBridge can isolate the EC2 instance by replacing its security group with a quarantine SG that blocks all traffic, achieving sub-60-second automated remediation.

---

**Q3.** A company needs to update a runtime configuration value (feature flag) across 1,000 EC2 instances simultaneously without restarting any processes. The change must roll back automatically if the application error rate exceeds 5%. Which service provides this with MINIMUM code changes?

- A) AWS Systems Manager Parameter Store + Lambda polling
- B) AWS AppConfig with a Linear deployment strategy and CloudWatch Alarm rollback trigger
- C) CloudWatch Evidently with an A/B experiment
- D) AWS Secrets Manager with automatic rotation

**Answer: B** — AppConfig is designed exactly for this: dynamic configuration updates to running applications without restart. The SDK polls for changes, Linear deployment strategy controls rollout speed, and a CloudWatch Alarm automatically rolls back the deployment if error rate spikes. Parameter Store doesn't support rollback or controlled rollout.

---

**Q4.** A CloudFormation stack is in `UPDATE_ROLLBACK_FAILED` state because one of the resources (an RDS database) was manually deleted outside of CloudFormation. The team must recover without deleting the entire stack. What is the correct action?

- A) Delete the stack and redeploy from scratch
- B) Call `CancelUpdateStack` to abort the failed update
- C) Call `ContinueUpdateRollback` and specify the manually-deleted RDS resource in `ResourcesToSkip`
- D) Use `DeleteStack` with `RetainResources` to preserve other stack resources

**Answer: C** — `ContinueUpdateRollback` with `ResourcesToSkip` instructs CloudFormation to skip the problematic resource and complete the rollback of all other resources. The stack will return to a stable `UPDATE_ROLLBACK_COMPLETE` state. Deleting the stack would destroy all remaining resources.

---

**Q5.** A company runs a critical application on ECS Fargate. They want to test their failover capability by simulating a task failure across an entire Availability Zone before their next major release. Which approach requires LEAST custom code?

- A) Write a Lambda function that calls `ecs:StopTask` for all tasks in the target AZ
- B) Use AWS Fault Injection Simulator (FIS) with an `aws:ecs:stop-tasks` action targeting ECS tasks by AZ, with a CloudWatch error-rate alarm as a stop condition
- C) Manually stop tasks in the ECS console one by one
- D) Use SSM Run Command to terminate ECS container agent processes on Fargate nodes

**Answer: B** — AWS FIS natively supports ECS task fault injection, has built-in stop conditions via CloudWatch Alarms, and requires zero custom code. Lambda-based approaches require custom implementation and more operational overhead.

---

**Q6.** A multi-account AWS organization has 80 member accounts. The security team needs a single compliance dashboard showing all non-compliant AWS Config rules across all accounts and regions. What is the MOST efficient approach?

- A) Write a Lambda function that calls Config API in each account and aggregates results
- B) Create an AWS Config Aggregator in the Security account using an Organization Aggregator type
- C) Enable Security Hub in each account and enable Config rule findings forwarding
- D) Create a CloudWatch Dashboard that imports metrics from each account

**Answer: B** — Config Aggregator with Organization type automatically discovers all accounts in the organization, aggregates compliance data from all regions, and presents it in a central dashboard without requiring per-account setup. Security Hub is valid for security findings but Config Aggregator is the specific service for compliance rule aggregation.

---

**Q7.** A Lambda function deployed via AWS SAM with `Canary10Percent5Minutes` deployment type is failing after a deployment. The function error rate spiked 3 minutes into the canary phase. What happens automatically?

- A) The deployment completes after 5 minutes regardless of errors
- B) CodeDeploy rolls back to the previous Lambda version using the CloudWatch Alarm stop condition defined in the SAM template
- C) Lambda automatically switches all traffic back to `$LATEST`
- D) The deployment pauses and waits for manual approval

**Answer: B** — When `DeploymentPreference` has a `CloudWatch Alarm` defined and the alarm enters `ALARM` state during the canary window, CodeDeploy automatically triggers a rollback — shifting 100% of traffic back to the previous stable alias version. This requires the alarm to be pre-defined in the SAM template's `DeploymentPreference.Alarms` list.

---

**Q8.** A company wants to implement event-driven communication between microservices using SQS. Service A produces messages and Service B consumes them. Sometimes Service B fails to process messages and they are lost. What should be added to prevent message loss?

- A) Enable SQS FIFO queue for guaranteed ordering
- B) Configure a Dead Letter Queue (DLQ) on the source SQS queue with `maxReceiveCount: 3`
- C) Increase the SQS message visibility timeout to 24 hours
- D) Enable SQS long polling to reduce empty responses

**Answer: B** — A DLQ captures messages that fail processing after `maxReceiveCount` attempts, preventing loss. After 3 failed attempts, messages move to the DLQ where they can be inspected, reprocessed, or alerted on. FIFO only ensures ordering, long polling reduces cost, and increasing visibility timeout alone doesn't prevent loss — it just delays retry.

---

**Q9.** An enterprise uses AWS Step Functions to orchestrate a multi-step order processing workflow (validate → charge payment → ship → notify). The payment step sometimes fails with a transient network error from an external payment gateway. What is the BEST approach to handle this?

- A) Add a `Wait` state for 30 seconds after the payment step
- B) Configure a `Retry` block on the payment Task state with `IntervalSeconds: 5, MaxAttempts: 3, BackoffRate: 2`
- C) Wrap the payment step in a `Parallel` state to run it multiple times simultaneously
- D) Use a `Choice` state to check if payment failed and loop back to the payment step

**Answer: B** — Step Functions `Retry` block is purpose-built for transient error handling with exponential backoff. With `IntervalSeconds: 5, MaxAttempts: 3, BackoffRate: 2`, it retries after 5s, 10s, 20s before failing. A `Choice` state loop is an anti-pattern (no backoff, risks infinite loops), and `Parallel` would charge multiple times.

---

**Q10.** A company needs to ensure that all new AWS accounts in their organization automatically receive a baseline Config rule set (encryption enforcement, MFA on root, CloudTrail enabled) without manual intervention per account. What is the correct approach?

- A) Create a Lambda function triggered by `CreateAccount` EventBridge event that deploys Config rules to new accounts
- B) Deploy an AWS Config Conformance Pack via AWS Organizations at the Root OU level using CloudFormation StackSets
- C) Use Service Control Policies (SCPs) to enforce Config rules organization-wide
- D) Create a Control Tower Customization to deploy Config rules during account vending

**Answer: B** — Config Conformance Packs deployed via Organizations automatically apply to new accounts joining the OU (with `AutoDeployment` enabled in StackSets). SCPs control IAM permissions, not Config rules. Lambda-based approaches require more custom code and maintenance. Control Tower Customizations (answer D) is valid but more complex; Conformance Packs is the native Config answer.
