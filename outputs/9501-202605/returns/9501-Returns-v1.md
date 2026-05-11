# 9501 東京電力 HD — Returns Sensitivity v1

> **注意**: TEPCO は **上場銘柄**であり、典型的な PE 投資先（非公開化 LBO）の対象ではありません。
> 本シートは「**仮想的に 5 年ホールドで投資した場合の IRR / MOIC**」を、株式投資判断の
> リファレンスとして提示します。実際の PE 案件であれば LBO 構造（負債調達、Exit 想定買い手）の
> 前提を別途整理する必要があります。
>
> **ステータス**: ドラフト (v1)。エントリー株価は仮置き。v2 で時価に差替。
> **最終更新**: 2026-05-11

---

## 1. 投資前提 (Base ケース)

| 項目 | 値 | コメント |
|-----|-----|---------|
| エントリー株価 | ¥TBD | 2026-05-11 終値（要差替） |
| 取得株数 | — | 純株式投資想定（買収プレミアム等なし） |
| エントリー EV | ¥TBD | DCF v1 セクション 5 参照 |
| エントリー EV/EBITDA (NTM) | ~5.0x | Peer 比ディスカウント |
| ホールド期間 | 5 年 (FY26–FY30) | KK 再稼働サイクルと整合 |
| 想定 Exit Multiple | 6.5x EV/EBITDA NTM | 業界 Median (7.0x) のやや下 |
| 想定 Exit EBITDA | ¥1,250bn | FY30E (Base) |

---

## 2. IRR / MOIC 感応度表

### a. Exit Multiple × Hold Period (Base EBITDA path)

|             | Hold 3 年 | Hold 5 年 | Hold 7 年 |
|------------|----------|----------|----------|
| Exit 5.5x  | IRR TBD% / MOIC TBDx | IRR TBD% / MOIC TBDx | IRR TBD% / MOIC TBDx |
| Exit 6.5x  | IRR TBD% / MOIC TBDx | **IRR TBD% / MOIC TBDx** ← Base | IRR TBD% / MOIC TBDx |
| Exit 7.5x  | IRR TBD% / MOIC TBDx | IRR TBD% / MOIC TBDx | IRR TBD% / MOIC TBDx |
| Exit 8.5x  | IRR TBD% / MOIC TBDx | IRR TBD% / MOIC TBDx | IRR TBD% / MOIC TBDx |

### b. EBITDA シナリオ × Exit Multiple (5 年ホールド)

|             | Bear EBITDA (¥1,000bn) | Base EBITDA (¥1,250bn) | Bull EBITDA (¥1,400bn) |
|------------|------------------------|------------------------|------------------------|
| Exit 5.5x  | IRR TBD% | IRR TBD% | IRR TBD% |
| Exit 6.5x  | IRR TBD% | **IRR TBD%** ← Base | IRR TBD% |
| Exit 7.5x  | IRR TBD% | IRR TBD% | IRR TBD% |

---

## 3. リターンドライバー分解 (Base ケース 5 年)

| ドライバー | 寄与 (推定) | 説明 |
|----------|-----------|------|
| EBITDA 成長 (¥850→¥1,250bn) | +X% | KK 再稼働 + 規制料金改定 |
| Multiple Re-rating (5.0x→6.5x) | +X% | 業界中央値への収束 |
| Deleveraging (Fukushima 国債返済進展) | +X% | Net Debt 圧縮による Equity 比率上昇 |
| 配当 (FY28 復配想定) | +X% | 限定的（無配期間長い） |
| **合計 IRR (Base)** | **TBD%** | |

---

## 4. 損益分岐分析

### 元本割れ条件 (5 年 IRR ≤ 0%)
- **Exit Multiple が 4.0x 未満** に低下するシナリオ
  → 規制リスク（料金引下げ）+ KK 不稼働 + 追加賠償義務発生の **同時発現**が必要
- **FY30 EBITDA が ¥700bn を下回る** シナリオ
  → 大規模な追加損失（地震・規制変更）が必要

### Base ケース IRR レンジ (推定)
- **+10〜15% / 年** が出れば成功（規制 utility の長期実績 +5〜8% を上回る）
- 主要アップサイドは **KK 7 号機の 2027 年内再稼働**
- 主要ダウンサイドは **追加賠償義務 / 規制料金改定の不利な決着**

---

## 5. v2 に向けた TODO

- [ ] エントリー株価を 2026-05-11 時点の TSE 終値で確定
- [ ] 株数を最新有報で確定し Equity Value を確定
- [ ] DCF v2 の Base / Bull / Bear EBITDA を引数として IRR を再計算
- [ ] Fukushima 関連 NDF 拠出スケジュールを 5 年 FCF に反映

---

_Drafted by Claude (analyst draft). All figures are placeholders pending data ingestion._
