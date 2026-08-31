# 出力用テンプレート

PJの入口と開発文書の雛形を置きます。注意：`.template` の内容は、具体化するまで実効ルールとして扱いません。

[CATALOG.md](../CATALOG.md) の生成先と採用条件に従って配置します。
画像のAGENTS.mdに相当する雛形は [AGENTS.md.template](AGENTS.md.template) です。
ファイル内の相対リンクは生成先から解決する設計なので、この原本内ではなく出力先の構成に合わせて検証します。

| 雛形 | 記入する内容 |
| --- | --- |
| [AGENTS.md.template](AGENTS.md.template) | 憲法、スタック、フォルダ、主要コマンド、ルールへの地図 |
| [CLAUDE.md.template](CLAUDE.md.template) | Claude Codeから共通の地図を読む入口 |
| [REVIEW.md.template](REVIEW.md.template) | Claude向けにレビュー規則の全文を展開する入口 |
| [directory-README.md.template](directory-README.md.template) | 各フォルダの概要と注意点 |
| [project-context.md.template](project-context.md.template) | 目的、制約、担当、品質ゲート、未決事項 |
| [architecture.md.template](architecture.md.template) | 現行の構成と設計思想 |
| [operations-access.md.template](operations-access.md.template) | 運用環境があるPJの確認先、接続手順、閲覧権限、負荷制限、確認状況 |
| [adoption-report.md.template](adoption-report.md.template) | この原本から何を採用したかと検証結果 |
| [use-case.md.template](use-case.md.template) | 実装から独立した受入条件 |
| [adr.md.template](adr.md.template) | 設計判断と理由 |
| [change-record.md.template](change-record.md.template) | 変更時点の前提と検証を残す記録 |
| [test-brief.md.template](test-brief.md.template) | 実装を見ないテスト設計担当への依頼 |
| [review-report.md.template](review-report.md.template) | 成果物のレビューと人間の検収 |
| [rule.md.template](rule.md.template) | PJ固有の一トピックのルール |

`{{...}}` の定義は [PLACEHOLDERS.md](../PLACEHOLDERS.md) を参照します。
日常開発用の雛形をPJへ移すときは、必要なフィールドの説明もこのREADMEから引き継ぎます。
記入後の文書には、実際に確認したことだけを書きます。
「未記入」は未決や未実施と区別し、完了記録として提出しません。
