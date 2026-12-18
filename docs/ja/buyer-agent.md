---
title: "Ad Buyer Agent"
sidebarTitle: "Buyer Agent"
description: "AAMP のリファレンス実装のバイヤーエージェント。キャンペーンブリーフを受け取り、予算を配分し、セラーのインベントリを調査し、MCP・A2A・OpenDirect 2.1 で交渉とディールの予約を行います。"
---

# このドキュメントについて

| 項目 | 内容 |
|------|------|
| 翻訳 | Advertisers and Publishers Transparency Initiative (APTI) |
| 原著者 | IAB Technology Laboratory (IAB Tech Lab) |
| 原文 | [Buyer Agent docs/index.md](https://github.com/IABTechLab/buyer-agent/blob/2067b3c/docs/index.md) |
| ライセンス | [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0) |

※この翻訳は、IAB Tech Lab による公式なものではありません。翻訳の正確性については翻訳者が責任を負います。本ページは原文を日本語に翻訳したもので、図とコードは原文のままです。これは仕様書ではなくリファレンス実装のドキュメントです。本サイトに掲載していないページへのリンクは、[Buyer Agent の公開ドキュメント](https://iabtechlab.github.io/buyer-agent/)（英語）を指します。

***

Ad Buyer Agent は、[CrewAI](https://crewai.com/) と [IAB OpenDirect 2.1](https://iabtechlab.com/standards/opendirect/) プロトコルの上に構築された、自動化された広告購入システムです。キャンペーンブリーフを受け取り、チャネル間で予算を配分し、セラーのインベントリを調査し、推奨案を作成し、ディールを予約します。これらすべてを 1 つの API で行います。

購入したい内容を記述したキャンペーンブリーフをバイヤーに渡すと、残りはエージェントが行います。セラーを見つけ、そのインベントリを閲覧し、アクセスティアが許す範囲で価格を交渉し、ディールを予約します。費用を確定する前には、あなたの承認を待ちます。結果として、完全な監査証跡を伴う確定済みのオーダーラインが、配信できる状態で得られます。

IAB Tech Lab のエージェントエコシステムの一部です。あわせて [Seller Agent](/docs/ja/seller-agent) も参照してください。

<Note>
**アルファリリース**: バイヤーエージェントは活発に開発中です。中核となるディールフロー（ブリーフ、調査、交渉、予約）は、エンドツーエンドで動作します。
</Note>

## 主な機能

**発見と調査**

- [AAMP](https://iabtechlab.com/standards/aamp-agentic-advertising-management-protocols/) レジストリを介した複数セラーの発見。信頼性の検証と機能による絞り込みに対応
- チャネル専門のエージェントが、MCP と A2A プロトコルでセラーのカタログを調査
- 概要から、プロダクトの詳細と価格まで、段階的なメディアキットの閲覧

**交渉と価格**

- 4 つのアクセスティア（public、seat、agency、advertiser）と段階的な料金割引による、ティア制のアイデンティティ戦略
- 差し替え可能な戦略インターフェースによる複数ターンの交渉。現在はしきい値戦略で、適応型と競争型の戦略を予定
- 費用を確定する前の、人間による承認ゲート（Human-in-the-loop）

**実行と予約**

- 目標、予算、日程、オーディエンス、KPI を含む構造化されたキャンペーンブリーフ
- ポートフォリオマネージャーのエージェントが、4 つのチャネル（ブランディング、CTV、モバイル、パフォーマンス）に予算を配分
- IAB Deals API v1.0 による見積もり後予約（quote-then-book）のディールフローと、DealStore への永続化
- DMA 単位のターゲティング、CPP/CPM の価格、時間帯の選択に対応した、リニア TV のスキャッター購入

**可観測性とライフサイクル**

- 12 のディール状態、ガード条件、監査証跡を備えた、正式なオーダーの状態機械
- 38 種類のイベント、フェイルオープンの発行、サブスクライバーへの配信、SQLite への永続化を備えたイベントバス
- ディール成立後の変更に対する、重大度に基づく変更リクエストの管理

## アクセス方法

バイヤーエージェントは、3 つのプロトコルでセラーエージェントと通信します。

| プロトコル | ユースケース | 速度 |
|----------|----------|-------|
| **[MCP](https://iabtechlab.github.io/buyer-agent/api/mcp-client/)** | 自動化されたツール呼び出し — 構造化され、決定的 | 速い |
| **[A2A](https://iabtechlab.github.io/buyer-agent/api/a2a-client/)** | 対話による発見と交渉 | 中程度 |
| **[REST](https://iabtechlab.github.io/buyer-agent/api/overview/)** | オペレーター向けダッシュボード、レガシーな連携 | 速い |

CrewAI のツールは、デフォルトで MCP を使用します。A2A は、発見と複雑な交渉に使われます。
詳しい比較は [Protocol Overview](https://iabtechlab.github.io/buyer-agent/api/protocols/) を参照してください。

## API エンドポイント

バイヤーエージェントは、7 つのカテゴリにわたる 18 のエンドポイントを公開しています。

| カテゴリ | エンドポイント |
|----------|-----------|
| **Health** | `GET /health` |
| **Authentication** | `POST /auth/api-keys/operator`, `GET /auth/api-keys`, `GET /auth/api-keys/{key_id}`, `DELETE /auth/api-keys/{key_id}` |
| **Bookings** | `POST /bookings`, `GET /bookings/{job_id}`, `POST /bookings/{job_id}/approve`, `POST /bookings/{job_id}/approve-all`, `GET /bookings` |
| **Products** | `POST /products/search` |
| **Events** | `GET /events`, `GET /events/{event_id}` |
| **Buyer Orders** | `GET /api/v1/buyer/orders`, `GET /api/v1/buyer/orders/{order_id}/audit` |
| **Reporting** | `GET /reports/{job_id}`, `GET /meta/campaigns`, `GET /meta/report` |

詳細は [API Overview](https://iabtechlab.github.io/buyer-agent/api/overview/) を、正確な一覧は [自動生成されたエンドポイント一覧](https://iabtechlab.github.io/buyer-agent/reference/endpoints/) を参照してください。

## ドキュメント

### はじめに

- [Quickstart](https://iabtechlab.github.io/buyer-agent/getting-started/quickstart/) — インストール、設定、実行、セラーエージェントへの接続

### アーキテクチャとリファレンス

- [アーキテクチャの概要](/docs/ja/buyer-agent-architecture) — FastAPI、CrewAI、プロトコルクライアントの各レイヤー
- [Agent Hierarchy](https://iabtechlab.github.io/buyer-agent/architecture/agent-hierarchy/) — ポートフォリオマネージャー、チャネルスペシャリスト、ツールエージェント
- [AgentCore Architecture](https://iabtechlab.github.io/buyer-agent/architecture/agentcore/) — Bedrock AgentCore へのデプロイ構成
- [Tools Reference](https://iabtechlab.github.io/buyer-agent/architecture/tools/) — エージェントが使えるすべての CrewAI ツール
- [Configuration](https://iabtechlab.github.io/buyer-agent/guides/configuration/) — 環境変数、セラーへの接続、機能フラグ
- [API Reference](https://iabtechlab.github.io/buyer-agent/api/overview/) — すべてのエンドポイント、モデル、curl の例
- [Protocol Overview](https://iabtechlab.github.io/buyer-agent/api/protocols/) — MCP、A2A、REST の比較
- [Order State Machine](https://iabtechlab.github.io/buyer-agent/state-machines/order-lifecycle/) — ガード条件と監査証跡を備えた 12 のディール状態
- [Event Bus](https://iabtechlab.github.io/buyer-agent/event-bus/overview/) — フェイルオープンの発行と永続化を備えた 38 種類のイベント

### ガイド

- [Buyer Guide Overview](https://iabtechlab.github.io/buyer-agent/guides/overview/) — バイヤーのワークフロー全体の案内とトピックの一覧
- [AgentCore Deployment](https://iabtechlab.github.io/buyer-agent/guides/agentcore-deployment/) — Bedrock AgentCore のマネージドランタイム
- [Deal Booking](https://iabtechlab.github.io/buyer-agent/guides/deal-booking/) — 見積もりから予約までのエンドツーエンドのワークフロー
- [Negotiation](https://iabtechlab.github.io/buyer-agent/guides/negotiation/) — 複数ターンの交渉戦略とディールフロー
- [Identity & Access Tiers](https://iabtechlab.github.io/buyer-agent/guides/identity/) — ティア制の価格とバイヤーのアイデンティティ解決
- [Media Kit Browsing](https://iabtechlab.github.io/buyer-agent/guides/media-kit/) — セラーのインベントリの段階的な開示
- [Multi-Seller Discovery](https://iabtechlab.github.io/buyer-agent/guides/multi-seller/) — AAMP レジストリと信頼性の検証
- [Linear TV Buying](https://iabtechlab.github.io/buyer-agent/guides/linear-tv/) — スキャッター、アップフロント、DMA ターゲティング、CPP/CPM の価格

### 連携

- [MCP Client](https://iabtechlab.github.io/buyer-agent/api/mcp-client/) — セラーエージェントへの構造化されたツール呼び出し
- [A2A Client](https://iabtechlab.github.io/buyer-agent/api/a2a-client/) — 対話による発見と交渉
- [Seller Agent Integration](https://iabtechlab.github.io/buyer-agent/integration/seller-agent/) — セラーエージェントと OpenDirect プロトコルへの接続
