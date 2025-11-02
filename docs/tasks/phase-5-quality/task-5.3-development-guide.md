# Task 5.3: 開発ガイド作成

## 📋 タスク概要
開発者向けのドキュメントを作成する

## 🎯 目的
- 開発プロセスの文書化
- アーキテクチャの説明
- 新しい開発者のオンボーディング支援

## ✅ 完了条件
- [ ] docs/DEVELOPMENT.md が作成されている
- [ ] アーキテクチャ図が含まれている
- [ ] コーディング規約が記載されている
- [ ] トラブルシューティングガイド
- [ ] デプロイ手順（オプション）

## 🔧 実装手順

### 1. docs/DEVELOPMENT.md を作成

```markdown
# Development Guide

## 🏗️ Architecture

### プロジェクト構造

\`\`\`
src/
├── components/     # プレゼンテーション層
├── hooks/          # ビジネスロジック層
├── types/          # 型定義
├── utils/          # 共通ユーティリティ
└── constants/      # アプリケーション定数
\`\`\`

### データフロー

\`\`\`
User Input
    ↓
Component (TodoForm)
    ↓
Custom Hook (useTodos)
    ↓
State Update
    ↓
LocalStorage Sync
    ↓
Component Re-render
\`\`\`

### 状態管理

- **ライブラリ**: React Hooks (useState, useEffect)
- **永続化**: LocalStorage
- **パターン**: Custom Hook パターン

## 💻 Development Workflow

### 1. 新機能の追加

\`\`\`bash
# 1. 新しいブランチを作成
git checkout -b feature/new-feature

# 2. 実装
# - コンポーネント作成
# - 型定義追加
# - テスト実装

# 3. コードチェック
npm run check
npx tsc --noEmit

# 4. コミット
git add .
git commit -m "feat: add new feature"

# 5. プッシュとPR作成
git push origin feature/new-feature
\`\`\`

### 2. バグ修正

\`\`\`bash
# 1. バグ修正ブランチ作成
git checkout -b fix/bug-description

# 2. 修正実装

# 3. 動作確認
npm run dev

# 4. コミット
git commit -m "fix: resolve bug description"
\`\`\`

## 📝 Coding Standards

### TypeScript

\`\`\`typescript
// ✅ Good
interface TodoProps {
  todo: Todo;
  onToggle: (id: string) => void;
}

export function TodoItem({ todo, onToggle }: TodoProps) {
  // ...
}

// ❌ Bad
export function TodoItem(props: any) {
  // ...
}
\`\`\`

### コンポーネント命名

- **ファイル名**: PascalCase (e.g., \`TodoItem.tsx\`)
- **関数名**: PascalCase (e.g., \`function TodoItem()\`)
- **Props型**: ComponentNameProps (e.g., \`TodoItemProps\`)

### Hooks命名

- **ファイル名**: camelCase (e.g., \`useTodos.ts\`)
- **関数名**: use + 名前 (e.g., \`function useTodos()\`)

### スタイリング規約

\`\`\`typescript
// Tailwind クラスの順序
// 1. レイアウト (flex, grid)
// 2. サイズ (w-, h-)
// 3. スペーシング (p-, m-)
// 4. 色 (bg-, text-)
// 5. その他

className="flex items-center gap-2 w-full px-4 py-2 bg-blue-500 text-white rounded-lg"
\`\`\`

## 🐛 Troubleshooting

### よくある問題

#### 1. ビルドエラー: "Module not found"

\`\`\`bash
# node_modulesを再インストール
rm -rf node_modules package-lock.json
npm install
\`\`\`

#### 2. TypeScriptエラー: 型の不一致

\`\`\`typescript
// 型定義を確認
import type { Todo } from '../types/todo';

// 型アサーションではなく、適切な型定義を使用
\`\`\`

#### 3. Tailwind クラスが適用されない

\`\`\`bash
# tailwind.config.jsのcontentパスを確認
content: ['./index.html', './src/**/*.{js,ts,jsx,tsx}']

# 開発サーバーを再起動
npm run dev
\`\`\`

#### 4. LocalStorageが動作しない

\`\`\`typescript
// ブラウザのlocalStorageをクリア
localStorage.clear();

// プライベートモードではないか確認
\`\`\`

## 🧪 Testing (Future)

### ユニットテスト

\`\`\`bash
# Vitestのセットアップ（将来的に追加）
npm install -D vitest @testing-library/react @testing-library/jest-dom
\`\`\`

### E2Eテスト

\`\`\`bash
# Playwrightのセットアップ（将来的に追加）
npm install -D @playwright/test
\`\`\`

## 📦 Build & Deploy

### 本番ビルド

\`\`\`bash
# ビルド
npm run build

# プレビュー
npm run preview
\`\`\`

### デプロイ

#### Vercel
\`\`\`bash
npm install -g vercel
vercel
\`\`\`

#### Netlify
\`\`\`bash
npm install -g netlify-cli
netlify deploy
\`\`\`

#### GitHub Pages
\`\`\`bash
# vite.config.tsにbase設定追加
export default {
  base: '/todo-app/',
}

npm run build
# distフォルダをgh-pagesブランチにデプロイ
\`\`\`

## 🔧 Environment Variables

現在は環境変数不要。将来的にAPI連携する場合:

\`\`\`env
VITE_API_URL=https://api.example.com
VITE_API_KEY=your-api-key
\`\`\`

\`\`\`typescript
// 使用方法
const apiUrl = import.meta.env.VITE_API_URL;
\`\`\`

## 📚 References

- [React Documentation](https://react.dev/)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [Vite Guide](https://vitejs.dev/guide/)
- [Tailwind CSS Docs](https://tailwindcss.com/docs)
- [Biome Documentation](https://biomejs.dev/)

## 🤝 Contributing

### コミットメッセージ規約

\`\`\`
feat: 新機能
fix: バグ修正
docs: ドキュメント変更
style: コードスタイル変更（機能変更なし）
refactor: リファクタリング
test: テスト追加・修正
chore: ビルド・補助ツール変更
\`\`\`

### プルリクエスト

1. 明確なタイトルと説明
2. スクリーンショット（UI変更の場合）
3. テスト実施済み
4. Biomeチェック通過
\`\`\`

### 2. docs/ARCHITECTURE.md を作成（オプション）

より詳細なアーキテクチャドキュメント

## 📦 依存パッケージ
なし

## 🔗 依存関係
**依存するタスク:**
- すべての実装タスク

**このタスクに依存するタスク:**
- なし

## 📝 検証方法
- ドキュメントを読んで理解できるか
- 手順が正確か確認
- リンクが動作するか確認

## ⏱️ 推定時間
30分

## 🏷️ タグ
`documentation` `development` `guide` `並列可能`

## 🔄 並列実行
Task 5.2と並列実行可能
