# Task 3.5: Header コンポーネント作成

## 📋 タスク概要
アプリケーションのヘッダーコンポーネントを実装する

## 🎯 目的
- アプリタイトルの表示
- 完了済みタスク一括削除ボタン
- シンプルで見やすいヘッダーUI

## ✅ 完了条件
- [ ] src/components/Header.tsx が作成されている
- [ ] タイトルが表示されている
- [ ] 完了済み削除ボタンが実装されている
- [ ] レスポンシブデザインに対応
- [ ] Tailwind CSSでスタイリングされている

## 🔧 実装手順

### 1. src/components/Header.tsx を作成

```typescript
import { APP_CONFIG, UI_CONFIG } from '../constants';

interface HeaderProps {
  completedCount: number;
  onClearCompleted: () => void;
}

export function Header({ completedCount, onClearCompleted }: HeaderProps) {
  const handleClearCompleted = () => {
    if (completedCount === 0) return;

    if (window.confirm(UI_CONFIG.CLEAR_COMPLETED_CONFIRM)) {
      onClearCompleted();
    }
  };

  return (
    <header className="mb-8">
      <div className="flex items-center justify-between mb-4">
        <div>
          <h1 className="text-4xl font-bold text-gray-800 mb-1">
            {APP_CONFIG.APP_NAME}
          </h1>
          <p className="text-gray-500 text-sm">
            シンプルで使いやすいタスク管理アプリ
          </p>
        </div>

        {completedCount > 0 && (
          <button
            onClick={handleClearCompleted}
            className="px-4 py-2 text-sm text-gray-600 hover:text-red-600 hover:bg-red-50 rounded-lg transition-colors border border-gray-200 hover:border-red-200"
            aria-label={`完了済みタスク${completedCount}件を削除`}
          >
            完了済みを削除 ({completedCount})
          </button>
        )}
      </div>

      <div className="h-1 bg-gradient-to-r from-blue-500 via-purple-500 to-pink-500 rounded-full" />
    </header>
  );
}
```

### 2. レスポンシブ対応
```typescript
// モバイル向け調整版
export function Header({ completedCount, onClearCompleted }: HeaderProps) {
  const handleClearCompleted = () => {
    if (completedCount === 0) return;
    if (window.confirm(UI_CONFIG.CLEAR_COMPLETED_CONFIRM)) {
      onClearCompleted();
    }
  };

  return (
    <header className="mb-8">
      <div className="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-4 mb-4">
        <div>
          <h1 className="text-3xl sm:text-4xl font-bold text-gray-800 mb-1">
            {APP_CONFIG.APP_NAME}
          </h1>
          <p className="text-gray-500 text-sm">
            シンプルで使いやすいタスク管理アプリ
          </p>
        </div>

        {completedCount > 0 && (
          <button
            onClick={handleClearCompleted}
            className="px-4 py-2 text-sm text-gray-600 hover:text-red-600 hover:bg-red-50 rounded-lg transition-colors border border-gray-200 hover:border-red-200 whitespace-nowrap"
            aria-label={`完了済みタスク${completedCount}件を削除`}
          >
            完了済みを削除 ({completedCount})
          </button>
        )}
      </div>

      <div className="h-1 bg-gradient-to-r from-blue-500 via-purple-500 to-pink-500 rounded-full" />
    </header>
  );
}
```

### 3. インタラクションの確認
- 削除ボタンの確認ダイアログ
- 完了済みタスクがない場合はボタン非表示

## 📦 依存パッケージ
- react
- tailwindcss

## 🔗 依存関係
**依存するタスク:**
- Task 1.2: Tailwind CSS セットアップ
- Task 2.4: 定数ファイル

**このタスクに依存するタスク:**
- Task 4.1: App.tsx での統合

## 📝 検証方法
```tsx
// テスト用
import { Header } from './components/Header';

function Test() {
  return (
    <Header
      completedCount={5}
      onClearCompleted={() => console.log('Clear completed')}
    />
  );
}
```

## 🎨 デザイン要件
- モダンでクリーンなヘッダー
- グラデーションのアクセント
- レスポンシブ対応（モバイル・デスクトップ）
- 削除ボタンは目立ちすぎないデザイン

## ⚠️ 注意事項
- window.confirmは将来的にカスタムモーダルに置き換え可能
- 完了済みタスクがない場合はボタンを非表示

## ⏱️ 推定時間
15分

## 🏷️ タグ
`component` `header` `ui` `並列可能`

## 🔄 並列実行
Task 3.1, 3.2, 3.3, 3.4と並列実行可能
