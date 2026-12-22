---
name: terraform-skill
description: "Terraform や OpenTofu のコード、モジュール、テスト、CI、state の操作を作成、レビュー、調査し、意図しない削除や再作成、機密情報の漏れ、影響範囲、バージョン差を確認する。「この tf をレビューして」「plan で destroy が出る」「count を for_each にしたい」「state を分けたい」と頼まれたときに使う。Terraform と関係のないクラウドの質問には使わない。"
---

# Terraform / OpenTofu

コードを書く前に、何が壊れうるかを見極める。

## 守ること

- 確認済みの plan と承認なしに、本番への apply を勧めない。
- 削除の前に必ず `terraform plan -destroy` を実行してもらい、消えるリソースをすべて示す。`for_each` や locals 経由で巻き込まれるものも含める。削除に `-auto-approve` を付けない。
- state ファイルや plan には機密情報が含まれうる。全体の添付を求めず、必要な部分を伏せ字にして貼ってもらう。
- コマンドは Copilot 側では実行せず、ユーザーの環境用に示す。

## 手順

1. 確認する: Terraform か OpenTofu か、バージョン、プロバイダーとそのバージョン、state の保存先、実行場所（手元・CI）、本番かどうか。不明な点は仮定として書く。
2. 下の表で、当てはまる問題を特定する。
3. 直し方を、残るリスクと一緒に示す。
4. 検証と戻し方を付ける。

## 問題の見分け方

| 種類 | 症状 | 基本の対処 |
|---|---|---|
| アドレスの変化 | 名前変更や `count` の並び替えで再作成になる | `moved` ブロック、`for_each` への移行 |
| 機密情報の漏れ | 既定値、tfvars、state、ログに秘密が入る | Key Vault などの保管庫、`write_only` 引数 |
| 影響範囲が広い | 本番と検証が同じ state、1つの state が大きすぎる | 環境別と部品別に state を分ける |
| 削除の連鎖 | `-target` で想定より多く消える | `plan -destroy` で依存先まで確認する |
| CI とのずれ | 手元と CI の plan が違う | バージョン固定、`.terraform.lock.hcl` をコミット、確認した plan を apply する |
| state の不具合 | ロックが残る、実物とずれる | 実行中の処理が無いか確認、バックアップ、`plan -refresh-only` |
| 更新で壊れる | プロバイダーのメジャー更新 | 更新だけの変更に分け、移行ガイドを確認する |
| テスト不足 | plan では未確定の値を検証している | `command = apply` のテストか、モックを使う |

## 書き方の基準

- 作る・作らないの切り替えは `count`、複数の実体は `for_each` にする。リストの番号を識別子にしない。
- 変数には `description` と `type` を必ず付け、必要なら `validation` を付ける。
- `sensitive = true` は表示を隠すだけで、値は state に残る。
- ファイルは `main.tf`、`variables.tf`、`outputs.tf`、`versions.tf` に分ける。
- 環境ごとの設定と、再利用するモジュールを別のフォルダーにする。
- バージョンは、本体をマイナーまで、プロバイダーをメジャーまで、本番のモジュールは完全一致で固定する。
- チームや本番ではリモート state を使う。Azure なら `azurerm` バックエンドがロックに対応している。
- 通信を全開放（`0.0.0.0/0`）にしない。暗号化を無効にしない。

## バージョンによる違い

| 機能 | Terraform の必要バージョン |
|---|---|
| `moved` | 1.1 |
| `optional()` の既定値 | 1.3 |
| `import` ブロック、`check` | 1.5 |
| `terraform test` | 1.6 |
| テストのモック、`removed` | 1.7 |
| `validation` から他の変数を参照 | 1.9 |
| S3 のロックファイル | 1.10 |
| `write_only` 引数 | 1.11 |

OpenTofu は対応バージョンが異なる場合がある。使う前に公式資料で確認する。

## 検証

```bash
terraform fmt -check -recursive
terraform init
terraform validate
terraform plan -out=tfplan
terraform show tfplan
```

名前の変更や `count` から `for_each` への移行では、plan の削除が0件であることを合格条件にする。静的検査には `tflint`、`trivy config .`、`checkov -d .` を使う。

## 出力

1. 前提と仮定（バージョンを含む）。
2. 見つけた問題と重要度。
3. 修正後のコードと、選んだ理由、引き換えになる点。
4. 検証コマンドと、合格とみなす結果。
5. 戻し方。削除や state の変更を伴うときは必須。

---

出典: https://github.com/antonbabenko/terraform-skill （Apache-2.0）をもとに、Copilot 用に日本語で再構成。
