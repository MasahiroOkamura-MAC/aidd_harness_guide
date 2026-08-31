# 参考資料と反映方針

ユーザーが提示した写真と箇条書きをもとに、PJで再利用できるテンプレートとして再構成しました。
書籍の全文転記ではなく、写真で確認できる章立て、責務の分け方、検証の観点を反映しています。
写真内のサンプルにある製品名、言語、コマンド、業務領域は共通の必須条件にしていません。
元写真はこのフォルダへ同梱しておらず、参照パックの利用に添付ファイルへのアクセスは不要です。

## 写真との対応

| 写真 | 確認できる範囲 | 主な反映先 |
| --- | --- | --- |
| IMG_4120.JPG | pp.238–239、AGENTS.mdの実物例 | [AGENTS.md.template](templates/AGENTS.md.template)：スタック、構成、コマンド、参照表 |
| IMG_4121.JPG | pp.240–241、アーキテクチャとテスト | [architecture.md](rules/architecture.md)、[testing.md](rules/testing.md) |
| IMG_4122.JPG | pp.242–243、テストの続きとレビュー | [testing.md](rules/testing.md)、[review.md](rules/review.md) |
| IMG_4123.JPG | pp.244–245、ロギングとデータベース | [logging.md](rules/logging.md)、[database.md](rules/database.md) |
| IMG_4114.JPG | pp.204–205、テストを安全網にする定期点検 | [maintenance.md](rules/maintenance.md) |
| IMG_4105.JPG | 図7.3、常時と条件付きのコンテキスト読み込み | [AGENTS.md.template](templates/AGENTS.md.template)、[TOOLING.md](TOOLING.md) |
| IMG_4103.JPG | 7.1.2、エージェント向けREADMEの役割 | [AGENTS.md.template](templates/AGENTS.md.template)、[directory-README.md.template](templates/directory-README.md.template) |
| IMG_4104.JPG | p.165、一トピック一ファイルのルール分類 | [CATALOG.md](CATALOG.md)、[rules/README.md](rules/README.md) |

## ユーザーの方針との対応

| 方針 | 反映先 |
| --- | --- |
| 憲法と地図、フォルダREADME、開発前の壁打ち | AGENTS雛形、生成手順、architecture、workflow |
| モデルを組み合わせて最適化する | agent-model-selection：役割、入力、品質、許可、費用で選択 |
| テスト担当に実装のコンテキストを渡さない | test-context-isolation、test-brief雛形 |
| 鮮度を保ち、過去の前提を残す | documentation、change-record雛形 |
| 設計書とコードの一貫性、二枚舌を防ぐ | documentation、現行設計とADRの雛形 |
| 一ファイル一責務、DRY、固定文字列のベタ書やマジックナンバーによる個別最適化を避ける、全体最適 | AGENTS雛形の憲法、architecture、coding |
| 理解負債をテスト精度で抑え、人間が定義と検収を担う | testing、review、project-context雛形 |
| 定量テストと定性レビュー、成果物を評価する | testing、review、review-report雛形 |
| CodexのReview guidelines、ClaudeのREVIEW.md | AGENTS雛形、REVIEW雛形、TOOLING |
| 運用保守の質問は対象環境のDBやログなどを確認して回答し、接続方法はPJごとに定める | operations、operations-access雛形、AGENTS雛形、生成手順、検収チェック |

ユーザーの「Yアウトプット」は、レビュー対象となる実際の成果物を指す運用として具体化しました。
本文では記号の解釈に依存せず、テストのケースと結果、差分、仕様、設計など評価する対象を明記しています。

## 再利用のために補ったこと

- 新規、既存、モノレポ、文書中心のPJを分け、存在しない仕組みは作らない。
- プレースホルダーの定義、ヒアリングの条件、既存ルールの保全、再導入の手順を設ける。
- 人間レビュー必須を、すべての可逆な編集に毎回許可が必要という意味にはしない。
- テスト設計の独立性と、実装担当が単体テストを接続する作業を分ける。
- 複数モデルの利用は、そのPJで許可された手段と情報送信の範囲に限定する。
- 秘密情報と権限の境界、外部契約の互換性を独立したトピックにする。
- 書籍内の具体的な秒数、テストツール、フォルダ名、DB移行戦略を無条件の共通値にしない。
- ローカルの規則と、ツールが自動で読む入口や強制する仕組みを区別する。

## 原本の変更履歴

### 1.1.0（2026-08-31）

- [運用調査ルール](rules/operations.md) と [PJ別接続手順の雛形](templates/operations-access.md.template) を追加した。
- 読み取り専用の実環境確認、対象環境の識別、負荷制限、根拠付きの回答、接続不可時の未確認報告を明記し、調査と修復の権限を分けた。
- AGENTS雛形、採用索引、プレースホルダー定義、生成時の調査とヒアリング、検収チェックに運用調査を組み込んだ。
- 文書生成と実接続の確認を区別し、原本の更新だけで接続設定、アクセス権限、導入済みPJのルールが変わるものとはしなかった。

### 1.0.1（2026-08-31）

- ユーザー指定の文言を [AGENTS.md.template](templates/AGENTS.md.template) の憲法に追加し、固定文字列のベタ書やマジックナンバーによる個別最適化を避ける方針を明記した。
- 採用索引とプレースホルダーの説明に、追加した原則を生成先へ引き継ぐ方針を反映した。
- 既存PJへの自動配信や自動更新の仕組みは追加していない。

## ツール仕様の確認元

2026-08-31に公式文書を確認し、入口の読み込みとレビュー用ファイルの扱いに反映しました。
具体的な対応は [TOOLING.md](TOOLING.md) にまとめています。

- [OpenAI：AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md)
- [OpenAI：GitHub連携](https://learn.chatgpt.com/docs/third-party/github)
- [Claude Code：メモリと指示](https://code.claude.com/docs/en/memory)
- [Claude Code：Code Review](https://code.claude.com/docs/en/code-review)
