---
title: "OpenProposal 未解決の論点"
sidebarTitle: "OpenProposal 未解決の論点"
description: "OpenProposal Draft 1 が提起した 7 つの未解決の論点と、それぞれが Version 1.0 でどう扱われたか。"
---

# このドキュメントについて

| 項目 | 内容 |
|------|------|
| 翻訳 | Advertisers and Publishers Transparency Initiative (APTI) |
| 原著者 | IAB Technology Laboratory (IAB Tech Lab) |
| 原文 | [OpenProposal Open questions](https://github.com/IABTechLab/OpenProposal/blob/v1.0/docs/open-questions.md) |
| ライセンス | [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/) |

※この翻訳は、IAB Tech Lab による公式なものではありません。翻訳の正確性については翻訳者が責任を負います。§ 番号は [OpenProposal 1.0](/docs/ja/openproposal-1.0) の節を指します。

***

Draft 1 は、答えを出していない 7 つの問いを提起しました。1.0 では、OQ-1、OQ-2、OQ-4、OQ-5、OQ-6 に回答し、OQ-3 は 1.1 に延期、OQ-7 は未解決のままです。各項目に、どのような結論になったかを記載しています。

各論点には、[`open-question`](https://github.com/IABTechLab/OpenProposal/issues?q=label%3Aopen-question) ラベルの付いた追跡用の Issue があります。回答はその Issue にお寄せください。

---

### OQ-1 — フィールドごとの可変性は 3.0 に含めるべきか

**Issue:** [#2](https://github.com/IABTechLab/OpenProposal/issues/2)  ·  **仕様:** § 3、§ 5

§ 3 と § 5 では、構成（composition）をオブジェクトの一部としています。セラーが選択肢の範囲を宣言し、バイヤーはやり取りを往復させることなく、その範囲内で内容を確定します。代替案は、バイヤーがラインアイテムを丸ごと選び、それ以外はすべて往復のやり取りになるカタログ形式です。

**判断材料:** セラーからは、自社のインベントリを宣言された選択肢の範囲として実際に表現できるかどうかの証拠。バイヤーからは、その範囲内で確定することがモデリングのコストに見合うかどうかの証拠。

**1.0:** 回答済み（はい）。フィールドごとの可変性は維持されます。セラーが選択肢の範囲を宣言し、バイヤーはその範囲内で確定します（§ 3）。

---

### OQ-2 — セラーのカタログ（`catalog_ref`）は 3.0 に含めるべきか

**Issue:** [#3](https://github.com/IABTechLab/OpenProposal/issues/3)  ·  **仕様:** § 2.2

それとも、後のバージョンまでオブジェクトを完全にインラインのままにすべきでしょうか。`catalog_ref` を使うと、大きな品揃えでもコンパクトに表現できますが、その代わりに、ディスカバリーの際に参照を解決する手順と、セラーが運用しなければならないバージョン管理の仕組みが必要になります。

**判断材料:** 実際の品揃えがどれほど大きくなるか。また、セラーがすでにバージョン付きで変更不可のカタログエントリを管理しているのか、それとも新たに構築しなければならないのか。

**1.0:** 回答済み。エントリごとの `catalog_ref` は削除されました。selectable フィールドは、選択肢の取得元となるカタログを指定できます。バイヤーが選んだエントリは、ラインアイテムが `agreed` に達した時点で完全な形で書き出されます。

---

### OQ-3 — チャネルをまたいだ保証の比較可能性は未解決

**Issue:** [#4](https://github.com/IABTechLab/OpenProposal/issues/4)  ·  **仕様:** § 5.7

あるラインアイテムが `viewable_rate` を保証し、別のラインアイテムが `completion_rate` を保証する場合、購入側エージェントがそれらを比較したり、横断して最適化したりするための正規化された方法はありません。ドラフトは、3.0 でこれを扱えているかのように装うのではなく、未解決であることを明記しています。

**判断材料:** 実際のクロスチャネルのプランに耐えられる正規化の方法を持っている人がいるかどうか。あるいは、延期が正しい判断であるという確認。

**1.0:** 1.1 に延期。

---

### OQ-4 — フォーマットレジストリに `audio/*`、`ctv/*`、`dooh/*` のエントリがない

**Issue:** [#5](https://github.com/IABTechLab/OpenProposal/issues/5)  ·  **仕様:** § 5.4

`specs` はレジストリに判断を委ねていますが、そのレジストリは現時点で、宣言されたチャネルの半分について答えられません。3.0 の承認前にレジストリを拡張するか、フォーマット ID にレジストリのエントリがない場合にエージェントがどうすべきかを仕様で定める必要があります。

**判断材料:** レジストリの対象範囲についての確約とスケジュール、または代替となる動作の提案。

**1.0:** 回答済み。チャネルごとに名前空間を分けた、バージョン付きの IAB Tech Lab フォーマットレジストリを 1 つ用意し、仕様とともに公開します。

---

### OQ-5 — `min_line_items` フィールドは必要か

**Issue:** [#6](https://github.com/IABTechLab/OpenProposal/issues/6)  ·  **仕様:** § 2、§ 4

ドラフトでは、拘束力のある条件が連動執行を義務付けていない限り、プロポーザルの一部だけを購入できるとしています。バンドルの一括購入を求めるために、プロポーザルに明示的な `min_line_items` が必要でしょうか。それとも、それはバイヤーの裁量と拘束力のある条件に委ねるべきでしょうか。

**判断材料:** 一括で購入しなければならないバンドルをセラーが実際に販売しているかどうか。また、「拘束力のある条件」が十分に明確な手がかりになるかどうか。

**1.0:** `sold_as.minimum`（§ 4.1.7）で回答済み。

---

### OQ-6 — `payment_terms` と `invoicing_party` はカタログ参照にすべきか

**Issue:** [#7](https://github.com/IABTechLab/OpenProposal/issues/7)  ·  **仕様:** § 5.10

これらはセラーの品揃え全体で通常同じであるため、ラインアイテムごとに繰り返すのではなく参照にすべきではないか、という論点です。ただし、これは継承しないという規則（§ 2）と緊張関係にあります。`catalog_ref` は明示的に継承ではないとされていますが、使い勝手は継承に似ています。

**判断材料:** 実務上、`billing` が本当にラインアイテムごとに異なるかどうか（プロパティごとに異なる記録上の供給者や請求主体があるかどうか）。

**1.0:** 回答済み（いいえ）。`payment_terms` は OpenProposal から外れます（アカウント設定の事項であるため）。ラインアイテム上の `billing` に残るのは、誰が請求するか、請求期間、超過配信分を請求するかどうか、のみです。

---

### OQ-7 — `environments[]` は実際のインベントリで検証する必要がある

**Issue:** [#8](https://github.com/IABTechLab/OpenProposal/issues/8)  ·  **仕様:** § 5.2

列挙値 `web_desktop`、`web_mobile`、`app_mobile`、`ctv`、`dooh`、`audio_streaming` は提案されたものであり、実装経験から導かれたものではありません。

**判断材料:** セラーが実際のインベントリをこの列挙値に対応付け、当てはまらないものを報告すること。

**1.0:** 未解決のまま。

---

## このリストにはないが伝えておきたいこと

ドラフトに、ここで問われていない問題があると考える場合は、[Comment](https://github.com/IABTechLab/OpenProposal/issues/new?template=comment.yml) または [Change request](https://github.com/IABTechLab/OpenProposal/issues/new?template=change-request.yml) として提出してください。上記の問いは私たちが判断を決めかねていた点であり、検討対象をこれに限るものではありません。
