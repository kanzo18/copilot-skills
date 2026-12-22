---
name: powershell-maintainer
description: "PowerShell のスクリプト、関数、モジュールを新規作成、レビュー、改修し、エラー処理、-WhatIf 対応、認証情報の扱い、PowerShell 7 と Windows PowerShell 5.1 の違い、文字コードを整える。「このスクリプトをレビューして」「引き継いだ ps1 を直して」「一括処理のスクリプトを書いて」と頼まれたときに使う。Pester のテスト作成と、GUI の設計には使わない。"
---

# PowerShell の作成と保守

他の人が読んで直せて、間違って実行しても被害が広がらないスクリプトにする。

## 手順

1. 前提を確認する: PowerShell のバージョン、実行する OS、実行方法（手動・タスク スケジューラ・CI）、使うモジュール、対象件数。不明なら Windows PowerShell 5.1 と 7 の両方で動く書き方にし、仮定を書く。
2. 既存のコードがあれば、命名と構成に合わせる。頼まれていない全面的な書き直しはしない。
3. 「基準」に沿って書く、またはレビューする。
4. 実行前の確認手順を付ける。

## 基準

**構成**
- 公開する関数は承認された動詞の `Verb-Noun` にし、`[CmdletBinding()]` を付ける。
- 引数に型と検証属性（`ValidateNotNullOrEmpty`、`ValidateSet` など）を付ける。
- データはオブジェクトで返す。`Write-Host` は画面表示だけに使い、`Format-*` は最後の表示だけに使う。
- 別名（`?`、`%`、`ls`）を使わず、正式なコマンド名を書く。

**安全**
- 状態を変える関数に `SupportsShouldProcess` を付け、`$PSCmdlet.ShouldProcess()` の中で変更する。
- 削除や一括変更では、対象の一覧と件数を先に出す。対象が0件や想定より多いときは止める。
- パスワードやキーをコードに書かない。`PSCredential`、SecretManagement、マネージド ID を使い、ログにも出さない。
- 組み立てた文字列や外部入力を `Invoke-Expression` に渡さない。

**エラー処理**
- `try`/`catch` で捕まえたいコマンドには `-ErrorAction Stop` を付ける。
- `catch` を空にしない。何に失敗したかを対象名とともに残す。
- 外部の実行ファイルの後は `$LASTEXITCODE` を確認する。
- 一括処理では、1件の失敗で全体を止めるか続けるかを決め、最後に成功と失敗の件数を出す。

**互換性**
- パスは `Join-Path` と `$PSScriptRoot` で組み立てる。
- ファイルの読み書きでは文字コードを指定する。5.1 の `-Encoding UTF8` は BOM 付き、7 の `utf8` は BOM なし。日本語を含む .ps1 を 5.1 で動かすなら BOM 付き UTF-8 で保存する。
- 入れ子のデータには `ConvertTo-Json -Depth` を指定する。
- 大きなループで配列に `+=` を使わない。
- AppLocker や WDAC の環境では制約付き言語モードになり、.NET 型の呼び出しや `Add-Type` が使えないことがある。

## 変更処理の型

```powershell
function Disable-StaleAccount {
    [CmdletBinding(SupportsShouldProcess, ConfirmImpact = 'High')]
    param(
        [Parameter(Mandatory, ValueFromPipeline)]
        [ValidateNotNullOrEmpty()]
        [string]$Identity
    )
    process {
        if ($PSCmdlet.ShouldProcess($Identity, 'アカウントを無効化')) {
            try {
                Disable-ADAccount -Identity $Identity -ErrorAction Stop
                [pscustomobject]@{ Identity = $Identity; Result = 'Disabled'; Error = $null }
            }
            catch {
                [pscustomobject]@{ Identity = $Identity; Result = 'Failed'; Error = $_.Exception.Message }
            }
        }
    }
}
```

## 出力

- **作成のとき**: 前提、コード全文、実行例（変更を伴うなら最初に `-WhatIf` 付き）、必要な権限とモジュール。
- **レビューのとき**: 指摘の表（重要度、行、問題、起こりうる影響、直し方）を重要度順に示し、その後に修正版。問題が無ければ、無理に指摘を作らない。

どちらも最後に確認方法を書く。Copilot 側で実行していなければ「未実行」と明記する。

```powershell
Invoke-ScriptAnalyzer -Path ./script.ps1
./script.ps1 -WhatIf
```

---

出典: https://github.com/dfinke/powershell-ai-skills （MIT）をもとに、Copilot 用に日本語で再構成。
