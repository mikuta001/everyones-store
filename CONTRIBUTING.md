# 開発ルール

## ブランチ運用

1. GitHub Projects「Everyone's Store - Release 1」と対象の Issue を確認し、作業範囲と `type:` ラベルを把握する。
2. `main` から作業用ブランチを作成する。別の Issue に取り組むときは、作業中のブランチを残し、`main` から新しいブランチを作成する。
3. 変更を作業単位でまとめ、`main` をマージ先とするプルリクエスト（PR）を作成する。原則として PR を通じて `main` にマージする。

## ブランチ命名規則

ブランチ名は `{type}/{issue番号}-{作業内容}` の形式にする。

| 項目 | 記載方法 | Issue #4 の例 |
| --- | --- | --- |
| type | Issue の `type:` ラベルから接頭辞を除いた値を使う | `type: setup` → `setup` |
| issue番号 | `#` を付けずに数字だけを書く | `4` |
| 作業内容 | 英小文字で簡潔に書き、単語をハイフンでつなぐ（ケバブケース） | `docker-compose-local-dev` |

たとえば、Issue #4「Docker Composeによるローカル開発環境の構築」のブランチ名は `setup/4-docker-compose-local-dev` となる。