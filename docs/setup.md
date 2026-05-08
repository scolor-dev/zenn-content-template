# Setup

## Installl

依存関係をインストールします。

```bash
npm install
```

## Preview

ローカルプレビューを起動します。

```bash
npm run preview
```

## New Article

新しい記事を作成します。

```bash
npm run new:article
```

## New Book

新しい Book を作成します。

```bash
npm run new:book
```

## Markdown Lint

Markdown lint を実行します。

```bash
npm run lint:md
```

## package-lock.json

このテンプレートでは、
Template Repository 利用時の柔軟性のため、
`package-lock.json` を `.gitignore` に含めています。

Repository 作成後は、
`.gitignore` 内の `package-lock.json` を削除してください。

## Zenn GitHub Integration

Zenn Dashboard から GitHub Repository を連携してください。

```txt
Dashboard
  → GitHub連携
  → Repository選択
```