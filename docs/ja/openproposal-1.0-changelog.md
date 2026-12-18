---
title: "OpenProposal 変更履歴"
sidebarTitle: "OpenProposal 変更履歴"
description: "OpenProposal 仕様の変更履歴。3.0 Draft 1（2026-09-22）から Version 1.0（2026-12-16）までの変更点。"
---

# このドキュメントについて

| 項目 | 内容 |
|------|------|
| 翻訳 | Advertisers and Publishers Transparency Initiative (APTI) |
| 原著者 | IAB Technology Laboratory (IAB Tech Lab) |
| 原文 | [OpenProposal CHANGELOG](https://github.com/IABTechLab/OpenProposal/blob/e025a7e/spec/CHANGELOG.md) |
| ライセンス | [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/) |

※この翻訳は、IAB Tech Lab による公式なものではありません。翻訳の正確性については翻訳者が責任を負います。本文中の #33 などの番号は [OpenProposal の Issue](https://github.com/IABTechLab/OpenProposal/issues) を、§ 番号は [OpenProposal 1.0](/docs/ja/openproposal-1.0) の節を指します。

***

OpenProposal 仕様の変更点です。規範的な変更にはすべて、その原因となった Issue を記載しており、コメントの記録と仕様の履歴が対応するようにしています。

## [Unreleased]

まだありません。

## [1.0] — 2026-12-16

Draft 1 に寄せられたパブリックコメントをもとに改訂し、2026 年 12 月 10 日〜15 日に決定した内容です。特に記載がない限り、互換性のない変更（breaking）です。

- 1.0 リリースに合わせてステータス欄を更新。§ 1.1 に § 5.6.1 のディールメカニズムを列挙（オープンオークションは削除）。§ 7 と § 8 を最新化。互換性を壊さない変更。
- サービスのラインアイテム：`deliverable` に `creative_asset`、`printed_material`、`installation` を追加。`custom_unit` は `spec` を持つ。`custom/<line_item_id>` を名前空間として掲載。
- `pricing_id` は、後のバージョンで別の `cost_method` や `currency` に再利用してはならない（MUST NOT）。
- 新しい `issued_to.advertiser.categories[]`（Ad Product Taxonomy）。`ad_policy` と `exclusivity` に照らしてチェックされる。
- OOH：`ooh.frames` を規範的なキー表に移動。`ooh.shareoftime` は静的とデジタルの両方に適用。`ooh.framecount` と `ooh.slots_per_loop` は settable の形を使用。CTV のアプリ ID は SHOULD。印刷のフォーマット一覧を付録 C に合わせた。
- 例：Interval の終端は排他的な午前 0 時とし、シートとカタログ ID を一致させ、オーディオの例に必須フィールドを含めた。互換性を壊さない変更。
- § 5.7.1 で `frequency_cap`（settable の `{ basis, count, period }`）と `device`（selectable、AdCOM Device Types）の形を規定。`environments`、`activation_route`、`third_party_tags` は 1.1 まで Reserved。
- § 5.7.1：アドレサブルなリニア TV の `device` と `addressable_scale` は 1.1 で追加予定。
- 印刷の折り込み向けに新しいコスト方式 `per_thousand_copies` を追加。
- リニア TV：アセットは `creative_id` を持たなければならない（MUST）。`external_references[]` のトラフィックオーダーのエントリは SHOULD。
- リニア TV、印刷、アプリ内のキー表に、各キーのマーカーを明記。
- `commitment.basis` に、シェア・オブ・ボイスのライン向けの `share` を追加。
- § 4.1.8（`negotiation_history[]`）に理由コードを列挙。未知のコードは `other` として読む。
- § 4.1.6：firm エントリの `price_valid_until` が有効な間、`offer_window.end` をそれより前に動かしてはならない（MUST NOT）。
- § 4.3：オープンなステータスを定義し、`sold_out` のロールアップ規則を適用。
- § 4.1.5：`linear_tv.rotation`、`ooh.frames`、`print.material_reference` を拘束力のある記録から除外。これらはディールの後に書き込まれる。
- § 5.5.2：`commitment.bounds[]` はオファーとともに公開される。バイヤーが確約するまで存在しないのは、バイヤーのキーと `derived` だけ。
- § 2.2：コレクションから選んだ内容は、確約の前に、バイヤーが確約するバージョンの中に完全な形で書き出す。これにより双方の `record_digest` が同じテキストを対象にする。
- リクエスト可能なキーを明記：`guarantee` フィールドに加え、`creative_delivery.due`、`commitment.bounds[]`、`pricing[].gross_rate`（§ 3、付録 B）。
- § 3 で `mixed` マーカーを定義。`commitment` は `mixed`：`bounds[]` は seller-set、`derived` は derived、バイヤーのキーは settable（12 月 11 日）。
- § 2：受信側は、仕様が定義していないキーを無視しなければならず（MUST）、それを条件として扱ってはならない（MUST NOT）（#33）。
- § 5.7.1 で `buyer_supplied` を定義：`segments[]` はセラーのオーディエンスを絞り込み、`suppression_list { list_id, match_key }` は `audiences.excluded[]` と同様に人を除外する。
- **新規：コアとチャネルプロファイル**（§ 2.3）、**共通型** Party、Interval、TaxonomyRef（§ 2.4）、**§ 9 セキュリティに関する考慮事項**（#155）：型付きフィールドが優先され、自由記述テキストがエージェントに指示を与えることはない。
- `proposal_id`：セラーのみが発行する。規則は § 4.1.1（#31、#24、#73）。
- `version`：提示条件の規則と凍結（§ 4.1.2）（#64、#140）。
- `seller` が `seller_id` と `seller_name` を置き換え（#139）。
- `type` を削除。`brief_ref` を削除（#34）。
- 新しい `issued_to` と `issued_from`（§ 4.1.4）。
- `assent` は `record_digest` 付きの `assent[]` に変更（#142、#63、#45）。WS1 への参照は削除し、署名は OpenProposal Trust Layer に移動。
- `offer_window` が `valid_from` / `valid_until` を置き換え（#37、#157）。
- パッケージング用の新しい `sold_as`：一括または個別、最低条件、バンドル価格、アンロック（#6、#23、#86）。連動執行、`requires`、`min_commitment` を置き換え、#70 と #154 に取って代わる。
- `negotiation_history[]`：新しいアクション、`paths[]`、理由コード、エラーとオプション（#140、#130）。
- `description` は最大 10,000 文字の構造化されたピッチに。`specifications`、`best_for[]`、`not_suitable_for[]`、`seasonality_notes` を削除。
- 新しい `case_studies[]`（§ 4.2.1）。互換性を壊さない変更。
- 新しい § 4.3 ライフサイクル（#65、#140、#35）。
- ラインアイテム：`line_item_id` の規則。新たに REQUIRED の `name`。`channel` の値を改訂し、`dooh` は `ooh` に（#119、#148）。新しい `service` ラインアイテム。
- `properties`：すべてのチャネルで共通の Property の形：`seller_relationship`、`child_audience`、型付きの `ids[]`、`content_languages[]`、`content_categories[]`、`location`、`units`、およびリスト上の `total_count`（#88、#97、#43、#17、#149）。どの ID 型が必須かはプロファイルが定める。プロパティにチャネル固有のキーは持たせない（12 月 11 日）。
- `linear_tv`（`medium`: traditional、addressable）と `print`（`medium`: newspaper、magazine）を 1.0 の正式なチャネルに。`medium` は、それを持つすべてのチャネルで共通のラインアイテムのフィールド（12 月 11 日）。
- § 8 未解決の論点：OQ-1、OQ-2、OQ-4、OQ-6 は回答済み、OQ-3 は 1.1 に延期、OQ-7 は未解決のまま。WS4 への参照を削除（#2、#3、#4、#5、#7、#36）。互換性を壊さない変更。
- `issued_to`：ルートのノードは、ads.txt の役割を持ち、ビッドリクエストを保持する企業のみ。Deals API 1.0 の Curation オブジェクトに由来する新しい `curation`。リアルタイムの `source.schain` 検証は必須（12 月 11 日）。
- § 3：selectable フィールドに `selected[]`（バイヤーの選択）と `available_from` コレクションを追加し、エントリごとの `catalog_ref`（§ 2.2）を置き換え（#3、#9、#129、#141）。settable フィールドは `{ allowed, default, value }`。`included[]` は常にセラーの基本セットを意味する（12 月 11 日）。
- プロポーザルのステータスのロールアップに `sold_out` を追加（§ 4.3）。
- ラインアイテムを Identity & Lifecycle、Inventory、Targeting、Creative、Terms、Handoff に再編。§ 5.8 Transaction eligibility を削除（`visibility`、`required_credentials[]`、`terms_acceptance_required` はプロポーザルから外れ、`eligible_bidders[]` は `issued_to.route.allowed_seats[]` に）（12 月 11 日）。
- PR #143 に由来する新しい `hold`（§ 5.1.3）と `hold_terms`（§ 5.5.4）。#164 による拡張を含む（#66）。`hold_status` を置き換え。
- Inventory：`content_detail` を `content_scope` に改名（§ 5.2.2）。`availability` を Inventory に移動（§ 5.2.3）。新しい `property.ad_policy` が `creative_policy` を置き換え（#53、#134）。`environments` はデジタルのプロファイルに移動。
- Targeting：`audiences` に `groups[]` と `excluded[]` を追加（#91、PR #151、12 月 14 日）。`geo` と `daypart` は型付きの形に（§ 5.3）。`device`、`frequency_cap`、`addressable_scale`、`activation_route`、`buyer_supplied` はプロファイルに移動。
- Creative：フォーマットは 1 つのバージョン付きフォーマットレジストリから取る（#5、#104）。`specs` は `registry_version` を固定し、条件を厳しくする方向にのみ変更できる（#87）。`creative_delivery` に `method`、`destination`、`due`、`review` を追加し、`materials_due` と `approval` を置き換え（#78、#125）。`revision` と `made_with` を持つ共通の `assets[]` の形（#32、#122、PR #152）。`production` はサービスのラインアイテムに。
- Terms：`pricing[]` のエントリは `pricing_id` で名付けられた選択肢で、`cost_method` の語彙、`agency_commission`、派生値の `net_rate`（`seller_rate` を置き換え）、`min_rate`（`floor` を置き換え）を持つ（#94、#103、#16、#19、PR #146）。firm エントリがレビューフラグを置き換え（#67、PR #140）。`commitment` に `bounds[]`（`commitment_bounds` と `min_spend` を置き換え）、`pricing_id`、`weeks[]`、`seats[]`、`derived` を追加し、`idempotency_key` とフライト日付を削除（#126、#127、#128）。新しい `flight`。新しい `guarantee` が `committed_metrics[]`、`delivery_type`、`shortfall_remedy` を置き換え（PR #147、#93、#163）。`measurement_source` は `invoiced_on` を持つ `measurement` に（#38、#95）。PR #146 に由来する `cancellation_policy`、`exclusivity`、新しい `preemption`（#85、#98）。
- Handoff：`transaction_mechanism` は任意で、省略時は `direct_io`。PR #145 の対応表を採用。`buying_route`、`serving_platform`、`deal_id_issuance`、`buyer_requirements`、`correlation_id`、`supported_order_systems[]` を削除。`serving_mode` はプロファイルに移動（#101、PR #150）。`external_references[]` は `reference_type` を持つ（#124、#132、#68）。`reporting` はレポートの種類とともに Handoff に移動（PR #147）。`billing` は `{ invoicing_party, invoice_period, over_delivery }`（#7、#163）。
- デジタルのプロファイル：クリエイティブの検査やプレビューで本番の通知を発火させてはならない（#42、PR #118、12 月 14 日）。§ 5.7 で Provisional なプロファイルのフィールドを明記（12 月 14 日）。
- **§ 5.7 でチャネルプロファイルを公開**（12 月 15 日）：ディスプレイ、動画、CTV、オーディオ（Provisional）。屋外広告（Normative、静的 OOH の追加分は Reserved）は 11 月 18 日と 12 月 9 日の OOH ワーキングセッションに基づく（#49、#96、#125、#148、#149）。リニア TV、印刷、アプリ内の追加分（Provisional）。プロファイルのキーのステータスとして Normative、Provisional、Reserved を定義。`environments`、`device`、`frequency_cap`、`addressable_scale` は OOH には適用されない。オーディオの `environments` はストリーミングのみ。
- OOH：すべての OOH プロパティは、`frame` ID（1 つの面またはスクリーン）か `venue` ID（1 単位として販売される場所またはグループ）のいずれかと、`content_categories[]` 内の DOOH 会場タクソノミー（OpenOOH 1.2）のエントリを 1 つ持つ。OOH の `line_type`、`service`、`bills_on` はコアのサービスラインアイテムに置き換え。`screens[]` はプロパティに。スポットの長さは `dooh/*` フォーマットのエントリで表す。
- § 5.1.2：サービスラインアイテムの CPM は、その `applies_to[]` のラインアイテムで配信されたインプレッションを数える（12 月 15 日）。互換性を壊さない変更。
- § 5.2.1：`app` プロパティは、デベロッパーのドメイン上の app-ads.txt に照らしてチェックされる（#165 のコメント、12 月 15 日）。互換性を壊さない変更。
- § 5.6.2：`ReportingOption` に任意の `evidence[]` を追加（#165 のコメント、12 月 15 日）。互換性を壊さない変更。
- § 5.5.1：リニアのスポット向けに新しい `cost_method` の値 `per_unit` を追加（12 月 11 日）。
- 新しい付録 C：フォーマットレジストリ 2026.1。IAB New Ad Portfolio（ディスプレイ）、IAB Tech Lab Digital Video and CTV Ad Format Guidelines（動画、CTV、DOOH の長さとアスペクト比）、OpenRTB Native 1.2（ネイティブ）をもとに作成。オーディオ、リニア、印刷の初期 ID を収録。静的 OOH のサイズは 2026.2 で追加予定。`dooh/` はレジストリの名前空間（#5、#104、12 月 15 日）。
- § 5.1.1、§ 5.7.6：OOH のオーディエンスカレンシーとして、Geopath と Route に並べて MOVE（オーストラリア）を記載（#165 での jaanijuk の指摘、12 月 15 日）。互換性を壊さない変更。
- § 5.2.1：PropertyId の `type` に `frame`（OOH の 1 つの面またはスクリーン）を追加。`venue` は、駅のように 1 単位として販売される場所またはグループを意味するようになった。場所の種類は引き続き `content_categories[]` で表す（#165 での premesh の指摘。OpenOOH の signage-properties ドラフトに合わせた、12 月 15 日）。
- § 2.4：Interval は `start` を含み `end` を含まない。これはすべてのフライト、オファー期間、ホールド、レポート期間に適用される（#165 での jaanijuk の指摘、12 月 15 日）。深夜 0 時や時刻の切り替えをまたぐ現地暦日単位の価格設定（#146 の `calendar_zone`）は 1.1 で追加予定。
- § 5.1.3 ホールド：1 つのラインアイテムにつきホールドは 1 つで、セラーが新しい構成を認めた場合にのみ置き換えられる。同一のリクエストは延長として扱う。ホールド終了後のリクエストは新しいホールドを開始する。ホールドを維持できるのは、ホールドされた構成に対する確約のみ（#165 での jaanijuk の指摘、12 月 15 日）。
- § 5.5.1 firm エントリ：受け入れ済みの独占条件が適用され、かつ広告主のカテゴリを確認できない場合（`category_unknown`）にも、セラーは辞退してもよい（MAY）（#165 での jaanijuk の指摘、12 月 15 日）。
- § 4.1.5：`record_digest` の規則：拘束力のある記録とそこから除外されるパス、RFC 8785 の正規形、`sha256:` ダイジェスト、バイト単位での再計算、`record_mismatch`（#142、#63、#45、12 月 15 日）。署名は引き続き Trust Layer で扱う。
- シートは、3 か所すべてで 1 件ずつの `{ platform, seat_id }` エントリとする。DSP ごとにまとめるのはハンドオフ時のみ（PR #145 のグループ化された SeatRef を検討した上での決定、12 月 15 日）。互換性を壊さない変更。
- § 5.7.6：#148 と #150 での定義どおり、`ooh.serving_mode` のマーカー `seller-set` を明記。プロファイルを統合した際にマーカーが抜けていた。互換性を壊さない変更。

## [3.0-draft-1] — 2026-09-22

パブリックコメント用に公開した最初のドラフト。ワーキンググループの文書から、規範的な変更なしに移植したもの。

それ以前のワーキングドラフトからの主な変更点:

- `audience_pricing` を**削除**し、任意の `selectable` フィールドの `pricing` キーに一般化（§ 3.1）。
- フィールドごとの可変性マーカーを導入（§ 3）。未解決の論点 OQ-1 を参照。
- 継承しないことを明示する規則（§ 2）：ラインアイテムはそれぞれ完全に自己完結する。
- ラインアイテムの判別子として `channel` を追加。`committed_metrics[]` は、チャネルごとにスキーマを分けるのではなく、`{ metric, value, basis }` の組に一般化。
