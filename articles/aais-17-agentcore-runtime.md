---
title: "第17回 OpenAI Agents SDKのAgentをAmazon Bedrock AgentCore Runtimeへ──ECSとは違うAgent専用Runtime"
emoji: "🚀"
type: "tech"
topics:
  - AIエージェント
  - OpenAIAgentsSDK
  - AgentCore
  - AWS
  - Python
published: true
published_at: "2026-12-15 07:00"
---

# はじめに

この原稿は「Zenn_AIエージェント実装実践」第1〜16回の後続となる **AgentCore拡張編** です。

第15回ではDocker化したApplicationをECS/FargateへDeployし、第16回ではCloudWatch、Secrets、Tracing、Evaluationまで追加しました。

つまり第1〜16回で、**汎用Web ApplicationとしてAIエージェントをAWSへ本番化する流れ**は一通り完成しています。

では、Amazon Bedrock AgentCoreを使うと何が変わるのでしょうか。

AgentCore Runtimeは、AI AgentやToolを実行するためのServerlessなAgent専用Runtimeです。重要なのは、Strands専用でもBedrock Model専用でもないことです。AWS公式ではFramework Agnostic / Model Flexibleとして説明され、OpenAI Agents SDKのIntegration例も提供されています。

今回から5回に分けて、次を扱います。

```text
第17回 Runtime
第18回 Memory
第19回 Gateway
第20回 Identity
第21回 Observability / Evaluations
```

---

# 今回のゴール

第16回までのOpenAI Agents SDK Agentを、

```text
OpenAI Agents SDK
↓
BedrockAgentCoreApp
↓
AgentCore Runtime
```

へ載せます。

最終的に、

```bash
agentcore dev
agentcore deploy
agentcore invoke
```

というAgentCore CLIの開発Loopを体験します。

---

# ECS/Fargate版を置き換えるのか？

いいえ。

このシリーズでは、

```text
第15〜16回
汎用AWS Applicationとして本番化

第17〜21回
Agent向けManaged Serviceで本番化
```

という2つのProduction Routeとして比較します。

ECS/Fargateは、Container、Network、Task Definition、ALB、Serviceなどを自分で設計する汎用的な方法です。

一方AgentCore Runtimeでは、Agent Runtimeを中心にMemory、Gateway、Identity、Observability、Evaluationsなどを接続しやすくなります。

| 観点 | ECS/Fargate版（第15〜16回） | AgentCore Runtime版（今回） |
|---|---|---|
| 実行単位 | Container / Task | Agent Runtime |
| 入口 | ALB + FastAPI | InvokeAgentRuntime |
| Network設計 | VPC・SG・ALBを自分で設計 | Runtime側が担当（必要なら設定） |
| Session | 自分で設計 | `runtimeSessionId`が標準で付く |
| 記憶・Tool・認証 | 自分で実装・接続 | Managed Capabilityとして追加 |
| 自由度 | 高い | Agent向けに整理されている |

どちらが優れているかではなく、**何を自分で持ち、何をServiceへ任せるか**の違いです。

---

# Architecture

第16回まで：

```text
Browser
↓
ALB
↓
ECS/Fargate
↓
FastAPI
↓
OpenAI Agents SDK
↓
PostgreSQL
```

今回：

```text
Client
↓
InvokeAgentRuntime
↓
Amazon Bedrock AgentCore Runtime
↓
OpenAI Agents SDK
↓
Tools / PostgreSQL
```

FastAPIとALBの位置に、Runtimeの呼び出しAPIが入ります。

---

# 前提環境

AgentCore CLIはNode.js 20+を前提とします。

```bash
node --version
python --version
aws --version
```

AWS Credentialも設定します。

```bash
aws configure
```

本番ではAccess Keyを直接持たず、SSOやIAM Roleを使う方が安全です。学習用に一時的に設定する場合も、Keyは`.env`やGitへ入れないでください。

---

# AgentCore CLIを準備する

```bash
npm install -g @aws/agentcore
```

確認します。

```bash
agentcore --help
```

Python側ではAgentCore SDKも使います。

```bash
uv add bedrock-agentcore
```

CLIのCommandやOptionは更新されることがあります。手元のVersionで`agentcore --help`と公式Referenceを確認しながら進めてください。

---

# フォルダー構成

第16回までのProjectへ、Runtime用のEntrypointを足します。

```text
sales-agent/
├─ app.py                 ← 今回追加（Runtime Adapter）
├─ agent_service.py       ← 既存（Manager Agent）
├─ tools/                 ← 既存（Function Tools）
├─ repositories/          ← 既存（PostgreSQL）
├─ pyproject.toml
└─ agentcore/             ← AgentCore CLIのProject設定
```

新しく書くのは`app.py`だけです。`agent_service.py`やTool群には手を入れません。

---

# 既存Agentを残す

重要なのは、第1〜16回のAgent本体を書き直さないことです。

既存の`agent_service.py`にManager Agentがあるとします。

```python
manager_agent = Agent(
    name="Sales Analysis Manager",
    instructions="...",
    tools=[
        ...
    ],
)
```

AgentCore対応では、**既存Agentの外側にRuntime Adapterを追加する**だけにします。

---

# AgentCore Runtime Adapter

`app.py`を追加します。

```python
import logging

from agents import Runner
from bedrock_agentcore.runtime import BedrockAgentCoreApp

from agent_service import manager_agent


logger = logging.getLogger(__name__)

app = BedrockAgentCoreApp()

MAX_PROMPT_LENGTH = 2000


@app.entrypoint
async def invoke(payload, context):
    question = str(payload.get("prompt", "")).strip()

    if not question:
        return {"error": "prompt is required"}

    if len(question) > MAX_PROMPT_LENGTH:
        return {"error": f"prompt must be {MAX_PROMPT_LENGTH} characters or less"}

    try:
        result = await Runner.run(manager_agent, question)
    except Exception:
        logger.exception("agent run failed: session_id=%s", context.session_id)
        return {"error": "agent execution failed"}

    output = result.final_output

    if hasattr(output, "model_dump"):
        output = output.model_dump()

    return {
        "session_id": context.session_id,
        "response": output,
    }


if __name__ == "__main__":
    app.run()
```

第6回のGuardrailsで入力を検証したのと同じく、**RuntimeのEntrypointも外部入力の入口**です。空文字と長すぎる入力を先に弾いています。

例外は握りつぶさず、Logへ原因を残したうえで、Clientには内部情報を含まないMessageだけを返します。

ポイントは、

```text
AgentCore Runtime
↓
BedrockAgentCoreApp
↓
OpenAI Agents SDK Runner
```

という境界です。

`Runner.run_sync()`ではなく`await Runner.run()`を使っているのは、Runtimeのイベントループを塞がないためです。

---

# OpenAI Modelをそのまま使える

AgentCore RuntimeはModelをBedrockへ固定しません。

したがって、

```text
OpenAI Agents SDK
+
OpenAI Model
+
AgentCore Runtime
```

という構成も可能です。

このシリーズでは、まず既存のOpenAI Agents SDK実装を維持します。

その場合、Runtime上のProcessにも`OPENAI_API_KEY`が必要です。Source Codeや`agentcore.json`へ直書きせず、Secretとして渡します。

```text
Local開発   → .env（Gitへ入れない）
Runtime     → 環境変数 / Secret
第20回      → AgentCore Identity のCredential Provider
```

第20回で、このAPI Keyの扱いをIdentityへ寄せていきます。

---

# Local開発

AgentCore CLIのProjectとして設定したら、

```bash
agentcore dev
```

を使います。

Local ServerとInspectorを使い、対話・Trace確認をしながら開発できます。

Local Serverで、

```text
空のpromptはErrorになる
売上全体のまとめが返る
地域別の質問でTool Callが走る
```

を確認してからDeployします。Local ServerへのInvoke方法はCLIのVersionで異なるため、`agentcore dev`の出力と公式Referenceに従ってください。

Deployまで進めると、失敗したときの切り分け範囲が広がります。ECS/Fargate版で第12回にDockerをLocalで動かしてから第15回へ進めたのと同じ順序です。

---

# Deploy前にDry Runする

いきなりDeployせず、

```bash
agentcore deploy --dry-run
```

で変更内容を確認します。

第14回のTerraformで行った、

```text
plan
↓
review
↓
apply
```

と同じ考え方です。

作成されるRole、Resource、Permissionを確認し、意図しない変更が含まれていないかを見てからDeployへ進みます。

---

# Deployする

```bash
agentcore deploy
```

状態を確認します。

```bash
agentcore status
```

Deploy後は、次を控えておきます。

```text
Agent Runtime ARN
CloudWatch Logsの場所
```

ARNは次のAWS SDK呼び出しで使います。

---

# DeployしたAgentを呼ぶ

```bash
agentcore invoke \
  --prompt "地域別売上を分析してください"
```

これで、

```text
CLI
↓
AgentCore Runtime
↓
OpenAI Agents SDK
↓
Sales Analysis Agent
```

が動きます。

---

# AWS SDKから呼ぶ

Applicationから呼ぶ場合は`InvokeAgentRuntime`を使えます。

```python
import json
import uuid

import boto3
from botocore.config import Config
from botocore.exceptions import BotoCoreError, ClientError


client = boto3.client(
    "bedrock-agentcore",
    region_name="ap-northeast-1",
    config=Config(
        connect_timeout=5,
        read_timeout=120,
        retries={"max_attempts": 3, "mode": "standard"},
    ),
)


def invoke_agent(prompt: str, session_id: str | None = None) -> str:
    try:
        response = client.invoke_agent_runtime(
            agentRuntimeArn="<AGENT_RUNTIME_ARN>",
            runtimeSessionId=session_id or str(uuid.uuid4()),
            payload=json.dumps({"prompt": prompt}).encode(),
            qualifier="DEFAULT",
        )
    except (ClientError, BotoCoreError) as error:
        raise RuntimeError(f"invoke_agent_runtime failed: {error}") from error

    chunks = [chunk.decode("utf-8") for chunk in response.get("response", [])]
    return "".join(chunks)


if __name__ == "__main__":
    print(invoke_agent("カテゴリ別売上を分析してください"))
```

第16回で見たとおり、外部への通信は必ず失敗する可能性があります。Timeout、Retry、Errorの包み方を最初から入れておきます。

Agent実行は数十秒かかることがあるため、`read_timeout`は短くしすぎないようにします。

実行者には、

```text
bedrock-agentcore:InvokeAgentRuntime
```

のPermissionが必要です。

```json
{
  "Effect": "Allow",
  "Action": "bedrock-agentcore:InvokeAgentRuntime",
  "Resource": "<AGENT_RUNTIME_ARN>*"
}
```

Resourceは特定のRuntimeへ絞ります。`*`で全Runtimeを許可する構成は避けます。

---

# DBへはどうつなぐのか？

第13〜15回のAgentはPostgreSQLを使います。RDSをPrivate Subnetへ置いているなら、Runtimeからそこへ到達する経路が必要です。

```text
AgentCore Runtime
↓
VPC設定
↓
Private Subnet
↓
RDS PostgreSQL
```

RuntimeにVPC接続を設定する方法が用意されています。ただし、Subnet、Security Group、Endpointは自分で設計する必要があります。

つまりAgentCore Runtimeにすると、Network設計が**消える**のではなく、**必要な部分だけに絞られる**と捉えるのが正確です。

---

# Session IDが重要になる

AgentCore RuntimeのInvocationには`runtimeSessionId`があります。

このSession IDは次回のAgentCore Memoryへつながります。

第5回ではOpenAI Agents SDK Sessionsを使いました。

次回は、

```text
OpenAI Agents SDK Session
```

と、

```text
AgentCore Runtime Session
AgentCore Memory
```

の役割を分けます。

同じ`runtimeSessionId`で呼ぶと、同じSessionとして扱われます。Clientは会話の単位ごとにIDを保持し、新しい会話を始めるときに新しいIDを発行します。

---

# FastAPIは不要になるのか？

AgentCore Runtimeを直接Invocation Endpointとして使う場合、FastAPIを必須にしない構成が取れます。

ただし、独自REST API Contract、既存Web APIとの統合、独自認証などが必要ならFastAPIを残す選択もあります。

つまり、

> FastAPIを使うかどうかではなく、どこにApplication Boundaryを置くか

の設計問題です。

```text
Browser
↓
FastAPI（認証・入力検証・REST Contract）
↓
InvokeAgentRuntime
↓
AgentCore Runtime
```

という構成も自然です。第11回のFastAPIをBFFとして残し、Agent実行だけをRuntimeへ移す形です。

---

# AgentCore Runtimeを使う意味

AgentCore Runtimeへ移す最大のポイントはContainerを動かすこと自体ではありません。

今後、

```text
Memory
Gateway
Identity
Observability
Evaluations
```

をAgentCoreのManaged Capabilityとして接続できる点です。

---

# よくある失敗

```text
1. payloadのKey名がClientとEntrypointで違う
   → "prompt" と "question" の不一致で空入力になる

2. OPENAI_API_KEYがRuntimeに渡っていない
   → Localでは動くのにDeploy後だけ失敗する

3. RDSへ到達できない
   → VPC / Security Groupの設定漏れ

4. Timeoutが短い
   → Agentの実行時間がClient側の上限を超える

5. runtimeSessionIdを毎回変えている
   → 会話が継続しない
```

Deploy後に動かないときは、まず`agentcore status`とCloudWatch Logsを確認します。

---

# 今回あえてやらなかったこと

```text
・Memoryをつなぐこと（第18回）
・Toolの外部化（第19回）
・Credentialの管理（第20回）
・Observability / Evaluationsの本格利用（第21回）
・CI/CDでの自動Deploy
・Blue/Green的な切り替え
```

今回は、

> **既存Agentを、そのままRuntimeへ載せる**

ところまでに絞っています。

---

# 第17回で理解したいこと

```text
1. AgentCore RuntimeはAgent専用Runtime
2. OpenAI Agents SDKを捨てる必要はない
3. Model ProviderもBedrockに限定されない
4. dev → deploy → invoke のLoopを作れる
5. ECS/Fargate版とは別のProduction Routeとして比較する
6. Entrypointも外部入力の入口として検証する
```

---

# まとめ

第15〜16回では、ContainerとNetworkを自分で組み、ECS/FargateへAgentをDeployしました。

今回は、同じAgentを**Agent専用のRuntime**へ載せました。

変えたのは、

```text
app.py
```

1ファイルだけです。

Agent本体、Tool、DB接続は第1〜16回のまま使えます。

AgentCore Runtimeの価値は、Containerを動かすことそのものではなく、

> **Memory / Gateway / Identity / Observability / Evaluations を、同じ土台へ足していける**

ことにあります。

次回は、その最初の一歩として、Agentに記憶を持たせます。

---

# 次回予告

## 第18回：AgentCore Memoryで会話と長期記憶を管理する

テーマは、

> **「同じ会話を覚える」と「次の会話でも覚えている」は別**

です。

---

# 関連記事・教材

## AIエージェント実践ロードマップ

SDD・設計・実装・PoC・AWS本番までの全体像はこちら。

https://zenn.dev/tigerone1945/articles/aais-00-ai-agent-implementation-roadmap-hub

---

# 参考

Amazon Bedrock AgentCore Runtime  
https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/agents-tools-runtime.html

AgentCore CLI  
https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/runtime-get-started-cli.html

Use any agent framework  
https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/using-any-agent-framework.html

InvokeAgentRuntime  
https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/runtime-invoke-agent.html
