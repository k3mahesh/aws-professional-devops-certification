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
4. **AWS Fault Injection Simulator (FIS)** ⚠️ HIGH YIELD — Chaos Engineering:
   - **FIS Experiments**: Define fault injections (EC2 CPU stress, RDS failover, network latency, AZ outage simulation) and observe system behavior.
   - **Experiment Templates**: Define actions (what fault), targets (which resources via tags/ARNs), stop conditions (CloudWatch Alarm to halt experiment if impact too severe).
   - **Supported Fault Types**: EC2 (terminate, stop, CPU/memory stress), ECS (stop tasks), EKS (node drain/terminate), RDS (failover), network (latency, packet loss), IAM (deny access), S3 (throttle).
   - **Stop Conditions**: Always define a CloudWatch Alarm as a stop condition — if your error rate alarm fires, FIS automatically stops the experiment.
   - Exam trigger: "validate application can survive AZ failure before production launch" → AWS FIS with `aws:ec2:stop-instances` targeting an AZ.
5. **Multi-AZ vs Multi-Region — Key Distinction** ⚠️ HIGH YIELD:
   - **Multi-AZ**: Protects against single data center failure within a region. RDS Multi-AZ = synchronous replication, automatic failover (< 2 min). **Does NOT protect against regional outage.**
   - **Multi-Region**: Protects against full regional outage. Requires Aurora Global DB / DynamoDB Global Tables / S3 CRR. **Higher cost and complexity.**
   - Exam rule: If scenario says "region goes down" → Multi-Region architecture. If scenario says "data center failure" or "AZ failure" → Multi-AZ + ASG across AZs.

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

## 📐 AWS FIS Experiment Architecture

```
[ FIS Experiment Template ]
       │
       ├── Actions: aws:ec2:stop-instances (targeting AZ = us-east-1a)
       ├── Stop Condition: CloudWatch Alarm "ErrorRate > 5%"
       └── IAM Role: FIS execution role (needs ec2:StopInstances, cloudwatch:DescribeAlarms)
              │
              ▼
       [ Run Experiment ]
              │
   ┌──────────┴──────────┐
   ▼                     ▼
[Inject Fault]      [Monitor Impact]
(Stop EC2 in AZ-a)  (Watch CloudWatch / X-Ray / ALB metrics)
              │
              ▼
       [ Auto-Stop if alarm fires ]
              │
              ▼
     [ Analyze Results & Harden ]
```

---

## 📝 Practice Notes & Scenarios

### FIS Exam Scenario Pattern:
- Q: "Team wants to test if their e-commerce site remains available when one AZ loses all EC2 instances. What is the LEAST operational overhead approach?"
- A: Create an AWS FIS experiment template targeting EC2 instances in the specific AZ using resource tags, with a CloudWatch Alarm as stop condition. Run the experiment and monitor ALB health check failures.

### RDS Multi-AZ Failover vs Aurora Global Exam Pattern:
- **RDS Multi-AZ failover**: ~2 minutes RTO, same region, synchronous standby.
- **Aurora Global Database** managed failover: < 1 minute RTO, cross-region, promotes secondary to primary.
- **Aurora Global Database** unmanaged failover (manual): Remove secondary region from global cluster, promote standalone cluster.
