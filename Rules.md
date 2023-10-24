## プロジェクト体制
Github Projects, issues を活用したチケット製

### プルリクに関して


## ブランチ設計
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

