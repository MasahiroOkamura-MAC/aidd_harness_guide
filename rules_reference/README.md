# PJ共通ルールのリファレンス

このフォルダはPJ向け開発ルールを生成するための原本です。注意：コピーだけでは導入は完了せず、雛形をそのまま実効ルールとして扱いません。

画像のAGENTS.mdに対応する雛形は [templates/AGENTS.md.template](templates/AGENTS.md.template) です。
画像にあるアーキテクチャ、テスト、レビュー、ロギング、DBのサンプルは `rules/` に分けています。

## 使い方

1. この `rules_reference` フォルダを丸ごと、対象PJの `docs/rules_reference/` に配置します。
2. 対象PJのルートでAIを起動し、次の指示を渡します。
3. AIから質問があれば回答します。
4. 生成された差分と導入レポートを確認します。

```text
docs/rules_reference 内のルールファイルを参照にして、このPJに最適なAGENTS.mdと各ルールファイルやMDを生成して。
最初に docs/rules_reference/README.md と docs/rules_reference/GENERATE.md を読み、その手順で進めて。
必要な情報がわからない場合は私にヒアリングして。
```

短い指示でも、AIがこのREADMEから [GENERATE.md](GENERATE.md) に進める構成です。
これはAIへの生成指示書であり、コピーを検知して自動実行するインストーラーではありません。
新規PJでは構成案を相談し、既存PJでは現行の設計と運用を調べたうえで適用します。

## このフォルダの地図

| ファイル／フォルダ | 役割 |
| --- | --- |
| [AGENTS.md](AGENTS.md) | この原本を読むAIの入口。対象PJのAGENTS.mdではない |
| [GENERATE.md](GENERATE.md) | 調査、ヒアリング、生成、検証の手順 |
| [CATALOG.md](CATALOG.md) | 採用条件と生成先の一覧 |
| [PLACEHOLDERS.md](PLACEHOLDERS.md) | プレースホルダーの意味と解決方法 |
| [CHECKLIST.md](CHECKLIST.md) | 導入結果の検収項目 |
| [TOOLING.md](TOOLING.md) | CodexとClaude Codeへの読み込ませ方 |
| [SOURCES.md](SOURCES.md) | 添付資料と依頼内容の対応、補足した判断 |
| [rules/](rules/README.md) | 一ファイル一トピックの共通ルール原本 |
| [templates/](templates/README.md) | PJの地図、設計、仕様、検収記録の雛形 |

原本の配置と文書生成には、外部フォルダへのシンボリックリンク、個人の絶対パス、特定サービスへの接続は不要です。
添付写真そのものは同梱せず、必要な考え方を汎用ルールとして再構成しています。

## 生成後の配置例

以下は標準的な生成先です。
既存PJに同じ責務の文書がある場合はその文書を更新し、すべての参照先を実際の配置に合わせます。

```text
<PJ>/
├── AGENTS.md                  # 憲法、フォルダの地図、コマンド、ルール索引
├── CLAUDE.md                  # Claude Code利用時の入口
├── REVIEW.md                  # Claudeでレビューする場合の自己完結した規則
├── <各管理対象フォルダ>/README.md # 冒頭一行に責務と注意点
└── docs/
    ├── project-context.md     # PJ固有の前提と未決事項
    ├── architecture.md        # 現行の設計と依存方向
    ├── operations-access.md   # 運用環境がある場合の確認先と接続手順
    ├── rules/                 # 選んで具体化した実効ルール
    ├── specs/                 # 実装に依存しないユースケースと受入条件
    ├── decisions/             # 設計判断の履歴
    ├── changes/               # 変更、検証、人間検収の記録
    ├── templates/             # 日常開発で再利用する文書雛形
    └── rules_reference/       # このフォルダ。導入後は通常作業で読まない
```

`src/`、フレームワーク、DB、テストツール、モデル名は固定していません。
ライブラリ、CLI、モノレポ、文書中心のPJでも、必要なルールだけを採用します。

## 運用保守の質問への対応

本番やSTGなどの状態について答える場合は、[運用調査ルール](rules/operations.md) に従い、許可された読み取り専用の方法で対象環境のDBやログなどを確認します。
接続方法は共通原本に固定せず、[接続手順の雛形](templates/operations-access.md.template) からPJ別に具体化します。
生成時に既存の接続手順と権限を調べ、不明点だけをヒアリングします。
接続できない場合は未確認と明示し、調査の依頼をデータ更新や再起動の許可とは扱いません。
このルールを配置しただけでは、接続設定や権限は追加されません。

## 原本と実効ルールの関係

共通原本はこのフォルダ、導入後の正本は対象PJ内の生成済みファイルです。
日常開発で両方を同時に適用しません。
原本を更新して再適用するときも、PJ側の変更を上書きせず差分を統合します。

原本の版：`1.1.0`。
更新時は版と [SOURCES.md](SOURCES.md) の判断履歴を更新します。
変更履歴と生成先の対応は、各PJの導入レポートに残します。
