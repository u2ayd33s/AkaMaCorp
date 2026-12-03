---
updated: 2026-12-03
---

# sharepoint-scriptloader ナレッジ INDEX

xsp-script-loader (v1.5.0.0) 用 JS/CSS スクリプト管理リポジトリの知見集。

## REST API

| ファイル | 種別 | 内容 |
|---------|------|------|
| [[render-list-data-as-stream]] | 📚reference | RenderListDataAsStream API・CAML ViewXml の仕様・パターン集 |
| [[SharePoint-REST-API-フィールド一覧]] | 📚reference | リスト/ライブラリで取得できるフィールド一覧 |
| [[SharePointページコメントREST-API]] | 📚reference | コメント取得・投稿の REST API 仕様 |

## Fluent UI / デザイントークン

| ファイル | 種別 | 内容 |
|---------|------|------|
| [[SharePoint-FluentUI-DesignTokens]] | 📚reference | SharePoint Fluent UI v3 デザイントークン一覧 |
| [[SharePoint-FluentUI-CSS変数リファレンス]] | 📚reference | CSS 変数の完全リファレンス |

## 検索・大量データ

| ファイル | 種別 | 内容 |
|---------|------|------|
| [[sharepoint_rest_api_over5000]] | 📚reference | 5,000件超のリストを REST API で取得する方法 |
| [[SharePoint_SearchAPI_調査まとめ]] | 📚reference | Search API・検索スキーマ・インデックスの調査まとめ |
| [sharepoint-search-api-notes.html](sharepoint-search-api-notes.html) | 📖how-to | Search REST API でニュース取得・カテゴリ絞り込みをした全記録 |
| [[highlighted-content-web-part]] | 📚reference | 注目コンテンツ Web パーツの高度な設定（Microsoft Learn 由来） |
| [[xspNewsPageSwitchTabs-v2]] | 📖how-to | ニュース一覧（カテゴリタブ・検索・タイル/リスト）スクリプトの実装詳細 |
| [[link-target-blank-rule]] | 📖how-to | 別タブを開く `<a>` は `target="_blank"`・`rel`・`data-interception="off"` の3属性セットで書くルール |

## CSP（Content Security Policy）

| ファイル | 種別 | 内容 |
|---------|------|------|
| [[sharepoint-csp-trusted-script-sources]] | 📚reference | 2026-03 から強制の CSP・信頼されたスクリプト ソース（管理センター＞詳細設定＞スクリプト ソース）の登録方法・localhost デバッグ許可 |

## 環境・バージョン

| ファイル | 種別 | 内容 |
|---------|------|------|
| [[sharepoint-product-version]] | 📚reference | SharePoint 製品バージョン確認ガイド |

## リポジトリ

- `MyCorp/sharepoint-scriptloader/src/` — スクリプト本体
- コーディング規約・命名規則 → `/scriptloader` スキル参照
