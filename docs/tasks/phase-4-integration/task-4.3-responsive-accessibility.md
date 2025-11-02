# Task 4.3: レスポンシブ調整とアクセシビリティ

## 📋 タスク概要
レスポンシブデザインの最適化とアクセシビリティの向上

## 🎯 目的
- モバイル・タブレット・デスクトップ対応
- アクセシビリティ基準の遵守
- ユーザビリティの向上

## ✅ 完了条件
- [ ] モバイル表示が最適化されている
- [ ] タブレット表示が最適化されている
- [ ] キーボードナビゲーションが機能する
- [ ] スクリーンリーダー対応が完了している
- [ ] ダークモード対応（オプション）

## 🔧 実装手順

### 1. レスポンシブブレークポイントの確認

Tailwindのデフォルトブレークポイント:
- sm: 640px
- md: 768px
- lg: 1024px
- xl: 1280px
- 2xl: 1536px

### 2. App.tsxのレスポンシブ調整

```typescript
function App() {
  const {
    todos,
    filter,
    stats,
    setFilter,
    addTodo,
    deleteTodo,
    toggleTodo,
    updateTodo,
    clearCompleted,
  } = useTodos();

  return (
    <div className="min-h-screen bg-gradient-to-br from-blue-50 via-white to-purple-50">
      {/* レスポンシブコンテナ */}
      <div className="container mx-auto px-4 sm:px-6 lg:px-8 py-6 sm:py-8 max-w-3xl">
        <Header completedCount={stats.completed} onClearCompleted={clearCompleted} />
        <TodoForm onAdd={addTodo} />
        <Filter currentFilter={filter} onFilterChange={setFilter} stats={stats} />
        <TodoList
          todos={todos}
          filter={filter}
          onToggle={toggleTodo}
          onDelete={deleteTodo}
          onUpdate={updateTodo}
        />
        <footer className="mt-8 sm:mt-12 text-center text-xs sm:text-sm text-gray-500">
          <p>© 2024 Modern Todo App. Built with React + TypeScript + Tailwind CSS</p>
        </footer>
      </div>
    </div>
  );
}
```

### 3. アクセシビリティチェックリスト

#### キーボードナビゲーション
- [ ] Tab キーでフォーカス移動
- [ ] Enter キーで送信・実行
- [ ] Escape キーでキャンセル
- [ ] Space キーでチェックボックス切り替え

#### ARIA属性の確認
- [ ] aria-label: ボタンやインタラクティブ要素
- [ ] aria-labelledby: セクション見出し
- [ ] aria-describedby: エラーメッセージ
- [ ] aria-invalid: バリデーションエラー
- [ ] aria-pressed: トグルボタン
- [ ] role="alert": エラー・警告メッセージ

#### フォーカス管理
```typescript
// 例: フォーカスインジケーターの追加
className="focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2"
```

### 4. ダークモード対応（オプション）

tailwind.config.js:
```javascript
export default {
  darkMode: 'class', // または 'media'
  // ... 他の設定
};
```

App.tsx に追加:
```typescript
<html className="dark"> // ダークモード有効時
```

スタイル例:
```typescript
className="bg-white dark:bg-gray-800 text-gray-800 dark:text-white"
```

### 5. メタタグの追加

index.html:
```html
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="description" content="シンプルで使いやすいタスク管理アプリケーション" />
  <meta name="theme-color" content="#3B82F6" />
  <title>Modern Todo App - タスク管理アプリ</title>
</head>
```

## 📦 依存パッケージ
なし（既存パッケージで対応可能）

## 🔗 依存関係
**依存するタスク:**
- Task 4.1: App.tsx での統合
- Task 4.2: グローバルスタイル調整

**このタスクに依存するタスク:**
- Task 5.1: Biomeでコードチェック

## 📝 検証方法

### レスポンシブ確認
```bash
# 開発サーバー起動
npm run dev

# ブラウザのデベロッパーツールで確認
# - モバイル（375px）
# - タブレット（768px）
# - デスクトップ（1440px）
```

### アクセシビリティ確認
- Chrome DevTools の Lighthouse
- axe DevTools 拡張機能
- キーボードのみで操作できるか確認

### スクリーンリーダー確認
- macOS: VoiceOver
- Windows: NVDA または JAWS

## 🎨 デザイン要件
- 320px 以上のすべてのデバイスで表示可能
- タッチターゲットは最小44x44px
- テキストコントラスト比 4.5:1 以上

## ⚠️ 注意事項
- モバイルでのタッチ操作を考慮
- フォントサイズは最小16px（ズーム防止）
- ホバー状態はタッチデバイスで無効

## ⏱️ 推定時間
30分

## 🏷️ タグ
`responsive` `accessibility` `a11y` `ux` `並列可能`

## 🔄 並列実行
Task 4.2と並列実行可能
