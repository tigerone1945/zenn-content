---
title: "第15回 Docker化したAIエージェントをAWSへ──ECR・ECS/Fargate・RDSで動かす"
emoji: "☁️"
type: "tech"
topics:
  - AIエージェント
  - AWS
  - ECS
  - Fargate
  - ECR
published: true
published_at: "2026-12-01 07:00"
---

# はじめに

第14回では、Terraformを使ってAWS Infrastructureをコード化しました。

今回から、いよいよApplicationをAWS上で動かします。

ここまでのApplicationは、

```text
Streamlit
↓
FastAPI
↓
Manager Agent
↓
Function Tools
↓
PostgreSQL
```

です。

そしてContainerとして、

```text
ui image
api image
```

を作れる状態になっています。

第15回では、

```text
Docker Image
↓
Amazon ECR
↓
Amazon ECS / Fargate
↓
Amazon RDS for PostgreSQL
```

という流れでDeployします。

---

# 今回のゴール

AWS上の構成は次のようになります。

```text
Internet
↓
Application Load Balancer
↓
ECS / Fargate
├─ UI Task
│  └─ Streamlit
│
└─ API Task
   └─ FastAPI + Agents SDK
↓
RDS PostgreSQL

Docker Image
↑
ECR
```

---

# 今回使うAWS Service

| Service | 役割 |
|---|---|
| ECR | Docker Image保管 |
| ECS | Container Orchestration |
| Fargate | Server管理なしでContainer実行 |
| ALB | HTTP Routing |
| RDS | PostgreSQL |
| CloudWatch | Container Log |
| IAM | ECS Task権限 |

---

# まずTerraformを適用する

第14回のInfrastructure Codeを確認します。

```bash
cd terraform

terraform fmt -recursive
terraform validate
terraform plan
```

Planをレビューしてから、

```bash
terraform apply
```

します。

---

# ECR Repository URIを取得する

Terraform Outputへ追加しておくと便利です。

`outputs.tf`：

```hcl
output "api_ecr_repository_url" {
  value = aws_ecr_repository.api.repository_url
}

output "ui_ecr_repository_url" {
  value = aws_ecr_repository.ui.repository_url
}
```

適用後、

```bash
terraform output
```

で確認します。

---

# ECRへLoginする

AWS CLIを使います。

```bash
aws ecr get-login-password \
  --region ap-northeast-1 \
| docker login \
  --username AWS \
  --password-stdin \
  <AWS_ACCOUNT_ID>.dkr.ecr.ap-northeast-1.amazonaws.com
```

---

# API ImageをBuildする

Apple Silicon Macの場合でも、Fargate側のArchitectureに合わせる必要があります。

x86_64で動かす構成なら、

```bash
docker build \
  --platform linux/amd64 \
  -f Dockerfile.api \
  -t ai-agent-practice-api .
```

とします。

---

# Tagを付ける

```bash
docker tag \
  ai-agent-practice-api:latest \
  <API_ECR_URI>:v1
```

---

# ECRへPushする

```bash
docker push \
  <API_ECR_URI>:v1
```

UIも同じです。

```bash
docker build \
  --platform linux/amd64 \
  -f Dockerfile.ui \
  -t ai-agent-practice-ui .

docker tag \
  ai-agent-practice-ui:latest \
  <UI_ECR_URI>:v1

docker push \
  <UI_ECR_URI>:v1
```

---

# Task Definitionを作る

ECSではContainer実行定義をTask Definitionへ書きます。

概念的には、

```text
Image
CPU
Memory
Port
Environment Variable
Secrets
Log
```

を定義します。

---

# API Task Definition

Terraformでは、たとえば次のように定義します。

```hcl
resource "aws_ecs_task_definition" "api" {
  family                   = "${var.project_name}-api"
  requires_compatibilities = ["FARGATE"]
  network_mode             = "awsvpc"

  cpu    = "512"
  memory = "1024"

  execution_role_arn = aws_iam_role.ecs_execution.arn
  task_role_arn      = aws_iam_role.api_task.arn

  container_definitions = jsonencode([
    {
      name  = "api"
      image = "${aws_ecr_repository.api.repository_url}:v1"

      portMappings = [
        {
          containerPort = 8000
          protocol      = "tcp"
        }
      ]

      environment = [
        {
          name  = "DATABASE_HOST"
          value = aws_db_instance.postgres.address
        }
      ]

      logConfiguration = {
        logDriver = "awslogs"

        options = {
          awslogs-group         = aws_cloudwatch_log_group.api.name
          awslogs-region        = var.aws_region
          awslogs-stream-prefix = "api"
        }
      }
    }
  ])
}
```

---

# Fargate Serviceを作る

```hcl
resource "aws_ecs_service" "api" {
  name            = "${var.project_name}-api"
  cluster         = aws_ecs_cluster.main.id
  task_definition = aws_ecs_task_definition.api.arn

  desired_count = 1
  launch_type   = "FARGATE"

  network_configuration {
    subnets = var.private_subnet_ids

    security_groups = [
      aws_security_group.ecs.id
    ]

    assign_public_ip = false
  }
}
```

本番を意識するならECS TaskはPrivate Subnetへ置く構成が基本です。

---

# RDSへ接続する

第13回のローカル環境では、

```text
db:5432
```

へ接続していました。

AWSでは、

```text
RDS Endpoint
```

を使います。

ただし、

> **Endpoint・User・PasswordをImageへ埋め込まない**

ようにします。

第16回でSecrets Managerを使ってTaskへ渡します。

---

# Security Groupを確認する

重要です。

RDSは、

```text
ECS Security Group
```

からの5432だけ許可します。

概念的には、

```text
ECS SG
↓ TCP 5432
RDS SG
```

です。

RDSを、

```text
0.0.0.0/0
```

へ公開しません。

---

# ALBを使う

外部からECS Taskへ直接アクセスさせるのではなく、

```text
Internet
↓
ALB
↓
ECS
```

とします。

APIなら、

```text
/analysis
/health
```

へRoutingできます。

UIは別Target Groupにする構成も取れます。

---

# Health Checkを利用する

第11回で、

```text
GET /health
```

を作りました。

これをALB Health Checkに利用できます。

FastAPI側：

```python
@app.get("/health")
async def health() -> dict[str, str]:
    return {
        "status": "ok",
    }
```

ALB側：

```text
Path
/health
```

と設定します。

---

# ECS ServiceをDeployする

Image URIやTask DefinitionをTerraformへ反映したら、

```bash
terraform plan
```

を確認します。

その後、

```bash
terraform apply
```

します。

ECS Serviceが新しいTask Definitionを使ってTaskを起動します。

---

# CloudWatch Logsを確認する

ECS Task Definitionで、

```text
awslogs
```

を設定していれば、Containerの標準出力・標準エラーをCloudWatch Logsへ送れます。

たとえば、

```text
/ecs/ai-agent-practice/api
```

のLog Groupを確認します。

---

# AWS上でHealth Checkする

ALB DNS Nameが、

```text
example-alb-xxxx.ap-northeast-1.elb.amazonaws.com
```

なら、

```bash
curl \
  http://<ALB_DNS_NAME>/health
```

とします。

```json
{
  "status": "ok"
}
```

が返れば、最低限、

```text
ALB
↓
ECS
↓
FastAPI
```

が動いています。

---

# Analysis APIを確認する

```bash
curl \
  -X POST \
  http://<ALB_DNS_NAME>/analysis \
  -H "Content-Type: application/json" \
  -d '{
    "question": "地域別売上を分析してください",
    "session_id": "aws-demo"
  }'
```

ここで、

```text
FastAPI
↓
Agent
↓
RDS
```

まで動作すれば、AWS E2Eが通っています。

---

# LocalとAWSで同じApplicationを使う

重要なのは、

```text
Application CodeをAWS専用に書き換えない
```

ことです。

違いはConfigurationへ寄せます。

```text
Local
DATABASE_URL=postgresql+psycopg://...@db:5432/...

AWS
DATABASE_URL=RDS接続情報
```

Applicationのロジックは同じです。

---

# Deployは「起動した」で終わらない

AWS上でContainerが起動しても、本番品質とは限りません。

まだ、

```text
Secret管理
Monitoring
Alert
Evaluation
Failure Analysis
Operational Runbook
```

が残っています。

そのため、第15回は、

> **AWSへDeployできた**

ところまでです。

---

# 今回のArchitecture

```text
                 Internet
                    │
                    ▼
        ┌─────────────────────┐
        │ Application         │
        │ Load Balancer       │
        └─────────┬───────────┘
                  │
          ┌───────┴────────┐
          ▼                ▼
┌──────────────────┐ ┌──────────────────┐
│ ECS / Fargate    │ │ ECS / Fargate    │
│ Streamlit UI     │ │ FastAPI + Agent  │
└──────────────────┘ └────────┬─────────┘
                              │
                              ▼
                     ┌──────────────────┐
                     │ RDS PostgreSQL   │
                     └──────────────────┘

ECR
├─ UI Image
└─ API Image

CloudWatch
└─ ECS Logs
```

---

# 第15回で理解しておきたい6つのこと

```text
1. ECR
Container ImageをAWSへ保存

2. ECS
Container実行を管理

3. Fargate
Server管理なしでTaskを実行

4. ALB
外部HTTP Trafficを受ける

5. RDS
Managed PostgreSQL

6. E2E Test
ALB → ECS → Agent → RDSまで確認
```

---

# 今回あえてやらなかったこと

| 機能 | 今回 | 扱う回 |
|---|---:|---:|
| ECR | ○ | 第15回 |
| ECS / Fargate | ○ | 第15回 |
| RDS | ○ | 第15回 |
| ALB | ○ | 第15回 |
| CloudWatch Logs | ○ | 基本のみ |
| Secrets Manager | × | 第16回 |
| Alarm / Monitoring | × | 第16回 |
| Evaluation | × | 第16回 |

---

# まとめ

今回は、Docker化した売上分析AgentをAWSへDeployしました。

Flowは、

```text
Docker Image
↓
ECR
↓
ECS / Fargate
↓
FastAPI / Streamlit
↓
RDS PostgreSQL
```

です。

中心メッセージは、

> **Localで動いていたContainerを、Configurationを切り替えてAWSへ持っていく**

ことです。

---

# 次回予告

## 第16回：AIエージェントは「動いた」で終わらない──CloudWatch・Secrets・Evaluationまで

最終回は、

```text
Secrets
Logs
Metrics
Tracing
Evaluation
Operational Review
```

を追加します。

テーマは、

> **Deploy済みとProduction Readyは同じではない**

です。

---

# 関連記事・教材

## AIエージェント実践ロードマップ

SDD・設計・実装・PoC・AWS本番までの全体像はこちら。

https://zenn.dev/tigerone1945/articles/aais-00-ai-agent-implementation-roadmap-hub

---

# 参考

Amazon ECR：

https://docs.aws.amazon.com/AmazonECR/latest/userguide/what-is-ecr.html

Amazon ECS / Fargate：

https://docs.aws.amazon.com/AmazonECS/latest/developerguide/AWS_Fargate.html

Amazon RDS for PostgreSQL：

https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_PostgreSQL.html

ECS Logs to CloudWatch：

https://docs.aws.amazon.com/AmazonECS/latest/developerguide/using_awslogs.html
