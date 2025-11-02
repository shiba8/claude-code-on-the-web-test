# Task 5.2: README.md 作成

## 📋 タスク概要
プロジェクトのREADME.mdを作成し、プロジェクト情報を文書化する

## 🎯 目的
- プロジェクト概要の説明
- セットアップ手順の提供
- 使用方法の説明
- 技術スタックの明示

## ✅ 完了条件
- [ ] README.md が作成されている
- [ ] プロジェクト概要が記載されている
- [ ] インストール手順が明確
- [ ] 使用方法が説明されている
- [ ] スクリーンショット（オプション）
- [ ] ライセンス情報

## 🔧 実装手順

### 1. プロジェクトルートに README.md を作成

```markdown
# Modern Todo App

<div align="center">

![Todo App](https://img.shields.io/badge/React-18-blue)
![TypeScript](https://img.shields.io/badge/TypeScript-5-blue)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-3-blue)
![Biome](https://img.shields.io/badge/Biome-Latest-green)

シンプルで使いやすい、モダンなタスク管理アプリケーション

[デモ](#) | [機能](#features) | [セットアップ](#getting-started)

</div>

## ✨ Features

- ✅ タスクの追加・編集・削除
- ✅ タスクの完了/未完了の切り替え
- ✅ フィルタリング（全て/未完了/完了）
- ✅ ローカルストレージでデータ永続化
- ✅ レスポンシブデザイン
- ✅ アクセシビリティ対応
- ✅ モダンで直感的なUI

## 🚀 Tech Stack

- **Frontend Framework**: React 18
- **Language**: TypeScript
- **Build Tool**: Vite
- **Styling**: Tailwind CSS
- **Linter/Formatter**: Biome
- **State Management**: React Hooks
- **Storage**: LocalStorage API

## 📦 Getting Started

### Prerequisites

- Node.js 18.0.0 以上
- npm または yarn

### Installation

1. リポジトリをクローン

\`\`\`bash
git clone https://github.com/yourusername/todo-app.git
cd todo-app
\`\`\`

2. 依存関係をインストール

\`\`\`bash
npm install
\`\`\`

3. 開発サーバーを起動

\`\`\`bash
npm run dev
\`\`\`

4. ブラウザで開く

\`\`\`
http://localhost:5173
\`\`\`

## 🛠️ Available Scripts

| コマンド | 説明 |
|---------|------|
| \`npm run dev\` | 開発サーバーを起動 |
| \`npm run build\` | 本番用ビルド |
| \`npm run preview\` | ビルドしたアプリをプレビュー |
| \`npm run lint\` | Biomeでリンティング |
| \`npm run format\` | Biomeでフォーマット |
| \`npm run check\` | リント+フォーマットを実行 |

## 📂 Project Structure

\`\`\`
todo-app/
├── src/
│   ├── components/        # Reactコンポーネント
│   │   ├── Header.tsx
│   │   ├── TodoForm.tsx
│   │   ├── TodoItem.tsx
│   │   ├── TodoList.tsx
│   │   └── Filter.tsx
│   ├── hooks/            # カスタムフック
│   │   └── useTodos.ts
│   ├── types/            # TypeScript型定義
│   │   └── todo.ts
│   ├── utils/            # ユーティリティ関数
│   │   └── localStorage.ts
│   ├── constants/        # 定数
│   │   └── index.ts
│   ├── App.tsx           # メインアプリ
│   ├── main.tsx          # エントリーポイント
│   └── index.css         # グローバルスタイル
├── docs/                 # ドキュメント
├── public/               # 静的ファイル
├── index.html
├── package.json
├── tsconfig.json
├── vite.config.ts
├── tailwind.config.js
└── biome.json
\`\`\`

## 🎯 Usage

### タスクの追加
1. 入力フィールドにタスクを入力
2. Enterキーまたは「追加」ボタンをクリック

### タスクの完了/未完了
- チェックボックスをクリックして切り替え

### タスクの編集
- タスクをダブルクリックして編集モード
- 編集後、Enterで保存、Escでキャンセル

### タスクの削除
- タスクにホバーして「削除」ボタンをクリック

### フィルタリング
- 「すべて」「未完了」「完了」ボタンで表示を切り替え

## 🌐 Browser Support

- Chrome (最新)
- Firefox (最新)
- Safari (最新)
- Edge (最新)

## 🤝 Contributing

コントリビューションは大歓迎です！

1. このリポジトリをフォーク
2. フィーチャーブランチを作成 (\`git checkout -b feature/AmazingFeature\`)
3. 変更をコミット (\`git commit -m 'Add some AmazingFeature'\`)
4. ブランチにプッシュ (\`git push origin feature/AmazingFeature\`)
5. プルリクエストを作成

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👨‍💻 Author

Your Name - [@yourtwitter](https://twitter.com/yourtwitter)

Project Link: [https://github.com/yourusername/todo-app](https://github.com/yourusername/todo-app)

## 🙏 Acknowledgments

- [React](https://react.dev/)
- [Vite](https://vitejs.dev/)
- [Tailwind CSS](https://tailwindcss.com/)
- [Biome](https://biomejs.dev/)
\`\`\`

### 2. LICENSE ファイルを作成（オプション）

MITライセンスの例:
\`\`\`
MIT License

Copyright (c) 2024 Your Name

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction...
\`\`\`

### 3. スクリーンショットの追加（オプション）

\`docs/screenshots/\` ディレクトリにスクリーンショットを配置:
\`\`\`markdown
## 📸 Screenshots

![Desktop View](docs/screenshots/desktop.png)
![Mobile View](docs/screenshots/mobile.png)
\`\`\`

## 📦 依存パッケージ
なし

## 🔗 依存関係
**依存するタスク:**
- すべての実装タスク

**このタスクに依存するタスク:**
- なし（最終タスク）

## 📝 検証方法
- README.mdをGitHubでプレビュー
- すべてのリンクが動作するか確認
- マークダウンの表示が正しいか確認

## ⚠️ 注意事項
- デモURLは実際のデプロイ後に更新
- GitHubユーザー名を実際のものに置き換え
- スクリーンショットは実際のアプリの画像を使用

## ⏱️ 推定時間
25分

## 🏷️ タグ
`documentation` `readme` `markdown` `並列可能`

## 🔄 並列実行
Task 5.3と並列実行可能
