# Task 3.4: Filter コンポーネント作成

## 📋 タスク概要
TODOリストのフィルタリングを行うコンポーネントを実装する

## 🎯 目的
- フィルター選択UI
- 選択状態の視覚的フィードバック
- 統計情報の表示

## ✅ 完了条件
- [ ] src/components/Filter.tsx が作成されている
- [ ] フィルターボタンが実装されている
- [ ] 選択中のフィルターがハイライト表示される
- [ ] タスク数の表示が実装されている
- [ ] Tailwind CSSでスタイリングされている

## 🔧 実装手順

### 1. src/components/Filter.tsx を作成

```typescript
import type { FilterType } from '../types/todo';
import { FILTER_OPTIONS } from '../constants';

interface FilterProps {
  currentFilter: FilterType;
  onFilterChange: (filter: FilterType) => void;
  stats: {
    total: number;
    active: number;
    completed: number;
  };
}

export function Filter({ currentFilter, onFilterChange, stats }: FilterProps) {
  const getCount = (filter: FilterType): number => {
    switch (filter) {
      case 'all':
        return stats.total;
      case 'active':
        return stats.active;
      case 'completed':
        return stats.completed;
    }
  };

  return (
    <div className="flex flex-col gap-4 mb-6">
      {/* フィルターボタン */}
      <div className="flex gap-2 flex-wrap">
        {FILTER_OPTIONS.map(({ value, label }) => {
          const isActive = currentFilter === value;
          const count = getCount(value);

          return (
            <button
              key={value}
              onClick={() => onFilterChange(value)}
              className={`px-4 py-2 rounded-lg font-medium transition-all ${
                isActive
                  ? 'bg-blue-500 text-white shadow-md'
                  : 'bg-gray-100 text-gray-700 hover:bg-gray-200'
              }`}
              aria-pressed={isActive}
              aria-label={`${label}のタスクを表示 (${count}件)`}
            >
              {label}
              <span
                className={`ml-2 text-sm ${
                  isActive ? 'text-blue-100' : 'text-gray-500'
                }`}
              >
                {count}
              </span>
            </button>
          );
        })}
      </div>

      {/* 統計情報 */}
      <div className="flex gap-4 text-sm text-gray-600">
        <span>
          合計: <strong className="text-gray-800">{stats.total}</strong>
        </span>
        <span>
          未完了: <strong className="text-blue-600">{stats.active}</strong>
        </span>
        <span>
          完了: <strong className="text-green-600">{stats.completed}</strong>
        </span>
      </div>
    </div>
  );
}
```

### 2. インタラクションの確認
- ボタンクリックでフィルター切り替え
- アクティブ状態のスタイル
- カウント表示

### 3. アクセシビリティの確認
- aria-pressed
- aria-label
- キーボードナビゲーション

## 📦 依存パッケージ
- react
- tailwindcss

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
import { Filter } from './components/Filter';

function Test() {
  const [filter, setFilter] = useState<FilterType>('all');

  return (
    <Filter
      currentFilter={filter}
      onFilterChange={setFilter}
      stats={{ total: 10, active: 5, completed: 5 }}
    />
  );
}
```

## 🎨 デザイン要件
- モダンなボタンデザイン
- アクティブ状態の明確な表示
- レスポンシブ対応（モバイルで折り返し）
- 統計情報の見やすい表示

## ⏱️ 推定時間
20分

## 🏷️ タグ
`component` `filter` `ui` `並列可能`

## 🔄 並列実行
Task 3.1, 3.2, 3.3, 3.5と並列実行可能
