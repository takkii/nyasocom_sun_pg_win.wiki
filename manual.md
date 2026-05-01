### にゃそこん参ぴーじーうぃん(v3.2)の進捗と報告

- [x] 現在: 2026/04/22 動作検証⭕️ (Windows11 pro 25H2/Ruby-3.4.9/pgroonga-4.0.6)

> Match word contain Doe in effect.txt

_※ ✅️認証完了時、コンソールに上記英字の表示あり。_

```markdown
過去に、Twitter/はてなブログ/facebook/Qiita/Zen.dev/レンタルサーバなどでSNS疲れを感じサービスの利用を止めました。

それで、個人的に作業日報を書きたいと思いローカル環境に特化したブログシステムを作り始めたのがきっかけです。
```

> ローカル環境版、環境構築は[こちら](https://github.com/takkii/nyasocom_sun_pg_win/tree/main/wiki)。

> IPアドレス認証 & ID + パスワード認証 & リアルタイム顔認識の3段階認証を確立しました。

#### 実装済み

- [x] 登録IPアドレス認証動作検証結果: [コメントなし](https://youtu.be/id4uAcNVYAE?si=cO4-gXfu1JldsrL2
)、[コメント付与](https://youtu.be/4IRrwJTsdBM?si=EvUiVtvUikLsJZEY)。

- [x] 自動でIPアドレスを正規表現で比較します。[テストコード](https://gist.github.com/takkii/991a3ff7f4ec128e8039714f6ba28a60)確認後、取り込みました。

- [x] hyokaproject、リアルタイム顔認識システムを確立しました。

- [x] hyokaproject、リアルタイム顔認識の相手(初期値)をTakayuki(私)からJohn Doe(名無しの権兵衛)に変更しました。

- [x] hyokaproject、hyokaproject.logをgolden-eagle/bin/meteor、flareなどでeffect.txtを生成します。

- [x] nyasocom_sun_pg_win、hyokaproject/effect.txtを読み込んで起動時に指定した文字を含んでいるかを検証します。

- [x] リアルタイム顔認識システムで[説明文](https://github.com/takkii/hyokaproject/blob/main/wiki/README.md)を入れました。nyasocom_sun_pg_winに寄せて書きました。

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

- [x] package.json、[jn-server](https://www.npmjs.com/package/jn-server)を追加しました。

※ 依存ライブラリですが「JSON RESTful Server」を利用する機能は実装を検討していません。

#### 指定されたモジュールが見つかりません。

```markdown
(process:17500): VIPS-WARNING **: 15:32:39.048: unable to load "C:\Users\user\scoop\apps\msys2\current\ucrt64/lib/vips-modules-8.18\vips-heif.dll" -- 'C:\Users\user\scoop\apps\msys2\current\ucrt64/lib/vips-modules-8.18\vips-heif.dll': 指定されたモジュールが見つかりません。

(process:17500): VIPS-WARNING **: 15:32:39.210: unable to load "C:\Users\user\scoop\apps\msys2\current\ucrt64/lib/vips-modules-8.18\vips-jxl.dll" -- 'C:\Users\user\scoop\apps\msys2\current\ucrt64/lib/vips-modules-8.18\vips-jxl.dll': 指定されたモジュールが見つかりません。

(process:17500): VIPS-WARNING **: 15:32:39.370: unable to load "C:\Users\user\scoop\apps\msys2\current\ucrt64/lib/vips-modules-8.18\vips-magick.dll" -- 'C:\Users\user\scoop\apps\msys2\current\ucrt64/lib/vips-modules-8.18\vips-magick.dll': 指定されたモジュールが見つかりません。

(process:17500): VIPS-WARNING **: 15:32:39.509: unable to load "C:\Users\user\scoop\apps\msys2\current\ucrt64/lib/vips-modules-8.18\vips-openslide.dll" -- 'C:\Users\user\scoop\apps\msys2\current\ucrt64/lib/vips-modules-8.18\vips-openslide.dll': 指定されたモジュールが見つかりません。

(process:17500): VIPS-WARNING **: 15:32:39.651: unable to load "C:\Users\user\scoop\apps\msys2\current\ucrt64/lib/vips-modules-8.18\vips-poppler.dll" -- 'C:\Users\user\scoop\apps\msys2\current\ucrt64/lib/vips-modules-8.18\vips-poppler.dll': 指定されたモジュールが見つかりません。
```

[Windows - unable to load dll - they are all there though #364](https://github.com/libvips/ruby-vips/discussions/364) | [build-win64-mxe](https://github.com/libvips/build-win64-mxe)

_※ リンク先を参考に対応してください。_

#### 実行時警告文を非表示

```markdown
# 環境変数に追加
RUBYOPT
-W:no-experimental -W:deprecated
```

※ 実行時、warning...は非表示になります。

#### テスト仕様

- [x] テスト駆動開発、テストコードを書いて通らない機能を追加しません。

- [x] 現在、CIを止めています。停止: 2025/09/02

※ 自動テストでログを記録します。更新履歴から、いつ破損したか検証できるようにします。

#### 元フリーランサーとにゃそこん参ぴーじうぃんの関係

```markdown
フリーランサーだった頃(7年間程)で制作していたものが、

2種類あり(他: にゃそこん参ぴーじーるんが)、

にゃそこん参ぴーじーうぃんは、ローカル環境に最適化しました。
```

> 注意事項: 本ソフトウェアは、無保証です。MITライセンスを守って下さい。

_更新履歴: 2026/04/30🔄_