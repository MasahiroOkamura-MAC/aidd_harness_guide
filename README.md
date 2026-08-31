# AIDD Harness Guide

AI駆動開発で使う、プロジェクト向けルールと文書の雛形集です。
既存のコードや運用を調べ、プロジェクトに合わせた `AGENTS.md`、開発ルール、設計書、検証記録を生成するための原本をまとめています。

## 導入方法

1. このリポジトリの `rules_reference/` フォルダを、対象プロジェクトの `docs/rules_reference/` にコピーします。
2. 対象プロジェクトのルートでAIを起動し、次の指示を渡します。
3. 不明点への質問に回答し、生成された差分と導入レポートを確認します。

```text
docs/rules_reference 内のルールファイルを参照にして、このPJに最適なAGENTS.mdと各ルールファイルやMDを生成して。
最初に docs/rules_reference/README.md と docs/rules_reference/GENERATE.md を読み、その手順で進めて。
必要な情報がわからない場合は私にヒアリングして。
```

コピーだけでは導入は完了しません。
詳しい手順と生成先は [リファレンスのREADME](rules_reference/README.md) を参照してください。

## 収録内容

- [AGENTS.mdの雛形](rules_reference/templates/AGENTS.md.template)：憲法、フォルダの地図、コマンド、ルールの参照先。
- [開発ルール](rules_reference/rules/README.md)：設計、実装、テスト、レビュー、セキュリティ、文書保守など。
- [運用調査ルール](rules_reference/rules/operations.md)：本番やSTGのDBやログを読み取り専用で確認し、根拠を示して回答する手順。
- [PJ別接続手順の雛形](rules_reference/templates/operations-access.md.template)：環境ごとの接続方法、権限、確認範囲、接続できない場合の対応。
- [文書の雛形](rules_reference/templates/README.md)：プロジェクトの前提、設計、仕様、判断履歴、検証記録。

## 導入後の更新

導入後の正本は、各プロジェクト内で生成したルールです。
コードや運用の変更に伴って前提が変わる場合は、同じ変更の中で関連文書も更新します。
このリポジトリの更新が、導入済みプロジェクトに自動反映される仕組みはありません。
原本の変更を取り込む場合は、プロジェクト固有の変更を保全して差分を統合します。

運用環境への接続設定や権限は、プロジェクトごとに確認します。
ルールの導入だけでは接続権限は付与されません。
認証情報の値や機密データを、この公開リポジトリに保存しないでください。

原本の版と変更履歴は [リファレンスのREADME](rules_reference/README.md) と [SOURCES.md](rules_reference/SOURCES.md) に記載しています。
