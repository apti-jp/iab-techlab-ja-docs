---
title: "Agentic Audiences コンテキスト埋め込み交換仕様（Draft v0.1）"
sidebarTitle: "Embedding Exchange（Draft v0.1）"
description: "Agentic Audiences エコシステム（AAMP）のエージェント間でコンテキスト埋め込みを交換するための、ベンダー中立なワイヤーフォーマット。"
---

# このドキュメントについて

| 項目 | 内容 |
|------|------|
| 翻訳 | Advertisers and Publishers Transparency Initiative (APTI) |
| 原著者 | LiveRamp Holdings, Inc.（Agentic Audiences、IAB Tech Lab AAMP リポジトリ） |
| 原文 | [Agentic Audiences Contextual Embedding Exchange Specification (Draft v0.1)](https://github.com/IABTechLab/agentic-audiences/blob/106ebd6/specs/v1.0/embedding-exchange.md) |
| ライセンス | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |

※この翻訳は、IAB Tech Lab および LiveRamp による公式なものではありません。翻訳の正確性については翻訳者が責任を負います。本ドキュメントの一部は、LiveRamp Holdings, Inc. が開発した Agentic Audiences（CC BY 4.0）に基づいています。Agentic Audiences は以前 User Context Protocol（UCP）と呼ばれていました。本仕様はドラフト段階の提案であり、今後変更される可能性があります。

***

Status（ステータス）: Draft（ドラフト）  
Scope（範囲）: Agentic Audiences エコシステムのエージェント間でコンテキスト埋め込み（embedding）を交換するための、ベンダー中立なワイヤーフォーマットを定義します。  
主なトランスポート: HTTPS JSON（ストリーミングには NDJSON も可）。バイナリ形式では、同一のフィールド名で CBOR を使用してもよい（MAY）。

---

## 1. 設計目標

- 相互運用性：同じ埋め込み空間を理解するエージェントであれば、どのエージェントでもベクトルを安全に利用できること。
- 解釈可能なメタデータ：受信側が、次元数、距離指標（metric）、正規化、トークナイザー、プーリング、射影、量子化、学習ドメイン、ライセンスを判断できること。
- プライバシーと同意：同意、TTL、目的、許可される用途を明示するフィールドを持つこと。
- セキュリティ：完全性、認証、および任意のアテステーション（証明）。
- バージョニング：エンベロープとスキーマのバージョンの意味が明確であること。

---

## 2. コンテンツタイプとバージョニング

- HTTP Content-Type: `application/vnd.ucp.embedding+json; v=1`
- トップレベルの `spec_version`：本仕様のセマンティックバージョン文字列（例：`"1.0.0"`）。
- 後方互換性のある追加は、新しい任意フィールドとして行います。互換性を壊す変更ではメジャーバージョンを上げます。

---

## 3. 公開スキーマ

- [schema/embedding_format.schema.json](https://github.com/IABTechLab/agentic-audiences/blob/106ebd6/specs/v1.0/schema/embedding_format.schema.json)

---

## 4. 埋め込みオブジェクト（Embedding Object）

必須フィールド:
- `id`：文字列。メッセージ内の埋め込みごとに一意。
- `type`：`context`、`creative`、`user_intent`、`inventory`、`query` のいずれか。
- `vector`（数値の配列）または `quantized_b64`（base64）のいずれか。
- `dimension`：整数。`model.dimension` と等しいこと。
- `dtype`：`float32`、`float16`、`int8`、`uint8` のいずれか。

任意フィールド:
- `scale`：逆量子化に使用する数値。
- `compressed`：真偽値。
- `hash`：正規化後の生のベクトルバイト列のコンテンツハッシュ。
- `origin`：その埋め込みがどのように生成されたかの説明。
- `usage_hints`：距離指標、しきい値、対象エージェント。

---

## 5. モデル記述子（Model Descriptor）

必須:
- `id`、`version`、`dimension`、`metric`（`cosine` | `dot` | `l2`）、`type`（`encoder` | `llm` | `slm`）、`embedding_space_id`。

推奨:
- `tokenizer`：名前／バージョンと、正規の語彙 ID。
- `pooling`（`mean` | `max` | `cls` | `weighted`）。
- `normalization`（`none` | `l2_unit`）。
- `projection`：PCA、白色化、または学習済み射影を適用した場合の情報。
- `quantization`：量子化方式（ある場合）。
- `training_domain`：主なデータ領域を表すタグ。
- `licensing`：ライセンス ID と URL。
- `compatibility`：`compatible_spaces` とその指針。

根拠：受信側は、ベクトルをどのように比較すべきか、また異なる空間を混在させると品質が低下するかどうかを知る必要があります。

---

## 6. コンテキスト記述子（Context Descriptor）
- `url`、`page_title`、`keywords`（順序付き、重複排除済み）、`language`（BCP-47）。
- `content_hash`：埋め込みの生成に使用した処理済みテキストまたは DOM 抜粋のハッシュ。
- `placement` と `device` は任意ですが、再現性や分析に役立ちます。
- `geography` は粗い粒度のみとし、同意とポリシーを遵守しなければならない（MUST）。

---

## 7. 同意、目的、TTL
- `consent.framework` と `consent_string` は、準拠するフレームワーク（例：IAB TCF、米国州法のシグナル）を参照します。
- `permissible_uses` は、許可される下流での用途を列挙します。省略された場合、既定値は `"activation_scoring"` のみです。
- `ttl_seconds` は、埋め込みと関連メタデータの保持および再利用の期限を定義します。

受信側は、保存や学習を行う前に TTL と目的を強制しなければならない（MUST）。

---

## 8. セキュリティとアテステーション
- トランスポート：エージェント間の接続には mTLS を用いた HTTPS が推奨されます（RECOMMENDED）。
- 完全性：エンベロープに署名し、JWKS などで解決可能な `key_id` を含めます。
- アテステーション：任意で、ポリシーハッシュやエンクレーブのレポートを含めます。これにより、特にオンデバイスの SLM で実行する場合に、ベクトルがどのように生成されたかを利用側が信頼できるようになります。

---

## 9. エラー処理
- 400：スキーマまたは同意が無効。
- 409：`embedding_space_id` または `dimension` に互換性がない。
- 422：距離指標または正規化が一致しない。
- 429：スロットリング。
- 5xx：一時的なサーバーエラー。

レスポンスには、`message_id`、`status`、および `code`、`field`、`detail` を持つ `errors[]` を含めるべきである（SHOULD）。

---

## 10. ストリーミング（NDJSON）

大量のイベントを送信する場合:

Content-Type: application/x-ndjson; charset=utf-8

各行が 1 つの完全なエンベロープです。受信側は代替として、HTTP/2 上でバッチ化された配列を受け付けてもよい（MAY）。

---

## 11. セキュリティと運用の指針
- テナントごとのプライベート JWKS を用いた mTLS または OAuth 2.0 により、生成側と利用側を認証します。
- エンベロープに署名し、不明な `key_id` や無効な署名を持つメッセージは拒否します。
- 取り込み層とストレージ層で `consent.purposes` と `ttl_seconds` を強制します。
- インデックス化の前に、`embedding_space_id`、`dimension`、`metric` を検証します。
- 監査のために、`message_id`、`context.context_id`、`hash` をログに記録します。

---

## 12. 相互運用性のルール
- 2 つのベクトルは、次の条件をすべて満たす場合に限り比較可能です。
- `embedding_space_id` が一致するか、既知の変換器によって空間間の対応付けができること。かつ
- `dimension`、`metric`、`normalization` に互換性があること。かつ
- 射影や量子化の違いが考慮されていること。
- 受信側は、スコアリングの前に、モデルが宣言した正規化に合わせてベクトルを正規化すべきである（SHOULD）。

---

## 13. IANA 型レジストリの雛形（今後正式化予定）
- Embedding Space ID: `ucp://spaces/{domain}/{lang}-v{n}`
- 距離指標: `cosine`、`dot`、`l2`
- プーリング: `mean`、`max`、`cls`、`weighted`
- 量子化: `none`、`int8`、`uint8`、`pq`、`sq`
