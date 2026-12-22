---
name: microsoft-code-reference
description: "PowerShell コマンドレット、Azure CLI、Microsoft の SDK や API を使ったコードを公式リファレンスと照合し、存在しないメソッド、誤った引数、廃止済みの書き方を見つけて直す。「このコマンドは本当にある？」「AI が書いたコードを検証して」「AzureAD モジュールから移行したい」「引数が違うと言われる」と頼まれたときに使う。製品仕様の一般的な質問には microsoft-docs を使う。"
---

# Microsoft コードの公式照合

コード中の Microsoft 製品に関わる呼び出しを1つずつ公式リファレンスと照合する。

## 手順

1. コードから、コマンドレット、メソッド、引数、モジュール、パッケージ、API バージョンを抜き出して一覧にする。
2. それぞれを公式リファレンスで確認する。
- learn.microsoft.com を対象にウェブ検索するか、利用できる Microsoft Learn のコネクタを使う。検索語は英語も試す。
- 検索できない環境なら、その旨を先に伝え、記憶に基づく内容には「未検証」と付ける。URL を推測で作らない。
3. 各項目を「確認済み」「誤り」「廃止・非推奨」「未確認」に分ける。
4. 誤りと廃止だけを直す。関係のない書き換えはしない。
5. 直したコードをもう一度照合する。

## 確認する点

- 名前: 似た名前の創作ではないか。モジュール名と名前空間も合わせて確認する。
- 引数: 存在、型、必須か、同時に使えない組み合わせ。
- バージョン: 新旧 SDK が混ざっていないか。
- 戻り値: 後続の処理が使うプロパティが実際に返るか。既定で返らない項目に注意する。
- 認証と権限: 必要なロールや権限が足りるか。

## 置き換えの候補

次を見つけたら、現在の提供状況を公式資料で確認し、置き換え先を示す。

| 見つけたもの | 置き換え先 |
|---|---|
| `AzureAD`、`MSOnline` モジュール | Microsoft Graph PowerShell SDK |
| `AzureRM` モジュール | `Az` モジュール |
| Azure AD Graph（graph.windows.net） | Microsoft Graph |
| Microsoft Graph CLI（`mgc`） | Microsoft Graph PowerShell SDK |
| Exchange の基本認証や Remote PowerShell 接続 | `ExchangeOnlineManagement` の `Connect-ExchangeOnline` |

## 守ること

- 実行していないコードを「動作確認済み」と書かない。照合したのは仕様だけだと明記する。
- 確認できない項目を、ありそうだという理由で「確認済み」にしない。
- コード中のシークレットや接続文字列は回答に書き写さず、差し替えと無効化を勧める。
- 変更や削除を伴うコードには、検証環境での実行と、使える場合は `-WhatIf` を勧める。

## 出力

1. 結論: そのまま使えるか、直しが必要か。
2. 照合結果の表: 項目、判定、理由、公式資料の URL。
3. 修正後のコード。
4. 未確認の項目と、ユーザーが手元で確かめるコマンド（例: `Get-Command <名前> -Syntax`）。

---

出典: https://github.com/github/awesome-copilot/tree/main/skills/microsoft-code-reference （MIT）をもとに、Copilot 用に日本語で再構成。
