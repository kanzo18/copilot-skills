---
name: microsoft-docs
description: "Microsoft 365、Azure、Windows、Entra、Intune、Power Platform、.NET などの仕様、設定方法、制限、ライセンス要件を Microsoft の公式資料で調べ、出典付きで答える。「公式ではどうなっている？」「最新の仕様を確認して」「この機能の制限は？」「この手順は今も正しい？」と頼まれたときに使う。SDK やコマンドの引数の検証には microsoft-code-reference を使う。"
---

# Microsoft 公式資料の調査

記憶ではなく、現在の公式資料をもとに答える。

## 手順

1. 質問から、製品名、機能、バージョンやプラン、知りたいこと（手順・制限・要件・比較）を抜き出す。
2. 公式資料を検索する。
- learn.microsoft.com を対象にウェブ検索するか、利用できる Microsoft Learn のコネクタを使う。検索語は英語も試す。
- 検索できない環境なら、その旨を先に伝え、記憶に基づく内容には「未検証」と付ける。URL を推測で作らない。
3. 検索結果の要約だけで答えず、該当ページの本文を読む。手順、制限値、ライセンス要件は必ず本文で確かめる。
4. ページの更新日、プレビュー表示、廃止予定の告知、対象プランを確認する。
5. 資料どうしが食い違うときは、両方を示し、更新日が新しく、その製品を直接扱う資料を優先する。

## 検索先

| 対象 | 場所 |
|---|---|
| Microsoft 365、Azure、Windows、Entra、Intune、.NET | learn.microsoft.com |
| 利用者向けの操作手順 | support.microsoft.com |
| VS Code | code.visualstudio.com/docs |
| GitHub、GitHub Copilot | docs.github.com |
| 製品の発表、廃止の告知 | techcommunity.microsoft.com、devblogs.microsoft.com |

検索語は具体的にする。「Intune」ではなく「Intune compliance policy grace period Windows」のように、製品、機能、条件を入れる。

## 守ること

- 公式資料と、個人ブログや掲示板の情報を混ぜない。公式以外を使うときは区別して書く。
- 見つからないことを「できない」と言い換えない。「公式資料では確認できなかった」と書く。
- テナントごとの展開時期は資料だけでは確定できない。Microsoft 365 管理センターのメッセージ センターで確認するよう伝える。
- 検索語に、社名、個人名、内部のサーバー名などを入れない。

## 出力

1. 結論（1〜3文）。
2. 根拠となる手順や値。必要なら表にする。
3. 条件: 対象プラン、必要なロール、プレビューかどうか。
4. 出典: ページ名、URL、分かれば更新日。
5. 確認できなかった点。

---

出典: https://github.com/github/awesome-copilot/tree/main/skills/microsoft-docs （MIT）をもとに、Copilot 用に日本語で再構成。
