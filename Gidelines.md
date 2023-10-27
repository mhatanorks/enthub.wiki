**コントリビューターガイドライン**

>1. 環境構築はReadmeへ<br>
>2. 各種権限付与するのでオーナーにGitHubアカウントを伝える。

*詰める
## ワークフロー
1. Issueを作成または既存のIssueを選択。
2. ブランチを作成([ブランチ名](#ブランチ規則)は以下参照)
3. 変更をコミット（コミットメッセージ規則）。
4. Pull Requestを作成。
5. コードレビューを受け、必要な変更を加え問題なければマージ。LGTM👍

## コードのスタイルガイド:
使用する言語やフレームワークのスタイルガイドやリンターの設定を説明します。
[T3 Stack](https://create.t3.gg/ja/introduction)を採用。

**Nextjs 13**

App Router形式。
- [App Router公式ドキュメント](https://nextjs.org/docs/app)
- [Page Router移行ガイド(変更点)](https://nextjs.org/docs/app/building-your-application/upgrading/app-router-migration)
- [App Routerチュートリアル](https://nextjs.org/learn)

**tRPC**

Typescriptを使ってサーバー側（今回はサーバーレス）で構築したAPIの型情報をクライアントと共有でき、型安全に開発を進められる。
- [tRPC公式ドキュメント](https://trpc.io/docs)

**Tailwind CSS**

クラスの命名が億劫、色・間隔の統一、ファイル管理の手間を減らす為。



## ブランチ規則
ブランチ戦略：GitFlowベース

**`main`ブランチ**
- 本番環境用のブランチ

**`develop`ブランチ**
- 開発の最新状態を保持するブランチ。ステージングも兼ねる。
- 機能開発やバグ修正が完了したら、このブランチにマージする。
- 最終動作確認を行い、問題がなければmainブランチにマージする。

**`feature`ブランチ**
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

