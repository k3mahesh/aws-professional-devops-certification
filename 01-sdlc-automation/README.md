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
6. **AWS CodeGuru** ⚠️ HIGH YIELD:
   - **CodeGuru Reviewer**: Automated pull request code analysis — detects security vulnerabilities, resource leaks, threading issues. Integrates with CodeCommit, GitHub, Bitbucket.
   - **CodeGuru Profiler**: Runtime application profiling — identifies CPU/memory hotspots, recommends heap summary optimizations.
   - Exam trigger: "automatically detect security vulnerabilities in code without manual review" → CodeGuru Reviewer.
7. **Amazon ECR (Elastic Container Registry)** ⚠️ HIGH YIELD:
   - **ECR Lifecycle Policies**: Automatically expire old/untagged images to reduce storage costs.
   - **ECR Image Scanning**: Basic scanning (on push) vs Enhanced Scanning (Amazon Inspector continuous vulnerability scanning for OS + application packages).
   - **ECR Cross-Account Access**: Resource-based repository policy granting `ecr:GetDownloadUrlForLayer`, `ecr:BatchGetImage` to external account roles.
   - **ECR Cross-Region Replication**: Registry-level replication rules — replicate images to target regions automatically on push.
   - **ECR Pull-Through Cache**: Cache images from public registries (Docker Hub, Quay, GitHub Container Registry) into private ECR to avoid rate limiting.
8. **Lambda Versions & Aliases (Traffic Shifting)** ⚠️ HIGH YIELD:
   - **Versions**: Immutable snapshot of code + config. `$LATEST` is always mutable.
   - **Aliases**: Named pointer to a version — `PROD` alias can point to version 5.
   - **Weighted Alias Routing**: Split traffic between two versions (e.g., 90% v5 / 10% v6) for canary testing.
   - **Provisioned Concurrency**: Pre-warms Lambda execution environments to eliminate cold starts — required for consistent latency SLAs.
   - **Lambda Container Images**: Package Lambda as Docker image (up to 10 GB) — `FROM public.ecr.aws/lambda/python:3.12`.
   - Exam rule: "blue/green Lambda deployment with automatic rollback" → CodeDeploy `DeploymentPreference` + `Canary10Percent5Minutes` + CloudWatch Alarm.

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

## 📝 Critical Code Templates — buildspec.yml & appspec.yaml

### buildspec.yml — Full Structure (CodeBuild)
```yaml
version: 0.2

env:
  variables:
    ENV: "production"
  parameter-store:
    DB_PASSWORD: "/myapp/prod/db-password"     # SSM Parameter Store reference
  secrets-manager:
    API_KEY: "myapp/prod/api-key:apiKey"        # Secrets Manager reference

phases:
  install:
    runtime-versions:
      python: 3.12
    commands:
      - pip install -r requirements.txt
  pre_build:
    commands:
      - echo Logging in to Amazon ECR...
      - aws ecr get-login-password --region $AWS_DEFAULT_REGION | docker login --username AWS --password-stdin $ECR_REPO
      - COMMIT_HASH=$(echo $CODEBUILD_RESOLVED_SOURCE_VERSION | cut -c 1-7)
      - IMAGE_TAG=${COMMIT_HASH:=latest}
  build:
    commands:
      - echo Build started on `date`
      - docker build -t $ECR_REPO:$IMAGE_TAG .
      - docker tag $ECR_REPO:$IMAGE_TAG $ECR_REPO:latest
  post_build:
    commands:
      - docker push $ECR_REPO:$IMAGE_TAG
      - docker push $ECR_REPO:latest
      - printf '[{"name":"app","imageUri":"%s"}]' $ECR_REPO:$IMAGE_TAG > imagedefinitions.json

artifacts:
  files:
    - imagedefinitions.json         # Required for ECS CodeDeploy deployments
    - appspec.yaml
    - taskdef.json

cache:
  paths:
    - '/root/.cache/pip/**/*'       # Cache pip packages across builds
    - '/root/.docker/**/*'          # Cache Docker layers locally
```

---

### appspec.yaml — EC2 / On-Premises Deployment
```yaml
version: 0.0
os: linux
files:
  - source: /                       # Source: S3 artifact root
    destination: /var/www/app       # Destination on EC2 instance
permissions:
  - object: /var/www/app
    owner: ec2-user
    group: ec2-user
hooks:
  BeforeInstall:
    - location: scripts/stop_server.sh
      timeout: 60
      runas: ec2-user
  AfterInstall:
    - location: scripts/install_dependencies.sh
      timeout: 120
      runas: ec2-user
  ApplicationStart:
    - location: scripts/start_server.sh
      timeout: 60
      runas: ec2-user
  ValidateService:
    - location: scripts/validate.sh
      timeout: 60
      runas: ec2-user
```

### CodeDeploy Hook Execution Order — MUST MEMORIZE:
```
[ EC2 In-Place ]
BeforeBlockTraffic -> BlockTraffic -> AfterBlockTraffic
-> ApplicationStop -> DownloadBundle -> BeforeInstall
-> Install -> AfterInstall -> ApplicationStart
-> ValidateService -> BeforeAllowTraffic -> AllowTraffic -> AfterAllowTraffic

[ Lambda / ECS Blue/Green ]
BeforeAllowTraffic -> AllowTraffic -> AfterAllowTraffic
```

---

### appspec.yaml — ECS Blue/Green Deployment
```yaml
version: 0.0
Resources:
  - TargetService:
      Type: AWS::ECS::Service
      Properties:
        TaskDefinition: <TASK_DEFINITION>        # Replaced by CodePipeline
        LoadBalancerInfo:
          ContainerName: "app"
          ContainerPort: 8080
Hooks:
  - BeforeAllowTraffic: "arn:aws:lambda:us-east-1:123456789:function:PreTrafficHook"
  - AfterAllowTraffic: "arn:aws:lambda:us-east-1:123456789:function:PostTrafficHook"
```

---

### SAM template.yaml — Lambda Canary Deployment
```yaml
MyFunction:
  Type: AWS::Serverless::Function
  Properties:
    Handler: app.handler
    Runtime: python3.12
    AutoPublishAlias: live                          # Creates a new version on each deploy
    DeploymentPreference:
      Type: Canary10Percent5Minutes                 # 10% traffic shift, monitor for 5 mins
      Alarms:
        - !Ref ErrorRateAlarm                       # Alarm that triggers rollback
      Hooks:
        PreTraffic: !Ref PreTrafficHookFunction     # Runs BEFORE traffic shifts to new version
        PostTraffic: !Ref PostTrafficHookFunction   # Runs AFTER full traffic shift completes
```
