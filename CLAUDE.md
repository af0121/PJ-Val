# PJ-Val — Valuation Workspace

このリポジトリは Valuation（企業価値評価）作業用のワークスペースです。
Claude Code Web (Cowork) で `claude-for-financial-services` マーケットプレイスの
プラグインを利用することを前提としています。

## 有効化済みプラグイン

`.claude/settings.json` で以下を有効化しています:

- `financial-analysis@claude-for-financial-services` — DCF / Comps / LBO / 3-statement 等のコア
- `investment-banking@claude-for-financial-services` — CIM / Teaser / Merger model 等の IB ワークフロー
- `private-equity@claude-for-financial-services` — IC memo / Returns / DD checklist 等の PE ワークフロー

セッション開始時にプラグインが自動的にロードされます。追加プラグインが必要な場合は
`.claude/settings.json` の `enabledPlugins` に追記してください。

## 主要スラッシュコマンド

| コマンド | 出典 plugin | 用途 |
|---------|------------|------|
| `/dcf` | financial-analysis | DCF バリュエーション (WACC, FCF, TV) |
| `/comps` | financial-analysis | 類似企業比較 (Trading Comps) |
| `/lbo` | financial-analysis | LBO モデル |
| `/3-statement-model` | financial-analysis | 3-statement モデル |
| `/debug-model` | financial-analysis | Excel モデル監査 |
| `/cim` | investment-banking | Confidential Information Memorandum |
| `/merger-model` | investment-banking | M&A アクリーション/ディリューション |
| `/ic-memo` | private-equity | Investment Committee メモ |
| `/returns` | private-equity | IRR / MOIC 感応度 |
| `/dd-checklist` | private-equity | デューデリ チェックリスト |

## Valuation 作業ルール

### 1. ソース管理
- 入力データ（決算 PDF、CIM、レンジ前提）は `inputs/` に配置し、ファイル名に日付を含める（例: `inputs/2026-Q1-10K.pdf`）。
- 生成物（モデル、メモ、チャート）は `outputs/<案件コード>/` に格納する。
- 案件コード命名: `<TargetTicker>-<YYYYMM>`（例: `outputs/AAPL-202605/`）。

### 2. モデリング規律
- すべての DCF / LBO / Comps モデルでは **前提（assumptions）と計算（calculations）と出力（outputs）を分離** する。
- セルの色分け: 入力=青、計算=黒、外部リンク=緑、ハードコード（例外）=赤 を維持する。
- WACC・成長率・倍率レンジは必ず **base / bull / bear** 3 シナリオで提示する。
- ターミナルバリューは **Gordon Growth と Exit Multiple の両方** を出し、相互チェックすること。

### 3. ソース引用
- 数値はすべて出典（10-K/10-Q ページ番号、ベンダー名、取得日）を脚注として残す。
- 推定値（estimate）と実績値（actual）を必ず区別してラベリングする。
- Comps の peer set 選定根拠を IC memo / レポート末尾に明記する。

### 4. 機密情報の取り扱い
- API キー、データプロバイダの認証情報、クライアント固有の機密データは **コミットしない**。
- 必要な秘匿情報はローカル環境変数または `.claude/settings.local.json`（gitignore 済み）で管理する。
- CIM やドラフト IC メモなど秘匿性の高い文書はリポジトリ外、または `outputs/` 配下に置きつつ Push 前に再確認する。

### 5. レビュー・承認
- IC memo (`/ic-memo`) を生成したら、必ず `/debug-model` でリンク先モデルを監査する。
- Returns 表 (`/returns`) は base ケースの IRR / MOIC が IC memo 本文と一致しているか手動で確認する。
- 最終アウトプットを共有する前に、ナンバリング・脚注・通貨単位（$mm / ¥bn）の一貫性をチェックする。

### 6. ブランチ戦略
- 作業ブランチ: `claude/<topic>-<short-id>`（例: `claude/setup-financial-analysis-Igacw`）。
- `main` への直接 push は禁止。必ず PR 経由でマージする。
- 1 PR = 1 案件 / 1 機能を原則とする。

## 出力ファイルの保存先（Output Style）

`xlsx-author` / `pptx-author` skill が生成するファイルは、**必ず案件単位の
ディレクトリに保存すること**:

```
outputs/<Ticker>-<YYYYMM>/
├── dcf/<Ticker>-DCF-v1.xlsx
├── comps/<Ticker>-Comps-v1.xlsx
├── returns/<Ticker>-Returns-v1.xlsx
├── ic-memo.md
└── deck/<Ticker>-Pitch-v1.pptx
```

ファイル名にはバージョン suffix（`-v1`, `-v2` …）を付け、上書きではなく
新規バージョンとして残す。最終版は `-final` 接尾辞を付ける。

## MCP データコネクタ

`.mcp.json.example` に Daloopa / FactSet / S&P / Moody's / LSEG / PitchBook など
本家リポジトリ準拠の 11 プロバイダ雛形を用意済み。利用するには:

1. `cp .mcp.json.example .mcp.json`（`.mcp.json` は gitignore 済み）
2. 自社で契約しているプロバイダのみ残し、不要な行は削除
3. API キーは **環境変数**（`DALOOPA_API_KEY` 等）で注入。**ファイルに直書きしない**。

## Firm Context / Templates

- `firm-context/` … 自社用語・プロセス・標準前提値（公開可能なもののみ）
- `templates/` … `/ppt-template` 用のブランド付きテンプレート（汎用のみ）
- 詳細は各ディレクトリの README を参照。

## Microsoft 365 Add-in / Managed Agent

- Excel/PPT 内から Claude を呼ぶアドイン: `docs/msft-365-addin.md`
- 対話 UI なしで API デプロイする Managed Agent: `managed-agents/README.md`
- いずれも **シークレットは env var 経由**。Azure / API キーは絶対にコミットしない。

## 重要な免責事項（Disclaimer）

このリポジトリで生成されるすべての出力は **アナリストのドラフト作業物** であり:

- ✅ 人間レビューに供することを目的としたもの
- ✅ サインオフ前のステージング
- ❌ 投資・法務・税務・会計のアドバイスではない
- ❌ 取引執行、推奨、台帳記帳、与信承認の根拠にはしない

**最終責任**: 数値・前提・引用元の検証、適用法令・規制・社内コンプライアンス
への適合確認はすべてユーザー側の責務とする。

## ローカル設定の上書き

個人用の設定（自分のショートカット、テーマ等）は `.claude/settings.local.json`
に書く。これは `.gitignore` で除外されているため、リポジトリには入りません。
