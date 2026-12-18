# 組織共通の QA テンプレート

`.github/ISSUE_TEMPLATE/` の依頼・不具合報告、`labels.json`、`docs/tester-guide.md` を一緒に照合する。適用先に固有のテンプレートがある場合の扱いは `README.md` を参照。

変更の影響は複数のリポジトリに及ぶ。確認目的でラベル同期や Issue 作成を実行しない。

## 確認方法

`python3 -m json.tool labels.json` と `bash -n scripts/sync-labels.sh` を実行する。フォームの必須項目と手順書の対応も確認する。
