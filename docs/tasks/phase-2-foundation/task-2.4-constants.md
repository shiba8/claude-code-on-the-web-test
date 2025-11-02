# Task 2.4: 定数ファイル作成

## 📋 タスク概要
アプリ全体で使用する定数を定義する

## 🎯 目的
- マジックナンバー・文字列の排除
- 設定値の一元管理
- 保守性の向上

## ✅ 完了条件
- [ ] src/constants/index.ts が作成されている
- [ ] 必要な定数がすべて定義されている
- [ ] 型安全性が保証されている
- [ ] JSDocコメントが追加されている

## 🔧 実装手順

### 1. src/constants/index.ts を作成

```typescript
import type { FilterType } from '../types/todo';

/**
 * フィルタータイプの定数
 */
export const FILTER_OPTIONS: { value: FilterType; label: string }[] = [
  { value: 'all', label: 'すべて' },
  { value: 'active', label: '未完了' },
  { value: 'completed', label: '完了' },
];

/**
 * アプリケーション設定
 */
export const APP_CONFIG = {
  /** アプリケーション名 */
  APP_NAME: 'Modern Todo App',
  /** アプリケーションバージョン */
  VERSION: '1.0.0',
  /** ローカルストレージキー */
  STORAGE_KEY: 'todo-app-data',
  /** 最大TODO数（オプション） */
  MAX_TODOS: 1000,
  /** TODO最大文字数 */
  MAX_TODO_LENGTH: 200,
} as const;

/**
 * UI関連の定数
 */
export const UI_CONFIG = {
  /** 入力フィールドのプレースホルダー */
  INPUT_PLACEHOLDER: '新しいタスクを入力...',
  /** 空のリスト表示メッセージ */
  EMPTY_LIST_MESSAGE: {
    all: 'タスクがありません。新しいタスクを追加してください。',
    active: '未完了のタスクはありません。',
    completed: '完了したタスクはありません。',
  },
  /** 削除確認メッセージ */
  DELETE_CONFIRM_MESSAGE: 'このタスクを削除しますか？',
  /** 完了済み削除確認 */
  CLEAR_COMPLETED_CONFIRM: '完了済みのタスクをすべて削除しますか？',
} as const;

/**
 * キーボードショートカット
 */
export const KEYBOARD_SHORTCUTS = {
  /** Enter: 送信 */
  SUBMIT: 'Enter',
  /** Escape: キャンセル */
  CANCEL: 'Escape',
  /** Delete: 削除 */
  DELETE: 'Delete',
} as const;

/**
 * アニメーション設定
 */
export const ANIMATION = {
  /** トランジション時間（ミリ秒） */
  TRANSITION_DURATION: 300,
  /** フェードイン時間 */
  FADE_IN_DURATION: 200,
} as const;

/**
 * バリデーションルール
 */
export const VALIDATION = {
  /** TODOタイトルの最小長 */
  MIN_TITLE_LENGTH: 1,
  /** TODOタイトルの最大長 */
  MAX_TITLE_LENGTH: APP_CONFIG.MAX_TODO_LENGTH,
} as const;
```

### 2. 型の確認
`as const` アサーションにより、定数が読み取り専用として扱われることを確認

### 3. 必要に応じて追加の定数を定義

## 📦 依存パッケージ
なし（TypeScript標準機能）

## 🔗 依存関係
**依存するタスク:**
- Task 2.1: 型定義ファイル作成

**このタスクに依存するタスク:**
- すべてのコンポーネント実装タスク

## 📝 検証方法
```typescript
// 型チェック例
import { APP_CONFIG } from './constants';

// OK
console.log(APP_CONFIG.APP_NAME);

// Error: 読み取り専用プロパティ
APP_CONFIG.APP_NAME = 'New Name';
```

```bash
# 型チェック実行
npx tsc --noEmit
```

## ⚠️ 注意事項
- `as const` を使用して型推論を厳密にする
- 環境変数が必要な場合は別途 `.env` ファイルを使用
- 定数は大文字のスネークケースで命名

## ⏱️ 推定時間
10分

## 🏷️ タグ
`foundation` `constants` `configuration` `並列可能`

## 🔄 並列実行
Task 2.1, 2.2と並列実行可能
