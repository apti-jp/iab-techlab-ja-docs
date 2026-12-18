---
title: "OpenProposal — Object Model Specification"
sidebarTitle: "OpenProposal 1.0"
description: "AAMP 3.0 の中核オブジェクト。何が売買されるのかを、最初のブリーフから拘束力のある商取引条件まで、購入側エージェントが解析・評価できる形で記述する仕様。"
---

# このドキュメントについて

| 項目 | 内容 |
|------|------|
| 翻訳 | Advertisers and Publishers Transparency Initiative (APTI) |
| 原著者 | IAB Technology Laboratory (IAB Tech Lab) |
| 原文 | [OpenProposal — Object Model Specification, Version 1.0](https://github.com/IABTechLab/OpenProposal/blob/e025a7e/spec/openproposal-3.0.md) |
| ライセンス | [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/) |

※この翻訳は、IAB Tech Lab による公式なものではありません。翻訳の正確性については翻訳者が責任を負います。

---

**AAMP 3.0**

**Version 1.0** · *2026-12-16 リリース* · *Draft 1 のパブリックコメント公開 2026-09-22*

> **ステータス:** Version 1.0 は、Draft 1 に寄せられたパブリックコメントをもとに改訂されたものです。Provisional（暫定）または Reserved（予約）と記されたチャネルプロファイル（§ 5.7）は、1.1 で変更される可能性があります（MAY）。1.1 へのコメント方法は [CONTRIBUTING.md](https://github.com/IABTechLab/OpenProposal/blob/v1.0/CONTRIBUTING.md) を、コメントがどのように扱われるかは [docs/comment-process.md](https://github.com/IABTechLab/OpenProposal/blob/v1.0/docs/comment-process.md) を参照してください。

**License（ライセンス）.** OpenProposal Specification by IAB Tech Lab is licensed under a
Creative Commons Attribution 3.0 License. To view a copy of this license, visit
[creativecommons.org/licenses/by/3.0/](https://creativecommons.org/licenses/by/3.0/).
See [LICENSE](https://github.com/IABTechLab/OpenProposal/blob/v1.0/LICENSE).

OpenProposal は AAMP 3.0 の中核となるオブジェクトです。何が売買されるのかを記述する仕様であり、購入側エージェントが機械の速度で解析・評価できるよう設計されています。最初のブリーフから拘束力のある商取引条件までを一貫して運び、セラーが OMS やアドサーバーと並べて管理する正規のオブジェクトとなります。

本ドキュメントにおけるキーワード MUST、MUST NOT、REQUIRED、SHALL、SHALL NOT、SHOULD、SHOULD NOT、RECOMMENDED、MAY、OPTIONAL は、[RFC 2119](https://www.rfc-editor.org/rfc/rfc2119) の記述に従って解釈されます。本訳では、本文中の MUST を「〜しなければならない」、MUST NOT を「〜してはならない」、SHOULD を「〜すべきである」、MAY を「〜してもよい」と訳し、表中の REQUIRED（必須）や OPTIONAL（任意）などのマーカーは原文のまま残しています。

---

## 1. 前文と適用範囲

OpenProposal は、商取引上および運用上のオファーを、プロポーザルの作成から拘束力のある合意に至るまで、そのライフサイクル全体にわたって定義します。オファーの形と、そのオファーに作用する状態や相互作用の両方を扱います。

*非規範的（Non-normative）.* 1 つのオブジェクトが 2 つの用途を担います。1 つはセラーが自ら選んだバイヤーやルートに向けて公開するオファー、もう 1 つはバイヤーのリクエストに応じて構築するオファーです。オブジェクトはどちらでも同じです。オファーがブリーフへの応答として作られたかどうかは、リクエストフロー（たとえば Proposal Store）が記録するもので、ここでは記録しません。セラーが棚に置いておくテンプレートは本仕様の範囲外です（§ 4.1.4）。

### 1.1 下流の標準

OpenProposal は IAB Tech Lab の執行系標準を置き換えるものではありません。各ラインアイテムは、その `transaction_mechanism` が対応付けられる標準へと引き渡されます。

| OpenProposal の概念 | 下流の標準 |
| :--- | :--- |
| ダイレクトバイ（Direct buy） | OpenDirect 2.1 · Order + Line |
| プログラマティックギャランティード | Deals API 1.0 · deal, guaranteed |
| プリファードディール、プライベートオークション | Deals API + OpenRTB 2.6 · Deal |

メカニズムの一覧は § 5.6.1 にあります。オープンオークションは OpenProposal の取引ではありません。

---

## 2. オブジェクトの形

```
Proposal          → the merchandising pitch, identity, lifecycle state and assent
Line Items[]      → fully self-contained buyable units, each in exactly one channel
```

（Proposal は販売訴求、識別情報、ライフサイクル状態、合意（assent）を持ちます。Line Items[] は完全に自己完結した購入可能な単位で、それぞれちょうど 1 つのチャネルに属します。）

**継承禁止ルール.** 各ラインアイテムは完全に自己完結していなければなりません。ラインアイテム上のフィールドは、その値をプロポーザルや兄弟ラインアイテムから継承してはなりません。本仕様のどこにも「再記述しない限り上書き可能」というセマンティクスはありません。

**まとめての購入.** バイヤーがプロポーザルのラインアイテムの一部だけにコミットできるかどうか、またコミットによって何が解放されるかは、`sold_as`（§ 4.1.7）で設定します。

**未知のキー.** 受信側は、本仕様が定義していないキーを無視しなければならず、それを条件として扱ってはなりません。

### 2.1 サマリー表現とフル表現

すべてのラインアイテムは 2 つの表現を持ちます。

**サマリー表現（Summary Representation）** — 購入側エージェントが多数のセラーの棚をスクリーニングする際に読むものです。カタログのレスポンスはこれを返してもかまいません。ラインアイテムごとに、以下を含まなければなりません。

`line_item_id` · `name` · `channel` · `medium` · プロパティ名 ·
`content_scope` · `formats.included[]` · 各 `pricing[]` エントリの `pricing_id`、
`cost_method`、`gross_rate`、`currency` · `commitment.bounds` ·
`guarantee.delivery_type` · `guarantee.metrics[]` · `transaction_mechanism`

加えて、親プロポーザルから `proposal_id` · `name` · `seller.legal_name` ·
`seller.domain` · `description` · `offer_window`。

サマリーでは、selectable フィールドの `available_from` コレクションを展開しないままにしてもかまいません。

**フル表現（Full Representation）** — すべてのフィールドです。フル取得ではこれを返さなければなりません。

### 2.2 コレクション

1,000 のオーディエンスや 10,000 のサイトのように選択肢が多い selectable フィールドは、`available[]` に注目エントリを置くのと併せて、選択肢の出どころとなるコレクションを指定してもかまいません。

```
available_from: { catalog, version, count }
example:        { catalog: "examplepub/audiences", version: 3, count: 1240 }
```

- コレクションはセラーの Proposal Store が提供します。IAB タクソノミー ID、出所（provenance）、規模で検索でき、プロポーザルの `issued_to` に合わせて範囲と価格が設定されます。
- `version` はプロポーザルのバージョンごとに固定されるため、交渉中に価格が変動することはありません。あるプロポーザルバージョンがコレクションバージョンを指定したら、そのコレクションバージョンは変更してはなりません。
- バイヤーは選んだものを `selected[]` にエントリ ID として記します。
- バイヤーがコミットする前に、セラーは、コミットメントが指定することになるプロポーザルバージョンの中で、選択された各エントリを情報としての `source { catalog, version }` とともに完全に書き出さなければなりません。これにより両者が同じテキストに対して `record_digest` を計算でき、レコードの参照解決は不要になります。選択されたエントリがまだ ID だけのままのバージョンを指定するコミットメントは拒否されなければなりません（`record_mismatch`）。
- コレクションは**継承ではありません**。ドキュメント内でのフィールドの位置から何かが暗黙に導かれることはなく、継承禁止ルールはそのまま有効です。
- Draft 1 にあったエントリごとの `catalog_ref` は削除されました。

### 2.3 コアとチャネルプロファイル

すべてのラインアイテムは § 5 のコアフィールドを持ちます。各チャネル（§ 5.1.1）は、そのチャネル用のフィールドを追加するプロファイルを持ってもかまいません。プロファイルは 2 種類のキーを定義します。

- ラインアイテム上の、チャネル名の下に置かれるキー（例: `ooh: { slots_per_loop }`）
- そのプロパティが持たなければならないプロパティ ID の種類（§ 5.2.1）

プロファイルはプロパティ自体にはキーを追加しません。すべてのチャネルが同じ Property の形を使います。

公開済みのプロファイルを持たないチャネルのラインアイテムは、コアフィールドのみを持ちます。

### 2.4 共通型

| 型 | 形 |
| :--- | :--- |
| Party | `{ domain, legal_name, registry_id? }`。`domain` は登録可能ドメインです |
| Interval | `{ start?, end? }`。それぞれオフセット付きの RFC 3339 日時です。Interval は `start` を含み、`end` を含みません。`2027-04-01T00:00:00+11:00` に終了するフライトは 3 月 31 日まで配信され、連続する Interval が重なることはありません |
| TaxonomyRef | `{ taxonomy, version, id }`。`taxonomy` は `iab-content` \| `iab-ad-product` \| `iab-audience`、または本仕様が登録する別の名前です。カテゴリ値を持つフィールドはすべてこれを使います |

本仕様のタイムスタンプはすべて、オフセット付きの RFC 3339 日時です。

---

## 3. フィールドの可変性

すべてのフィールドは、ちょうど 1 つのマーカーを持ちます。`mixed` と記されたフィールドは、異なるマーカーを持つキーを含みます。キーごとのマーカーは、そのフィールドの節に記されています。

| マーカー | 意味 |
| :--- | :--- |
| `immutable` | 作成時に 1 度だけ設定されます。どちらの当事者も変更できません。 |
| `seller-set` | セラーが設定し、ステータスが `draft` または `published` の間は改訂してもかまいません。バイヤーは直接変更できません。 |
| `selectable` | バイヤーがセラーの宣言したセットから選択します。各選択肢は価格差分を持ってもかまいません。セラーの合意なしに確定します。 |
| `settable` | バイヤーがセラーの宣言した範囲内で値を指定します。セラーの合意なしに確定します。 |
| `supplied` | バイヤーがデータや成果物を提供します。セラーは事前に入力しません。 |
| `requestable` | バイヤーは宣言された範囲外の値を求めてもかまいません。セラーの明示的な合意が必要です。 |
| `derived` | 他のフィールドから計算されます。どちらの当事者も直接は設定しません。 |
| `mixed` | セラーが設定するキーとバイヤーが設定するキーなど、異なるマーカーのキーを含むフィールドです。どのキーがどのマーカーを持つかは、その節に記されています。 |

**往復なしでの確定.** `selectable`、`settable`、`supplied` のフィールドは、往復のやり取りなしに確定しなければなりません。検証と価格算出に必要なものはすべてプロポーザルに宣言されています。相手方の応答を必要とするのは、`requestable` フィールドと、フィールドの節で requestable と記されたキーだけです。

フィールドが黙って元に戻されることはありません。未設定の `selectable` または `settable` フィールドは、宣言された `included[]` またはデフォルトを取ります。そのデフォルトはプロポーザルに明示されていなければなりません。

### 3.1 selectable の構造

`selectable` と記されたすべてのフィールドは、以下を宣言しなければなりません。

| キー | 必須 | 意味 |
| :--- | :--- | :--- |
| `available[]` | REQUIRED（`available_from` がある場合を除く） | セラーが提供する選択肢 |
| `available_from` | OPTIONAL | 選択肢の出どころとなるコレクション（§ 2.2） |
| `included[]` | REQUIRED | セラーの基本セット。基本料金に含まれる選択肢です。空でもかまいません。セラーだけが書き込みます |
| `pricing` | OPTIONAL | 含まれるもの以外の選択肢ごとの差分。`{ option_id: { delta_cpm \| delta_flat \| delta_pct } }` の形です |
| `max_select` | OPTIONAL | バイヤーが選べる選択肢の数の上限 |
| `selected[]` | OPTIONAL | バイヤーの選択。選択肢 ID で表します。省略時は `included[]` |

- `included[]` は常にセラーの基本セットを意味します。バイヤーが書き込むのは `selected[]` だけです。
- `selectable` と記されていても、素の値だけを持ち `available[]` も `available_from` もないフィールドは、`seller-set` として扱わなければなりません。
- 以前のドラフトの `audience_pricing` がこのパターンの先例です。`pricing` はそれを、セラーが変えてもよいと考えるあらゆる次元に一般化し、置き換えるものです。

### 3.2 settable の構造

`settable` と記されたすべてのフィールドは、以下を宣言しなければなりません。

| キー | 必須 | 意味 |
| :--- | :--- | :--- |
| `allowed` | REQUIRED | セラーの範囲。フィールドの定義に応じて、列挙されたセット、範囲（`min` / `max`）、または Interval |
| `default` | OPTIONAL | セラーのデフォルト。省略時は `allowed` のすべて |
| `value` | OPTIONAL | バイヤーの書き込み。`allowed` の範囲内。省略時は `default` |

`settable` と記されていても、素の値だけを持ち `allowed` がないフィールドは、`seller-set` として扱わなければなりません。

### 3.3 再計算

プロパティ、オーディエンス、フォーマット、`geo`、`daypart`、`flight` はバイヤーの書き込みに基づいて確定するため、`availability` と `commitment.derived` は、バイヤーの実際の選択に対して再計算されなければなりません。宣言された単一の数値が正しいのは、デフォルトの構成の場合だけです。`addressable_scale` のようなチャネルプロファイルの派生フィールドも同じルールに従います。

---

## 4. プロポーザル

プロポーザルは、その下にあるラインアイテムについて、識別情報、有効期間、交渉状態、そして販売訴求を定めます。ここにあるものは商取引上のコミットメントではなく、チャネル固有のものでもありません。それらはすべてラインアイテム側にあります。

### 4.1 識別情報とライフサイクル

| フィールド | 型 | 可変性 | 説明 |
| :--- | :--- | :--- | :--- |
| `proposal_id` | String | immutable | REQUIRED。発行されたこのプロポーザルの識別子で、セラーが発番します。`seller.domain` 内で一意です。バージョン間で変わりません。§ 4.1.1 を参照 |
| `name` | String | seller-set | OPTIONAL。短いタイトル。プレーンテキストで最大 120 文字。購入の理由は `description` で述べます |
| `version` | Integer | derived | REQUIRED。プロポーザルが提示する条件の改訂番号。1 から始まり、セラーが管理します。§ 4.1.2 を参照 |
| `seller` | Party | immutable | REQUIRED。販売主体。`seller.domain` があらゆる目的でその識別子となります。§ 4.1.3 を参照 |
| `issued_to` | Object | immutable | REQUIRED。セラーがこのプロポーザルを発行した相手。1 つのバイヤー、またはルートです。§ 4.1.4 を参照 |
| `issued_from` | String | immutable | OPTIONAL。このプロポーザルの発行元となったテンプレート、またはルート型プロポーザルの ID。ゼロから作成した場合は省略します |
| `status` | Enum | derived | `draft` \| `published` \| `under_review` \| `sold_out` \| `agreed` \| `withdrawn` \| `expired`。ラインアイテムのステータスから集約されます。§ 4.3 を参照 |
| `assent[]` | Array[AssentEntry] | derived | 合意の記録。`agreed` を決めるのは `assent[]` だけです。エントリを編集または削除してはなりません。§ 4.1.5 を参照 |
| `offer_window` | Interval | seller-set | OPTIONAL。オファーが有効な期間。**これはオファーの有効期間であり、キャンペーンのフライトではありません**（`flight`、§ 5.5.3 を参照）。§ 4.1.6 を参照 |
| `sold_as` | Object | seller-set | OPTIONAL。ラインアイテムをどのようにまとめて購入できるか。一括か個別か、最低条件、バンドル価格、解放条件。§ 4.1.7 を参照 |
| `negotiation_history[]` | Array[HistoryEntry] | derived | 順序付きの追記専用で、セラーのシステムが書き込みます。エントリを編集または削除してはなりません。§ 4.1.8 を参照 |

プロポーザルのラインアイテムは `line_items[]` に格納されます。

#### 4.1.1 proposal_id

1. セラーは、プロポーザルを発行する際に `proposal_id` を発番しなければなりません。バイヤーやバイヤーエージェントが発番してはなりません。
2. `proposal_id` は `seller.domain` 内で一意でなければならず、再利用してはならず、不透明な値です。プロポーザルの外部からの参照には、`seller.domain` を併記します。
3. `proposal_id` は改訂時に変わってはなりません。`proposal_id` + `version` で 1 つの凍結された状態を特定します。
4. テンプレート（カタログ項目）は本仕様の範囲外です。セラーはテンプレートからオファーを発行するたびに新しい `proposal_id` を発番し、`issued_from` にテンプレートの ID を設定してもかまいません。
5. バイヤーはルート型プロポーザル（§ 4.1.4）に、公開されたとおりの条件でコミットしてもかまいません。リクエストやコミットメントはすべてバイヤー自身のプロポーザル上で行われます。セラーはそのプロポーザルを、新しい `proposal_id` と、ルート型プロポーザルを指す `issued_from` を付けてそのバイヤーに発行します。公開条件でのコミットメントは、同じ条件のそのコピーを自動的に得ます。ルート型プロポーザルがリクエスト、`under_review`、ホールド、`assent[]` を持つことはありません。
6. 単独で表現されたラインアイテムは、そのプロポーザルの `proposal_id` と `seller.domain` を持ちます。
7. コミットメントはバージョンを固定します。その合意エントリは `version` と `record_digest` を持ちます（§ 4.1.5）。

#### 4.1.2 バージョン

- `version` は 1 から始まり、セラーが管理します。
- セラーの**提示条件**とは、散文を含むセラーが書き込むすべての値と、ラインアイテムのセットです。提示条件が変わると、バージョン n+1 と、ちょうど 1 つの `negotiation_history[]` エントリが作られます。
- 次のものはバージョンを作りません。ステータス、ホールド、バイヤーの書き込み、参考情報のフィールド（`case_studies[]`）、派生値。バイヤーのリクエストはバージョンを指定しますが、バージョンを作りはしません。
- バージョンは、`draft` を離れたとき、`negotiation_history[]` または `assent[]` で指定されたとき、相手方に受信されたとき、のいずれか最も早い時点で凍結されます。凍結されたバージョンは変更してはならず、`proposal_id` + `version` で取得できる状態を保たなければなりません。
- コミットメントは現在のバージョンを指定しなければなりません。リクエストが古い（stale）とみなされるのは、そのリクエストが指定するラインアイテムが、指定されたバージョン以降に変更されている場合だけです。
- 合意後は、両当事者が合意した最新のバージョンが拘束力を持つバージョンです。どちらの当事者も変更を求めてもかまいません。認められた変更は新しいバージョンを作り、そのバージョンは両当事者の合意によってのみ拘束力を持ちます。それまでは前のバージョンが基準のままで、ステータスは `agreed` のままです。

#### 4.1.3 seller

`seller` は Party（§ 2.4）です。

- `seller.domain` はセラーの登録可能ドメインです。`proposal_id` の一意性や、ads.txt と sellers.json との照合のための識別子となります。セラーは、自らが管理していないドメインを指定してはなりません。ホスト型エージェントを使うセラーは、ホストのドメインではなく自らのドメインを指定します。
- `seller.legal_name` は REQUIRED です。
- `seller.registry_id` は OPTIONAL です。これはドメインのみを証明します。`registry_id` がない、または解決できないことを理由に、ドキュメントを無効としてはなりません。
- 自らの名義で販売するキュレーターやアグリゲーターは、自身のプロポーザルにおいてセラーとなります。

#### 4.1.4 issued_to

`issued_to` は、以下のうちちょうど 1 つを持ちます。

| キー | 型 | 必須 | 意味 |
| :--- | :--- | :--- | :--- |
| `buyer` | Party | `buyer` または `route` のいずれか | プロポーザルの発行先となる 1 つのバイヤー |
| `buyer.seats[]` | Array[\{ `platform`, `seat_id` \}] | OPTIONAL | バイヤーのシート。`platform` は DSP またはアドシステムのドメインです。セラーはこれを使って、バイヤーに何を見せるかを決めてもかまいません |
| `advertiser` | Party | OPTIONAL（`buyer` の場合のみ） | バイヤーが代理するクライアント |
| `advertiser.categories[]` | Array[TaxonomyRef] | OPTIONAL | 広告主が販売するもの。IAB Tech Lab Ad Product Taxonomy から指定します。`property.ad_policy` および `exclusivity` と照合されます |
| `route.nodes[]` | Array[Node] | `buyer` または `route` のいずれか | 入札リクエストを預かる企業。セラーからバイヤーへの順に並べます |
| `route.allowed_seats[]` | Array[\{ `platform`, `seat_id` \}] | OPTIONAL（`route` の場合のみ） | ルート型ディールを購入できるシート。`buyer.seats` と同じ形です。OpenRTB の `deal.wseat` に引き継がれます |
| `curation` | Curation | OPTIONAL | 在庫、テクノロジー、データをパッケージ化した者。Deals API 1.0 の Curation オブジェクトと同じです |

Node:

| キー | 型 | 必須 | 意味 |
| :--- | :--- | :--- | :--- |
| `domain` | String | REQUIRED | ノードの登録可能ドメイン |
| `role` | Enum | REQUIRED | `reseller` \| `manager` \| `inventory_partner`。ads.txt の関係 RESELLER、MANAGERDOMAIN、INVENTORYPARTNERDOMAIN に対応します |
| `name` | String | OPTIONAL | 表示名 |
| `hp` | Boolean | OPTIONAL | ノードが支払いフローに含まれるかどうか。OpenRTB 2.6 の `SupplyChainNode.hp` と同じです |
| `asi`, `sid` | String | OPTIONAL（両方セットで） | ノードのアドシステムアカウント。`SupplyChainNode.asi` / `sid`、ads.txt のフィールド 1〜2、sellers.json の `seller_id` に対応します |

- バイヤーにもルートにも発行されていないオファーはテンプレートであり、本仕様の範囲外です。
- ルートノードとなるのは、入札リクエストを預かる企業だけです。預からずに在庫、テクノロジー、データをパッケージ化する企業は、`route` ではなく `curation` に記します。
- 自らの名義で販売するキュレーターはセラーです（§ 4.1.3）。
- プロポーザルの時点で、ルートは ads.txt、sellers.json、OpenProposal Trust Layer と照合できます。照合できないノードは「検証不能」であって、「無効」ではありません。
- バイヤーのドメインは、セラーのドメインが sellers.json で解決されるのと同様に、バイヤーの buyers.json で解決されるべきです。
- サプライチェーンの検証は、Deals API 1.0 の Authorization ガイダンスが定めるとおり、常に OpenRTB の SupplyChain オブジェクト（`source.schain`）を用いてリアルタイムで行わなければなりません。このプロポーザルから執行されるディールは、宣言されたルートと整合する `source.schain` を持たなければならず、バイヤーはそれを持たないリクエストを購入してはなりません。プロポーザル時点での照合がこれに代わることはありません。
- OOH のセールスハウスや TV のレップ会社など、プログラマティック以外のセールスハウスや代理販売会社はルートノードではありません。それらの販売権は、プロパティの `seller_relationship`（§ 5.2.1）で示します。

Curation（Deals API 1.0 の Curation オブジェクトと同じ）:

| キー | 型 | 必須 | 意味 |
| :--- | :--- | :--- | :--- |
| `curator` | String | REQUIRED | 在庫、テクノロジー、データをパッケージ化した企業の正規ドメイン。多くの場合はセラーです |
| `cdealid` | String | OPTIONAL | キュレーターの名前空間におけるディールの識別子 |
| `curfeetype` | Integer | OPTIONAL | `0` 非開示 \| `1` 支出に対する割合 \| `2` 定額 \| `3` CPM \| `4` キュレーション手数料なし |

#### 4.1.5 assent[]

AssentEntry:

| キー | 型 | 必須 | 意味 |
| :--- | :--- | :--- | :--- |
| `role` | Enum | REQUIRED | `commitment` \| `acceptance` \| `withdrawal` \| `decline` |
| `version` | Integer | REQUIRED | 合意の対象となったバージョン |
| `line_item_ids[]` | Array[String] | REQUIRED | 合意の対象となったラインアイテム |
| `record_digest` | String | REQUIRED | そのバージョンにおけるそれらのラインアイテムの拘束レコードのダイジェスト。計算方法は下記のとおり |
| `at` | String | REQUIRED | オフセット付きの RFC 3339 日時 |

- ラインアイテムが `agreed` となるのは、有効なバイヤーの `commitment` と、それに対応するセラーの `acceptance` が、同じバージョンと `record_digest` を指定したときです。
- `version` が現在のものでない、または `record_digest` が一致しないコミットメントは、拒否されなければなりません。
- 合意エントリを運ぶメッセージは、OpenProposal Trust Layer の下で署名されるべきです。現行のプロファイルは Trust Layer 0.1（参考情報）です。
- 誰が当事者に代わって合意できるか、また合意の法的効果は、当事者間の契約と Trust Layer によって定められ、本仕様の範囲外です。

**拘束レコード（Binding record）.** エントリの拘束レコードとは、エントリの `version` 時点でのプロポーザルの JSON 形式に、バイヤーの書き込み（`selected[]`、`value`、`commitment`）を適用し、`line_item_ids[]` 内のラインアイテムに限定したうえで、以下の RFC 9535 JSONPath のパスを（それ以外は除かずに）取り除いたものです。

```
$.version
$.status
$.assent
$.negotiation_history
$.case_studies
$.line_items[*].status
$.line_items[*].hold
$.line_items[*].availability
$.line_items[*].assets
$.line_items[*].external_references
$.line_items[*].pricing[*].min_rate
$.line_items[*].*.addressable_scale
$.line_items[*].*.audience_metrics
$.line_items[*].*.buyer_supplied.segments
$.line_items[*].*.buyer_supplied.suppression_list
$.line_items[*].linear_tv.rotation
$.line_items[*].ooh.frames
$.line_items[*].print.material_reference
```


- 取り除かれるパスは、ライフサイクル状態、参考数値、バイヤーからの納品物、ディール後の指示、合意後に発番される ID です。バイヤーが特定のフレームを選んだ場合、それらのフレームはプロパティであり、レコードに残ります。`ooh.frames` はセラーの割り当てリストにすぎません。それ以外の値はすべて、散文も含めてレコードに含まれます。派生価格（`net_rate`、`agreed_rate`、`commitment.derived`）も、各当事者が計算したとおりにレコードに含まれます（§ 5.5.1、§ 5.5.2）。
- 限定によって、`line_items[]` には対象のラインアイテムだけがドキュメントの順序で残ります。パスを取り除くと、そのパスが選択するものだけが取り除かれます。空になったオブジェクトは残ります。
- 配列はドキュメントの順序でハッシュされます。どの当事者も、自分が書いていない配列を並べ替えてはなりません。
- 何も補完されません。ドキュメントが持たないキーは、デフォルトが何であれ存在しないままです。したがって、デフォルト値を書いた場合と省略した場合とではダイジェストが異なります。

**正規形.** ダイジェストの入力は、拘束レコードを RFC 8785（JSON Canonicalization Scheme）でシリアライズし、UTF-8 でエンコードしたものです。YAML で運ばれるドキュメントは、まず YAML 1.2 コアスキーマに従って JSON に変換されます。文字列以外のキー、`.inf`、`.nan`、明示的なタグ、2 つ目のドキュメント、重複キーがあると、本節の目的では無効となります。当事者は、自分が書いていない文字列をトリム、正規化、再整形してはなりません。Number は RFC 8785 のシリアライズで往復しても値が変わらないものでなければなりません。有効数字 15 桁以下の数値は常にこれを満たします。`24.00` と `24` は同じ値です。

**ダイジェスト.** `record_digest` は、`sha256:` の後に、ダイジェスト入力の SHA-256 を 64 文字の小文字 16 進数で続けたものです。1.0 のアルゴリズムは `sha256` のみです。

- 受信側は、コミットメントや対応するペアに依拠する前に、`record_digest` を再計算し、バイト単位で比較しなければなりません。`withdrawal` や `decline` は比較のみを行い、再計算はしません。
- 一致しない場合は、理由コード `record_mismatch` で拒否されます。
- 適合性テスト用のベクトルは、それを再計算するスクリプトとともに、リポジトリの `examples/` で公開されています（参考情報）。

#### 4.1.6 offer_window

`offer_window` は Interval（§ 2.4）で、`{ start?, end? }` です。

- `start` のデフォルトはプロポーザルの発行時点です。`end` がない場合、オファーは撤回されるまで有効です。セラーは `end` を設定すべきです。
- `offer_window` の変更は提示条件の変更です（§ 4.1.2）。セラーは、まだ有効な確定価格エントリの `price_valid_until`（§ 5.5.1）よりも前に `end` を早めてはなりません。
- `end` を過ぎると、オープンなラインアイテムは `expired` になります。

#### 4.1.7 sold_as

| キー | 型 | 必須 | 意味 |
| :--- | :--- | :--- | :--- |
| `mode` | Enum | OPTIONAL、デフォルト `whole` | `whole`: コミットメントはすべてのコアラインアイテムを含み、ホールド、キャンセル、完売はそれらにまとめて適用されます。`separately`: コアラインアイテムを個別にコミットしてもかまいません |
| `minimum` | \{ `spend` \| `units` \| `lines` \} | OPTIONAL | あらゆるコミットメントの下限。`lines` = 少なくとも N 個のラインアイテムを購入 |
| `price` | PriceEntry | OPTIONAL（`whole` のみ） | バンドル全体に対する 1 つの価格。ラインアイテムの価格はその内訳です |
| `unlocks[]` | Array[Unlock] | OPTIONAL | コミットメントによって解放されるもの |

Unlock:

| キー | 型 | 必須 | 意味 |
| :--- | :--- | :--- | :--- |
| `id` | String | REQUIRED | プロポーザル内で一意 |
| `threshold` | \{ `spend` \| `units` \| `lines` \| `all` \} | REQUIRED | コミットメントが達しなければならない条件。`{ lines: 1 }` は任意のコアラインアイテムを意味します |
| `applies_to[]` | Array[String] | OPTIONAL | しきい値の計算対象となるラインアイテム。デフォルトはすべてのコアラインアイテム |
| `add_ons[]` | Array[String] | OPTIONAL | このアンロックによって利用可能になるラインアイテム |
| `price_entries[]` | Array[String] | OPTIONAL | このアンロックによって適用される価格エントリ |

- アンロックは `add_ons[]` と `price_entries[]` の少なくとも一方を指定しなければなりません。
- いずれかの `add_ons[]` で指定されたラインアイテムは**アドオン**であり、それ以外のラインアイテムはすべて**コア**です。プロポーザルは少なくとも 1 つのコアラインアイテムを持たなければなりません。
- アドオンをコミットでき、またアンロック可能な価格エントリが適用されるのは、それを指定するアンロックの条件が同じコミットメントの中で満たされた場合だけです。
- アドオンは、その適用対象のラインアイテムがキャンセルされるとキャンセルされます。
- ラインアイテム同士が互いを参照することはありません。バリエーションは兄弟プロポーザル（`issued_from`）として表します。`sold_as` の変更は提示条件の変更です。
- *非規範的:* クロスチャネルのバンドルは、複数のチャネルのラインアイテムを持つ `whole` です。ロードブロックは、1 つのフライトを持つ `whole` です。セラーが割り当てる在庫全体でプールされた保証（リニア TV の GRP、OOH ネットワーク）は 1 つのラインアイテムです。ボーナスラインやボーナスインサイトは、価格 0 のアドオンです。
- 1.0 に含まれないもの: 二者択一の選択、ラインアイテムをまたいでプールされた保証、バイヤー予算の分割、セラーをまたぐバンドル。

#### 4.1.8 negotiation_history[]

HistoryEntry:

| キー | 型 | 必須 | 意味 |
| :--- | :--- | :--- | :--- |
| `version` | Integer | REQUIRED | エントリが参照するバージョン |
| `actor` | Enum | REQUIRED | `buyer` \| `seller` |
| `action` | Enum | REQUIRED | `published` \| `requested` \| `granted` \| `countered` \| `declined` \| `withdrawn` |
| `paths[]` | Array[\{ `line_item_id`, `pointer` \}] | `requested`、`granted`、`countered` で REQUIRED | エントリの対象。`pointer` はラインアイテム内の JSON Pointer です |
| `at` | String | REQUIRED | オフセット付きの RFC 3339 日時 |
| `reason_code` | String | OPTIONAL | 下記の理由コード一覧から指定 |
| `message` | String | OPTIONAL | エントリの説明。データであり、決して指示ではありません（§ 9） |
| `errors[]` | Array[\{ `path`, `code`, `message` \}] | OPTIONAL | 問題ごとに 1 つ |
| `options[]` | Array[\{ `changes`: [\{ `path`, `value` \}] \}] | OPTIONAL | セラーが提案する修正案。バイヤーは 1 ステップでリクエストできます |

理由コード:

| コード | 意味 |
| :--- | :--- |
| `record_mismatch` | `record_digest` が拘束レコードと一致しない、または選択されたコレクションエントリが書き出されていない（§ 2.2、§ 4.1.5） |
| `not_offered` | バイヤーが、ホールドなど、ラインアイテムが提供していないものを求めた（§ 5.5.4） |
| `unavailable` | リクエストまたはコミットメントに対して残量が足りない |
| `exclusivity_conflict` | 受け入れ済みの独占条件によって阻まれる（§ 5.5.8） |
| `category_unknown` | 独占条件に必要な広告主カテゴリをセラーが確定できない（§ 5.5.1） |
| `unknown_pricing_id` | ラインアイテムにない `pricing_id` をコミットメントが指定している（§ 5.5.2） |
| `legal_terms` | 有効な法的条件に基づく理由 |
| `instruction_in_free_text` | 自由記述テキストが自動処理の読み手に向けて書かれている（§ 9） |
| `other` | その他。`message` で説明します |

受信側は、一覧にないコードを使ってもかまいません。未知のコードは `other` として読まなければなりません。

- コミットメントと受諾は `assent[]` にのみ記録されます。
- 合意後も同じリストが続きます。合意後の変更は `requested` エントリとなり、`granted` となった変更は新しいバージョンを作ります（§ 4.1.2）。
- ルート型プロポーザルが持つのは `published` と `withdrawn` のエントリだけです。
- *非規範的:* OpenDirect 2.1 の `ChangeRequest` へのマッピングは 1.0 以降に提供されます。

### 4.2 エージェントによる理解

購入側エージェントが、さらに詳しく見るかどうかを判断するために読む訴求内容です。

| フィールド | 型 | 可変性 | 説明 |
| :--- | :--- | :--- | :--- |
| `description` | String | seller-set | REQUIRED。購入側エージェントに向けたセラーの売り込み文。セールス資料のように、誰にリーチするか、なぜ効果があるか、実績、差別化要素、どのチャネルにまたがるかを書きます。Markdown のサブセット（見出し、リスト、太字、斜体、表のみ）。HTML、画像、スクリプト、リンクは使えません。最大 10,000 文字 |
| `case_studies[]` | Array[CaseStudy] | seller-set | OPTIONAL、最大 10 件。過去の実績の証拠。参考情報であり、拘束レコードには含まれず、更新してもバージョンは作られません。§ 4.2.1 を参照 |

`name` と `description` は表示用テキストです。§ 9 が適用されます。

#### 4.2.1 case_studies[]

CaseStudy:

| キー | 型 | 必須 | 意味 |
| :--- | :--- | :--- | :--- |
| `id` | String | REQUIRED | プロポーザル内で一意 |
| `title` | String | REQUIRED | 最大 120 文字 |
| `category` | TaxonomyRef | REQUIRED | 広告対象。IAB Tech Lab Ad Product Taxonomy から指定 |
| `content_categories[]` | Array[TaxonomyRef] | OPTIONAL | IAB Tech Lab Content Taxonomy から指定 |
| `audiences[]` | Array[TaxonomyRef] | OPTIONAL | IAB Tech Lab Audience Taxonomy から指定 |
| `dts_label_ref` | String | OPTIONAL | Data Transparency Standard ラベルの URI |
| `advertiser` | Party | OPTIONAL | 匿名化する場合は省略 |
| `objective` | Enum | REQUIRED | `awareness` \| `consideration` \| `traffic` \| `conversions` \| `brand_lift` \| `sales_lift` \| `other` |
| `results[]` | Array[\{ `metric`, `value`, `unit`, `benchmark?` \}] | REQUIRED | 達成した成果 |
| `period` | Interval | REQUIRED | キャンペーンの実施期間 |
| `channels[]` | Array[String] | REQUIRED | `channel` の値（§ 5.1.1） |
| `summary` | String | OPTIONAL | `description` と同じ Markdown サブセット。最大 2,000 文字 |
| `verification.level` | Enum | REQUIRED | `self_reported` \| `third_party_measured` \| `third_party_attested` |
| `verification.verifier` | \{ `domain`, `name` \} | `self_reported` 以外で REQUIRED | 測定または証明を行った者 |
| `verification.method_ref` | String | OPTIONAL | 手法の URI |
| `verification.attestation` | String | OPTIONAL | 検証者の署名。OpenProposal Trust Layer が定める形式 |
| `line_item_ids[]` | Array[String] | OPTIONAL | 証拠が関係するラインアイテム |

- `self_reported` のケーススタディを、検証済みとして提示してはなりません。購入側エージェントは、検証レベルに応じてケーススタディに重み付けすべきです。

### 4.3 ライフサイクル

すべてのステータスはセラーのシステムが管理します。バイヤーのアクションは遷移のきっかけとなりますが、ステータスを設定することはありません。

| ラインアイテムの遷移 | 主体 | きっかけ |
| :--- | :--- | :--- |
| `draft` → `published` | セラー | 公開する |
| `published` → `under_review` | バイヤー | 変更をリクエストする、またはコミットする |
| `under_review` → `published` | セラー | 最後のオープンなリクエストまたはコミットメントが、合意に至らずに終了する（拒否、撤回、または有効でなくなる） |
| `under_review` → `agreed` | セラー | コミットメントを受諾する（§ 4.1.5） |
| `published` → `sold_out` | セラー | 残量がなくなる |
| `sold_out` → `published` | セラー | 残量が戻る |
| 任意のオープンなステータス → `withdrawn` | セラー | 撤回する |
| 任意のオープンなステータス → `expired` | — | `offer_window.end` を過ぎる |

- セラーは、ラインアイテムのホールドが `held` の間、そのラインアイテムを `sold_out` または `withdrawn` にしてはなりません。
- セラーは、執行できないコミットメントを受諾してはなりません。受諾はアトミックであり、部分的に合意された状態はありません。
- 合意後、変更が保留中の間もステータスは `agreed` のままです（§ 4.1.2）。
- サービスラインアイテムも同じステータスを使います。
- ルート型プロポーザルでは、ラインアイテムは `published`、`withdrawn`、`sold_out`、`expired` のみを示します。バイヤー側の状態はバイヤー自身のコピー上にあります（§ 4.1.1）。
- ホールドは `hold`（§ 5.1.3）上に独自の状態を持ちます。ホールドがラインアイテムのステータスを変えることはありません。

オープンなステータスは `draft`、`published`、`under_review`、`sold_out` です。

プロポーザルのステータスは、ラインアイテムから、最初に当てはまるものを取って集約されます。

1. すべてのラインアイテムが `draft` なら `draft`
2. いずれかのラインアイテムが `under_review` なら `under_review`
3. いずれかのラインアイテムが `draft` または `published` なら `published`
4. いずれかのラインアイテムが `sold_out` なら `sold_out`
5. いずれかのラインアイテムが `agreed` なら `agreed`
6. それ以外は `expired` または `withdrawn`

---

## 5. ラインアイテム

購入可能な単位ごとに、ちょうど 1 つのチャネルにおいて、購入側エージェントが取引に必要とするすべてを記述します。ラインアイテムのフィールドは 6 つのグループに分かれます。識別情報とライフサイクル（§ 5.1）、在庫（§ 5.2）、ターゲティング（§ 5.3）、クリエイティブ（§ 5.4）、取引条件（§ 5.5）、引き渡し（§ 5.6）です。一部のチャネルにのみ属するフィールドは、チャネルプロファイル（§ 5.7）にあります。

**何がコアか.** 大半のチャネルが同じ問いを同じ形で問う場合、そのフィールドはコアです。1 つのチャネルだけが問う場合や、チャネルごとに独自の語彙が必要な場合は、チャネルプロファイルに置かれます。

**ユニットとプール.** OpenProposal は 2 つの販売方法の両方を記述します。時間と場所が特定されたユニットの販売と、プールからのボリュームの販売です。一方の方法だけが必要とするフィールドはコアかつ OPTIONAL であり、それ以外の場合は省略されます。`preemption`（§ 5.5.9）がその例です。

### 5.1 識別情報とライフサイクル

| フィールド | 型 | 可変性 | 説明 |
| :--- | :--- | :--- | :--- |
| `line_item_id` | String | immutable | セラーが割り当てる、不透明で URL セーフな、最大 64 文字の、プロポーザル内で一意な値。同じラインアイテムはすべてのバージョンで同じ ID を保ちます。プロポーザル内で ID が再利用されることはありません。バイヤーの DSP 上のラインアイテムではありません |
| `name` | String | seller-set | REQUIRED。発注書やバイヤーの画面に表示されるラインアイテムの短いラベル。プレーンテキストで最大 120 文字。セラーはプロポーザル内で名前を区別できるようにすべきです |
| `status` | Enum | derived | `draft` \| `published` \| `under_review` \| `agreed` \| `withdrawn` \| `sold_out` \| `expired`。プロポーザルのステータスとは独立しているため、棚の残りが有効なまま、1 つのラインアイテムだけが完売することもあります。§ 4.3 を参照 |
| `hold` | Hold | derived | 有効なホールドがあればそれ。拘束レコードの対象外で、バージョンを作りません。§ 5.1.3 を参照 |
| `channel` | Enum | immutable | `display` \| `video` \| `ctv` \| `audio` \| `native` \| `ooh` \| `linear_tv` \| `print` \| `service`。予約済み: `cinema`、`newsletter`、`creator`、`experiential`。ラインアイテムのプロファイルを決めます（§ 2.3）。§ 5.1.1 を参照 |
| `medium` | Enum | immutable | チャネルがメディアを定義する場合は REQUIRED、それ以外は省略。各チャネルで許される値は § 5.1.1 にあります |
| `service` | Service | seller-set | `channel` が `service` の場合は REQUIRED。§ 5.1.2 を参照 |

ルート型プロポーザルのバイヤー側コピーは、ルート型プロポーザルの `line_item_id` の値を保持します。

#### 5.1.1 チャネル

| 値 | 定義 | 出典 |
| :--- | :--- | :--- |
| `display` | Web およびアプリの在庫における画像広告とリッチメディア広告 | AdCOM 1.0 |
| `video` | Web およびアプリのプレーヤーにおける動画広告（インストリームとアウトストリーム） | AdCOM 1.0 |
| `ctv` | コネクテッド TV デバイスや、TV 画面上のストリーミングアプリにおける動画広告 | AdCOM 1.0 |
| `audio` | 音声広告。`medium`: `streaming` \| `podcast` \| `broadcast` | AdCOM 1.0。broadcast は Nielsen Audio |
| `native` | 周囲のコンテンツの形式に合わせた広告 | AdCOM 1.0、OpenRTB Native 1.2 |
| `ooh` | 屋外広告（OOH）。`medium`: `static` \| `digital` \| `both` | AdCOM 1.0（デジタル）。Geopath、Route、MOVE（オーストラリア）など、その市場のオーディエンス指標 |
| `service` | メディアとともに販売または提供される、調査などのメディア以外の成果物 | 本仕様 |
| `linear_tv` | スポットまたはアドレサブルインプレッションとして購入されるリニアテレビ。`medium`: `traditional` \| `addressable`。`video` や `ctv` と表記されることはありません | Nielsen または代替の指標 |
| `print` | 新聞と雑誌。`medium`: `newspaper` \| `magazine` | AAM |
| `cinema` | 予約済み。映画館のスクリーンで、映画の前後に上映される広告 | — |
| `newsletter` | 予約済み。メールニュースレター | — |
| `creator` | 予約済み。個々のクリエイターとのスポンサーシップ | — |
| `experiential` | 予約済み。イベントや会場のスポンサーシップ | — |

- 予約済みのチャネルは、そのプロファイルが公開されるまではコアフィールドのみを持ちます。
- 1 つのラインアイテムは 1 つの価格基準を持ちます。異なる価格が付けられたスタティック OOH とデジタル OOH は、2 つのラインアイテムです。
- 新しい値は本仕様を通じてのみ追加されます。モバイルやゲーム内は環境であってチャネルではありません。リテールメディアはセラーの一種です。ソーシャルと検索は対象外です。

#### 5.1.2 service

`channel: service` のラインアイテムは、在庫、ターゲティング、クリエイティブのフィールドを持ちません。

| キー | 型 | 必須 | 意味 |
| :--- | :--- | :--- | :--- |
| `type` | Enum | REQUIRED | `brand_lift` \| `sales_lift` \| `footfall` \| `attention` \| `audience_insights` \| `creative_testing` \| `creative_build` \| `custom_unit` \| `print_production` \| `installation` \| `other` |
| `provider` | \{ `domain`, `name` \} | REQUIRED | 提供者。第三者またはセラー |
| `methodology_ref` | String | OPTIONAL | 手法の URI |
| `deliverable` | Enum | REQUIRED | `report` \| `dashboard` \| `data_feed` \| `creative_asset` \| `printed_material` \| `installation` |
| `spec` | \{ `base_format?`, `description` \} | `custom_unit` で REQUIRED | 制作によってできるユニット。拡張元のレジストリのフォーマット ID（あれば）と、サイズまたは尺、ファイル形式、動作 |
| `delivered_by` | String | REQUIRED | RFC 3339 日時、または測定対象のラインアイテムのフライト終了後の ISO 8601 期間 |
| `conditions` | String | OPTIONAL | 提供の条件。たとえばレポート提供に必要な最低支出額など |
| `applies_to[]` | Array[String] | REQUIRED | 測定対象のラインアイテム |

サービスラインアイテムは、他のラインアイテムと同じように価格が付けられます（定額または CPM）。サービスラインアイテムの CPM は、その `applies_to[]` のラインアイテムの配信済みインプレッションを数えます。ボーナスインサイトは、`sold_as.unlocks[].add_ons[]` で指定された価格 0 のサービスラインアイテムです。

- 制作はサービスラインアイテムです（`creative_build`、`custom_unit`、`print_production`、`installation`）。独自の価格と条件を持ち、`applies_to[]` によって 1 つの制作を複数のラインアイテムに使えます。`delivered_by` は、バイヤーのアセットが届いてからの期間でもかまいません。価格に含まれる制作は、価格 0 のサービスラインアイテムとして `sold_as` でバンドルされます。
- `custom_unit` のサービスラインアイテムは、制作するユニットを `spec` で記述します。そのために制作されたアセットは、フォーマット ID `custom/<line_item_id>` を使います。

#### 5.1.3 hold

ホールドは、バイヤーが検討している間、バイヤーが組み立てた内容を確保するものです。セラーによるホールドの提供条件は `hold_terms`（§ 5.5.4）、有効なホールドは `hold` です。

Hold:

| キー | 型 | 必須 | 意味 |
| :--- | :--- | :--- | :--- |
| `status` | Enum | REQUIRED | `requested` \| `held` \| `declined` \| `expired` \| `released` \| `converted` |
| `version` | Integer | REQUIRED | ホールドがリクエストされたバージョン |
| `record_digest` | String | REQUIRED | ホールドが固定するバイヤーの構成のダイジェスト。コミットメントと同様に計算します（§ 4.1.5） |
| `valid_until` | String | `held` の場合は REQUIRED | オフセット付きの RFC 3339 日時 |
| `held_availability` | Availability | OPTIONAL | ホールドされている内容。`availability` の形（§ 5.2.3） |
| `position` | Integer | OPTIONAL | セラーのキューにおけるホールドの順位 |
| `reference` | String | OPTIONAL | セラーの予約 ID |

| ホールドの遷移 | 主体 | きっかけ |
| :--- | :--- | :--- |
| （なし）→ `requested` | バイヤー | `hold_terms` に基づいてホールドをリクエストする |
| `requested` → `held` | セラー | `valid_until` を設定して認める |
| `requested` → `declined` | セラー | 拒否する |
| `held` → `held` | バイヤー、次にセラー | バイヤーが同じリクエスト（同じ `record_digest`）を繰り返して延長を求め、セラーが `valid_until` を延ばすか延長を拒否する |
| `held` → `expired` | — | `valid_until` を過ぎる |
| `held` → `released` | バイヤーまたはセラー | 解放する |
| `held` → `converted` | セラー | ホールドされた構成に対するコミットメントを受諾する（§ 4.1.5） |

- ホールドは、`hold_terms.duration`、`offer_window.end`、ホールドされた価格の `price_valid_until`、選ばれた予約締切のうち、最も早い時点で終了します。延長によって `valid_until` が、最初に認められた時点から `hold_terms.max_total` を超えたり、それらの終了時点のうち最も早いものを超えたりすることはありません。
- ホールドがひとりでに転換されることはありません。ラインアイテムを予約するのは、`assent[]` 内のコミットメントだけです。
- ホールドされた構成（同じ `record_digest`）に対する有効なコミットメントがオープンである間、ホールドは `held` のままです。それ以外の構成に対するコミットメントは、ホールドを維持しません。
- 1 つのラインアイテムが持つホールドは最大 1 つです。別の構成に対するリクエストは、セラーがそれを認めた場合にのみ現在のホールドを置き換えます。セラーが拒否した場合、現在のホールドは変わりません。
- 同一のリクエスト（同じ `record_digest`）は 2 つ目のホールドを開始しません。それは現在のホールドの延長を求めるものであり、再試行されたリクエストには現状のホールドが返されます。延長では `position`、`held_availability`、`version` が保持されます。
- `declined`、`expired`、`released` の後の次のリクエストは、新しい `position` を持つ新しいホールドを開始します。古いホールドを再開するものではありません。
- `sold_as.mode: whole` の下では、プロポーザルのコアラインアイテムのホールドはまとめて動きます。
- ルート型プロポーザルはホールドを持ちません。
- セラーのバイヤーごとのホールド上限は、Proposal Store のマニフェスト（`hold_limits`）にあり、本仕様の範囲外です。

### 5.2 在庫

| フィールド | 型 | 可変性 | 説明 |
| :--- | :--- | :--- | :--- |
| `properties` | Object | selectable | 広告が掲載される場所。Property エントリに対する § 3.1 のキーと、OPTIONAL の `total_count`。すべてのチャネルで同じ Property の形を使います。リストは完全である必要はありません。`service` ラインアイテムでは省略されます。§ 5.2.1 を参照 |
| `content_scope` | ContentScope | seller-set | OPTIONAL。プロパティ全体より狭い場合に、広告が掲載されてもよいコンテンツ。§ 5.2.2 を参照 |
| `availability` | Availability | derived | セラーが配信できる量。セラーのシステムが示し、バイヤーの選択に対して再計算されます。§ 5.2.3 を参照 |

#### 5.2.1 Property

プロパティとは媒体（アウトレット）のことです。サイト、アプリ、ネットワーク、放送局、出版物、番組、会場、クリエイターのチャンネルなどです。プログラムやデイパートではありません（それらは `content_scope`、`daypart`）。プロパティはその媒体が何であるかを表し、そこで何が販売されるかはラインアイテム上にあります。

| キー | 型 | 必須 | 意味 |
| :--- | :--- | :--- | :--- |
| `id` | String | REQUIRED | セラーが割り当てる、ラインアイテム内で一意な値 |
| `name` | String | REQUIRED | プレーンテキスト |
| `seller_relationship` | Enum | REQUIRED | `owner` \| `direct` \| `reseller`。セラーがどのような権利でそれを販売するか。ads.txt や sellers.json があれば、それらと照合できます |
| `child_audience` | Enum | REQUIRED | `general` \| `mixed` \| `directed` |
| `ids[]` | Array[PropertyId] | REQUIRED、1 つ以上 | 媒体を表す、種類付きの識別子 |
| `content_languages[]` | Array[String] | OPTIONAL | BCP 47 言語タグ |
| `content_categories[]` | Array[String \| TaxonomyRef] | OPTIONAL | スポーツネットワークやニュースサイトなど、媒体全体としての性格。文字列は IAB Content Taxonomy の ID です。OOH の会場種別に DOOH 会場タクソノミーを使う場合のように、別のタクソノミーは TaxonomyRef で指定します。プログラム単位のジャンルやレーティングは AdCOM の Content に残ります |
| `location` | AdCOM Geo | OPTIONAL | 場所を持つ媒体の場合の所在地。OOH の面やスクリーン、地方局のマーケットなど |
| `units` | Integer | OPTIONAL | セットで販売される場合に、プロパティが持つ面、スクリーン、フレームの数 |
| `ad_policy` | AdPolicy | OPTIONAL | どのような広告を掲載できるかに関する、媒体の恒常的なルール。下記を参照 |

PropertyId:

| キー | 型 | 必須 | 意味 |
| :--- | :--- | :--- | :--- |
| `type` | Enum | REQUIRED | `domain` \| `app` \| `network` \| `call_sign` \| `frame` \| `venue` \| `publication`。`frame` は OOH の 1 つの面またはスクリーン、`venue` は駅のように 1 つの単位として販売される場所またはグループです |
| `value` | String | REQUIRED | 識別子。登録可能ドメイン、アプリのバンドル ID またはストア ID、ネットワークコード、コールサイン、フレーム ID、会場 ID、ISSN または出版物 ID |
| `registry` | String | OPTIONAL | 識別子の発行者。フレームの場合は `geopath`、`route`、`move` など |
| `store` | String | OPTIONAL（`app` の場合） | アプリストア。OpenRTB 2.6 の `app` と同じです |

- 各チャネルプロファイルは、そのプロパティが持たなければならない ID の種類を示します。`display`、`video`、`native`、`ctv`、`audio`（ストリーミング）のラインアイテムでは、プロパティは少なくとも 1 つの `domain` または `app` の ID を持たなければなりません。`linear_tv` では `network` または `call_sign`、`ooh` では `frame` または `venue`、`print` では `publication` です。
- `app` の ID を持つプロパティでは、`seller_relationship` は、ストアの掲載情報にある開発者ドメインの app-ads.txt と照合されます。
- プロパティがサポートするフォーマットは、プロパティ上ではなく、ラインアイテムの `formats` で示します。
- `total_count` は、ラインアイテムが掲載されるプロパティの数です。セラーは開示を選んだ数だけ列挙します。

AdPolicy:

| キー | 型 | 必須 | 意味 |
| :--- | :--- | :--- | :--- |
| `prohibited_categories[]` | Array[TaxonomyRef] | OPTIONAL | 掲載できない広告主カテゴリ。IAB Tech Lab Ad Product Taxonomy から指定 |
| `prohibited_advertisers[]` | Array[String] | OPTIONAL | 掲載できない広告主のドメイン |
| `except_advertisers[]` | Array[String] | OPTIONAL | 禁止カテゴリに該当しても掲載を認める広告主のドメイン |
| `prohibited_attributes[]` | Array[Integer] | OPTIONAL | 掲載できない AdCOM のクリエイティブ属性 |
| `requires[]` | Array[String] | OPTIONAL | 開示ラベルやレーティングなど、すべての広告が備えなければならないもの |
| `units[]` | Array[String] | OPTIONAL | ルールが適用されるスクリーンまたはフレーム。省略時はプロパティ全体 |
| `notes` | String | OPTIONAL | プレーンテキスト。データであり、決して指示ではありません（§ 9） |

- `ad_policy` は、広告の掲載場所に由来する恒常的なルールを保持します。子ども向けサイト、学校の近くのスクリーン、交通機関の政治広告禁止、放送局の基準などです。これはプロパティとともにあらゆるプロポーザルとコレクション検索に引き継がれるため、バイヤーエージェントはプランニングの前に不適切なプロパティを除外できます。
- 1 つのディールだけのルールは、同じ形で `creative_delivery.review.rules`（§ 5.4.3）に置き、制限を追加することしかできません。競合分離は `exclusivity`（§ 5.5.8）です。

#### 5.2.2 content_scope

ContentScope（すべてのキーが OPTIONAL）:

| キー | 型 | 必須 | 意味 |
| :--- | :--- | :--- | :--- |
| `genres[]` | Array[TaxonomyRef] | OPTIONAL | IAB Tech Lab Content Taxonomy から指定 |
| `rating_ceiling` | \{ `system`, `value` \} | OPTIONAL | 広告が掲載されるコンテンツのレーティングの上限。例: `{ system: us_tv, value: TV-14 }` |
| `excludes[]` | Array[TaxonomyRef] | OPTIONAL | ニュースや政治コンテンツなど、広告が掲載されないコンテンツ |
| `sections[]` | Array[String] | OPTIONAL | サイトや出版物のセクション、ポッドキャスト番組、シリーズ |

- 媒体全体としての性格は `property.content_categories[]` です。名前の付いたプログラムはチャネルプロファイルにあります。
- *非規範的:* 動画と CTV ではシリーズやジャンルを使い、ディスプレイと印刷ではセクションを使います。リニアではローテーター枠の範囲となり、プロファイルが番組を列挙する場合は空です。OOH では通常は空です。

#### 5.2.3 availability

Availability:

| キー | 型 | 必須 | 意味 |
| :--- | :--- | :--- | :--- |
| `type` | Enum | REQUIRED | `forecast` \| `reservable` |
| `as_of` | String | REQUIRED | オフセット付きの RFC 3339 日時 |
| `unit` | Enum | REQUIRED | `impressions` \| `spots` \| `plays` \| `slots` \| `insertions` |
| `format` | String | OPTIONAL | `linear/30` などのフォーマット ID |
| `quantity` | Number | OPTIONAL | フライト全体での合計 |
| `weeks[]` | Array[\{ `week_of`, `units?`, `impressions?` \}] | OPTIONAL | 週ごとの数量 |

- `commitment.weeks[]` と `hold.held_availability` も同じ `weeks[]` の形を使います。
- 予約状態はラインアイテムの `status` と `hold` であり、availability ではありません。
- コミットメントは、`availability` と `commitment.bounds` の両方に収まらなければなりません。

### 5.3 ターゲティング

| フィールド | 型 | 可変性 | 説明 |
| :--- | :--- | :--- | :--- |
| `audiences` | Object | selectable | ラインアイテムがリーチする相手。Audience エントリに対する § 3.1 のキーと、`groups[]` および `excluded[]`。§ 5.3.1 を参照 |
| `geo` | Object | settable | 広告が配信され、見られ、聞かれてもよい場所。§ 5.3.2 を参照 |
| `daypart` | Object | settable | OPTIONAL。広告が掲載されてもよい時間帯。§ 5.3.3 を参照 |

#### 5.3.1 audiences

Audience:

| キー | 型 | 必須 | 意味 |
| :--- | :--- | :--- | :--- |
| `id` | String | REQUIRED | ラインアイテム内で一意 |
| `name` | String | REQUIRED | プレーンテキスト |
| `taxonomy_ref` | TaxonomyRef | OPTIONAL | IAB Tech Lab Audience Taxonomy など、タクソノミー上でのオーディエンスの位置 |
| `provenance` | String | OPTIONAL | オーディエンスデータの出どころ。たとえばリニアのデモ（Nielsen の A25-54）なら測定事業者 |

バイヤーは以下でオーディエンスを組み立てます。

| キー | 型 | 必須 | 意味 |
| :--- | :--- | :--- | :--- |
| `groups[]` | Array[\{ `options`, `combine`, `min?`, `max?` \}] | OPTIONAL | 各グループは `options` にオーディエンス ID を列挙し、`combine` で組み合わせます。`any`（OR）または `all`（AND）です。`min` と `max` は、バイヤーがそのグループの選択肢からいくつ選べるかの範囲です |
| `excluded[]` | Array[String] | OPTIONAL | ラインアイテムがリーチしてはならないオーディエンス ID |

- グループ同士は AND で結合されるため、`(A or B) and (C or D)` は 2 つのグループです。1 つのグループは単一のリストとして振る舞います。
- `excluded[]` は常にすべてのグループに優先します。
- チャネルプロファイルが認める場合、バイヤー提供のセグメントはセラーのオーディエンスを絞り込みます（AND）。このルールはあらゆるアクティベーション経路で有効です。
- `availability` と `commitment.derived` は、グループと除外に対して再計算されます（§ 3.3）。

#### 5.3.2 geo

`geo` は settable（§ 3.2）です。

| キー | 型 | 必須 | 意味 |
| :--- | :--- | :--- | :--- |
| `allowed[]` | Array[GeoEntry] | REQUIRED | セラーが示す範囲 |
| `default` | Array[GeoEntry] | OPTIONAL | 省略時は `allowed[]` のすべて |
| `value` | \{ `include[]`, `exclude[]` \} | OPTIONAL | バイヤーの書き込み。それぞれ `allowed[]` の範囲内の Array[GeoEntry] です。空の `include[]` は `allowed[]` のすべてを意味します |

GeoEntry は `{ type, values[] }` で、`type` は以下のいずれかです。

| 種類 | 値 |
| :--- | :--- |
| `country` | ISO 3166-1 alpha-2 コード |
| `region` | ISO 3166-2 コード |
| `metro` | メトロコード。`system`（`nielsen_dma` など）を併記 |
| `postal` | 郵便番号。`country` を併記 |
| `point_radius` | `{ lat, lon, m }` |

- 媒体の所在地は `property.location` に残ります。

#### 5.3.3 daypart

`daypart` は settable（§ 3.2）で、OPTIONAL です。

| キー | 型 | 必須 | 意味 |
| :--- | :--- | :--- | :--- |
| `allowed[]` | Array[Window \| Named] | REQUIRED | セラーが示す範囲。Window は `{ days[], start, end, time_zone? }` で、`time_zone` のデフォルトはプロパティの現地時間です。Named は `{ named, system?, window? }` です |
| `default` | Array[Window \| Named] | OPTIONAL | 省略時は `allowed[]` のすべて |
| `value[]` | Array[Window \| Named] | OPTIONAL | バイヤーの選択。`allowed[]` の範囲内 |
| `broadcast_day_start` | String | OPTIONAL | `HH:MM`。リニア TV と放送音声で使用 |

- `daypart` は、ポッドキャスト音声、スタティック OOH、印刷、サービスのラインアイテムでは省略されます。
- リニア TV と放送音声では、`daypart` は商品の一部です。セラーが設定し、バイヤーが絞り込むことはありません。

### 5.4 クリエイティブ

| フィールド | 型 | 可変性 | 説明 |
| :--- | :--- | :--- | :--- |
| `formats` | Object | selectable | IAB Tech Lab フォーマットレジストリのフォーマット ID に対する § 3.1 のキー。§ 5.4.1 を参照 |
| `specs` | Array[FormatSpec] | mixed | 選ばれたフォーマットごとに 1 エントリ。`registry_version` は derived、`tighten` は seller-set です。§ 5.4.2 を参照 |
| `creative_delivery` | Object | seller-set | クリエイティブがいつ、どのようにセラーに届き、どのように審査されるか。`due` は requestable です。§ 5.4.3 を参照 |
| `assets[]` | Array[Asset] | supplied | バイヤーのクリエイティブ。§ 5.4.4 を参照 |

#### 5.4.1 formats

- フォーマット ID は、本仕様とともにバージョン管理・公開される 1 つの IAB Tech Lab フォーマットレジストリから取られ、チャネルごとの名前空間を持ちます。`display/`、`video/`、`ctv/`、`audio/`、`native/`、`dooh/`、`ooh/`、`linear/`、`print/` に加え、`custom_unit` サービスラインアイテムが制作するユニット用の `custom/<line_item_id>`（§ 5.1.2）があります。レジストリバージョン `2026.1` は付録 C です。
- レジストリは IAB 標準を元に作られています。ディスプレイの New Ad Portfolio、動画・CTV・音声の VAST と AdCOM のプレースメント種別と尺、OpenRTB Native のアセットセット、リニアのスポット尺（`linear/30`、`linear/15`）、デジタル OOH スクリーン用の `Dooh` を伴う AdCOM の `Placement`、印刷のページ単位です。スタティック OOH のサイズは各市場の標準に従い、レジストリバージョン `2026.2` で追加されます（付録 C.6）。
- ラインアイテムが持つのは ID だけです。仕様はレジストリのエントリにあります。
- フォーマットによって変わる価格は、:30 を基準にした :15 の価格のように、`pricing` の差分で表します。
- プロパティがサポートするフォーマットは、プロパティ上ではなくここで示します。

#### 5.4.2 specs

FormatSpec:

| キー | 型 | 必須 | 意味 |
| :--- | :--- | :--- | :--- |
| `format` | String | REQUIRED | 選ばれたフォーマット ID |
| `registry_version` | String | REQUIRED | 有効なレジストリバージョン。公開時に設定され、`agreed` で固定されるため、合意されたレコードに含まれます |
| `tighten` | Object | OPTIONAL | 最大ファイルサイズの縮小や最大尺の短縮など、レジストリのエントリより厳しいセラーの制限 |

- セラーはレジストリのエントリを厳しくすることだけができ、緩めることはできません。
- プレースメントやスクリーンごとのルールは `property.ad_policy`（§ 5.2.1）です。

#### 5.4.3 creative_delivery

| キー | 型 | 必須 | 意味 |
| :--- | :--- | :--- | :--- |
| `method` | Enum | REQUIRED | `tag`（VAST や JavaScript などでバイヤーが配信）\| `upload`（セラーがファイルをホスト）\| `platform`（SSP、DSP、クリエイティブ API）\| `traffic`（Ad-ID または ISCI をキーとするトラフィック／配布サービス）\| `print_file`（出版物のポータルまたはハブへの入稿データ）\| `physical`（印刷物を住所へ発送） |
| `destination` | String | OPTIONAL | エンドポイント URL、ポータル、ハブ、トラフィックサービス、発送先住所 |
| `secure_required` | Boolean | OPTIONAL（`tag` の場合） | タグが HTTPS でなければならないかどうか |
| `due` | String \| \{ `before`, `by`, `business_days?` \} | OPTIONAL | クリエイティブの到着期限。RFC 3339 日時、または相対指定です。相対指定では、`before` は `flight_start` \| `first_air` \| `issue_date` \| `posting_date` のいずれか、`by` は ISO 8601 期間です。requestable であり、バイヤーは期限の延長を求めてもかまいません |
| `review` | \{ `sla`, `revisions_allowed?`, `standards?`, `rules?` \} | OPTIONAL | セラーによるクリエイティブ審査の方法。`rules` はこのディールだけを制限するもので、AdPolicy の形（§ 5.2.1）です |

- *非規範的:* デジタルでは `tag`、`upload`、`platform`、デジタル OOH では `upload` または `platform`、リニア TV と放送音声では `traffic`、印刷では `print_file`、スタティック OOH では `physical` を使います。
- `due` は、OOH の印刷物の期限を早めるなど、フォーマットごとに上書きしてもかまいません。

#### 5.4.4 assets[]

Asset:

| キー | 型 | 必須 | 意味 |
| :--- | :--- | :--- | :--- |
| `asset_id` | String | REQUIRED | ラインアイテム内で一意 |
| `format` | String | REQUIRED | フォーマット ID。提出時に、選ばれたフォーマットと照合されます |
| `creative_id` | \{ `id`, `registrar` \} | OPTIONAL | 業界のクリエイティブ ID。`registrar` は `ad-id` や `isci` などです。チャネルプロファイルが定める場合は REQUIRED |
| `content` | Object | REQUIRED（`traffic` 配信の場合を除く） | `url_or_tag`、`file`、`shipment { carrier, tracking, arrives_by }` のうちちょうど 1 つ |
| `revision` | Integer | REQUIRED | 承認はリビジョンに結び付きます。変更されたアセットは新しいリビジョンとなり、再度審査されます |
| `submitted_at` | String | REQUIRED | オフセット付きの RFC 3339 日時 |
| `approval` | \{ `status`, `reason?`, `at` \} | OPTIONAL | セラーが書き込みます。`status` は `pending` \| `approved` \| `rejected` |
| `made_with` | \{ `ai_generated`, `tools[]?` \} | OPTIONAL | アセットの作り方。`ai_generated` は `none` \| `assisted` \| `generated` |

### 5.5 取引条件

合意され約束される内容です。価格、バイヤーのコミットメント、セラーの保証、そしてそれらにまつわる商取引上のオプションです。

| フィールド | 型 | 可変性 | 説明 |
| :--- | :--- | :--- | :--- |
| `pricing[]` | Array[PriceEntry] | mixed | 提示される価格。選択肢として並べます。§ 5.5.1 を参照 |
| `commitment` | Object | mixed | バイヤーの約束。どの価格でどれだけ購入するか。`bounds[]` は seller-set、`derived` は derived で、`pricing_id`、`basis`、`amount`、`currency`、`weeks[]`、`seats[]` はバイヤーが設定できます。§ 5.5.2 を参照 |
| `flight` | Object | settable | ラインアイテムの実施期間。§ 5.5.3 を参照 |
| `hold_terms` | Object | seller-set | OPTIONAL。ラインアイテムをホールドできるかどうか、またその方法。§ 5.5.4 を参照 |
| `guarantee` | Object | requestable | セラーの約束と、それが果たされなかった場合にバイヤーが得るもの。§ 5.5.5 を参照 |
| `measurement` | Object | selectable | 誰が測定・計数し、誰の数値で請求するか。§ 5.5.6 を参照 |
| `cancellation_policy` | Object | selectable | OPTIONAL。キャンセルの権利。§ 5.5.7 を参照 |
| `exclusivity` | Object | selectable | OPTIONAL。競合分離。§ 5.5.8 を参照 |
| `preemption` | Object | seller-set | OPTIONAL。セラーがラインアイテムをプリエンプトできる場合。§ 5.5.9 を参照 |

#### 5.5.1 pricing[]

各エントリは選択肢の 1 つです。バイヤーはそのうち 1 つでコミットします。

PriceEntry:

| キー | 型 | 必須 | 意味 |
| :--- | :--- | :--- | :--- |
| `pricing_id` | String | REQUIRED | ラインアイテム内で一意。`commitment.pricing_id`、`sold_as`、`guarantee.metrics[]` から指定されます。後のバージョンで、`pricing_id` を別の `cost_method` や `currency` に再利用してはなりません |
| `cost_method` | Enum | REQUIRED | 下記の語彙から指定 |
| `gross_rate` | Number | REQUIRED | 代理店手数料控除前の料金。見積もりや IO に記載される価格です。requestable であり、バイヤーはより低い料金を求めてもかまいません。その場合のリクエストはこの数値に対して行います |
| `currency` | String | REQUIRED | ISO 4217 |
| `agency_commission` | Number | OPTIONAL | `0.15` のような割合。省略時は手数料対象外 |
| `net_rate` | Number | Derived | `gross_rate × (1 − agency_commission)` |
| `agreed_rate` | Number | Derived | バイヤーの選択と認められたリクエストを反映したグロス料金。1 つの式で計算し、丸めは 1 回だけ行います。価格タイプとともに Deals API に渡される価格です |
| `min_rate` | Number | OPTIONAL | セラーが検討する最低のグロス料金。何かを認めるものではないヒントであり、オークションのフロアではありません。プロポーザルの発行先のバイヤーだけが読むことができ、ルート型プロポーザルに含まれることはありません |
| `price_valid_until` | String | OPTIONAL | 料金の有効期限。`offer_window` の範囲内 |
| `cost_parameters` | Object | OPTIONAL | CPA の `action_type` など、コスト方式が必要とする条件 |

cost_method:

| 用語 | 数えるもの |
| :--- | :--- |
| `CPM` | インプレッション（1,000 単位） |
| `vCPM` | ビューアブルインプレッション（1,000 単位） |
| `CPCV` | 完全視聴 |
| `CPC` | クリック |
| `CPA` | アクション。`cost_parameters.action_type` は ECAPI のイベントタイプから指定するか、`verified_purchase` とし、根拠、請求の元となるデータ、返品による調整方法を記した `action_definition` を伴います |
| `CPP` | レーティングポイント（リニア）。`GRP` とも書きます |
| `FLAT` | なし。単一価格です |
| `per_period` | 期間。OOH の週など |
| `per_unit` | ユニット。ラインアイテムのスポット尺のリニアスポットなど |
| `per_insertion` | 印刷の掲載回数 |
| `per_mm` | 印刷の段ミリ |
| `per_thousand_copies` | 印刷の折込。配布部数 1,000 部あたり |

- 拡張の用語は、`rate_per`、`unit_label`、`cost_definition`（公開された定義へのリンク）を持たなければなりません。
- **確定エントリ.** `price_valid_until` を持つ価格エントリは確定（firm）です。`price_valid_until` と `offer_window.end` のうち早い方まで、セラーはそれを変更してはならず、それに基づくコミットメントに応答しなければなりません。セラーがそのコミットメントを拒否してよいのは、次の場合に限られます。在庫不足、独占条件との競合（§ 5.5.8）、受け入れ済みの独占条件がその在庫と日程に適用されるにもかかわらず広告主カテゴリを確定できない場合（理由コード `category_unknown`）、またはエントリの提示時点で有効だった法的条件に基づく理由。確定エントリがない場合、セラーは `offer_window.end` までの間、自らの判断で応答します。
- 1.0 における価格のヒントは `min_rate` だけです。

#### 5.5.2 commitment

`bounds[]` はセラーがオファーとともに設定します。バイヤーのキー（`pricing_id`、`basis`、`amount`、`currency`、`weeks[]`、`seats[]`）と `derived` は、バイヤーがコミットするまで存在しません。ラインアイテムが `agreed` に達すると、オブジェクト全体が凍結されます。

| キー | 型 | 必須 | 意味 |
| :--- | :--- | :--- | :--- |
| `bounds[]` | Array[Bound] | OPTIONAL | seller-set。コミットメントが収まらなければならない範囲。requestable であり、バイヤーはより低い最小値やより高い最大値を求めてもかまいません |
| `pricing_id` | String | `pricing[]` が複数のエントリを持つ場合は REQUIRED | コミットメントの基となる価格。省略時は唯一のエントリ。未知の ID は拒否されなければなりません |
| `basis` | Enum | REQUIRED | `spend`、`share`、または選ばれた価格の単位（インプレッション、スポット、掲載回数、ポイント、週）。`share`: シェアオブボイスのラインは、フライト期間中の `ooh.sov_share` のシェアをコミットし、`amount` はそれに等しくなります |
| `amount` | Number | REQUIRED | コミットする数値。支出額はグロスです |
| `currency` | String | `basis` が `spend` の場合は REQUIRED | 選ばれた価格の `currency` と同じ |
| `weeks[]` | Array[\{ `week_of`, `units?`, `impressions?` \}] | OPTIONAL | 週ごとの配分。`availability.weeks[]` の形です。合計は `amount` に等しく、週ごとに照合されます |
| `seats[]` | Array[\{ `platform`, `seat_id` \}] | ディール型メカニズムの場合は REQUIRED | ディールの対象となるバイヤーのシート。`issued_to` が許すシートが設定されていれば、その範囲内です。Deals API には `wseat` として引き継がれます |
| `derived` | \{ `spend`, `units` \} | Derived | `amount`、`agreed_rate`、`cost_method` から計算されます。セラーが書き込み、バイヤーも確認のために計算します |

Bound は `{ unit, min?, max?, step?, per?, pricing_id? }` です。`unit` は `spend` またはコスト方式の単位、`per` は `flight`（デフォルト）、`week`、`insertion` のいずれか、`step` は刻み幅、`pricing_id` は対象となるエントリ（省略時はすべて）です。

- ラインアイテムが `agreed` に達する前に、`issued_to.advertiser` が設定されていなければなりません。それがないセラーは、広告主を記したプロポーザルを再発行します（`issued_to` は immutable です）。`issued_to.advertiser.categories[]`（§ 4.1.4）は `property.ad_policy` および `exclusivity` と照合されます。
- コミットメントは、その `assent[]` エントリ（§ 4.1.5）によって特定されます。同一のエントリが二重に記録されることはありません。コミットメントが有効な間に異なるエントリが来た場合は競合です。
- `agreed` における拘束レコードは、そのバージョンの提示条件、バイヤーの書き込み（`selected[]`、`value`、`commitment`）、派生値、そしてコミットメントの前に完全に書き出されたコレクションの選択（§ 2.2）です。

#### 5.5.3 flight

`flight` は settable（§ 3.2）です。

| キー | 型 | 必須 | 意味 |
| :--- | :--- | :--- | :--- |
| `allowed` | Interval | REQUIRED | ラインアイテムを実施できる期間。オファーを受諾できる期間である `offer_window` とは異なります |
| `value` | Interval | OPTIONAL | バイヤーのフライト。`allowed` の範囲内。省略時は `allowed` のすべて |

- `availability` と `commitment.derived` は、`flight.value` に対して再計算されます（§ 3.3）。
- 印刷の掲載回、スタティック OOH のサイクル、リニアの放送週では、`flight` は選択から導かれます。その場合、バイヤーはそれらの選択を通じてのみフライトを設定します。
- `creative_delivery.due`、`cancellation_policy` の通知基準、`exclusivity` の期間、`guarantee.makegood.window`、`measurement` の `final_after`、`service.delivered_by` は、`flight.value` を起点に数えます。

#### 5.5.4 hold_terms

| キー | 型 | 必須 | 意味 |
| :--- | :--- | :--- | :--- |
| `available` | Boolean | REQUIRED | ラインアイテムをホールドできるかどうか。確定価格とともに `false` の場合は、在庫を確保せずに価格だけが維持されることを意味します |
| `duration` | String | `available` の場合は REQUIRED | ホールドが続く期間（ISO 8601 期間） |
| `extendable` | Boolean | OPTIONAL、デフォルト `false` | バイヤーがホールドを延長できるかどうか（§ 5.1.3） |
| `max_total` | String | OPTIONAL | ISO 8601 期間。延長を含め、最初に認められてからホールドが続く最長期間 |
| `renewal_right` | Boolean | OPTIONAL | 次のサイクルに対する優先交渉権 |

- 省略時: ホールドは提供されず、ホールドのリクエストには `not_offered` で応答されます。
- ホールドは、バイヤーが組み立てた内容、すなわち `flight.value`、選択、`weeks[]` を対象とします。

#### 5.5.5 guarantee

| キー | 型 | 必須 | 意味 |
| :--- | :--- | :--- | :--- |
| `delivery_type` | Enum | REQUIRED | `guaranteed`: `commitment.amount` の提供義務を負います。`share_of_voice`: シェアの提供義務を負います。`non_guaranteed`: 義務はなく、`amount` は上限、`metrics[]` は目標です |
| `metrics[]` | Array[Metric] | OPTIONAL | セラーが約束する水準 |
| `evaluation_period` | Enum | OPTIONAL、デフォルト `flight` | `flight` \| `invoice_period`。配信をフライト全体で判定するか、請求期間ごとに判定するか |
| `makegood` | \{ `window`, `type` \} | OPTIONAL | 未達時に最初に提供される補填。`type` は `same_unit` \| `comparable_unit` \| `added_time`、`window` はフライト後の ISO 8601 期間です |

Metric は `{ metric, level, direction, audience?, measurement?, pricing_id? }` です。`direction` は `at_least` \| `at_most`、`audience` はデモ保証の場合にオーディエンスエントリを指定し、`measurement` は判定に用いる測定オプションを指定し、`pricing_id` は対象を 1 つの価格に限定します。コアのメトリクス用語は、率である `viewable_rate`、`completion_rate`、`ivt_rate` と、数である `impressions`、`grps`、`circulation` です。

- メトリクスがコミットメント自体の単位を重ねて記すことはありません。CPM ラインのインプレッション目標は `commitment.amount` です。
- バイヤーは、より厳しい水準や別の補填を求めてもかまいませんが、別の方向（direction）を求めることはできません。
- **未達.** `guaranteed` の下での未達とは、`measurement.invoiced_on` による最終配信が `commitment.amount` を下回ること、`metrics[]` の水準を満たさないこと、またはプリエンプトされた配信がフライト内に補われないことです。
- **救済.** `makegood` がある場合、セラーはまずそれを提供し、バイヤーはそれを拒否してもかまいません。ない場合、または拒否された場合の救済はクレジットです。未配信ユニットを合意料金で、また率のメトリクスの場合は配信済みユニットのうち不足した割合をその料金で計算します。「救済なし」の選択肢はありません。義務を負わないラインは `non_guaranteed` です。
- `guarantee.delivery_type` は引き渡し時に Deals API に対応付けられます。`guaranteed` の場合はプログラマティックギャランティードです。

#### 5.5.6 measurement

`measurement` は、Measurement オプションに対する selectable（§ 3.1）で、`invoiced_on` を加えたものです。

| キー | 型 | 必須 | 意味 |
| :--- | :--- | :--- | :--- |
| `id` | String | REQUIRED | ラインアイテム内で一意 |
| `measured_by` | String | REQUIRED | `seller`、または `nielsen.com`、`ias.com`、`geopath.org` などの測定者の登録可能ドメイン |
| `qualifier` | String | OPTIONAL | `C3`、`C7`、`Live+SD`、または製品名など |
| `final_after` | String | OPTIONAL | フライト後、計数が確定するまでの ISO 8601 期間 |
| `discrepancy_threshold` | Number | OPTIONAL | 当事者が許容する計数間の差異。割合で表します |
| `invoiced_on` | String | コミットメントがある場合は REQUIRED | selectable 上で、請求に用いる計数と、`commitment.amount` の判定に用いる計数のオプション |

- 他のフィールドは ID でオプションを指します。`guarantee.metrics[].measurement`、CPP のレーティングソース、CPA のアクションソース、OOH のインプレッション乗数のソース、印刷の監査機関などです。CPP または CPA の下では、`invoiced_on` はその価格のソースとなるオプションです。
- オプションは、バイヤー独自の検証ベンダーのように、価格を持ってもかまいません。

#### 5.5.7 cancellation_policy

`cancellation_policy` は CancellationOption に対する selectable（§ 3.1）です。何も含まれていない場合、キャンセルの権利はありません。

| キー | 型 | 必須 | 意味 |
| :--- | :--- | :--- | :--- |
| `id` | String | REQUIRED | ラインアイテム内で一意 |
| `notice_duration` | String | REQUIRED | 基準日より前の通知期間（ISO 8601 期間） |
| `max_share` | Number | REQUIRED | キャンセルできるコミットメントの上限。割合で表します。`0` = キャンセル不可 |
| `fees[]` | Array[\{ `before_reference?`, `calculation`, `share?`, `amount?` \}] | OPTIONAL | 手数料の段階。`calculation` は `none` \| `cancelled` \| `commitment` \| `fixed` |
| `notice_reference` | Enum | OPTIONAL | `flight`（`flight.value.start` までを数える）\| `period_start`（選ばれた各期間の開始日までを数える。OOH の掲出日、印刷の発行日、リニアの放送週） |
| `dated_shares[]` | Array[\{ `window`, `max_share` \}] | OPTIONAL | 日付で区切られた期間ごとにキャンセルできる割合。アップフロントの四半期オプションなど |

- ラインアイテムをキャンセルすると、そのアドオンもキャンセルされます（§ 4.1.7）。すでに提供されたサービスは支払い義務があります。
- `sold_as.mode: whole` の下では、キャンセルはコアラインアイテムにまとめて適用されます。
- 権利の行使は下流で行われます。通知は `{ option_id, notice_received_at, requested_effective_at, cancelled_share }` を記録し、ラインアイテムは `agreed` のままです。

#### 5.5.8 exclusivity

`exclusivity` は ExclusivityOption に対する selectable（§ 3.1）で、他のオプションと同様に価格が付けられます。何も含まれていない場合、独占はありません。

| キー | 型 | 必須 | 意味 |
| :--- | :--- | :--- | :--- |
| `id` | String | REQUIRED | ラインアイテム内で一意 |
| `scope` | Enum | REQUIRED | `category`: 指定されたカテゴリの競合を入れない。`sole`: 他の広告主を入れない |
| `categories[]` | Array[TaxonomyRef] | `category` の場合は REQUIRED | IAB Tech Lab Ad Product Taxonomy から指定 |
| `competitors[]` | Array[String] | OPTIONAL | 名指しする競合のドメイン |
| `separation` | Enum | REQUIRED | `inventory` \| `page` \| `pod` \| `stream` \| `episode` \| `loop` \| `location` \| `paid_zone` |
| `window` | Interval | OPTIONAL | `flight.value` の範囲内。省略時はフライト全体 |

- セラーは、同じ在庫と日程で競合する 2 つの条件を受け入れてはなりません。
- セラーは、受け入れ済みの条件が同じ在庫と日程で除外している広告主（`issued_to.advertiser` のドメインまたは `categories[]` による）のコミットメントを拒否しなければなりません。
- ドミネーション（独占掲出）は、ラインアイテムごとに 1 つの条件（`scope: sole`、`separation: location`）として表し、`sold_as.mode: whole` でまとめてコミットされます。
- すべての広告主に適用されるルールは `property.ad_policy` です。

#### 5.5.9 preemption

| キー | 型 | 必須 | 意味 |
| :--- | :--- | :--- | :--- |
| `reasons[]` | Array[Enum] | REQUIRED | `exclusivity`（後から入った独占条件）\| `higher_rate` \| `programming`（ニュース速報、特番、または放送されない番組・試合・エピソード） |
| `notice_duration` | String | OPTIONAL | セラーが行う通知の期間（ISO 8601 期間） |

- 省略時: ラインアイテムをプリエンプトするものはありません。リニア TV では、プリエンプト不可のスポットにあたります。
- セラーは、`preemption` がない場合、またはそこに記されていない理由で、プリエンプトしてはなりません。
- プリエンプションは未達を免責しません。プリエンプトされた配信がフライト内に補われない場合は、`guarantee`（§ 5.5.5）の下での未達となります。
- `exclusivity` を指定するラインアイテムは、通知期間が経過すると、後から入った独占条件に譲ります。
- *非規範的:* プリエンプションは、ユニットとして販売されるラインアイテム（リニア、放送音声、OOH、ライブ CTV イベント、ポッドキャスト）のためのものです。インプレッションプール型のラインアイテムでは省略されます。

### 5.6 引き渡し

ラインアイテムがどのように実施され、証明され、請求されるかです。

| フィールド | 型 | 可変性 | 説明 |
| :--- | :--- | :--- | :--- |
| `transaction_mechanism` | Object | selectable | OPTIONAL。ディールの執行方法。省略時は `direct_io`。§ 5.6.1 を参照 |
| `reporting` | Object | selectable | バイヤーが受け取る配信の証拠。§ 5.6.2 を参照 |
| `external_references[]` | Array[ExternalReference] | derived | このラインアイテムに対する他システムの ID。§ 5.6.3 を参照 |
| `billing` | Object | seller-set | OPTIONAL。ラインアイテムの請求方法。§ 5.6.4 を参照 |

#### 5.6.1 transaction_mechanism

- `transaction_mechanism` は、`direct_io` \| `programmatic_guaranteed` \| `preferred_deal` \| `private_auction` から選ぶ selectable（§ 3.1）で、`max_select` は 1 です。
- 省略時は `direct_io` です。インサーションオーダーであり、OpenDirect 2.1 の Order と Line、またはセラー独自の発注システム（TV のトラフィック、OOH の予約、印刷の発注システム）に引き渡されます。リニア TV、印刷、スタティック OOH のラインアイテムは、通常は何も書きません。
- 1 つのラインアイテムにつき約束は 1 つです。`guarantee.delivery_type` がラインを代表し、提供されるすべてのメカニズムはそれを許容しなければなりません。`direct_io` はどれでも可、`programmatic_guaranteed` は `guaranteed` または `share_of_voice`、`preferred_deal` と `private_auction` は `non_guaranteed` です。同じ在庫を両方の方法で販売する場合は、2 つのラインアイテムになります。
- ディール型メカニズムでは、セラーのアドサーバーまたは SSP がコミットメント時にディール ID を発番し、セラーはそれを `reference_type: deal` として `external_references[]` に記録します。`commitment.seats[]` は、誰のシート向けのディールかを示します。コミットメントの前は、`issued_to`（または `issued_to.route.nodes[]`）のシートが、ディールがバイヤーに届くことを示します。
- シートは、`issued_to.buyer.seats[]`、`route.allowed_seats[]`、`commitment.seats[]` のいずれでも、常に 1 つの `{ platform, seat_id }` エントリです。引き渡し時に、セラーはエントリを `platform` ごとにまとめ、Deals API と OpenRTB の DSP ごとの `wseat` リストにします。どちらの方向でも情報は失われません。

| メカニズム | 引き渡し先 |
| :--- | :--- |
| `direct_io` | OpenDirect 2.1 の Order と Line、またはセラー独自の発注システム |
| `programmatic_guaranteed` | Deals API 1.0 のディール（ギャランティード） |
| `preferred_deal` | Deals API 1.0 のディール（ノンギャランティード、固定価格） |
| `private_auction` | Deals API 1.0 のディール（ノンギャランティード、オークション） |

#### 5.6.2 reporting

`reporting` は ReportingOption に対する selectable（§ 3.1）です。オプションは価格を持ってもかまいません。

| キー | 型 | 必須 | 意味 |
| :--- | :--- | :--- | :--- |
| `id` | String | REQUIRED | ラインアイテム内で一意 |
| `report_type` | Enum | REQUIRED | `log_level` \| `aggregate` \| `close_out`、またはチャネルの用語: `as_run`（リニア）、`proof_of_performance`（OOH）、`proof_of_publication`（印刷） |
| `cadence` | String | OPTIONAL | 日次、週次など |
| `delivery_method` | Enum | OPTIONAL | `api` \| `s3` |
| `provided_metrics[]` | Array[String] | OPTIONAL | すべてのレポートが含むもの以外のメトリクス |
| `latency` | String | OPTIONAL | ISO 8601 期間 |
| `source` | String | OPTIONAL | 測定オプションの ID。省略時は `measurement.invoiced_on` |
| `evidence[]` | Array[String] | OPTIONAL | セラーがレポートとともに提供を約束する証拠の種類。`play_log`、`display_capture`、`posting_photo`、`install_record`（OOH）や `tear_sheet`（印刷）など。チャネルプロファイルがその種類を指定します |

- すべてのレポートは、請求単位と、各 `guarantee.metrics[]` の値を含みます。
- 実際に割り当てられた面やスクリーンを ID で列挙することはレポートの内容であり、`close_out` の形で後に続きます。
- `close_out` は `final_after` 後の最終レポートです。`commitment.amount` と各保証水準に対する最終計数、未達があればその量、適用された補填またはクレジットを示します。その JSON の形は 1.0 以降に提供されます。精算は下流で行われます。

#### 5.6.3 external_references[]

ExternalReference:

| キー | 型 | 必須 | 意味 |
| :--- | :--- | :--- | :--- |
| `system` | String | REQUIRED | ID の持ち主。システムの登録可能ドメインまたは登録名 |
| `namespace` | String | OPTIONAL | システム内の名前空間 |
| `id` | String | REQUIRED | ID |
| `reference_type` | String | REQUIRED | `order` \| `line` \| `deal` \| `agreement` \| `proposal`、または他の用語 |

- `order`: IO、OpenDirect の Order、トラフィックオーダー、バイヤーの見積もり。`line`: その発注内のライン、またはアドサーバーのラインアイテム。`deal`: 入札リクエストが運ぶ ID。`proposal`: 同じディールに対する別プロトコルのプロポーザル ID。
- 受信側は、理解できない `reference_type` の用語を無視しなければなりません。
- セラーは、ディール ID が発番されたら `deal` エントリを、`direct_io` のラインアイテムが予約されたら `order` エントリを記録しなければなりません。リニア TV では、トラフィックオーダーのエントリは SHOULD（記録すべき）です。エージェントプロトコルがディールを運んだ場合、どちらの当事者も `proposal` エントリを記録すべきです。
- ID を知った当事者がエントリを書き込みます。エントリは追記専用で、条件ではなく、`record_digest` の対象外であり、`agreed` の後に追加してもかまいません。
- 合意されたラインアイテムは、`proposal_id`、`version`、`line_item_id` によって特定されます。他のシステムは `external_references[]` を通じて結び付きます。下流のシステムは、その基準を保持することで元を参照します。

#### 5.6.4 billing

| キー | 型 | 必須 | 意味 |
| :--- | :--- | :--- | :--- |
| `invoicing_party` | Party | OPTIONAL | 請求者。省略時はセラー |
| `invoice_period` | Enum | OPTIONAL、デフォルト `month` | `month` \| `broadcast_month` \| `cycle`（連続するサイクル。長さはチャネルプロファイルによる） |
| `over_delivery` | Enum | OPTIONAL、デフォルト `not_billable` | `not_billable` \| `billable` |

- 省略時: セラーは暦月ごとに請求し、`commitment.amount` を超えて請求することはありません。
- 月の区切りは `flight` のオフセットに従います。
- 支払条件はアカウント設定と法的条件によるもので、本仕様の範囲外です。

### 5.7 チャネルプロファイル

プロファイルは、チャネル名の下にラインアイテムのキーを追加し（アプリ内のキーは複数のチャネルに適用されるため `app` の下に置かれます。§ 5.7.9）、そのプロパティが持つプロパティ ID の種類を示します（§ 2.3、§ 5.2.1）。プロパティにキーを追加することはありません。

1.0 では、プロファイルの各キーは次の 3 つのステータスのいずれかを持ちます。

- **Normative（規範）.** 1.0 の下でそのチャネルを取引するすべての当事者が、記述どおりに実装します。
- **Provisional（暫定）.** 実装者は使用してもかまいません。1.1 で規範となる前に、名前と形が変わる可能性があります。
- **Reserved（予約）.** 名前と意味は固定されており、形は 1.1 で確定します。当事者は合意のうえで使用してもかまいません。サポートしていない受信側はそれを無視しなければならず、条件として扱ってはなりません。

| プロファイル | `channel` | 1.0 でのステータス | 節 |
| :--- | :--- | :--- | :--- |
| ディスプレイ | `display` | Provisional | § 5.7.2 |
| 動画 | `video` | Provisional | § 5.7.3 |
| CTV | `ctv` | Provisional | § 5.7.4 |
| 音声 | `audio` | Provisional | § 5.7.5 |
| OOH（屋外広告） | `ooh` | Normative。スタティック向けの追加は Reserved | § 5.7.6 |
| リニア TV | `linear_tv` | Provisional | § 5.7.7 |
| 印刷 | `print` | Provisional | § 5.7.8 |
| アプリ内（モバイル） | アプリのプロパティ上の `display`、`video`、`native` | Provisional | § 5.7.9 |
| ネイティブ | `native` | コアフィールドのみ。フォーマットは `native/*` | — |
| サービス | `service` | コアフィールドのみ | § 5.1.2 |

コアフィールド（`formats` や `guarantee` など）の名前を挙げている項目は、そのプロファイルがコアフィールドをどう読むかを示すものです。2 つ目のフィールドではありません。

#### 5.7.1 複数のプロファイルで共有されるフィールド

| フィールド | プロファイル |
| :--- | :--- |
| `environments` | ディスプレイ、動画、CTV、ストリーミング音声。OOH は対象外です。スクリーンの設置環境はその会場種別です（§ 5.7.6）。Reserved: 形は 1.1 で確定します（OQ-7） |
| `device` | ディスプレイ、動画、CTV、ストリーミング音声。アドレサブルリニア TV は 1.1 で追加されます |
| `frequency_cap` | ディスプレイ（`basis` device）、動画、CTV（`basis` household）、ストリーミング音声（`basis` listener）、事業者がキャップをかけられる場合のアドレサブルリニア TV。OOH は対象外です。共有スクリーンにはキャップをかける個人がいません |
| `addressable_scale` | デジタルのプロファイル。バイヤーの選択に対して再計算されます。アドレサブルリニア TV は 1.1 で追加されます |
| `activation_route` | デジタルとアドレサブルのプロファイル。Reserved: 形は 1.1 で確定します |
| `buyer_supplied` | デジタルとアドレサブルのプロファイル |
| `third_party_tags` | デジタルのプロファイル。動画では受け入れる VAST のバージョン。Reserved: 形は 1.1 で確定します |
| `serving_mode` | 動画（`client_side` \| `ssai` \| `dai`）、CTV（`ssai` \| `dai`）、音声（`dai` \| `embedded`）、デジタル OOH（`scheduled` \| `dai`、省略時は `scheduled`） |
| `break_position` | 動画、CTV、音声、リニア TV。チャネルをまたいで 1 つの名前を使います |

**形.**

| フィールド | マーカー | 形 |
| :--- | :--- | :--- |
| `frequency_cap` | settable（§ 3.2） | `value` は `{ basis, count, period }` です。`basis` は `device` \| `household` \| `listener` \| `person`、`count` は最大接触回数（整数）、`period` は ISO 8601 期間または `flight` です。セラーの `allowed` が `count` と `period` の範囲を定めます |
| `device` | selectable（§ 3.1） | 選択肢は AdCOM の Device Type の値（List: Device Types）で、`4` 電話、`3` コネクテッド TV などです。`included[]` 省略時は列挙されたすべての種類 |

**バイヤー提供データ.** `buyer_supplied` はバイヤーが書き込み、バイヤーがラインアイテムに持ち込むデータを保持します。

| キー | 意味 |
| :--- | :--- |
| `buyer_supplied.segments[]` | バイヤー独自のオーディエンス ID。ラインアイテムの `audiences` を絞り込むだけで、広げることはありません。ラインアイテムがリーチするのは両方に含まれる人だけです。これはあらゆる `activation_route` で有効です |
| `buyer_supplied.suppression_list` | `{ list_id, match_key }`。ラインアイテムがリーチしてはならない人のバイヤーのリストと、照合に用いる識別子です。`audiences.excluded[]` と同様に人を除外します |

どちらも、背後にあるリストがフライト中に変わりうるため、`record_digest`（§ 4.1.5）の対象外です。`addressable_scale` はそれらに対して再計算されます。

- **クリエイティブの検査.** デジタルのプロファイルでは、クリエイティブの検査やプレビューによって本番の通知を発火させてはなりません。インプレッション、再生、クリック、ビューアビリティ、検証、広告エラーのイベントがこれにあたり、イベント URL の確認も含みます。クリエイティブのドキュメント、ラッパー、メディアの取得は認められます。
- `dai`、`scheduled`、`embedded` は、それらを使うすべてのプロファイルで同じ意味です。`embedded` の音声広告は、プロパティを超える `geo`、`device`、`frequency_cap` を持ちません。その `daypart` は放送時間の範囲を示し、`direct_io` で購入されます。
- フォーマット ID は、IAB Tech Lab フォーマットレジストリ（付録 C）でチャネルごとの名前空間を持ちます。`display/*`、`video/*`、`ctv/*`、`audio/*`、`native/*`、`dooh/*`、`ooh/*`、`linear/*`、`print/*`、そして制作されたユニット用の `custom/*`（§ 5.1.2）です。`specs` はレジストリのエントリを厳しくすることしかできません。

#### 5.7.2 ディスプレイプロファイル（Provisional）

| キー | 型 | 必須 | 意味 |
| :--- | :--- | :--- | :--- |
| `display.placement` | Object | OPTIONAL | seller-set。すべてのインプレッションが何であるかを AdCOM の用語で示します。`instl`（インタースティシャル）、`reward`（リワード）、`refresh` |

- 保証は通常 `viewable_rate` です。`frequency_cap.basis` は `device` です。

#### 5.7.3 動画プロファイル（Provisional）

| キー | 型 | 必須 | 意味 |
| :--- | :--- | :--- | :--- |
| `video.placement` | Object | REQUIRED | seller-set。すべてのインプレッションが何であるか。`plcmt`（AdCOM の動画プレースメントのサブタイプ、REQUIRED）、`skip`、`skipafter`、`playbackmethod` |
| `video.break_position` | Object | OPTIONAL | selectable（§ 3.1）。ストリーム内で広告が再生される位置。プリロール、ミッドロール、ポッドの先頭など。AdCOM の `startdelay`、`podseq`、`slotinpod` で表します。選択肢は価格を持ってもかまいません |
| `video.programs` | Array[AdCOM Content] | OPTIONAL | seller-set。ラインアイテムが配信されるコンテンツ。ライブイベントのスケジュールや、放送されなかった場合の扱いを含みます |

- 保証は通常 `completion_rate` です。`serving_mode` は `client_side`、`ssai`、`dai` のいずれかです。

#### 5.7.4 CTV プロファイル（Provisional）

| キー | 型 | 必須 | 意味 |
| :--- | :--- | :--- | :--- |
| `ctv.placement` | Object | OPTIONAL | `video.placement` と同じ。`plcmt` がある場合、ラインアイテムは動画を販売します |
| `ctv.break_position` | Object | OPTIONAL | `video.break_position` と同じ |
| `ctv.programs` | Array[AdCOM Content] | OPTIONAL | `video.programs` と同じ。番組とライブイベント（スケジュール付き） |

- プロパティは `store` 付きの `app` ID を持つべきです（§ 5.2.1）。コアの「ドメインまたはアプリ」ルールが適用されます。アプリ ID は app-ads.txt と照合されます。
- `environments` は `ctv` です。`serving_mode` は `ssai` または `dai` です。`frequency_cap.basis` は通常 `household` です。保証は通常 `completion_rate` です。

#### 5.7.5 音声プロファイル（Provisional）

`medium` は `streaming`、`podcast`、`broadcast` のいずれかです。

| キー | 型 | 必須 | 意味 |
| :--- | :--- | :--- | :--- |
| `audio.placement.feed` | Integer | REQUIRED | seller-set。広告が流れるフィード。AdCOM の Feed Types リストから指定します（例: Podcast (3)） |
| `audio.episodes` | Enum | ポッドキャストおよびキャッチアップのフィードでは REQUIRED | seller-set。`new` \| `catalog` \| `all` |
| `audio.retention` | String | OPTIONAL | seller-set。`embedded` の広告が、コンテンツのすべてのコピーにどれだけの期間残るか。ISO 8601 期間で表します |
| `audio.break_position` | Object | OPTIONAL | selectable。プリロール、ミッドロール、ポストロール。選択肢は価格を持ってもかまいません |

- `environments`、`device`、`frequency_cap` は `streaming` にのみ適用されます。放送音声はいずれも持ちません。
- 保証は通常 `completion_rate` です。フォーマット ID は `audio/host-read-30s` のような `audio/*` です。

#### 5.7.6 OOH プロファイル（Normative）

`medium` は `static`、`digital`、`both` のいずれかです。「デジタル」と記されたキーは、`medium` が `digital` または `both` の場合に適用されます。スタティックとデジタルが混在するラインアイテムは 1 つの価格基準を持ちます。そうでない場合は 2 つのラインアイテムになります（§ 5.1.1）。

**プロパティ.**

- 各面、スクリーン、会場がプロパティです。まとめて販売されるセットは、`units` を持つ 1 つのプロパティです。
- OOH のプロパティは、`frame` ID（1 つの面またはスクリーン）または `venue` ID（駅のように 1 つの単位として販売される場所またはグループ）を持たなければなりません。フレーム ID の `registry` は、`geopath`、`route`、`move`、またはオーナーなど、その発行者を示します。
- 場所の種類は `content_categories[]`（下記）にのみ記し、ID の種類には記しません。
- OOH のプロパティは、`content_categories[]` のエントリ `{ taxonomy: dooh-venue, version: "1.2", id }` をちょうど 1 つ持たなければなりません。これは AdCOM の DOOH 会場タクソノミー（OpenOOH 1.2）による会場種別です。
- `location` は面またはスクリーンの AdCOM Geo です。`lat` と `lon` を記すべきです。移動するメディアや、スクリーンを開示しないオーディエンスパッケージでは省略してもかまいません。
- ネットワーク、路線、駅、エリアでの購入は、`ooh.allocation: seller_allocated` を持つ `venue` プロパティです。セラーが割り当てる面は、`ooh.frames` と `proof_of_performance` レポートの中で、その `frame` ID によって示されます。
- スクリーンのリストが必須となることはありません。セラーがスクリーンを列挙する場合、バイヤーは予約の前に `properties.selected[]` でそれらを選んでもかまいません。
- スクリーンごとのタイムゾーン、稼働時間、ループ長は 1.1 で追加されます。

**ラインアイテムのキー.**

| キー | 型 | 必須 | 意味 |
| :--- | :--- | :--- | :--- |
| `ooh.allocation` | Enum | OPTIONAL、デフォルト `all` | selectable。`all`: ラインは列挙されたすべてのユニットで実施されます。`seller_allocated`: セラーがプロパティの中からユニットを割り当て、その数を `ooh.framecount` で示します。スタティックとデジタルの両方 |
| `ooh.framecount` | Settable | `seller_allocated` の場合は REQUIRED | settable（§ 3.2）で、`value` は整数。ラインアイテムが得る面またはスクリーンの数。OpenDirect の `framecount` と同じです |
| `ooh.audience_metrics` | Object | OPTIONAL | derived。セラーが約束しないプランニング用の数値: `{ reach?, cover?, frequency?, source? }`。`source` は測定オプションの ID です |
| `ooh.billing_cycle` | String | `billing.invoice_period` が `cycle` の場合は REQUIRED | seller-set。サイクルの長さ。`P28D` のような ISO 8601 期間です |
| `ooh.shareoftime` | Number | OPTIONAL | スタティックとデジタル。seller-set。1 つのスクリーン上で、1 広告主に割り当てられる総時間のデフォルトの割合。0〜1 の小数で、8 広告主の場合は 0.125 などです |
| `ooh.sov_basis` | Enum | `ooh.sov_share` がある場合は REQUIRED | デジタル。seller-set。シェアの分母: `total_time`（広告・非広告を含む 1 時間のすべての秒数）\| `advertising_time`（広告時間のみ）\| `loop` \| `impressions` |
| `ooh.sov_share` | Settable | OPTIONAL | デジタル。settable（§ 3.2）`{ allowed, default?, value }`。`ooh.sov_basis` の下でキャンペーンが購入するシェア。0〜1 の小数です。ラインアイテムはこれにコミットし、これに基づいて価格が付けられます |
| `ooh.slots_per_loop` | Settable | OPTIONAL | デジタル。settable（§ 3.2）で、`value` は整数。ループする各スクリーンにおける 1 ループあたりのスロット数で、`ooh.sov_basis` が `loop` の場合に使います。1 時間あたりの再生回数 = `slots_per_loop` × 3600 / ループ長（秒） |
| `ooh.delivery_counting` | Object | デジタルのラインでは REQUIRED | デジタル。seller-set。再生の数え方: `{ play_tolerance_ms?, partial_play_credit? }`。ラインがインプレッションを数える場合、各スクリーンの乗数は `measurement.invoiced_on` が指定する測定オプションから得ます |
| `ooh.frames` | Array[String] | OPTIONAL | seller-set。`seller_allocated` のラインでセラーが割り当てる `frame` ID（§ 5.2.1）。名前の付いたデータソース（SPACE、Geopath、Route、MOVE、オーナーのリスト）から取り、OpenDirect の `inventory.frames` と同じです。通常はディール後に書き込まれ、`record_digest` の対象外です（§ 4.1.5） |
| `ooh.serving_mode` | Enum | OPTIONAL、デフォルト `scheduled` | デジタル。seller-set。`scheduled`（オーナーのスケジューラーがプレーヤーに再生をプッシュする）\| `dai` |

**OOH におけるコアフィールドの読み方.**

- **インパクトではなくインプレッション.** 予測インプレッションや再生回数は `availability`（§ 5.2.3）であり、選ばれたスクリーンと `daypart` 内の時間に対して再計算されます。インプレッションで数えるラインでは、インプレッション目標は `commitment.amount` です。約束されたリーチやフリークエンシーは `guarantee.metrics[]` です。オーディエンスのソース（Geopath、Route、MOVE、JIC）や、キャンペーン後の調査（来店計測など）は `measurement` のオプションです。
- **バイヤーがコミットするもの.** CPM のラインはインプレッションにコミットします。`per_period` やシェアのラインは、フライト期間のシェアにコミットし、インプレッションのレポート義務はありません。インプレッションによる購入はデジタルのみです。スタティックでは、インプレッションはプランニングの目安です。
- **配信タイプ.** ループ型やロータリー型の購入は `share_of_voice` です。ドミネーションは、`guaranteed` の配信に、`scope: sole` と `separation: location` の独占を加えたもので、ラインアイテムごとに 1 つの条件を持ち、`sold_as.mode: whole` の下でまとめてコミットされます。
- **スポットの尺**は `dooh/*` のフォーマットエントリにある尺であり、キーではありません。15 秒スポットに 30 秒のクリエイティブを流す場合は、2 つのスポットを連続して使う 1 回の再生です。
- **禁止事項**は `property.ad_policy`（§ 5.2.1）です。禁止カテゴリ、禁止広告主、そして特定の広告主を除いて禁止されるカテゴリには `except_advertisers[]` を使います。一部のスクリーンに対するルールは `ad_policy.units[]` を使います。
- **プリエンプション**は、後から入ったドミネーションに対して理由 `exclusivity` を使います。補填は `guarantee.makegood` で、通常は `same_unit` または `added_time` です。
- **証明.** `proof_of_performance` のレポートオプションは、その `evidence[]`（§ 5.6.2）を列挙します。`play_log` と `display_capture`（デジタル）、`posting_photo` と `install_record`（スタティック）です。
- **制作.** 印刷と施工はサービスラインアイテムです（§ 5.1.2）。素材の締切は `creative_delivery.due` です。
- `environments`、`device`、`frequency_cap`、`addressable_scale` は OOH では使いません。

**スタティック向けの追加（Reserved）.**

| キー | 意味 |
| :--- | :--- |
| `ooh.unit_count` | ユニットがフレームでない場合に、ラインアイテムが購入するユニット全体の数。たとえばバスラッピング 10 台 |
| `ooh.faces` | スクローラー型の面で、面上をローテーションするポスターの数。seller-set。スタティックの `ooh.shareoftime` はここから導かれます（期間中 1 社が占有する面では 1） |
| `ooh.unit_periods` | 購入・請求される期間（通常は 4 週間）とその数 |
| `ooh.posting_schedule` | 提供される掲出サイクル。それぞれ `cycle_id`、`posting_date`、`takedown_date`、`booking_close`、`materials_close` を持ちます。バイヤーはサイクルを選びます |
| `ooh.minflight`、`ooh.maxflight` | ユニットが販売される最短および最長のフライト。OpenDirect の Product と同じです |
| `ooh.material` | 印刷物。種類、印刷サイズ、裁ち落とし、代理店が発送する場合の `ship_to` |
| `ooh.removal` | 誰が、いつ、どれだけの費用で素材を撤去するか |

**1.1 で追加予定（キーは未定義）:** プレミアムまたは品質クラス、エリアカバレッジ、`spotbreaklength`、同期グループ、ペーシング（`distribution`）、オーディエンス数値の監査と基準期間、審査ステップとしての地主および自治体の許可。

#### 5.7.7 リニア TV プロファイル（Provisional）

`medium` は `traditional` または `addressable` です。リニアのラインアイテムが `video` や `ctv` と表記されることはありません。

**プロパティ.** プロパティはネットワークまたは放送局で、`network` または `call_sign` の ID を持ちます。地方局のマーケットはその `location` です。リニアのプロパティは「ドメインまたはアプリ」ルールの適用を受けません。`seller_relationship` は引き続き適用されます（レップ会社、アンワイヤードネットワーク）が、ads.txt の照合はありません。全国かローカルかは `geo` で示します（全国、または DMA）。アドレサブル事業者のプロパティはそのフットプリント上のネットワークであり、通常は `reseller` として販売されます。

**ラインアイテムのキー.**

| キー | マーカー | 意味 |
| :--- | :--- | :--- |
| `linear_tv.selling_title_type` | seller-set | `rotator` \| `program` \| `package`。販売タイトル自体はラインアイテムの `name` で、「Prime M–Su 8–11p」のように表します。販売タイトルごとに 1 つのラインアイテムです |
| `linear_tv.programs` | seller-set | スケジュール付きの AdCOM Content。固定枠のタイトルなら 1 エントリ、ローテーターなら掲載されうる番組、または省略して代わりに `daypart` を使います。バイヤーが選ぶパッケージの場合のみ selectable です |
| `linear_tv.break_position` | selectable | ブレイク内の位置の選択。ポッドの先頭や A ポジションなど。選択肢は価格を持ってもかまいません |
| `linear_tv.rotation` | supplied | バイヤーが提供するトラフィック指示。どのスポットを、クリエイティブ ID で、どの割合で流すか。週やデイパートごとに指定することもできます。通常はディール後に送られます |

**リニア TV におけるコアフィールドの読み方.**

- スポットの尺はフォーマット ID です: `linear/15`、`linear/30`、`linear/60`。
- デモは `audiences` のエントリで、たとえば provenance が `nielsen` の `A25-54` です。
- 視聴率データは `measurement` のオプションです。`measured_by`（Nielsen または代替の指標）と `qualifier`（C3、C7、Live+SD）を持ちます。`CPP` またはオーディエンス保証の下では、`measurement.invoiced_on` がそれを指定します。
- オーディエンス保証は `guarantee.metrics[]`（デモに対する `impressions` または `grps`）です。ADU は `guarantee.makegood { window, type: same_unit }` です。
- 在庫、コミットメント、ホールドは `weeks[]` の放送週単位で、スポット尺ごとのユニット数、インプレッション、またはその両方で表します。スポット単価は `per_unit` です。
- 名前の付いたデイパート（早朝から深夜まで）は `daypart` の値です。`billing.invoice_period` は通常 `broadcast_month` です。
- アップフロントのオプションは、`dated_shares[]` で四半期ごとにシェアをキャンセルします。プリエンプションはコアの条件です。
- アセットは `creative_id` とその登録機関（ISCI、Ad-ID）を持たなければなりません。代理店のクライアント番号、商品番号、見積番号は、バイヤーが提供する `external_references[]` です。
- 従来型のリニアは `direct_io` で販売され、トラフィックオーダーの ID を `external_references[]` に持ちます。`serving_mode` は持ちません。アドレサブルは、事業者を通じた `direct_io`、または DSP を通じた `programmatic_guaranteed` で実施できます。

**1.1 で追加予定:** アドレサブルのオーディエンス数値（マッチした世帯、ユニークリーチ、マッチ率、マッチデータのソース）、テスト用ホールドアウト、ネットワークの指定と除外、EDI / TECC のフローチャートと請求書へのマッピング。

#### 5.7.8 印刷プロファイル（Provisional）

`medium` は `newspaper` または `magazine` です。

**プロパティ.** 出版物がプロパティであり、`publication` ID（ISSN など）を持ち、名前と言語はコアのプロパティ上に記します。

**ラインアイテムのキー.**

| キー | マーカー | 意味 |
| :--- | :--- | :--- |
| `print.frequency` | seller-set | 刊行頻度 |
| `print.insertion_schedule` | selectable | 提供される号。それぞれ `insertion_id`、`publication_date`、`booking_close`、`materials_close` を持ちます |
| `print.placement_options` | selectable | 裏表紙や最初の右ページなどの掲載位置。割合または定額の差分で価格が付けられます。プレミアムな位置は要相談としてもかまいません |
| `print.run_scope` | selectable | 全部数、または固有の部数と価格を持つ名前の付いた地域版・部分版 |
| `print.ink` | selectable | `4c` \| `2c` \| `1c` \| モノクロ。選択肢ごとに価格が付けられます |
| `print.circulation` | seller-set | 掲載回ごとの部数。基準（印刷部数、配布部数、販売部数）、数量、監査機関（AAM、IVW）、日付 |
| `print.adjustments[]` | seller-set | 価格エントリに対する、順序付きのレートカード上の調整段階。回数割引、ボリューム割引、クライアントグループ、代理店、早期支払い、割増 |
| `print.insert_tiers` | seller-set | 重量、判型、折り、添付方法ごとの、1,000 部あたりの折込価格 |
| `print.exchange_format` | seller-set | セラーが受け付ける発注データ交換形式。DBCFM など |
| `print.space` | settable | 新聞: 段数と高さ（ミリ）。`per_mm` で価格が付けられます |
| `print.material_reference` | supplied | 雑誌: 素材ハブの ID（DUON など）とそのステータス |

- フォーマット ID は `print/*` です: page-full、page-half、page-third、page-quarter、page-sixteenth、spread、space-column、insert-loose、insert-bound、insert-glued、special。
- 価格は `per_insertion`、`per_mm`、折込の場合は `per_thousand_copies` です。未達は掲載回数で数え、掲載されなかった回は再掲載で補填されます。
- 掲載の証明は、`tear_sheet` などの `evidence[]` を持つ `proof_of_publication` のレポートオプションです。
- 複数タイトルにまたがるセット（Kombi）は、タイトルごとに 1 つのラインアイテムとし、プロポーザルレベルで `sold_as` によってバンドルします。
- ホールドは短く、予約締切で失効し、ひとりでに転換されることはありません（§ 5.1.3）。
- 閲読率調査はプランニング用の数値であり、保証ではありません。保証となるのは部数です。

#### 5.7.9 アプリ内向けの追加（Provisional）

モバイルは環境であって、チャネルではありません（§ 5.1.1）。プロパティが `app` ID を持つ `display`、`video`、`native` のラインアイテムは、以下のキーを持ってもかまいません。

| キー | マーカー | 意味 |
| :--- | :--- | :--- |
| `app.placement.instl` | seller-set | インタースティシャルまたは全画面のプレースメント。AdCOM の `DisplayPlacement.instl` と同じです |
| `app.placement.reward` | seller-set | ユーザーが視聴によって報酬を得るもの。AdCOM の `Placement.reward` と同じです |
| `app.placement.api` | seller-set | プレースメントがサポートする API フレームワーク。MRAID や OMID など |
| `app.exclusions` | supplied | バイヤーが掲載しないアプリ。`{ platform, bundle }` で表します |

- アプリの識別は、`store` を伴うコアの `app` ID（§ 5.2.1）であり、OpenRTB の `app` オブジェクトと同じキーを使います。販売権限は app-ads.txt と照合されます。
- アプリにおける `inventory_partner` 関係のルールと、アプリ内の `channel` ID は 1.1 で追加されます。関係そのものは § 4.1.4 にあります。

---

## 6. 例

以下のすべての例の実行可能なコピーは [`examples/`](https://github.com/IABTechLab/OpenProposal/tree/v1.0/examples) にあります。

### 6.1 プロポーザル

[`examples/proposal.yaml`](https://github.com/IABTechLab/OpenProposal/blob/v1.0/examples/proposal.yaml) を参照してください。

```yaml proposal.yaml
# OpenProposal 1.0 — Example: Proposal (spec § 6.1)
# Illustrative only. Seller names and rates are fictional.
proposal_id:       "examplepub-us-q4-2026-omni"
name:              "Business audiences across display, video and CTV"
version:           1
seller:
  domain:          "examplepub.example"
  legal_name:      "Example Publisher US, Inc."
issued_to:
  buyer:
    domain:        "exampleagency.example"
    legal_name:    "Example Agency LLC"
    seats:         [{ platform: "exampledsp.example", seat_id: "4421" }]
  advertiser:      { domain: "examplebank.example", legal_name: "Example Bank N.A." }
status:            published
offer_window:      { start: "2026-10-01T00:00:00-04:00", end: "2027-01-01T00:00:00-05:00" }

sold_as:
  mode:            separately
  minimum:         { spend: { amount: 50000.00, currency: USD } }
  unlocks:
    - id:          "spend-150k-brand-lift"
      threshold:   { spend: { amount: 150000.00, currency: USD } }
      add_ons:     ["brand-lift-study"]        # a service line item priced at 0

description: |
  ## Reach business decision-makers where they read, watch and stream
  - Two business-news sites plus weather and sports CTV apps
  - First-party B2B and investor audiences, with clean-room activation
  - Weekday-heavy delivery; earnings weeks carry higher engagement

case_studies:
  - id:            "cs-2026-q2-bank"
    title:         "Retail bank lifts consideration among small-business owners"
    category:      { taxonomy: iab-ad-product, version: "2.0", id: "1197" }   # illustrative id
    objective:     consideration
    results:       [{ metric: brand_lift_consideration, value: 6.2, unit: percentage_points }]
    period:        { start: "2026-04-01T00:00:00-04:00", end: "2026-07-01T00:00:00-04:00" }
    channels:      [display, video]
    verification:
      level:       third_party_measured
      verifier:    { domain: "examplemeasure.example", name: "Example Measurement" }

negotiation_history:
  - { version: 1, actor: seller, action: published, at: "2026-10-01T09:00:00-04:00" }

assent: []
```

### 6.2 ディスプレイのラインアイテム — 完全な例

選択肢ごとの価格とコレクションを伴う `selectable` のオーディエンス、settable の `geo` と `flight`、バイヤーのコミットメント、保証、引き渡しを示します。[`examples/line-item-display.yaml`](https://github.com/IABTechLab/OpenProposal/blob/v1.0/examples/line-item-display.yaml) を参照してください。

```yaml line-item-display.yaml
# OpenProposal 1.0 — Example: Display line item, fully worked (spec § 6.2)
# Shows selectable audiences with per-option pricing and a collection,
# settable geo and flight, a buyer commitment, a guarantee and the handoff.
# A line item of proposal "examplepub-us-q4-2026-omni" (examples/proposal.yaml).
line_item_id:   "business-daily-display"
name:           "Business Daily: display, business audiences"
status:         published
channel:        display

# --- Inventory -------------------------------------------------------------
properties:
  available:    [{ id: "business-daily", name: "Business Daily",
                   seller_relationship: owner, child_audience: general, content_languages: ["en-US"],
                   ids: [{ type: domain, value: "business-daily.example" }],
                   ad_policy: { prohibited_categories: [{ taxonomy: iab-ad-product, version: "2.0", id: "1218" }] } },
                 { id: "markets-weekly", name: "Markets Weekly",
                   seller_relationship: owner, child_audience: general, content_languages: ["en-US"],
                   ids: [{ type: domain, value: "markets-weekly.example" }] }]
  included:     ["business-daily"]
  selected:     ["business-daily", "markets-weekly"]   # the buyer's choice
  pricing:      { markets-weekly: { delta_cpm: 2.00 } }
  max_select:   2
  total_count:  2

content_scope:  { sections: ["markets", "small-business"] }

availability:   { type: forecast, as_of: "2026-10-01T09:00:00-04:00",
                  unit: impressions, quantity: 6000000 }   # derived; recomputed on selection

# --- Targeting -------------------------------------------------------------
audiences:
  available_from: { catalog: "examplepub/audiences", version: 3, count: 1240 }
  available:
    - { id: "ep:smb-decision-makers", name: "SMB decision makers",
        taxonomy_ref: { taxonomy: iab-audience, version: "1.1", id: "441" }, provenance: first_party }
    - { id: "ep:hnw-investors", name: "High-net-worth investors", provenance: modeled }
    - { id: "ep:cfo-finance-leaders", name: "CFOs and finance leaders", provenance: first_party }
  included:     ["ep:smb-decision-makers"]
  selected:     ["ep:smb-decision-makers", "ep:cfo-finance-leaders"]
  groups:       [{ options: ["ep:smb-decision-makers", "ep:cfo-finance-leaders"], combine: any }]
  pricing:      { "ep:hnw-investors":       { delta_cpm: 4.00 },
                  "ep:cfo-finance-leaders": { delta_cpm: 6.50 } }
  max_select:   2

geo:
  allowed:      [{ type: region, values: ["US-NY", "US-CA", "US-IL", "US-TX"] }]
  value:        { include: [{ type: region, values: ["US-NY", "US-IL"] }], exclude: [] }

# --- Creative --------------------------------------------------------------
formats:
  available:    ["display/300x250", "display/728x90", "display/970x250"]
  included:     ["display/300x250"]
  pricing:      { "display/970x250": { delta_cpm: 3.00 } }

specs:          [{ format: "display/300x250", registry_version: "2026.1",
                   tighten: { max_file_kb: 150 } }]

creative_delivery:
  method:          tag
  secure_required: true
  due:             { before: flight_start, by: "P5D" }
  review:          { sla: "P2D", revisions_allowed: 2 }

# --- Terms -----------------------------------------------------------------
pricing:
  - pricing_id:        cpm
    cost_method:       CPM
    gross_rate:        24.00
    currency:          USD
    agency_commission: 0.15
    net_rate:          20.40           # derived: 24.00 × (1 − 0.15)
    agreed_rate:       32.50           # derived: 24.00 + 2.00 property + 6.50 audience
    min_rate:          21.00           # readable only by the issued buyer
    price_valid_until: "2026-11-15T23:59:59-05:00"

commitment:
  bounds:          [{ unit: spend, min: 10000.00, max: 500000.00, step: 5000.00 }]
  pricing_id:      cpm
  basis:           spend
  amount:          80000.00
  currency:        USD
  seats:           [{ platform: "exampledsp.example", seat_id: "4421" }]
  derived:         { spend: 80000.00, units: 2461538 }   # 80000.00 / 32.50 × 1000

flight:
  allowed:         { start: "2026-10-01T00:00:00-04:00", end: "2027-01-01T00:00:00-05:00" }
  value:           { start: "2026-10-06T00:00:00-04:00", end: "2026-12-22T00:00:00-05:00" }

hold_terms:        { available: true, duration: "P7D", extendable: true, max_total: "P14D" }

guarantee:
  delivery_type:     guaranteed
  metrics:           [{ metric: viewable_rate, level: 0.70, direction: at_least, measurement: ias }]
  evaluation_period: flight
  makegood:          { window: "P30D", type: comparable_unit }

measurement:
  available:       [{ id: seller, measured_by: seller, final_after: "P7D" },
                    { id: ias, measured_by: "ias.com", final_after: "P7D" },
                    { id: dv, measured_by: "doubleverify.com", final_after: "P7D" }]
  included:        [seller, ias]
  invoiced_on:     seller

cancellation_policy:
  available:       [{ id: "14d", notice_duration: "P14D", max_share: 1.0,
                      fees: [{ calculation: none }], notice_reference: flight }]
  included:        ["14d"]

# --- Handoff ---------------------------------------------------------------
transaction_mechanism: { available: [programmatic_guaranteed], included: [programmatic_guaranteed],
                         max_select: 1 }

reporting:
  available:       [{ id: daily, report_type: aggregate, cadence: daily, delivery_method: api },
                    { id: logs, report_type: log_level, cadence: daily, delivery_method: s3 },
                    { id: final, report_type: close_out }]
  included:        [daily, final]
  pricing:         { logs: { delta_flat: 2500.00 } }

external_references:                  # derived; written once each system creates its id
  - { system: "ssp-a.example", id: "PG-2026-88213", reference_type: deal }

billing:           { invoice_period: month, over_delivery: not_billable }
```

### 6.3 CTV のラインアイテム

ノンギャランティードのプライベートオークションで、`ctv:` の下に CTV プロファイルのフィールドを持ちます。[`examples/line-item-ctv.yaml`](https://github.com/IABTechLab/OpenProposal/blob/v1.0/examples/line-item-ctv.yaml) を参照してください。

```yaml line-item-ctv.yaml
# OpenProposal 1.0 — Example: CTV line item (spec § 6.3)
# A non-guaranteed private auction. Profile fields sit under `ctv:` (§ 2.3, § 5.7).
# A line item of proposal "examplepub-us-q4-2026-omni" (examples/proposal.yaml).
line_item_id:   "weather-app-ctv"
name:           "Weather app CTV: 30s non-skippable"
status:         published
channel:        ctv

properties:     { available: [{ id: "weather-app", name: "Example Weather (CTV)",
                                seller_relationship: owner, child_audience: general,
                                ids: [{ type: app, store: roku_channel_store, value: "000000" }] }],
                  included: ["weather-app"] }

geo:            { allowed: [{ type: country, values: ["US"] }] }

formats:        { available: ["ctv/15s", "ctv/30s"],
                  included: ["ctv/15s"],
                  pricing: { "ctv/30s": { delta_cpm: 8.00 } } }
specs:          [{ format: "ctv/15s", registry_version: "2026.1" }]
creative_delivery: { method: upload, due: { before: flight_start, by: "P7D" } }

pricing:
  - { pricing_id: cpm, cost_method: CPM, gross_rate: 45.00, currency: USD,
      min_rate: 39.60, price_valid_until: "2026-12-01T23:59:59-05:00" }

commitment:
  bounds:       [{ unit: spend, min: 25000.00 }]
  basis:        spend
  amount:       160000.00              # a ceiling: nothing is owed under non_guaranteed
  currency:     USD
  seats:        [{ platform: "exampledsp.example", seat_id: "4421" }]

flight:         { allowed: { start: "2026-10-01T00:00:00-04:00", end: "2027-01-01T00:00:00-05:00" },
                  value:   { start: "2026-10-06T00:00:00-04:00", end: "2026-12-22T00:00:00-05:00" } }

guarantee:
  delivery_type: non_guaranteed
  metrics:       [{ metric: completion_rate, level: 0.95, direction: at_least }]   # a target

measurement:    { available: [{ id: seller, measured_by: seller }], included: [seller],
                  invoiced_on: seller }

transaction_mechanism: { available: [private_auction], included: [private_auction], max_select: 1 }
reporting:      { available: [{ id: daily, report_type: aggregate, cadence: daily }], included: [daily] }

ctv:
  environments:  { available: ["ctv"], included: ["ctv"] }
  frequency_cap: { allowed: { basis: household, count: { max: 4 }, period: "P1D" } }
  serving_mode:  ssai
```

### 6.4 音声のラインアイテム

ストリーミング音声のプリファードディールで、デイパートの範囲と、`audio:` の下に音声プロファイルのフィールドを持ちます。[`examples/line-item-audio.yaml`](https://github.com/IABTechLab/OpenProposal/blob/v1.0/examples/line-item-audio.yaml) を参照してください。

```yaml line-item-audio.yaml
# OpenProposal 1.0 — Example: Audio line item (spec § 6.4)
# A preferred deal on streaming audio. A seller-built spot is a separate
# service line item (§ 5.1.2), not a field on this one.
# A line item of proposal "examplepub-us-q4-2026-omni" (examples/proposal.yaml).
line_item_id:   "streaming-audio"
name:           "Streaming audio: 30s host-read or produced"
status:         published
channel:        audio
medium:         streaming

properties:     { available: [{ id: "business-radio-stream", name: "Business Radio (stream)",
                                seller_relationship: owner, child_audience: general,
                                ids: [{ type: domain, value: "examplepub.example" }] }],
                  included: ["business-radio-stream"] }

formats:        { available: ["audio/host-read-30s", "audio/30s"],
                  included: ["audio/30s"],
                  pricing: { "audio/host-read-30s": { delta_cpm: 9.00 } } }
creative_delivery: { method: upload, due: { before: flight_start, by: "P10D", business_days: true } }

daypart:
  allowed:      [{ days: [mon, tue, wed, thu, fri], start: "06:00", end: "10:00" },
                 { days: [mon, tue, wed, thu, fri], start: "16:00", end: "19:00" }]

pricing:
  - { pricing_id: cpm, cost_method: CPM, gross_rate: 18.00, currency: USD,
      min_rate: 15.84, price_valid_until: "2026-12-15T23:59:59-05:00" }

commitment:
  bounds:       [{ unit: spend, min: 5000.00 }]
  basis:        spend
  amount:       60000.00
  currency:     USD
  seats:        [{ platform: "exampledsp.example", seat_id: "4421" }]

flight:         { allowed: { start: "2026-10-01T00:00:00-04:00", end: "2027-01-01T00:00:00-05:00" },
                  value:   { start: "2026-10-06T00:00:00-04:00", end: "2026-12-22T00:00:00-05:00" } }

guarantee:
  delivery_type: non_guaranteed
  metrics:       [{ metric: completion_rate, level: 0.92, direction: at_least }]   # a target

measurement:    { available: [{ id: seller, measured_by: seller }], included: [seller],
                  invoiced_on: seller }

transaction_mechanism: { available: [preferred_deal], included: [preferred_deal], max_select: 1 }

audio:
  placement:     { feed: 1 }        # AdCOM Feed Types: music service
  environments:  { available: ["audio_streaming"], included: ["audio_streaming"] }
  frequency_cap: { allowed: { basis: listener, count: { max: 6 }, period: "P1D" } }
  serving_mode:  dai
```

---

## 7. この分割の理由

- **仕様化やデバッグが必要な継承の仕組みがありません.** フィールドはちょうど 1 つのレベルにだけ存在するため、「再記述しない限り上書き可能」というルールを維持する必要がありません。
- **プロポーザルはスキーマのダンプではなく、売り込みとして読めます.** セールス資料のように書かれた `description` と `case_studies[]` は、モデルがさらに詳しく見るかどうかを判断するのに必要なものです。バイヤーエージェントが依拠するものはすべて型付きのフィールドです（§ 9）。
- **すべてのラインアイテムは、ちょうど 1 つのチャネルで、独立して取引できます.** 購入側エージェントは、プロポーザルレベルのデフォルトやチャネル間の曖昧さを解決することなく、1 つのラインアイテムを下流のシステムに渡せます。
- **チャネルはフォークではなくプロファイルです.** `channel` は、自らの名前の下にキーを追加するプロファイルを選び（§ 2.3、§ 5.7）、「大半のチャネル」ルールが何をコアとするかを決めます。クリエイティブの形に関するチャネル固有の事項を担うのは、OpenProposal ではなくフォーマットレジストリです。
- **構成は往復なしで確定します.** セラーが選択肢のセットとその価格を事前に宣言するため、購入側エージェントは交渉ではなく制約充足を行います。相手方の応答を必要とするのは、本当に範囲外の要求だけです。

---

## 8. 未解決の課題

Draft 1 では 7 つの問いを立てました。1.0 で 5 つに回答し、1 つは 1.1 に先送りし、1 つは未解決のままです。それぞれにトラッキング用の Issue があります。[docs/open-questions.md](https://github.com/IABTechLab/OpenProposal/blob/v1.0/docs/open-questions.md) を参照してください。

1. ~~**フィールドごとの可変性は 3.0 に含めるべきか?**~~ 1.0 で回答: 含めます。セラーが選択肢の空間を宣言し、バイヤーはその中で確定させます（§ 3）。
2. ~~**セラーのカタログ（`catalog_ref`）は 3.0 に含めるべきか?**~~ 1.0 で回答: エントリごとの `catalog_ref` は削除されました。selectable フィールドは、選択肢の出どころとなるカタログを指定でき、バイヤーが選んだエントリは、バイヤーがコミットするバージョンの中に完全に書き出されます。
3. **チャネル間での保証の比較可能性は未解決です.** あるラインアイテムが `viewable_rate` を、別のラインアイテムが `completion_rate` を保証する場合、購入側エージェントがそれらを横断して比較・最適化するための正規化された方法はありません。1.1 に先送りします。
4. ~~**フォーマットレジストリに `audio/*`、`ctv/*`、`ooh/*` のエントリがない.**~~ 1.0 で回答: チャネルごとの名前空間を持ち、本仕様とともに公開される、バージョン管理された 1 つの IAB Tech Lab フォーマットレジストリとしました。
5. ~~**`min_line_items` フィールドは必要か**~~ 1.0 で `sold_as.minimum`（§ 4.1.7）により回答しました。
6. ~~**`payment_terms` と `invoicing_party` はカタログ参照にすべきか?**~~ 1.0 で回答: すべきではありません。`payment_terms` は OpenProposal から外れ（アカウント設定の事項です）、ラインアイテム上の `billing` には、請求者、請求期間、超過配信を請求するかどうかだけが残ります。
7. **`environments` は実在庫に対する検証が必要です.** これはデジタルのチャネルプロファイルのフィールドとなり、1.0 では Reserved です（§ 5.7.1）。その形は実装経験をもとに 1.1 で確定します。

---

## 9. セキュリティ上の考慮事項

### 9.1 型付きフィールドが優先する

自由記述テキスト（`name`、`description`、`case_studies[].summary`、`negotiation_history[].message`、その他の散文）が同じバージョンの型付きフィールドと矛盾する場合は、型付きフィールドが優先します。

### 9.2 自由記述テキストは入力であり、指示ではない

エージェントは、自由記述テキストがそう述べているという理由で、アクションを起こしたり、型付きの値を変更したり、チェックを緩めたりしてはなりません。自由記述テキストは、自動処理の読み手に向けて書かれるべきではありません。受信側は、そのようなテキストを含むプロポーザルやリクエストを、理由コード `instruction_in_free_text` で拒否してもかまいません。

*非規範的:* 購入側エージェントは、`description` の主張を、`properties`、`channel`、`audiences` などの型付きフィールドと照合すべきです。

### 9.3 合意が拘束するもの

合意は、記録されたバージョンの型付きの値と、そのバージョンが条件として記録している自由記述テキストを拘束します。

### 9.4 エージェントの認証

エージェントの認証、メッセージ署名、レート制限は、OpenProposal Trust Layer で定義されます。

---

## 付録 A — フィールド索引

本仕様のすべてのフィールドを、ドキュメントの順序で、可変性マーカーとともに示します。本ドキュメントの本文から生成したものであり、**両者が食い違う場合は本文が規範となります。** チャネルプロファイルのキー（§ 5.7）は、ここではなく各プロファイルに記載しています。

| フィールド | 節 | 型 | マーカー |
| :--- | :--- | :--- | :--- |
| `proposal_id` | 4.1 識別情報とライフサイクル | String | immutable |
| `name` | 4.1 識別情報とライフサイクル | String | seller-set |
| `version` | 4.1 識別情報とライフサイクル | Integer | derived |
| `seller` | 4.1 識別情報とライフサイクル | Party | immutable |
| `issued_to` | 4.1 識別情報とライフサイクル | Object | immutable |
| `issued_from` | 4.1 識別情報とライフサイクル | String | immutable |
| `status` | 4.1 識別情報とライフサイクル | Enum | derived |
| `assent[]` | 4.1 識別情報とライフサイクル | Array[AssentEntry] | derived |
| `offer_window` | 4.1 識別情報とライフサイクル | Interval | seller-set |
| `sold_as` | 4.1 識別情報とライフサイクル | Object | seller-set |
| `negotiation_history[]` | 4.1 識別情報とライフサイクル | Array[HistoryEntry] | derived |
| `description` | 4.2 エージェントによる理解 | String | seller-set |
| `case_studies[]` | 4.2 エージェントによる理解 | Array[CaseStudy] | seller-set |
| `line_item_id` | 5.1 識別情報とライフサイクル | String | immutable |
| `name` | 5.1 識別情報とライフサイクル | String | seller-set |
| `status` | 5.1 識別情報とライフサイクル | Enum | derived |
| `hold` | 5.1 識別情報とライフサイクル | Hold | derived |
| `channel` | 5.1 識別情報とライフサイクル | Enum | immutable |
| `medium` | 5.1 識別情報とライフサイクル | Enum | immutable |
| `service` | 5.1 識別情報とライフサイクル | Service | seller-set |
| `properties` | 5.2 在庫 | Object | selectable |
| `content_scope` | 5.2 在庫 | ContentScope | seller-set |
| `availability` | 5.2 在庫 | Availability | derived |
| `audiences` | 5.3 ターゲティング | Object | selectable |
| `geo` | 5.3 ターゲティング | Object | settable |
| `daypart` | 5.3 ターゲティング | Object | settable |
| `formats` | 5.4 クリエイティブ | Object | selectable |
| `specs` | 5.4 クリエイティブ | Array[FormatSpec] | mixed |
| `creative_delivery` | 5.4 クリエイティブ | Object | seller-set |
| `assets[]` | 5.4 クリエイティブ | Array[Asset] | supplied |
| `pricing[]` | 5.5 取引条件 | Array[PriceEntry] | mixed |
| `commitment` | 5.5 取引条件 | Object | mixed |
| `flight` | 5.5 取引条件 | Object | settable |
| `hold_terms` | 5.5 取引条件 | Object | seller-set |
| `guarantee` | 5.5 取引条件 | Object | requestable |
| `measurement` | 5.5 取引条件 | Object | selectable |
| `cancellation_policy` | 5.5 取引条件 | Object | selectable |
| `exclusivity` | 5.5 取引条件 | Object | selectable |
| `preemption` | 5.5 取引条件 | Object | seller-set |
| `transaction_mechanism` | 5.6 引き渡し | Object | selectable |
| `reporting` | 5.6 引き渡し | Object | selectable |
| `external_references[]` | 5.6 引き渡し | Array[ExternalReference] | derived |
| `billing` | 5.6 引き渡し | Object | seller-set |

---

## 付録 B — マーカー別のフィールド

| マーカー | 数 | 意味 | フィールド |
| :--- | :--- | :--- | :--- |
| immutable | 7 | 作成時に 1 度だけ設定。どちらの当事者も変更できない。 | `proposal_id`、`seller`、`issued_to`、`issued_from`、`line_item_id`、`channel`、`medium` |
| seller-set | 12 | セラーが設定し、`draft` または `published` の間は改訂できる。 | `name`（プロポーザル）、`offer_window`、`sold_as`、`description`、`case_studies[]`、`name`（ラインアイテム）、`service`、`content_scope`、`creative_delivery`、`hold_terms`、`preemption`、`billing` |
| selectable | 8 | バイヤーが宣言されたセットから選ぶ。合意なしに確定。 | `properties`、`audiences`、`formats`、`measurement`、`cancellation_policy`、`exclusivity`、`transaction_mechanism`、`reporting` |
| settable | 3 | バイヤーが宣言された範囲内で値を設定する。合意なしに確定。 | `geo`、`daypart`、`flight` |
| supplied | 1 | バイヤーがデータや成果物を提供する。 | `assets[]` |
| requestable | 1 | バイヤーが宣言された範囲外を求めることができる。セラーの合意が必要。 | `guarantee`。他のフィールド内の requestable なキー: `creative_delivery.due`、`commitment.bounds[]`、`pricing[].gross_rate` |
| derived | 8 | 計算される。どちらの当事者も直接は設定しない。 | `version`、`status`（プロポーザル）、`assent[]`、`negotiation_history[]`、`status`（ラインアイテム）、`hold`、`availability`、`external_references[]` |
| mixed | 3 | サブフィールドが異なるマーカーを持つ。各節を参照。 | `specs`、`pricing[]`、`commitment` |

### この分布が示すこと

43 のフィールドのうち、**13 はバイヤーだけが触れるもの**です（`selectable` 8、`settable` 3、`supplied` 1、`requestable` 1）。さらに `mixed` である `commitment` もバイヤーの書き込みを受け付けます。残りの 30 は `seller-set`、`immutable`、`derived`、`mixed` のいずれかです。

フィールド全体として requestable なのは `guarantee` の 1 つだけで、他のフィールド内の requestable なキーが 3 つあります（`creative_delivery.due`、`commitment.bounds[]`、`pricing[].gross_rate`）。セラーの合意を必要とするのはこの 4 つだけです。バイヤーが触れるそれ以外のものはすべて、セラーが事前に宣言した範囲に対して確定します。この比率こそが設計上の主張です。構成は制約充足であり、交渉は例外です。

---

## 付録 C — フォーマットレジストリ 2026.1

IAB Tech Lab フォーマットレジストリ（§ 5.4.1）の初期版で、レジストリバージョン `2026.1` として本仕様とともに公開されます。ラインアイテムはフォーマットをその ID で指定し、`specs[].registry_version` に `2026.1` を記録します（§ 5.4.2）。

- ID は `<namespace>/<name>` の形で、チャネルごとの名前空間を持ちます: `display/`、`video/`、`ctv/`、`audio/`、`native/`、`dooh/`、`ooh/`、`linear/`、`print/`。`custom/<line_item_id>` は `custom_unit` サービスラインアイテムが制作するユニットを指し、レジストリには含まれません。
- ID の意味が変わることはありません。新しいエントリは、本仕様のリリースの合間に公開される新しいレジストリバージョンで追加されます。削除されたエントリは廃止（retired）と記され、引き続き解決できます。
- 各エントリは、その値の出典となる標準を持ちます。あるチャネルに IAB 標準がない場合、エントリは従っている標準の策定団体を示すか、そのグループを後のレジストリバージョンに委ねます。
- セラーはエントリを厳しくすることしかできません（§ 5.4.2）。

### C.1 display/

出典: IAB New Ad Portfolio, Flexible Size and Fixed Size Ad Specifications（IAB Tech Lab、2017 年。固定サイズのリストは 2019 年に更新）。サイズの単位は dp、ファイル容量は初回ロード / サブロード（kB）です。

フレキシブルユニット（サイズ範囲を伴うアスペクト比）:

| ID | アスペクト比 | 最小サイズ | 最大サイズ | 最大容量（kB） | 置き換え対象 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `display/2x1` | 2:1 | 900x450 | 1800x900 | 250 / 500 | Half Page |
| `display/2x1-small` | 2:1 | 300x150 | 450x225 | 100 / 200 | — |
| `display/2x1-xsmall` | 2:1 | 200x100 | 300x150 | 50 / 100 | 120x60 |
| `display/4x1` | 4:1 | 900x225 | 1800x450 | 250 / 500 | 970x250 Billboard |
| `display/6x1` | 6:1 | 300x50 | 450x75 | 50 / 100 | 300x50, 320x50 Smartphone Banner |
| `display/8x1` | 8:1 | 600x75 | 1200x150 | 150 / 300 | 728x90 Leaderboard |
| `display/10x1` | 10:1 | 900x90 | 1800x180 | 200 / 400 | 970x90 Super Leaderboard |
| `display/1x1` | 1:1 | 300x300 | 450x450 | 150 / 300 | 300x250 Medium Rectangle |
| `display/1x2` | 1:2 | 300x600 | 450x900 | 200 / 400 | 300x600 |
| `display/1x3` | 1:3 | 300x900 | 450x1350 | 250 / 500 | 300x1050 Portrait |
| `display/1x4` | 1:4 | 160x640 | 240x960 | 150 / 300 | 160x600 Skyscraper |
| `display/9x16` | 9:16 | 300x540 | 450x800 | 200 / 400 | — |
| `display/full-9x16` | 9:16 | 600x1067 | 900x1600 | 300 / 600 | 全面（縦） |
| `display/full-10x16` | 10:16 | 800x1280 | 1200x1920 | 300 / 600 | 全面（縦） |
| `display/full-2x3` | 2:3 | 300x450 | 450x675 | 200 / 400 | 全面（縦） |
| `display/full-3x4` | 3:4 | 600x800 | 900x1200 | 300 / 600 | 全面（縦） |
| `display/full-16x9` | 16:9 | 1067x600 | 1600x900 | 300 / 600 | 全面（横） |
| `display/full-16x10` | 16:10 | 1280x800 | 1920x1200 | 300 / 600 | 全面（横） |
| `display/full-3x2` | 3:2 | 450x300 | 675x450 | 200 / 400 | 全面（横） |
| `display/full-4x3` | 4:3 | 800x600 | 1200x900 | 300 / 600 | 全面（横） |

固定サイズ（フレキシブルユニットへの移行中だが、現在も広く取引されている）:

| ID | 名称 | サイズ（px） | 最大容量（kB） |
| :--- | :--- | :--- | :--- |
| `display/970x250` | Billboard | 970x250 | 250 / 500 |
| `display/728x90` | Leaderboard | 728x90 | 150 / 300 |
| `display/300x250` | Medium Rectangle | 300x250 | 150 / 300 |
| `display/300x600` | Half Page | 300x600 | 250 / 500 |
| `display/300x1050` | Portrait | 300x1050 | 250 / 500 |
| `display/160x600` | Skyscraper | 160x600 | 150 / 300 |
| `display/320x50` | Smartphone Banner | 320x50 | 50 / 100 |
| `display/300x50` | Smartphone Banner | 300x50 | 50 / 100 |
| `display/120x60` | 120x60 | 120x60 | 50 / 100 |
| `display/interstitial` | Mobile Phone Interstitial | 640x1136、750x1334、1080x1920 のいずれか | 300 / 600 |

### C.2 video/ と ctv/

出典: IAB Tech Lab Ad Format Guidelines for Digital Video and CTV（2022 年 8 月）。VAST で配信される、プリロール、ミッドロール、ポストロールのリニアなインストリーム広告です。推奨アスペクト比は 16:9 で、プレーヤーが対応していれば 4:3、21:9、正方形、縦型も使えます。各広告は高・中・低のレンディションを提供し、CTV では高精細のレンディション（最大 1080p、パブリッシャーが受け付ける場合は 4K）を使います。

| ID | フォーマット | 尺 |
| :--- | :--- | :--- |
| `video/6s`, `ctv/6s` | リニア | 6 秒 |
| `video/15s`, `ctv/15s` | リニア | 15 秒 |
| `video/30s`, `ctv/30s` | リニア | 30 秒 |
| `video/60s`, `ctv/60s` | リニア | 60 秒（一般に受け付けられるが、使用は控えめ） |
| `video/bumper`, `ctv/bumper` | リニア、ショートフォーム | 3〜10 秒 |
| `video/long-form`, `ctv/long-form` | リニア、ロングフォーム | 1〜5 分 |
| `video/nonlinear-overlay`, `ctv/nonlinear-overlay` | コンテンツに重なるノンリニアのオーバーレイ | コンテンツと並行して表示 |
| `ctv/picture-in-picture` | ノンリニア: 広告とコンテンツを同時に画面に表示（ダブルボックスなど） | コンテンツと並行して表示 |
| `video/companion` | リニアまたはノンリニア広告のコンパニオンで、プレーヤーの外に表示。CTV ではエンドカードとしての場合を除き使用しない | — |

- インタラクティブなリニア広告の必須視聴部分は 15〜30 秒です。
- プレースメントの種類、スキップ可否、再生方法は、フォーマット ID ではなく、動画と CTV のプロファイル（§ 5.7.3、§ 5.7.4）にあります。

### C.3 native/

出典: IAB Tech Lab OpenRTB Native Ads Specification 1.2。ID は Native の `plcmttype` で、各プレースメントが必要とするアセットをエントリに記します。

| ID | ネイティブのプレースメント種別 | 必須アセット |
| :--- | :--- | :--- |
| `native/in-feed` | 1: コンテンツのフィード内 | タイトル、メイン画像、スポンサー表記 |
| `native/in-content` | 2: コンテンツの基本単位の中 | タイトル、メイン画像、スポンサー表記 |
| `native/outside-content` | 3: 中核コンテンツの外 | タイトル、メイン画像、スポンサー表記 |
| `native/recommendation` | 4: レコメンデーションウィジェット | タイトル、メイン画像、スポンサー表記 |

### C.4 audio/

出典: IAB Tech Lab VAST 4.x の音声広告。音声の尺を定める IAB のガイドラインはありません。以下のエントリは一般的な慣行に従ったもので、後のレジストリバージョンで音声サブグループとともに確認されます。

| ID | 尺 |
| :--- | :--- |
| `audio/15s` | 15 秒 |
| `audio/30s` | 30 秒 |
| `audio/60s` | 60 秒 |
| `audio/host-read-30s`, `audio/host-read-60s` | 番組のホストによる読み上げ: 30 秒または 60 秒 |

### C.5 dooh/

出典: アスペクト比と尺は IAB Tech Lab の Digital Video and CTV ガイドライン（C.2）、スクリーンのプレースメントは `Dooh` を伴う AdCOM 1.0 の `Placement`、会場種別はプロパティ上の OpenOOH 会場タクソノミー（§ 5.7.6）によります。ID はスクリーンの向きとスポットの尺を持ちます（§ 5.7.6）。

| ID | スクリーン | スポットの尺 |
| :--- | :--- | :--- |
| `dooh/16x9-6s`, `dooh/16x9-15s`, `dooh/16x9-30s` | 横型 16:9 | 6、15、30 秒 |
| `dooh/9x16-6s`, `dooh/9x16-15s`, `dooh/9x16-30s` | 縦型 9:16 | 6、15、30 秒 |
| `dooh/1x1-6s`, `dooh/1x1-15s`, `dooh/1x1-30s` | 正方形 1:1 | 6、15、30 秒 |
| `dooh/custom` | その他の形のスクリーン。解像度と尺は `specs` に記す | — |

- 静止画は、そのフォーマットの尺の 1 スポットとして数えます。10 秒などのスクリーン固有の他の尺は、後のレジストリバージョンで追加されます。

### C.6 ooh/

スタティックのポスターサイズを定める IAB 標準はありません。スタティックのサイズは各市場の標準（米国では OAAA、英国では SPACE）に従い、OOH ワーキンググループとともにレジストリバージョン 2026.2 で追加されます。それまでは、スタティックのラインアイテムは `ooh/custom` を使い、サイズ、裁ち落とし、素材を `specs` に記します。

### C.7 linear/

出典: 放送のスポット尺。2026 年 12 月 11 日のリニア TV セッションで決定されました。

| ID | スポット尺 |
| :--- | :--- |
| `linear/15` | 15 秒 |
| `linear/30` | 30 秒 |
| `linear/60` | 60 秒 |

### C.8 print/

印刷のユニットを定める IAB 標準はありません。以下は印刷ワーキンググループによる初期の ID です。仕上がりサイズ、裁ち落とし、セーフエリア、カラープロファイル、PDF/X 規格は各出版物のものを `specs` に記します。

| ID | ユニット |
| :--- | :--- |
| `print/page-full`, `print/page-half`, `print/page-third`, `print/page-quarter`, `print/page-sixteenth` | ページ単位 |
| `print/spread` | 見開き 2 ページ |
| `print/space-column` | 新聞のスペース。段数とミリで表し、`per_mm` で価格が付けられます |
| `print/insert-loose`, `print/insert-bound`, `print/insert-glued` | 折込・綴じ込み・貼付 |
| `print/special` | 観音開き、カバーラップ、サンプリング、型抜き |
