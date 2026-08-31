# トピック別ルールの原本

このフォルダは、一ファイル一トピックのルール雛形を収めます。注意：PJへの生成前は、プレースホルダーと採用条件を解決してください。

画像の五つのサンプルに対応する原本は、[architecture.md](architecture.md)、[testing.md](testing.md)、[review.md](review.md)、[logging.md](logging.md)、[database.md](database.md) です。
残りは依頼文の方針を運用に落とすための補助ルールです。
全件の採用条件と生成先は [CATALOG.md](../CATALOG.md) にあります。

[operations.md](operations.md) は、運用保守の質問に実環境のDBやログなどを確認して答えるためのルールです。
コード変更がない調査でも適用し、接続方法はPJ別の手順へ分離します。

`paths` は対象PJのルートから見たパターンです。
このフォルダや `docs/rules/` に書くだけで各ツールが条件付き読み込みするとは限りません。
AGENTS.mdの参照表から該当ルールを読む運用を基本とし、自動読み込みの設定は [TOOLING.md](../TOOLING.md) に分けます。

ルール原本間の相対リンクは、同じフォルダへ生成すれば維持できます。
非採用のルールへの参照は削除するか、既存の対応文書へ置き換えます。
