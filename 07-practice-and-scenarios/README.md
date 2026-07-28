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
