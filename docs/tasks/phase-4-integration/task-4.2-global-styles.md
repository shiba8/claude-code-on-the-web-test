# Task 4.2: グローバルスタイル調整

## 📋 タスク概要
アプリケーション全体のグローバルスタイルとTailwind設定を調整する

## 🎯 目的
- 統一感のあるデザイン
- カスタムスタイルの追加
- レスポンシブデザインの最適化

## ✅ 完了条件
- [ ] src/index.css が更新されている
- [ ] tailwind.config.js がカスタマイズされている
- [ ] フォントが設定されている
- [ ] アニメーションが追加されている
- [ ] デザインが統一されている

## 🔧 実装手順

### 1. src/index.css を更新

```css
@tailwind base;
@tailwind components;
@tailwind utilities;

/* カスタムフォント */
@layer base {
  body {
    @apply font-sans antialiased;
  }

  * {
    @apply box-border;
  }
}

/* カスタムコンポーネント */
@layer components {
  /* カスタムスクロールバー */
  .custom-scrollbar::-webkit-scrollbar {
    width: 8px;
  }

  .custom-scrollbar::-webkit-scrollbar-track {
    @apply bg-gray-100 rounded-full;
  }

  .custom-scrollbar::-webkit-scrollbar-thumb {
    @apply bg-gray-300 rounded-full hover:bg-gray-400;
  }
}

/* カスタムアニメーション */
@layer utilities {
  .animate-fade-in {
    animation: fadeIn 0.3s ease-in;
  }

  .animate-slide-in {
    animation: slideIn 0.3s ease-out;
  }

  @keyframes fadeIn {
    from {
      opacity: 0;
    }
    to {
      opacity: 1;
    }
  }

  @keyframes slideIn {
    from {
      transform: translateY(-10px);
      opacity: 0;
    }
    to {
      transform: translateY(0);
      opacity: 1;
    }
  }
}
```

### 2. tailwind.config.js をカスタマイズ

```javascript
/** @type {import('tailwindcss').Config} */
export default {
  content: ['./index.html', './src/**/*.{js,ts,jsx,tsx}'],
  theme: {
    extend: {
      colors: {
        primary: {
          50: '#eff6ff',
          100: '#dbeafe',
          200: '#bfdbfe',
          300: '#93c5fd',
          400: '#60a5fa',
          500: '#3b82f6',
          600: '#2563eb',
          700: '#1d4ed8',
          800: '#1e40af',
          900: '#1e3a8a',
        },
      },
      fontFamily: {
        sans: [
          'Inter',
          'system-ui',
          '-apple-system',
          'BlinkMacSystemFont',
          'Segoe UI',
          'Roboto',
          'sans-serif',
        ],
      },
      boxShadow: {
        soft: '0 2px 15px rgba(0, 0, 0, 0.05)',
        'soft-lg': '0 10px 40px rgba(0, 0, 0, 0.1)',
      },
      animation: {
        'fade-in': 'fadeIn 0.3s ease-in',
        'slide-in': 'slideIn 0.3s ease-out',
      },
      keyframes: {
        fadeIn: {
          from: { opacity: '0' },
          to: { opacity: '1' },
        },
        slideIn: {
          from: { transform: 'translateY(-10px)', opacity: '0' },
          to: { transform: 'translateY(0)', opacity: '1' },
        },
      },
    },
  },
  plugins: [],
};
```

### 3. index.html の更新（フォント読み込み）

```html
<!doctype html>
<html lang="ja">
  <head>
    <meta charset="UTF-8" />
    <link rel="icon" type="image/svg+xml" href="/vite.svg" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Modern Todo App</title>
    <!-- Google Fonts - Inter -->
    <link rel="preconnect" href="https://fonts.googleapis.com" />
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
    <link
      href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap"
      rel="stylesheet"
    />
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.tsx"></script>
  </body>
</html>
```

### 4. アニメーションの適用例

コンポーネントでアニメーションを使用:
```tsx
<div className="animate-fade-in">
  <TodoList ... />
</div>
```

## 📦 依存パッケージ
- tailwindcss
- Google Fonts (CDN)

## 🔗 依存関係
**依存するタスク:**
- Task 1.2: Tailwind CSS セットアップ
- Task 4.1: App.tsx での統合

**このタスクに依存するタスク:**
- Task 4.3: レスポンシブ調整

## 📝 検証方法
```bash
# 開発サーバーで確認
npm run dev

# ブラウザで視覚的確認
# - フォントが適用されているか
# - アニメーションが動作するか
# - スクロールバーがカスタマイズされているか
```

## 🎨 デザイン要件
- 統一感のある配色
- スムーズなアニメーション
- 読みやすいフォント
- 美しいスクロールバー

## ⏱️ 推定時間
20分

## 🏷️ タグ
`styling` `tailwind` `css` `design` `並列可能`

## 🔄 並列実行
Task 4.3と並列実行可能
