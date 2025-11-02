# Task 3.1: TodoForm コンポーネント作成

## 📋 タスク概要
新しいTODOを追加するためのフォームコンポーネントを実装する

## 🎯 目的
- ユーザー入力を受け付けるフォームUI
- バリデーション機能
- アクセシビリティ対応

## ✅ 完了条件
- [ ] src/components/TodoForm.tsx が作成されている
- [ ] 入力フィールドが実装されている
- [ ] バリデーションが実装されている
- [ ] エンターキーでの送信が可能
- [ ] 送信後に入力フィールドがクリアされる
- [ ] Tailwind CSSでスタイリングされている

## 🔧 実装手順

### 1. src/components/TodoForm.tsx を作成

```typescript
import { useState, type FormEvent } from 'react';
import type { TodoInput } from '../types/todo';
import { UI_CONFIG, VALIDATION, KEYBOARD_SHORTCUTS } from '../constants';

interface TodoFormProps {
  onAdd: (input: TodoInput) => void;
}

export function TodoForm({ onAdd }: TodoFormProps) {
  const [title, setTitle] = useState('');
  const [error, setError] = useState('');

  const handleSubmit = (e: FormEvent<HTMLFormElement>) => {
    e.preventDefault();

    const trimmedTitle = title.trim();

    // バリデーション
    if (trimmedTitle.length < VALIDATION.MIN_TITLE_LENGTH) {
      setError('タスクを入力してください');
      return;
    }

    if (trimmedTitle.length > VALIDATION.MAX_TITLE_LENGTH) {
      setError(`タスクは${VALIDATION.MAX_TITLE_LENGTH}文字以内で入力してください`);
      return;
    }

    // 追加処理
    onAdd({ title: trimmedTitle });
    setTitle('');
    setError('');
  };

  const handleChange = (value: string) => {
    setTitle(value);
    if (error) setError('');
  };

  return (
    <form onSubmit={handleSubmit} className="mb-6">
      <div className="flex flex-col gap-2">
        <div className="flex gap-2">
          <input
            type="text"
            value={title}
            onChange={(e) => handleChange(e.target.value)}
            placeholder={UI_CONFIG.INPUT_PLACEHOLDER}
            className="flex-1 px-4 py-3 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent"
            aria-label="新しいタスク"
            aria-invalid={!!error}
            aria-describedby={error ? 'todo-error' : undefined}
            maxLength={VALIDATION.MAX_TITLE_LENGTH}
          />
          <button
            type="submit"
            className="px-6 py-3 bg-blue-500 text-white rounded-lg hover:bg-blue-600 focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2 transition-colors disabled:opacity-50 disabled:cursor-not-allowed"
            disabled={!title.trim()}
          >
            追加
          </button>
        </div>
        {error && (
          <p id="todo-error" className="text-sm text-red-500" role="alert">
            {error}
          </p>
        )}
        <p className="text-xs text-gray-500">
          {title.length} / {VALIDATION.MAX_TITLE_LENGTH} 文字
        </p>
      </div>
    </form>
  );
}
```

### 2. スタイリングの確認
- レスポンシブデザイン
- ホバー・フォーカス状態
- エラー表示

### 3. アクセシビリティの確認
- aria-label
- aria-invalid
- role="alert"

## 📦 依存パッケージ
- react
- tailwindcss (スタイリング)

## 🔗 依存関係
**依存するタスク:**
- Task 1.2: Tailwind CSS セットアップ
- Task 2.1: 型定義ファイル作成
- Task 2.4: 定数ファイル

**このタスクに依存するタスク:**
- Task 4.1: App.tsx での統合

## 📝 検証方法
```tsx
// テスト用
import { TodoForm } from './components/TodoForm';

function Test() {
  const handleAdd = (input) => {
    console.log('Added:', input);
  };

  return <TodoForm onAdd={handleAdd} />;
}
```

## 🎨 デザイン要件
- モダンでクリーンなUI
- モバイルフレンドリー
- 視覚的フィードバック（ボタンホバー等）

## ⏱️ 推定時間
25分

## 🏷️ タグ
`component` `form` `ui` `並列可能`

## 🔄 並列実行
Task 3.2, 3.3, 3.4, 3.5と並列実行可能
