---
title: "AAMP 概要"
sidebarTitle: "AAMP 概要"
description: "IAB Tech Lab の Agentic Advertising Management Protocols（AAMP）の概要。取り組みの範囲、各リポジトリの位置づけ、本サイトで掲載している AAMP 関連ドキュメントをまとめています。"
---

> このページは、本サイト向けに APTI が作成した解説です。IAB Tech Lab の公式ドキュメントではありません。AAMP の正式な説明は [AAMP ハブリポジトリ](https://github.com/IABTechLab/AAMP) を参照してください。

## AAMP とは

AAMP（Agentic Advertising Management Protocols）は、IAB Tech Lab が広告エコシステムと連携して進めているエージェント関連の取り組みすべてを束ねる包括的なイニシアチブです。デジタル広告において、AI エージェントがバイヤーやセラーに代わって取引を行う「エージェント型取引」を支えるオープンソースのフレームワークとして開発されています。

AAMP は単一の固定された仕様ではありません。各コンポーネントはそれぞれ独立したリポジトリで管理され、個別にセマンティックバージョニングされます。リリースは GitHub のタグとリリースノートで公開され、リポジトリ間の整合はガバナンス上の調整によって取られます。AAMP ハブは安定版のリリースを参照します。

## リリースの流れ

| リリース | 時期 | 主な内容 |
| :--- | :--- | :--- |
| AAMP 2.0 | 2026 年 4 月 | 取引に使える Buyer Agent / Seller Agent SDK（[発表](https://iabtechlab.com/aamp-2-0-release-brings-transaction-ready-buyer-and-seller-agent-sdks/)） |
| AAMP 2.3 | 2026 年 7 月 30 日 | エンタープライズ向け基盤、プライバシー面のデューデリジェンス、価格面のセーフガード（[発表](https://iabtechlab.com/press-releases/iab-tech-lab-releases-aamp-2-3-bringing-enterprise-grade-infrastructure-and-privacy-diligence-to-agentic-advertising/)） |
| AAMP 3.0 | 2026 年 9 月 22 日（ドラフト） | OpenProposal をパブリックコメント向けに公開（[発表](https://iabtechlab.com/press-releases/iab-tech-lab-introduces-aamp-3-0-with-openproposal/)） |
| OpenProposal 1.0 | 2026 年 12 月 16 日 | パブリックコメントを反映した AAMP 3.0 中核オブジェクトの Version 1.0 |

## AAMP のリポジトリ

AAMP ハブには次のリポジトリが掲載されています。

| リポジトリ | 役割 | 本サイトでの掲載 |
| :--- | :--- | :--- |
| [Agentic Direct](https://github.com/IABTechLab/agentic-direct) | エージェント間のやり取りを担う中核の通信フレームワークとオーケストレーション層。OpenDirect 2.1 を A2A と MCP で扱う | [Agentic Direct](/docs/ja/agentic-direct)（リファレンス実装） |
| [Buyer Agent](https://github.com/IABTechLab/buyer-agent) | デマンドサイドのエージェントのロジックと意思決定ワークフローのリファレンス実装 | [Buyer Agent](/docs/ja/buyer-agent)、[アーキテクチャ](/docs/ja/buyer-agent-architecture) |
| [Seller Agent](https://github.com/IABTechLab/seller-agent) | サプライサイドの調整とマーケットプレイスでのやり取りのリファレンス実装 | [Seller Agent](/docs/ja/seller-agent)、[アーキテクチャ](/docs/ja/seller-agent-architecture) |
| [OpenProposal](https://github.com/IABTechLab/OpenProposal) | パブリッシャーが広告商品やパッケージを定義し、RFP への回答として表現するための標準 | [OpenProposal 1.0](/docs/ja/openproposal-1.0)、[変更履歴](/docs/ja/openproposal-1.0-changelog)、[未解決の論点](/docs/ja/openproposal-1.0-open-questions) |
| [Registry Agent（サンプル）](https://github.com/IABTechLab/registry-agent-example) | Tech Lab の Agent Registry を使ったエージェントの検出・登録・連携のサンプル | [Registry Agent](/docs/ja/registry-agent)（サンプルコード） |
| [Agentic RTB Framework（ARTF）](https://github.com/IABTechLab/agentic-rtb-framework) | ホストプラットフォーム内で動作し、オーケストレーション側のプラットフォームから直接呼び出されるエージェントサービスの基盤 | [Agentic RTB Framework 1.0](/docs/ja/agentic-rtb-framework-1.0/ja) |
| [Agentic Audiences](https://github.com/IABTechLab/agentic-audiences) | 広告エージェント間で埋め込み（アイデンティティ・コンテキスト・強化の各シグナル）を交換するためのオープンプロトコル | [Systems and Models](/docs/ja/agentic-audiences-systems-and-models)、[Embedding Exchange](/docs/ja/agentic-audiences-embedding-exchange)、[Embedding Taxonomy](/docs/ja/agentic-audiences-embedding-taxonomy) |

バイサイドとセルサイドのプラットフォーム間でディール情報を同期する [Deals API 1.0](/docs/ja/deal-api-1.0) は、AAMP における「Agentic Deals」の基盤となる仕様であり、本セクションに含めています。

## 本セクションのドキュメント

- **OpenProposal 1.0**：AAMP 3.0 の中核オブジェクト。何が売買されるのかを、最初のブリーフから拘束力のある取引条件まで記述します。
- **OpenProposal 変更履歴・未解決の論点**：Draft 1 から 1.0 への変更点と、Draft 1 の未解決の論点それぞれの結論です。
- **Agentic RTB Framework 1.0**：OpenRTB およびデジタル広告におけるエージェント駆動型コンテナの仕様です。
- **Deals API 1.0**：プラットフォーム間でディール情報を同期するための API 仕様です。
- **Agentic Audiences システムとモデル**：Agentic Audiences のエンドツーエンドのアーキテクチャです。
- **Agentic Audiences Embedding Exchange（Draft v0.1）**：エージェント間で埋め込みを交換するためのワイヤーフォーマットです。
- **Agentic Audiences Embedding Taxonomy（Draft v0.1）**：Agentic Audiences で交換される埋め込みの分類体系です。

Agentic Direct、Buyer Agent、Seller Agent、Registry Agent の各リポジトリは、仕様書ではなくリファレンス実装です。本サイトでは主要なドキュメントを「リファレンス実装」に掲載しています。ページ内のコマンドやコードは各リポジトリを指します。

- **Agentic Direct**：OpenDirect v2.1 向けの A2A と MCP によるオーケストレーションです。
- **Buyer Agent・Seller Agent**：各 SDK のトップページとアーキテクチャの概要です。その他のガイドや API リファレンスは、[Buyer Agent](https://iabtechlab.github.io/buyer-agent/) と [Seller Agent](https://iabtechlab.github.io/seller-agent/) のドキュメントサイト（英語）を参照してください。
- **Registry Agent**：Tech Lab の Agent Registry を使うエージェントのサンプルです。原文リポジトリにはライセンスの記載がありません。
