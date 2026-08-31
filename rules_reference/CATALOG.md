# 採用条件と生成先

ここにあるルールは選択肢の一覧です。
標準パスを既存PJの正本に統合した場合、AGENTS.md、相互リンク、文書雛形の参照先もまとめて書き換えます。

## トピック別ルール

「基本」は全PJで原則を保持する項目です。
実装しないPJでは、コード固有の例を成果物に合わせて省きます。
「条件付き」は、その対象が存在する場合に採用します。

| 原本 | 採用条件 | 標準の生成先 | 読むタイミング |
| --- | --- | --- | --- |
| [workflow.md](rules/workflow.md) | 基本 | `docs/rules/workflow.md` | 作業の開始と完了判断 |
| [architecture.md](rules/architecture.md) | 基本 | `docs/rules/architecture.md` | 構成、責務、依存の変更 |
| [coding.md](rules/coding.md) | コードや実行設定を持つ | `docs/rules/coding.md` | 実装、修正、リファクタリング |
| [testing.md](rules/testing.md) | 基本 | `docs/rules/testing.md` | 検証設計、テストの追加と実行 |
| [test-context-isolation.md](rules/test-context-isolation.md) | 基本 | `docs/rules/test-context-isolation.md` | 独立テスト担当への引き継ぎ |
| [review.md](rules/review.md) | 基本 | `docs/rules/review.md` | 成果物のAIレビューと人間検収 |
| [documentation.md](rules/documentation.md) | 基本 | `docs/rules/documentation.md` | 仕様、設計、実装の変更 |
| [agent-model-selection.md](rules/agent-model-selection.md) | 基本 | `docs/rules/agent-model-selection.md` | 担当、モデル、入力範囲を決めるとき |
| [security.md](rules/security.md) | 基本 | `docs/rules/security.md` | データ、権限、外部接続を扱うとき |
| [maintenance.md](rules/maintenance.md) | 基本 | `docs/rules/maintenance.md` | 構造の点検、負債解消 |
| [operations.md](rules/operations.md) | 本番、STGなどの運用環境を持つ | `docs/rules/operations.md` | 運用保守の質問、障害調査、データ状態や稼働状況の確認。コード変更がない場合も含む |
| [logging.md](rules/logging.md) | アプリや運用ログを持つ | `docs/rules/logging.md` | ログと例外処理の変更 |
| [database.md](rules/database.md) | 永続DBを持つ | `docs/rules/database.md` | データアクセスと移行の変更 |
| [api-compatibility.md](rules/api-compatibility.md) | 公開API、CLI、イベント等の契約を持つ | `docs/rules/api-compatibility.md` | 外部契約の変更 |

PJ独自の反復する問題があれば [rule.md.template](templates/rule.md.template) で追加します。
一度の例外を全PJ向けの禁止規則にせず、適用対象と検証可能な条件を明記します。

## 入口とPJ文書

| 雛形 | 標準の生成先 | 用途 |
| --- | --- | --- |
| [AGENTS.md.template](templates/AGENTS.md.template) | `AGENTS.md` | 個別最適化を避ける共通原則を含む憲法と、PJ固有の地図 |
| [CLAUDE.md.template](templates/CLAUDE.md.template) | `CLAUDE.md` | Claude Code使用時のみ |
| [REVIEW.md.template](templates/REVIEW.md.template) | `REVIEW.md` | Claudeでレビューする場合のみ。レビュー正本を展開 |
| [directory-README.md.template](templates/directory-README.md.template) | 管理対象の各フォルダの `README.md` | 一行の概要と注意点 |
| [project-context.md.template](templates/project-context.md.template) | `docs/project-context.md` | 目的、制約、役割、決まっていないこと |
| [architecture.md.template](templates/architecture.md.template) | `docs/architecture.md` | 現行構成と設計思想 |
| [operations-access.md.template](templates/operations-access.md.template) | `docs/operations-access.md` | operations採用時。環境別の接続先、認証方法、閲覧権限、負荷制限、確認状況 |
| [adoption-report.md.template](templates/adoption-report.md.template) | `docs/changes/rules-adoption.md` | 導入差分と採用表。再導入時は履歴を追記 |

`operations.md` を採用する場合は接続手順も具体化し、既存の運用手順書があればそこへ統合します。
運用環境が存在しない場合は非該当の理由を記録し、AGENTS.mdなどの接続手順への参照も除きます。
環境や権限が不明な場合は「判断待ち」とし、非該当や接続確認済みと取り違えません。

## 日常開発用の雛形

次の雛形は生成時にパスをPJへ合わせ、`docs/templates/` に配置します。
将来記入するフィールドは残し、そのフィールドの説明も一緒に移します。
未使用の雛形から、架空の機能仕様や完了記録を作りません。

| 雛形 | 記入した文書の標準保存先 | 作成するタイミング |
| --- | --- | --- |
| [use-case.md.template](templates/use-case.md.template) | `docs/specs/<use-case-id>.md` | ユースケースを定義するとき |
| [adr.md.template](templates/adr.md.template) | `docs/decisions/<decision-id>.md` | 後から理由を追う必要のある設計判断 |
| [change-record.md.template](templates/change-record.md.template) | `docs/changes/<change-id>.md` | 意味のある変更と検収の記録 |
| [test-brief.md.template](templates/test-brief.md.template) | `docs/specs/<use-case-id>-test-brief.md` | コードを渡さず独立テストを依頼するとき |
| [review-report.md.template](templates/review-report.md.template) | `docs/changes/<change-id>-review.md` | AIレビューと人間検収 |
| [rule.md.template](templates/rule.md.template) | `docs/rules/<topic>.md` | PJ固有ルールを追加するとき |

既存のPRテンプレートや設計管理の仕組みで同じ記録を残せる場合は、その形式へ統合してよいものとします。
採用表には、統合先と必要な情報がどこで管理されるかを記録します。
