# AkaMaCorp

領域別の役割メモ（agents/）と、案件ごとのナレッジ（knowledge/）を Obsidian Vault で管理するリポジトリ。

## 構成

```
AkaMaCorp/
├── agents/        ← 領域別の役割メモ＋スキル（03〜09。01・02 は廃止）
│   └── index.md   ← 一覧と共通ルール
├── knowledge/     ← 案件・技術ごとのナレッジ（INDEX.md → errors.md → workflow.md）
├── memory/        ← 知見の置き場（insights / errors。日報は必要なときだけ）
├── CLAUDE.md      ← Claude Code の常時コンテキスト（運用ルールの正本）
└── README.md
```

## エージェント

| # | 名前 | 領域 |
|---|------|------|
| 03 | obsidian | Vault・ナレッジ管理 |
| 04 | designer | Web UI/UX・Figma（Awwwards / Apple HIG / Material 3 を基準） |
| 05 | sharepoint | SharePoint・ScriptLoader・REST API・Power Automate |
| 06 | spfx | SPFx Web パーツ・拡張機能 |
| 07 | frontend | HTML/CSS/JS・アクセシビリティ・QA |
| 08 | discrepancy-check | Excel/Figma 差分チェック |
| 09 | wordpress | WordPress テーマ・プラグイン |

## 変更するとき

- エージェントを追加・変更したら、`agents/index.md`・`CLAUDE.md` の表・この README の表を更新する。
- コミットは作業ブランチ → PR（詳細は `CLAUDE.md`）。
