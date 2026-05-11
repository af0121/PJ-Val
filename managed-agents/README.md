# Managed Agents (Headless / API デプロイ)

対話 UI を介さず、Claude API の `/v1/agents` エンドポイントに対して
Valuation ワークフローを直接デプロイするための設定置き場です。
本家 [`anthropics/financial-services`](https://github.com/anthropics/financial-services)
の `managed-agent-cookbooks/` の構造に準拠しています。

> **重要**: 本ディレクトリには **`ANTHROPIC_API_KEY` などのシークレットを
> 一切コミットしないでください**。すべて環境変数経由で扱います。

## ディレクトリ構成

```
managed-agents/
├── README.md
├── valuation-reviewer/
│   ├── agent.yaml.example     # オーケストレーション設定の雛形
│   ├── subagents/             # leaf-worker subagent 定義
│   └── examples/              # steering event のサンプル
└── ic-memo-drafter/
    ├── agent.yaml.example
    └── ...
```

## 雛形ファイル

`valuation-reviewer/agent.yaml.example` を参照。これをコピーして
`agent.yaml`（gitignore 推奨）として案件 / 用途別に編集します。

## デプロイ手順

```bash
# 1. 環境変数をセット (シェルに直接、またはローカルの .env 経由)
export ANTHROPIC_API_KEY=sk-ant-...

# 2. 本家リポジトリの deploy スクリプトを取得
git clone https://github.com/anthropics/financial-services /tmp/fs
cd /tmp/fs

# 3. このリポジトリの agent.yaml を参照させてデプロイ
ANTHROPIC_API_KEY=$ANTHROPIC_API_KEY \
  ./scripts/deploy-managed-agent.sh valuation-reviewer \
  --config /path/to/PJ-Val/managed-agents/valuation-reviewer/agent.yaml
```

## オーケストレーション

イベントループの参考実装は本家の `scripts/orchestrate.py` を流用します。
本リポジトリでは **設定 (yaml) のみ** を管理し、実行コードは本家側を
参照する方針とします（コードの重複を避けるため）。

## 機密情報の取り扱い

- `agent.yaml` 本体（実値入り）は **gitignore 推奨**。`agent.yaml.example` のみコミット。
- API キー、エンドポイント URL、社内システム認証情報は **環境変数**。
- 顧客データを含む steering event の examples は **コミット禁止**。サニタイズ済みダミーのみ。
