# 情シス向け Copilot スキル 26件

各フォルダーの `SKILL.md` が1つのスキルです。1ファイルで完結し、スクリプトや参照ファイルは不要です。

## 登録方法（Microsoft 365 Copilot）

1. Microsoft Copilot の「ホーム」を開く
2. 「エージェント」を右クリックし、「その他のエージェント」を選ぶ
3. 「追加」>「スキルのアップロード」で、使いたいフォルダーの `SKILL.md` を選ぶ
4. 名前と説明を確認して保存する

Microsoft Copilot (Premium) が必要です（[Microsoft の説明](https://support.microsoft.com/ja-jp/microsoft-365-copilot/create-edit-skills-copilot)）。

## 一覧

| 分野 | スキル | できること |
|---|---|---|
| M365 監査 | intune-baseline-check | Intune 端末とポリシーの点検 |
| | entra-posture-review | Entra ID 設定の点検 |
| | conditional-access-gap-analysis | 条件付きアクセスの対象漏れ |
| | privileged-access-review | 管理者アカウントの点検 |
| | access-review-pack | アクセス棚卸し資料の作成 |
| | graph-permission-preflight | アプリの権限審査 |
| | copilot-oversharing-readiness | Copilot 展開前の過剰共有点検 |
| 仕様確認 | msgraph | Graph API の調査 |
| | microsoft-docs | 公式資料の調査 |
| | microsoft-code-reference | コマンドやコードの公式照合 |
| 運用自動化 | powershell-maintainer | PowerShell の作成とレビュー |
| | powershell-pester-testing | Pester テストの作成 |
| | powershell-ui-workflows | PowerShell ツールの画面作り |
| | terraform-skill | Terraform のレビュー |
| ログ | azure-sentinel | Sentinel の運用 |
| | azure-kusto | KQL の作成と改善 |
| AI 統制 | entra-agent-id | AI エージェント用の ID |
| | entra-agent-user | エージェント ユーザー |
| | agent-owasp-compliance | OWASP の10項目で点検 |
| | agent-governance | 統制ルールの設計 |
| | acreadiness-assess | リポジトリの AI 準備状況 |
| 文書 | meeting-minutes | 議事録 |
| | activity-log | 作業記録 |
| | md-to-docx | Markdown を Word に変換 |
| | acquire-codebase-knowledge | 引き継ぎ資料 |
| | microsoft-skill-creator | 新しいスキル作り |

## 元のスキルから変えた点

- Claude 用の変数、スクリプト呼び出し、ツール名、独自のフロントマターを外し、`name` と `description` だけにした
- 監査系は、元は手元の Python スクリプトで判定していた。この版は、出力ファイルを Copilot に添付し、同じ考え方のチェック表で判定する。データが Copilot に渡るため、添付前に社内ルールを確認する
- 提供終了の Microsoft Graph CLI（`mgc`）を、Microsoft Graph PowerShell に置き換えた

## 元のスキルとライセンス

| 元のリポジトリ | 著作権者 | ライセンス |
|---|---|---|
| [m365-governance-skills](https://github.com/basitalisandhu/m365-governance-skills) | Muhammad Basit Ali | MIT |
| [msgraph](https://github.com/merill/msgraph) | Merill Fernando | MIT |
| [awesome-copilot](https://github.com/github/awesome-copilot) | GitHub, Inc. | MIT |
| [powershell-ai-skills](https://github.com/dfinke/powershell-ai-skills) | dfinke | MIT |
| [azure-skills](https://github.com/microsoft/azure-skills) | Microsoft Corporation | MIT |
| [terraform-skill](https://github.com/antonbabenko/terraform-skill) | Anton Babenko | Apache-2.0 |
| [Agent-Skills](https://github.com/MicrosoftDocs/Agent-Skills) | Microsoft | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |

各 `SKILL.md` は、元のスキルを日本語で再構成し、内容を変更したものです。
