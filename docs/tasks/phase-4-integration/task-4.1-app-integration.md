# Task 4.1: App.tsx でのコンポーネント統合

## 📋 タスク概要
すべてのコンポーネントをApp.tsxに統合し、完全なアプリケーションを構築する

## 🎯 目的
- コンポーネントの統合
- 状態管理の接続
- アプリケーション全体の動作確認

## ✅ 完了条件
- [ ] src/App.tsx が更新されている
- [ ] すべてのコンポーネントが正しく統合されている
- [ ] useTodos hookが正しく使用されている
- [ ] アプリケーションが正常に動作する
- [ ] レイアウトが整っている

## 🔧 実装手順

### 1. src/App.tsx を更新

```typescript
import { useTodos } from './hooks/useTodos';
import { Header } from './components/Header';
import { TodoForm } from './components/TodoForm';
import { Filter } from './components/Filter';
import { TodoList } from './components/TodoList';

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
      <div className="container mx-auto px-4 py-8 max-w-3xl">
        {/* ヘッダー */}
        <Header completedCount={stats.completed} onClearCompleted={clearCompleted} />

        {/* TODOフォーム */}
        <TodoForm onAdd={addTodo} />

        {/* フィルター */}
        <Filter currentFilter={filter} onFilterChange={setFilter} stats={stats} />

        {/* TODOリスト */}
        <TodoList
          todos={todos}
          filter={filter}
          onToggle={toggleTodo}
          onDelete={deleteTodo}
          onUpdate={updateTodo}
        />

        {/* フッター */}
        <footer className="mt-12 text-center text-sm text-gray-500">
          <p>© 2024 Modern Todo App. Built with React + TypeScript + Tailwind CSS</p>
        </footer>
      </div>
    </div>
  );
}

export default App;
```

### 2. src/main.tsx の確認

```typescript
import React from 'react';
import ReactDOM from 'react-dom/client';
import App from './App';
import './index.css';

ReactDOM.createRoot(document.getElementById('root')!).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);
```

### 3. 動作確認
- TODOの追加
- TODOの完了/未完了切り替え
- TODOの編集
- TODOの削除
- フィルタリング
- 完了済み一括削除
- ページリロード後のデータ永続化

### 4. レスポンシブ確認
- デスクトップ表示
- タブレット表示
- モバイル表示

## 📦 依存パッケージ
- react
- react-dom

## 🔗 依存関係
**依存するタスク:**
- Task 2.3: useTodos カスタムフック
- Task 3.1: TodoForm コンポーネント
- Task 3.2: TodoItem コンポーネント
- Task 3.3: TodoList コンポーネント
- Task 3.4: Filter コンポーネント
- Task 3.5: Header コンポーネント

**このタスクに依存するタスク:**
- Task 4.2: グローバルスタイル調整
- Task 5.1: Biomeでコードチェック

## 📝 検証方法
```bash
# 開発サーバー起動
npm run dev

# ブラウザで確認
# - http://localhost:5173
# - すべての機能が動作するか確認
```

## ⚠️ 注意事項
- React.StrictModeで二重レンダリングが発生するが、これは開発モード特有の動作
- localStorageのデータ永続化を必ず確認

## ⏱️ 推定時間
25分

## 🏷️ タグ
`integration` `app` `main`
