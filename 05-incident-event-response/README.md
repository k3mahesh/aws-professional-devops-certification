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
2. **AWS Config & Automated Remediation**:
   - AWS Config Managed Rules vs Custom Lambda Rules.
   - Config Conformance Packs across Organization OUs.
   - Automated Remediation Actions using SSM Automation Documents.
3. **Incident Management & Operational Tooling**:
   - AWS Systems Manager Incident Manager (Response plans, Escalation paths).
   - AWS Health Dashboard / Health API notification processing.
   - SSM OpsCenter for centralized operational issue management.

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

## 📝 Practice Notes & Remediation Snippets

*(Use this space to store JSON Event Patterns, Config Rule remediations, and SSM Document definitions.)*
