## CHIRIMEN for Raspberry Pi 3

CHIRIMEN for Raspberry Pi 3 に関する情報源を集めています。

- [チュートリアル](https://tutorial.chirimen.org/raspi3/)
  - [Hello Real World](https://tutorial.chirimen.org/raspi3/hellorealworld)
  - [トラブルシューティング](https://tutorial.chirimen.org/raspi3/debug)
- サポートデバイス
  - Raspberry Pi 3B or 3B+
    - 3A, 4B については技適通過し次第検証・対応予定
  - サポートを確認済みデバイスは回路図・サンプルコード・ドライバを [gc ディレクトリ](https://github.com/chirimen-oh/chirimen-raspi3/tree/master/gc) に同梱しています。一覧は [Examle ページを参照](http://chirimen.org/chirimen-raspi3/gc/top/examples/) してください。
  - その他に対応が確認されているデバイスは [Diveces ページも参考に](Diveces)

* 利用例などの記事
  * 魔改造の日常ブログ
    * [CHIRIMEN RPi3 にＡＤコンバータを接続する](http://makaizou.blogspot.jp/2017/11/chirimen-rpi3.html) _: IC2 ADコンバータ(MCP3425)を使う_
    * [CHIRIMEN RPi3 にGrove圧力センサーを付けてみる](http://makaizou.blogspot.jp/2017/11/chrimen-rpi3-grove.html) _: I2C圧力センサーIC(HP206)を使う_
    * [CHIRIMEN RPi3でモータを回してみよう](http://makaizou.blogspot.jp/2017/11/chirimen-rpi3_14.html) _: I2Cモータードライバ(DRV8830)でDCモータを使う_
    * [CHIRIMEN RPi3 にＬＥＤ表示パネルを接続する](http://makaizou.blogspot.jp/2017/11/chirimen-rpi3_30.html) _: インテリジェントなI2C LEDマトリックスディスプレイをAdruinoで作成、それをコントロールする_

* 議論、提案
  * 基本は [Issues](https://github.com/chirimen-oh/chirimen-raspi3/issues) でやりとりするか、[CHIRIMEN コミュニティ Slack](https://chirimen-oh.slack.com/) やオフラインミーティング ([議事録は meeting リポジトリに](https://github.com/chirimen-oh/meeting)) で議論しながら進めています。皆さんの参加をお待ちしております！

* 開発＆リリース手順
  * [リリース手順](Release): リリース用のファイルの更新や、実ハードウェアを使ってのテストをお忘れ無く。
  * [サンプル・ドライバの投稿](Contrib): 公式な検証前の、コミュニティが開発し個人的に確認したサンプルやデバイスの登録方法

* Tips
  * Chromium の代わりに [[Firefox]] を使う

* その他
  * [Remote CHIRIMEN](Remote-CHIRIMEN) - CHIRIMEN for Raspberry Pi3 は Raspberry Pi 3 単体で動作させるコンセプトですが、同じコードを使いながら PC やスマホと CHIRIMEN (for RPi3) を連携させることで PC やスマホのバーチャルな世界を RPi3 に接続したリアルデバイスで拡張するプロトタイピング環境 (の試験版)です。慶応大学の講義で利用実績あり。