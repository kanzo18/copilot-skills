---
name: powershell-ui-workflows
description: "PowerShell スクリプトに画面を付ける設計、作成、レビューを行う。WinForms、WPF、コンソールのメニューから適切な方式を選び、入力チェック、進捗表示、固まらない処理、エラー表示を整える。「この ps1 に GUI を付けて」「ヘルプデスク用の小さなツールを作りたい」「実行中に画面が固まる」と頼まれたときに使う。画面の無いスクリプトの作成やレビューには使わない。"
---

# PowerShell ツールの画面作り

処理と画面を分け、処理だけでもテストできる形にする。

## 方式の選び方

| 状況 | 方式 |
|---|---|
| 自動実行する、使うのは管理者だけ | 画面を付けず、引数で受け取る |
| 選択肢が少ない、リモート接続先で使う | コンソールのメニュー |
| Windows 上の小さなフォーム | WinForms |
| 項目が多い、一覧やデータの連動がある | WPF（XAML） |
| 多くの人に配る、権限を分けたい | PowerShell ではなく Web や Power Apps を提案する |

## 手順

1. 確認する: 使う人、使う端末と PowerShell のバージョン、必要な権限、1回の処理時間。不明なら Windows 上の WinForms と仮定する。
2. 処理を関数に分ける。画面が無くても呼べるようにする。
3. 画面の状態を決める: 初期、入力済み、実行中、完了、エラー。各状態で押せるボタンも決める。
4. 画面を作り、ボタンからは関数を呼ぶだけにする。
5. 手動での確認項目を付ける。

## 守ること

- 実行前に入力を検証し、どの項目をどう直すかを画面に出す。
- 削除や一括変更の前に、対象と件数を見せて確認する。既定のボタンは「キャンセル」にする。
- 数秒以上かかる処理を画面のスレッドで動かさない。runspace などで動かし、進捗とキャンセルを用意する。
- 別スレッドから部品を直接更新しない。WinForms は `Invoke()` か `BeginInvoke()`、WPF は `Dispatcher` を使う。
- 実行中は実行ボタンを無効にし、二重実行を防ぐ。
- 利用者には分かる言葉でエラーを出し、詳細はログに残す。パスワードはログに残さない。
- フォーム、タイマー、runspace は終了時に破棄する。
- 位置を数値で固定せず、`TableLayoutPanel` や `Anchor` を使う。高 DPI の画面でも確認する。
- WinForms と WPF は STA で動かす。PowerShell 7 と 5.1 はどちらも既定が STA だが、runspace を作るときは指定する。

## 最小の型（WinForms）

```powershell
Add-Type -AssemblyName System.Windows.Forms
[System.Windows.Forms.Application]::EnableVisualStyles()

function Get-TargetInfo([string]$Name) {          # 処理。画面に依存しない
    Get-Service -Name $Name -ErrorAction Stop | Select-Object Name, Status
}

$form   = [System.Windows.Forms.Form]@{ Text = 'サービス確認'; Width = 420; Height = 180 }
$panel  = [System.Windows.Forms.FlowLayoutPanel]@{ Dock = 'Fill'; Padding = 10 }
$input1 = [System.Windows.Forms.TextBox]@{ Width = 240 }
$button = [System.Windows.Forms.Button]@{ Text = '確認'; AutoSize = $true }
$label  = [System.Windows.Forms.Label]@{ AutoSize = $true }

$button.Add_Click({
    if ([string]::IsNullOrWhiteSpace($input1.Text)) { $label.Text = 'サービス名を入力してください'; return }
    $button.Enabled = $false
    try     { $r = Get-TargetInfo $input1.Text; $label.Text = "$($r.Name): $($r.Status)" }
    catch   { $label.Text = "確認できませんでした: $($_.Exception.Message)" }
    finally { $button.Enabled = $true }
})

$panel.Controls.AddRange(@($input1, $button, $label))
$form.Controls.Add($panel)
$form.AcceptButton = $button
try { [void]$form.ShowDialog() } finally { $form.Dispose() }
```

これは短い処理用。時間のかかる処理では、runspace を使う形に変える。

## 出力

1. 選んだ方式と理由（1〜2文）。
2. コード全文。処理と画面を分けて示す。
3. 必要な権限、実行方法、配布時の注意（実行ポリシー、署名、AppLocker や WDAC）。
4. 手動の確認項目: 空の入力、誤った入力、権限不足、処理中の連打とキャンセル、画面サイズの変更。

画面の動作は Copilot 側では確認できないので、「未実行」と明記する。

---

出典: https://github.com/dfinke/powershell-ai-skills （MIT）をもとに、Copilot 用に日本語で再構成。
