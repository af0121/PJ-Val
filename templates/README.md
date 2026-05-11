# Templates

ブランド付き PowerPoint / Excel / Word テンプレートを置く場所です。
`/ppt-template` コマンド（`financial-analysis` プラグイン同梱）が、ここに置かれた
PPT を読み取って `ppt-template-creator` skill を生成します。

## 推奨ファイル構成

```
templates/
├── pitch-deck.pptx           # 案件用ピッチデッキ
├── ic-memo.docx              # IC メモテンプレ
├── model-skeleton.xlsx       # DCF/LBO/Comps 用モデル雛形
└── one-pager.pptx            # 1 枚モノ
```

## ワークフロー

1. テンプレートをこのディレクトリに置く。
2. Claude Code Web セッションで以下を実行:
   ```
   /ppt-template templates/pitch-deck.pptx
   ```
3. 生成された skill が以後、自動的に同じレイアウト・フォント・色味で出力する。

## 注意

- **クライアントロゴや案件特定情報を含むテンプレートはコミットしない**。
  社内向け汎用テンプレートのみ。
- バイナリファイルなので、変更があれば PR の説明欄でスクリーンショットを添える。
