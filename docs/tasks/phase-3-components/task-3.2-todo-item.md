# Task 3.2: TodoItem コンポーネント作成

## 📋 タスク概要
個別のTODOアイテムを表示・操作するコンポーネントを実装する

## 🎯 目的
- TODOアイテムの表示
- 完了/未完了の切り替え
- 編集機能
- 削除機能

## ✅ 完了条件
- [ ] src/components/TodoItem.tsx が作成されている
- [ ] チェックボックスで完了状態を切り替え可能
- [ ] ダブルクリックで編集モードに移行
- [ ] 編集機能が実装されている
- [ ] 削除ボタンが実装されている
- [ ] 完了状態に応じたスタイルが適用される
- [ ] Tailwind CSSでスタイリングされている

## 🔧 実装手順

### 1. src/components/TodoItem.tsx を作成

```typescript
import { useState, useRef, useEffect, type KeyboardEvent } from 'react';
import type { Todo } from '../types/todo';
import { KEYBOARD_SHORTCUTS } from '../constants';

interface TodoItemProps {
  todo: Todo;
  onToggle: (id: string) => void;
  onDelete: (id: string) => void;
  onUpdate: (id: string, title: string) => void;
}

export function TodoItem({ todo, onToggle, onDelete, onUpdate }: TodoItemProps) {
  const [isEditing, setIsEditing] = useState(false);
  const [editTitle, setEditTitle] = useState(todo.title);
  const inputRef = useRef<HTMLInputElement>(null);

  // 編集モードに入ったらフォーカス
  useEffect(() => {
    if (isEditing && inputRef.current) {
      inputRef.current.focus();
      inputRef.current.select();
    }
  }, [isEditing]);

  const handleDoubleClick = () => {
    setIsEditing(true);
    setEditTitle(todo.title);
  };

  const handleSubmit = () => {
    const trimmed = editTitle.trim();
    if (trimmed && trimmed !== todo.title) {
      onUpdate(todo.id, trimmed);
    }
    setIsEditing(false);
  };

  const handleCancel = () => {
    setEditTitle(todo.title);
    setIsEditing(false);
  };

  const handleKeyDown = (e: KeyboardEvent<HTMLInputElement>) => {
    if (e.key === KEYBOARD_SHORTCUTS.SUBMIT) {
      handleSubmit();
    } else if (e.key === KEYBOARD_SHORTCUTS.CANCEL) {
      handleCancel();
    }
  };

  if (isEditing) {
    return (
      <li className="flex items-center gap-3 p-4 bg-white border border-gray-200 rounded-lg">
        <input
          ref={inputRef}
          type="text"
          value={editTitle}
          onChange={(e) => setEditTitle(e.target.value)}
          onBlur={handleSubmit}
          onKeyDown={handleKeyDown}
          className="flex-1 px-3 py-2 border border-blue-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
        />
      </li>
    );
  }

  return (
    <li className="flex items-center gap-3 p-4 bg-white border border-gray-200 rounded-lg hover:border-gray-300 transition-colors group">
      <input
        type="checkbox"
        checked={todo.completed}
        onChange={() => onToggle(todo.id)}
        className="w-5 h-5 text-blue-500 rounded focus:ring-2 focus:ring-blue-500 cursor-pointer"
        aria-label={`${todo.title}を${todo.completed ? '未完了' : '完了'}にする`}
      />
      <span
        onDoubleClick={handleDoubleClick}
        className={`flex-1 cursor-pointer select-none ${
          todo.completed
            ? 'line-through text-gray-400'
            : 'text-gray-800'
        }`}
        title="ダブルクリックで編集"
      >
        {todo.title}
      </span>
      <button
        onClick={() => onDelete(todo.id)}
        className="px-3 py-1 text-sm text-red-500 hover:text-red-700 hover:bg-red-50 rounded transition-colors opacity-0 group-hover:opacity-100 focus:opacity-100"
        aria-label={`${todo.title}を削除`}
      >
        削除
      </button>
    </li>
  );
}
```

### 2. インタラクション確認
- チェックボックスの動作
- ダブルクリック編集
- エンター・エスケープキーの動作
- 削除ボタンのホバー表示

### 3. アクセシビリティ確認
- aria-label
- キーボード操作
- フォーカス管理

## 📦 依存パッケージ
- react
- tailwindcss

## 🔗 依存関係
**依存するタスク:**
- Task 1.2: Tailwind CSS セットアップ
- Task 2.1: 型定義ファイル作成
- Task 2.4: 定数ファイル

**このタスクに依存するタスク:**
- Task 3.3: TodoList コンポーネント
- Task 4.1: App.tsx での統合

## 📝 検証方法
```tsx
// テスト用
import { TodoItem } from './components/TodoItem';

const testTodo = {
  id: '1',
  title: 'Test Todo',
  completed: false,
  createdAt: Date.now(),
  updatedAt: Date.now(),
};

function Test() {
  return (
    <TodoItem
      todo={testTodo}
      onToggle={(id) => console.log('Toggle', id)}
      onDelete={(id) => console.log('Delete', id)}
      onUpdate={(id, title) => console.log('Update', id, title)}
    />
  );
}
```

## 🎨 デザイン要件
- クリーンでミニマル
- ホバー時のフィードバック
- 完了状態の視覚的な違い
- 削除ボタンは通常時非表示、ホバー時表示

## ⏱️ 推定時間
30分

## 🏷️ タグ
`component` `ui` `interactive` `並列可能`

## 🔄 並列実行
Task 3.1, 3.3, 3.4, 3.5と並列実行可能
