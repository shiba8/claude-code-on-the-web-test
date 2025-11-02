# Task 1.4: プロジェクト構造セットアップ

## 📋 タスク概要
プロジェクトのディレクトリ構造を作成し、開発に必要な環境ファイルを設定する

## 🎯 目的
- 整理されたディレクトリ構造を構築
- スケーラブルなフォルダ構成
- Gitとエディタの設定

## ✅ 完了条件
- [ ] 必要なディレクトリがすべて作成されている
- [ ] .gitignoreが適切に設定されている
- [ ] .env.exampleが作成されている（必要に応じて）
- [ ] 各ディレクトリに.gitkeepまたはREADMEが配置されている

## 🔧 実装手順

### 1. ディレクトリ構造の作成
```bash
mkdir -p src/{components,hooks,types,utils,assets}
```

### 2. 各ディレクトリにREADME.md作成
プロジェクト構造:
```
src/
├── components/     # Reactコンポーネント
├── hooks/          # カスタムReact Hooks
├── types/          # TypeScript型定義
├── utils/          # ユーティリティ関数
└── assets/         # 画像、フォントなど
```

### 3. .gitignoreの確認・更新
```gitignore
# Logs
logs
*.log
npm-debug.log*
yarn-debug.log*
yarn-error.log*
pnpm-debug.log*
lerna-debug.log*

node_modules
dist
dist-ssr
*.local

# Editor directories and files
.vscode/*
!.vscode/extensions.json
!.vscode/settings.json
.idea
.DS_Store
*.suo
*.ntvs*
*.njsproj
*.sln
*.sw?

# Environment variables
.env
.env.local
.env.*.local
```

### 4. .vscode/extensions.json作成（VS Code推奨拡張機能）
```json
{
  "recommendations": [
    "biomejs.biome",
    "bradlc.vscode-tailwindcss",
    "dbaeumer.vscode-eslint"
  ]
}
```

### 5. プロジェクトルートにドキュメントディレクトリ
```bash
mkdir -p docs/{tasks,architecture,api}
```

## 📁 最終的なディレクトリ構造
```
todo-app/
├── docs/
│   ├── tasks/          # タスク管理
│   ├── architecture/   # アーキテクチャドキュメント
│   └── api/           # API仕様（必要に応じて）
├── public/            # 静的ファイル
├── src/
│   ├── components/    # UIコンポーネント
│   ├── hooks/         # カスタムフック
│   ├── types/         # 型定義
│   ├── utils/         # ユーティリティ
│   ├── assets/        # アセット
│   ├── App.tsx
│   ├── main.tsx
│   └── index.css
├── .vscode/
│   ├── extensions.json
│   └── settings.json
├── .gitignore
├── biome.json
├── index.html
├── package.json
├── postcss.config.js
├── tailwind.config.js
├── tsconfig.json
├── tsconfig.node.json
└── vite.config.ts
```

## 🔗 依存関係
**依存するタスク:**
- Task 1.1: Vite プロジェクト初期化

**このタスクに依存するタスク:**
- すべてのPhase 2以降のファイル作成タスク

## 📝 検証方法
```bash
# ディレクトリ構造の確認
tree src -L 2

# または
find src -type d
```

## ⏱️ 推定時間
5分

## 🏷️ タグ
`setup` `structure` `organization` `並列可能`

## 🔄 並列実行
Task 1.2, 1.3と並列実行可能
