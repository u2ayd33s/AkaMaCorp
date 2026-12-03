---
tags: [vault, claude-code-context]
---

# AkaMaCorp Vault — Claude Code コンテキスト

## このVaultについて
AkaMaCorp は **ナレッジベース（knowledge/）＋領域別の役割メモ（agents/）** を Obsidian Vault として管理し、Claude Code で編集する。
エージェント一覧・共通ルール: [[agents/index]]

## エージェント構成
| # | エージェント | 役割 |
|---|------------|------|
| 03 | [[03_obsidian/CLAUDE\|obsidian]] | Obsidian・ナレッジ管理 |
| 04 | [[04_designer/CLAUDE\|designer]] | Web UI/UX・Figma |
| 05 | [[05_sharepoint/CLAUDE\|sharepoint]] | SharePoint・ScriptLoader・REST API |
| 06 | spfx | （SPFx リポジトリの CLAUDE.md と .claude/skills へ移動済み） |\|spfx]] | SPFx Web パーツ・拡張機能・App Catalog |
| 07 | [[07_frontend/CLAUDE\|frontend]] | HTML/CSS/JS・QA |
| 08 | [[08_discrepancy-check/CLAUDE\|discrepancy-check]] | Excel/Figma差分チェック |
| 09 | [[09_wordpress/CLAUDE\|wordpress]] | WordPress テーマ・プラグイン |

（01 秘書・02 レビュワーは 2026-12-03 に廃止。運用フロー SPRINT-FLOW も廃止。履歴は git に残る）

## knowledge/ の使い方

各プロジェクトに関するナレッジを格納する。エージェントは作業前に参照し、作業後に更新する。

| パス | 内容 |
|------|------|
| `knowledge/_templates/` | ナレッジファイルのテンプレート |
| `knowledge/[プロジェクト名]/INDEX.md` | プロジェクト概要・ナレッジ一覧 |
| `knowledge/[プロジェクト名]/workflow.md` | 作業フロー・手順 |
| `knowledge/[プロジェクト名]/csv-rules.md` | データ仕様・フォーマットルール |
| `knowledge/[プロジェクト名]/errors.md` | エラー集・トラブルシューティング |
| `knowledge/[プロジェクト名]/figma-structure.md` | Figmaノード構造（必要に応じて） |

### ナレッジ運用ルール（全エージェント共通）
1. **作業開始前**: 対象プロジェクトの `INDEX.md` → `errors.md` → `workflow.md` の順に読む
2. **作業中に新事象が発生**: メモしておく
3. **作業終了後**: 新しい知見・エラー・ルール変更を該当ファイルに追記し `updated` 日付を更新する

## memory/ の使い方（縮小運用・2026-12-03〜）
日報は**毎回は書かない**。次のときだけ書く:
- 大きな設計判断をした / 同じ失敗を繰り返しそうなハマりどころを見つけた / 再利用できる手順ができた

書き先:
- 1件の知見・ハマり → `memory/insights/YYYY-MM-DD_タイトル.md`、`memory/errors/YYYY-MM-DD_タイトル.md`
- 案件の手順・仕様・エラー集 → `knowledge/<プロジェクト>/`（こちらが本命）
- その日のまとまった作業記録が要るときだけ `memory/daily/YYYY-MM-DD.md`
- 過去の日報・結晶化記録は履歴として残す。[[dashboard]] は insights/errors の一覧

## Claude Code がやること
- ナレッジに残す価値のある知見があったときだけ、上の書き先に記録する（毎回の日報は不要）
- ノートのフロントマターは必ず `date`, `tags` を含める
- コミット・PR は PR 1本にまとめる。日報のためだけの PR を作らない

## フォルダ構造ルール（複雑化防止）

### agents/
- 各エージェントフォルダには `CLAUDE.md` と `skills/` のみ置く
- **ビルド成果物・sppkg展開物・バイナリは置かない**（→ 各リポジトリの sppkg/ で管理）
- 新エージェント追加時は番号プレフィックス付きフォルダを作成し `agents/index.md` を更新する

### memory/
- 日次ログ: `memory/daily/YYYY-MM-DD.md`（命名規則厳守、プレフィックス禁止）
- INSIGHT: `memory/insights/YYYY-MM-DD_タイトル.md`
- ERROR: `memory/errors/YYYY-MM-DD_タイトル.md`
- **ルートに `insights.md` / `error-patterns.md` などの単一集約ファイルを作らない**（サブフォルダで管理）

### knowledge/
- プロジェクト単位でフォルダを作成: `knowledge/[プロジェクト名]/`
- 汎用ノートは `knowledge/notes/` に置く
- **スクリプト本体・sppkg・画像などの成果物は置かない**（→ 各リポジトリで管理）

---

## 記法ルール
- リンク: `[[ノート名]]` を積極使用
- タグ: kebab-case（例: `#sharepoint`, `#ai-skill`）
- ファイル名: 日本語OK、スペースはハイフン

---

## コミット・PR ルール

**このリポジトリ内の変更は、必ず `u2ayd33s/AkaMaCorp` に対してコミット・PRを行う。**
MyCorp（DiscrepancyCheck）リポジトリに直接プッシュしない。

| 作業内容 | 対象リポジトリ |
|---------|--------------|
| Vault ノート・ナレッジ・エージェント等の変更 | `u2ayd33s/AkaMaCorp` |
| サブモジュールポインタ更新（AkaMaCorp 側） | `u2ayd33s/AkaMaCorp` の PR マージ後に MyCorp で行う |

### ブランチ戦略（必須）

**main ブランチに直接コミット・プッシュしない。必ず作業用ブランチを作成してから PR を行う。**

| プレフィックス | 用途 | 例 |
|--------------|------|-----|
| `feat/` | 新機能・ナレッジ追加 | `feat/add-spfx-knowledge` |
| `fix/` | 修正 | `fix/daily-template` |
| `docs/` | ドキュメント変更 | `docs/update-agents-index` |
| `chore/` | 設定・雑務 | `chore/update-skills` |

**手順:**
1. `git checkout main && git pull origin main` で最新化
2. `git checkout -b <prefix>/<description>` でブランチ作成（英語・kebab-case）
3. 変更をコミット（ファイル個別指定）
4. `git push -u origin <branch-name>` でリモートへプッシュ
5. `gh pr create` で PR を作成
