# 🛠️ Domain 2: Configuration Management & Infrastructure as Code (19% Exam Weight)

[⬅️ Back to Master Orchestrator (README.md)](../README.md) | [📅 View Master Roadmap (ROADMAP.md)](../ROADMAP.md)

---

## 📌 Domain Overview & Exam Objectives

Domain 2 evaluates your expertise in defining infrastructure using declarative code, managing system configurations at scale, and safely deploying dynamic changes without service disruption.

### Key Knowledge Areas:
1. **AWS CloudFormation Advanced Patterns**:
   - Nested Stacks (`AWS::CloudFormation::Stack`) vs StackSets (multi-account/multi-region).
   - Change Sets, Drift Detection, Stack Policies, `DeletionPolicy`, `UpdateReplacePolicy`.
   - Resolving `UPDATE_ROLLBACK_FAILED` with `ContinueUpdateRollback`.
   - Custom Resources (Lambda-backed) for unsupported AWS APIs or legacy integration.
2. **AWS CDK & SAM**:
   - CDK Constructs (L1/L2/L3), CDK Pipelines, synth/diff/deploy workflows.
   - Serverless Application Model (SAM) deployment & testing.
3. **AWS Systems Manager (SSM) Fleet Management**:
   - SSM Parameter Store (Standard vs Advanced) vs AWS Secrets Manager (Auto-rotation).
   - State Manager, Patch Manager (Patch Baselines, Maintenance Windows, Patch Groups).
   - Run Command, Automation Documents.
4. **AWS AppConfig & Dynamic Configuration**:
   - Configuration Profiles, Deployment Strategies, Validators, Automated Rollback on CloudWatch Alarm.
5. **Elastic Beanstalk & Golden AMIs**:
   - EB Deployment policies (Immutable, Traffic splitting, Rolling with batch).
   - EC2 Image Builder pipelines for cross-account AMI distribution.

---

## 📅 Scheduled Study Days

- [ ] **Day 05 (Aug 02)**: Advanced Infrastructure as Code (AWS CloudFormation)
- [ ] **Day 06 (Aug 03)**: AWS CDK, SAM, AppConfig & Feature Toggles
- [ ] **Day 07 (Aug 04)**: AWS Systems Manager (SSM) Suite Deep Dive
- [ ] **Day 08 (Aug 05)**: Elastic Beanstalk & Hybrid Configuration Management

---

## 📐 Key Architectural Patterns & Exam Scenarios

### Pattern 1: AppConfig Dynamic Feature Toggles with Auto-Rollback
```
[ AppConfig Rollout ] ---> ( 10% EC2 Fleet Updated )
                                   |
                         [ CloudWatch Alarm ] (Triggers on 5xx Errors)
                                   |
                          ( Automatic Rollback )
```

---

## 📝 Practice Notes & IaC Templates

*(Use this space to store CloudFormation templates, AppConfig schema validators, and SSM Automation Documents.)*
