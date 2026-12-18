---
title: "Seller Agent アーキテクチャの概要"
sidebarTitle: "Seller Agent アーキテクチャ"
description: "AAMP セラーエージェントの構成。MCP・A2A・REST のプロトコル層、ビジネスロジックのエンジン、CrewAI フロー、コネクター、インフラ。"
---

# このドキュメントについて

| 項目 | 内容 |
|------|------|
| 翻訳 | Advertisers and Publishers Transparency Initiative (APTI) |
| 原著者 | IAB Technology Laboratory (IAB Tech Lab) |
| 原文 | [Seller Agent docs/architecture/overview.md](https://github.com/IABTechLab/seller-agent/blob/9c3eee0/docs/architecture/overview.md) |
| ライセンス | [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0) |

※この翻訳は、IAB Tech Lab による公式なものではありません。翻訳の正確性については翻訳者が責任を負います。本ページは原文を日本語に翻訳したもので、図とコードは原文のままです。これは仕様書ではなくリファレンス実装のドキュメントです。本サイトに掲載していないページへのリンクは、[Seller Agent の公開ドキュメント](https://iabtechlab.github.io/seller-agent/)（英語）を指します。

***

Ad Seller Agent は、FastAPI の上に構築され、インテリジェントな意思決定のために CrewAI のエージェントフローを用いる、レイヤー構造のシステムです。

## アクセス経路

セラーエージェントは、クライアントの種類に応じて 3 つのプロトコルを公開しています。

```mermaid
graph LR
    subgraph "Buyer Agent"
        MCP_C[MCP Client]
        A2A_C[A2A Client]
    end

    subgraph "Human / Dashboard"
        REST_C[REST Client]
    end

    subgraph "Seller Agent"
        MCP_S["/mcp/ (Streamable HTTP)<br/>MCP Server"]
        A2A_S["/a2a/seller/jsonrpc<br/>A2A Server"]
        REST_S["REST API<br/>87 endpoints"]
        NLP[NL Processing]
        TOOLS[Seller Tools]
        FLOWS[CrewAI Flows]
        INFRA[Storage & Engines]
    end

    MCP_C -->|Structured tool calls| MCP_S
    A2A_C -->|Natural language JSON-RPC| A2A_S
    REST_C -->|HTTP verbs| REST_S

    MCP_S --> TOOLS
    A2A_S --> NLP --> TOOLS
    REST_S --> FLOWS

    TOOLS --> FLOWS
    FLOWS --> INFRA
```

| 経路 | フロー | 適した用途 |
|------|------|----------|
| **MCP** | バイヤーエージェント → MCP → セラーのツール → CrewAI フロー → ストレージ／エンジン | 自動化されたワークフロー、決定的なツール呼び出し |
| **A2A** | バイヤーエージェント → A2A → 自然言語処理 → セラーのツール → CrewAI フロー | 発見、交渉、対話型の問い合わせ |
| **REST** | 人間／ダッシュボード → REST API → CrewAI フロー → ストレージ／エンジン | オペレーター向けダッシュボード、エージェント以外のクライアント |

それぞれの詳細は [MCP Protocol](https://iabtechlab.github.io/seller-agent/api/mcp/)、[A2A Protocol](https://iabtechlab.github.io/seller-agent/api/a2a/)、[API Overview](https://iabtechlab.github.io/seller-agent/api/overview/) を参照してください。

## システムアーキテクチャ

```mermaid
graph TB
    subgraph External
        BA[Buyer Agent]
        AAMP[AAMP Registry]
        DSP[DSP / Ad Server]
    end

    subgraph "Seller Agent"
        subgraph "Protocol Layer"
            MCP[MCP Server<br/>/mcp/ Streamable HTTP]
            A2A[A2A Server<br/>/a2a/seller/jsonrpc]
            API[REST API<br/>87 endpoints, 25 tags]
        end

        AUTH[Auth & API Keys]
        REG[Agent Registry]

        subgraph "Business Logic"
            PE[Pricing Engine]
            NE[Negotiation Engine]
            YO[Yield Optimizer]
            MK[Media Kit Service]
        end

        subgraph "CrewAI Flows"
            PSF[Product Setup Flow]
            PHF[Proposal Handling Flow]
            DGF[Deal Generation Flow]
            DIF[Discovery Inquiry Flow]
        end

        subgraph "Infrastructure"
            EB[Event Bus]
            SM[Order State Machine]
            CR[Change Request Manager]
            AG[Approval Gate]
            ST[(Storage Backend)]
        end
    end

    BA -->|MCP tool calls| MCP
    BA -->|A2A JSON-RPC| A2A
    BA -->|REST HTTP| API
    MCP --> AUTH
    A2A --> AUTH
    API --> AUTH
    API --> REG
    REG -->|A2A| AAMP

    MCP --> PE
    MCP --> NE
    A2A --> PE
    A2A --> NE
    API --> PE
    API --> NE
    API --> MK
    NE --> PE
    NE --> YO

    MCP --> PSF
    MCP --> PHF
    A2A --> DIF
    API --> PSF
    API --> PHF
    API --> DGF
    API --> DIF
    PHF --> PE
    PHF --> AG

    API --> SM
    API --> CR
    SM --> ST
    CR --> ST
    EB --> ST
    AG --> ST
    PE --> ST
    MK --> ST

    DGF -->|Deal ID| DSP
```

## コンポーネント

### API 層

25 の OpenAPI タグにわたる 87 のエンドポイントを持つ **FastAPI アプリケーション**です。HTTP のルーティング、リクエストの検証、認証、レスポンスのシリアライズを扱います。[API Overview](https://iabtechlab.github.io/seller-agent/api/overview/) を参照してください。

### 認証とエージェントレジストリ

- **API Key Service** — API キーを作成、検証、失効させます。キーはバイヤーのアイデンティティ（シート、エージェンシー、広告主）を保持します。
- **Agent Registry** — バイヤーエージェントを信頼レベル（unknown、registered、approved、preferred、blocked）とともに管理します。レジストリ間の検証のために AAMP（IAB Agent & API Management Protocol）と連携します。[Authentication](https://iabtechlab.github.io/seller-agent/api/authentication/) を参照してください。

### ビジネスロジックのエンジン

- **PricingRulesEngine** — バイヤーのコンテキスト（ティア、ボリューム、ディールの種類）を考慮した割引を伴う、ティア制の価格を計算します。決定的で、LLM は呼び出しません。
- **NegotiationEngine** — 戦略に基づく応答で、複数ラウンドの価格交渉を管理します。戦略はバイヤーのアクセスティアから決まります。[Negotiation](https://iabtechlab.github.io/seller-agent/integration/negotiation/) を参照してください。
- **YieldOptimizer** — 交渉エンジンに、フロア価格の目安と譲歩の計算を提供します。
- **MediaKitService** — 3 層のパッケージカタログ（アドサーバーとの同期、キュレーションされたパッケージ、動的な組み立て）を管理します。

### CrewAI フロー

- **ProductSetupFlow** — 設定からプロダクトカタログを初期化します。
- **ProposalHandlingFlow** — AI エージェントを使ってバイヤーのプロポーザルを評価し、承諾、拒否、カウンターオファーのいずれかに振り分けます。
- **DealGenerationFlow** — 承諾されたプロポーザルを、OpenRTB のパラメーターを持つディールに変換します。
- **DiscoveryInquiryFlow** — バイヤーからの自然言語によるインベントリの問い合わせを扱います。

### コネクター層

3 系統の差し替え可能なコネクターが、セラーエージェントと外部システムの間でインベントリとディールを受け渡します。

- **AdServerClient** — パブリッシャーのアドサーバー（Google Ad Manager、FreeWheel、CSV）でのインベントリ同期とディールの設定。
- **SSPClient** — SSP のエクスチェンジを通じた DSP へのディールの配信（PubMatic MCP、Index Exchange REST、Magnite REST）。
- **DealSyncClient** — 外部のディール同期サービスを通じたディールの同期。実装は `DealSyncRegistry`（SSP レジストリと同列のもの）に登録されます。初期の実装は `DealsAPIMCPClient` で、交渉済みのディールを MCP Streamable HTTP で IAB の [deals-api-mcp](https://github.com/IABTechLab/deals-api-mcp) サーバー（IAB Deal Sync API v1.0）にプッシュします。[deals-api-mcp Integration](https://iabtechlab.github.io/seller-agent/integration/deals-api-mcp/) を参照してください。

### インフラ

- **Event Bus** — システムのすべての活動についてイベントを発行・保存します。7 つのカテゴリにわたる 22 種類のイベントがあります。[Event Bus](https://iabtechlab.github.io/seller-agent/event-bus/overview/) を参照してください。
- **Order State Machine** — 12 の状態と 20 の遷移を持つ正式な状態機械です。完全な監査証跡を備えます。[Order Lifecycle](https://iabtechlab.github.io/seller-agent/state-machines/order-lifecycle/) を参照してください。
- **Change Request Manager** — ディール成立後の変更を、重大度の分類と承認のルーティングを伴って扱います。[Change Requests](https://iabtechlab.github.io/seller-agent/api/change-requests/) を参照してください。
- **Approval Gate** — プロポーザルや高額の意思決定に対する、人間による承認（Human-in-the-loop）のワークフローです。
- **Storage Backend** — キーのプレフィックス規約を持つ、差し替え可能なストレージです。SQLite と Redis のバックエンドがあります。[Storage](https://iabtechlab.github.io/seller-agent/architecture/storage/) を参照してください。

## エコシステム

セラーエージェントは、IAB Tech Lab のエージェントエコシステムの一方の側です。もう一方の側については [Buyer Agent のアーキテクチャ](/docs/ja/buyer-agent-architecture) を参照してください。

### デプロイの選択肢

セラーエージェントは、2 つのデプロイ先をサポートしています。

| デプロイ先 | インフラ | LLM プロバイダー | ガイド |
|--------|---------------|-------------|-------|
| **ECS/Docker** | CloudFormation または Terraform、Aurora + Redis | Anthropic API（直接） | [Deployment](https://iabtechlab.github.io/seller-agent/guides/deployment/) |
| **AgentCore** | Bedrock AgentCore による管理、インメモリの SQLite | Bedrock Converse（ネイティブ） | [AgentCore Deployment](https://iabtechlab.github.io/seller-agent/guides/agentcore-deployment/) |

どちらのデプロイ先も、同じビジネスロジック、価格エンジン、ディール作成のコードを使います。AgentCore 向けのデプロイでは、コミュニティのコードを変更せずに `interfaces/agentcore/` と `patches/` を追加します。コンポーネントの構成とデータフローは [AgentCore Architecture](https://iabtechlab.github.io/seller-agent/architecture/agentcore/) を参照してください。

```mermaid
graph LR
    subgraph "Buyer Side"
        BA[Buyer Agent]
    end

    subgraph "Seller Side"
        SA[Seller Agent]
    end

    subgraph "Shared Infrastructure"
        AAMP[AAMP Registry]
    end

    BA -->|"1. Discover (GET /.well-known/agent.json)"| SA
    BA -->|"2. Receive buyer API key (operator mints via POST /auth/api-keys)"| SA
    BA -->|"3. MCP: Structured tool calls (/mcp/ Streamable HTTP)"| SA
    BA -->|"4. A2A: Natural language (/a2a/seller/jsonrpc)"| SA
    BA -->|"5. REST: Browse, quote, book, negotiate"| SA

    BA -.->|Register| AAMP
    SA -.->|Verify Agents| AAMP
```
