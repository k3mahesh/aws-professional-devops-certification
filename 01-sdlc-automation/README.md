# 🚀 Domain 1: SDLC Automation (22% Exam Weight)

[⬅️ Back to Master Orchestrator (README.md)](../README.md) | [📅 View Master Roadmap (ROADMAP.md)](../ROADMAP.md)

---

## 📌 Domain Overview & Exam Objectives

Domain 1 tests your ability to design, implement, and maintain fully automated CI/CD pipelines, deployment strategies, and release management across single and multi-account AWS environments.

### Key Knowledge Areas:
1. **CI/CD Orchestration**: CodeCommit, CodeBuild, CodeDeploy, CodePipeline, Jenkins/GitHub Actions integration.
2. **Deployment Strategies**: In-Place/Rolling, Blue/Green (ALB target groups, Route 53 weighted), Canary (Linear/Canary in CodeDeploy), SAM Lambda traffic shifting.
3. **Cross-Account Deployments**: KMS Customer Managed Keys (CMK), S3 bucket policies, IAM AssumeRole mechanics across DevOps and target environment accounts.
4. **Container & Serverless Pipelines**: ECS Blue/Green with CodeDeploy, EKS deployment pipelines, Lambda Aliases & Pre/Post traffic testing hooks.
5. **Quality Gates & Security**: Manual approvals, SAST/DAST scanning in CodeBuild, CodeArtifact dependency management, caching strategies.

---

## 📅 Scheduled Study Days

- [ ] **Day 01 (Jul 29)**: AWS Code Suite Deep Dive & Deployment Strategies
- [ ] **Day 02 (Jul 30)**: Advanced CI/CD Pipelines & Cross-Account Architecture
- [ ] **Day 03 (Jul 31)**: Container & Serverless CI/CD Automation
- [ ] **Day 04 (Aug 01)**: Pipeline Quality Gates, Testing & Security Caching

---

## 📐 Key Architectural Patterns & Exam Scenarios

### Pattern 1: Cross-Account CodePipeline Deployment Architecture
```
[DevOps Account]                       [Target Prod Account]
+-------------------+                 +---------------------+
| CodePipeline      |                 | CodeDeploy / EC2    |
| (Uses RoleArn) ---|--- STS Assume ->| (Assumes TargetRole)|
|                   |                 |                     |
| S3 Artifact Bucket|                 | Reads Artifacts via |
| (Encrypted w/ CMK)|<-- Decrypt -----| CMK Key Policy      |
+-------------------+                 +---------------------+
```

#### Critical Exam Rule:
Default S3 encryption (`aws/s3`) **CANNOT** be shared across accounts. You MUST use a **Customer Managed KMS Key (CMK)** with both the S3 bucket policy and KMS key policy granting permissions to the Target Account execution role.

---

## 📝 Practice Questions & Scenario Walkthroughs

*(Use this space to add notes, buildspec.yml snippets, appspec.yml examples, and sample questions during your study.)*
