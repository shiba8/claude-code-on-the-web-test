# Task 2.3: useTodos カスタムフック作成

## 📋 タスク概要
TODO操作を管理するカスタムReact Hookを作成する

## 🎯 目的
- TODO状態管理のロジックをカプセル化
- コンポーネントから状態管理ロジックを分離
- 再利用可能なHookパターンの実装

## ✅ 完了条件
- [ ] src/hooks/useTodos.ts が作成されている
- [ ] TODO CRUD操作がすべて実装されている
- [ ] localStorageとの同期が実装されている
- [ ] 型安全性が保証されている
- [ ] React Hooksのルールに準拠している

## 🔧 実装手順

### 1. src/hooks/useTodos.ts を作成

```typescript
import { useState, useEffect } from 'react';
import type { Todo, TodoInput, FilterType } from '../types/todo';
import { saveTodos, loadTodos } from '../utils/localStorage';

export function useTodos() {
  const [todos, setTodos] = useState<Todo[]>([]);
  const [filter, setFilter] = useState<FilterType>('all');

  // 初期化時にlocalStorageから読み込み
  useEffect(() => {
    const loaded = loadTodos();
    setTodos(loaded);
  }, []);

  // todosが変更されたらlocalStorageに保存
  useEffect(() => {
    if (todos.length > 0 || loadTodos().length > 0) {
      saveTodos(todos);
    }
  }, [todos]);

  /**
   * 新しいTODOを追加
   */
  const addTodo = (input: TodoInput) => {
    const newTodo: Todo = {
      id: crypto.randomUUID(),
      title: input.title.trim(),
      completed: false,
      createdAt: Date.now(),
      updatedAt: Date.now(),
    };
    setTodos((prev) => [newTodo, ...prev]);
  };

  /**
   * TODOを削除
   */
  const deleteTodo = (id: string) => {
    setTodos((prev) => prev.filter((todo) => todo.id !== id));
  };

  /**
   * TODOの完了状態をトグル
   */
  const toggleTodo = (id: string) => {
    setTodos((prev) =>
      prev.map((todo) =>
        todo.id === id
          ? { ...todo, completed: !todo.completed, updatedAt: Date.now() }
          : todo
      )
    );
  };

  /**
   * TODOを編集
   */
  const updateTodo = (id: string, title: string) => {
    setTodos((prev) =>
      prev.map((todo) =>
        todo.id === id ? { ...todo, title: title.trim(), updatedAt: Date.now() } : todo
      )
    );
  };

  /**
   * 完了済みTODOをすべて削除
   */
  const clearCompleted = () => {
    setTodos((prev) => prev.filter((todo) => !todo.completed));
  };

  /**
   * フィルター適用されたTODOリストを取得
   */
  const filteredTodos = todos.filter((todo) => {
    if (filter === 'active') return !todo.completed;
    if (filter === 'completed') return todo.completed;
    return true;
  });

  /**
   * 統計情報
   */
  const stats = {
    total: todos.length,
    active: todos.filter((t) => !t.completed).length,
    completed: todos.filter((t) => t.completed).length,
  };

  return {
    todos: filteredTodos,
    allTodos: todos,
    filter,
    stats,
    setFilter,
    addTodo,
    deleteTodo,
    toggleTodo,
    updateTodo,
    clearCompleted,
  };
}
```

### 2. Hook使用例
```typescript
function App() {
  const { todos, addTodo, toggleTodo } = useTodos();

  return (
    <div>
      {todos.map(todo => (
        <div key={todo.id} onClick={() => toggleTodo(todo.id)}>
          {todo.title}
        </div>
      ))}
    </div>
  );
}
```

## 📦 依存パッケージ
- react (useState, useEffect)

## 🔗 依存関係
**依存するタスク:**
- Task 2.1: 型定義ファイル作成
- Task 2.2: localStorage ユーティリティ

**このタスクに依存するタスク:**
- Task 4.1: App.tsx での統合

## 📝 検証方法
```bash
# 型チェック
npx tsc --noEmit

# Biomeチェック
npm run check
```

## ⚠️ 注意事項
- crypto.randomUUID()はHTTPS環境が必要（開発環境は問題なし）
- 古いブラウザではpolyfillが必要な場合がある
- React Hooksのルールに従う（条件分岐内で呼ばない等）

## ⏱️ 推定時間
20分

## 🏷️ タグ
`foundation` `hooks` `state-management` `react`
