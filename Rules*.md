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