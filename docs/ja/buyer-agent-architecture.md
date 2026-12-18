---
title: "Buyer Agent アーキテクチャの概要"
sidebarTitle: "Buyer Agent アーキテクチャ"
description: "AAMP バイヤーエージェントの構成。FastAPI のサービス層、CrewAI のフローエンジンとエージェント階層、MCP・A2A・OpenDirect のプロトコルクライアント。"
---

# このドキュメントについて

| 項目 | 内容 |
|------|------|
| 翻訳 | Advertisers and Publishers Transparency Initiative (APTI) |
| 原著者 | IAB Technology Laboratory (IAB Tech Lab) |
| 原文 | [Buyer Agent docs/architecture/overview.md](https://github.com/IABTechLab/buyer-agent/blob/2067b3c/docs/architecture/overview.md) |
| ライセンス | [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0) |

※この翻訳は、IAB Tech Lab による公式なものではありません。翻訳の正確性については翻訳者が責任を負います。本ページは原文を日本語に翻訳したもので、図とコードは原文のままです。これは仕様書ではなくリファレンス実装のドキュメントです。本サイトに掲載していないページへのリンクは、[Buyer Agent の公開ドキュメント](https://iabtechlab.github.io/buyer-agent/)（英語）を指します。

***

バイヤーエージェントは、FastAPI のサービス層、CrewAI によるエージェントのオーケストレーション、[OpenDirect](https://iabtechlab.com/standards/opendirect/) プロトコルのクライアントを組み合わせた多層構造のシステムです。

アーキテクチャは、関心事を 3 つのレイヤーに分けています。キャンペーンブリーフを受け付けてステータスを公開する HTTP API、明確に定義された状態を通じて購入プロセスをオーケストレーションするフローエンジン、そしてセラーエージェントと通信するプロトコルクライアント群です。この分離により、フローのロジックに手を入れずに、バイヤーとセラーの通信方法（MCP、A2A、REST）を変更できます。また、API の外部仕様を変えずにフローを拡張できます。

## システムアーキテクチャ

```mermaid
graph TB
    User["User / Campaign Manager"]

    subgraph BuyerAgent["Ad Buyer Agent"]
        API["FastAPI API Layer<br/>(port 8001)"]
        Flow["CrewAI Flow Engine<br/>(DealBookingFlow)"]

        subgraph Agents["CrewAI Agent Hierarchy"]
            Portfolio["Portfolio Manager Agent<br/>(budget allocation)"]
            Branding["Branding Specialist<br/>(display/video)"]
            CTV["CTV Specialist<br/>(streaming)"]
            Mobile["Mobile Specialist<br/>(app inventory)"]
            Performance["Performance Specialist<br/>(remarketing)"]
        end

        subgraph Clients["Protocol Clients"]
            Unified["UnifiedClient<br/>(protocol switch)"]
            MCPClient["IABMCPClient<br/>(MCP SDK / SSE)"]
            A2AClient["A2AClient<br/>(JSON-RPC 2.0)"]
            ODClient["OpenDirect Client<br/>(httpx)"]
        end

        State["Flow State<br/>(BookingState)"]
    end

    subgraph SellerAgent["Seller Agent"]
        SellerMCP["MCP Server<br/>(/mcp/sse)"]
        SellerA2A["A2A Server<br/>(/a2a/*/jsonrpc)"]
        SellerAPI["OpenDirect 2.1 API"]
        Catalog["Product Catalog"]
        Booking["Booking Engine"]
    end

    User -->|"campaign brief"| API
    API -->|"background task"| Flow
    Flow --> Portfolio
    Portfolio -->|"channel budgets"| Branding
    Portfolio -->|"channel budgets"| CTV
    Portfolio -->|"channel budgets"| Mobile
    Portfolio -->|"channel budgets"| Performance
    Branding --> Unified
    CTV --> Unified
    Mobile --> Unified
    Performance --> Unified
    Unified -->|"structured tools"| MCPClient
    Unified -->|"natural language"| A2AClient
    MCPClient -->|"MCP / SSE"| SellerMCP
    A2AClient -->|"JSON-RPC"| SellerA2A
    SellerMCP --> Catalog
    SellerMCP --> Booking
    SellerA2A --> Catalog
    SellerA2A --> Booking
    Flow --> State
    ODClient -->|"OpenDirect HTTP"| SellerAPI
    SellerAPI --> Catalog
    SellerAPI --> Booking
    API -->|"status / results"| User
```

## アーキテクチャの全体像

アーキテクチャのセクションでは、次のトピックを扱います。

| トピック | 内容 |
|-------|---------------|
| **[Agent Hierarchy](https://iabtechlab.github.io/buyer-agent/architecture/agent-hierarchy/)** | 3 階層のエージェント構造：ポートフォリオマネージャー、チャネルスペシャリスト、ツールレベルのエージェント |
| **[Booking Flow](https://iabtechlab.github.io/buyer-agent/architecture/booking-flow/)** | キャンペーン単位のオーケストレーションである DealBookingFlow の詳細なシーケンス図 |
| **[Order State Machine](https://iabtechlab.github.io/buyer-agent/state-machines/order-lifecycle/)** | ガード条件と監査証跡を備えた 12 のディール状態と 9 のキャンペーン状態 |
| **[Event Bus](https://iabtechlab.github.io/buyer-agent/event-bus/overview/)** | すべてのフローにわたって構造化された可観測性を提供する 38 種類のイベント |
| **[Deal Store](https://iabtechlab.github.io/buyer-agent/architecture/deal-store/)** | ディールのライフサイクル、交渉履歴、監査証跡のための同期的な SQLite 永続化 |
| **[Storage Layer](https://iabtechlab.github.io/buyer-agent/architecture/storage-backends/)** | バイヤーのすべての状態を永続化する、SQLite ベースのドメインストア |
| **[Models](https://iabtechlab.github.io/buyer-agent/architecture/models/)** | API リクエスト、フローの状態、ディールの記録のための Pydantic データモデル |
| **[Tools Reference](https://iabtechlab.github.io/buyer-agent/architecture/tools/)** | 調査、予約、交渉のためにエージェントが使える CrewAI ツール |

### フローのエントリポイント

バイヤーには、正規のフローのエントリポイントが 1 つあります。**DealBookingFlow**（キャンペーンフロー）です。これはキャンペーンブリーフから始まります。ポートフォリオマネージャーがチャネル間で予算を配分し、チャネルスペシャリストが並行してインベントリを調査し、推奨案が作成・承認された後、複数セラーのオーケストレーターを通じてディールが予約されます。単一の特定のディールは、フローを使わずに、`DealsClient` の見積もり後予約（quote-then-book）API に対して直接実行できます。

## コンポーネントの概要

| コンポーネント | 役割 | 主なファイル |
|-----------|------|----------|
| **FastAPI API** | HTTP エンドポイント、認証、ジョブ管理 | `interfaces/api/main.py` |
| **DealBookingFlow** | 予約のライフサイクル全体をオーケストレーションする、イベント駆動の CrewAI フロー | `flows/deal_booking_flow.py` |
| **Portfolio Manager Agent** | 目標に基づいてチャネル間で予算を配分する | `crews/portfolio_crew.py` |
| **Channel Specialist Agents** | チャネルごとにインベントリを調査し、推奨案を作成する | `crews/channel_crews.py` |
| **UnifiedClient** | MCP と A2A でのセラーとの通信を切り替えるクライアント | `clients/unified_client.py` |
| **IABMCPClient** | Streamable HTTP トランスポートを使う MCP SDK クライアント | `clients/mcp_client.py` |
| **A2AClient** | 対話型のエージェント間リクエストのための JSON-RPC 2.0 クライアント | `clients/a2a_client.py` |
| **OpenDirectClient** | IAB OpenDirect 2.1 のセラー API 向けの非同期 HTTP クライアント | `clients/opendirect_client.py` |
| **NegotiationClient** | セラーエージェントとの複数ターンの価格交渉 | `negotiation/client.py` |
| **BookingState** | フローのライフサイクル全体を追跡する Pydantic の状態モデル | `models/flow_state.py` |
| **Settings** | pydantic-settings による環境変数ベースの設定 | `config/settings.py` |

## セラーとの通信プロトコル

バイヤーは、`UnifiedClient` が管理する 3 つのプロトコルでセラーエージェントと通信します。

```
CrewAI Tools --> UnifiedClient --> IABMCPClient --> Seller MCP Server (/mcp/sse) --> Seller Tools
CrewAI Tools --> UnifiedClient --> A2AClient   --> Seller A2A Server (/a2a/*/jsonrpc) --> NL Processing --> Seller Tools
Human        --> REST API      --> Buyer Agent  --> (MCP or A2A) --> Seller Agent
```

| プロトコル | トランスポート | ユースケース |
|----------|-----------|----------|
| **MCP** | Streamable HTTP（SSE） | 自動化されたワークフロー — 構造化されたツール呼び出し、決定的 |
| **A2A** | JSON-RPC 2.0 | 発見と交渉 — 自然言語、複数ターン |
| **REST** | 標準的な HTTP | オペレーター向けダッシュボードとレガシーな連携 |

デフォルトは MCP です。`UnifiedClient` は、リクエストごとにプロトコルを切り替えることも、`connect_both()` で両方のプロトコルを使うモードで動作することもできます。

詳細は [Protocol Overview](https://iabtechlab.github.io/buyer-agent/api/protocols/) を参照してください。

## エコシステム全体

```mermaid
graph LR
    CM["Campaign Manager"]
    Buyer["Ad Buyer Agent<br/>(port 8001)"]
    Seller["Ad Seller Agent<br/>(port 8000)"]
    Pub["Publisher Inventory"]

    CM -->|"brief + approve"| Buyer
    Buyer -->|"MCP / A2A / OpenDirect"| Seller
    Seller -->|"catalog + booking"| Pub
    Seller -->|"results + confirmations"| Buyer
    Buyer -->|"status + booked lines"| CM
```

バイヤーエージェントは、自動化されたメディアバイヤーとして機能します。ユーザーやキャンペーンマネージャーからキャンペーンの要件を受け取り、AI エージェントを使って計画と調査を行い、対象となるバイヤーティアについては価格を交渉し、1 つ以上のセラーエージェントに対してディールを実行します。通信には MCP（主）、A2A（対話型）、OpenDirect 2.1 REST（レガシー）を使います。

あわせて参照：[Seller Agent のアーキテクチャ](/docs/ja/seller-agent-architecture)

## 関連ドキュメント

- [Booking Flow](https://iabtechlab.github.io/buyer-agent/architecture/booking-flow/) — キャンペーン単位の DealBookingFlow の詳細なシーケンス図
- [Order State Machine](https://iabtechlab.github.io/buyer-agent/state-machines/order-lifecycle/) — ディールとキャンペーンのライフサイクルの強制
- [Event Bus](https://iabtechlab.github.io/buyer-agent/event-bus/overview/) — すべてのフローにわたる構造化された可観測性
- [Models](https://iabtechlab.github.io/buyer-agent/architecture/models/) — データモデルのリファレンス
- [Seller Agent Integration](https://iabtechlab.github.io/buyer-agent/integration/seller-agent/)
