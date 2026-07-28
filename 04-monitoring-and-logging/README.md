# 👁️ Domain 4: Monitoring, Observability & Logging (15% Exam Weight)

[⬅️ Back to Master Orchestrator (README.md)](../README.md) | [📅 View Master Roadmap (ROADMAP.md)](../ROADMAP.md)

---

## 📌 Domain Overview & Exam Objectives

Domain 4 focuses on designing and implementing centralized log aggregation, real-time monitoring, distributed tracing, metrics analysis, and alerting systems across AWS environments.

### Key Knowledge Areas:
1. **Centralized Cross-Account Logging Architecture**:
   - CloudWatch Logs Agent / Unified Agent configuration (`amazon-cloudwatch-agent.json`).
   - CloudWatch Logs Subscription Filters to Kinesis Data Stream / Kinesis Data Firehose across accounts.
   - Cross-Account CloudWatch Logs Destinations (`PutDestination`, `PutDestinationPolicy`).
   - Log transformation & ingestion into Amazon S3 (partitioning) and Amazon OpenSearch.
2. **CloudWatch Metrics, Insights & Alarms**:
   - Custom Metric Filters, Metric Math, Anomaly Detection, Composite Alarms.
   - CloudWatch Logs Insights queries (`filter`, `stats`, `parse`, `sort`).
   - CloudWatch Synthetics Canaries (API/UI Puppeteer checks) & CloudWatch RUM.
3. **Distributed Tracing & APM**:
   - AWS X-Ray Daemon, SDK, Annotations vs Metadata, Trace Header (`X-Amzn-Trace-Id`) propagation.
   - X-Ray Service Graph, Analytics, Filter Expressions.
   - Container Insights & Lambda Insights.

---

## 📅 Scheduled Study Days

- [ ] **Day 12 (Aug 09)**: Centralized Logging & Log Ingestion Pipeline
- [ ] **Day 13 (Aug 10)**: CloudWatch Metrics, Insights, Alarms & Synthetics
- [ ] **Day 14 (Aug 11)**: Distributed Tracing (AWS X-Ray) & APM Observability

---

## 📐 Centralized Cross-Account Logging Architecture

```
[ Workload Account A ] ---> CloudWatch Logs ---> Subscription Filter
                                                    |
                                          (Cross-Account PutEvents)
                                                    v
[ Central Log Account ] <------------------- Kinesis Firehose ---> S3 / OpenSearch
```

---

## 📝 Practice Notes & Log Insights Queries

*(Use this space to store sample CloudWatch Logs Insights queries and X-Ray filter expression cheat sheets.)*
