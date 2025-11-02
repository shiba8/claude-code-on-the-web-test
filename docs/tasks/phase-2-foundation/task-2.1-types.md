# Task 2.1: 型定義ファイル作成

## 📋 タスク概要
TODOアプリで使用する型定義を作成する

## 🎯 目的
- TypeScriptの型安全性を活用
- データモデルの明確化
- コンポーネント間のインターフェース定義

## ✅ 完了条件
- [ ] src/types/todo.ts が作成されている
- [ ] Todo型が定義されている
- [ ] Filter型が定義されている
- [ ] 必要な型がexportされている

## 🔧 実装手順

### 1. src/types/todo.ts を作成

```typescript
/**
 * TODOアイテムの型定義
 */
export interface Todo {
  /** 一意のID (UUIDまたはタイムスタンプ) */
  id: string;
  /** TODOのタイトル・内容 */
  title: string;
  /** 完了状態 */
  completed: boolean;
  /** 作成日時 */
  createdAt: number;
  /** 更新日時 */
  updatedAt: number;
}

/**
 * フィルタータイプ
 */
export type FilterType = 'all' | 'active' | 'completed';

/**
 * TODO作成時の入力データ型
 */
export type TodoInput = Pick<Todo, 'title'>;

/**
 * TODO更新時のデータ型（部分更新）
 */
export type TodoUpdate = Partial<Pick<Todo, 'title' | 'completed'>>;

/**
 * ローカルストレージに保存するデータの型
 */
export interface TodoStorage {
  todos: Todo[];
  version: string;
}
```

### 2. 型のエクスポート確認
すべての型が正しくエクスポートされているか確認

### 3. JSDocコメントの追加
各型に適切な説明を追加

## 📦 依存パッケージ
なし（TypeScript標準機能のみ）

## 🔗 依存関係
**依存するタスク:**
- Task 1.1: Vite プロジェクト初期化
- Task 1.4: プロジェクト構造セットアップ

**このタスクに依存するタスク:**
- Task 2.2: localStorage ユーティリティ
- Task 2.3: useTodos カスタムフック
- すべてのコンポーネント実装タスク

## 📝 検証方法
```bash
# 型チェック
npx tsc --noEmit

# または
npm run check
```

## ⏱️ 推定時間
10分

## 🏷️ タグ
`foundation` `typescript` `types` `並列可能`

## 🔄 並列実行
Task 2.4 (定数ファイル)と並列実行可能
