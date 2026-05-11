# 9501 東京電力ホールディングス — Trading Comps v1

> **ステータス**: ドラフト (v1) — 数値は推定値 (estimate) およびプレースホルダー (TBD)。
> 最新の決算短信を `inputs/` に投入後、v2 で実績値に差し替えます。
> **最終更新**: 2026-05-11

---

## 1. Peer Set 選定

### 選定基準
- 規制業（送配電・小売）を含む **日本国内の一般電気事業者**
- 福島後の業界再編・自由化を共通の構造変化として共有
- 時価総額 1,000 億円以上、上場継続

### Peer Set (5 社)

| Ticker | 社名 | 主要事業 | コメント |
|--------|-----|---------|---------|
| **9501.T** | **東京電力 HD** (target) | 関東圏 発送配電・小売 | Fukushima 関連負債と再稼働可否が固有論点 |
| 9502.T | 中部電力 | 中部圏 発送配電・小売 | LNG 比率高、原発再稼働は限定的 |
| 9503.T | 関西電力 | 関西圏 発送配電・小売 | 大飯・高浜原発が稼働中（業界内で最も早い再稼働進展） |
| 9506.T | 東北電力 | 東北圏 発送配電・小売 | 女川 2 号機 2024 年再稼働、設備老朽化が論点 |
| 9508.T | 九州電力 | 九州圏 発送配電・小売 | 玄海・川内 4 基稼働、業界 PBR 最上位 |

### あえて除外したピア
- **沖縄電力 (9511)**: 規模・島嶼系統で構造が異なる
- **電源開発 J-Power (9513)**: 卸電力中心、小売を持たない
- **欧米 utilities (NEE / EDF / Iberdrola)**: 規制環境と料金体系が異なるため別カット

---

## 2. マルチプル比較表 (v1: プレースホルダー)

> **重要**: 下記の数値は **業界レンジの代表値** であり、9501 個別の決算値ではありません。
> 個社の数値は最新 決算短信 / 有報を `inputs/` に投入後に置換します。

| Metric | 9501 (TEPCO) | 9502 (Chubu) | 9503 (Kansai) | 9506 (Tohoku) | 9508 (Kyushu) | **Median** | **Mean** |
|--------|-------------|--------------|---------------|---------------|---------------|------------|----------|
| 時価総額 (¥bn) | TBD | TBD | TBD | TBD | TBD | TBD | TBD |
| Net Debt (¥bn) | TBD¹ | TBD | TBD | TBD | TBD | — | — |
| EV (¥bn) | TBD | TBD | TBD | TBD | TBD | — | — |
| Revenue LTM (¥bn) | TBD | TBD | TBD | TBD | TBD | — | — |
| EBITDA LTM (¥bn) | TBD | TBD | TBD | TBD | TBD | — | — |
| EBITDA NTM (¥bn) | TBD² | TBD² | TBD² | TBD² | TBD² | — | — |
| Net Income LTM (¥bn) | TBD | TBD | TBD | TBD | TBD | — | — |
| **EV/EBITDA (LTM)** | TBD | TBD | TBD | TBD | TBD | — | — |
| **EV/EBITDA (NTM)** | TBD² | TBD² | TBD² | TBD² | TBD² | — | — |
| **EV/Sales (LTM)** | TBD | TBD | TBD | TBD | TBD | — | — |
| **P/E (NTM)** | TBD² | TBD² | TBD² | TBD² | TBD² | — | — |
| **P/B** | TBD | TBD | TBD | TBD | TBD | — | — |
| **Div Yield** | TBD | TBD | TBD | TBD | TBD | — | — |

¹ TEPCO の Net Debt には Fukushima 賠償関連の交付国債返済義務を **含む / 含まない** 2 通りで計算し、両方を IC メモに併記する必要あり。
² コンセンサス値。Bloomberg / IBES / QUICK のいずれかを出典として明記する。

---

## 3. 業界マルチプルレンジ (一般的レファレンス)

業界経験則として、規制電力 utility のマルチプルは以下のレンジに収まることが多い:

| Metric | Low | Median | High | コメント |
|--------|-----|--------|------|---------|
| EV/EBITDA (NTM) | 5.0x | 7.0x | 9.0x | 規制 utility は資本集約で EBITDA マルチプルは中位 |
| P/E (NTM) | 8.0x | 12.0x | 16.0x | 安定配当銘柄として PER は債券代替的に評価 |
| P/B | 0.4x | 0.7x | 1.1x | 多くが PBR 1x 割れ（簿価が大きく、ROE が低い） |
| Div Yield | 2.5% | 4.0% | 5.5% | TEPCO は無配 / 復配検討中で例外 |

---

## 4. TEPCO 固有の評価上の注意

### a. Fukushima 関連債務の扱い
- 原子力損害賠償・廃炉等支援機構 (NDF) を通じた **交付国債** は、PL 上は除染費用として認識、BS 上は債務として残る。
- 株式市場の評価は「将来の追加負担リスク」の織り込み度合いで分かれる。**Comps 比較では Net Debt の定義を必ず脚注で明示**すること。

### b. 柏崎刈羽原発の再稼働
- 6 号機 / 7 号機の再稼働可否が **NTM EBITDA に与えるインパクトは ±¥200–400bn 規模** と推定されることが多い。
- マルチプル比較は **再稼働シナリオ別 (Base: 限定的 / Bull: 7 号機 2026 内 / Bear: 不稼働継続)** で 3 ケース提示すべき。

### c. 配当再開
- 2025 年度時点で TEPCO は無配。復配観測が出る度に株価がジャンプする構造。
- **Div Yield は機械的にゼロ表示**になるため、ピア比較から外して別建てで論じる。

---

## 5. v2 に向けたデータ取得 TODO

データ差し替えのため、以下を `inputs/` に配置してください:

- [ ] `inputs/9501-2026-04Q-tanshin.pdf` — TEPCO HD 最新決算短信
- [ ] `inputs/9502-2026-04Q-tanshin.pdf` — Chubu
- [ ] `inputs/9503-2026-04Q-tanshin.pdf` — Kansai
- [ ] `inputs/9506-2026-04Q-tanshin.pdf` — Tohoku
- [ ] `inputs/9508-2026-04Q-tanshin.pdf` — Kyushu
- [ ] コンセンサス NTM 数値（Bloomberg / QUICK 等のスクショ or CSV）
- [ ] 5 社の Net Debt 内訳（Fukushima 国債返済義務を含む / 含まないの 2 通り）

---

## 6. ソース引用 (v2 で埋める)

| データ | 出典 | 取得日 |
|--------|-----|--------|
| 各社 LTM 財務 | 各社 決算短信 (TBD ページ) | TBD |
| NTM コンセンサス | TBD | TBD |
| 株価 | TSE 終値 (TBD) | TBD |
| 業界レンジ | アナリストレポート (TBD) | TBD |

---

_Drafted by Claude (analyst draft). All figures are estimates pending data ingestion._
