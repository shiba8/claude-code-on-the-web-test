# Task 1.2: Tailwind CSS セットアップ

## 📋 タスク概要
Tailwind CSSをプロジェクトに統合し、スタイリング環境を構築する

## 🎯 目的
- ユーティリティファーストのCSSフレームワークを導入
- レスポンシブデザインを容易に実装できるようにする
- カスタムテーマ設定を可能にする

## ✅ 完了条件
- [ ] Tailwind CSSがインストールされている
- [ ] tailwind.config.jsが設定されている
- [ ] postcss.config.jsが設定されている
- [ ] グローバルCSSファイルにTailwindディレクティブが含まれている
- [ ] Tailwindクラスが正しく適用されることを確認

## 🔧 実装手順

### 1. Tailwind CSSのインストール
```bash
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p
```

### 2. tailwind.config.jsの設定
```javascript
/** @type {import('tailwindcss').Config} */
export default {
  content: [
    "./index.html",
    "./src/**/*.{js,ts,jsx,tsx}",
  ],
  theme: {
    extend: {},
  },
  plugins: [],
}
```

### 3. CSSファイルの設定
`src/index.css`または`src/App.css`に以下を追加：
```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

### 4. main.tsxでCSSをインポート
```typescript
import './index.css'
```

### 5. 動作確認
簡単なTailwindクラスを使って表示を確認

## 📦 必要なパッケージ
- tailwindcss (devDependencies)
- postcss (devDependencies)
- autoprefixer (devDependencies)

## 🔗 依存関係
**依存するタスク:**
- Task 1.1: Vite + React + TypeScript プロジェクト初期化

**このタスクに依存するタスク:**
- Phase 3: すべてのコンポーネント実装タスク
- Phase 4: スタイリング関連タスク

## 🎨 カスタマイズ例
```javascript
// tailwind.config.js
theme: {
  extend: {
    colors: {
      primary: '#3B82F6',
      secondary: '#8B5CF6',
    },
  },
}
```

## 📝 検証方法
```tsx
// App.tsxで簡単なテスト
<div className="bg-blue-500 text-white p-4 rounded">
  Tailwind is working!
</div>
```

## ⏱️ 推定時間
10分

## 🏷️ タグ
`setup` `tailwind` `css` `styling` `並列可能`

## 🔄 並列実行
Task 1.3 (Biome)と並列実行可能
