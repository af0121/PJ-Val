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

## ローカル設定の上書き

個人用の設定（自分のショートカット、テーマ等）は `.claude/settings.local.json`
に書く。これは `.gitignore` で除外されているため、リポジトリには入りません。
