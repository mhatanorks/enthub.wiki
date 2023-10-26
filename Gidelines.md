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
```mermaid
graph TD;

    main-本番環境-->develop-ステージング;
    develop-ステージング-->feature/login-機能;
    feature/login-機能-->feature/login/unit-test
    feature/login-機能-->feature/login/auth
    develop-ステージング-->feature/api-機能;

```
- 機能ごとのブランチをつくり、その機能に関するものを集約させる
- `develop`ブランチにマージして動作確認。
- `develop`ブランチが問題なかったら`main`ブランチに上げて本稼働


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

