**コントリビューターガイドライン**

### プロジェクトの概要: 
プロジェクトの目的や主要な機能を簡潔に説明します。

### 環境構築: 

### Workflow:
1. Issueを作成または既存のIssueを選択。
２. ブランチを作成(ブランチ名は以下参照)
3. 変更をコミット（コミットメッセージ規則）。
4. Pull Requestを作成。
5. コードレビューを受け、必要な変更を加え問題なければマージ。

### コードのスタイルガイド: 使用する言語やフレームワークのスタイルガイドやリンターの設定を説明します。

## プロジェクト体制
Github Projects, issues を活用したチケット製

### プルリクに関して



## ブランチ規則
ブランチ戦略：GitFlowベース

**mainブランチ**
- 本番環境用のブランチ

**developブランチ**
- 開発の最新状態を保持するブランチ。ステージングも兼ねる。
- 機能開発やバグ修正が完了したら、このブランチにマージする。
- 最終動作確認を行い、問題がなければmainブランチにマージする。

**featureブランチ**
- 新しい機能やバグ修正を行うためのブランチ。
- developブランチから派生させ、開発が完了したらdevelopブランチにマージする。
> ブランチ名:`feature/<機能名><#issue番号>`(例：　`feature/auth-login/#13`)

```mermaid
graph TD;

    main-本番環境-->develop-ステージング;
    develop-ステージング-->feature/auth/#n-機能;
    feature/auth/#n-機能-->feature/auth-login/#n
    feature/auth/#n-機能-->feature/auth-unitTest/#n
    develop-ステージング-->feature/api/#n-機能;

```

## ディレクトリ構造
```
.
├── prisma
│   ├── migrations
│   └── schema.prisma
└── src
    ├── app
    │   ├── _components
    │   │   ├── Button.tsx
    │   │   └── create-post.tsx
    │   ├── api
    │   │   ├── auth
    │   │   │   └── [...nextauth]
    │   │   │       └── route.ts
    │   │   └── trpc
    │   │       └── [trpc]
    │   │           └── route.ts
    │   ├── layout.tsx
    │   ├── page.tsx
    │   └── test
    │       └── file.test.tsx
    ├── env.mjs
    ├── server
    │   ├── api
    │   │   ├── root.ts
    │   │   ├── routers
    │   │   │   └── post.ts
    │   │   └── trpc.ts
    │   ├── auth.ts
    │   └── db.ts
    ├── styles
    │   └── globals.css
    └── trpc
        ├── react.tsx
        ├── server.ts
        └── shared.ts
```

