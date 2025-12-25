### にゃそこん参ぴーじーうぃん(v3.2)の進捗と報告

```markdown
過去に、Twitter/はてなブログ/facebook/Qiita/Zen.dev/レンタルサーバなどでSNS疲れを感じサービスの利用を止めました。

それで、個人的に作業日報を書きたいと思いローカル環境に特化したブログシステムを作り始めたのがきっかけです。
```

> ローカル環境版、環境構築は[こちら](https://github.com/takkii/nyasocom_sun_pg_win/tree/main/wiki)。

<s>※ 定期メンテナンスを実施しています。更新は不定期で、多い日も少ない日も無い年月日もあります。</s>

### ※ アーカイブ化を行います。これで、メンテナンスは終わりです。無期限の停止を行います。

> IPアドレス認証 & ID + パスワード認証 & 顔認識システムの3段階認証を確立しました。

#### 実装済み

- [x] 登録IPアドレス認証動作検証結果: [コメントなし](https://youtu.be/id4uAcNVYAE?si=cO4-gXfu1JldsrL2
)、[コメント付与](https://youtu.be/4IRrwJTsdBM?si=EvUiVtvUikLsJZEY)。

- [x] 自動でIPアドレスを正規表現で比較します。[テストコード](https://gist.github.com/takkii/991a3ff7f4ec128e8039714f6ba28a60)確認後、取り込みました。

- [x] hyokaproject、顔認識システムとnyasocom_sun_pg_winの接合完了しました。

- [x] hyokaproject、❎文字が含まれているかいないか正規表現の処理で挙動を変え条件分岐することを確認しました。

- [x] nyasocom_sun_pg_win、顔認識システムを起動時に走らせ精度評価を行います。

- [x] 顔認識システムで[説明文](https://github.com/takkii/hyokaproject/blob/main/wiki/README.md)を入れました。nyasocom_sun_pg_winに寄せて書きました。

- [x] .env、バージョン情報とスクレイピング先を設定できるようにしました。手動で[設定](https://github.com/takkii/nyasocom_sun_pg_win/blob/main/wiki/ENV.md)してください。

- [x] 機能修正

```markdown
rubyでスクレイピング処理をした後、PIDがpythonプロセスに残る挙動を確認したので、

短絡ライブラリの処理を追加しプロセスが残らないようにしました。
```

- [x] rubygems/grouse、[にゃそこん用ツール](https://gist.github.com/takkii/80d54c5a9f4181fac054e358ab2b7862)をまとめました。使い方を合わせれば、どこでも動くはずです。

- [x] 不要、該当するCSVファイルを削除しました。起動を妨げていた余計な文字を削除しました。

- [x] IPアドレス認証でミスマッチすることがあります。下記で対応してください。

```ruby
# app/controllers/application_controller.rb 19行目
# before_action :validate_ipaddress # ※1
```

※ 該当箇所をコメント化してください。ミスマッチ時、顔認識システムのみで起動することを推奨します。

- [x] 定期メンテナンス、TDDでMiniTest(単体、結合)/Rspec(CI用)を併用しテストをします。

- [x] TDDの結果、にゃそこん参ぴーじーうぃん側でグラウスのライブラリを呼び出すことにしました。

※ リファクタリングをしました。シンプルに呼び出せるように変更しました。

- [x] 単体テスト、[検証](https://github.com/takkii/nyasocom_sun_pg_win/blob/main/unit/mini_test_match.rb)をしました。これからもTDDをします。

- [x] after_actionにcsrf_token_headerをセットしました。

```ruby
# app/controllers/application_controller.rb 
after_action :set_csrf_token_header
```

- [x] package.json、[types-server](https://github.com/takkii/typeserver)を追加しました。

※ 依存ライブラリですがRESTful Serverを利用する機能は現状、実装していません。

#### テスト仕様

- [x] テスト駆動開発、テストコードを書いて通らない機能を追加しません。

- [x] 現在、CIを止めています。停止: 2025/09/02

※ 自動テストでログを記録します。更新履歴から、いつ破損したか検証できるようにします。

#### 思い出

```markdown
フリーランスとして活動していた7年間程の最後を締めくくる作品。

現在、3段階認証でブログシステムが起動します。

※ ローカル環境で最適化しました。新規機能追加は停止中です。
```

_更新履歴: 2025/12/25🔄_