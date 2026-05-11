# PJ-Val

Valuation（企業価値評価）プロジェクト用ワークスペース。
[Claude Code Web (Cowork)](https://claude.ai/code) 上で
[`anthropics/financial-services`](https://github.com/anthropics/financial-services)
マーケットプレイスのプラグインを使って、DCF・Comps・IC メモ・リターン分析を
高速に組み立てることを目的としています。

---

## セットアップ

このリポジトリは Claude Code Web で開けばすぐに使えます。
追加のローカルインストールや手動の `claude plugin install` は不要です。

`.claude/settings.json` で次のマーケットプレイスとプラグインが
プロジェクトスコープで有効化されています:

| Marketplace | Source |
|-------------|--------|
| `claude-for-financial-services` | `github:anthropics/financial-services` |

| Plugin | 用途 |
|--------|------|
| `financial-analysis` | コア（DCF / Comps / LBO / 3-statement / Excel 監査） |
| `investment-banking` | CIM / Teaser / Buyer list / Merger model |
| `private-equity` | Sourcing / DD / IC memo / Returns |

セッション起動時にプラグインが自動でロードされます。
不要なプラグインを外したい、別プラグインを追加したい場合は
`.claude/settings.json` の `enabledPlugins` を編集してください。

---

## 主要スラッシュコマンドと使い方

### `/dcf` — DCF バリュエーション

WACC・FCF プロジェクション・ターミナルバリューを組み合わせた DCF を生成します。

```
/dcf
ticker: 7203.T (Toyota)
horizon: 5 years
wacc range: 7.0% / 7.5% / 8.0%
terminal growth: 1.5%
```

出力は `outputs/<案件コード>/dcf/` に保存し、必ず Gordon Growth と
Exit Multiple の両方でターミナルバリューを比較してください。

### `/comps` — Trading Comps

ピア企業を選定し、EV/EBITDA, EV/Sales, P/E などのマルチプルを並べた
比較表を生成します。

```
/comps
target: 7203.T
peers: 7267.T, 7201.T, F, GM, VWAGY
multiples: EV/EBITDA, EV/Sales, P/E (NTM and LTM)
```

ピアの選定根拠（業種・規模・地理）は IC memo に必ず明記してください。

### `/ic-memo` — Investment Committee メモ

DCF / Comps / リターンの結果を統合し、IC 提出用のメモをドラフトします。

```
/ic-memo
deal: Project Falcon
target: <Target Co>
investment thesis: <3 行>
deal structure: <equity / debt mix>
```

出力後は `/debug-model` でリンク先モデルを監査し、ナンバリング・通貨単位を
チェックすること。

### `/returns` — IRR / MOIC 感応度

エントリーマルチプル × エグジットマルチプル × ホールド期間の感応度表を
生成します。

```
/returns
entry ev/ebitda: 8.0x – 12.0x
exit ev/ebitda: 8.0x – 12.0x
hold: 3 / 5 / 7 years
leverage: 5.0x net debt / EBITDA
```

base ケースの数値は IC memo 本文と必ず一致させてください。

---

## ディレクトリ規約

```
PJ-Val/
├── .claude/
│   └── settings.json        # マーケットプレイスとプラグインの有効化
├── .mcp.json.example        # MCP データコネクタ雛形（11 プロバイダ）
├── CLAUDE.md                # Valuation 作業ルール
├── README.md                # 本ファイル
├── firm-context/            # 自社用語・プロセス・標準前提値
├── templates/               # ブランド付き PPT/Excel/Word テンプレート
├── docs/
│   └── msft-365-addin.md    # Excel/PPT 内アドインのデプロイ手順
├── managed-agents/          # 対話 UI なしの API デプロイ設定
│   └── valuation-reviewer/agent.yaml.example
├── inputs/                  # 元データ（10-K, CIM, etc.）日付付きで保存
└── outputs/
    └── <Ticker>-<YYYYMM>/   # 案件単位のモデル・メモ・チャート
        ├── dcf/
        ├── comps/
        ├── returns/
        └── ic-memo.md
```

## 追加セットアップ（任意）

本リポジトリは [`anthropics/financial-services`](https://github.com/anthropics/financial-services) が
推奨するカスタマイズポイントを取り込んでいます。必要に応じて利用してください。

| 項目 | 場所 | 概要 |
|------|------|------|
| MCP データコネクタ | `.mcp.json.example` | コピーして `.mcp.json` を作成（gitignore 済み）。API キーは env var 経由 |
| 自社用語・標準値 | `firm-context/README.md` | glossary / process / formatting / peer-sets 等を Markdown で配置 |
| ブランドテンプレート | `templates/README.md` | `/ppt-template` で取り込む PPT / Excel / Word の置き場 |
| Microsoft 365 アドイン | `docs/msft-365-addin.md` | Excel/PPT 内から Claude を呼ぶアドインのデプロイ手順 |
| Managed Agent (API) | `managed-agents/README.md` | headless で API デプロイする設定雛形 |

---

## ワークフロー例 — 新規案件

1. `inputs/` に元データを配置（`2026-Q1-10K.pdf` のように日付付き）。
2. `/comps` で peer set を作成 → `outputs/<案件>/comps/` に保存。
3. `/dcf` で base / bull / bear 3 シナリオを作成。
4. `/returns` で IRR / MOIC 感応度表を作成。
5. `/ic-memo` で 1〜4 を統合し IC ドラフトを作成。
6. `/debug-model` で Excel リンクを監査し、ブランチを push して PR を起票。

---

## 注意事項

- API キー、ベンダー認証情報、クライアント機密はコミット禁止。
  ローカル設定は `.claude/settings.local.json`、MCP の実キーは `.mcp.json`（共に gitignore 済み）を使う。
- `main` への直接 push は禁止。`claude/<topic>-<id>` ブランチで作業し PR を出す。
- 詳細な作業ルールは [`CLAUDE.md`](./CLAUDE.md) を参照。

## 免責事項 (Disclaimer)

このリポジトリで生成されるすべての出力は **アナリストのドラフト作業物** です:

- ✅ 人間レビューを前提としたドラフト
- ✅ サインオフ前のステージング
- ❌ 投資・法務・税務・会計のアドバイスではありません
- ❌ 取引執行、推奨、台帳記帳、与信承認の根拠にはしません

数値・前提・引用元の検証、適用法令・規制・社内コンプライアンスへの適合確認は
すべてユーザー側の責務です。

---

## 参考

- Anthropic Financial Services Plugins: <https://github.com/anthropics/financial-services>
- Claude Code Documentation: <https://docs.claude.com/claude-code>
