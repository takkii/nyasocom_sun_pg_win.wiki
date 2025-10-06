### にゃそこん参ぴーじーうぃん(v3.2)の仕様書

> ローカル環境版、環境構築は[こちら](https://github.com/takkii/nyasocom_sun_pg_win/tree/main/wiki)。

現在、定期メンテナンスをしています。更新は不定期で、多い日も少ない日も無い年月日もあります。

IPアドレス認証 & ID + パスワード認証 & 顔認識システムの3段階認証を確立しました。

#### 実装済

- [x] 登録IPアドレス認証動作検証結果: [コメントなし](https://youtu.be/id4uAcNVYAE?si=cO4-gXfu1JldsrL2
)、[コメント付与](https://youtu.be/4IRrwJTsdBM?si=EvUiVtvUikLsJZEY)。

- [x] 自動でIPアドレスを正規表現で比較します。[テストコード](https://gist.github.com/takkii/991a3ff7f4ec128e8039714f6ba28a60)確認後、取り込みました。

- [x] hyokaproject、顔認識システムとnyasocom_sun_pg_winの接合完了しました。

- [x] hyokaproject、起動していないときにスクレイピングをするとエラーを表示することを確認しました。

- [x] 顔認識の精度評価が済んでいてスクレイピングが可能であればよいので、CSVの挙動は関係ありません。

- [x] 顔認識システム検証後、起動時にpass.txt内(TRUE)にマッチするか比較するようにしました。初期値は、Falseです。

- [x] 顔認識システムで[説明文](https://github.com/takkii/hyokaproject/blob/main/wiki/README.md)を入れました。nyasocom_sun_pg_winに寄せて書きました。

- [x] リファクタリング、設定ファイルを分離しました。設定方法は、[こちら](https://github.com/takkii/nyasocom_sun_pg_win/blob/main/wiki/ENV.md)。

- [x] バージョン情報を.envで設定できるようにしました。現在、3.2です。[更新履歴 : 2025/10/06]

_一見さんお断り、完全招待制にするセキュリティとしての認証を確立しました。_

#### テスト仕様

- [x] テスト駆動開発、テストコードを書いて通らない機能を追加しません。

- [x] 現在、CIを止めています。停止: 2025/09/02

※ 自動テストでログを記録します。更新履歴から、いつ破損したか検証できるようにします。

#### 思い出

```markdown
フリーランスとして活動していた7年間程の最後を締めくくる作品。

現在、顔認識システムと併用することで動作します。(分離も出来ます)
```

_足跡 : 2025/03/10 | 更新履歴: 2025/10/06 🆙_