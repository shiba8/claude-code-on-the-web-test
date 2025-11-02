# Task 1.1: Vite + React + TypeScript プロジェクト初期化

## 📋 タスク概要
Viteを使用してReact + TypeScriptプロジェクトを初期化する

## 🎯 目的
- モダンなビルドツールViteでプロジェクトベースを作成
- TypeScriptによる型安全な開発環境を構築
- React 18の最新機能を利用可能にする

## ✅ 完了条件
- [ ] Viteプロジェクトが作成されている
- [ ] TypeScript設定が完了している
- [ ] React 18がインストールされている
- [ ] 開発サーバーが起動できる
- [ ] package.jsonに必要なスクリプトが含まれている

## 🔧 実装手順

### 1. Viteプロジェクトの作成
```bash
npm create vite@latest . -- --template react-ts
```

### 2. 依存関係のインストール
```bash
npm install
```

### 3. 開発サーバーの起動確認
```bash
npm run dev
```

### 4. tsconfig.jsonの確認
- strict モードが有効になっているか確認
- パスエイリアスの設定（必要に応じて）

### 5. vite.config.tsの確認
- プラグイン設定の確認
- ポート設定（必要に応じて）

## 📦 必要なパッケージ
- vite (devDependencies)
- @vitejs/plugin-react (devDependencies)
- react
- react-dom
- typescript (devDependencies)

## 🔗 依存関係
**依存するタスク:** なし（最初のタスク）

**このタスクに依存するタスク:**
- Task 1.2: Tailwind CSS セットアップ
- Task 1.3: Biome セットアップ
- すべてのPhase 2以降のタスク

## ⚠️ 注意事項
- Node.js 18以上が必要
- カレントディレクトリにファイルがある場合は上書き確認が出る
- 初期テンプレートファイルは後で削除する

## 📝 検証方法
```bash
# 開発サーバーが起動できることを確認
npm run dev

# ビルドが成功することを確認
npm run build
```

## ⏱️ 推定時間
5分

## 🏷️ タグ
`setup` `vite` `react` `typescript` `初期化`
