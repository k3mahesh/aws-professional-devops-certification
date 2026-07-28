# 🌐 Domain 3: Resilient Cloud Solutions (15% Exam Weight)

[⬅️ Back to Master Orchestrator (README.md)](../README.md) | [📅 View Master Roadmap (ROADMAP.md)](../ROADMAP.md)

---

## 📌 Domain Overview & Exam Objectives

Domain 3 tests your mastery in building highly available, fault-tolerant, self-healing, and multi-region architectures that meet strict Recovery Time Objectives (RTO) and Recovery Point Objectives (RPO).

### Key Knowledge Areas:
1. **Global Traffic Steering & High Availability**:
   - Route 53 Routing Policies (Failover, Latency, Geolocation, Geoproximity, Multi-Value).
   - Route 53 Health Checks & Calculated Health Checks.
   - AWS Application Recovery Controller (ARC) & AWS Global Accelerator.
2. **Auto Scaling & Elasticity**:
   - ASG Scaling Policies (Target Tracking, Step, Predictive).
   - ASG Lifecycle Hooks (`LAUNCHING`, `TERMINATING`) + EventBridge / SSM.
   - Instance Refresh, Warm Pools, Mixed Instance Policies (On-Demand + Spot).
3. **Multi-Region Data Resiliency & Disaster Recovery (DR)**:
   - Amazon Aurora Global Databases (Storage replication, RTO < 1 min).
   - Amazon DynamoDB Global Tables (Active-Active multi-region).
   - Amazon S3 Cross-Region Replication (CRR) & S3 Replication Time Control (RTC).
   - AWS Backup: Cross-Account, Cross-Region, Vault Lock WORM compliance.
   - DR Strategies: Backup & Restore, Pilot Light, Warm Standby, Active-Active.

---

## 📅 Scheduled Study Days

- [ ] **Day 09 (Aug 06)**: Route 53, Global Traffic Steering & Fault Tolerance
- [ ] **Day 10 (Aug 07)**: Auto Scaling, Load Balancing & Stateful Resiliency
- [ ] **Day 11 (Aug 08)**: Multi-Region Data Resiliency & DR Strategies

---

## 📐 DR Strategy Comparison Matrix

| Strategy | RTO | RPO | Cost | Architecture Highlights |
| :--- | :--- | :--- | :--- | :--- |
| **Backup & Restore** | Hours – Days | Hours | $ | Nightly snapshots, recreate infrastructure on demand |
| **Pilot Light** | Tens of Mins | Minutes | $$ | Data replicated continuously; minimal compute idle in DR |
| **Warm Standby** | < 10 Mins | Seconds | $$$ | Scaled-down shadow environment actively running in secondary region |
| **Multi-Region Active-Active** | Zero / Near Zero | Near Zero | $$$$ | Traffic split across regions live (Aurora Global / DynamoDB Global) |

---

## 📝 Practice Notes & Scenarios

*(Use this space to document Route 53 failover DNS TTL strategies and ASG Lifecycle hook Lambda scripts.)*
