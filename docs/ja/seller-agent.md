---
title: "Ad Seller Agent"
sidebarTitle: "Seller Agent"
description: "AAMP のリファレンス実装のセラーエージェント。インベントリの発見からディールの実行、SSP への配信までを自動化する、OpenDirect 2.1 準拠の広告販売システム。"
---

# このドキュメントについて

| 項目 | 内容 |
|------|------|
| 翻訳 | Advertisers and Publishers Transparency Initiative (APTI) |
| 原著者 | IAB Technology Laboratory (IAB Tech Lab) |
| 原文 | [Seller Agent docs/index.md](https://github.com/IABTechLab/seller-agent/blob/9c3eee0/docs/index.md) |
| ライセンス | [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0) |

※この翻訳は、IAB Tech Lab による公式なものではありません。翻訳の正確性については翻訳者が責任を負います。本ページは原文を日本語に翻訳したもので、図とコードは原文のままです。これは仕様書ではなくリファレンス実装のドキュメントです。本サイトに掲載していないページへのリンクは、[Seller Agent の公開ドキュメント](https://iabtechlab.github.io/seller-agent/)（英語）を指します。

***

Ad Seller Agent は、**IAB OpenDirect 2.1 に準拠した**プログラマティック広告の販売システムです。AI エージェントによる広告販売の自動化を可能にし、インベントリの発見からディールの実行、SSP への配信、ディール成立後の管理まで、ライフサイクル全体をサポートします。

**Claude、ChatGPT、その他 MCP に対応した AI アシスタントから、すべてを管理できます。** セラーエージェントは、対話による設定と日々の運用のために 46 の MCP ツールを公開しています。対話型のセットアップウィザードが、パブリッシャーを設定作業に一歩ずつ案内します。

IAB Tech Lab のエージェントエコシステムの一部です。あわせて [Buyer Agent](/docs/ja/buyer-agent) も参照してください。

## アクセス方法

| プロトコル | エンドポイント | 適した用途 |
|----------|----------|----------|
| **[MCP](https://iabtechlab.github.io/seller-agent/api/mcp/)** | `/mcp/`（Streamable HTTP）、`/mcp-sse/sse`（レガシー） | 主要なインターフェース — Claude、ChatGPT、Codex、Cursor、バイヤーエージェント向けの 46 のツール |
| **[A2A](https://iabtechlab.github.io/seller-agent/api/a2a/)** | *（予定 — まだ提供されていない）* | 対話型のエージェント間のやり取り — 自然言語、複数ターン |
| **[REST API](https://iabtechlab.github.io/seller-agent/api/overview/)** | `/api/v1/*` | プログラムからのアクセス — 25 のグループにわたる 87 のエンドポイント |

## 主な機能

- Claude、ChatGPT、Codex、Cursor、Windsurf 向けの **46 の MCP ツール** — 対話型のセットアップウィザードと運用全般
- 広告販売のワークフロー全体をカバーする、25 のカテゴリにわたる **87 の REST エンドポイント**
- **差し替え可能なアドサーバー**への対応 — Google Ad Manager と FreeWheel（Streaming Hub + Buyer Cloud）
- **複数 SSP への配信** — PubMatic（MCP）、Index Exchange（REST）、Magnite（REST）とルーティングルール
- **IAB Deals API v1.0** — バイヤーの DSP への標準化されたディールのプッシュ
- **キュレーターのサポート** — Agent Range を事前登録済み。schain を伴う手数料ベースのキュレーション
- レートカード API と、バイヤーのコンテキストを考慮した割引を備えた**ティア制の価格エンジン**
- 設定可能な戦略による**複数ラウンドの自動交渉**
- 12 の状態と 20 の遷移を持つ**オーダーの状態機械**
- **ディールのライフサイクル** — ディールの作成、移行、廃止と、ディールの変遷にわたる系譜の追跡
- 増分の変更検出と種別の上書きに対応した**定期的なインベントリ同期**
- 設定可能なガード条件を備えた、**人間による承認ゲート（Human-in-the-loop）**
- **サプライチェーンの透明性** — sellers.json の解析と、ディールのレスポンスにおける OpenRTB の schain
- システムの活動を完全に可観測にする**イベントバス**（22 種類のイベント）
- IAB AAMP レジストリによる**エージェント間の発見**と信頼性の管理

## はじめに

### 推奨：対話型のセットアップウィザード

1. **開発者**がサーバーをデプロイし、アドサーバーと SSP を接続します → [Developer Setup](https://iabtechlab.github.io/seller-agent/guides/developer-setup/)
2. **パブリッシャーの運用担当者**が、Claude（デスクトップ／Web）、ChatGPT、または Codex にセラーエージェントを追加します。ウィザードがビジネス面の設定を案内します → [Setup Guide](https://iabtechlab.github.io/seller-agent/guides/claude-desktop-setup/)

### 手動でのセットアップ

- [Quickstart](https://iabtechlab.github.io/seller-agent/getting-started/quickstart/) — インストール、実行、最初の API 呼び出し
- [Publisher Setup Guide](https://iabtechlab.github.io/seller-agent/guides/publisher-setup/) — 手動での設定手順

## ドキュメントの構成

### AI アシスタントのセットアップ

- [Claude (Desktop & Web)](https://iabtechlab.github.io/seller-agent/guides/claude-desktop-setup/) — 対話型ウィザードによるパブリッシャーのセットアップ
- [ChatGPT / Codex Setup](https://iabtechlab.github.io/seller-agent/guides/chatgpt-setup/) — OpenAI の設定
- [Developer Setup](https://iabtechlab.github.io/seller-agent/guides/developer-setup/) — インフラと認証情報のセットアップ

### API リファレンス

- [API Overview](https://iabtechlab.github.io/seller-agent/api/overview/) — タグごとにまとめた 87 のエンドポイントすべて
- [MCP Protocol](https://iabtechlab.github.io/seller-agent/api/mcp/) — Claude、ChatGPT、バイヤーエージェント向けの 46 の MCP ツール
- [A2A Protocol](https://iabtechlab.github.io/seller-agent/api/a2a/) — 対話型のエージェント間インターフェース
- [Agent Discovery](https://iabtechlab.github.io/seller-agent/api/agent-discovery/) — `/.well-known/agent.json` と信頼レジストリ
- [Authentication](https://iabtechlab.github.io/seller-agent/api/authentication/) — API キー、アクセスティア、エージェントの信頼性
- [Quotes](https://iabtechlab.github.io/seller-agent/api/quotes/) — 拘束力のない価格見積もり
- [Orders](https://iabtechlab.github.io/seller-agent/api/orders/) — オーダーの作成と状態機械の遷移
- [Change Requests](https://iabtechlab.github.io/seller-agent/api/change-requests/) — ディール成立後の変更

### パブリッシャーガイド

- [Publisher Setup](https://iabtechlab.github.io/seller-agent/guides/publisher-setup/) — セットアップのチェックリスト（またはウィザードを使用）
- [Deployment](https://iabtechlab.github.io/seller-agent/guides/deployment/) — Docker、CloudFormation、Terraform、AgentCore
- [AgentCore Deployment](https://iabtechlab.github.io/seller-agent/guides/agentcore-deployment/) — Bedrock AgentCore のマネージドランタイム
- [Configuration](https://iabtechlab.github.io/seller-agent/guides/configuration/) — すべての環境変数
- [Inventory Sync](https://iabtechlab.github.io/seller-agent/guides/inventory-sync/) — GAM、FreeWheel、定期同期、上書き
- [Media Kit](https://iabtechlab.github.io/seller-agent/guides/media-kit/) — パッケージ、ティア、注目アイテム
- [Pricing & Access Tiers](https://iabtechlab.github.io/seller-agent/guides/pricing-rules/) — レートカード、割引、イールド最適化
- [Approval & HITL](https://iabtechlab.github.io/seller-agent/guides/approval-rules/) — 承認ゲートとガード条件
- [Buyer & Agent Management](https://iabtechlab.github.io/seller-agent/guides/agent-management/) — API キー、信頼性、登録

### アーキテクチャ

- [システムの概要](/docs/ja/seller-agent-architecture) — コンポーネントとそのつながり
- [AgentCore Architecture](https://iabtechlab.github.io/seller-agent/architecture/agentcore/) — Bedrock AgentCore のデプロイ構成とデータフロー
- [Data Flow](https://iabtechlab.github.io/seller-agent/architecture/data-flow/) — 主なワークフローのシーケンス図
- [Storage](https://iabtechlab.github.io/seller-agent/architecture/storage/) — バックエンドのインターフェースとキーの規約

### 状態機械

- [Order Lifecycle](https://iabtechlab.github.io/seller-agent/state-machines/order-lifecycle/) — 12 の状態と 20 の遷移
- [Change Request Flow](https://iabtechlab.github.io/seller-agent/state-machines/change-request-flow/) — 検証と承認のパイプライン

### イベントバス

- [Event Bus Overview](https://iabtechlab.github.io/seller-agent/event-bus/overview/) — 22 種類すべてのイベントと使い方
