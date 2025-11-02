# Task 2.2: localStorage ユーティリティ作成

## 📋 タスク概要
TODOデータをlocalStorageに保存・読み込みするユーティリティ関数を作成する

## 🎯 目的
- データの永続化機能を実装
- 型安全なストレージ操作
- エラーハンドリングの実装

## ✅ 完了条件
- [ ] src/utils/localStorage.ts が作成されている
- [ ] saveTodos関数が実装されている
- [ ] loadTodos関数が実装されている
- [ ] エラーハンドリングが適切に実装されている
- [ ] 型安全性が保証されている

## 🔧 実装手順

### 1. src/utils/localStorage.ts を作成

```typescript
import type { Todo, TodoStorage } from '../types/todo';

const STORAGE_KEY = 'todo-app-data';
const STORAGE_VERSION = '1.0.0';

/**
 * TODOリストをlocalStorageに保存
 * @param todos - 保存するTODOリスト
 */
export function saveTodos(todos: Todo[]): void {
  try {
    const data: TodoStorage = {
      todos,
      version: STORAGE_VERSION,
    };
    localStorage.setItem(STORAGE_KEY, JSON.stringify(data));
  } catch (error) {
    console.error('Failed to save todos to localStorage:', error);
    // クォータ超過などのエラーを適切に処理
  }
}

/**
 * localStorageからTODOリストを読み込み
 * @returns TODOリスト（エラー時は空配列）
 */
export function loadTodos(): Todo[] {
  try {
    const stored = localStorage.getItem(STORAGE_KEY);
    if (!stored) {
      return [];
    }

    const data: TodoStorage = JSON.parse(stored);

    // バージョンチェック（必要に応じてマイグレーション）
    if (data.version !== STORAGE_VERSION) {
      console.warn('Storage version mismatch. Migration may be needed.');
      // 必要に応じてマイグレーション処理を追加
    }

    return Array.isArray(data.todos) ? data.todos : [];
  } catch (error) {
    console.error('Failed to load todos from localStorage:', error);
    return [];
  }
}

/**
 * localStorageのTODOデータをクリア
 */
export function clearTodos(): void {
  try {
    localStorage.removeItem(STORAGE_KEY);
  } catch (error) {
    console.error('Failed to clear todos from localStorage:', error);
  }
}

/**
 * localStorageが利用可能かチェック
 * @returns localStorageが利用可能ならtrue
 */
export function isStorageAvailable(): boolean {
  try {
    const testKey = '__storage_test__';
    localStorage.setItem(testKey, 'test');
    localStorage.removeItem(testKey);
    return true;
  } catch {
    return false;
  }
}
```

### 2. エラーハンドリングの確認
- QuotaExceededError対応
- JSON parse エラー対応
- 不正なデータ形式への対応

### 3. 型チェックの実行
```bash
npx tsc --noEmit
```

## 📦 依存パッケージ
なし（Web API標準機能）

## 🔗 依存関係
**依存するタスク:**
- Task 2.1: 型定義ファイル作成

**このタスクに依存するタスク:**
- Task 2.3: useTodos カスタムフック

## 📝 検証方法
```typescript
// テストコード例
import { saveTodos, loadTodos, clearTodos } from './localStorage';

const testTodos = [
  {
    id: '1',
    title: 'Test',
    completed: false,
    createdAt: Date.now(),
    updatedAt: Date.now(),
  },
];

saveTodos(testTodos);
const loaded = loadTodos();
console.log(loaded); // testTodosと同じ内容
clearTodos();
```

## ⚠️ 注意事項
- localStorageは同期的な操作
- プライベートブラウジングモードでは利用できない場合がある
- クォータ制限（通常5-10MB）に注意

## ⏱️ 推定時間
15分

## 🏷️ タグ
`foundation` `utility` `localStorage` `persistence`

## 🔄 並列実行
Task 2.4 (定数ファイル)と並列実行可能
