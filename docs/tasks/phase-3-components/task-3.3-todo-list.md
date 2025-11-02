# Task 3.3: TodoList コンポーネント作成

## 📋 タスク概要
TODOアイテムのリストを表示するコンポーネントを実装する

## 🎯 目的
- TODOアイテムの一覧表示
- 空の状態の処理
- リストのレンダリング最適化

## ✅ 完了条件
- [ ] src/components/TodoList.tsx が作成されている
- [ ] TodoItemを使用してリスト表示
- [ ] 空の状態の処理が実装されている
- [ ] キーが適切に設定されている
- [ ] Tailwind CSSでスタイリングされている

## 🔧 実装手順

### 1. src/components/TodoList.tsx を作成

```typescript
import type { Todo, FilterType } from '../types/todo';
import { TodoItem } from './TodoItem';
import { UI_CONFIG } from '../constants';

interface TodoListProps {
  todos: Todo[];
  filter: FilterType;
  onToggle: (id: string) => void;
  onDelete: (id: string) => void;
  onUpdate: (id: string, title: string) => void;
}

export function TodoList({ todos, filter, onToggle, onDelete, onUpdate }: TodoListProps) {
  // 空の状態
  if (todos.length === 0) {
    return (
      <div className="text-center py-12">
        <div className="text-gray-400 text-lg mb-2">
          <svg
            className="w-16 h-16 mx-auto mb-4"
            fill="none"
            stroke="currentColor"
            viewBox="0 0 24 24"
          >
            <path
              strokeLinecap="round"
              strokeLinejoin="round"
              strokeWidth={2}
              d="M9 5H7a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2V7a2 2 0 00-2-2h-2M9 5a2 2 0 002 2h2a2 2 0 002-2M9 5a2 2 0 012-2h2a2 2 0 012 2"
            />
          </svg>
        </div>
        <p className="text-gray-500">{UI_CONFIG.EMPTY_LIST_MESSAGE[filter]}</p>
      </div>
    );
  }

  return (
    <ul className="space-y-2">
      {todos.map((todo) => (
        <TodoItem
          key={todo.id}
          todo={todo}
          onToggle={onToggle}
          onDelete={onDelete}
          onUpdate={onUpdate}
        />
      ))}
    </ul>
  );
}
```

### 2. パフォーマンス最適化の確認
- React.memoの検討（必要に応じて）
- キーの適切な設定

### 3. 空の状態のバリエーション確認
- フィルターごとのメッセージ

## 📦 依存パッケージ
- react
- tailwindcss

## 🔗 依存関係
**依存するタスク:**
- Task 1.2: Tailwind CSS セットアップ
- Task 2.1: 型定義ファイル作成
- Task 2.4: 定数ファイル
- Task 3.2: TodoItem コンポーネント

**このタスクに依存するタスク:**
- Task 4.1: App.tsx での統合

## 📝 検証方法
```tsx
// テスト用
import { TodoList } from './components/TodoList';

const testTodos = [
  {
    id: '1',
    title: 'Task 1',
    completed: false,
    createdAt: Date.now(),
    updatedAt: Date.now(),
  },
  {
    id: '2',
    title: 'Task 2',
    completed: true,
    createdAt: Date.now(),
    updatedAt: Date.now(),
  },
];

function Test() {
  return (
    <TodoList
      todos={testTodos}
      filter="all"
      onToggle={(id) => console.log('Toggle', id)}
      onDelete={(id) => console.log('Delete', id)}
      onUpdate={(id, title) => console.log('Update', id, title)}
    />
  );
}
```

## 🎨 デザイン要件
- リストアイテム間の適切なスペース
- 空の状態の視覚的表現
- スクロール可能なリスト

## ⚠️ 注意事項
- keyにはインデックスではなくtodo.idを使用
- 大量のアイテムがある場合は仮想スクロールの検討（オプション）

## ⏱️ 推定時間
20分

## 🏷️ タグ
`component` `list` `ui` `並列可能`

## 🔄 並列実行
Task 3.1, 3.4, 3.5と並列実行可能（3.2完了後）
