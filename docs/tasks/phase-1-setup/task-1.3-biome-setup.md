# Task 1.3: Biome セットアップ

## 📋 タスク概要
Biomeをプロジェクトに導入し、リンティングとフォーマット環境を構築する

## 🎯 目的
- 高速なコード品質チェック環境を構築
- 自動フォーマットによるコードスタイル統一
- ESLint + Prettierより高速で簡単な設定

## ✅ 完了条件
- [ ] Biomeがインストールされている
- [ ] biome.jsonが設定されている
- [ ] package.jsonにスクリプトが追加されている
- [ ] フォーマットとリントが正常に動作する
- [ ] VS Code拡張機能の推奨設定（.vscode/extensions.json）

## 🔧 実装手順

### 1. Biomeのインストール
```bash
npm install --save-dev --save-exact @biomejs/biome
```

### 2. Biome初期化
```bash
npx @biomejs/biome init
```

### 3. biome.jsonの設定
```json
{
  "$schema": "https://biomejs.dev/schemas/1.9.4/schema.json",
  "organizeImports": {
    "enabled": true
  },
  "linter": {
    "enabled": true,
    "rules": {
      "recommended": true,
      "style": {
        "useConst": "error",
        "useTemplate": "warn"
      },
      "suspicious": {
        "noExplicitAny": "warn"
      }
    }
  },
  "formatter": {
    "enabled": true,
    "formatWithErrors": false,
    "indentStyle": "space",
    "indentWidth": 2,
    "lineWidth": 100
  },
  "javascript": {
    "formatter": {
      "quoteStyle": "single",
      "trailingCommas": "es5"
    }
  }
}
```

### 4. package.jsonにスクリプト追加
```json
{
  "scripts": {
    "lint": "biome lint ./src",
    "format": "biome format --write ./src",
    "check": "biome check --write ./src"
  }
}
```

### 5. VS Code設定
`.vscode/extensions.json`:
```json
{
  "recommendations": ["biomejs.biome"]
}
```

`.vscode/settings.json`:
```json
{
  "[javascript]": {
    "editor.defaultFormatter": "biomejs.biome"
  },
  "[typescript]": {
    "editor.defaultFormatter": "biomejs.biome"
  },
  "[javascriptreact]": {
    "editor.defaultFormatter": "biomejs.biome"
  },
  "[typescriptreact]": {
    "editor.defaultFormatter": "biomejs.biome"
  },
  "editor.formatOnSave": true,
  "editor.codeActionsOnSave": {
    "quickfix.biome": "explicit",
    "source.organizeImports.biome": "explicit"
  }
}
```

## 📦 必要なパッケージ
- @biomejs/biome (devDependencies)

## 🔗 依存関係
**依存するタスク:**
- Task 1.1: Vite + React + TypeScript プロジェクト初期化

**このタスクに依存するタスク:**
- Task 5.1: Biome でコードチェック

## 📝 検証方法
```bash
# リンティング実行
npm run lint

# フォーマット実行
npm run format

# 両方実行
npm run check
```

## ⚠️ 注意事項
- 既存のESLintやPrettier設定があれば削除する
- .eslintrc, .prettierrcファイルは不要

## ⏱️ 推定時間
10分

## 🏷️ タグ
`setup` `biome` `linter` `formatter` `並列可能`

## 🔄 並列実行
Task 1.2 (Tailwind)と並列実行可能
