# 🛡️ Domain 6: Security and Compliance (15% Exam Weight)

[⬅️ Back to Master Orchestrator (README.md)](../README.md) | [📅 View Master Roadmap (ROADMAP.md)](../ROADMAP.md)

---

## 📌 Domain Overview & Exam Objectives

Domain 6 evaluates your ability to enforce governance, security controls, access management, key management, and compliance auditing across multi-account AWS environments.

### Key Knowledge Areas:
1. **AWS Organizations & Control Tower Governance**:
   - Organization Units (OU) design, Management vs Member Accounts.
   - Service Control Policies (SCPs) evaluation logic (Explicit Deny, Inheritance).
   - Control Tower Landing Zone, Guardrails (Preventive vs Detective).
   - AWS Service Catalog portfolio sharing & launch constraints.
2. **Advanced Identity & Access Management (IAM)**:
   - Trust Policies, `sts:AssumeRole`, External ID for third-party security.
   - Attribute-Based Access Control (ABAC) using tags (`aws:PrincipalTag`).
   - KMS Key Policies vs IAM Policies, KMS Cross-Account Sharing.
   - Secrets Manager multi-region replication & automated rotation.
3. **Security Monitoring & Threat Detection**:
   - Amazon GuardDuty, AWS Security Hub, Amazon Inspector, Amazon Macie.
   - AWS CloudTrail multi-region organizational trails & Log File Validation (SHA-256 digest files).
   - AWS WAF & Shield.

---

## 📅 Scheduled Study Days

- [ ] **Day 18 (Aug 15)**: AWS Organizations, Control Tower & Governance
- [ ] **Day 19 (Aug 16)**: Advanced IAM, Key Management (KMS) & Secrets Security
- [ ] **Day 20 (Aug 17)**: Threat Detection, Compliance Auditing & Log Security

---

## 📐 Service Control Policy (SCP) Evaluation Hierarchy

```
[ Root OU ] ────────► SCP: Block Unapproved Regions
     │
     ▼
[ Production OU ] ──► SCP: Require Encrypted EBS Storage
     │
     ▼
[ Prod Account ] ───► Inherits BOTH SCPs + Local IAM Policies
```

---

## 📝 Practice Notes & Security Policy Snippets

*(Use this space to store sample SCP JSON policies, KMS key policies, and CloudTrail digest validation commands.)*
