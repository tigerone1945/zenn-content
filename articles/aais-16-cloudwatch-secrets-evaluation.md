---
title: "第16回 AIエージェントは「動いた」で終わらない──CloudWatch・Secrets・Evaluationまで"
emoji: "📈"
type: "tech"
topics:
  - AIエージェント
  - AWS
  - CloudWatch
  - SecretsManager
  - Evaluation
published: true
---

# はじめに

第15回では、Docker化した売上分析AgentをAWSへDeployしました。

構成は、

```text
Internet
↓
ALB
↓
ECS / Fargate
↓
FastAPI + Agents SDK
↓
RDS PostgreSQL
```

です。

ここまで来ると、

> 「本番化できた」

ように見えます。

しかし、ApplicationがAWS上で起動しただけでは、

> **Production Ready**

とは言えません。

本番運用では、

```text
Secretを安全に扱えるか
障害を検知できるか
何が起きたか追跡できるか
AI品質が劣化していないか
問題発生時に再現できるか
```

まで考える必要があります。

そこで最終回となる第16回では、

> **Secrets / Monitoring / Tracing / Evaluation**

をまとめて追加します。

---

# 今回のゴール

最終構成は、

```text
User
↓
ALB
↓
ECS / Fargate
↓
FastAPI
↓
Manager Agent
↓
Function Tools
↓
RDS

Secrets
↓
Secrets Manager

Application Logs
↓
CloudWatch Logs

Metrics / Alarm
↓
CloudWatch

Agent Execution
↓
OpenAI Tracing

Quality
↓
Evaluation
```

です。

---

# 「動く」と「運用できる」は違う

PoCでは、

```text
正しい回答が返った
```

だけでも大きな成果です。

しかし本番では、

```text
いつ失敗した？
なぜ失敗した？
何件失敗している？
Costは増えていない？
回答品質は落ちていない？
Secretは安全？
```

という質問に答えられる必要があります。

---

# Production Readinessを4つに分ける

今回は次の4領域で確認します。

```text
1. Secrets
機密情報を安全に渡す

2. Observability
Log / Metric / Traceで動作を見る

3. Evaluation
AI品質を継続的に確認する

4. Operations
異常時に対応できるようにする
```

---

# 1. Secrets Managerへ移行する

第13〜15回では、分かりやすさのために、

```text
OPENAI_API_KEY
DATABASE_URL
```

をEnvironment Variableとして扱っていました。

本番では、Secret値をTerraformやDocker Imageへ直接書かず、

```text
AWS Secrets Manager
```

へ保存します。

---

# Secrets Manager Resource

Terraform例：

```hcl
resource "aws_secretsmanager_secret" "app" {
  name = "${var.project_name}/app"
}
```

Secret Valueそのものは、

```text
Terraform Stateに含める設計
```

を避けたい場合があります。

そのため実運用では、Secret Valueの登録手順をTerraform外へ分ける構成も検討します。

---

# ECS Task DefinitionからSecretを参照する

Task Definitionでは、

```hcl
secrets = [
  {
    name      = "OPENAI_API_KEY"
    valueFrom = "${aws_secretsmanager_secret.app.arn}:OPENAI_API_KEY::"
  },
  {
    name      = "DATABASE_URL"
    valueFrom = "${aws_secretsmanager_secret.app.arn}:DATABASE_URL::"
  }
]
```

のようにSecretをContainerへ渡す構成を取れます。

---

# IAM Permissionも必要

ECS Task Execution Roleには、

```text
secretsmanager:GetSecretValue
```

など、必要なPermissionだけを付与します。

原則は、

> **Least Privilege**

です。

---

# 2. CloudWatch Logs

第15回でECSの`awslogs`を設定しました。

ECS/Fargateでは、Task Definitionの`logConfiguration`で`awslogs` Driverを設定すると、Container LogをCloudWatch Logsへ送れます。

---

# Application Logを構造化する

単純な、

```python
print("error")
```

より、

```json
{
  "event": "analysis_completed",
  "session_id": "abc",
  "analysis_type": "region_sales",
  "duration_ms": 1350,
  "status": "success"
}
```

のような構造化Logが扱いやすくなります。

Python例：

```python
import json
import logging
import time


logger = logging.getLogger(
    "ai_agent_app"
)

logging.basicConfig(
    level=logging.INFO
)


def log_event(
    event: str,
    **kwargs,
) -> None:
    payload = {
        "event": event,
        **kwargs,
    }

    logger.info(
        json.dumps(
            payload,
            ensure_ascii=False,
        )
    )
```

---

# API処理時間を記録する

```python
start = time.perf_counter()

try:
    result = await run_sales_agent_async(
        question=request.question,
        session_id=request.session_id,
    )

except Exception:
    log_event(
        "analysis_failed",
        session_id=request.session_id,
    )
    raise

duration_ms = int(
    (
        time.perf_counter()
        - start
    )
    * 1000
)

log_event(
    "analysis_completed",
    session_id=request.session_id,
    analysis_type=result.analysis_type,
    duration_ms=duration_ms,
)
```

---

# PIIをLogへ出しすぎない

Logは便利ですが、

```text
顧客名
質問全文
API Key
DB Password
```

を無条件に出してはいけません。

特に、

```text
User Input
Model Input / Output
Tool Input / Output
```

はSensitive Dataを含む可能性があります。

---

# 3. CloudWatch Alarm

Monitoringでは、

```text
異常を見えるようにする
```

だけでなく、

```text
異常を通知できる
```

必要があります。

たとえばALBやECSの、

```text
5xx
CPU
Memory
Healthy Host Count
```

などを監視対象にできます。

---

# 5xx Alarmの考え方

概念例：

```hcl
resource "aws_cloudwatch_metric_alarm" "alb_5xx" {
  alarm_name = "${var.project_name}-alb-5xx"

  comparison_operator = "GreaterThanThreshold"
  evaluation_periods  = 2

  metric_name = "HTTPCode_Target_5XX_Count"
  namespace   = "AWS/ApplicationELB"

  period    = 60
  statistic = "Sum"
  threshold = 5
}
```

実際にはDimensionや通知先を設定します。

---

# TracingはCloudWatch Logとは別

第5回でOpenAI Agents SDKのTracingを導入しました。

CloudWatch LogsとTracingは役割が違います。

```text
CloudWatch
＝Application / Infrastructure Observability

OpenAI Tracing
＝Agent Workflow Observability
```

たとえば、

```text
HTTP 500になった
```

ことはCloudWatchで見つけられます。

そのとき、

```text
どのAgentが
どのToolを呼び
どこで失敗したか
```

をTracingで追う、という使い分けができます。

---

# 4. Evaluationを入れる

AI Applicationでは、

```text
Serverが正常
```

でも、

```text
回答品質が悪化
```

している可能性があります。

そのため、

> **System Health**

と、

> **AI Quality**

を分けて監視します。

---

# Evaluation Datasetを作る

たとえば、

```text
evaluation/
└── cases.json
```

を作ります。

```json
[
  {
    "id": "sales-summary-001",
    "question": "売上全体をまとめてください",
    "expected_analysis_type": "sales_summary",
    "must_contain": [
      "売上",
      "キャンセル"
    ]
  },
  {
    "id": "region-001",
    "question": "地域別売上を分析してください",
    "expected_analysis_type": "region_sales",
    "must_contain": [
      "地域"
    ]
  }
]
```

---

# Evaluation Runner

```python
import json
from pathlib import Path


CASES_PATH = Path(
    "evaluation/cases.json"
)


async def run_evaluation() -> None:
    cases = json.loads(
        CASES_PATH.read_text(
            encoding="utf-8"
        )
    )

    passed = 0

    for case in cases:
        result = await run_sales_agent_async(
            question=case["question"],
            session_id=(
                f'eval-{case["id"]}'
            ),
        )

        ok_type = (
            result.analysis_type
            == case[
                "expected_analysis_type"
            ]
        )

        output_text = (
            result.result_summary
            + "\n"
            + "\n".join(
                result.key_findings
            )
        )

        ok_words = all(
            word in output_text
            for word
            in case["must_contain"]
        )

        if ok_type and ok_words:
            passed += 1

    print(
        f"{passed}/{len(cases)} passed"
    )
```

---

# EvaluationはTestと同じではない

通常のSoftware Testは、

```text
Functionが期待通り返る
API Statusが正しい
SQL結果が正しい
```

を検証できます。

AI Evaluationでは、

```text
意図した分析か
必要な情報を含むか
禁止事項を破っていないか
```

などを確認します。

両方必要です。

---

# Regression Evaluation

Agent PromptやToolを変更したら、

```text
以前通っていたEvaluationが落ちていないか
```

を確認します。

つまり、

```text
Code Regression Test
＋
AI Evaluation
```

です。

---

# Failure Analysis

Evaluationが失敗したら、単純にPromptを直す前に、

```text
Input理解
Tool Selection
Tool Result
Structured Output
Manager Integration
```

のどこで失敗したかを確認します。

ここでTracingが役立ちます。

---

# MonitoringとEvaluationをつなぐ

理想的には、

```text
Production Error
↓
Log / Trace確認
↓
Failure Case化
↓
Evaluation Datasetへ追加
↓
修正
↓
Regression Evaluation
```

というLoopを作ります。

つまり、

> **本番障害を学習資産へ変える**

構成です。

---

# Production Readiness Checklist

最終的に、少なくとも次を確認します。

| 項目 | 確認内容 |
|---|---|
| Secrets | SecretをImageやGitへ入れていない |
| Network | RDSをPublic公開していない |
| IAM | 必要最小限の権限 |
| Logs | Application Errorを追跡できる |
| Metrics | 5xx / CPU / Memory等を確認できる |
| Tracing | Agent / Tool実行を追跡できる |
| Evaluation | 代表CaseをRegression確認できる |
| DB | Backup / Recovery方針がある |
| Deployment | Versionを特定できる |
| Rollback | 戻し方を決めている |

---

# 第1回から第16回までの完成形

このシリーズでは、1つのCSVから始めました。

```text
第1回
Agent / Runner
↓
第2回
Function Tools
↓
第3回
Structured Output
↓
第4回
Streamlit
↓
第5回
Sessions / Tracing
↓
第6回
Guardrails
↓
第7回
Human-in-the-Loop
↓
第8回
SQLite
↓
第9回
Multi-table / Join Validation
↓
第10回
Multi-Agent
↓
第11回
FastAPI
↓
第12回
Docker
↓
第13回
PostgreSQL
↓
第14回
Terraform
↓
第15回
AWS
↓
第16回
Monitoring / Secrets / Evaluation
```

最初は、

```text
CSV
↓
Agent
```

だけでした。

最終的には、

```text
User
↓
ALB
↓
ECS / Fargate
↓
FastAPI
↓
Manager Agent
├─ Data Quality Agent
├─ Sales Analyst Agent
└─ Business Insight Agent
↓
Function Tools
↓
RDS PostgreSQL

＋ Guardrails
＋ HITL
＋ Sessions
＋ Tracing
＋ Secrets Manager
＋ CloudWatch
＋ Evaluation
```

まで育ちました。

---

# このシリーズで一番大事なこと

16回を通して追加した技術は多くあります。

しかし、本質は、

> **機能を増やすこと**

ではありません。

重要なのは、

```text
責務を分ける
境界を作る
危険な処理を制御する
状態を管理する
実行を追跡する
評価できるようにする
```

ことです。

AIエージェントを業務システムにするとは、

> **LLMを呼び出すことではなく、LLMをシステムの中に安全に配置すること**

だと考えると、全16回の流れがつながります。

---

# 第16回で理解しておきたい6つのこと

```text
1. Secrets Manager
SecretをCode / Imageから分離

2. CloudWatch Logs
Applicationの実行を記録

3. Metrics / Alarm
異常を検知する

4. OpenAI Tracing
Agent Workflowを追跡する

5. Evaluation
AI品質を継続確認する

6. Production Readiness
Deployと運用可能状態を分ける
```

---

# まとめ

最終回では、

```text
Secrets
Monitoring
Tracing
Evaluation
```

を追加しました。

ここで初めて、

> **AWS上で動くAIエージェント**

から、

> **運用・改善を続けられるAIエージェント**

へ変わります。

シリーズ全体の最終メッセージは、

> **AIエージェントは「動いた」で完成ではない**

です。

本番では、

```text
安全に動かす
見えるようにする
失敗を検知する
品質を評価する
改善を繰り返す
```

ところまでが実装です。

---

# 次に進むなら

この16回で、Single AgentからAWS本番運用までの基礎的な道筋を一通り通りました。

次の発展テーマとしては、

```text
Analysis Planner
Hypothesis Generator
Evidence Validator
Predictive Analysis
Business Action
Critic Agent
Human Review
Automatic Re-analysis
```

のような、

> **より自律的な分析Agent**

へ発展できます。

ただし、まずは今回作ったApplicationを、

```text
小さく
追跡可能に
評価可能に
安全に
```

運用できる状態にすることが先です。

---

# 関連記事・教材

## AIエージェント実践ロードマップ

SDD・設計・実装・PoC・AWS本番までの全体像はこちら。

https://zenn.dev/tigerone1945/articles/aais-00-ai-agent-implementation-roadmap-hub

---

# 参考

AWS Secrets Manager：

https://docs.aws.amazon.com/secretsmanager/

Amazon CloudWatch：

https://docs.aws.amazon.com/cloudwatch/

Amazon ECS Logs to CloudWatch：

https://docs.aws.amazon.com/AmazonECS/latest/developerguide/using_awslogs.html

OpenAI Agents SDK Tracing：

https://openai.github.io/openai-agents-python/tracing/
