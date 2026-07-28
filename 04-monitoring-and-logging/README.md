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
4. **Amazon CloudWatch Evidently** ⚠️ HIGH YIELD — Feature Flags & A/B Testing:
   - **Feature Flags**: Safely expose new features to a % of users without redeploying code (different from AppConfig which manages configuration files).
   - **Experiments (A/B Testing)**: Split traffic between feature variations, measure metric impact (latency, revenue, error rate).
   - **Key Difference from AppConfig**: AppConfig manages configuration values/files; Evidently manages feature rollout percentage and A/B experiment assignment per user.
   - Exam trigger: "rollout new UI feature to 10% of users and measure conversion rate impact" → CloudWatch Evidently.
   - Exam trigger: "dynamically change API timeout values without redeployment" → AWS AppConfig.
5. **AWS Trusted Advisor** ⚠️ HIGH YIELD — Operational Intelligence:
   - **5 Check Categories**: Cost Optimization, Performance, Security, Fault Tolerance, Service Limits.
   - **Service Limit Checks**: Alerts when approaching quota limits for EC2, RDS, IAM, etc.
   - **Integration with EventBridge**: Trusted Advisor findings → EventBridge Rule → Lambda/SNS for automated response.
   - **Programmatic Access**: Use `support:DescribeTrustedAdvisorChecks` API (requires Business or Enterprise Support plan).
   - Exam rule: "notify team when approaching EC2 instance limit in an account" → Trusted Advisor Service Limits check + EventBridge + SNS.
6. **CloudWatch Application Signals** ⚠️ HIGH YIELD (New Service):
   - Auto-instruments applications (Python, Java, Node.js) for SLO/SLI monitoring without code changes.
   - Pre-built dashboards showing service health, latency, error rates, and dependencies.
   - Define SLOs (Service Level Objectives) and get alerts when SLO budget is burning.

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

### CloudWatch Logs Insights — Key Query Patterns

```
# Find all ERROR logs in last hour
fields @timestamp, @message
| filter @message like /ERROR/
| sort @timestamp desc
| limit 50

# Count requests by HTTP status code
fields @timestamp, statusCode
| stats count(*) as requestCount by statusCode
| sort requestCount desc

# P99 latency by API endpoint
fields @timestamp, endpoint, duration
| stats pct(duration, 99) as p99_latency by endpoint
| sort p99_latency desc

# Find Lambda cold starts
filter @type = "REPORT" and @initDuration > 0
| stats count() as coldStarts, avg(@initDuration) as avgInitMs by functionVersion
```

### AppConfig vs CloudWatch Evidently — Exam Decision Table

| Scenario | Choose |
| :--- | :--- |
| Change API timeout from 30s to 60s without restart | AppConfig |
| Roll out dark mode to 5% of users | CloudWatch Evidently |
| A/B test new checkout flow, measure conversions | CloudWatch Evidently |
| Enable/disable a feature globally across all users | AppConfig |
| Gradually roll out feature to % of users with auto-rollback on errors | CloudWatch Evidently |

### X-Ray Filter Expressions — Key Patterns
```
# Find traces with errors
error = true

# Find traces slower than 500ms
duration > 0.5

# Find traces for specific service
service("my-api")

# Find traces with specific annotation
annotation.user_tier = "premium"
```
