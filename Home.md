## CHIRIMEN for Raspberry Pi 3

CHIRIMEN for Raspberry Pi 3 に関する情報源を集めています。

* チュートリアル
  * https://github.com/chirimen-oh/tutorials/tree/master/RaspberryPi/JA
  * [チュートリアルを集めているページ](Tutorial) もご覧ください。

* 利用例などの記事
  * 魔改造の日常ブログ
    * [CHIRIMEN RPi3 にＡＤコンバータを接続する](http://makaizou.blogspot.jp/2017/11/chirimen-rpi3.html) _: IC2 ADコンバータ(MCP3425)を使う_
    * [CHIRIMEN RPi3 にGrove圧力センサーを付けてみる](http://makaizou.blogspot.jp/2017/11/chrimen-rpi3-grove.html) _: I2C圧力センサーIC(HP206)を使う_
    * [CHIRIMEN RPi3でモータを回してみよう](http://makaizou.blogspot.jp/2017/11/chirimen-rpi3_14.html) _: I2Cモータードライバ(DRV8830)でDCモータを使う_
    * [CHIRIMEN RPi3 にＬＥＤ表示パネルを接続する](http://makaizou.blogspot.jp/2017/11/chirimen-rpi3_30.html) _: インテリジェントなI2C LEDマトリックスディスプレイをAdruinoで作成、それをコントロールする_
* セットアップ
  * セットアップ済みSDイメージを使う方法
    * [OS Image](http://download.chirimen.org/release/raspberry_pi_3/) - 日付を見て最新のイメージを選択しダウンロード後、下のセットアップガイドに従ってください
    * [SDカードへ CHIRIMEN for Raspberry Pi 3 環境を構築する](https://gist.github.com/tadfmac/527b31a463df0c9de8c30a598872344d) - (issue:ここでリンクされているOSイメージはなくなっています)
  * 標準のRaspbianに自分でセットアップを行う方法
    * 標準のRaspbian上で、setup.shを起動する(TBD)
    * setup*.mdを参照して手動でセットアップする

* トラブルシューティング
  * [exampleが動作しないとき (セキュリティーエラー) の対処方法](https://qiita.com/tadfmac/items/2d7929fe3560c77fe867)
    * `WebSocket polyfill.js:xx connection to 'wss://localhost:33330' failed: Error in connection establishment: net::ERR_INSECURE_RESPONSE` というエラーが出たら https://localhost:33330 を開いて接続許可しましょう

* [動作確認済デバイス](Devices)
  * サンプルコードがあるものやそれを流用して使えるデバイスを紹介します。CHIRIMEN で何が (既存コードだけで簡単に) できるのかをイメージする参考にしてください。

* 議論、提案
  * 基本は [Issues](https://github.com/chirimen-oh/chirimen-raspi3/issues) でやりとりするか、[CHIRIMEN コミュニティ Slack](https://chirimen-oh.slack.com/) やオフラインミーティング ([議事録は meeting リポジトリに](https://github.com/chirimen-oh/meeting)) で議論しながら進めています。皆さんの参加をお待ちしております！
* 開発＆リリース手順
  * [リリース手順](Release): リリース用のファイルの更新や、実ハードウェアを使ってのテストをお忘れ無く。
  * [サンプル・ドライバの追加]: /gc/contrib/ 下への追加は上記のリリース手順に依らず行って構いません。/gc/top/examples/index.html#advanced　下への追加サンプルの項目追加についても同様。

* Tips
  * Chromium の代わりに [[Firefox]] を使う

* その他
  * [Remote CHIRIMEN](Remote-CHIRIMEN) - CHIRIMEN for Raspberry Pi3 は Raspberry Pi 3 単体で動作させるコンセプトですが、同じコードを使いながら PC やスマホと CHIRIMEN (for RPi3) を連携させることで PC やスマホのバーチャルな世界を RPi3 に接続したリアルデバイスで拡張するプロトタイピング環境 (の試験版)です。慶応大学の講義で利用実績あり。