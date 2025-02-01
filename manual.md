### にゃそこん参ぴーじーうぃんの仕様書、開発版。

> 4バージョンリリース時、新規機能実装予定

```markdown
Ruby on Rails(API Mode) ⇔ vue.js(FrontEnd) ⇔ Python3 + OpenCV(顔認識システム)
```

※ にゃそこん龍(4バージョン)、プロジェクトの構成を変えます。

#### 企画中

- [ ] 顔認証の仮実装を予定しています。

※ サンプルはあります。今後、機能の接合と動作チェックをします。

#### 実装済

- [x] 登録IPアドレス認証動作検証結果: [コメントなし](https://youtu.be/id4uAcNVYAE?si=cO4-gXfu1JldsrL2
)、[コメント付与](https://youtu.be/4IRrwJTsdBM?si=EvUiVtvUikLsJZEY)。

※ 登録中IPアドレス認証とID＆パスワード認証の2段階、IPアドレス認証のためnpm installを自動実行にしました。

- [x] 条件分岐falseの変移先、簡易サーバ: [overdrive](https://github.com/takkii/overdrive)、使用予定です。

※ 公開ページにバリデーションはかかっていません。トップページは見られます。

#### テスト仕様

- [x] テスト駆動開発、テストコードを書いて通らない機能を追加しません。

※ 自動テストでログを記録します。更新履歴から、いつ破損したか検証できるようにします。

> 更新履歴: 2025/01/31
