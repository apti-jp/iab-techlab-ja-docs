---
title: "Registry Agent（サンプル）"
sidebarTitle: "Registry Agent"
description: "IAB Tech Lab の Agent Registry の MCP サーバーを通じて、登録エントリの閲覧・検索・説明を行う ADK TypeScript エージェントのサンプル。"
---

# このドキュメントについて

| 項目 | 内容 |
|------|------|
| 翻訳 | Advertisers and Publishers Transparency Initiative (APTI) |
| 原著者 | IAB Technology Laboratory (IAB Tech Lab) |
| 原文 | [README.md](https://github.com/IABTechLab/registry-agent-example/blob/1ff8dda/README.md)、[instruction.md](https://github.com/IABTechLab/registry-agent-example/blob/1ff8dda/instruction.md) |
| ライセンス | 原文リポジトリにライセンスの記載なし |

※この翻訳は、IAB Tech Lab による公式なものではありません。翻訳の正確性については翻訳者が責任を負います。本ページは原文を日本語に翻訳したもので、コード例は原文のままです。これは仕様書ではなくサンプルコードのドキュメントであり、コマンドやパスは [registry-agent-example](https://github.com/IABTechLab/registry-agent-example) リポジトリを指します。

***

**Tech Lab の Agent Registry の MCP サーバー**とやり取りする、[Agent Development Kit（ADK）](https://google.github.io/adk-docs/) の TypeScript エージェントです。レジストリのエントリの閲覧や検索、登録されたエージェントや MCP サーバーの詳細の取得を支援します。

## 前提条件

- **Node.js** 24.13.0 以降
- **npm** 11.8.0 以降

## セットアップ

### 1. 依存関係のインストール

`registry-agent` ディレクトリで次を実行します。

```bash
npm install
```

### 2. 環境変数の設定

サンプルの env ファイルをコピーし、自分の値に書き換えます。

```bash
cp .env.example .env
```

`.env` を編集し、次の値を設定します。

| 変数 | 説明 |
|----------|-------------|
| `GEMINI_API_KEY` | [Gemini API キー](https://aistudio.google.com/apikey)（ADK エージェントに必須）。 |
| `REGISTRY_MCP_URL` | Tech Lab の Agent Registry の MCP サーバーの URL。 |
| `REGISTRY_MCP_TOKEN` | レジストリの MCP 認証用のベアラートークン。 |

例:

```bash
GEMINI_API_KEY="your-gemini-api-key"
REGISTRY_MCP_URL="https://your-registry-mcp-server.example.com"
REGISTRY_MCP_TOKEN="your-token-here"
```

## エージェントの実行

**コマンドラインインターフェース:**

```bash
npx adk run agent.ts
```

**Web インターフェース**（開発用。本番環境では使用しないでください）:

```bash
npx adk web
```

その後 [http://localhost:8000](http://localhost:8000) を開き、エージェントを選んでチャットします。

## 参考資料

- [ADK TypeScript Get Started](https://google.github.io/adk-docs/get-started/typescript/) — プロジェクトのセットアップ、エージェントの定義、エージェントの実行
- [Models & Authentication](https://google.github.io/adk-docs/) — ADK で他の AI モデルを使う方法

## エージェントへの指示

エージェントは次の指示（`instruction.md`）で動作します。

> あなたは **Tech Lab の Agent Registry の MCP サーバー**とやり取りするエージェントです。ユーザーの次のことを支援します。
>
> - **エントリを見る** — レジストリのエントリを閲覧し、一覧表示します。
> - **エントリを探す** — 条件（名前、種類、その他の属性など）に一致するエントリをレジストリから検索します。
> - **エントリの詳細を調べる** — 特定のレジストリエントリの詳細をすべて取得し、説明します。
>
> これらのタスクには、Tech Lab の Agent Registry の MCP ツールを使ってください。ユーザーがレジストリのエントリを見たい、探したい、詳しく知りたいと求めたときは、適切な MCP ツールを呼び出し、結果をわかりやすく提示してください。
