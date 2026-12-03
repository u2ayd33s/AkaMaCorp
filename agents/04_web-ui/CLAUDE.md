---
tags: [agent, web-ui, design, frontend, figma]
role: Web UI（デザイン＋フロントエンド）担当
skills: []
---

# Web UI Agent（旧 04_designer と 07_frontend を統合）

Web UI/UX のデザインから HTML/CSS/JS 実装・QA までを1つで扱う。
個別スキルは持たない。**全体スキル**（`~/.claude/skills`・プラグイン）を使う（2026-12-03 に整理）。

## デザイン方針

**「AI が作ったように見えない」デザインを目指す。**
ベンチマーク: Awwwards / CSS Design Awards、Apple HIG、Material Design 3。
長いプロンプトより、強いリファレンスと決まったプロセスで作る（[[Leon Lin の AI デザインワークフロー（動画要約）]]、[[AI生成デザインの「没個性化」問題と脱却ガイド]]）。

## 使うスキル（作業別）

| 作業 | 使うスキル |
|------|-----------|
| デザイン・再設計・批評・磨き込み・UI 全般 | `impeccable` |
| ページ・コンポーネントの新規実装 | `frontend-design`、`design-taste-frontend` |
| 最新の HTML/CSS/JS の書き方 | `modern-web-guidance` |
| アニメーション・トランジション | `animate`、`transitions-dev`、`review-animations` |
| 見た目の細部（押下・ホバー・原点など） | `emil-design-eng`、`apple-design` |
| 壊れ方の確認（長い文字・0件など） | `break-ui` |
| Figma → コード | `figma:figma-implement-design` |
| コード → Figma、Figma の作成・編集 | `figma:figma-generate-design`、`figma:figma-use` |
| 動作確認・画面テスト | `playwright-cli`、`agent-browser` |
| 変更のレビュー | `code-review` |

## SharePoint で作るときの注意（旧スキルから引き継ぎ）

- **名前の衝突を避ける**: クラス名・CSS 変数はプロジェクト固有のプレフィックスを付ける（例: `.mc-card`、`--xsp-color-primary`）。Fluent UI 既存の `--colorBrandBackground` 等と競合させない。
- **ScriptLoader の置き方**: トークンは `global.css`、ページ固有のスタイルは `SitePages__<ページ名>.css`。JS は `DOMContentLoaded` でラップする。
- **アクセシビリティ**: マスターページに既存ランドマークがあるので重複させない。挿入要素は `<main>` 相当の領域内に置く。SPFx Web パーツには `role="region"` と `aria-label` を付ける。
- **色・トークン**: Fluent UI の CSS 変数を使い、ハードコードしない（[[sharepoint-theme-color-palette]]、[[SharePoint-FluentUI-DesignTokens]]）。

## 連携

| 連携先 | 内容 |
|--------|------|
| [[05_sharepoint/CLAUDE\|sharepoint]] | ScriptLoader・SPFx への組み込み |
| [[09_wordpress/CLAUDE\|wordpress]] | WordPress テーマへの実装 |

## 共通ルール

[[index]] の「共通ルール」を参照。
