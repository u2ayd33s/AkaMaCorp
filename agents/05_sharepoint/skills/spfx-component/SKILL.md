---
name: spfx-component
description: SPFx (SharePoint Framework) の Web パーツ・拡張機能のコンポーネント実装（React / Fluent UI v9 / PnPjs v3）を支援するスキル。"SPFx", "web パーツ", "SharePoint コンポーネント", "拡張機能", "Application Customizer", "Field Customizer", "Command Set" などのキーワードが出たら使用する。実装パターン、プロパティパネル設計、ビルド・デプロイの流れをカバーする。
---

# SPFx コンポーネント実装

SPFx Web パーツ・拡張機能の設計から実装までを支援します。
雛形生成は `spfx-scaffold`、デプロイは `spfx-deploy`、テストは `spfx-test` を使う。

## 対応範囲

- **Web パーツ**: React（Fluent UI v9）
- **拡張機能**: Application Customizer, Field Customizer, ListView Command Set
- **プロパティパネル**: テキスト、ドロップダウン、トグル等のコントロール
- **データ取得**: PnPjs v3 / SharePoint REST API / Microsoft Graph

## 作業フロー

1. **要件確認**: Web パーツか拡張機能か / フレームワーク（React 推奨）/ 必要なプロパティ・データソース / 対象の SharePoint（Online / 2019 / 2016）
2. **スキャフォールド**: `yo @microsoft/sharepoint`（詳細は `spfx-scaffold`）
3. **コンポーネント実装**: 下記のパターンを使う
4. **ビルド・デプロイ**: `gulp bundle --ship` → `gulp package-solution --ship` で .sppkg を作り、App Catalog へアップロード（詳細は `spfx-deploy`）

## Web パーツ（React + Fluent UI v9）

```typescript
import * as React from 'react';
import { Text, Button } from '@fluentui/react-components';
import { spfi, SPFx } from '@pnp/sp';
import '@pnp/sp/webs';
import '@pnp/sp/lists';

interface IMyWebPartProps {
  title: string;
  context: WebPartContext;
}

const MyWebPart: React.FC<IMyWebPartProps> = ({ title, context }) => {
  const [items, setItems] = React.useState<unknown[]>([]);

  React.useEffect(() => {
    const sp = spfi().using(SPFx(context));
    sp.web.lists.getByTitle('MyList').items()
      .then(setItems)
      .catch(console.error);
  }, [context]);

  return (
    <div>
      <Text size={500} weight="semibold">{title}</Text>
      {/* コンテンツ */}
    </div>
  );
};

export default MyWebPart;
```

## Application Customizer（ヘッダー/フッター注入）

```typescript
import { override } from '@microsoft/decorators';
import { BaseApplicationCustomizer, PlaceholderName } from '@microsoft/sp-application-base';

export default class MyCustomizer extends BaseApplicationCustomizer {
  @override
  public onInit(): Promise<void> {
    const header = this.context.placeholderProvider.tryCreateContent(PlaceholderName.Top);
    if (header) {
      header.domElement.innerHTML = `<div class="custom-header">カスタムヘッダー</div>`;
    }
    return Promise.resolve();
  }
}
```

## プロパティパネル

```typescript
protected getPropertyPaneConfiguration(): IPropertyPaneConfiguration {
  return {
    pages: [{
      header: { description: '設定' },
      groups: [{
        groupName: '基本設定',
        groupFields: [
          PropertyPaneTextField('title', { label: 'タイトル' }),
          PropertyPaneDropdown('listName', {
            label: 'リスト名',
            options: this.listOptions
          })
        ]
      }]
    }]
  };
}
```

## ベストプラクティス

- Fluent UI v9（`@fluentui/react-components`）を使用（v8 は非推奨）
- PnPjs v3 でデータ取得（REST 直書きより型安全）
- すべてのプロパティに TypeScript 型を定義する
- `context.pageContext` からテナント情報を取得（ハードコード禁止）
- すべての非同期処理に try/catch を入れる

## 更新履歴
- v1.0: 初版作成
- v1.1: 05_sharepoint 版と 06_SPFx 版を統合（新しい 06 版に作業フローを追加）
