# Task 5.1: Biomeでコードチェック

## 📋 タスク概要
Biomeを使用してコード品質チェックとフォーマットを実行する

## 🎯 目的
- コード品質の保証
- 一貫したコードスタイル
- 潜在的なバグの検出

## ✅ 完了条件
- [ ] Biomeリント実行でエラーなし
- [ ] Biomeフォーマット実行で整形完了
- [ ] すべてのファイルが統一されたスタイル
- [ ] TypeScriptの型エラーなし
- [ ] ビルドが成功する

## 🔧 実装手順

### 1. Biomeでリンティング
```bash
npm run lint
```

エラーがある場合は修正:
```bash
# 自動修正可能なエラーを修正
npm run check
```

### 2. フォーマット実行
```bash
npm run format
```

### 3. TypeScript型チェック
```bash
npx tsc --noEmit
```

### 4. ビルドテスト
```bash
npm run build
```

### 5. よくある問題と修正

#### インポートの整理
Biomeが自動的にインポートを整理します:
```typescript
// Before
import { useState } from 'react';
import type { Todo } from '../types/todo';
import { TodoItem } from './TodoItem';

// After (Biomeが自動整理)
import { useState } from 'react';
import type { Todo } from '../types/todo';
import { TodoItem } from './TodoItem';
```

#### 未使用変数の削除
```typescript
// Error: 未使用変数
const unusedVar = 123;

// Fix: 削除または使用
// 削除するか、変数名を _ で始める
const _unusedVar = 123;
```

#### console.logの扱い
```typescript
// 開発中は許可されるが、本番前に削除推奨
console.log('Debug:', data);

// または
// eslint-disable-next-line no-console
console.log('Debug:', data);
```

### 6. package.jsonスクリプトの確認

```json
{
  "scripts": {
    "dev": "vite",
    "build": "tsc && vite build",
    "lint": "biome lint ./src",
    "format": "biome format --write ./src",
    "check": "biome check --write ./src",
    "preview": "vite preview"
  }
}
```

## 📦 依存パッケージ
- @biomejs/biome
- typescript

## 🔗 依存関係
**依存するタスク:**
- Task 1.3: Biome セットアップ
- Task 4.1: App.tsx での統合
- すべてのコンポーネント実装タスク

**このタスクに依存するタスク:**
- Task 5.2: README.md 作成

## 📝 検証方法

### チェックリスト
```bash
# 1. リント
npm run lint
# => エラーなし

# 2. フォーマット
npm run format
# => ファイルが整形される

# 3. 型チェック
npx tsc --noEmit
# => エラーなし

# 4. ビルド
npm run build
# => 成功

# 5. プレビュー
npm run preview
# => 正常に動作
```

### 自動化（オプション）
package.jsonに追加:
```json
{
  "scripts": {
    "validate": "npm run check && tsc --noEmit && npm run build"
  }
}
```

## ⚠️ 注意事項
- ビルドエラーはすべて解決する
- 型エラーは妥協しない
- console.logは開発中のみ許可
- 未使用のインポートは削除

## 🎯 品質基準
- Biome: エラー 0件
- TypeScript: エラー 0件
- ビルド: 成功
- バンドルサイズ: 適切（200KB以下推奨）

## ⏱️ 推定時間
20分（修正時間含む）

## 🏷️ タグ
`quality` `biome` `lint` `format` `typescript`
