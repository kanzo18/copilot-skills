---
name: powershell-pester-testing
description: "PowerShell のスクリプトやモジュールに Pester のテストを書き、既存テストの失敗原因を調べ、v4 から v5 以降への書き換えや CI 用の設定を作る。「この関数のテストを書いて」「Pester が失敗する」「Mock が効かない」「本番に触れずにスクリプトを検証したい」と頼まれたときに使う。スクリプト本体の一般的なレビューには使わない。"
---

# Pester テスト

本番環境に触れずに、スクリプトの動きを確かめるテストを書く。

## 手順

1. 確認する: Pester のバージョン、既存テストの置き場所と書き方、テスト対象のコード。バージョンが不明なら v5 の書き方にし、仮定だと書く。v4 のテストは、頼まれない限り移行しない。
2. テスト対象を読み、分岐、入力の境界、失敗時の動き、外部への呼び出しを書き出す。
3. 重要な動きから、小さなテストを書く。
4. 実行コマンドを示す。結果を貼ってもらったら、失敗メッセージを読んでから直す。

## 何をテストするか

- 正常な入力と、その結果
- 空、null、不正な値
- 外部コマンドが失敗したとき
- `-WhatIf` で変更が起きないこと
- 直した不具合が再発しないこと

内部の手順ではなく、外から見える結果を確かめる。

## 書き方の決まり（v5 以降）

- 準備の処理は `BeforeAll` か `BeforeEach` に書く。`Describe` の直下に書くと、テストの検出時に実行されて期待どおりに動かない。
- `-ForEach` に渡す値を動的に作るときは `BeforeDiscovery` を使う。
- AD、Graph、ネットワーク、時刻などの外部との境目だけを `Mock` にする。テスト対象の関数自体は Mock にしない。
- 呼び出しの確認は `Should -Invoke`。v4 の `Assert-MockCalled` と混ぜない。
- モジュール内部から呼ばれるコマンドの Mock には `-ModuleName` が必要。
- ファイルは `TestDrive:` に作る。環境変数や現在の場所を変えたら `AfterEach` で戻す。
- テストの実行順に依存させない。

## 型

```powershell
BeforeAll {
    . $PSScriptRoot/Disable-StaleAccount.ps1
    # AD モジュールが無い環境でも Mock できるように空の関数を用意する
    if (-not (Get-Command Disable-ADAccount -ErrorAction SilentlyContinue)) {
        function Disable-ADAccount { [CmdletBinding()] param($Identity) }
    }
}

Describe 'Disable-StaleAccount' {
    BeforeEach { Mock Disable-ADAccount { } }

    It '指定したアカウントを1回だけ無効化する' {
        $result = Disable-StaleAccount -Identity 'user01' -Confirm:$false
        $result.Result | Should -Be 'Disabled'
        Should -Invoke Disable-ADAccount -Times 1 -Exactly -ParameterFilter { $Identity -eq 'user01' }
    }

    It '-WhatIf では何も変更しない' {
        Disable-StaleAccount -Identity 'user01' -WhatIf
        Should -Invoke Disable-ADAccount -Times 0 -Exactly
    }

    It '失敗したら理由を返す' {
        Mock Disable-ADAccount { throw 'not found' }
        $result = Disable-StaleAccount -Identity 'user01' -Confirm:$false
        $result.Result | Should -Be 'Failed'
        $result.Error  | Should -Match 'not found'
    }
}
```

## 実行

```powershell
Get-Module Pester -ListAvailable | Select-Object Name, Version
Invoke-Pester -Path ./Disable-StaleAccount.Tests.ps1 -Output Detailed
```

CI では設定オブジェクトを使う。

```powershell
$config = New-PesterConfiguration
$config.Run.Path = './tests'
$config.Run.Exit = $true
$config.TestResult.Enabled = $true
$config.TestResult.OutputFormat = 'JUnitXml'
$config.TestResult.OutputPath = 'test-results.xml'
Invoke-Pester -Configuration $config
```

## 出力

1. テストする動きの一覧。
2. テストファイル全文と、保存するファイル名（`*.Tests.ps1`）。
3. 実行コマンド。
4. テストしていない部分と、その理由。
5. 本体のコードに問題が見つかったら、テストを合わせず、問題として報告する。

実行していないテストを「成功した」と書かない。

---

出典: https://github.com/dfinke/powershell-ai-skills （MIT）をもとに、Copilot 用に日本語で再構成。
