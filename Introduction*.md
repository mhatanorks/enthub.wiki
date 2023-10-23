# What's EntHub ?
自分が体験したエンタメ作品をGitHub風のサイトで好きなように管理できるアプリケーション
(Entame　+ Github)

## 開発背景・目的
- シンプルに自分がこういうの欲しかった
- 本当に今後利用するアプリの開発 => 待機長期化によるモチベ維持
- 実務を想定したSaaS風のアプリケーションをアジャイルスタイルで実装。 =>　限りなく実務に近い開発体制の構築・経験

## 開発体制
- コントリビューターとして、チームにコミット。
  - 自分の学習時間との両立・短時間・短期間の参加OK
  - 各々のチーム開発課題のトライの場として使って欲しい
- アジャイル開発。最低限の機能のみ実装し、随時機能追加
- Projects, issueを活用したチケット管理🎫

##  ブランチ設計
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