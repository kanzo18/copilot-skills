---
name: entra-agent-user
description: "Microsoft Entra のエージェント ユーザー（agentUser）を作る手順を案内する。AI エージェントにメールボックス、Teams、組織図での表示を持たせる必要があるかを判断し、作成、上司の設定、ライセンス割り当て、エラー調査を支援する。「AI エージェントにメールアドレスを持たせたい」「Teams に参加させたい」「agentUser が作れない」と頼まれたときに使う。エージェント ID 自体の作成には entra-agent-id を使う。"
---

# Entra エージェント ユーザー

エージェント ユーザーは、ユーザーとしての ID が必要な場面だけに使う。

## 先に判断する

次のどれかが必要なら候補になる: 専用のメールボックスや予定表、Teams のチャットやチャネルへの参加、組織図への表示、ユーザーのトークン（`idtyp=user`）しか受け付けない API。

API でデータを読み書きするだけなら、エージェント ID で足りる。ライセンス費用と管理対象が増えるため、必要な理由を1文で書けない場合は作らないよう勧める。

## 守ること

- 作成、変更、ライセンス割り当ては実行しない。リクエストの案を示し、検証用テナントで先に試してもらう。
- 答える前に learn.microsoft.com で、API のバージョン、権限、制約を確認する。確認できなければ「未確認」と書く。

## 前提

- 親になるエージェント ID がある。通常のアプリ登録では代わりにならない。
- ロール: Agent ID Administrator 以上。
- 権限: `AgentIdUser.ReadWrite.IdentityParentedBy`（最小）。広い権限は `AgentIdUser.ReadWrite.All`、`User.ReadWrite.All`。
- 1つのエージェント ID に作れるエージェント ユーザーは1つ。

## 手順

1. 確認する: 用途、親のエージェント ID、表示名、UPN、責任者、必要なサービス、ライセンス。
2. 親の種類を確かめる。応答の `@odata.type` が `#microsoft.graph.agentIdentity` であること。

```http
GET https://graph.microsoft.com/v1.0/servicePrincipals/<エージェントIDのオブジェクトID>
```

3. 作成する。

```http
POST https://graph.microsoft.com/v1.0/users/microsoft.graph.agentUser
Content-Type: application/json

{
  "accountEnabled": true,
  "displayName": "<表示名>",
  "mailNickname": "<メールの別名>",
  "userPrincipalName": "<別名>@<検証済みドメイン>",
  "identityParentId": "<エージェントIDのオブジェクトID>"
}
```

4. 必要なら上司を設定する。

```http
PUT https://graph.microsoft.com/v1.0/users/<エージェントユーザーのID>/manager/$ref
Content-Type: application/json

{ "@odata.id": "https://graph.microsoft.com/v1.0/users/<上司のID>" }
```

5. メールボックスや Teams が必要なら、`usageLocation`（日本は `JP`）を設定してからライセンスを割り当てる。
6. サービスへの反映を確認する。メールボックスは数十分、Teams や組織図は1〜2日かかることがある。

## 制約

- パスワード、パスキー、対話型のサインインは使えない。親のエージェント ID の資格情報で認証する。
- 特権管理者ロールや、ロールを割り当て可能なグループには入れられない。

## 運用で決めておくこと

- 見た目で AI と分かる表示名
- 責任者と、異動時の引き継ぎ
- メールの外部送信を許すか
- 動的グループや全社配布リストに自動で入らないか
- 停止の方法。アカウントの無効化だけでなく、親のエージェント ID の権限と資格情報も止める

## エラー

| エラー | 主な原因 | 対処 |
|---|---|---|
| `IdentityParent does not exist` | 親がエージェント ID ではない | 手順2で種類を確かめる |
| 400（親が使用済み） | 親にエージェント ユーザーが既にいる | 既存を使うか、別のエージェント ID を作る |
| 409 | UPN が重複 | 別の UPN にする |
| ライセンスを割り当てられない | `usageLocation` が未設定、残数不足 | 設定と残数を確認する |

## 出力

1. 必要かどうかの判断と理由。
2. 前提の確認結果。
3. 順番どおりのリクエスト案と、必要な権限。
4. 確認方法、停止と削除の手順。
5. 確認した公式資料の URL と、未確認の点。

---

出典: https://github.com/github/awesome-copilot/tree/main/skills/entra-agent-user （MIT）をもとに、Copilot 用に日本語で再構成。
