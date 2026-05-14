### パープルヘイズ: 進捗と報告 🚬

- [x] 現在: 2026/04/22 動作検証⭕️ (Windows11 pro 25H2/Ruby-3.4.9/pgroonga-4.0.6)

> Match word contain Doe in effect.txt

_※ ✅️認証完了時、コンソールに上記英字の表示あり。_

```markdown
過去に、Twitter/はてなブログ/facebook/Qiita/Zen.dev/レンタルサーバなどでSNS疲れを感じサービスの利用を止めました。

それで、個人的に作業日報を書きたいと思いローカル環境に特化したブログシステムを作り始めたのがきっかけです。
```

> ローカル環境版、環境構築は[こちら](https://github.com/takkii/nyasocom_sun_pg_win/tree/main/wiki)。

> IPアドレス認証 & ID + パスワード認証 & リアルタイム顔認識システムの3段階認証をログイン時に行います。

#### 実装済みの仕様書

- [x] rubygems/[grouse](https://rubygems.org/gems/grouse)、登録IPアドレス認証を再び使用することにしました。

- [x] rubygems/[grouse](https://rubygems.org/gems/grouse)、サーキットブレーカー(器具名: 配線用遮断器)を関数として追加しました。

※ パープルヘイズでRubyGems/[grouse](https://rubygems.org/gems/grouse)版サーキットブレーカーは、適宜配置されていて意識する必要はありません。

なるべく[文献](https://github.com/takkii/grouse/wiki/manual)のように[体裁](https://github.com/takkii/grouse/blob/main/lib/grouse.rb#L58)を整えました。私は、第2種電気工事士を所持していて電気設備の知識があります。

- [x] hyokaproject、リアルタイム顔認識システムを確立しました。

- [x] hyokaproject、リアルタイム顔認識の相手(初期値)をTakayuki(私)からJohn Doe(名無しの権兵衛: 男性)に変更しました。

- [x] hyokaproject、hyokaproject.logをgolden-eagle/bin/meteor、flareなどでeffect.txtを生成します。

- [x] hyokaproject/effect.txt、起動時に指定した文字を含んでいるかを検証する機能をRubyGems/[grouse](https://rubygems.org/gems/grouse)に取り込みました。

- [x] hyokaproject(リアルタイム顔認識システム)で[説明文](https://github.com/takkii/hyokaproject/blob/main/wiki/README.md)を入れ、purplehazeに寄せて書きました。

- [x] rubygems/grouse、[要件](https://gist.github.com/takkii/80d54c5a9f4181fac054e358ab2b7862)をまとめました。

- [x] 不要、該当するCSVファイルを削除しました。起動を妨げていた余計な文字を削除しました。

- [x] 定期メンテナンス、TDDでMiniTest(単体、結合)/Rspec(CI用)を併用しテストをします。

- [x] TDDの結果、パープルヘイズ🚬でグラウス🐦️のライブラリを呼び出すことにしました。

※ リファクタリング、簡略的に呼び出せるように変更しました。

- [x] 単体テスト、[検証](https://github.com/takkii/nyasocom_sun_pg_win/blob/main/unit/mini_test_match.rb)をしました。

- [x] after_actionにcsrf_token_headerをセットしました。

```ruby
# app/controllers/application_controller.rb 
after_action :set_csrf_token_header
```

- [x] package.json、[jn-server](https://www.npmjs.com/package/jn-server)を追加しました。

_※ 依存ライブラリですが「JSON RESTful Server」を利用する機能は実装を検討していません。_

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

#### 実行時警告文を非表示します。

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

#### 元フリーランサーとパープルヘイズの関係🚬

```markdown
フリーランサーだった頃(7年間程)でWebシステムを制作していました。

案件のための動作検証先であり、ブログシステムの基盤でした。

「にゃそこん参ぴーじーるんが」と「にゃそこん参ぴーじーうぃん」の2種類です。

ローカル版の名称は、パープルヘイズに名前を変更しました。
```

> 注意事項: このソフトウェアは、無保証です。MITライセンスを守って下さい。

_更新履歴: 2026/05/14🔄_