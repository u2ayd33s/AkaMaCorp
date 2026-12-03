---
tags: [index, agents]
---

# エージェント インデックス

[[CLAUDE|← Vault トップ]]

エージェント = 領域ごとの**役割メモ＋スキル集**（Claude Code のサブエージェント機能そのものではない）。
作業に入るときに該当の `CLAUDE.md` を読ませて使う。

| # | エージェント | 領域 |
|---|------------|------|
| 03 | [[03_obsidian/CLAUDE\|obsidian]] | Vault・ナレッジ管理 |
| 04 | [[04_designer/CLAUDE\|designer]] | Web UI/UX・Figma |
| 05 | [[05_sharepoint/CLAUDE\|sharepoint]] | SharePoint・ScriptLoader・REST API |
| 06 | spfx | （SPFx リポジトリの CLAUDE.md と .claude/skills へ移動済み） |\|spfx]] | SPFx Web パーツ・拡張機能 |
| 07 | [[07_frontend/CLAUDE\|frontend]] | HTML/CSS/JS・QA |
| 08 | [[08_discrepancy-check/CLAUDE\|discrepancy-check]] | Excel/Figma 差分チェック |
| 09 | [[09_wordpress/CLAUDE\|wordpress]] | WordPress テーマ・プラグイン |

（番号 01・02 は廃止した秘書・レビュワー。欠番のまま詰めない）

## 共通ルール

### タイムアウト・中断

| 状況 | 対応 |
|------|------|
| ツール呼び出し・処理が **10分以上** 応答しない | 作業を中断し、改善案をユーザーに提示する |
| 中断後の手順 | ① 何が止まっているか特定 → ② 原因を分析 → ③ 改善案を提示（リトライ・代替・スキップ） |
| やってはいけないこと | 同じ操作のリトライを続ける・黙って待ち続ける |

全リポジトリ・全エージェントに適用する。

### 作業の進め方
- 作業前に `knowledge/<プロジェクト>/INDEX.md` → `errors.md` → `workflow.md` を読む
- 小さな修正は直接やる。計画が要る大きな作業だけ、先に方針をユーザーに確認する
