---
name: entra-agent-id
description: "AI エージェント専用の ID を Microsoft Entra Agent ID で設計、作成する手順と、トークン取得や権限付与のエラー調査を案内する。ブループリント、ブループリント プリンシパル、エージェント ID、スポンサーを扱う。「AI エージェントに ID を持たせたい」「エージェントごとに権限と監査を分けたい」「AADSTS82001 や AADSTS700211 が出る」と頼まれたときに使う。通常のアプリ登録や、メールボックスを持つエージェント ユーザーの作成には使わない。"
---

# Microsoft Entra Agent ID

共有のアプリ登録を使い回さず、エージェントごとに ID、権限、監査記録を分ける。

## 守ること

- 作成、権限付与、同意は実行しない。リクエストの案を示し、ユーザーが検証用テナントで先に試す。
- この機能は仕様の変更が多い。答える前に learn.microsoft.com で、API のバージョン、必要なロール、権限名を確認する。確認できなければ「未確認」と書く。
- シークレットの値を回答に書かない。貼られたら無効化を勧める。

## 構成

```
ブループリント（アプリケーション）        種類ごとに1つ。資格情報はここに置く
  └ ブループリント プリンシパル            テナント内のサービス プリンシパル
       ├ エージェント ID: 1号              実体ごとに1つ。資格情報を持てない
       └ エージェント ID: 2号
```

スポンサーは、そのエージェントに責任を持つ人。作成時に必須。

## 手順

1. 確認する: 用途、実体の数、動く場所、必要なデータと権限、無人で動くか利用者の代わりに動くか、責任者。
2. 設計を示す: ブループリントの単位、エージェント ID の単位、権限、資格情報、責任者、廃止の方法。
3. 必要なロールを確認する。作成には Agent ID Developer か Agent ID Administrator が目安。権限の同意には別の管理者ロールが要る。
4. 作成のリクエストを順番に示す。

| 順番 | 操作 | エンドポイント |
|---|---|---|
| 1 | ブループリントの作成 | `POST /v1.0/applications/microsoft.graph.agentIdentityBlueprint` |
| 2 | ブループリント プリンシパルの作成 | `POST /v1.0/servicePrincipals/microsoft.graph.agentIdentityBlueprintPrincipal` |
| 3 | エージェント ID の作成 | `POST /v1.0/servicePrincipals/microsoft.graph.agentIdentity` |
| 4 | アプリケーション権限の付与 | `POST /v1.0/servicePrincipals/{id}/appRoleAssignments` |
| 4 | 委任された権限の付与 | `POST /v1.0/oauth2PermissionGrants` |

作成の本文の例:

```json
{
  "displayName": "<ブループリント名>",
  "sponsors@odata.bind": ["https://graph.microsoft.com/v1.0/users/<スポンサーのオブジェクトID>"]
}
```

手順2の本文は `{"appId": "<ブループリントの appId>"}`。手順3では `displayName`、`agentIdentityBlueprintId`（ブループリントの appId）、スポンサーを指定する。どのリクエストにも `OData-Version: 4.0` ヘッダーを付ける。

5. 権限と動作の確認方法、廃止の手順を付ける。

## 間違えやすい点

- API で複数の実体を持つブループリントを作っても、プリンシパルは自動では作られない。管理センターのウィザードで作った場合は作成済みなので、重ねて作らない。
- 資格情報はブループリントに置く。エージェント ID に付けると `PropertyNotCompatibleWithAgentIdentity` になる。
- 本番ではマネージド ID とフェデレーション資格情報を使う。シークレットは検証だけにする。
- 作成の API に Azure CLI のトークンや `DefaultAzureCredential` を使うと 403 になる。専用のアプリ登録か、範囲を指定した `Connect-MgGraph` を使う。
- 権限はエージェント ID ごとに付ける。プリンシパルにまとめて付けない。
- トークンの取得は2段階。1段目はブループリントの資格情報に `fmi_path` を付け、2段目でそのトークンを `client_assertion` に使う。どちらもスコープは `/.default`。
- 同意の直後は反映まで30〜120秒かかることがある。

## エラー

| エラー | 主な原因 | 対処 |
|---|---|---|
| `AADSTS82001` | RFC 8693 のトークン交換を使った | `client_credentials` と `fmi_path` を使う |
| `AADSTS700211` | 1段目のテナントが違う | エージェント ID のホームテナントを指定する |
| `AADSTS50013` | 利用者のトークンの宛先が Graph になっている | ブループリントの API を宛先にする |
| `AADSTS65001` | 同意が無い、個別のスコープを指定した | 権限を確認し `/.default` を使う |
| `Agent Blueprint Principal does not exist` | 手順2が抜けている | プリンシパルを作る |
| 403 | 権限が無い、反映待ち、CLI のトークン | 付与先とトークンの種類を確認する |

## 出力

1. 設計の要約と、責任者、権限の表。
2. 順番どおりのリクエスト案。置き換える値は `<...>` で示す。
3. 確認方法と、取り消し・廃止の手順。
4. 確認した公式資料の URL と、未確認の点。

---

出典: https://github.com/microsoft/azure-skills （MIT）をもとに、Copilot 用に日本語で再構成。
