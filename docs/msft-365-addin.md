# Microsoft 365 Add-in セットアップ

Excel / PowerPoint / Word / Outlook 内から Claude を直接呼び出せる
Microsoft 365 アドインを、本リポジトリで使用するプラグイン環境と組み合わせて
デプロイする手順です。本家 [`anthropics/financial-services`](https://github.com/anthropics/financial-services)
の `claude-for-msft-365-install` プラグインを利用します。

> **重要**: アドインのデプロイには Azure 管理者同意（admin consent）と
> Microsoft Graph 認証情報が必要です。**本リポジトリには Azure / Graph の
> シークレットを一切コミットしないでください**。すべて環境変数または
> Azure Key Vault 経由で扱います。

## 前提条件

- Microsoft 365 テナントの **Global Administrator** 権限
- Azure AD アプリ登録権限
- Claude API へアクセスできるエンドポイント（以下のいずれか）:
  - Anthropic API 直接（`ANTHROPIC_API_KEY`）
  - Google Vertex AI（`VERTEX_PROJECT_ID`, `VERTEX_REGION`）
  - AWS Bedrock（`AWS_REGION`, IAM ロール）
  - 社内 LLM ゲートウェイ

## 手順

### 1. インストールプラグインを追加

Claude Code Web の `.claude/settings.json` に一時的にプラグインを追加:

```json
{
  "enabledPlugins": {
    "claude-for-msft-365-install@claude-for-financial-services": true
  }
}
```

### 2. セットアップコマンドを実行

セッション内で:

```
/claude-for-msft-365-install:setup
```

対話形式で以下を聞かれます:

| 質問項目 | 入力例（実値はコミット禁止） |
|---------|------------------------|
| Tenant ID | `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx` |
| App display name | `Claude for PJ-Val` |
| Routing target | `anthropic` / `vertex` / `bedrock` / `gateway` |
| Allowed user groups | `valuation-team@yourcorp.com` |

### 3. Azure 管理者同意

生成されたコンセント URL を Global Admin が開き、テナント全体に許可を付与します。

```
https://login.microsoftonline.com/<tenant-id>/adminconsent?client_id=<app-id>
```

### 4. アドインマニフェスト配布

`outputs/msft-365/manifest.xml`（生成される）を:

- **Microsoft 365 管理センター** → 統合アプリ → カスタムアプリのアップロード
- もしくは **Centralized Deployment** で Valuation チームのグループに配布

### 5. 動作確認

Excel を開き、リボンに `Claude` タブが現れることを確認。`/dcf` などの
スラッシュコマンドがアドイン内で利用できるようになります。

## 機密情報の取り扱い

- **コミット禁止**: `manifest.xml` に Tenant ID やクライアント ID が埋め込まれる
  ため、生成物は `outputs/msft-365/`（gitignore 検討）か、リポジトリ外で管理。
- **環境変数**: API キー類はローカルの `.env`（gitignore 済み）または社内シークレット
  ストアで管理し、`.claude/settings.local.json` から参照する。

## 参考

- 本家プラグイン: <https://github.com/anthropics/financial-services>
- Microsoft 365 アプリ管理ドキュメント: <https://learn.microsoft.com/microsoft-365/admin>
