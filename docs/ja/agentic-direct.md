---
title: "Agentic Direct（A2A AgenticDirect）"
sidebarTitle: "Agentic Direct"
description: "AAMP の中核となるオーケストレーション層。OpenDirect v2.1 向けに、MCP と統合した A2A（Agent-to-Agent）プロトコルをスキーマ駆動で実装したもの。"
---

# このドキュメントについて

| 項目 | 内容 |
|------|------|
| 翻訳 | Advertisers and Publishers Transparency Initiative (APTI) |
| 原著者 | IAB Technology Laboratory (IAB Tech Lab) |
| 原文 | [Agentic Direct README](https://github.com/IABTechLab/agentic-direct/blob/915bda9/README.md) |
| ライセンス | [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0) |

※この翻訳は、IAB Tech Lab による公式なものではありません。翻訳の正確性については翻訳者が責任を負います。本ページは原文を日本語に翻訳したもので、コード例は原文のままです。これは仕様書ではなくリファレンス実装のドキュメントであり、コマンドやパスは [agentic-direct](https://github.com/IABTechLab/agentic-direct) リポジトリを指します。

***

OpenDirect v2.1 向けに、MCP（Model Context Protocol）と統合した A2A（Agent-to-Agent）プロトコルを、スキーマ駆動ですっきりと実装したものです。

## アーキテクチャ

```
┌─────────────────────────────────────────────────────────────────┐
│                      opendirect.json                             │
│                   (OpenAPI 3.0 Schema)                           │
└──────────────────────┬──────────────────────────────────────────┘
                       │
                       │ Parsed by SchemaParser
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│                      MCP Server Layer                            │
│  • Auto-generates tools from schema                             │
│  • Handles tool execution                                       │
│  • Returns mock responses                                       │
└──────────────────────┬──────────────────────────────────────────┘
                       │
                       │ Provides tool handlers
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│                      A2A Agent Layer                             │
│  • Agent Card Generator (v0.3.0)                                │
│  • JSON-RPC 2.0 Router                                          │
│  • Agent Executor (OpenAI-powered)                              │
│  • Task Management                                              │
└──────────────────────┬──────────────────────────────────────────┘
                       │
                       │ HTTP/JSON-RPC
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│                    JavaScript Client                             │
│  • @a2a-js/sdk integration                                      │
│  • Agent discovery                                              │
│  • Message sending                                              │
│  • Task polling                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## 機能

### サーバー（TypeScript）

- **スキーマ駆動**：OpenAPI 仕様から MCP ツールを自動生成します
- **A2A v0.3.0 準拠**：スキル、OAuth2、インターフェースを備えた完全なエージェントカード
- **AI による実行**：ツールの選択に OpenAI GPT-4o-mini を使用します
- **2 種類のエージェント**：役割ごとのスキルを持つ、バイヤーとセラーの別々のエージェント
- **JSON-RPC 2.0**：エージェント間通信のための標準プロトコル
- **動的な URL**：リクエストヘッダーから URL を自動検出します（Cloud Run 対応）
- **タスク管理**：タスクのライフサイクル全体（pending → working → completed/failed）

### クライアント（JavaScript）

- **@a2a-js/sdk**：公式 A2A SDK との統合
- **エージェントの検出**：エージェントカードを自動で取得します
- **リアルタイム更新**：タスクのポーリングによるレスポンスの更新
- **クイックアクション**：あらかじめ用意したメッセージテンプレート
- **すっきりした UI**：モダンでレスポンシブなインターフェース

## プロジェクト構成

```
a2a-agenticdirect/
├── server/                    # TypeScript server
│   ├── src/
│   │   ├── types/
│   │   │   └── index.ts      # Type definitions
│   │   ├── mcp/
│   │   │   ├── schema-parser.ts   # OpenAPI → MCP tools
│   │   │   └── mcp-server.ts      # MCP protocol handler
│   │   ├── a2a/
│   │   │   ├── agent-card.ts      # Agent card generator
│   │   │   ├── executor.ts        # AI-powered execution
│   │   │   └── router.ts          # Express routes
│   │   └── server.ts         # Main entry point
│   ├── package.json
│   └── tsconfig.json
├── client/                    # JavaScript client
│   ├── src/
│   │   └── app.js            # A2A SDK ClientFactory implementation
│   ├── dist/
│   │   └── bundle.js         # Bundled client (generated)
│   ├── index.html
│   ├── style.css
│   └── package.json
├── opendirect.json           # OpenAPI schema
└── README.md
```

## セットアップ

### 前提条件

- Node.js 20 以上
- OpenAI API キー

### サーバーのセットアップ

1. server ディレクトリに移動します:
```bash
cd server
```

2. 依存関係をインストールします:
```bash
npm install
```

3. `.env` ファイルを作成します:
```bash
cp .env.example .env
```

4. `.env` に OpenAI API キーを追加します:
```env
OPENAI_API_KEY=sk-...
OPENAI_MODEL=gpt-4o-mini
PORT=3000
```

5. ビルドして起動します:
```bash
# Development (with auto-reload)
npm run dev

# Production
npm run build
npm start
```

サーバーは http://localhost:3000 で起動します。

### クライアントのセットアップ

1. client ディレクトリに移動します:
```bash
cd client
```

2. 依存関係をインストールします:
```bash
npm install
```

3. ビルドして実行します:
```bash
# Development mode (with hot reload and bundling)
npm run dev

# Or build once and serve
npm run build
npm run serve
```

クライアントは http://localhost:8080 で利用できます。

**注:** クライアントは esbuild を使って `@a2a-js/sdk` を `dist/bundle.js` にバンドルします。クライアントにアクセスする前に、必ず `npm run dev` または `npm run build` を実行してください。

## 使い方

### Web クライアントを使う

1. ブラウザで http://localhost:8080 を開きます
2. 次の項目を設定します:
   - Server URL: `http://localhost:3000`
   - Agent Role: `buyer` または `seller`
3. **Connect to Agent** をクリックします
4. クイックアクションまたは任意のテキストでメッセージを送信します

**バイヤーエージェント向けのメッセージ例:**
- "Create an account for Nike"（Nike のアカウントを作成）
- "Create an order for Adidas campaign"（Adidas キャンペーンのオーダーを作成）
- "Submit creative for Nike banner ad"（Nike のバナー広告のクリエイティブを入稿）
- "List available products"（利用可能なプロダクトを一覧表示）

**セラーエージェント向けのメッセージ例:**
- "List available products"（利用可能なプロダクトを一覧表示）
- "Process order for account ABC"（アカウント ABC のオーダーを処理）
- "Approve creative submission"（入稿されたクリエイティブを承認）

### curl を使う（JSON-RPC）

#### エージェントカードの取得
```bash
curl http://localhost:3000/a2a/buyer/.well-known/agent-card.json
```

#### メッセージの送信
```bash
curl -X POST http://localhost:3000/a2a/buyer/jsonrpc \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc": "2.0",
    "method": "sendMessage",
    "params": {
      "message": {
        "role": "user",
        "parts": [{"kind": "text", "text": "Create an account for Nike"}],
        "kind": "message"
      }
    },
    "id": 1
  }'
```

レスポンス:
```json
{
  "jsonrpc": "2.0",
  "result": {
    "id": "task-uuid",
    "status": {
      "state": "working",
      "timestamp": "2025-01-02T..."
    }
  },
  "id": 1
}
```

#### タスクのステータスの取得
```bash
curl -X POST http://localhost:3000/a2a/buyer/jsonrpc \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc": "2.0",
    "method": "getTask",
    "params": {
      "taskId": "task-uuid"
    },
    "id": 2
  }'
```

## API リファレンス

### エンドポイント

#### `GET /`
サーバー情報と利用可能なエージェント

#### `GET /health`
ヘルスチェック用のエンドポイント

#### `GET /a2a/{role}/.well-known/agent-card.json`
エージェントカードの検出（A2A v0.3.0）

#### `POST /a2a/{role}/jsonrpc`
エージェント間通信のための JSON-RPC 2.0 エンドポイント

**メソッド:**
- `sendMessage` - エージェントにメッセージを送信する
- `getTask` - タスクのステータスを取得する
- `cancelTask` - タスクをキャンセルする

### エージェントカードのスキーマ

```json
{
  "name": "opendirect-buyer-agent",
  "protocolVersion": "0.3.0",
  "version": "1.0.0",
  "url": "http://localhost:3000/a2a/buyer",
  "description": "...",
  "skills": [
    {
      "id": "order-creation",
      "name": "Order Creation",
      "description": "Create and manage advertising orders",
      "tags": ["advertising", "order"],
      "examples": [
        "Create an account for Nike",
        "Create an order for Adidas campaign"
      ],
      "inputModes": ["application/json"],
      "outputModes": ["application/json"]
    }
  ],
  "capabilities": {
    "pushNotifications": false,
    "streaming": true,
    "mcpIntegration": true
  },
  "securitySchemes": {
    "oauth2": {
      "type": "oauth2",
      "flows": {
        "clientCredentials": {...},
        "authorizationCode": {...}
      }
    }
  },
  "additionalInterfaces": [
    {
      "protocol": "jsonrpc",
      "version": "2.0",
      "transport": "http",
      "url": "http://localhost:3000/a2a/buyer/jsonrpc"
    },
    {
      "protocol": "mcp",
      "version": "2024-11-05",
      "transport": "sse",
      "tools": ["create_account", "create_order", ...]
    }
  ]
}
```

## 仕組み

### 1. スキーマの解析
`SchemaParser` は `opendirect.json`（OpenAPI 3.0 仕様）を読み込み、次のものを抽出します。
- **オペレーション** → MCP ツール名（例：`create_account`）
- **パラメーター** → 入力スキーマ
- **リクエストボディ** → 追加のパラメーター

### 2. MCP ツールの生成
`MCPServer` は、各オペレーションについてツールハンドラーを作成します。
- 入力をスキーマに照らして検証します
- ツールを実行します（現時点ではモックデータを返します）
- 構造化されたレスポンスを返します

### 3. A2A エージェント層
`AgentCardGenerator` は、次の内容を含む準拠したエージェントカードを作成します。
- 動的な URL の検出（X-Forwarded-* ヘッダー）
- 例を伴う、役割ごとのスキル
- OAuth2 のセキュリティスキーム
- MCP 統合のメタデータ

### 4. AI による実行
`AgentExecutor` は OpenAI を使って次のことを行います。
- ユーザーのメッセージを分析する
- 適切なツールを選択する
- パラメーターを抽出する
- 実行して応答する

### 5. タスク管理
`A2ARouter` は次のことを扱います。
- メッセージの受信
- タスクの作成と追跡
- 非同期の実行
- ステータスのポーリング

## 環境変数

| 変数 | 必須 | デフォルト | 説明 |
|----------|----------|---------|-------------|
| `OPENAI_API_KEY` | はい | - | OpenAI API キー |
| `OPENAI_MODEL` | いいえ | `gpt-4o-mini` | OpenAI のモデル |
| `PORT` | いいえ | `3000` | サーバーのポート |
| `NODE_ENV` | いいえ | `development` | 環境 |
| `PROTOCOL` | いいえ | 自動検出 | プロトコル（http/https）を上書きする |
| `HOST` | いいえ | 自動検出 | ホストを上書きする |

## 開発

### サーバーのビルド
```bash
cd server
npm run build
```

### ウォッチモード
```bash
cd server
npm run dev
```

### 新しいツールの追加
ツールは `opendirect.json` から自動生成されます。新しいツールを追加するには、次のようにします。

1. `opendirect.json` に新しいオペレーションを追加します
2. サーバーを再起動すると、ツールが自動的に更新されます

### ツールハンドラーのカスタマイズ
`server/src/mcp/mcp-server.ts` を編集します。

```typescript
private createToolHandler(tool: MCPTool): MCPToolHandler {
  return async (params: any) => {
    // Add custom logic here
    if (tool.name === 'create_account') {
      // Call actual API
      return await yourAPI.createAccount(params);
    }

    // Default mock response
    return this.generateMockResponse(tool.name, params);
  };
}
```

## テスト

### エージェントカードのテスト
```bash
curl http://localhost:3000/a2a/buyer/.well-known/agent-card.json | jq
```

### メッセージフローのテスト
```bash
# 1. Send message
TASK_ID=$(curl -X POST http://localhost:3000/a2a/buyer/jsonrpc \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc": "2.0",
    "method": "sendMessage",
    "params": {
      "message": {
        "role": "user",
        "parts": [{"kind": "text", "text": "Create an account for Nike"}],
        "kind": "message"
      }
    },
    "id": 1
  }' | jq -r '.result.id')

# 2. Check task status
curl -X POST http://localhost:3000/a2a/buyer/jsonrpc \
  -H "Content-Type: application/json" \
  -d "{
    \"jsonrpc\": \"2.0\",
    \"method\": \"getTask\",
    \"params\": {
      \"taskId\": \"$TASK_ID\"
    },
    \"id\": 2
  }" | jq
```

## トラブルシューティング

### "No response from AI"
- OpenAI API キーが有効か確認してください
- API のクォータを超えていないか確認してください
- ネットワーク接続を確認してください

### "Tool not found"
- サーバーを再起動して、スキーマからツールを再読み込みしてください
- `opendirect.json` にそのオペレーションが含まれているか確認してください

### タスクが "working" のまま進まない
- サーバーログにエラーがないか確認してください
- OpenAI API が応答しているか確認してください
- レート制限がかかっていないか確認してください

### 本番環境でエージェントカードに localhost と表示される
- リバースプロキシが `X-Forwarded-Proto` と `X-Forwarded-Host` を設定していることを確認してください
- または、環境変数 `PROTOCOL` と `HOST` を設定してください

## クレジット

- [A2A Protocol v0.3.0](https://a2a.dev) で構築
- [@a2a-js/sdk](https://www.npmjs.com/package/@a2a-js/sdk) を使用
- [MCP（Model Context Protocol）](https://modelcontextprotocol.io) を実装
- [OpenDirect v2.1](https://iabtechlab.com/opendirect) に基づく
